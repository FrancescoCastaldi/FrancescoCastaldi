# Changelog: Francesco Castaldi GitHub Special Repository

Tutte le modifiche rilevanti a questo progetto sono documentate in questo file.
Il formato e basato su [Keep a Changelog](https://keepachangelog.com/it/1.1.0/) e aderisce a [Semantic Versioning](https://semver.org/lang/it/).

---

## [Unreleased]

## [1.1.5] - 2026-12-19

### Changed
- Sincronizzato lo stato live delle Pull Request Open Source al 19 Dicembre 2026:
  - `Canner/WrenAI` passa a `4 merged · 1 in review` con il merge di `#2919` (byte-Range HTTP e `--host` in `wren genbi open`) e `#2920` (analisi MDL sui cube in assenza di view).
  - `trinodb/trino` passa a `2 merged · 1 in review` con la nuova PR `#32876` (errore su valori fuori range nei getter integrali JDBC).
  - `apache/superset` passa a `25 merged` (`#45895` chiusa senza merge).
  - Rimosso `PostHog/posthog.com` (`#22967` chiusa senza merge il 16 Dicembre 2026).

## [1.1.4] - 2026-12-15

### Changed
- Sincronizzato lo stato live delle Pull Request Open Source al 15 Dicembre 2026: `apache/airflow` passa a `5 in review` con le nuove PR `#78814` (creazione backfill in singola transazione DB), `#78815` (deprecazione opzioni inutilizzate di logging e scheduler) e `#78816` (logging a livello `INFO` per tentativi executor superati).
- Aggiornato il link di `stratum-navigation-hub` nella Stratum Suite al nome canonico del repository (`superset-plugin-chart-stratum-navigation-hub`).

## [1.1.3] - 2026-12-11

### Changed
- Sincronizzato lo stato live delle Pull Request Open Source all'11 Dicembre 2026: `apache/airflow` passa a `2 in review` con la nuova PR `#78650` (allineamento della gestione `soft_fail` dei sensor deferred al comportamento di `execute()` nel Task SDK).

## [1.1.1] - 2026-12-08

### Changed
- Sincronizzato lo stato live delle Pull Request Open Source all'8 Dicembre 2026: `apache/superset` passa a `25 merged · 1 in review` dopo il merge della PR `#46083`, e `Canner/WrenAI` a `2 merged · 3 in review` con le PR in review `#2918`, `#2919` e `#2920`.
- Aggiornata la data di stato del README e sostituiti i trattini lunghi usati come separatori di frase con punteggiatura naturale.

## [1.1.0] - 2026-12-04

### Added
- Aggiunta riga `apache/airflow` nella tabella Open Source e trafiletto dedicato per la PR `#77633` (gestione errori `ValueError` su `set_xcom` conforme a RFC 9457).
- Aggiunti i progetti pubblici `tennis-network-analysis` (`Python, NetworkX, LaTeX`) e `room-sweep-sentinel` (`Flutter, Dart, FastAPI`) nella sezione Selected Work, riordinata dal repository piu recente.
- Aggiornata la suite Stratum in Specialized Tooling con tutti e 7 i repository pubblici per Apache Superset 6.1.0 (`stratum-bar`, `stratum-hierarchical-table`, `stratum-calendar-filter`, `stratum-heatmap`, `stratum-kpi`, `stratum-donut`, `navigation-hub`) e aggiunti `Dart`, `Apache Airflow`, `Flutter`, `Jetpack Compose`, `NetworkX` e `FastAPI` nel Toolkit.

### Changed
- Sincronizzato lo stato live delle Pull Request Open Source al 4 Dicembre 2026:
  - `apache/superset`: `24 merged · 2 in review` dopo i merge di `#45931`, `#46080`, `#43695`, `#46692`, `#45186` e `#45205`, la chiusura di `#45822` e i nuovi focus aperti `#46083` e `#45895` (con riferimento alle precedenti PR i18n `#38948` e `#38821`).
  - `trinodb/trino`: `2 merged` dopo il merge della PR `#31546` (conservazione statistiche NDV Iceberg).
  - `iausathub/satchecker`: `1 merged · 4 in review` dopo il merge della PR `#268` (metriche FOV).
  - `PostHog/posthog.com`: aggiornato il focus `1 in review` dalla chiusa `#21289` alla nuova PR `#22967` (resilienza auth Strapi su `/connect/posthog/redirect`).
  - `walkersutton/Cyclemetry`: completato il trafiletto con il riferimento alla quinta PR mergiata (`#57`).
  - Aggiornata la descrizione di `fuel-ledger-android` con predizione autonomia, cicli stipendio e supporto Android Auto (v0.14.0).

## [1.0.3] - 2026-10-20

### Added
- Inclusione di quattro nuovi upstream nella tabella Open Source con relativi trafiletti narrativi: `walkersutton/Cyclemetry` (5 merged: hardening del render-core, telemetria calorie con summary su attivita e UI, overlay trim brackets sulla timeline di playback, fix Svelte 5 runes con caption di accessibilita video), `iausathub/satchecker` (5 in review: conversione ECEF/ITRS, limite superiore per date oltre due settimane nel futuro, conteggi objects e satellites processed nelle metriche FOV, rimozione del parametro duplicato execution_time, documentazione della regola newest-before per TLE at epoch), `netdata/netdata` (`#24352` in review: space charting saltato per drive ottiche e read-only su Windows) e `PostHog/posthog.com` (`#21289` in review: gestione degli errori API e cleanup del loading state in `useTeam`).

### Changed
- Sincronizzazione live delle Pull Request Open Source al 20 Ottobre 2026: Mattermost passa a `1 merged · 3 in review` dopo il merge della PR `#550` (spaziatura AM/PM negli eventi calendario, Issue #318).
- Aggiornamento delle annotazioni di review delle PR Superset: `#45038`, `#45039` e `#45051` approvate con CI verde; `#44945` e `#44358` approvate; `#43695` approvata con check CI non verdi.

### Removed
- Rimozione dei cinque repository privati dalla tabella Selected Work (`sql-performance-copilot`, `yaris-hv-fan-optimizer`, `hailcast-ml`, `portfolio-tracker`, `CheckLensRB`) per eliminare i link 404 verso i visitatori pubblici del profilo.

## [1.0.2] - 2026-10-13

### Added
- Inclusione del progetto pubblico `BenzaTracker` nella sezione Selected Work con stack tecnologico (`Python, Flask, SQLite`).
- Aggiunta della nuova PR upstream attiva `#45205` su Apache Superset (copertura unit test per i database engine spec CockroachDB, MotherDuck, DynamoDB, Firebolt, Google Sheets, Synapse e OceanBase).

### Changed
- Sincronizzazione live delle Pull Request Open Source al 13 Ottobre 2026: Apache Superset passa a `12 merged · 9 in review` con il merge delle PR `#45036` e `#44355` e l'approvazione con CI verde di `#44945`.
- Aggiornamento della voce Stratum Suite con specifica della compatibilita Apache Superset 6.1.0 e versione `v0.3.3` per `hierarchical-table`.

---

## [1.0.1] - 2026-10-11

### Added
- Restyling geometrico e bilanciamento simmetrico della sezione Activity con layout a due colonne (437px ciascuna, 874px complessivi): card metriche GitHub e contribution streak perfettamente allineate sotto il banner da 880px.
- Bordature hairline sottili (token `#3A372F` dark e `#D2C9B6` light con border-radius a 8px) coerenti con i divisori hairline bespoke del profilo.
- Sincronizzazione narrativa Trino con PR upstream attiva #31546 (Iceberg NDV retention).
- Token formali `card_width`, `card_height`, `border_color`, `border_radius` registrati in `design_tokens.json` e specchiati nella configurazione globale Gemini.

### Changed
- Eliminata la card orfana asimmetrica dei linguaggi dalla sezione Activity e rimosso l'overflow orizzontale che provocava il wrapping su schermi standard.
- Risolto definitivamente il disservizio del vecchio endpoint `github-readme-activity-graph` (HTTP 402).
- Aggiornamento stato PR Open Source al 11 Ottobre 2026.

---

## [1.0.0] - 2026-10-11

### Added
- Release iniziale e consolidamento del repository nello spazio di lavoro unificato.
