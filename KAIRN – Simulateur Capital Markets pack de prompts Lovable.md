# KAIRN – Simulateur Capital Markets : pack de prompts Lovable

18 déc. 2026 · @Philippe

## Nom et positionnement

Le simulateur s’appelle **KAIRN**, sous-titre « Capital Markets Front-to-Back Simulator ». Un cairn est le tas de pierres qui marque le sommet d’un sentier : clin d’œil à Summit, sans reprendre la marque.

- Signature : « Front-to-back, sans détour. »
- Identité visuelle : bleu nuit + accent ambre, style terminal de salle de marchés (dense, mode sombre par défaut).
- Mention fixe en pied de page : « Simulateur de démonstration – données fictives ».

| Nom de rechange | Idée |
| --- | --- |
| ALTURA | « hauteur » en espagnol, sonne institutionnel |
| CRESTLINE | la ligne de crête, toute la chaîne de valeur d’un trait |
| ORIZON | horizon de risque, nom court et prononçable en FR/EN |

Règle de démo : aucun nom, logo ni capture Finastra ou Summit dans l’application ni dans les supports. On décrit KAIRN comme « inspiré des progiciels front-to-back du marché ».

## Périmètre fonctionnel

KAIRN reprend les 11 grands blocs d’un système front-to-back de marchés de capitaux, du référentiel jusqu’à la comptabilité. Les calculs sont simplifiés mais cohérents entre eux : un deal saisi se retrouve dans les positions, les risques, les limites, les règlements et le grand livre.

| # | Module | Fonctions reproduites |
| --- | --- | --- |
| 1 | Référentiel | Contreparties (notation, pays, groupe, CSA), entités, books et portefeuilles, devises, calendriers, indices (€STR, SOFR, EURIBOR 3M/6M), utilisateurs et rôles |
| 2 | Données de marché | Courbes de taux par devise, FX spot et points de terme, surfaces de volatilité, fixings, simulateur de ticks en direct |
| 3 | Saisie de deals | IRS, OIS, CCS, FRA, cap/floor, swaption, FX spot/terme/swap/NDF, options de change, obligations, repo, prêts-emprunts monétaires, CDS, swaps matières premières ; pricer pré-deal (NPV, PV01) |
| 4 | Cycle de vie | Amendement, annulation, novation, résiliation anticipée, exercice, fixings et resets, échéancier de flux |
| 5 | Positions et P&L | Blotter, positions par book, P&L jour (MTM, réalisé, latent), explication du P&L |
| 6 | Risques de marché | DV01, delta par pilier, vega, grecques FX, VaR historique 99 %, stress tests |
| 7 | Contrepartie et limites | Limites par contrepartie, pays et produit, contrôle pré-deal, PFE simplifiée, CVA/DVA/FVA |
| 8 | Middle et back office | Workflow de statuts, confirmations (messages type MT300, MT320, MT360), appariement, règlements, netting, cash ladder par nostro |
| 9 | Collatéral | Accords CSA, appels de marge VM/IM, suivi des appels et litiges |
| 10 | Comptabilité | Événements comptables, schémas, écritures au grand livre, balance |
| 11 | Reporting et fin de journée | Batch EOD simulé, rapports, piste d’audit, tableau de bord direction |

Hors périmètre : pricing réel (modèles calibrés), connexion à des flux de marché ou à SWIFT, authentification forte.

## Architecture technique

Les données restent en mémoire, sans base de données. Le moteur de calcul est un paquet partagé, utilisé à la fois par l’interface et par une API REST. L’interface fonctionne en deux modes : « Local » (store dans le navigateur, utile dans l’aperçu Lovable) et « Serveur » (store tenu par l’API, partagé entre l’écran et les appels externes).

*Diagram: Écran et API REST pilotent le même store en mémoire (architecture KAIRN · interface, store, moteur, export)*

En mode Local, un rafraîchissement de page remet la démo à zéro ; en mode Serveur, c’est un redémarrage de l’API, sauf export préalable de la session en JSON. Le moteur, isolé de React, pourra plus tard être branché sur une vraie base sans réécrire les calculs.

## Prompt 0 : fondation

C’est le premier message à coller dans Lovable. Il fixe la pile, le stockage en mémoire, la navigation et l’export ; les modules viennent ensuite, un prompt à la fois. Les prompts sont en anglais (Lovable les suit plus fidèlement), l’interface est en français avec bascule EN.

