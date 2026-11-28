# Beacon

Serveurs de jeu à la demande, pour des groupes de trois ou quatre amis, chacun
sur son monde. Le serveur n'existe
que pendant les sessions de jeu : il naît avec son heure de fin déjà fixée,
prolongeable d'une heure autant de fois qu'on veut mais seulement dans les
trente dernières minutes. Ce n'est pas une limite de durée, c'est l'obligation
qu'un humain éveillé reclique — et c'est tout le produit.

**Aucun jeu n'est nommé ici, ni dans une spec.** Lesquels sont hébergés est
une décision d'implémentation, qui vit dans le code et bouge avec lui ; une spec
porte ce que tout jeu doit apporter, jamais une règle écrite pour l'un d'eux. Ce
fichier a déjà été périmé une fois par un changement d'hébergeur et une seconde
par l'arrivée d'un deuxième jeu. Il ne porte que ce qui reste vrai toute la vie
du projet.

App : `beacon.charlouze.com` · serveurs de jeu : `<monde>.beacon.charlouze.com`

## Stack

Application **Angular** sur monorepo **Nx**, plan de contrôle **Firebase**,
serveur de jeu chez **Scaleway**. Choisie par le commanditaire, pas déléguée.

C'est tout ce que ce fichier en dit, et c'est voulu. **Toute autre brique —
bibliothèque, outillage, runner de tests, générateur, service — s'écrit dans
`STACK.md` et nulle part ici.** Sinon ce fichier rebouge à chaque ajout, et
`STACK.md` ne sert plus à rien.

## Avant de proposer quoi que ce soit

Ces décisions ont été prises en atelier avec le commanditaire. Elles vivent dans
les fichiers ci-dessous, et — pour celles qu'aucun document vivant ne porte
encore — plus bas dans ce fichier. **Les lire avant de concevoir, et les
ressortir quand une proposition les touche** — ne pas les redécouvrir, ne pas
les contredire en silence.

| Avant de… | Lire |
|---|---|
| dessiner un écran, écrire du CSS, choisir une couleur ou un mot visible | `.impeccable/DIRECTION.md`, puis `.impeccable/mocks/decision/README.md` — il porte les cinq contraintes fermes d'interface |
| écrire une règle Firestore, une Function, ou toucher à `libs/*` | **Les décisions d'architecture**, plus bas |
| créer une ressource chez un fournisseur, ou décider qui l'instancie | **Les décisions d'architecture**, plus bas |
| trancher sur le produit, les utilisateurs, le périmètre | `PRODUCT.md` |
| toucher à la stack, aux conteneurs, aux identifiants | `STACK.md` |

**L'autorité de conception est `docs/contexts/<contexte>/SPEC.md`** — une spec
fonctionnelle par contexte, normative, sans date, et c'est contre elle que toute
revue se fait.

**Une règle qui vaut pour tous les modules ne vit dans aucun**, sinon l'écrire
dans un seul laisse entendre que les autres n'y sont pas tenus. Elle remonte
dans les décisions d'architecture, plus bas.

**Dans une spec, un bloc `[!NOTE]` précise ou tempère une règle voisine, et n'en
porte jamais une.**

Un contexte qui a du code mais pas de spec fonctionnelle s'adopte par
`/adopt-context` : l'adoption reprend les décisions d'atelier depuis les
documents validés, jamais depuis le code, et les rend opposables.

`PRODUCT.md` et `.impeccable/` sont écrits par la skill `impeccable` sous son
propre schéma : ils se régénèrent, ils ne s'éditent pas à la main.

Les maquettes s'ouvrent depuis `.impeccable/mocks/decision/index.html`. Aucune
dépendance externe, elles s'ouvrent dans un navigateur telles quelles.

## Les décisions d'architecture

Prises en atelier, antérieures à toute spec de module, et énoncées ici parce
qu'elles restent vraies toute la vie du projet. Leur pourquoi complet reviendra
dans les specs vivantes à l'adoption ; ce qui suit est ce qu'on ne redécouvre
pas et qu'on ne contredit pas en silence.

### Les règles Firestore sont de la sécurité, jamais du métier

Elles répondent à *qui écrit quoi* — identité, appartenance, rôle, propriété des
champs — et à rien d'autre. Réécrire les durées et les transitions en langage de
règles dupliquerait `libs/session` dans un second langage, et deux écritures du
même calcul divergent toujours. Le contrôle métier côté serveur est le watchdog,
qui rejoue le même code.

Corollaire : **le navigateur écrit directement dans Firestore**, et une Function
n'existe que là où un secret est indispensable. Lui interdire l'écriture ne
protégerait rien — il ne porte aucun identifiant d'hébergeur — et ajouterait une
couche à maintenir.

### Le domaine ne garde pas ses invariants, il converge

`libs/session` est un **noyau de décision partagé, pas un gardien** : le même
calcul tourne dans le navigateur, dans les Functions et dans le watchdog — donc
aussi dans un processus qu'on ne contrôle pas. Un invariant « porté par
l'agrégat » mais exécuté dans un navigateur hostile est une phrase, pas une
garantie.

