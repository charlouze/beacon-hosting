# Stack

Choisie par le commanditaire, pas déléguée. Ce fichier dit **ce qu'on utilise et
ce qui n'est pas négociable dedans**. Comment les pièces s'emboîtent est
l'affaire du spec (§4).

## Les trois couches

**Application** — monorepo Nx, Angular, TypeScript de bout en bout, styles en
Tailwind CSS. `apps/web` est déployé sur Firebase Hosting.

Tailwind se configure **depuis le contrat de direction**, jamais sur ses valeurs
par défaut : la palette, les trois poids de filets, l'espacement de capitales et
l'échelle de chiffres tabulaires viennent tous de `.impeccable/DIRECTION.md`.
Une classe utilitaire qui ne correspond à rien dans ce contrat est un défaut,
pas un raccourci. Le mode sombre est désactivé et il n'existe aucune variante
`dark:` sur ce produit — c'est la première contrainte ferme, appliquée à
l'outillage plutôt que rappelée en commentaire.

**Plan de contrôle** — Firebase, **un seul projet** : Hosting, Auth (Google),
Firestore, Functions gen2, Cloud Scheduler. Il n'y a pas d'environnement de
préproduction ; l'émulateur en tient lieu. La conséquence est assumée —
déployer les règles touche directement la base que les joueurs utilisent — et
c'est la raison pour laquelle leurs tests de refus sont une barrière de
déploiement.

**Serveur de jeu** — **Scaleway**, région `fr-par` (Paris), zone `fr-par-1` :
Instances pour le calcul, Block Storage pour le disque de chaque serveur de jeu,
Object Storage pour les sauvegardes. Le gabarit est libre et réservé à l'admin ;
`DEV1-L` est le défaut. Tout serveur démarre sur un volume bloc, donc un gabarit
livré sans disque local se commande comme un autre. Le `PRO2-XXS` que ce
fichier nommait n'est commandable dans aucune zone parisienne. Le **DNS reste
chez OVH**, en DynHost : le domaine y est, et un enregistrement A pointe où l'on
veut.

Trois services, trois protocoles, trois jeux d'identifiants — donc trois
adapters, `scaleway-compute`, `scaleway-storage`, `ovh-dns`. Ils sont nommés par
port et non par fournisseur, et la bascule du 2026-09-03 l'a démontré : le
calcul a changé d'hébergeur, le stockage l'a suivi pour une raison qui lui est
propre, le DNS n'a pas bougé. Le stockage bloc passe par `scaleway-compute`,
avec les identifiants du calcul.

L'arborescence du monorepo et le rôle de chaque `libs/*` sont au §4 du spec.

## Outillage

`mise.toml`, à la racine, pin Node, Java et Python — chacun pour une raison qui
lui est propre, pas par principe. **Node 22** parce que c'est ce que la CI
valide et ce que `apps/functions` déclare comme runtime (`package.json`,
`engines`) : tester sur un autre majeur rend un vert local qui ne prouve ni ce
que la CI validera, ni ce que la production exécute. **Temurin 21** parce que
c'est ce que le workflow de CI pin, et que trois cibles `test` lancent
`firebase emulators:exec` — l'émulateur Firestore tourne sur la JVM, et sans
version fixée il prend celle que la machine a sous la main. **Python**, sans
contrepartie côté CI ni production, pin à la version installée sur ce poste
parce que `gcloud` résout son interprète depuis le `PATH` et que les gestes de
lecture du plan de contrôle en dépendent.

Le sens de l'alignement compte : c'est le poste qui se cale sur la CI et la
prod, jamais l'inverse.

`gcloud` porte aussi l'identité par laquelle `tools/world-depot` et
`tools/game-depot` écrivent dans Firestore, par `gcloud auth application-default login` : le même poste, le
même compte, pas un secret de plus.

