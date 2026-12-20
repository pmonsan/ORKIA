# Voltige — cahier des charges et prompts Lovable

18 déc. 2026 · @Philippe

## Nom et positionnement

**Voltige** est le nom retenu : un simulateur front-to-back de trading et de risques sur dérivés actions, Delta One et matières premières, destiné aux démonstrations. Le nom évoque la volatilité et l’agilité du trader, sonne bien en français comme en anglais et ne reprend aucune marque existante.

- **Accroche** : « Voltige — Equity Derivatives Desk Simulator ».
- **Alternatives** : Kairos Desk (le « bon moment » pour trader), Grecque (clin d’œil aux grecques), Atelier Delta.
- **Règle de marque** : ni le nom Sophis, ni le logo ou la charte Finastra dans l’application, ses écrans ou sa documentation. Voltige reprend des fonctionnalités standard du marché, pas l’identité d’un éditeur. Avant tout usage public, vérifier la disponibilité du nom à l’INPI et l’EUIPO.
- **Mention à afficher** : « Simulateur de démonstration — données fictives, aucune valeur contractuelle ».

## Périmètre fonctionnel

Voltige couvre neuf modules, du référentiel jusqu’au back-office, pour reproduire le parcours complet d’une opération sur un desk de dérivés actions.

| Module | Fonctionnalités clés | Priorité démo |
| --- | --- | --- |
| 1. Référentiel | Actions, indices, devises, contreparties, portefeuilles, books, traders, calendriers | Indispensable |
| 2. Données de marché | Spots, courbes de taux (OIS), dividendes, repo, surfaces de volatilité (strike × maturité), corrélations, choc manuel des données | Indispensable |
| 3. Instruments | Actions, futures, options vanille (EU/US), barrières, digitales, asiatiques, autocalls, variance swaps, equity swaps (TRS), convertibles (pricing simplifié) | Indispensable |
| 4. Pricing | Black-Scholes, arbre binomial (américaines), Monte-Carlo (exotiques, autocalls), modèle de volatilité locale simplifié | Indispensable |
| 5. Saisie et blotter | Ticket de deal, pre-trade (prix, grecques), validation, blotter temps réel avec filtres, amendement, annulation | Indispensable |
| 6. Portefeuille et P&L | Positions par book, MtM, P&L jour, P&L explain (delta, gamma, vega, theta, résiduel), historique | Indispensable |
| 7. Risques | Grecques agrégées, matrices spot × vol, stress tests, VaR historique et Monte-Carlo, limites et alertes de dépassement | Indispensable |
| 8. Cycle de vie | Fixings, observations de barrière, rappels d’autocall, dividendes, exercices, expirations, opérations sur titres | Souhaitable |
| 9. Middle et back-office | Workflow de statuts (saisi → validé → confirmé → réglé), collatéral, appels de marge, écritures comptables simplifiées, audit trail | Souhaitable |

Transverses : simulateur de marché (marche aléatoire des spots en continu, bouton pause/accélérer), rôles de démo (Trader, Risk Manager, Middle Office) sans authentification réelle, thème sombre type salle de marché, raccourcis clavier, mode présentation.

## Architecture technique

Voltige se compose de deux parties dans un même dépôt : une interface React construite avec Lovable et un serveur API REST Node.js qui détient les données en mémoire. Le moteur de pricing est partagé entre les deux, sans Supabase ni base de données.

| Couche | Choix | Rôle |
| --- | --- | --- |
| Socle | React 18, TypeScript, Vite, Tailwind, shadcn/ui (stack par défaut de Lovable) | Interface et build |
| État | Zustand, un store par domaine (refData, marketData, trades, positions, risk, lifecycle, audit) | Données en mémoire |
| Pricing | Dossier `src/engine/` en TypeScript pur, sans dépendance à React | Black-Scholes, binomial, Monte-Carlo, grecques par différences finies |
| Calcul lourd | Web Worker pour Monte-Carlo et VaR | Interface fluide pendant le calcul |
| Grilles | AG Grid Community | Blotter, positions, matrices |
| Graphiques | Recharts | Courbes, smiles, P&L, VaR |
| Simulation | Horloge de marché (setInterval) qui fait évoluer les spots en mouvement brownien géométrique | Démo « vivante » |
| Export données | SheetJS (xlsx), Papaparse (CSV), JSON natif, jsPDF pour les rapports | Sortie des données |