```text
Build KAIRN, a front-to-back capital markets simulator used for sales demos. It mimics an enterprise treasury & capital markets system (front office, risk, middle office, back office, accounting). All data is fictitious.

TECH STACK (strict)
- React + Vite + TypeScript, Tailwind, shadcn/ui, lucide-react icons.
- State: Zustand, IN-MEMORY ONLY. No Supabase, no backend, no API calls, no localStorage persistence by default.
- Grids: TanStack Table (sorting, filtering, column pinning, grouping). Charts: Recharts. Dates: date-fns.
- Export: SheetJS (xlsx) for Excel, native CSV, jsPDF + autotable for PDF.
- Keep business logic in pure TypeScript functions under /src/engine (no React inside), so it can be unit-tested and reused.

FOLDER STRUCTURE
/src/domain (types: Counterparty, Book, Deal, CashFlow, MarketData, Limit, Settlement, Confirmation, AccountingEntry, AuditEvent)
/src/engine (pricing, positions, risk, limits, settlements, accounting, eod)
/src/store (one Zustand slice per domain + a root store)
/src/seed (deterministic seed generator using a seeded PRNG, seed = 42)
/src/modules/<module> (screens)
/src/components (shared: DataGrid, Ticket, Drawer, KpiCard, StatusBadge)
/src/lib/export (csv, xlsx, pdf, snapshot)

APP SHELL
- Top bar: "KAIRN" wordmark (text only, no third-party logos), business date with "Run EOD" button, red "DEMO" badge, role switcher (Trader, Risk Manager, Middle Office, Back Office, Accountant, Admin), language toggle FR/EN, Snapshot menu.
- Left navigation grouped by: Référentiel, Marché, Front Office, Risques, Middle/Back Office, Collatéral, Comptabilité, Reporting, Administration.
- Workspace with closable tabs so several screens stay open like a trading workstation.
- Bottom status bar: number of deals, deals pending validation, unmatched confirmations, limit breaches, last event time.
- Dark theme by default (navy background, amber accent, monospaced figures, dense rows), light theme available.
- Footer text: "Simulateur de démonstration – données fictives".

DATA & EVENTS
- Seed on startup: 3 legal entities, 20 counterparties (banks, corporates, funds, with rating and country), 8 books (Rates EUR, Rates USD, FX Spot, FX Options, Money Market, Bonds, Credit, Commodities), 6 currencies (EUR, USD, GBP, JPY, CHF, XOF), 250 deals spread over the products, market data for today.
- Every change goes through an action that appends an AuditEvent (who, role, when, entity, before, after).
- A simple event bus: when a deal is created, amended or cancelled, recompute cash flows, positions, risk, limit usage, settlements and accounting entries for that deal.

SNAPSHOT & EXPORT (must work from day one)
- Snapshot menu: "Exporter la session (JSON)" downloads the full store state; "Importer une session" loads a JSON file and validates it with zod; "Réinitialiser la démo" reloads the seed; optional toggle "Conserver la session dans le navigateur" (off by default).
- Every DataGrid has an Export button: CSV, Excel, PDF, using the visible columns and current filters.

For this first step, build only the shell, the store, the seed, the audit trail screen, the Snapshot menu and an empty page per module. Do not build the modules yet.
```

## Prompts modules

Huit prompts, à envoyer dans l’ordre : chacun s’appuie sur le précédent. Après chaque prompt, faire le test indiqué avant de passer au suivant ; si un test échoue, demander la correction à Lovable avant d’empiler une nouvelle couche.

### Prompt 1 – Référentiel et données de marché

Test : modifier la notation d’une contrepartie et la retrouver dans la piste d’audit ; déplacer la courbe EUR de +10 pb et voir le graphique bouger.