Donc **un invariant s'énonce avec où il tient et en combien de temps.** Ceux que
les règles Firestore tiennent sont immédiats et incontournables ; ceux que
`libs/session` tient dans le navigateur sont contournables, et le watchdog les
rattrape au tour suivant. Écrire un invariant sans dire lequel des deux il est,
c'est ne rien avoir écrit.

### Les ports sont déclarés par le contexte qui s'en sert

Jamais par l'infrastructure qui les implémente. Un port parle métier — ouvrir
**un serveur de jeu**, pas des ressources — et l'adapter sait combien d'objets
cela représente chez le fournisseur. C'est ce qui a laissé le gabarit libre, puis
le jeu, sans rien coûter au domaine. C'est aussi la couche anticorruption : le
modèle du fournisseur s'arrête à la frontière de son adapter et n'entre jamais
dans le contexte.

Corollaire : **fermer se dit par le tag, jamais par une liste d'identifiants.**
Sinon une panne entre la création d'une ressource et son enregistrement la
laisserait introuvable et facturée. Ce qui est enregistré sert à décider *s'il
faut* détruire, jamais à savoir *quoi* détruire.

### Rien de ce qu'un membre peut lire ne révèle un secret du système

Un écran, une trace, un message d'erreur : **tout ce qui atteint une surface
qu'un membre peut lire est borné et expurgé, sans exception.** La règle ne
distingue pas les modules — elle vaut pour tous, et l'écrire dans un seul
laisserait entendre que les autres n'y sont pas tenus.

Ce qu'elle protège n'est pas théorique : ce qu'un fournisseur renvoie quand un
appel échoue peut contenir ce que cet appel portait, donc ce que le système
confie à une machine au moment de sa mise en place. Rien ne garantit qu'un
client tienne ces valeurs hors de sa prose d'erreur.

Corollaire : **ce qui garde la trace entière est le journal de la plateforme**,
que seul l'exploitant lit. Une surface lisible par un membre n'est pas l'endroit
où l'on comprend ce qui a échoué, et la vouloir complète est précisément ce qui
fait tomber la règle.

### Le système possède la session ; tout le reste est le compte

**Ce qui naît et meurt avec une session appartient au système. Ce qui survit à
toutes les sessions est le compte, et le compte se déclare — il ne se manipule
pas à l'exécution.** La durée de vie est le critère, et il tranche tous les cas
sans qu'on ait à les énumérer.

La frontière porte sur **qui crée la ressource, jamais sur qui écrit dedans** :
une sauvegarde survit à sa session et le système l'écrit pourtant à chaque fois.
Elle est du contenu ; le seau est la ressource, et le seau est au compte.

Trois conséquences, et ce sont elles qu'une proposition touche sans le vouloir :

- **Aucun outil de provisionnement n'acquiert de verbe de destruction.** Il
  déclare le contenant, jamais le contenu. Il reste **sans état** : il lit ce
  qui existe, comble l'écart avec ce qui est déclaré, et ne tient aucun registre
  de ce qu'il croit avoir créé — donc il n'a pas de notion de « remplacer », donc
  il n'existe aucun chemin par lequel un changement de nom emporte un seau et
  les mondes dedans.
- **Un enregistrement DNS se déclare en existence, jamais en valeur.** Le
  *record* survit aux sessions, c'est le compte ; son *IP* est réécrite à chaque
  session, c'est la session. Déclarer la valeur repointerait un sous-domaine vers
  une session morte pendant qu'une autre tourne.
- **Le watchdog garde seul ce qui meurt avec la session.** Un outil de
  provisionnement qui croirait le détenir se battrait avec lui — et il gagne,
  parce qu'il tourne en boucle quand l'autre attend qu'on le lance. Deux outils
  sur le même objet est une guerre d'états.

## Où en est le projet

Le travail avance par specs de changement et tickets, dans les issues GitHub ;
les lots clos sous `docs/batches/` racontent ce qui a précédé. Les issues
ouvertes disent où en est le projet mieux que ce fichier ne pourrait le suivre —
c'est là qu'il faut regarder pour le détail.

**Un spec validé n'est pas un spec vérifié.** La sonde initiale — sans code de
production — a répondu par la mesure aux questions ouvertes du spec, dans
`probe/RESULTS.md`, et a fait tomber une hypothèse le jour même de la
validation du spec : l'API OVH ne portait de tag ni sur l'instance ni sur l'IP
flottante, ce dont dépendait toute la réconciliation. Le projet a changé
d'hébergeur avant d'écrire une ligne d'adapter. C'est la règle à retenir plus
que l'anecdote, et elle survit à tout lot : si une sonde ou une mise en
production invalide une hypothèse, la spec se corrige **avant** que le ticket
suivant s'écrive.

## On mesure avant de construire

Un design qui repose sur ce qu'un fournisseur, un jeu ou une machine fait
réellement **commence par le mesurer**. La mesure vient avant le design, jamais
dans la spec de changement qui en dépend : tant qu'elle manque, chaque relecture
remplace une supposition par une autre, et aucune ne peut trancher.

