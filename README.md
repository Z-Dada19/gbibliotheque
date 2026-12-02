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