# Architecture

Pravda-Bot est une application desktop Windows dont les responsabilités sont séparées entre l’interface, le cœur Rust, les données locales et les outils de validation.

```mermaid
flowchart LR
    UI["Interface Tauri / WebView2"] --> IPC["Commandes IPC contrôlées"]
    IPC --> CORE["Cœur Rust"]
    FEEDS["Cotations publiques"] --> CORE
    CORE --> DB[("SQLite / WAL local")]
    CORE --> PAPER["Simulation papier"]
    DIAG["Doctor / Harness"] --> CORE
```

## Interface et cœur applicatif

Tauri 2 héberge l’interface Windows. Les commandes applicatives passent par les interfaces IPC prévues et sont traitées côté Rust. Les règles de simulation et de risque appartiennent au cœur applicatif, pas à une page web distante.

## Données de marché

Les adaptateurs de cotations publiques Kraken et Binance transmettent des observations au moteur. Une donnée doit conserver sa source et son horodatage ; perte de connexion, retard ou absence doivent rester visibles. La qualité du service externe demeure hors du contrôle de l’application.

## Stockage

SQLite en mode WAL est utilisé pour l’historique local pris en charge. Les événements financiers, les observations et les traces techniques ont des finalités distinctes.

## Simulation et diagnostic

Paper Trading utilise des scénarios fictifs ; il ne crée pas d’ordre externe. Doctor et Harness servent à inspecter l’installation et à exécuter des tests. Ils ne valident pas les prix en direct ni ne certifient le système.

## Références

- [README produit](https://github.com/suvorovpravda/Pravda-Bot#readme)
- [Guide technique et critères de livraison](https://github.com/suvorovpravda/Pravda-Bot/blob/main/docs/PRAVDA-GUIDE.md)
- [Contrôles CI](https://github.com/suvorovpravda/Pravda-Bot/actions)