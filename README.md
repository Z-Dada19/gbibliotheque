# gbibliotheque

Application web de gestion de bibliothèque universitaire développée en **PHP** avec **SQL Server**, **Bootstrap 5** et **Chart.js**.

## Fonctionnalités principales
- **Tableau de bord :** indicateurs clés (livres, étudiants, emprunts, retards), graphiques et derniers emprunts.
- **Gestion des livres et catégories :** ajout, modification, suppression, recherche et suivi des quantités disponibles.
- **Gestion des étudiants :** enregistrement et mise à jour des informations étudiantes.
- **Gestion des emprunts et retours :** suivi des emprunts, mise à jour automatique des quantités et gestion des retards.
- **Statistiques :** répartition par catégorie, livres les plus empruntés et étudiants les plus actifs.

## Mise en place et hébergement
1. Créer la base de données dans **SQL Server** à l'aide du script `database/gestion_bibliotheque.sql`.
2. Configurer l'accès à la base de données dans `config/database.php` selon l'environnement d'hébergement.
3. Placer les fichiers sur le serveur web prenant en charge PHP et ouvrir `index.php`.

[ Voici la démonstration vidéo de l'application ]
(https://release-assets.githubusercontent.com/github-production-release-asset/1481268934/2a11ba91-5151-4a15-8c5e-3f0fe13e8137?sp=r&sv=2018-11-09&sr=b&spr=https&se=2026-12-04T01%3A40%3A19Z&rscd=attachment%3B+filename%3Dgbibliotheque.mp4&rsct=application%2Foctet-stream&skoid=96c2d410-5711-43a1-aedd-ab1947aa7ab0&sktid=398a6654-997b-47e9-b12b-9515b896b4de&skt=2026-12-04T00%3A39%3A58Z&ske=2026-12-04T01%3A40%3A19Z&sks=b&skv=2018-11-09&sig=vjVQ9UsGo%2Fz5BTzfPBXBApgxr%2BUwMeo3y50lI6blIgE%3D&jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmVsZWFzZS1hc3NldHMuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5MSIsImV4cCI6MTc5NjM0ODM5OSwibmJmIjoxNzk2MzQ0Nzk5LCJwYXRoIjoicmVsZWFzZWFzc2V0cHJvZHVjdGlvbi5ibG9iLmNvcmUud2luZG93cy5uZXQifQ.I9hgZ_XuzFNZf-nOtBJPJ2-iqJeNiON9uBN2wrlyeig&response-content-disposition=attachment%3B%20filename%3Dgbibliotheque.mp4&response-content-type=application%2Foctet-stream)