```text
Build the Référentiel and Marché modules.

RÉFÉRENTIEL (CRUD screens with grid + side drawer form, validation with zod, all changes audited):
- Legal entities, Counterparties (code, name, type, country, rating, group, CSA yes/no, settlement instructions per currency, status Active/Blocked), Books (code, desk, entity, base currency, trader), Currencies, Holiday calendars (TARGET2, NY, LON, TYO, ZRH, BCEAO), Indices (ESTR, SOFR, SONIA, EURIBOR 3M/6M, TONA), Users & roles.
- Blocking a counterparty must forbid new deals with it.

MARCHÉ:
- Yield curves per currency (pillars O/N to 30Y) shown as table + line chart; editable rates; "Shift" action (parallel or by pillar, in bp).
- FX: spot matrix for all pairs + forward points by tenor.
- Volatility surfaces (FX and swaption) as heatmap table.
- Fixings history for each index (last 60 business days, generated).
- "Marché en direct" toggle: every 2 seconds apply a small random walk to spots and curves and flash changed cells (green up, red down). Off by default.
- Expose pure functions in /src/engine/market: discountFactor(ccy, date), forwardRate(index, start, end), fxForward(pair, date), vol(surface, expiry, strike).
```

### Prompt 2 – Saisie de deals et pricer

Test : saisir un IRS EUR 10 ans de 50 M, voir la NPV et le PV01 avant validation, puis le retrouver dans le blotter au statut « Saisi ».

```text
Build the Front Office "Saisie de deals" module.

- A "Nouveau deal" launcher with product families: Taux (IRS, OIS, FRA, CCS, Cap/Floor, Swaption), Change (Spot, Forward, Swap, NDF, Option vanille), Monétaire (Prêt/Emprunt, Repo), Titres (Obligation achat/vente), Crédit (CDS), Matières premières (Commodity swap).
- One ticket component per product with only the relevant fields (trade date, value date, maturity or tenor picker like 5Y, notional, currency, fixed rate, floating index, spread, day count, payment frequency, business day convention, strike, premium, buy/sell, counterparty, book, trader, comment).
- Live pre-deal panel on the right: NPV, PV01, Greeks for options, generated cash flow schedule preview, limit check result (call engine/limits, show green/amber/red).
- Simplified pricing in /src/engine/pricing: discounting with the curves from step 1, Black-76 for caps/floors and swaptions, Garman-Kohlhagen for FX options, hazard-rate approximation for CDS. Results must be consistent, not market-exact.
- Buttons: "Enregistrer" (status Saisi), "Enregistrer et soumettre" (status En attente de validation), "Dupliquer", "Annuler".
- Deal blotter: grid of all deals with quick filters (product, book, counterparty, status, trade date), totals by currency, double-click opens the deal in a read-only ticket with tabs: Détails, Flux, Risques, Confirmations, Règlements, Comptabilité, Audit.
- Deal IDs formatted KRN-YYYYMMDD-00001.
```

### Prompt 3 – Cycle de vie et workflow

Test : en rôle Trader, soumettre un deal ; en rôle Middle Office, le valider ; vérifier que le Trader ne peut pas valider son propre deal.

```text
Build deal lifecycle and workflow.

- Status machine: Saisi -> En attente de validation -> Validé -> Confirmé -> Réglé (partiel/total) -> Échu ; plus Annulé and Rejeté. Show it as a stepper in the deal view.
- Four-eyes rule: the user who entered a deal cannot validate it. Middle Office validates; rejection requires a comment.
- Lifecycle events from the deal view: Amendement (creates a new version, keeps history with diff view), Annulation, Novation (change counterparty), Résiliation anticipée (compute unwind amount = NPV), Exercice for options and swaptions (physical or cash), Fixing/Reset for floating legs.
- Cash flow schedule per deal: generate all flows with dates adjusted by calendar and convention; floating flows are estimated until fixed, then flagged "Fixé".
- "Événements du jour" screen: list of fixings, resets, maturities, exercises and payments due on the business date, with a "Traiter" action per line and a bulk "Traiter tout".
- Every lifecycle event triggers the event bus (positions, risk, settlements, accounting).
```

### Prompt 4 – Positions et P&L

Test : appliquer un choc de +25 pb sur EUR et voir le P&L du book Rates EUR varier dans le sens attendu.

```text
Build Positions & P&L.

- Positions screen: tree grid Entity > Desk > Book > Product > Deal with notional, MTM in deal currency and in EUR, accrued interest, cash.
- P&L screen per book and per day: MTM P&L, realised, unrealised, new deals, carry; previous-day values are stored at each EOD.
- P&L explain (waterfall chart with Recharts): new deals, market moves by risk factor (rates, FX, vol), time decay, lifecycle events, residual.
- Currency positions (FX exposure) by currency and by value date (ladder).
- All numbers recompute when market data changes or a deal event happens.
```