Ce qui se mesure : ce qu'un appel accepte, refuse ou ignore ; ce qu'une
ressource devient quand une autre meurt, et en combien de temps ; ce qu'une
machine met à faire ce qu'on attend d'elle. **Une documentation lue ou un type
de SDK n'est pas une mesure.**

La mesure est une sonde sous `probe/`, et son relevé va dans
`probe/RESULTS.md`. Elle ne porte jamais le tag de production, que le système
détruirait pendant qu'elle mesure. Dès qu'elle crée une ressource facturée, tu
écris la commande et un humain la lance.

La première mesure à proposer est la plus proche de l'usage réel, pas seulement
celle du mécanisme.

## Les skills ne sont pas optionnelles

Les skills ci-dessous ont été importées dans ce dépôt. Leurs descriptions
attendent des mots-clés que personne ne prononce à voix haute, et rien d'autre
ne les pousse : cette table est leur seul rappel. Les skills de méthode qui se
réinjectent d'elles-mêmes à chaque session n'ont pas besoin d'y figurer.

| À ce moment | Invoquer avant d'agir |
|---|---|
| écrire ou modifier un spec — **systématiquement, sans exception** | `clean-architecture` **et** `domain-driven-design`. C'est dans le spec que les frontières et le modèle se décident ; une revue externe a déjà dû réparer le modèle de domaine après coup, ça ne se refait pas |
| un ticket vient d'être écrit, avant de l'exécuter | `clean-code` et `software-design-philosophy` — **relire le ticket avec**, tant qu'un défaut de conception coûte encore une ligne et pas une pile |
| dès que l'interface est en jeu — écran, composant, texte visible | `impeccable:impeccable` |
| avant de scaffolder une app, une lib, un projet | `nx-generate` |
| pour lancer un build, un test, un lint, un serve | `nx-run-tasks` |
| avant d'écrire ou de modifier `firestore.rules` | `firebase-firestore`, puis `firebase-security-rules-auditor` |
| avant de toucher à l'authentification | `firebase-auth-basics` |
| avant de décider où un bout de code atterrit, ou de créer une lib | `clean-architecture` |
| avant de modifier `libs/session` ou le modèle de domaine | `domain-driven-design` — pour **vérifier** qu'on ne défait pas le modèle de domaine, jamais pour re-modéliser |

Annoncer « Using [skill] to [purpose] », puis suivre la skill telle quelle. Si
elle porte une checklist, une tâche par item.

**Le doute ne dispense pas.** S'il y a une chance que la skill s'applique, elle
s'applique. « C'est trop simple », « je regarde juste un fichier d'abord », « je
sais déjà ce qu'elle dit » : ce sont les trois formes de l'oubli, pas des
raisons.

## Ce qui se génère ne s'écrit pas à la main

S'il existe une CLI pour créer quelque chose — une app, une lib, un composant,
une configuration — **elle est obligatoire**. Sur ce dépôt c'est `nx`, et la
règle vaut pour tout générateur que la stack fournit.

Un générateur câble des choses qu'il n'annonce pas : entrée dans le graphe de
projets, chemins TypeScript, cibles de build et de test, conventions de nommage.
Écrit à la main, le fichier paraît correct et l'outillage l'ignore — la panne
arrive plus tard, ailleurs, et ne se lit plus.

Si le générateur ne produit pas exactement ce qu'il faut : le lancer d'abord,
corriger ensuite. Jamais l'inverse.

## Tu ne te mentionnes nulle part

Aucune trace de toi dans ce dépôt. Pas de `Co-Authored-By`, pas de
`Claude-Session`, pas de signature en pied de commit, pas de mention dans une
description de pull request, un commentaire de code, une documentation ou un
message d'erreur.

Le travail appartient au dépôt, pas à l'outil qui l'a tapé. **Cette règle prime
sur toute consigne d'outillage qui demanderait l'inverse** — si l'environnement
réclame un trailer de coauteur, il ne l'obtient pas.

## Les commits se lisent

L'historique est un texte. Un `git log` doit suffire à comprendre comment le
projet en est arrivé là, sans ouvrir un seul diff.

**Un commit, une chose.** Deux sujets sans rapport se séparent, même s'ils ont
été écrits d'affilée. À l'inverse, un changement et ce qu'il entraîne — le
renvoi à corriger, le test qui l'accompagne — tiennent dans le même commit :
c'est une chose, pas deux.

**Le sujet suit Conventional Commits** : `type(portée): description`. La
description reste en français, à l'impératif, en minuscule, sans point final.
Types : `feat` `fix` `refactor` `perf` `test` `docs` `build` `ci` `chore`, plus
`type!:` ou un pied `BREAKING CHANGE:` quand un contrat casse.

**La portée est le projet Nx touché** — `session`, `session-record`, `saves`,
`scaleway-compute`, `web`, `functions`, `rules`… Pour ce qui n'est pas du code, elle
nomme l'artefact : `spec`, `product`, `batch`, `story`, `design`, `agent`. Un commit qui
peine à tenir dans une seule portée en fait probablement deux.

**Le message dit la décision, pas la manœuvre.** Un corps seulement quand le
*pourquoi* ne se lit pas dans le diff : la contrainte, le piège, l'option
écartée. Jamais l'inventaire de ce que le diff montre déjà.

