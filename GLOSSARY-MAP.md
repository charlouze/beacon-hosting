# Glossary Map

## Contexts

- [Session](./docs/contexts/session/GLOSSARY.md) (cœur) : ouvre une session sur un monde, la fait rejoindre, prolonger et fermer, et fait tourner son jeu
- [Monde](./docs/contexts/monde/GLOSSARY.md) (support) : crée les mondes, tient leurs membres et garde leurs sauvegardes
- [Utilisateur](./docs/contexts/utilisateur/GLOSSARY.md) (générique) : fait d'une personne connectée un utilisateur, porte le rôle d'administrateur et le profil
- [Infrastructure](./docs/contexts/infrastructure/GLOSSARY.md) (support) : déclare et provisionne le compte, met en production et prévient l'exploitant

## Relationships

- **monde → session** : conformiste, une session s'ouvre sur un monde, sur sa dernière sauvegarde, et ne laisse agir que ses membres ; son serveur démarre avec les admins en jeu du monde
- **utilisateur → session** : conformiste, un administrateur agit sur toute session et change les réglages
- **session → monde** : conformiste, le jeu d'un monde ouvre ses sauvegardes, et une session y produit des sauvegardes
- **utilisateur → monde** : conformiste, un administrateur agit sur tout monde, et les admins en jeu sont les membres qui ont déclaré leur compte Steam
- **infrastructure → monde** : conformiste, seul l'exploitant crée un monde, dépose et récupère ses sauvegardes
- **infrastructure → utilisateur** : conformiste, l'exploitant donne son rôle au premier administrateur, hors de Beacon
- **session → infrastructure** : conformiste, une mise en production pose les réglages et l'image des serveurs de jeu se publie à part
- **utilisateur → infrastructure** : conformiste, la première mise en production donne un système sans aucun utilisateur
