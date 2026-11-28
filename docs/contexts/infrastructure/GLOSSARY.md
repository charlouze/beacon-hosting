# Infrastructure

Le compte sur lequel Beacon tourne : sa déclaration, son provisionnement,
sa reconstruction, la mise en production et les alertes qui préviennent
l'exploitant.

## Language

**compte** :
Les ressources de Beacon chez ses fournisseurs qui survivent à toutes les
sessions.
_Code_ : —

**contenu** :
Ce qui s'écrit dans une ressource du compte pendant que le système tourne.
_Code_ : —

**déclaration du compte** :
Ce que le compte doit porter, écrit dans le dépôt.
_Code_ : `WANTED`

**écart** :
Ce que la déclaration demande et que le compte ne porte pas, ou dont un attribut
déclaré diffère.
_Code_ : `gap`

**exploitant** :
La personne qui détient les accès au compte.
_Code_ : `operator`

**mise en production** :
La publication, sur le système en service, de ce que le dépôt contient.
_Code_ : `deploy`

**provisionnement** :
Ce que l'exploitant lance pour combler l'écart.
_Code_ : `deploy-setup`
_Avoid_ : mise en place

**secret** :
Une valeur d'accès que le système présente à un fournisseur.
_Code_ : —

**surveillance** :
Ce qui tient les garanties d'une session sans que personne agisse.
_Code_ : `watchdog`

## Borrowed

**session** (owned by [Session](../session/GLOSSARY.md)) :
Une partie ouverte, qui promet des garanties.
_Code_ : `Session`

**serveur de jeu** (owned by [Session](../session/GLOSSARY.md)) :
Ce qu'une session fait naître chez un fournisseur ; il lance une image que
Beacon construit.
_Code_ : `HostedServer`

**réglages** (owned by [Session](../session/GLOSSARY.md)) :
Les valeurs qu'un administrateur change dans `session` ; ce contexte ne les
connaît pas une à une.
_Code_ : `SessionSettings`

**utilisateur** (owned by [Utilisateur](../utilisateur/GLOSSARY.md)) :
Une personne qui s'est connectée à Beacon.
_Code_ : `User`
