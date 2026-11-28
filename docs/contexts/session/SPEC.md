# session

## Boundary

Ce contexte couvre la session et le jeu qu'elle fait tourner : une session
s'ouvre sur un monde, se rejoint, se prolonge et se ferme.

Il ne couvre ni le monde et ses sauvegardes (`monde`), ni les utilisateurs
(`utilisateur`), ni ce qui se déclare une fois et reste (`infrastructure`).

Il parle à l'hébergeur, chez qui naissent les serveurs de jeu, et à l'éditeur
de chaque jeu, dont il lit la version publiée.

La forme de l'interface appartient à `.impeccable/DIRECTION.md`.

## Opening a session

Seuls les membres d'un monde et les administrateurs peuvent ouvrir une session
sur ce monde.

Le jeu d'une session est celui de son monde, et ne se choisit pas.

Une session a une heure de fermeture dès son ouverture : la durée d'une
session plus tard.

Un monde n'a jamais deux sessions en cours à la fois.

Une session ne fait naître qu'un seul serveur de jeu, même quand son ouverture
est demandée deux fois.

Qui ouvre une session sur un monde qui en a déjà une en cours apprend qu'elle
existe.

Quand la copie d'un jeu était en retard la dernière fois que le système a lu
la version que l'éditeur de ce jeu publie, et qu'elle n'a pas été remplacée
depuis, l'écran d'un monde hors service de ce jeu dit, à la place d'offrir
d'ouvrir une session, que le jeu attend que sa copie soit remplacée.

Le nombre de mondes qui tournent en même temps n'a aucun plafond.

Une session ouvre le monde sur sa dernière sauvegarde, quelle qu'ait été la
cause de la fermeture de la précédente.

Une mise en place commence par une vérification préalable, avant qu'aucun
serveur de jeu soit créé.

Une mise en place qui aboutit traverse quatre étapes : le serveur se réveille,
le jeu est installé, le monde est restauré, le jeu démarre. Le réveil du
serveur commence quand la vérification préalable a réussi et le démarrage du
jeu vient en dernier ; l'ordre des deux autres dépend du jeu de la session.

Pendant la mise en place, l'écran affiche l'étape en cours, son rang sur quatre
et l'heure à laquelle cette étape a commencé.

Exception : pendant la vérification préalable, l'écran affiche qu'elle est en
cours, et aucune étape.

L'écran affiche l'avancement quand le serveur de jeu en déclare un.

L'écran affiche l'activité de l'étape en cours quand le serveur de jeu en
déclare une.

Pendant la mise en place, l'écran annonce une fourchette de disponibilité,
jamais une heure unique ni une durée.

Exception : tant que le jeu de la session compte moins de deux mises en place
abouties, l'écran n'annonce aucune fourchette.

La fourchette de disponibilité se tire des cinq dernières mises en place
abouties du jeu de la session, ou de toutes s'il y en a moins de cinq, sans
distinguer les mondes ni les gabarits. Elle va de l'ouverture de la session
plus la durée de la plus courte, à cette ouverture plus la durée de la plus
longue.

La durée d'une mise en place aboutie va de l'ouverture de sa session à son
passage en service.

Quand les deux heures de la fourchette tombent dans la même minute, l'écran
annonce la minute suivante pour la plus tardive.

Quand l'hébergeur refuse une mise en place, l'écran dit ce qu'il a répondu.

Une mise en place qui n'aboutit pas est abandonnée.

Exception : la mise en place d'une session qu'on ferme pendant sa vérification
préalable n'est pas abandonnée, quelle que soit l'issue de cette vérification.

Une mise en place est abandonnée dès que le serveur de jeu déclare qu'il ne
peut pas la finir.

Une mise en place est abandonnée dès que sa vérification préalable échoue,
sauf celle d'une session qu'on a fermée pendant cette vérification.

Une mise en place n'est abandonnée qu'une fois.

La vérification préalable d'une session dont le jeu passe par une copie
n'échoue que dans deux cas : quand cette copie est en retard, et quand le
système ne peut pas lire la version que l'éditeur du jeu publie.

La vérification préalable d'une session dont le jeu ne passe pas par une copie
réussit.

Après l'abandon d'une mise en place, et jusqu'à l'ouverture suivante d'une
session sur le même monde, l'écran affiche l'étape à laquelle elle s'est
arrêtée et l'heure de l'abandon.

