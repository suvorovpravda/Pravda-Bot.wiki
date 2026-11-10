# Fonctionnalités

Cette page décrit les domaines fonctionnels de Pravda-Bot sans confondre composants du dépôt et garanties de livraison. Consultez les [versions publiées](https://github.com/suvorovpravda/Pravda-Bot/releases) pour connaître le contenu d’un paquet précis.

## Cockpit Windows

Interface desktop Tauri pour rassembler les vues de suivi et l’activité de l’application. Le cœur applicatif et les contrôles métier sont organisés en Rust.

## Marchés et données

Le dépôt comprend des adaptateurs de cotations publiques Kraken et Binance. La couverture, l’actualité et la disponibilité dépendent du fournisseur, du réseau et de la version. Les données inconnues ou périmées doivent rester signalées comme telles.

## Simulation papier

Paper Trading sert à essayer des scénarios avec des opérations fictives. Il est séparé des ordres réels, qui sont désactivés. Une simulation ne reproduit pas nécessairement le carnet, les délais, le slippage ni les conditions d’exécution d’une plateforme.

## Risque et moteur de recherche

Le code Rust contient des contrôles destinés à borner et expliquer des scénarios de recherche ou de simulation. Un contrôle logiciel n’est ni une garantie de résultat ni un conseil d’investissement.

## Historique et diagnostics

SQLite/WAL stocke les données locales prises en charge. Les utilitaires Doctor et Harness servent au diagnostic et à la recette ; un scénario synthétique ne prouve pas la disponibilité d’un fournisseur externe.

## Évolutions suivies

Les modules on-chain, l’évolution du moteur événementiel, l’IA et toute extension de trading réel ont leur propre périmètre et leurs critères. Suivez les [Issues ouvertes](https://github.com/suvorovpravda/Pravda-Bot/issues) et les [Pull Requests](https://github.com/suvorovpravda/Pravda-Bot/pulls) : une demande ou une issue ne signifie pas qu’une fonction est livrée.