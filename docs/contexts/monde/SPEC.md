# monde

## Boundary

Ce contexte couvre le monde : ce qu'un groupe partage et qui survit aux
sessions. Il couvre sa création, son identité, ses membres et la façon d'y
entrer, ses sauvegardes, ce qu'il laisse voir et qui peut agir dessus.

Il ne couvre ni ce qui naît et meurt avec une session, ni les jeux et ce qu'il
faut pour les faire tourner (`session`), ni les utilisateurs et ce qu'on lit
d'eux (`utilisateur`), ni la déclaration du compte et le déploiement
(`infrastructure`), ni la forme de l'interface (`.impeccable/DIRECTION.md`).

Il parle au stockage où vivent les sauvegardes.

## A world's identity and lifetime

Seul l'exploitant crée un monde.

Un monde naît sans membre, avec un code d'invitation.

Créer un monde rend son lien d'invitation.

Créer un monde qui existe déjà ne change rien de lui.

Créer un monde qui existe déjà avec un autre jeu est refusé.

Un monde dont le jeu ne crée pas son monde ne naît qu'avec sa sauvegarde
déposée.

L'identifiant d'un monde et son jeu sont fixés à sa création, et rien ne les
change ensuite.

Les membres d'un monde et les administrateurs peuvent le renommer.

Rien dans le système ne supprime un monde.

## Belonging to a world

On ne devient membre d'un monde qu'en présentant son code d'invitation.

Inviter quelqu'un ne demande pas de connaître son identité dans le système.

Un code mis hors d'usage et un code faux produisent le même refus.

Un lien d'invitation suivi avant de se connecter mène, une fois connecté, à son
monde.

Les membres d'un monde et les administrateurs peuvent régénérer son code, ce qui
met hors d'usage tous les liens qui portaient l'ancien.

Un membre peut quitter un monde.

Seul un administrateur retire un membre d'un monde.

Seuls les membres d'un monde et les administrateurs voient son nom, son jeu,
ses membres et son code d'invitation.

Un utilisateur qui n'est ni membre d'un monde ni administrateur n'apprend rien
de ce monde, pas même qu'il existe.

La liste des mondes d'un utilisateur ne montre que ceux dont il est membre, même
quand il est administrateur.

Les admins en jeu d'un monde sont ses membres qui ont déclaré leur compte Steam,
et eux seuls.

## A world's saves

Une sauvegarde appartient à un seul monde.

Une sauvegarde n'en remplace jamais une autre.

Une sauvegarde n'est jamais modifiée.

Une sauvegarde automatique est supprimée sept jours après avoir été produite.
Exception : elle n'est pas supprimée tant qu'elle est la dernière sauvegarde de
son monde.

Une sauvegarde de fin de session ou déposée n'est jamais supprimée.

## Depositing a save

Seul l'exploitant dépose une sauvegarde dans un monde.

Un dépôt n'a lieu qu'après une confirmation explicite qui nomme le monde et
montre sa dernière sauvegarde, que la sauvegarde déposée va devancer.

Déposer une sauvegarde dans un monde existant ne change ni son nom ni son code
d'invitation.

Un dépôt refuse une sauvegarde que le jeu du monde n'ouvrirait pas comme ce
monde.

## Retrieving a save

Seul l'exploitant récupère une sauvegarde.

L'exploitant consulte l'historique des sauvegardes d'un monde sans en récupérer
aucune.

Une récupération dit quelle sauvegarde elle rend.

Récupérer une sauvegarde rend par défaut la dernière d'un monde, et à la demande
n'importe laquelle.