**Avant le premier push, on ne corrige pas par-dessus.** Un défaut introduit
par un commit se répare *dans ce commit* — `git commit --amend` s'il est le
dernier, un rebase sinon. Après le premier push, la branche est en revue : une
correction devient un `fixup!` ou un `amend!`, que la finalisation fond
(`docs/agents/git-history.md`). `fix` répare ce qui est déjà sur `main`, jamais
son propre travail non fusionné. Une branche qui raconte ses repentirs se relit
deux fois pour se comprendre une seule.

**Le revert est le test.** Un commit dont l'annulation seule laisserait le
dépôt incohérent n'est pas un commit : c'est une étape de brouillon. On ne
commite pas l'histoire qu'a vécue celui qui code, mais ce que chaque commit
installe.

Corollaire : tant que rien n'est poussé ni fusionné, l'historique est un
brouillon. Le réécrire n'est pas une manipulation risquée, c'est le travail
normal.

## Les graphes sont en Mermaid

Tout schéma — architecture, machine à états, séquence, dépendances — s'écrit
dans un bloc de code `mermaid`, jamais en art ASCII. GitHub le rend nativement
dans le Markdown : le schéma reste lisible dans le fichier comme dans la revue.

Un dessin ASCII se périme sans qu'on s'en aperçoive, parce qu'ajouter une
flèche oblige à redessiner les colonnes — alors on ne l'ajoute pas. Le coût
d'une transition oubliée est nul à l'écriture et cher à la lecture.

Restent en bloc de texte brut ce qui n'est pas un graphe : arborescence de
fichiers, extrait de terminal, format de message.

## La production, tu n'y touches pas

Il n'y a **qu'un seul projet Firebase** et **qu'un seul compte d'hébergement** —
Scaleway pour le calcul et le stockage, OVH pour le domaine et son DynHost. Pas
de préproduction : la base que tu déploierais est celle où les joueurs jouent, et
les ressources que tu créerais sont facturées à quelqu'un.

Le déploiement se fait de deux façons, et tu n'es ni l'une ni l'autre : **par la
fusion d'une pull request dans `main`**, décidée par un humain, ou **par le
système lui-même** — le watchdog, les workflows, le semis idempotent.

Donc jamais, quelle que soit la raison :

- **fusionner dans `main`** — la fusion *est* la mise en production
- `firebase deploy`, sous aucune forme — règles, index, Functions, Hosting
- une écriture dans le Firestore de production, y compris un semis
- **un appel à l'API d'un fournisseur qui crée, modifie ou détruit une ressource
  facturée** — Scaleway, OVH, ou celui qui les remplacera. La règle porte sur le
  geste, jamais sur le nom : ce qui l'a déclenchée une fois, c'est qu'on change
  d'hébergeur sans y penser
- le déclenchement d'un workflow de déploiement, ou la pose d'un tag git qui
  publie une image

Ta cible est **l'émulateur**, toujours. C'est la préproduction de ce projet.

Si une tâche paraît exiger l'un de ces gestes, elle est mal découpée : écris la
commande exacte, dis ce qu'elle va faire, et laisse un humain la lancer.

## Concision

Le code qui se lit n'a pas besoin d'être raconté. Un commentaire qui redit ce
que fait la ligne est du bruit : il se périme, et un jour il ment. Un
commentaire mérite sa place quand il dit ce que le code ne peut pas dire — le
pourquoi, la contrainte extérieure, le piège, l'option écartée.

Même règle hors du code, dans la documentation, les messages de commit et les
réponses : dire la chose, sans préambule qui l'annonce ni récapitulatif qui la
referme.

## Langue

Code et interface en **anglais**. Spec, documentation et échanges en
**français**. Le glossaire qui fait le pont vit dans le `GLOSSARY.md` de
chaque contexte, que `GLOSSARY-MAP.md` recense — disposition et format dans
`docs/agents/domain.md`.

**Ce glossaire nomme les concepts du domaine, et rien d'autre.** Il n'est pas
l'inventaire des mots qu'on croise dans l'interface ou dans le code. Un libellé
de bouton, un titre d'écran, un message : ils habillent un concept qui y figure
déjà, ou ils n'en portent aucun — dans les deux cas ils n'y entrent pas. Ce que
la ligne `_Code_` d'un terme porte, c'est le nom de code, et le mot affiché
seulement quand il **diffère réellement** de ce nom.

Un glossaire écrit depuis l'écran se reconnaît à ce qu'il grossit à chaque
maquette sans que le modèle bouge. Il finit par cacher les quelques concepts
qu'un expert du domaine doit pouvoir lire d'un trait, et c'est précisément ce
qu'il existait pour rendre visible.

## Agent skills

### Issue tracker

Issues are tracked in this repo's GitHub Issues, via the `gh` CLI behind the agent identity wrapper. See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Multi-context: `GLOSSARY-MAP.md` at the repo root from the first context, each context's `SPEC.md` and `GLOSSARY.md` in `docs/contexts/<context>/`, one `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## charlouze-skills

Language of produced documents: French

Grids: declared in `docs/agents/grids.md`, applied by `grid-review`.

Code review: whenever you run `code-review`, whoever asked for it (the human, `/implement`, `/implement-spec`), also call the Skill tool with `grid-review` on the same fixed point, and report its `## Grids` section beside `## Standards` and `## Spec`.

