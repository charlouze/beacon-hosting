# Monde

Ce qu'un groupe partage et qui survit à ses sessions : son identité, ses
membres et ses sauvegardes.

## Language

### Le monde

**monde** :
Ce qu'un groupe partage et qui survit à ses sessions.
_Code_ : `World`

**identifiant du monde** :
Ce qui fait qu'un monde est celui-là et pas un autre.
_Code_ : `worldId`

**nom du monde** :
Ce sous quoi ses membres reconnaissent un monde.
_Code_ : `name`

**créer un monde** :
Faire exister un monde dans Beacon.
_Code_ : `create`

### L'appartenance

**membre** :
Un utilisateur qui appartient à un monde.
_Avoid_ : joueur
_Code_ : `Member`

**code d'invitation** :
La valeur qui fait entrer dans un monde, porté par le lien qu'on s'envoie.
_Code_ : `inviteCode`, affiché `Invite link`

**entrer dans un monde** :
Présenter le code d'un monde pour en devenir membre.
_Code_ : `join`

**quitter un monde** :
Cesser d'être membre d'un monde.
_Code_ : `leave`

**admin en jeu** :
Un membre à qui le jeu de son monde permet de commander la partie.
_Code_ : `adminSteamIds`

### Les sauvegardes

**sauvegarde** :
L'état d'un monde à un instant.
_Code_ : `Save`

**sauvegarde automatique** :
Une sauvegarde produite pendant une session, à la cadence du jeu.
_Code_ : `auto`

**sauvegarde de fin de session** :
La sauvegarde produite quand une session se ferme.
_Code_ : `pre-shutdown`

**sauvegarde déposée** :
Une sauvegarde ajoutée à un monde par un dépôt.
_Code_ : `deposited`

**dernière sauvegarde** :
La sauvegarde arrivée le plus récemment dans son monde, produite par une session
ou déposée.
_Code_ : `newestSave`

**déposer une sauvegarde** :
Ajouter à un monde une sauvegarde venue d'ailleurs.
_Code_ : `deposit`

**récupérer une sauvegarde** :
Ressortir une sauvegarde d'un monde hors du système.
_Code_ : `retrieve`

## Borrowed

**jeu** (owned by [Session](../session/GLOSSARY.md)) :
Le jeu d'un monde, qui ouvre les sauvegardes de ce monde et fixe la cadence de
ses sauvegardes automatiques.
_Code_ : `Game`

**session** (owned by [Session](../session/GLOSSARY.md)) :
Ce qui s'ouvre sur un monde et y produit des sauvegardes jusqu'à sa fin.
_Code_ : `Session`

**utilisateur** (owned by [Utilisateur](../utilisateur/GLOSSARY.md)) :
Une personne qui s'est connectée à Beacon.
_Code_ : `User`

**exploitant** (owned by [Infrastructure](../infrastructure/GLOSSARY.md)) :
La personne qui détient les accès au compte ; ce contexte n'en connaît que ce
qu'elle seule fait sur un monde.
_Code_ : `operator`

**administrateur** (owned by [Utilisateur](../utilisateur/GLOSSARY.md)) :
Un utilisateur qui a ce rôle dans Beacon.
_Code_ : `admin`

**compte Steam** (owned by [Utilisateur](../utilisateur/GLOSSARY.md)) :
Le compte Steam qu'un utilisateur déclare, désigné par son identifiant.
_Code_ : `steamId`