Exception : après une mise en place abandonnée à sa vérification préalable,
l'écran affiche, à la place de l'étape, la vérification préalable et celui de
ses deux cas d'échec qui s'est produit.

Après l'abandon d'une mise en place, l'écran dit si réessayer peut aboutir.

Le gabarit est le même pour tous les mondes, et seul un administrateur le
change.

## Seeing a session

Seuls les membres d'un monde et les administrateurs voient sa session en cours,
et ce que l'écran affiche de sa dernière mise en place quand elle a été
abandonnée.

Quand l'état d'une session ne peut pas être lu, l'écran le dit et n'en affiche
aucun.

## Joining

Le point de jonction d'une session donne tous les moyens de rejoindre que son
jeu offre.

Une session n'entre en service qu'une fois son point de jonction publié.

Le point de jonction ne s'affiche que pour une session en service.

Un point de jonction qui ne désigne pas le monde ouvert n'est jamais publié, et
la mise en place est abandonnée.

Un point de jonction incomplet ne s'affiche pas.

Le point de jonction ne montre jamais un moyen de rejoindre qui désigne un
autre serveur que celui de la session.

Deux mondes n'ont jamais le même nom d'hôte.

## Extending a session

Seuls les membres d'un monde et les administrateurs peuvent prolonger sa
session.

Seule une session en service se prolonge.

Une prolongation repousse l'heure de fermeture du pas de prolongation.

Une prolongation n'est possible que pendant la fenêtre de prolongation.

Hors de cette fenêtre, l'écran dit pourquoi prolonger est impossible.

L'écran annonce à l'avance l'instant où la fenêtre de prolongation s'ouvre.

Le nombre de prolongations d'une session n'a aucun plafond.

Deux prolongations demandées au même instant n'en font qu'une.

La durée d'une session, le pas et la fenêtre de prolongation sont les mêmes
pour tous les mondes, et seul un administrateur les change.

## Closing a session

Seuls les membres d'un monde et les administrateurs peuvent fermer sa session,
y compris celle qu'un autre a ouverte.

Une session dont l'heure de fermeture est passée se ferme sans que personne ait
à agir.

Une session qu'on ferme pendant sa vérification préalable cesse d'être en
cours dès que celle-ci se termine : sa mise en place s'arrête là, et aucun
serveur de jeu n'est créé pour elle.

Une session qu'on ferme avant que sa vérification préalable ait commencé cesse
aussitôt d'être en cours, et aucun serveur de jeu n'est créé pour elle.

Une session qui se ferme s'arrête sur une sauvegarde de fin de session avant que
son serveur de jeu disparaisse.

Une fermeture qui n'aboutit pas est forcée.

Exception : une fermeture forcée détruit le serveur de jeu sans attendre la
sauvegarde de fin de session.

Aucun serveur de jeu ne coûte hors d'une session en cours.

## The life of a session

```mermaid
stateDiagram-v2
    [*] --> IDLE : le monde existe, aucune session
    IDLE --> PROVISIONING : on ouvre une session
    PROVISIONING --> RUNNING : on peut rejoindre le monde dans le jeu
    RUNNING --> STOPPING : on la ferme, ou son heure de fermeture passe
    PROVISIONING --> STOPPING : on la ferme
    STOPPING --> IDLE : le serveur a disparu
    STOPPING --> IDLE : la vérification préalable est terminée, et aucun serveur n'a été créé
    PROVISIONING --> IDLE : la mise en place a échoué, mais rien ne subsiste
    RUNNING --> IDLE : le serveur a disparu chez l'hébergeur
    PROVISIONING --> FAILED : échec, et le système ne peut pas garantir que rien ne subsiste
    RUNNING --> FAILED : la destruction a été refusée
    STOPPING --> FAILED : la destruction a été refusée
    FAILED --> IDLE : plus rien ne subsiste
```

Seul le système fait passer une session en service, hors service ou bloquée, sur
ce qu'il constate.

Aucun état d'une session n'est sans issue.

Le système retente de détruire ce qui subsiste d'une session bloquée, jusqu'à
ce qu'il n'en reste rien.

Une session bloquée qui revient hors service garde visible la réponse de
l'hébergeur.

## Running a game

Beacon fait tourner chaque jeu tel que son éditeur le publie.

Un serveur de jeu démarre avec les admins en jeu que son monde désigne.

Ce qu'un serveur de jeu sait de ses admins en jeu ne passe pas d'une session à
la suivante.