**Règle sur la mémoire** : les données vivent dans la mémoire du serveur API, et un redémarrage remet le jeu de démo. Tous les clients (interface, Postman, script Python) voient donc le même état en direct. L’interface garde un mode autonome, avec le même store dans le navigateur, quand l’API n’est pas joignable : c’est ce mode qui tourne dans l’aperçu Lovable, qui n’exécute pas de serveur Node. « Sauvegarder la session » et « Charger une session » passent par l’API (export et import JSON de tout l’état).

**Séparation du moteur** : le code de `src/engine/` ne dépend que de types TypeScript. On peut donc le tester seul, le réutiliser ou le porter plus tard vers Python (par exemple QuantLib) sans toucher à l’interface.

## API REST

L’API REST expose toutes les fonctions de Voltige sous `/api/v1`, documentées en OpenAPI 3 avec une interface Swagger sur `/docs`. Elle permet de piloter une démo depuis Postman, un notebook Python ou un agent IA.

| Élément | Choix |
| --- | --- |
| Serveur | Node.js 20, Fastify, TypeScript, dossier `server/` du dépôt |
| Données | Store en mémoire côté serveur, initialisé par `seed.ts` (partagé avec l’interface) |
| Validation et doc | Schémas Zod convertis en OpenAPI (@fastify/swagger, Swagger UI sur `/docs`) |
| Sécurité de démo | Clé dans l’en-tête `X-API-Key`, CORS limité à l’URL de l’interface, limitation de débit |
| Temps réel | Flux Server-Sent Events sur `/api/v1/stream` (spots, P&L, alertes) |
| Calcul lourd | Monte-Carlo et VaR dans des worker threads Node |
| Erreurs | Format RFC 7807 (problem+json), codes HTTP standard |

| Domaine | Endpoints principaux |
| --- | --- |
| Santé | `GET /health` |
| Référentiel | `GET/POST/PUT/DELETE /underlyings`, `/counterparties`, `/books`, `/curves` |
| Données de marché | `GET /market/spots`, `PUT /market/spots/{ticker}`, `GET/PUT /market/vol-surfaces/{ticker}`, `POST /market/shocks`, `POST /market/clock` (lecture, pause, vitesse) |
| Pricing | `POST /pricing/price` (instrument et surcharges de marché → prix et grecques), `POST /pricing/batch` |
| Deals | `GET /trades` (filtres book, statut, dates), `POST /trades`, `GET /trades/{id}`, `PATCH /trades/{id}` (amendement versionné), `POST /trades/{id}/cancel`, `POST /trades/{id}/status` |
| Portefeuille et P&L | `GET /positions`, `GET /pnl/daily`, `GET /pnl/explain`, `GET /pnl/history`, `POST /pnl/close-day` |
| Risques | `GET /risk/greeks`, `POST /risk/matrix`, `POST /risk/stress`, `POST /risk/var`, `GET /limits`, `GET /alerts` |
| Cycle de vie | `GET /lifecycle/events`, `POST /lifecycle/process` |
| Back-office | `GET /margin-calls`, `GET /accounting/entries`, `GET /audit` |
| Session | `GET /session/export`, `POST /session/import`, `POST /session/reset` |
| Temps réel | `GET /stream` (SSE) |

Toutes les listes acceptent `page`, `pageSize` et `sort` ; chaque écriture via l’API apparaît dans l’audit trail avec l’utilisateur « api ».

## Modèle de données en mémoire

Douze entités suffisent pour toutes les démos ; elles sont initialisées au démarrage par un fichier `src/data/seed.ts`.