### Prompt 5 – Risques de marché

Test : lancer le stress « Choc taux +200 pb » et retrouver une perte cohérente avec le DV01 affiché (environ DV01 × 200).

```text
Build the Risques de marché module.

- Sensitivities by book and by currency: DV01, bucketed delta per curve pillar (heatmap grid book x pillar), vega by expiry, FX delta, gamma, theta. Computed by bump-and-reprice with the engine functions (1 bp for rates, 1% for FX and vol).
- Historical VaR 99% 1-day on 250 generated scenarios: total, by book, by risk factor; show the P&L distribution histogram and the VaR line.
- Stress tests: predefined scenarios (Choc taux +200 pb, Pentification 2Y/10Y, Dépréciation EUR -10%, Choc de volatilité +30%, Écartement crédit +150 pb) and a scenario editor. Result grid by book with drill-down to deals.
- Market risk limits (DV01 per book, VaR per desk) with usage gauges; breaches appear in the status bar and in an Alerts panel.
```

### Prompt 6 – Contrepartie, limites et xVA

Test : saisir un deal qui dépasse la limite d’une contrepartie ; le contrôle pré-deal doit bloquer ou demander une dérogation au Risk Manager.

```text
Build Counterparty risk, limits and xVA.

- Limit framework: limits by counterparty, counterparty group, country and product type, with amount, currency, validity dates and tenor buckets.
- Exposure: current exposure (positive MTM after netting per CSA set) + simplified PFE (add-on = notional x factor by product and residual maturity, SA-CCR style table).
- Pre-deal check used by the deal ticket: OK, Avertissement (>80%), Dépassement (>100%). On breach the trader can request an exception; the Risk Manager approves or rejects it from an "Exceptions" queue. Everything audited.
- Limit usage screen: grid + bar chart, drill-down to contributing deals; exposure profile chart over time per counterparty.
- xVA screen: CVA, DVA, FVA per counterparty with simple formulas (expected exposure profile x PD from rating x LGD 60%, discounted). Show the impact of adding a CSA.
```

### Prompt 7 – Middle office, back office et collatéral

Test : valider un FX forward, générer sa confirmation, la marquer appariée, puis voir le règlement apparaître dans le cash ladder à la bonne date de valeur.

```text
Build Back Office and Collateral.

CONFIRMATIONS
- On validation, generate a confirmation message in a SWIFT-like text format (MT300 for FX, MT320 for money market, MT360 for IRS, MT305 for FX options) shown in a monospace viewer, plus a PDF letter version.
- Matching screen: incoming counterparty confirmations are simulated (90% match, 10% with a discrepancy on rate, amount or date). Show field-by-field comparison, actions Apparier, Signaler un écart, Forcer avec commentaire.

SETTLEMENTS
- Generate settlement instructions from the cash flows using counterparty standing settlement instructions.
- Settlement screen by value date and currency, statuses: À régler, Libéré, Réglé, En échec. Netting by counterparty, currency and value date (toggle) with before/after amounts.
- Release is only possible when the confirmation is matched (STP rule). Simulate 3% failed settlements.
- Cash ladder per nostro account and currency over 10 business days.

COLLATERAL
- CSA agreements per counterparty (threshold, MTA, rounding, eligible collateral, haircut).
- Daily margin call calculation (VM, and IM for a few counterparties), call screen with statuses: Émis, Reçu, Contesté, Réglé; dispute workflow with comment.
```

### Prompt 8 – Comptabilité, fin de journée et reporting

Test : cliquer sur « Lancer l’EOD », vérifier que la date métier avance d’un jour ouvré, que la balance est équilibrée et que le rapport de clôture se télécharge en PDF.

```text
Build Accounting, End of Day and Reporting.

ACCOUNTING
- Accounting events: trade, MTM revaluation, accrual, fixing, payment, maturity, cancellation.
- Configurable accounting schemes (event + product -> debit/credit accounts) in an admin screen.
- Journal entries grid, general ledger by account, trial balance that must always balance (show a check badge).

END OF DAY
- "Lancer l'EOD" opens a batch screen with steps run one after another with progress bars: Fixings, Revalorisation, Calcul des risques, Contrôle des limites, Comptabilisation, Génération des rapports, Passage de date. Store each day's results so P&L and history screens can compare days.

REPORTING
- Report catalogue: Blotter du jour, P&L par book, Sensibilités, VaR, Utilisation des limites, Échéancier de règlements, Balance comptable, Piste d'audit. Each report: filters, preview, export CSV / Excel / PDF.
- Management dashboard (home page): KPI cards (deals of the day, P&L day/MTD, VaR, limit breaches, unmatched confirmations, failed settlements) + charts (P&L by desk, notional by product, exposure top 10 counterparties).
```

