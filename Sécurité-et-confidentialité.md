# Sécurité et confidentialité

Pravda-Bot est conçu comme un client desktop Windows avec des traitements applicatifs en Rust et un stockage local pour les données prises en charge. La simulation est séparée des ordres réels, désactivés dans le périmètre actuel.

## Bonnes pratiques

- Téléchargez les versions depuis la page officielle des [Releases](https://github.com/suvorovpravda/Pravda-Bot/releases) et consultez les notes de version.
- Gardez Windows et les protections du poste à jour. N’ignorez pas les avertissements de sécurité pour installer une version.
- Ne collez pas de secrets ou de données de compte dans une Issue, une PR ou un rapport de diagnostic public.
- Vérifiez la source et l’horodatage des cotations avant de les utiliser.
- Une simulation ne garantit pas qu’une opération réelle aurait le même résultat.

## Ce que le projet vérifie

Les workflows CI, CodeQL et les audits de dépendances donnent des preuves sur le code et le SHA analysés. Ils ne remplacent pas l’examen d’un fichier téléchargé ni la qualification sur le poste cible. Un badge vert ne constitue pas une certification.

## Données locales et confidentialité

Les historiques pris en charge sont stockés localement dans SQLite/WAL. Vérifiez le contenu d’un rapport avant de le partager et expurgez les informations privées. Ne transmettez jamais de clé API, token, mot de passe, export de compte ou base de données complète.

## Signaler une vulnérabilité

N’ouvrez pas d’Issue publique avec un exploit ou des détails sensibles. Suivez la procédure de divulgation indiquée dans la [politique de sécurité du dépôt](https://github.com/suvorovpravda/Pravda-Bot/blob/main/SECURITY.md).