# Multi-Venue US Equities Microstructure Execution Platform

> **An industry-style, end-to-end research & engineering platform for US equities market microstructure, multi-venue smart order routing (SOR), and execution algorithm research.**

[![Project Status](https://img.shields.io/badge/status-design%20%26%20implementation%20in%20progress-blue)]()
[![Language](https://img.shields.io/badge/language-Python%203.11%2B-brightgreen)]()
[![Domain](https://img.shields.io/badge/domain-Equity%20Market%20Microstructure-orange)]()
[![Scope](https://img.shields.io/badge/scope-Multi--Venue%20Execution%20%26%20Routing-red)]()
[![License](https://img.shields.io/badge/license-MIT-lightgrey)]()

---

## 0. Intent & Audience

This repository is designed as a **serious, industry-relevant project** that mimics how a **multi-venue US equities execution & research platform** is architected at:

- proprietary trading firms (prop shops / HFT)
- broker execution desks
- buy-side execution research teams

It is intentionally **large in scope** and split into **phases** so it can be developed incrementally while still looking like a **coherent, production-grade system** on your CV/GitHub.

Primary goals:

- Be a **flagship project** for internships / placements (IITs, quant firms).
- Force deep understanding of **order-book microstructure**, **routing**, and **execution**.
- Show strong **engineering maturity** (architecture, interfaces, tests, metrics).

---

## 1. High-Level Problem Statement

Modern US equity markets are:

- **Fragmented across multiple venues** (NASDAQ, NYSE, ARCA, BATS, EDGX, dark pools, internalizers).
- Governed by **Reg NMS**, **best execution** obligations, and **maker/taker** fee structures.
- Driven by **microsecond-level order flow** and complex routing logic.

An execution platform must:

1. **Ingest and replay** L2/L3 order book and trade data from multiple venues.
2. Build an internal **canonical event model** (add/modify/cancel/trade, per venue).
3. Maintain **per-venue matching engines** (simulated) and a **global market view**.
4. Implement a **smart order router (SOR)** that decides where/how to route child orders.
5. Support multiple **execution algorithms** (TWAP/VWAP/POV/signal-aware/RL).
6. Model and measure **execution quality** (IS, slippage, fill, adverse selection).
7. Be **extensible and testable** with modular components and clear interfaces.

This project implements exactly that, with a focus on **research + engineering quality**, not just back-of-the-envelope analytics.

---

## 2. System Overview

### 2.1 Conceptual Architecture

```text
                           ┌─────────────────────────────┐
                           │      Raw Market Feeds       │
                           │  (ITCH / direct feeds / SIP)│
                           └──────────────┬──────────────┘
                                          │
                             [ Ingestion & Normalization ]
                                          │
                                          ▼
                                 Canonical Event Store
                                          │
                                          ▼
                                [ Replay & Clocking ]
                                          │
                                          ▼
                            ┌─────────────┴──────────────┐
                            │                            │
                            ▼                            ▼
             [ Per-Venue Matching Engines ]   [ Global Consolidated View ]
           (Simulated NASDAQ/NYSE/ARCA/...)    (NBBO / synthetic book)
                            │                            │
                            └─────────────┬──────────────┘
                                          ▼
                                 [ Smart Order Router ]
                                          │
                                          ▼
                         [ Execution Algorithms & Scheduler ]
                                          │
                                          ▼
                                [ Metrics & Analytics ]
                                          │
                                          ▼
                               Research APIs & Notebooks
```

### 2.2 Major Subsystems

1. **Ingestion & Normalization Layer**  
   - Parses raw feed files (e.g., ITCH-like) per venue.  
   - Normalizes into a canonical event schema (add/cancel/trade).  
   - Writes compressed columnar storage (Parquet/Arrow).

2. **Replay & Clocking Engine**  
   - Event-time iterator with **global clock** and **per-venue queues**.  
   - Supports **faster-than-real-time** simulation, pausing, seeking.

3. **Venue Matching Engines**  
   - Simplified **CLOB simulation** per venue.  
   - Maintains price–time priority, queues, partial fills, etc.

4. **Global Market View Builder**  
   - Builds NBBO and consolidated depth across venues.  
   - Handles trade prints, out-of-order events, and late messages (simplified).

5. **Smart Order Router (SOR)**  
   - Venue selection logic based on: spreads, depth, fees, fill probability, toxicity, latency.  
   - Pluggable routing policies (rules-based, cost-optimized, ML/RL-based).

6. **Execution Algorithm Engine**  
   - Parent order scheduler (TWAP/VWAP/POV/signal-aware).  
   - Converts schedule into child orders and delegates to SOR.

7. **Metrics & Analytics**  
   - Computes IS, slippage, spread capture, venue-level stats, adverse selection, etc.  
   - Provides research-friendly APIs + Jupyter notebooks.

8. **Configuration & Orchestration**  
   - TOML/YAML-based config for venues, fees, latencies, symbol-universe, simulation runs.

9. **Testing & CI Harness**  
   - Unit tests for matching logic, routing, metrics.  
   - Scenario tests for known patterns (e.g., simple cross, liquidity drought).

---

## 3. Tech Stack & Design Choices

### 3.1 Languages & Core Libraries

- **Python 3.11+**
  - Research-friendly, fast enough for offline replay.
  - Rich ecosystem (NumPy, Polars, PyArrow, scikit-learn, PyTorch).

- **Optional (later phases)**  
  - C++/Rust for performance-critical simulation modules (matching engine).  
  - Cython or Numba for hot loops.

### 3.2 Data & Storage

- **File formats**
  - Input: exchange-specific files (ITCH-like binary, CSV, JSONL for simplified demos).
  - Internal store: **Parquet**/**Arrow** for columnar analytics and fast slicing.

- **Libraries**
  - [polars](https://www.pola.rs/) for high-performance data processing.
  - [pyarrow](https://arrow.apache.org/) for columnar IO.

### 3.3 Project Structure (Code Organization)

```text
multi-venue-execution-platform/
│
├─ README.md
├─ PROJECT_DETAILS.md
├─ pyproject.toml / requirements.txt
├─ .env.example
├─ .gitignore
│
├─ data/
│   ├─ raw/              # raw feed dumps per venue
│   ├─ processed/        # canonical event stores
│   ├─ configs/          # venue fee/latency configuration
│   └─ sample/           # small, synthetic datasets for examples
│
├─ notebooks/
│   ├─ 01_data_exploration.ipynb
│   ├─ 02_microstructure_features.ipynb
│   ├─ 03_execution_baselines.ipynb
│   └─ 04_sor_policy_research.ipynb
│
├─ src/
│   ├─ __init__.py
│   ├─ config/
│   │   ├─ settings.py
│   │   └─ schema_venue_config.py
│   │
│   ├─ data/
│   │   ├─ parser_itch.py          # ITCH-like parser
│   │   ├─ parser_synthetic.py     # synthetic generator
│   │   ├─ normalizer.py           # map venue-specific -> canonical
│   │   ├─ event_store.py          # Parquet/Arrow IO helpers
│   │   └─ replay.py               # multi-venue replay engine
│   │
│   ├─ market/
│   │   ├─ order_types.py          # enums / dataclasses for orders
│   │   ├─ book_state.py           # L2/L3 in-memory representation
│   │   ├─ matching_engine.py      # per-venue matching logic
│   │   └─ consolidated_view.py    # NBBO + global depth construction
│   │
│   ├─ models/
│   │   ├─ alpha_model.py          # optional: alpha signals
│   │   ├─ fill_model.py           # P(fill | state)
│   │   └─ impact_model.py         # cost/impact vs participation
│   │
│   ├─ execution/
│   │   ├─ parent_order.py         # parent order abstraction
│   │   ├─ scheduler.py            # TWAP / VWAP / POV / custom
│   │   ├─ sor_router.py           # smart order router core
│   │   ├─ venue_adapter.py        # adapter per venue -> engine
│   │   ├─ risk_checks.py          # basic risk controls
│   │   └─ execution_run.py        # high-level orchestration
│   │
│   ├─ sim/
│   │   ├─ clock.py                # global time / simulation clock
│   │   ├─ scenarios.py            # scenario definitions for testing
│   │   └─ metrics.py              # IS, slippage, VWAP, etc.
│   │
│   └─ utils/
│       ├─ logging_utils.py
│       ├─ time_utils.py
│       ├─ config_loader.py
│       └─ plotting.py
│
├─ scripts/
│   ├─ ingest_and_normalize.py   # from raw/ -> processed/
│   ├─ run_simulation.py         # main CLI for execution runs
│   ├─ run_baseline_strategies.py
│   ├─ analyze_results.py
│   └─ generate_synthetic_data.py
│
└─ tests/
    ├─ test_matching_engine.py
    ├─ test_sor_router.py
    ├─ test_metrics.py
    └─ test_replay_engine.py
```

---

## 4. Data Model & Canonical Event Schema

### 4.1 Canonical Event Types

The platform uses a **venue-agnostic canonical schema**. Each event has:

```python
@dataclass
class Event:
    ts: pd.Timestamp          # event timestamp in UTC
    venue: str                # e.g. 'NASDAQ', 'ARCA', 'BATS'
    symbol: str               # e.g. 'AAPL'
    event_type: str           # 'ADD', 'MODIFY', 'CANCEL', 'TRADE'
    side: str | None          # 'BID' / 'ASK' or None (for trade/other)
    order_id: int | None      # internal unique ID for tracking
    price: float | None
    qty: int | None
    trade_id: int | None
    meta: dict | None         # extra fields (flags, conditions)
```

Event types:

- `ADD` – new limit order on bid/ask at given price/qty.
- `MODIFY` – change in qty (reduce) or price (optional) for an existing order.
- `CANCEL` – full cancellation of an existing order.
- `TRADE` – execution between existing orders (passive) and incoming aggressor.

### 4.2 Canonical Book Representation (Per Venue)

```python
class VenueBook:
    venue: str
    symbol: str

    # price -> FIFO queue of resting orders
    bids: SortedDict[float, Deque[Order]]
    asks: SortedDict[float, Deque[Order]]

    # helper views
    best_bid: float
    best_ask: float
    last_trade_price: float | None
```

### 4.3 Global Consolidated View

A **ConsolidatedView** object maintains NBBO and optionally a consolidated depth:

```python
class ConsolidatedView:
    books: Dict[str, VenueBook]   # per venue
    symbol: str

    def nbbo(self) -> NBBO:
        # compute best bid/ask across venues
        ...

    def depth(self, levels: int = 5) -> ConsolidatedDepth:
        # aggregate depth by price level
        ...
```

This allows the SOR to see the **full market state**.

---

## 5. Matching Engine & Venue Simulation

### 5.1 Design Goals

- Simulate **price–time priority CLOB** per venue.  
- Keep it **simple enough to understand**, but **realistic enough** for serious execution research.  
- Purely in-memory, deterministic behavior, driven by **replayed events** and **simulated child orders**.

### 5.2 Matching Workflow

At a high level:

1. **Initialize** a `VenueBook` for each venue.
2. During replay:
   - Apply **market events** (ADD/MODIFY/CANCEL/TRADE) from historical feed.
   - Inject **child orders** from the execution engine (like a new ADD or MARKET order).
3. Matching engine:
   - For MARKET / aggressive orders, match against existing book.  
   - For LIMIT orders, insert into FIFO queue if not immediately marketable.  
   - Generate **Trade events** for executions.

### 5.3 Interface Sketch

```python
class MatchingEngine:
    def __init__(self, venue: str, symbol: str, fee_model: FeeModel):
        self.venue = venue
        self.book = VenueBook(venue=venue, symbol=symbol)
        self.fee_model = fee_model

    def apply_market_event(self, event: Event) -> list[Trade]:
        """Apply historical market event to our simulated book."""
        ...

    def submit_child_order(self, order: ChildOrder) -> list[Trade]:
        """Submit a child order from our strategy, return resulting trades."""
        ...

    def cancel_child_order(self, client_order_id: str) -> None:
        """Cancel a previously submitted child order (if still resting)."""
        ...
```

### 5.4 Fee & Rebate Modeling

Each venue has different maker/taker fees. A simple fee model:

```python
@dataclass
class FeeModel:
    maker_fee_bps: float    # rebate might be negative
    taker_fee_bps: float

    def compute_fee(self, trade: Trade, is_maker: bool) -> float:
        ...
```

This is critical for **SOR decisions**: cheapest all-in cost may not be the best mid-price.

---

## 6. Smart Order Router (SOR)

### 6.1 Purpose

The SOR takes a **child order** (slice of the parent) and decides:

- Which **venue(s)** to target.
- What **order type** (limit vs market, passive vs aggressive).
- What **price level** and **quantity split**.

### 6.2 Inputs to the Router

- Consolidated market view (NBBO, L2 across venues).
- Venue attributes:
  - maker/taker fees & rebates.
  - historical “toxicity” or adverse selection.
  - latency estimates.
  - fill probabilities (optional, from ML models).
- Parent order constraints:
  - target average participation rate.
  - time left to complete order.
  - max child order size.

### 6.3 Basic Routing Policies

1. **NBBO-Only**  
   - Route to venues at the best price, split by available depth.

2. **Cost-Aware**  
   - Incorporate fees & rebates; minimize all-in cost (price + fee).

3. **Fill-Probability-Aware**  
   - Prefer venues with higher historical fill probability at that price level.

4. **Toxicity-Aware**  
   - Avoid venues inferred to have more “toxic” flow (higher adverse selection).

### 6.4 Router Interface Sketch

```python
class SmartOrderRouter:
    def __init__(self, venue_configs: dict, models: Optional[RouterModels] = None):
        self.venue_configs = venue_configs
        self.models = models  # optional (fill/impact models)

    def route_child_order(
        self,
        child: ChildOrder,
        market: ConsolidatedView,
        clock: SimulationClock,
    ) -> list[VenueOrder]:
        """Decide how to split and where to send this child order."""
        ...
```

`VenueOrder` carries the venue-specific instruction to be passed into the `MatchingEngine` for that venue.

---

## 7. Execution Algorithms & Scheduler

### 7.1 Parent Order Abstraction

A **parent order** represents the total objective, e.g.:

- Buy 200,000 shares of AAPL
- Between 09:35 and 10:15
- With max participation of 15% of market volume
- With risk & slippage preferences

```python
@dataclass
class ParentOrder:
    side: str          # 'BUY' / 'SELL'
    symbol: str
    qty: int
    start_time: pd.Timestamp
    end_time: pd.Timestamp
    max_participation: float
    min_clip_size: int
    max_clip_size: int
```

### 7.2 Scheduling Policies

- **TWAP** – equal slices per time bucket.
- **VWAP (approx)** – schedule shaped by expected volume curve.
- **POV** – dynamic, trades fraction of market volume.
- **Signal-Aware** – adjust aggressiveness and participation based on signals
  (e.g., short-horizon alpha, volatility, impact estimates).

### 7.3 Scheduler Interface

```python
class Scheduler:
    def __init__(self, policy: str, config: dict):
        self.policy = policy
        self.config = config

    def generate_child_orders(
        self,
        parent: ParentOrder,
        market_state: MarketStateSnapshot,
        clock: SimulationClock,
    ) -> list[ChildOrder]:
        """Return child orders to be routed at this decision point."""
        ...
```

Child orders are then passed to the `SmartOrderRouter`, which returns `VenueOrder`s for each venue.

---

## 8. Metrics, Reporting & Research

### 8.1 Core Execution Metrics

- **Implementation Shortfall (IS)**  
  - `(VWAP_executed - arrival_price) * side`
- **Slippage vs Mid**  
  - executed price vs mid-price at decision time.
- **Spread Capture**  
  - how much of the bid–ask spread is captured (for passive orders).
- **Fill Rate**  
  - filled qty / parent qty (and per timeframe).
- **Participation Rate**  
  - executed qty / total market volume over horizon.
- **Venue Hit Ratio & Venue PnL**  
  - performance breakout by venue.
- **Adverse Selection**  
  - PnL of trades after some horizon (did the price move against us?).

### 8.2 Reporting Outputs

Each simulation run is expected to produce:

- A **run configuration file** (YAML/TOML) used.
- A **trade log** (CSV/Parquet) with per-venue executions.
- A **metrics summary** (JSON/Parquet).
- Optional **plots** for:
  - price vs execution trajectory.
  - IS distribution across runs.
  - venue breakdowns.

Example folder:

```text
runs/
  2025-01-10_AAPL_twap_nbbo_only/
    config.yml
    trades.parquet
    metrics.json
    plots/
      price_path.png
      is_hist.png
      venue_pnl.png
```

---

## 9. Typical Usage Flow (CLI-Oriented)

### 9.1 Ingest & Normalize Data

```bash
python scripts/ingest_and_normalize.py     --input data/raw/nasdaq/AAPL_2025-01-02_ITCH.bin     --venue NASDAQ     --symbol AAPL     --output data/processed/AAPL_2025-01-02.parquet
```

Repeat per venue/day as needed.

### 9.2 Configure a Simulation

Create a YAML config, e.g. `configs/aapl_twap_nbbo.yml`:

```yaml
symbol: "AAPL"
venues:
  - "NASDAQ"
  - "ARCA"
  - "BATS"
date: "2025-01-02"
parent_order:
  side: "BUY"
  qty: 200000
  start_time: "2025-01-02 09:35:00"
  end_time: "2025-01-02 10:15:00"
  max_participation: 0.15
execution_policy:
  type: "TWAP"
  bucket_minutes: 5
routing_policy:
  type: "NBBO_COST_AWARE"
  params:
    max_venues_per_slice: 3
```

### 9.3 Run Simulation

```bash
python scripts/run_simulation.py     --config configs/aapl_twap_nbbo.yml     --output-dir runs/2025-01-02_AAPL_twap_nbbo
```

### 9.4 Analyze Results

```bash
python scripts/analyze_results.py     --run-dir runs/2025-01-02_AAPL_twap_nbbo
```

The notebook `03_execution_baselines.ipynb` can then load these results for detailed analysis.

---

## 10. Development Path / Phases (Very Important)

This platform is large by design. The recommended **development path** is in phases.

### Phase 1 – Single-Venue L2 Engine (MVP)

- Implement:
  - ITCH-like parser for 1 venue (e.g., NASDAQ).
  - Single `MatchingEngine` and `VenueBook`.
  - Simple **TWAP** execution without SOR (only 1 venue).
- Metrics: IS, slippage.
- This alone is a strong microstructure project.

**Milestone tag:** `v0.1.0`

---

### Phase 2 – L3 Order-Level Simulation

- Add full L3 support:
  - individual orders with IDs.
  - queue position tracking.
  - partial fills.
  - order modification/cancellation.
- Implement simple **POV** strategy.

**Milestone tag:** `v0.2.0`

---

### Phase 3 – Multi-Venue Support (Basic SOR)

- Add multiple venue configs + multiple `MatchingEngine` instances.
- Add `ConsolidatedView` and NBBO computation.
- Implement **NBBO-only routing**.
- Compare single-venue vs multi-venue execution performance.

**Milestone tag:** `v0.3.0`

---

### Phase 4 – Cost-Aware Smart Order Router

- Add **fee model** per venue (maker/taker).
- Implement **cost-aware SOR**:
  - choose venue by all-in expected cost (price + fee).
- Add simple historical statistics for fill/impact per venue.

**Milestone tag:** `v0.4.0`

---

### Phase 5 – Signal-Aware Execution (Advanced)

- Integrate basic **alpha**, **fill**, and **impact** models (optional).
- Adjust schedule and routing based on:
  - short-horizon alpha (be aggressive when signal strong).
  - fill probability (reduce risk of non-completion).
  - impact estimates (avoid over-participation in thin markets).

**Milestone tag:** `v0.5.0`

---

### Phase 6 – Advanced Research Extensions (Optional)

- Reinforcement learning for routing and scheduling.
- Venue toxicity modeling and dynamic venue ranking.
- Dark pool modeling and hidden order strategies.
- SIP vs direct feeds with simulated latency differences.
- More realistic risk checks and throttles.

**Milestone tag:** `v1.x`

---

## 11. Engineering & Code Quality Practices

To make this project **internship / placement ready**:

- Use **type hints** everywhere (`mypy` friendly).
- Add **docstrings** for all major classes and methods.
- Write **unit tests** for:
  - matching engine (edge cases).
  - NBBO calculations.
  - SOR decision logic.
  - metrics computations.
- Keep **scripts** thin; move logic into `src/` modules.
- Log important events with structured logs (`logging` module, JSON logs optional).

---

## 12. What This Project Demonstrates (for Recruiters)

From an engineering manager / quant dev perspective, this project showcases:

- Solid understanding of **US equity market microstructure** (LOB, NBBO, venues).
- Ability to design and implement a **matching engine** and **execution simulator**.
- Familiarity with **multi-venue routing** and costs/fees modeling.
- Experience with **complex data pipelines** (parsing, normalization, replay).
- Good **software engineering practices** (modularity, testing, CLI design).
- Capacity to reason about **latency, slippage, and adverse selection**.

This is not a toy notebook; it is a **systems project** with clear mapping to industry work.

---

## 13. Future Ideas / TODO Backlog

Some ideas to expand further over time:

- Add **portfolio-level execution** (multiple symbols at once).
- Support additional order types:
  - pegged orders, hidden orders, IOC/FOK flags, etc.
- Simulate **dark pools** and midpoint crossing.
- Add **real-time monitoring dashboard** (e.g., using Streamlit / FastAPI + frontend).

---

## 14. License

Planned license: **MIT** (simple and permissive).  
Add `LICENSE` file when making the repository public.

---

## 15. Author

**Lalit Kumar**  
IIT Madras · Quant Finance · Market Microstructure · Execution Research & Systems Engineering

If you’re a recruiter, quant, or engineer interested in this project, feel free to reach out or open a discussion via issues/PRs (once this is on GitHub).

---
# mvmerp
