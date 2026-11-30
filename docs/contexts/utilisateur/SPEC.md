# utilisateur

## Boundary

Ce contexte porte l'utilisateur : ce qui fait d'une personne un utilisateur, le
rôle d'administrateur, et le profil d'un utilisateur.

Ce qui dépend d'un monde n'appartient pas à ce contexte : de quels mondes un
utilisateur est membre, et comment il le devient (`monde`). Ce qu'un utilisateur
peut faire sur une session n'appartient pas non plus à ce contexte (`session`). Le rôle du premier
administrateur est donné par l'exploitant, hors de Beacon (`infrastructure`).

Il parle au fournisseur d'identité par lequel une personne se connecte.

La forme de l'interface appartient à `.impeccable/DIRECTION.md`.

## Becoming a user

Une personne devient utilisateur en se connectant.

Une personne qui n'est pas connectée ne peut que se connecter, qu'elle soit déjà
utilisateur ou non.

Quand le système ne peut pas lire ce qu'il sait d'un utilisateur, l'écran le
dit, au lieu de le traiter comme une personne qui n'est pas utilisateur.

## Administrators

Administrateur est le seul rôle qu'un utilisateur peut porter.

Seul un administrateur donne ou retire le rôle d'administrateur.

Le rôle d'administrateur se donne et se retire depuis Beacon.

Le premier administrateur fait exception : l'exploitant lui donne le rôle, hors
de Beacon.

Le dernier administrateur ne perd jamais son rôle.

Un rôle retiré cesse d'agir dès la décision suivante, sans que l'utilisateur ait
à se reconnecter.

## User profile

Un profil n'est lu que par son utilisateur et par les administrateurs.

Le compte Steam est demandé à l'utilisateur dès sa première connexion.

Déclarer un compte Steam n'est pas obligatoire.

Rien ne vérifie le compte Steam déclaré.
