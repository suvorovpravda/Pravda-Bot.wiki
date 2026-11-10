# Prise en main

Ce guide accompagne la première utilisation de Pravda-Bot et rappelle les étapes qui permettent de vérifier une version sans confondre simulation, données de marché et trading réel.

## 1. Choisir une version

- Ouvrez la page [Releases](https://github.com/suvorovpravda/Pravda-Bot/releases) et lisez les notes de la version souhaitée.
- Utilisez un artefact publié avec sa provenance ; les fichiers temporaires de CI ne sont pas des versions destinées à l’installation.
- Si aucune version adaptée n’est publiée, référez-vous au [guide central](https://github.com/suvorovpravda/Pravda-Bot/blob/main/docs/PRAVDA-GUIDE.md) et aux contrôles GitHub avant de construire depuis les sources.

## 2. Première ouverture

1. Lancez l’application Windows installée.
2. Prenez connaissance des informations affichées et des autorisations demandées par Windows.
3. Ouvrez le cockpit et vérifiez l’horodatage, la source et l’état des données avant de les interpréter.
4. Si une cotation est absente, périmée ou signalée inconnue, traitez-la comme indisponible ; ne la remplacez pas par une valeur supposée.

## 3. Tester en simulation

Utilisez le mode Paper Trading pour examiner des scénarios fictifs. Ce mode ne transmet pas d’ordre réel aux plateformes et ne prédit pas un résultat financier.

## 4. En cas de problème

- Lancez les outils de diagnostic disponibles dans l’application ou la procédure correspondante du guide.
- Notez la version et le SHA de build quand ils sont affichés.
- Partagez uniquement un rapport expurgé. N’ajoutez pas de mot de passe, clé API, export de compte ou base de données dans une Issue publique.
- Pour une vulnérabilité, utilisez la procédure privée de [SECURITY.md](https://github.com/suvorovpravda/Pravda-Bot/blob/main/SECURITY.md).

## Limites d’usage

Le périmètre est la consultation et la simulation ; les ordres de trading réel sont désactivés. L’accès aux cours dépend des fournisseurs et du réseau. Consultez le [README](https://github.com/suvorovpravda/Pravda-Bot#readme) pour la vue d’ensemble, le [suivi CI](https://github.com/suvorovpravda/Pravda-Bot/actions) pour les contrôles et les [versions](https://github.com/suvorovpravda/Pravda-Bot/releases) pour les livraisons.
