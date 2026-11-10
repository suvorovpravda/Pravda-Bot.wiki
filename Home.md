# Pravda-Bot

### Le poste de pilotage Windows pour les marchés numériques

**Suivre les marchés. Comprendre les données. Tester des règles de risque en simulation.**

Pravda-Bot est un projet open source d’application desktop Windows, construit autour de Rust, Tauri 2 et SQLite. Il réunit le suivi de marché, l’expérimentation en paper trading et des outils de diagnostic dans une interface unique.

> **Périmètre actuel :** consultation et simulation. Les ordres de trading réel sont désactivés.

## Ce que le projet met à disposition

- **Cockpit desktop Windows** pour regrouper les écrans de suivi et l’activité de l’application.
- **Sources de marché publiques** avec adaptateurs Kraken et Binance présents dans le code ; l’accès aux cours dépend du réseau et des services concernés.
- **Paper Trading** pour examiner des scénarios fictifs sans envoyer d’ordres aux plateformes.
- **Moteur Rust et contrôles de risque** pour rendre certains calculs et décisions de simulation vérifiables.
- **Historique local SQLite/WAL** pour les données et événements pris en charge.
- **Doctor et Harness** pour diagnostiquer l’installation Windows et exécuter des scénarios de recette.

Le projet évolue : la présence d’un composant dans le dépôt ne signifie pas que chaque fonction est incluse dans chaque version publiée. Les changements livrés sont traçables dans les [Pull Requests](https://github.com/suvorovpravda/Pravda-Bot/pulls) et les [versions](https://github.com/suvorovpravda/Pravda-Bot/releases).

## Découvrir Pravda-Bot

| Besoin | Ressource |
| --- | --- |
| Comprendre le produit et ses modules | [README](https://github.com/suvorovpravda/Pravda-Bot#readme) |
| Voir l’architecture et les procédures | [Guide central](https://github.com/suvorovpravda/Pravda-Bot/blob/main/docs/PRAVDA-GUIDE.md) |
| Consulter la sécurité et signaler une faille | [Politique de sécurité](https://github.com/suvorovpravda/Pravda-Bot/blob/main/SECURITY.md) |
| Suivre les tâches en cours | [Issues](https://github.com/suvorovpravda/Pravda-Bot/issues) · [Projets](https://github.com/suvorovpravda/Pravda-Bot/projects) |
| Examiner les changements et les validations | [Pull Requests](https://github.com/suvorovpravda/Pravda-Bot/pulls) · [Actions CI](https://github.com/suvorovpravda/Pravda-Bot/actions) |

## Comment utiliser ce Wiki

Les pages du Wiki servent de guide pratique : prise en main, fonctions, configuration, diagnostic et questions fréquentes. Les règles de sécurité et les critères de livraison faisant autorité restent dans le dépôt, notamment dans le [README](https://github.com/suvorovpravda/Pravda-Bot#readme), le [guide central](https://github.com/suvorovpravda/Pravda-Bot/blob/main/docs/PRAVDA-GUIDE.md) et la [politique de sécurité](https://github.com/suvorovpravda/Pravda-Bot/blob/main/SECURITY.md).

## Sécurité et transparence

Pravda-Bot privilégie les traitements Rust, une interface desktop, un historique local et une séparation claire entre données de marché et simulations. Ces choix structurent le projet ; ils ne constituent pas une promesse d’inviolabilité ou de rendement. Les versions et leurs preuves doivent être vérifiées avant installation.

Pour signaler une vulnérabilité, ne publiez pas de secrets ni de détails exploitables dans une Issue publique. Suivez la procédure indiquée dans la [politique de sécurité](https://github.com/suvorovpravda/Pravda-Bot/blob/main/SECURITY.md).

---

**Pravda-Bot — Windows · Rust · Données lisibles · Simulation contrôlée**