Deux outils s'y ajoutent, et pour la même raison l'un que l'autre : ils touchent
au compte réel. **`rclone`** déplace les objets, y compris la seule donnée que
le système ne sait pas reconstruire. **Le CLI Scaleway** porte les gestes que le
`CLAUDE.md` réserve à un humain — créer un seau, poser une politique, lire ce
que le compte détient. Il est pin pour que ces gestes soient *rejouables et
citables* : une politique de seau relevée en ligne de commande se colle dans un
relevé et se compare six mois plus tard, ce qu'un clic de console ne fait pas.
Aucun des deux n'est utilisé par la CI ni par la production ; ils existent pour
que ce qui se fait à la main laisse une trace.

**`steamcmd`** amène l'installation locale d'un jeu à la version que son
éditeur publie, avant que `tools/game-depot` la dépose. Il n'est pas pin : il
se met à jour lui-même à son lancement. L'outil le cherche dans le `PATH`, sous
le nom `steamcmd.exe`.

**`cloudflared`** s'y ajoute pour une raison de sens du trafic. Jusqu'à la
tranche 3, tout partait de l'émulateur vers l'extérieur et un poste derrière un
NAT suffisait ; depuis, c'est la machine de jeu qui appelle le plan de contrôle,
et un portable n'a pas d'adresse publique à lui offrir. Une redirection de port
ferait le même travail : le tunnel évite d'y toucher, rend une URL en `https`,
et survit à une box en CGNAT comme à une adresse qui bouge. Il ne sert qu'aux
sessions réelles, et chaque tranche qui en éprouve une repassera par là.

## Tests

**Vitest** pour tout l'unitaire. Le gros de l'effort porte sur `libs/session`,
en tests purs avec un `Clock` bouchonné : ils n'instancient ni Firestore ni l'API
d'un hébergeur, et le jour où l'un d'eux en a besoin, c'est le noyau de décision
qui a laissé fuir une dépendance.

**Playwright** pour le bout en bout de `apps/web`.

Deux familles échappent à ces deux-là, et le spec les pose nommément au §9 :

- les **règles Firestore** ont leur propre suite, écrite avec
  `@firebase/rules-unit-testing` contre l'émulateur, et testée **par ses refus** ;
- le **test de fumée `docker-compose`** est en shell, dans GitHub Actions. C'est
  le seul endroit du système où un bug détruit des données irremplaçables.

Les tests de contrat de l'adapter Scaleway se lancent à la demande contre le
compte réel, jamais en intégration continue — voir les identifiants, plus bas.

## Conteneurs

`mornedhels/enshrouded-server` est consommée **telle quelle** : elle gère déjà
SteamCMD, Wine, supervisord et les backups périodiques. La forker nous priverait
des mises à jour amont pour un bénéfice nul.

`melle2/sunkenland-ds` est consommée **telle quelle, avec son point d'entrée
remplacé par un script monté**. Le sien ignore les options dont Beacon a besoin
et son `+login anonymous` ne peut pas fonctionner pour cette app ; un fichier
monté suffit à le remplacer, ce qui évite un fork comme une image maison —
mesuré le 2026-09-05, section V de `probe/RESULTS.md`.

Deux contraintes que cette image impose à qui monte un script dedans, et qui ne
se devinent pas :

- **le serveur tourne en `uid 7000`**, pas en root. Le dossier des mondes
  restauré doit lui appartenir, sinon l'autosave n'écrit rien — sans message ;
- **son `trap` doit être repris.** En PID 1, un processus sans gestionnaire ne
  reçoit jamais `SIGTERM` : un `exec` transformerait chaque arrêt en dix secondes
  d'attente puis un `SIGKILL`, éventuellement au milieu d'une sauvegarde.

Les fichiers de ce jeu ne passent jamais par SteamCMD sur la VM : ils sont
déposés dans le seau par `tools/game-depot`, depuis la machine d'un
administrateur.

La **seule image maison** est le compagnon, poussée sur ghcr.io par son propre
workflow. C'est un **projet Node du monorepo**, et non deux binaires appelés par
un script : il parle A2S, tient une boucle de rapport, et partage avec la
Function le plancher de taille qui garde les sauvegardes. Le §4 du spec dit
pourquoi cette forme l'a emporté.