| Entité | Champs principaux | Jeu de démo |
| --- | --- | --- |
| Underlying | id, ticker, nom, devise, secteur, spot, dividendYield, repoRate | 12 actions fictives (ex. AURELIA, BORÉAL, CYGNE) + 2 indices (VOLT50, EUROVOLT) |
| Currency / Curve | code, points (ténor, taux), type (OIS, IBOR) | EUR, USD, GBP, JPY |
| VolSurface | underlyingId, strikes\[\], maturités\[\], vols\[\]\[\] | Une surface par sous-jacent, avec smile |
| Counterparty | id, nom, notation, pays, seuil de collatéral | 8 contreparties fictives |
| Book / Portfolio | id, nom, desk, trader, limites | 4 books : Flow, Exotiques, Delta One, Convertibles |
| Instrument | id, type, sous-jacent(s), strike, maturité, barrières, coupons, notionnel, devise | Défini à la saisie |
| Trade | id, instrumentId, bookId, contrepartie, sens, quantité, prix, date, statut, version | 150 deals préchargés |
| Position | bookId, instrumentId, quantité, prix moyen, MtM, grecques | Calculée à partir des trades |
| PnlSnapshot | date, bookId, MtM, P&L jour, explain par grecque | 60 jours d’historique |
| Limit / Alert | scope, métrique (delta, vega, VaR), seuil, valeur, statut | Une limite par book et par grecque |
| LifecycleEvent | tradeId, type (fixing, barrière, rappel, dividende, expiration), date, statut | Échéancier généré |
| AuditLog | horodatage, utilisateur, action, avant, après | Alimenté à chaque modification |

Tous les noms de sociétés, contreparties et indices sont inventés, pour éviter toute confusion avec des données réelles.

## Prompts Lovable phase par phase

Coller les prompts un par un, dans l’ordre, en vérifiant l’aperçu avant de passer au suivant : un prompt par module donne de meilleurs résultats qu’un méga-prompt. Activer la synchronisation GitHub dès la phase 0.

### Phase 0 — Socle et charte

```text
Crée une application web nommée "Voltige — Equity Derivatives Desk Simulator", un simulateur de démonstration d'un système front-to-back de trading et de risques sur dérivés actions.
Contraintes strictes :
- React + TypeScript + Vite + Tailwind + shadcn/ui. AUCUN Supabase, AUCUNE authentification. Un serveur API REST sera ajouté en phase 9 : dès maintenant, les composants n'accèdent jamais directement au store mais passent par une couche src/api/ (interfaces de repository) avec une implémentation en mémoire locale, pour pouvoir basculer plus tard vers l'API.
- Toutes les données sont stockées en mémoire avec Zustand (un store par domaine dans src/store/). Un rechargement remet l'état initial.
- Le moteur de calcul sera dans src/engine/ en TypeScript pur, sans import React.
- Interface en français, thème sombre de salle de marché (fond #0B0F14, accents cyan #22D3EE et ambre #F59E0B, chiffres en police monospace, positifs en vert, négatifs en rouge).
- Layout : barre latérale avec les modules (Tableau de bord, Référentiel, Données de marché, Pricer, Saisie & Blotter, Portefeuille & P&L, Risques, Cycle de vie, Middle/Back-office, Administration) ; barre supérieure avec horloge de marché, sélecteur de rôle (Trader, Risk Manager, Middle Office) et bandeau "Simulateur de démonstration — données fictives".
- Crée les pages vides de chaque module avec leur titre.
```

### Phase 1 — Référentiel et jeu de données

```text
Crée src/data/seed.ts et les stores Zustand correspondants avec des données fictives :
- 12 actions (tickers inventés : AURELIA, BOREAL, CYGNE, DUNE, EOLE, FARO, GALET, HELIX, IRIS, JADE, KAOLIN, LUMEN) avec devise, secteur, spot, rendement de dividende, taux de repo ; 2 indices VOLT50 et EUROVOLT.
- Devises EUR, USD, GBP, JPY avec courbes OIS (ténors 1M à 10Y).
- 8 contreparties fictives avec notation et seuil de collatéral.
- 4 books : Flow, Exotiques, Delta One, Convertibles, chacun avec un trader et des limites (delta, vega, VaR).
Page Référentiel : onglets par entité, tableau AG Grid avec recherche, création, modification et suppression en mémoire.
```

### Phase 2 — Données de marché et simulateur