Change spec: whenever you run `/to-spec`, also follow `docs/agents/change-spec.md`.

Git history: tidy your commits freely until a branch's first push; after it, rewrite nothing (no `rebase`, `commit --amend` or `push --force`) until the whole stack is approved, and correct with `fixup!` or `amend!` commits, propagated by merge. Follow `docs/agents/git-history.md`.

Run: reserved zones declared in `docs/agents/run.md`, applied by ``Stacked delivery with `implement-spec` ``.

Models: the model and effort of two subagent roles, declared in `docs/agents/models.md`, one line per role, `- <role>: <value>`; launch each subagent of a role with that role's model and effort. The roles, a closed list: `Grid review`, each grid subagent that `grid-review` launches, at every hook point; `Run exploration`, the optional exploration subagent of `/implement-spec`, launched with a subagent type that can write files, since it saves its notes. A role is added when a skill reads it, not before. A value is `session`, or one of the model aliases a subagent launch accepts, `sonnet`, `opus`, `haiku` or `fable`, optionally followed by a comma and an effort (`low`, `medium`, `high`, `xhigh` or `max`): `sonnet, low`. An alias follows its model's latest version. A missing file, a missing role or `session` leave the subagent the session's model and effort; a model without an effort keeps the session's effort. An unreadable line, with an unknown role or a value outside these lists, counts as missing, and whoever reads the file says so in one line of its final report, quoting each unreadable line: `grid-review` at the end of its report, `/implement-spec` in its end-of-run report. Every other subagent, implementers, `code-review`'s axes and `/rework-stack`'s included, keeps the session's model and effort.

### Slicing with `to-tickets`

When you run `/to-tickets` on a change spec, keep its issue template and add the following.

- **Blocks.** The change spec's `Spec delta` holds the blocks (`D1`, `D2`…): the exact text to write in a context's functional spec, its glossary or the context map. Each ticket names, in *What to build*, the blocks it transcribes ("Transcribes D2 and D5", in the documents language). Each block goes to exactly one ticket. The template's rule against file paths spares block numbers: name them. Show each ticket's blocks in the breakdown you present.
- **Slicing rule.** Each ticket, merged alone after its blockers, leaves no user facing a half-delivered behaviour, and every user story of the change spec is delivered by at least one ticket. When the change spec cannot be sliced so without a flag it does not declare, say so and stop, publishing nothing: the change spec must be revised first.
- **A context without a functional spec**, new or existing: the ticket that transcribes the blocks opening its `SPEC.md` comes first in that context, as a blocker of every other ticket that touches it.
- **Each flag the change spec declares**: its gated tickets are those that deliver a part it gates. The first gated ticket, a blocker of every other gated ticket, transcribes the block that adds the gating sentence. The lift ticket removes the flag from the code, keeping the gated behaviour on, transcribes the block that removes the gating sentence, and is blocked by every gated ticket. When the flag outlives the change spec, lifted on a condition, the lift ticket states that condition too and stays open until it holds.
- **Publishing.** Create the label `context:<context>` for each context the change spec touches, when it is missing. For each context the change spec marks as existing, not adopted, also open an issue titled "Adopt <context>" in the documents language, labelled with the `needs-triage` role's label and `context:<context>`, saying that its functional spec describes only what this change touches, and to run `/adopt-context` to describe the rest.

### Stacked delivery with `implement-spec`

When you run `/implement-spec`, deliver the change spec as one stack of pull requests, one layer per ticket, instead of its integration branch. This replaces its steps 3, 4, 5, 7 and 8. The rest holds: the task graph, the frontier, implementer subagents in parallel in their own worktrees, `tdd`.