## Scénarios de démo

Cinq scénarios couvrent l’essentiel d’une démo front-to-back ; chacun repart d’un état de session connu, chargé en un clic. Le prompt 9 les ajoute à l’application.

| Scénario | Public visé | Parcours montré |
| --- | --- | --- |
| Vie d’un swap | Tout public | Saisie IRS, contrôle pré-deal, validation 4 yeux, confirmation MT360, fixing, règlement, écritures |
| Journée du trader FX | Front office | Spot et forward en rafale, marché en direct, position devises, P&L en temps réel |
| Crise de marché | Risques, direction | Stress +200 pb, dépassements de limites, file d’exceptions, appels de marge |
| Clôture de fin de journée | Back office, comptabilité | Événements du jour, batch EOD, balance équilibrée, rapports PDF |
| Rupture STP | Opérations | Confirmation en écart, règlement bloqué, résolution, piste d’audit |

### Prompt 9 – Mode démo

Test : charger « Crise de marché », dérouler la visite guidée jusqu’au bout, puis cliquer sur « Réinitialiser la démo » et retrouver l’état initial.

```text
Add a Demo mode.

- "Scénarios" menu in the top bar listing: Vie d'un swap, Journée du trader FX, Crise de marché, Clôture de fin de journée, Rupture STP. Each scenario is a JSON snapshot stored in /src/seed/scenarios plus a list of guided steps.
- Loading a scenario replaces the store state and sets the right role and business date.
- Guided tour overlay (spotlight on the target element, step text, Précédent / Suivant / Quitter, progress 3/9). Steps can perform actions automatically (open a screen, prefill a ticket, run a stress) so the presenter can just click Suivant.
- Presenter shortcuts: Ctrl+K command palette to jump to any screen or deal; F9 runs EOD; F10 toggles live market.
- "Créer un scénario" in Admin: saves the current session as a new scenario (downloadable JSON) so new demos can be prepared without code.
```

## API REST

L’API est un petit serveur Node (Fastify) qui garde le store en mémoire et réutilise le même moteur que l’interface. Un appel externe, depuis Postman ou un script Python, crée un deal qui apparaît aussitôt à l’écran. Lovable écrit ce code mais ne fait pas tourner de serveur Node : en dev, on lance l’API en local ; en démo, elle tourne dans Docker à côté de l’interface.

| Ressource | Endpoints principaux |
| --- | --- |
| Référentiel | `GET/POST/PATCH /api/v1/counterparties`, `/books`, `/currencies`, `/indices` |
| Marché | `GET /api/v1/market/curves/{ccy}`, `POST /api/v1/market/curves/{ccy}/shift`, `GET /api/v1/market/fx` |
| Deals | `GET/POST /api/v1/deals`, `GET/PATCH /api/v1/deals/{id}`, `POST /api/v1/deals/{id}/validate`, `/cancel`, `/terminate`, `/exercise` |
| Pricing | `POST /api/v1/pricing/quote` (NPV, PV01, grecques sans enregistrer de deal) |
| Positions et risques | `GET /api/v1/positions`, `/pnl`, `/risk/sensitivities`, `/risk/var`, `POST /api/v1/risk/stress` |
| Limites | `GET /api/v1/limits/usage`, `POST /api/v1/limits/check` |
| Back office | `GET /api/v1/confirmations`, `POST /api/v1/confirmations/{id}/match`, `GET /api/v1/settlements` |
| Comptabilité et EOD | `GET /api/v1/accounting/entries`, `/trial-balance`, `POST /api/v1/eod/run` |
| Session | `GET /api/v1/snapshot`, `PUT /api/v1/snapshot`, `POST /api/v1/reset`, `POST /api/v1/scenarios/{name}/load` |
| Temps réel | `GET /api/v1/events` (flux Server-Sent Events des événements de deal) |

