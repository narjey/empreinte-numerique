# Empreinte numérique

Un outil simple pour reprendre la main sur ses comptes en ligne : les lister, décider lesquels garder, et suivre le ménage jusqu'au bout.

**Tout reste dans ton navigateur.** Pas de serveur, pas de compte, pas de traceur.

## Utilisation

1. Télécharge `index.html`.
2. Ouvre-le dans un navigateur.
3. Ajoute tes comptes et choisis : à vérifier, garder ou supprimer.

Un compte est « réglé » quand il est supprimé, ou gardé avec la double authentification activée.

## Fonctions

- Suivi de l'avancement
- Sauvegarde automatique dans le navigateur
- Export CSV, compatible avec Excel et Google Sheets

## Choix techniques

- Un seul fichier HTML, sans dépendance ni installation
- Une politique de sécurité (CSP) qui bloque les requêtes réseau de la page
- Un export protégé contre l'injection de formules dans les tableurs
- Aucun champ pour les mots de passe, volontairement : c'est le rôle d'un gestionnaire dédié

## Limites

La liste est stockée en clair dans le navigateur. Évite de l'utiliser sur un ordinateur partagé.

## Origine

Projet né d'un audit de ma propre empreinte numérique, et construit avec l'aide de l'IA (Claude).
