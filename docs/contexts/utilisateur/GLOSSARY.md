# Utilisateur

La personne qui s'est connectée à Beacon, le rôle d'administrateur qu'elle peut porter,
et son profil.

## Language

**utilisateur** :
Une personne qui s'est connectée à Beacon.
_Code_ : `User`

**administrateur** :
Un utilisateur qui porte le rôle d'administrateur.
_Code_ : `admin`

**profil** :
Le nom et le compte Steam d'un utilisateur.
_Code_ : les champs `name` et `steamId` de `User`

**compte Steam** :
Le compte Steam qu'un utilisateur déclare, désigné par son identifiant.
_Code_ : `steamId`

## Borrowed

**exploitant** (owned by [Infrastructure](../infrastructure/GLOSSARY.md)) :
La personne qui détient le compte d'hébergement ; ce contexte n'en connaît que
le rôle qu'elle donne au premier administrateur.
_Code_ : `operator`