```text
Ajoute le module Données de marché :
- Une surface de volatilité par sous-jacent (strikes 70 % à 130 %, maturités 1M à 5Y) avec smile réaliste ; affichage en grille éditable et en graphique (smile par maturité, structure par terme).
- Courbes de taux éditables avec graphique ; dividendes et repo par sous-jacent.
- Une horloge de marché qui fait évoluer les spots toutes les 2 secondes selon un mouvement brownien géométrique (vol = vol ATM 1Y), avec boutons Pause, Lecture, x10.
- Un panneau "Choc de marché" : choc spot (%), choc vol (points), choc taux (pb), appliqué à un sous-jacent ou à tous.
```

### Phase 3 — Moteur de pricing

```text
Crée le moteur dans src/engine/ (TypeScript pur, commenté, avec tests Vitest) :
- blackScholes.ts : call/put européen avec dividende continu et repo ; grecques analytiques delta, gamma, vega, theta, rho.
- binomial.ts : options américaines (arbre CRR, 200 pas).
- monteCarlo.ts : barrières (knock-in/out, up/down), digitales, asiatiques, autocall Phoenix (coupons, barrière de rappel, barrière de protection), variance swap ; 20 000 chemins par défaut, exécuté dans un Web Worker.
- greeks.ts : grecques par différences finies pour tous les produits.
- interpolation.ts : interpolation de vol (bilinéaire) et de taux (linéaire sur le taux zéro).
Page Pricer : choix du produit, formulaire de paramètres, résultat (prix, grecques), graphique du payoff et du prix en fonction du spot.
```

### Phase 4 — Saisie de deals et blotter

```text
Ajoute le module Saisie & Blotter :
- Ticket de deal en panneau latéral : produit, sous-jacent, book, contrepartie, sens, quantité, paramètres ; prix et grecques pre-trade recalculés en direct ; contrôle de limite avant validation.
- Génère 150 deals initiaux répartis sur les 4 books.
- Blotter AG Grid temps réel : filtres, tri, regroupement par book, colonnes MtM et P&L jour mises à jour par l'horloge de marché.
- Actions : amender (nouvelle version), annuler, dupliquer. Chaque action écrit dans l'audit trail.
- Statuts : Saisi, Validé, Confirmé, Réglé, Annulé.
```

### Phase 5 — Portefeuille et P&L

```text
Ajoute le module Portefeuille & P&L :
- Positions agrégées par book et par sous-jacent : quantité, MtM, grecques, P&L jour.
- P&L explain du jour : contribution delta, gamma, vega, theta, résiduel, en tableau et en graphique cascade.
- Historique de P&L sur 60 jours généré au démarrage, graphique cumulé par book.
- Bouton "Clôture du jour" qui fige un snapshot et passe au jour suivant.
```

### Phase 6 — Risques

```text
Ajoute le module Risques :
- Tableau de bord des grecques agrégées par book et total desk.
- Matrice spot × vol (spot -20 % à +20 %, vol -10 à +10 points) en heatmap de P&L.
- Stress tests prédéfinis (krach -30 %, hausse de vol +15 points, hausse des taux +100 pb) et stress personnalisé.
- VaR 99 % à 1 jour, historique (250 scénarios générés) et Monte-Carlo, dans un Web Worker.
- Limites par book avec jauge d'utilisation et alertes visibles dans la barre supérieure.
```

### Phase 7 — Cycle de vie et back-office

```text
Ajoute :
- Module Cycle de vie : échéancier des événements (fixings, observations de barrière, dates de rappel d'autocall, dividendes, expirations) ; bouton "Traiter les événements du jour" qui met à jour les trades (barrière touchée, autocall rappelé, option exercée).
- Module Middle/Back-office : file de validation des deals, confirmations, appels de marge par contrepartie selon le seuil de collatéral, écritures comptables simplifiées, audit trail filtrable.
```

### Phase 8 — Exports et sessions

```text
Ajoute les exports :
- Sur chaque tableau : boutons Export Excel (SheetJS) et CSV (Papaparse) des lignes affichées.
- Rapport PDF (jsPDF) : synthèse risques et P&L du jour avec graphiques.
- Menu Administration : "Sauvegarder la session" exporte tout l'état Zustand en un fichier JSON horodaté ; "Charger une session" le réimporte et valide le schéma (Zod) ; "Réinitialiser" revient au jeu de démo.
- Trois sessions de démo prêtes à charger : "Journée calme", "Krach", "Rappel d'autocall".
```