**Il n'embarque pas `rclone`**, malgré ce que la sonde du 2026-09-05 employait :
une sauvegarde est **un objet** — le compagnon archive le dossier avant de le
confier —, donc un `PutObject` et un `GetObject` suffisent, et il n'existe aucune
option destructrice à se retenir d'employer. Le seul cas qui réclame un outil de
transfert parallèle est les 2,3 Go de fichiers de Sunkenland, en 247 objets, et
il arrive avec le jeu qui les demande.

**Aucun conteneur ne reçoit le socket Docker**, et le compagnon lit pourtant la
sortie du jeu : une unité systemd du serveur de jeu, `beacon-game-log.service`,
suit le service du jeu par `docker compose logs -f` et recopie sa sortie dans
`/opt/beacon/log/game.log`, que l'agent monte en lecture seule. L'unité démarre
avant le compose et se relance toutes les deux secondes, parce que la commande
rend la main tant que le conteneur du jeu n'existe pas — mesuré les 2026-10-11
et 2026-10-12, section P de `probe/RESULTS.md`.

Toutes sont référencées par un **tag immuable, jamais `latest`**. Le
`cloud-init` est écrit au moment de la mise en place : avec un tag mobile, la
session de ce soir pourrait tirer une image différente de celle qui a été
testée. Changer de version est un commit, pas un effet de bord.

## Identifiants

**Aucun identifiant d'hébergeur n'entre dans GitHub** — ni la clé secrète
Scaleway, ni les clés S3 du bucket, ni le couple DynHost. Ils vivent dans Secret
Manager ; les tests de contrat contre le compte réel se lancent depuis la
machine du développeur, jamais depuis un runner. Une copie dans les secrets
GitHub en ferait un second dépôt à protéger, avec un modèle de menace différent
et une surface plus large.

Le calcul n'en demande qu'un seul : l'API Scaleway s'authentifie par un en-tête
`X-Auth-Token`, là où l'API OVH réclamait trois valeurs et une signature à
recalculer à chaque appel.

Le déploiement Firebase, lui, s'authentifie par **identité fédérée GitHub
(OIDC)** vers un compte de service dédié — aucune clé de longue durée
entreposée.

**La clé qui monte sur un serveur de jeu a pour projet par défaut celui où elle
écrit.** Une clé Scaleway ne résout les seaux que dans son projet par défaut :
une règle IAM portée sur un autre projet n'y donne aucun accès. Avec le mauvais
projet par défaut, la première sauvegarde échoue en `403` sur son `PutObject`,
et aucun message ne nomme le projet.

## Ce qui a été écarté, et ce qui reste en repli

**OVH** a été le choix initial, écarté le 2026-09-03 pour le calcul et le
stockage. Son API v1 ne porte de tag ni sur l'instance ni sur l'IP flottante et
n'en rend aucun en lecture, alors que toute la réconciliation du watchdog en
dépend ; il aurait fallu passer à OpenStack, donc à une seconde API. Et sa
hausse du 1er octobre 2026 a effacé l'écart de prix qui justifiait le choix.
Le domaine et son DynHost y restent. Le détail des mesures est dans
`probe/RESULTS.md`, section T.

**GCP** est écarté pour le serveur de jeu : il facture l'egress, et Enshrouded
sort ~14 Go par session de 4 h à quatre joueurs. Cela reviendrait plus cher que
le serveur dédié qu'on remplace.

**Cloudflare R2** est écarté pour les saves malgré un coût imbattable :
société américaine, et les saves sont couvertes par la contrainte de
souveraineté.

## Frontière avec `PRODUCT.md`

`PRODUCT.md § Stack` dit la même chose en trois lignes. Ce n'est pas une
duplication à réparer : ce fichier est écrit par la skill `impeccable` sous son
propre schéma (`impeccable:product-schema 1`) et sert **sa** conception
d'interface. **Il ne s'édite pas à la main.**

Si la stack change, elle change **ici**, et `PRODUCT.md` se régénère par la
skill.
