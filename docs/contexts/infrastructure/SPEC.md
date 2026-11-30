# infrastructure

## Boundary

Ce contexte porte le compte sur lequel Beacon tourne, son provisionnement et
sa reconstruction, la mise en production, la publication de l'image de ses
serveurs de jeu, ce que devient un onglet ouvert quand une mise en production
passe, et les alertes qui préviennent l'exploitant.

Il ne porte ni ce qui naît et meurt avec une session (`session`) ; ni les
mondes, leurs sauvegardes et ce que la règle de durée du stockage en retire
(`monde`) ; ni qui est utilisateur ou administrateur (`utilisateur`).

Il parle aux fournisseurs qui portent le compte — hébergement, stockage, nom de
domaine, plateforme applicative — et à la forge où vit le dépôt.

## Provisioning the account

Seul l'exploitant lance le provisionnement.

Aucun rôle dans Beacon ne donne accès aux ressources du compte.

Le provisionnement ne détruit aucune ressource.

Le provisionnement ne crée, ne modifie ni ne retire aucun contenu.

L'exploitant peut voir ce que le provisionnement ferait sans qu'il change rien.

Le provisionnement montre à l'exploitant l'écart entier.

Sur un compte conforme à sa déclaration, le provisionnement ne propose rien.

Le provisionnement ne crée ni ne modifie rien sans le consentement de
l'exploitant, donné geste par geste après lecture de ce qui manque et de ce que
le geste fait.

Un provisionnement interrompu ou refusé en partie se signale à l'exploitant
comme partiel.

Un secret est saisi par l'exploitant, et le provisionnement ne le conserve pas.

## Rebuilding the account

Beacon se réinstalle chez des fournisseurs où il ne détient rien, par une suite
de gestes écrits.

Toute ressource du compte est déclarée dans le dépôt. Exception : l'identifiant
de mise à jour du nom de domaine.

## Putting into production

Seule la fusion d'une pull request dans `main` met en production.

Une fusion qui n'a rien à publier ne met rien en production.

La première mise en production donne un système sans aucun utilisateur.

Une mise en production pose les réglages sur un système qui n'en a aucun, et ne
modifie jamais un réglage existant.

## Publishing the server image

L'image que Beacon construit pour ses serveurs de jeu est publiée par un geste
humain, hors de toute fusion.

L'image que Beacon construit pour ses serveurs de jeu n'est publiée qu'après
avoir démarré.

## Open tabs across a release

Un onglet ouvert avant une mise en production fonctionne encore après elle.

## Warning the operator

Quand la surveillance cesse de tourner, l'exploitant est prévenu au plus tard
une heure après.

Quand la dépense du mois chez les fournisseurs dépasse 5 €, l'exploitant est
prévenu.

Aucune alerte n'est montrée dans l'application.