### Phase 9 — API REST

L’aperçu Lovable n’exécute pas le serveur : le tester en local (`npm run dev:server`) ou via Docker après synchronisation GitHub.

```text
Ajoute un serveur API REST dans un dossier server/ du même dépôt :
- Node.js 20, Fastify, TypeScript. Le moteur src/engine/ et le seed src/data/seed.ts sont partagés (alias de chemin), pas dupliqués.
- Store en mémoire côté serveur, source de vérité unique ; redémarrage = retour au jeu de démo.
- Routes sous /api/v1 : health, référentiel (underlyings, counterparties, books, curves en CRUD), market (spots, vol-surfaces, shocks, clock), pricing (price, batch), trades (liste filtrée et paginée, création, amendement versionné, annulation, changement de statut), positions, pnl (daily, explain, history, close-day), risk (greeks, matrix, stress, var), limits, alerts, lifecycle (events, process), margin-calls, accounting/entries, audit, session (export, import, reset).
- Validation Zod, génération OpenAPI 3 avec @fastify/swagger et Swagger UI sur /docs ; erreurs au format problem+json.
- Flux temps réel Server-Sent Events sur /api/v1/stream (ticks de spots, P&L, alertes) piloté par l'horloge de marché côté serveur.
- Clé d'API dans l'en-tête X-API-Key (variable d'environnement API_KEY), CORS configurable, @fastify/rate-limit.
- Monte-Carlo et VaR dans des worker threads.
- Tests Vitest + supertest sur chaque route.
Côté interface : ajoute une implémentation HTTP de la couche src/api/ (fetch + EventSource). Si VITE_API_URL est défini et que /health répond, l'interface utilise l'API ; sinon elle reste en mode local en mémoire. Affiche un indicateur "API connectée / Mode local" dans la barre supérieure.
Ajoute les scripts npm dev:server, build:server et une collection Postman générée depuis l'OpenAPI.
```

## Scénarios de démo

Trois scénarios de 10 à 15 minutes couvrent l’essentiel ; chacun part d’une session JSON préchargée.

1. **Vie d’un deal (Trader → Middle Office)** : pricer un autocall Phoenix sur EUROVOLT, voir prix et grecques pre-trade, le saisir dans le book Exotiques, le retrouver dans le blotter, le valider puis le confirmer côté Middle Office, et montrer l’audit trail.
2. **Krach de marché (Risk Manager)** : lancer le choc -30 % et +15 points de vol, suivre le P&L en direct, la matrice spot × vol, le dépassement de limite vega et l’alerte, puis exporter le rapport PDF.
3. **Fin de journée** : accélérer l’horloge, traiter les événements du jour (barrière touchée, rappel d’autocall), clôturer la journée, présenter le P&L explain en cascade et l’export Excel des positions.

## Export de l’application et des données

Voltige s’exporte sur trois niveaux : le code, l’application compilée et les données.

| Niveau | Comment | Résultat |
| --- | --- | --- |
| Code source | Synchronisation GitHub de Lovable (dès la phase 0), puis `git clone` | Dépôt complet, indépendant de Lovable |
| Application | `npm install` puis `npm run build` | Dossier `dist/` statique, déployable sur Netlify, Vercel, un serveur interne ou ouvert en local, utilisable hors ligne pendant une démo |
| Conteneur (option) | docker-compose : conteneur API Node et conteneur nginx qui sert `dist/` | Image déployable chez un client ou en interne |
| Données | Exports Excel, CSV, PDF et session JSON (phase 8) | Scénarios rejouables et résultats partageables |

Prompt complémentaire pour le conteneur :

```text
Ajoute un docker-compose.yml avec deux services : api (Dockerfile multi-étapes node:20, lance server/ sur le port 8080, variable API_KEY) et web (build Vite puis nginx:alpine qui sert dist/ avec fallback SPA vers index.html et proxy /api vers le service api). Ajoute un README expliquant le build local, le lancement docker compose up, l'accès à Swagger sur /docs et l'import de la collection Postman.
```