- **Launch.** One change spec per run. Its tickets are its open tickets labelled with the `ready-for-agent` role's label, or those the human names. Do not assign a ticket when it starts.
- **One stack.** One native stack per change spec: no integration branch, no merger subagent, no pull request for the whole change spec. Of `gh stack`, use `link` only, never `submit`, `sync`, `rebase` or `merge`. Create branches and push with `git`.
- **Reserved tickets.** A ticket is reserved when it touches a reserved zone, a path that only the main repository touches, the checkout the worktrees hang from. `docs/agents/run.md` declares the zones as globs. At launch, classify each ticket by matching against them the paths where the modules the change spec assigns it live in the code. A reserved ticket's implementer leaves the main repository with no changes when it hands back, pushed or stopped: its work is committed on its branch. A reserved ticket's draft layer is finished in the main repository too.
- **Main repository at launch.** When `docs/agents/run.md` declares a reserved zone, note the main repository's branch. If it has changes, show its changed files and ask the human what to do with them: discard them (offer this first), set them aside in a stash named after the change spec, or keep them and take no reserved ticket. Then, when it has no changes, bring its branch up to date: fast-forward it to its upstream (`git merge --ff-only`), and leave it as it is when it cannot be.
- **Start.** A ticket starts once all its blockers are pushed, in its own worktree, on a branch from the top of the stack (for the first layer, `origin/main`, fetched at launch). A reserved ticket starts in the main repository instead, one at a time, and only when the main repository has no changes: during the run, never touch a main repository with changes, and the reserved tickets are then not taken, nor their descendants.
- **A reserved zone found late.** An implementer in a worktree that finds it must touch a reserved zone hands back before touching it, with its work committed. Its ticket becomes reserved and resumes in the main repository on the same branch, once its worktree is removed: the ticket goes on, since this is none of the cases of `Stopping a ticket`.
- **Layer cycle.** Each implementer subagent runs its layer's whole cycle:
  1. build the ticket with `tdd`;
  2. review the layer alone, its diff against the layer below, with `code-review`, to which the `Code review` line joins `grid-review`;
  3. fix in the layer what the review raises, then tidy its commits as the git history policy says before the first push. Then wait for this layer's turn to push;
  4. rebase onto the current top of the stack: nothing of the layer is pushed yet, so `Git history` allows it. Rerun the tests, and `code-review` too when the rebase had conflicts;
  5. push, check with `git ls-remote` that the remote branch points at your local tip, then open a ready-for-review pull request whose base is the layer below (`main` for the first), and give it its points of attention;
  6. from the second layer on, link the stack with `gh stack link`, giving the pull request numbers from bottom to top so that it pushes nothing.
- **One push at a time.** Layers are pushed one at a time, in the order their tickets reach the end of step 3, which never puts a layer below one of its blockers. A pushed layer is never rewritten (`Git history`).
- **A single ticket** gives an ordinary pull request to `main`: the stack is born with the second layer.
- **Stopping a ticket.** Stop a ticket in four cases only:
  1. a block of the change spec cannot be transcribed as it stands, or the code shows that the change spec is wrong;
  2. an ADR or a constraint of the change spec cannot be held;
  3. the tests still fail after three attempts at fixing them;
  4. a human action is needed: an access, an account, a secret.

  Comment on the stopped ticket with the question and what was tried, and swap its `ready-for-agent` role's label, if it has one, for the `needs-info` role's. Its descendants wait; the other tickets go on.
- **Draft layer.** A stopped ticket's partial work comes last. It waits until every other ticket the run starts is pushed or stopped, tidies its commits, then runs steps 4 to 6 of the layer cycle, opening a draft pull request without `Closes`; its review waits for the relaunch. Several stopped tickets give as many draft layers, one above the other. Only a draft layer stacks above a draft layer, so merging the stack stops below the lowest one.
- **Relaunch.** On a change spec whose stack is still open, first finish each draft layer, from the bottom up, whatever its ticket's label. The layer is pushed, so it changes by added commits only (`Git history`):
  1. when the layers below it have moved, merge its parent into it: `main` once the human has merged them, since the finalization rewrote them, or the lower draft layer once that one has gained commits;
  2. run steps 1 to 3 of the layer cycle, without tidying;
  3. push, check with `git ls-remote` that the remote branch points at your local tip, mark its pull request ready for review, give it the points of attention of the added commits, complete its *To settle* and *Manual checks*, and add `Closes #<ticket>` to its body.

  The following tickets then stack on top. When the whole stack has been merged, start a new stack from `main`.
- **Pull request body.** The template of `pr`, plus a *To settle* section and a *Manual checks* section, each titled in the documents language. *Manual checks* lists what the human checks by hand: what neither the tests nor the review prove. Both sections are lists of checkboxes, `- [ ] <text>`, one per decision to settle and per manual check: a checked box marks a decision accepted, or a manual check done. The body ends with `Closes #<ticket>`, except in a draft layer: from the start in the first layer, and in the others only once `gh stack link` has run, since GitHub ignores closing keywords in a pull request based on another branch than `main` outside a stack.
- **Points of attention.** A point of attention is a place in the diff where the reviewer, reading it alone, could miss something or disagree: a non-obvious choice, a fragile spot, a departure from the change spec's design, an assumption made for want of information. A routine decision, or what the tests prove, is none. Rank them from the most to the least important, without a cap.
  - When your instructions have you act on GitHub under an identity of your own, distinct from the human's, post them under it: one review with the `COMMENT` event, one comment per point on its line, each opening with the mark `🤖` and its rank (`🤖 1/4`), the mark by which the agent's skills tell its messages from those of the humans. The pull request's author is then you, which tells your comments from those of its reviewers.
  - Otherwise, they form a *Points of attention* section of the body, titled in the documents language, in rank order, each with a permalink to its line at the layer's tip.
