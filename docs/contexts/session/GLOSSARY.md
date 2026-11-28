# Session

Une partie ouverte sur un monde, de son ouverture à sa fermeture, et tout ce
qui fait qu'un serveur de jeu tourne et qu'on le rejoint.

## Language

### La session

**session** :
Une partie ouverte sur un monde, en cours de son ouverture à la disparition de
son serveur ou, quand aucun serveur n'a été créé, à la fin de sa mise en place.
_Code_ : `Session`

**serveur de jeu** :
Ce qu'une session fait naître chez l'hébergeur, qui fait tourner le jeu et
qu'on rejoint.
_Code_ : `HostedServer`

**heure de fermeture** :
L'instant auquel une session se ferme.
_Code_ : `Deadline`, affiché `Closes at`

**ouvrir une session** :
La faire naître sur un monde.
_Code_ : `opening`

**prolonger** :
Repousser l'heure de fermeture d'une session.
_Code_ : `extend`

**fermer** :
Demander qu'une session se ferme avant son heure de fermeture.
_Code_ : `requestStop`

### Les réglages

**durée d'une session** :
Ce qui sépare l'ouverture d'une session de sa première heure de fermeture.
_Code_ : `sessionDurationMs`

**pas de prolongation** :
Ce dont une prolongation repousse l'heure de fermeture.
_Code_ : `extensionStepMs`

**fenêtre de prolongation** :
Le temps, avant l'heure de fermeture, pendant lequel prolonger est possible.
_Code_ : `extensionWindowMs`

**gabarit** :
Le calibre du serveur de jeu.
_Code_ : `InstanceSize`

**réglages** :
La durée d'une session, le pas et la fenêtre de prolongation, et le gabarit.
_Code_ : `SessionSettings`

### Le jeu

**jeu** :
Un jeu que Beacon sait faire tourner, désigné par son identité.
_Code_ : `Game`

**version d'un jeu** :
Ce qui identifie une publication d'un jeu par son éditeur.
_Code_ : `GameVersion`

**copie du jeu** :
Les fichiers d'un jeu, à l'une de ses versions, que Beacon garde pour ses
serveurs de jeu.
_Code_ : `GameCopy`

**copie en retard** :
Une copie du jeu qui manque, ou qui n'est pas à la version que l'éditeur du jeu
publie.
_Code_ : `behind`

**point de jonction** :
Les moyens de rejoindre le serveur d'une session.
_Code_ : `JoinInfo`, affiché `How to join`

### La mise en place

**mise en place** :
Ce qu'une session traverse entre son ouverture et son passage en service.
_Code_ : `setup`

**vérification préalable** :
Ce que le système vérifie d'une session avant de créer son serveur de jeu.
_Code_ : `preflight`

**étape** :
L'une des quatre parties d'une mise en place qui suivent sa vérification
préalable.
_Code_ : `SetupStep`

**activité** :
Ce qu'un serveur de jeu fait à l'intérieur d'une étape.
_Code_ : `SetupActivity`

**avancement** :
La part déjà faite de l'activité en cours, ou de l'étape quand elle n'en a pas,
en pourcentage.
_Code_ : `SetupProgress`

**fourchette de disponibilité** :
Les deux heures entre lesquelles le serveur devrait devenir joignable.
_Code_ : `readyWindow`, affiché `Ready between`

**réponse de l'hébergeur** :
Ce que l'hébergeur a répondu quand la dernière session a échoué.
_Code_ : `lastError`, affiché `What the host said`

### Les états

**hors service** :
Le monde n'a aucune session en cours.
_Code_ : `IDLE`, affiché `Out of service`

**en préparation** :
La session se met en place.
_Code_ : `PROVISIONING`, affiché `Preparing`

**en service** :
On peut rejoindre le monde dans le jeu.
_Code_ : `RUNNING`, affiché `In service`

**en fermeture** :
La session a commencé à se fermer, et n'a pas encore cessé d'être en cours.
_Code_ : `STOPPING`, affiché `Closing`

**bloqué** :
Le système n'a pas pu garantir que rien ne subsiste de la session.
_Code_ : `FAILED`, affiché `Not cleared`

## Borrowed

**monde** (owned by [Monde](../monde/GLOSSARY.md)) :
Ce sur quoi une session s'ouvre : une identité, un jeu, un nom et des membres.
_Code_ : `World`

**dernière sauvegarde** (owned by [Monde](../monde/GLOSSARY.md)) :
La sauvegarde arrivée le plus récemment dans son monde.
_Code_ : `newestSave`

**sauvegarde de fin de session** (owned by [Monde](../monde/GLOSSARY.md)) :
La sauvegarde produite quand une session se ferme.
_Code_ : `pre-shutdown`

**membre** (owned by [Monde](../monde/GLOSSARY.md)) :
Un utilisateur qui appartient à un monde ; ce contexte n'en connaît que le droit
d'agir sur la session de ce monde.
_Code_ : `Member`

**admin en jeu** (owned by [Monde](../monde/GLOSSARY.md)) :
Un membre à qui le jeu de son monde permet de commander la partie.
_Code_ : `adminSteamIds`

**administrateur** (owned by [Utilisateur](../utilisateur/GLOSSARY.md)) :
Un utilisateur qui a ce rôle dans Beacon, qu'il soit membre d'un monde ou non.
_Code_ : `admin`
