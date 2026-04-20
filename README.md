# 🐕 L'Escapattes — CRM Toilettage

Application web de gestion pour salon de toilettage canin.

## Fonctionnalités
- Fiche client + chien (race, âge, poids, tarif)
- Agenda / calendrier de rendez-vous avec modification
- Prestations & tarifs
- Appel & SMS intégrés
- Historique des appels
- Base de données partagée en temps réel (Supabase)
- Connexion par mot de passe

## Déploiement sur GitHub Pages

1. Créez un compte sur [github.com](https://github.com)
2. Cliquez **"New repository"** (bouton vert en haut à droite)
3. Nommez-le `escapattes`, cochez **"Public"**, cliquez **"Create repository"**
4. Cliquez **"uploading an existing file"**
5. Glissez-déposez `index.html` et `README.md`
6. Cliquez **"Commit changes"**
7. Allez dans **Settings → Pages**
8. Sous "Branch" sélectionnez **main** puis **/root** → **Save**
9. Votre app est en ligne : `https://VOTRE-PSEUDO.github.io/escapattes`

## Mot de passe par défaut
`Escapattes2024`

Pour le changer : Supabase → Table Editor → `app_config` → modifier la valeur de `password`.