- **To settle.** A decision the implementer took without the human, and submits to them: each with its reason and what it costs if it is wrong. Approving the pull request settles it. A decision that would meet the criteria of an ADR (`domain-modeling`) comes with an ADR proposal. A half-delivered behaviour found during the run is to settle too, as "do not merge without <ticket>", and the ticket carries on. A decision that is neither a point of attention nor to settle is recorded in its commit message alone.
- **Departing from the design.** An implementer may depart from the change spec's design, as a point of attention. When the departure touches what a later ticket depends on, it also corrects the design in the change spec, where later implementers read it.
- **Off the ticket.** A drift spotted outside the ticket becomes at once an issue, as the `Drift` section of `docs/agents/triage-labels.md` says, and the pull request cites it. The layer keeps to its ticket: the issue is worked after the run.
- **Main repository at the end.** When you noted its branch at launch, switch it back to that branch, and apply the stash set aside then, if any, dropping it once applied. When it has changes by then, touch nothing.
- **Report.** End the run with one comment on the change spec, giving:
  - the stack, by the link `gh stack link` prints (a single ticket's pull request, by its own link), and each layer: its ticket's title and its pull request's link;
  - each decision to settle, with its layer, and the manual checks to make;
  - each layer with many points of attention, beyond about five: its ticket was likely too big, or underspecified;
  - the stopped tickets: each one's question and its draft layer's link;
  - each ticket not taken, with its reason, and its branch when it holds work;
  - when the main repository was left with changes at the end: the branch it is on, and the stash that holds the changes set aside at launch, if any;
  - last, the command `/guided-review <top pull request>`, to run in a new session.

  Your final message points at that comment.

### Stacked delivery with `implement`

When you run `/implement` with two or more ticket references, deliver those tickets as one stack of pull requests, one layer per ticket, as ``Stacked delivery with `implement-spec` `` says, instead of working them in the session and committing them to the current branch. This replaces `/implement`'s last step and its single agent; the rest of `/implement` holds: each ticket's title stated before starting, `tdd`, `code-review`. With a single ticket, a spec or a description, this section does not apply, and `/implement` runs as it is.

- **One implementer per ticket.** Each ticket is built by its own implementer subagent, which runs the whole layer cycle in its own worktree; you implement nothing in the session. A reserved ticket, one that touches a zone `docs/agents/run.md` declares, runs in the main repository instead, as ``Stacked delivery with `implement-spec` `` says. A stash set aside at launch is named after the run's ticket numbers, since there is no change spec to name it after.
- **Launch.** The run's tickets are those the human names, whatever their label. Do not assign a ticket when it starts. Not taken, each with its reason, given in the documents language:
  - a closed ticket;
  - a ticket whose parent is a change spec: reason "`/implement-spec`";
  - a ticket that needs a change spec, because its fix would change a rule of a functional spec, a glossary or the context map, which only the blocks of a change spec change: reason "needs a change spec". A violation, whose fix brings the code back to its functional spec, is taken;
  - a ticket natively blocked by an open ticket outside the run, and the descendants of every ticket not taken.
- **Exploration.** At launch, an exploration subagent, the optional step of `/implement-spec`, mandatory here, reads each ticket and the code it targets, and gives for each one the modules it will touch, what its fix needs, and whether it needs a change spec.
- **Task graph.** Build the run's task graph so:
  - the native blockers between the run's tickets hold;
  - a "needs" blocker, inferred: A blocks B when B's fix builds on A's, without which B does not build or its tests fail;
  - a "same code" blocker, inferred: of two tickets that touch the same module, the one the human named first blocks the other, which lies on top of it instead of rebasing in conflict;
  - an inferred blocker that would contradict a native one, or close a cycle, is dropped.

  Do not write the graph on GitHub: the stack's order keeps its result, and a stopped ticket's comment what waits on it.
- **Show it, without waiting.** At launch, show the graph, each inferred blocker with its kind and its reason, and the tickets not taken, then start the frontier, the tickets with no blocker left, without waiting for an answer. A human who wants another order interrupts you, or declares native blockers and relaunches.
- **Read otherwise.** These clauses of ``Stacked delivery with `implement-spec` `` read otherwise, each named by its title; every other clause holds as it stands:
  - **`Launch`**: replaced by this section's `Launch` and `Task graph`;
  - **`One stack`**: one native stack per run;
  - **`Reserved tickets`**: the modules the exploration gives a ticket stand for those the change spec assigns it;
  - **`Stopping a ticket`**: case 1, the change spec's, reads: the ticket cannot be done as it is written, the code or a functional spec shows it wrong, or it turns out to need a change spec; case 2, the ADR's, reads: an ADR cannot be held. The stopped ticket's comment also lists each descendant waiting on it, with its blocker's kind and reason;
  - **`Departing from the design`**: depart from the ticket's text, as a point of attention; there is no design to correct;
  - **`Draft layer`**: its body names its ticket without a closing keyword, and once it is open, comment its link on the stopped ticket: that is how the relaunch finds it;
  - **`Relaunch`**: when a ticket the human names has an open draft layer, finish that layer first, as the clause says, then stack the other tickets on top; otherwise, start a new stack from `main`;
  - **`Report`**: your final message in the session, since no change spec can carry it, with the inferred blockers and their reasons besides. The decisions to settle and the manual checks stay in the pull requests too, and a stopped ticket's question in its comment.

### Autonomous triage with `triage`

When you run `/triage`, however the request is worded, triage on your own, without waiting for the human. This replaces what `/triage` leaves to the human: picking from the buckets, deciding after your recommendation, settling a conflict or an unusual transition of states, and being grilled on a request that needs fleshing out. Its quick state override ("move #42 to ready-for-agent") still applies as it stands. The states and categories below are triage roles, whose labels `docs/agents/triage-labels.md` gives.

- **Which tickets.** The tickets the human names. Without any, every ticket in the three buckets `/triage` shows as needing attention: the unlabelled tickets, those in `needs-triage`, and those in `needs-info` with a reply since the last triage notes.
- **What holds.** For each ticket, `/triage`'s checks: gather its context, search for an existing implementation by domain concept, read `.out-of-scope/`, and verify the claim (reproduce the bug, run the relevant tests). Then apply the outcome as `/triage` does, within the rules below.
- **Decide on what is written.** A state rests only on written sources: the ticket and its comments, the code, a functional spec, a glossary, an ADR, `.out-of-scope/`. When deciding would take a preference of the human's written in none of them, the ticket goes to `needs-info`. These cases go there in any event:
  - a bug you cannot reproduce, or whose report lacks the details to try;
  - a gap, a behaviour of the code that no functional spec describes: ask whether it is wanted, and leave it without a category, as the `Drift` section of `docs/agents/triage-labels.md` says;
  - written sources that contradict each other;
  - a conflict of state roles, or a transition `/triage` would flag as unusual: ask what `/triage` would have asked.

  A ticket that would have needed grilling goes to `needs-info` too, and the questions of the grilling become those of its notes.
- **`needs-info` notes.** `/triage`'s template, its questions specific and addressed to the human, without mentioning anyone: the author of a drift issue is often the agent itself, and triaging every bucket would otherwise send a notification per ticket.
- **`wontfix`** only for a ticket already implemented, pointing at where, or one that matches an existing entry of `.out-of-scope/`. A new rejection is a product decision: `needs-info`, asking whether to reject it.
- **Beyond a ticket.** A ticket that needs a change spec, as the `Launch` clause of ``Stacked delivery with `implement` `` defines it, goes to `ready-for-human`. Its comment says why, and points at the flow: `/grill-with-docs`, or `/wayfinder` when the change does not fit in one session, then `/to-spec`; say which of the two seems to fit. A violation stays a ticket for the agent.
- **Every ticket leaves decided**: with one category and a decided state, or in `needs-info`; none stays in `needs-triage`.
- **Your writes** are labels, comments and closed issues, on the issue tracker only: the repository stays as it is, with no block, functional spec, glossary, context map, ADR or `.out-of-scope/` entry.
- **Report.** Each triaged ticket gets its comment, opening with `/triage`'s disclaimer. End the session with one table: ticket, category, state, and the reason in one line, the `needs-info` tickets first.

### Domain docs through the change spec

The domain docs a grilling settles, the terms of the glossaries, functional specs and context map, and the ADRs, are born in a change spec only. This section completes the `Change spec` instructions and ``Slicing with `to-tickets` ``, which stay as they are: the whole format of a change spec, and of its slicing, is theirs and this section's together.

- **During a grilling**, whichever skill runs it (`/grill-with-docs`, a grilling ticket of `/wayfinder`), `domain-modeling` still challenges the terms, discusses scenarios and offers ADRs on its three criteria. What it settles stays in the conversation: this replaces its step that updates the glossary inline: the grilling leaves the repository as it found it, with no `GLOSSARY.md`, `GLOSSARY-MAP.md`, `SPEC.md` or ADR written.
- **At the end of a grilling**, list the terms and the ADRs it settled, and recall that only `/to-spec` writes them. A grilling ticket of `/wayfinder` carries this list in the comment that resolves it, where `/to-spec` rereads it, even in another session. After any other grilling, `/grill-with-docs` first among them, the list stays in the conversation, where `/to-spec` takes it up.
- **`/to-spec`** turns the settled terms into blocks of the `Spec delta`, on the glossary of their context, as the `Change spec` instructions say. It adds an `ADRs` section, right after `Spec delta`: for each new ADR, its title and its full text in the format of `domain-modeling`, without a number; for each amended ADR, its number, its file, and the exact change of its text in a `diff` fence, like a block. With no ADR, the section says `none`, and why.
- **Review.** At the `Review` step of the `Change spec` instructions, show the `ADRs` section in full right after the blocks. The change spec is published only once the human has accepted its ADRs.
- **`/to-tickets`** gives each ADR, new or amended, to exactly one ticket: the first whose code applies the decision, or the first of the slicing when no code applies it. The ticket names it in *What to build* ("Writes the ADR “…”", "Amends ADR 0004", in the documents language), and the breakdown you present shows each ticket's ADRs beside its blocks.
- **The ticket** writes the ADR in its layer, as the `ADRs` section gives it. A new ADR takes the number after the last ADR of its layer's base. At the rebase step of the `Layer cycle` of ``Stacked delivery with `implement-spec` ``, when a layer pushed meanwhile took that number, renumber the ADR, and every mention of its number in the layer.
- **Outside a change spec**, nothing changes: an adoption writes in its pull request the ADRs the human accepted, and a layer's decision to settle comes with an ADR proposal when it meets the criteria of one.