### Prompt 11 – API REST

Test : ouvrir `http://localhost:3001/docs`, créer un FX forward via `POST /api/v1/deals`, basculer l’interface en mode « Serveur » et voir le deal arriver dans le blotter sans recharger la page.

```text
Add a REST API to KAIRN, keeping data in memory.

REPO STRUCTURE (npm workspaces)
- /packages/engine: move /src/domain and /src/engine here (pure TypeScript, no React), plus zod schemas for every domain type.
- /packages/store-core: framework-agnostic in-memory state + actions (create deal, validate, amend, run EOD, load snapshot...) built on the engine, with an event emitter. The web Zustand store wraps it; the API uses it directly.
- /apps/web: the existing React app.
- /apps/api: Fastify + TypeScript server on port 3001.

API
- Base path /api/v1, JSON only, zod validation on every body and query, errors as RFC 7807 problem+json.
- Resources: counterparties, books, currencies, indices, market (curves, shift, fx, vol), deals (CRUD + lifecycle actions validate, cancel, amend, terminate, exercise, novate), pricing/quote, positions, pnl, risk (sensitivities, var, stress), limits (usage, check, exceptions), confirmations (list, match), settlements, collateral/calls, accounting (entries, trial-balance), eod/run, snapshot (GET/PUT), reset, scenarios/{name}/load.
- Pagination (limit, offset), filters by query params, sort.
- Server-Sent Events at /api/v1/events broadcasting every deal and lifecycle event.
- OpenAPI 3 spec generated from the zod schemas, Swagger UI at /docs, spec at /openapi.json.
- Auth: header X-API-Key checked against keys defined in an env file; role sent in X-Kairn-Role (Trader, Risk Manager, Middle Office, Back Office, Accountant, Admin) and the same four-eyes rules as the UI. CORS enabled for the web app origin.
- Every API action writes an AuditEvent with channel = API.
- Seed loaded at start, same seed 42 as the web app.

WEB APP
- Add a data-source switch in Administration: Local (in-browser store, default, works in the Lovable preview) or Serveur (URL + API key). In Serveur mode all reads and writes go through a typed API client (generated from openapi.json) and the UI subscribes to /api/v1/events.

TOOLING
- npm scripts: dev (web + api together), build, test.
- Extend docker-compose: service api (port 3001) and service web (nginx, port 8080, proxy /api to the api service).
- Add a Postman collection and examples with curl in the README.
```

## Export et déploiement

Sans backend, KAIRN se résume à un dossier de fichiers statiques : on peut l’héberger partout ou le lancer en local sur le poste de démo, sans Internet. Deux niveaux d’export coexistent.

| Niveau | Comment | Usage |
| --- | --- | --- |
| Données | Menu Snapshot : session en JSON, grilles en CSV, Excel ou PDF | Rejouer une démo, envoyer un extrait au client |
| Code | Synchronisation GitHub depuis Lovable, puis clone du dépôt | Reprendre le code hors Lovable, versionner |
| Application web | `npm run build` produit le dossier `dist` | Netlify, Vercel, serveur nginx ou IIS interne |
| Démo hors ligne | `npx serve dist` sur le portable, ou image Docker nginx | Salle client sans réseau, poste verrouillé |

### Prompt 10 – Rendre l’application portable

Test : cloner le dépôt sur une autre machine, lancer `npm install`, `npm run build`, `npx serve dist`, couper le Wi-Fi et faire une démo complète.

```text
Make the project fully portable and exportable.

- Use HashRouter and set Vite base to './' so the build works from any sub-path or static server.
- No external runtime calls: bundle fonts locally, no CDN, no analytics, no Lovable-specific runtime dependency.
- Add a README.md (FR) with: prerequisites, npm install, npm run dev, npm run build, how to serve dist offline, how to add a scenario, folder structure.
- Add a Dockerfile (multi-stage: node build -> nginx:alpine serving dist) and a docker-compose.yml exposing port 8080.
- Add unit tests with Vitest for /src/engine (pricing, positions, limits, accounting balance) and an npm script "test".
- Show the app version and build date in the About dialog.
```

Point de vigilance : si la synchronisation navigateur est activée, les données restent sur le poste du présentateur ; la laisser désactivée pour toute démo sur un poste partagé.
