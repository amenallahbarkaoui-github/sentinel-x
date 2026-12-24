<div align="center">

<br/>

# 🛡️ Sentinel-X

### Production-Grade AI Crypto Trading Bot

**Quantitative Analysis · AI Decision Intelligence · Adaptive Risk Management**

<br/>

<p>
  <img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Freqtrade-2026.3-00BFFF?style=for-the-badge&logo=bitcoin&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tests-83%20passed-22c55e?style=for-the-badge&logo=pytest&logoColor=white"/>
  <img src="https://img.shields.io/badge/License-MIT-6366f1?style=for-the-badge"/>
</p>

<p>
  <img src="https://img.shields.io/badge/LLM-GLM--5.1%20Tool%20Calling-7c3aed?style=flat-square"/>
  <img src="https://img.shields.io/badge/NLP-FinBERT%20Local%20Inference-059669?style=flat-square"/>
  <img src="https://img.shields.io/badge/Exchange-Binance%20Spot-F0B90B?style=flat-square&logo=binance&logoColor=black"/>
  <img src="https://img.shields.io/badge/Sharia%20Mode-Spot%20Only%20%7C%20Scholar%20Review-009900?style=flat-square"/>
</p>

<p>
  <img src="https://img.shields.io/badge/Backtest%20Win%20Rate-92.3%25-22c55e?style=flat-square"/>
  <img src="https://img.shields.io/badge/Profit%20Factor-1.65-0284c7?style=flat-square"/>
  <img src="https://img.shields.io/badge/Max%20Drawdown-0.86%25-16a34a?style=flat-square"/>
  <img src="https://img.shields.io/badge/Trading%20Mode-Long%20Only-8b5cf6?style=flat-square"/>
</p>

<br/>

**A multi-layer AI trading system combining deterministic rules, historical trade memory, financial sentiment analysis and structured LLM reasoning.**

<br/>

[Architecture](#architecture) •
[Decision Pipeline](#decision-pipeline) •
[Performance](#performance) •
[Installation](#installation) •
[Documentation](#table-of-contents)

<br/>

</div>

---

# 📖 Overview

**Sentinel-X** is a multi-layer AI cryptocurrency trading system built on [Freqtrade](https://www.freqtrade.io/).

It combines classical quantitative analysis with a real-time, three-stage decision pipeline that evaluates potential trading opportunities through independent layers of validation.

The system integrates:

- 📊 **Quantitative Analysis** — Multi-timeframe technical indicators.
- 🧠 **Artificial Intelligence** — GLM-5.1 with structured tool calling.
- 📰 **Natural Language Processing** — Local FinBERT financial sentiment analysis.
- 🕸️ **Graph Memory** — Historical trade context and similarity-based retrieval.
- 🛡️ **Risk Management** — ATR-adaptive trailing stops and exposure controls.
- ☪️ **Sharia-Oriented Constraints** — Spot-only, long-only trading with runtime guardrails.
- 📱 **Real-Time Monitoring** — Telegram notifications and remote management.

The conservative trading profile combines `exit_profit_only`, tight ROI targets, adaptive trailing stops and strict runtime restrictions.

```mermaid
flowchart TD
    A["📊 Market Data"] --> D["Market Context"]
    B["📰 Financial News"] --> D
    C[("🕸️ Historical Memory")] --> F

    D --> E["L1 · Rule Engine"]
    E --> F["L2 · Heuristic Validator"]
    F --> G["L3 · GLM-5.1"]

    G --> H{"Trade Approved?"}

    H -->|Yes| I["🛡️ Risk Management"]
    H -->|No| J["Reject Signal"]

    I --> K["Binance Spot"]
    K --> L["Trade Monitoring"]

    L --> M["Trade Outcome"]
    M --> C
    M --> N["📱 Telegram"]

    classDef data fill:#1e3a8a,stroke:#60a5fa,color:#ffffff
    classDef ai fill:#5b21b6,stroke:#a78bfa,color:#ffffff
    classDef success fill:#065f46,stroke:#34d399,color:#ffffff
    classDef danger fill:#991b1b,stroke:#f87171,color:#ffffff
    classDef memory fill:#854d0e,stroke:#facc15,color:#ffffff

    class A,B,D data
    class E,F,G,H ai
    class I,K,L,M,N success
    class J danger
    class C memory
```

> The diagram represents the full live and dry-run decision architecture. Historical backtesting uses the technical analysis path without LLM inference.

---

# 📊 Key Metrics

<div align="center">

| 📅 Backtest Period | 🏆 Win Rate | 💰 Profit Factor | 📉 Max Drawdown | 🧪 Test Suite |
|:------------------:|:-----------:|:----------------:|:---------------:|:-------------:|
| Jan 2025 – Apr 2026 | **92.3%** | **1.65** | **0.86%** | **83 Tests** |

| 💵 Starting Capital | 💸 Net Profit | 📈 Total Trades | ✅ Winning Trades | ❌ Losing Trades |
|:-------------------:|:-------------:|:---------------:|:-----------------:|:----------------:|
| 1,000 USDT | +9.163 USDT | 39 | 36 | 3 |

</div>

```mermaid
pie showData
    title Historical Trade Distribution
    "Winning Trades" : 36
    "Losing Trades" : 3
```

> [!IMPORTANT]
> These metrics originate from a 15-month historical backtest using the conservative technical strategy. The LLM decision layer operates in live and dry-run modes. These results do not establish the performance contribution of the AI layer.

---

# Table of Contents

- [Why Sentinel-X](#why-sentinel-x)
- [Halal Review](#halal-review)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Decision Pipeline](#decision-pipeline)
- [News and Sentiment Analysis](#news-and-sentiment-analysis)
- [Graph Memory](#graph-memory)
- [Risk Management](#risk-management)
- [Performance](#performance)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Testing](#testing)
- [Telegram Interface](#telegram-interface)
- [Security](#security)
- [Disclaimer](#disclaimer)

---

# Why Sentinel-X

Many trading systems rely exclusively on technical indicators or delegate trading decisions directly to a language model.

Sentinel-X combines multiple validation mechanisms into a structured decision pipeline where each component evaluates a different aspect of a potential trade.

| Layer | Responsibility | Primary Objective |
|-------|----------------|-------------------|
| 📊 Technical Analysis | Market structure and indicators | Identify opportunities |
| ⚙️ Rule Engine | Deterministic validation | Eliminate invalid setups |
| 🕸️ Heuristic Validator | Historical and statistical scoring | Evaluate setup quality |
| 🧠 LLM Reasoning | Contextual market analysis | Review complex conditions |
| 🛡️ Risk Manager | Exposure and position controls | Manage capital risk |
| 📈 Trade Lifecycle | Adaptive exit management | Manage open positions |

## Signal Validation Flow

```mermaid
flowchart TD
    A["Raw Market Data"] --> B["15m Technical Indicators"]
    A --> C["1h Trend Analysis"]

    B --> D{"L1 · Rule Engine"}
    C --> D

    D -->|PASS| E{"L2 · Heuristic Validator"}
    D -->|REJECT| X["Discard Signal"]

    E -->|PASS| F{"L3 · GLM-5.1"}
    E -->|REJECT| X

    F -->|APPROVE| G["Trade Entry"]
    F -->|REJECT| X

    G --> H["ATR Adaptive Trailing Stop"]
    H --> I["Trade Exit"]
    I --> J[("Graph Memory")]

    J -.->|Historical Context| E

    classDef input fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef decision fill:#6d28d9,stroke:#c4b5fd,color:#fff
    classDef reject fill:#991b1b,stroke:#f87171,color:#fff
    classDef accept fill:#065f46,stroke:#34d399,color:#fff
    classDef storage fill:#92400e,stroke:#fbbf24,color:#fff

    class A,B,C input
    class D,E,F decision
    class X reject
    class G,H,I accept
    class J storage
```

### Design Principles

- Every automated entry in the full AI pipeline must pass all three decision gates.
- Deterministic rejection prevents unnecessary LLM requests.
- Historical trade outcomes contribute to future confidence assessments.
- Structured tool calling makes model decisions easier to inspect and validate.
- Risk management remains independent of natural-language reasoning.
- Runtime guardrails enforce the conservative trading profile.

This architecture prioritizes selective trade entry, controlled exposure and explainable decision-making.

---

# Halal Review

<div align="center">

### ☪️ Sharia-Oriented Trading Architecture

<img src="https://img.shields.io/badge/Trading-Spot%20Only-009900?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Leverage-Disabled-009900?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Short%20Selling-Disabled-009900?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Margin-Disabled-009900?style=for-the-badge"/>

</div>

<br/>

Sentinel-X is designed to enforce **conservative, commonly requested Sharia-oriented constraints**.

The repository does not self-issue a fatwa or claim universal scholarly certification.

## Trading Restrictions

| Constraint | Status | Implementation |
|------------|:------:|----------------|
| Spot Trading | ✅ Enabled | `trading_mode = spot` |
| Long Positions | ✅ Enabled | Long-only strategy |
| Short Selling | ❌ Disabled | `can_short = False` |
| Margin Trading | ❌ Disabled | Margin mode must remain unset |
| Futures Trading | ❌ Disabled | Spot-only runtime validation |
| Leveraged Trading | ❌ Disabled | Conservative spot profile |
| BTC/USDT | ✅ Allowed | Restricted pair whitelist |
| ETH/USDT | ✅ Allowed | Restricted pair whitelist |
| Other Trading Pairs | ❌ Rejected | Startup validation |
| Profit-Oriented Exits | ✅ Enabled | `exit_profit_only` |

## Runtime Compliance Validation

Runtime guardrails in `SentinelX` refuse to start if the configuration drifts from the conservative profile.

```mermaid
flowchart TD
    A["Bot Startup"] --> B{"Spot Trading?"}

    B -->|Yes| C{"Margin Mode Unset?"}
    B -->|No| X["Startup Rejected"]

    C -->|Yes| D{"Short Selling Disabled?"}
    C -->|No| X

    D -->|Yes| E{"Only Allowed Pairs?"}
    D -->|No| X

    E -->|Yes| F["Configuration Validated"]
    E -->|No| X

    F --> G["Start Sentinel-X"]

    classDef check fill:#1e40af,stroke:#93c5fd,color:#fff
    classDef valid fill:#065f46,stroke:#34d399,color:#fff
    classDef invalid fill:#991b1b,stroke:#f87171,color:#fff

    class A,B,C,D,E check
    class F,G valid
    class X invalid
```

The strategy refuses to start if any of the following conditions are detected:

```python
trading_mode != "spot"
margin_mode is not None
can_short is True
```

The whitelist must also contain exclusively the permitted trading pairs:

```python
ALLOWED_PAIRS = {
    "BTC/USDT",
    "ETH/USDT"
}
```

## Scholar Review Notes

> [!IMPORTANT]
> Whether cryptocurrency itself, stablecoin quotes, exchange custody, asset ownership or settlement mechanisms are permissible remains a matter for your qualified scholar, jurisdiction and personal risk policy.
>
> The code can enforce conservative technical constraints. It cannot issue a binding religious ruling.

The following subjects require independent scholarly assessment:

- The permissibility of individual cryptocurrency assets.
- The permissibility of USDT and its underlying mechanisms.
- Exchange custody and ownership arrangements.
- Actual or constructive possession (*Qabd*).
- Exchange settlement mechanisms.
- Trading practices involving excessive uncertainty or speculation.

**Sentinel-X does not claim official Halal certification.**

---

# Architecture

Sentinel-X follows a modular architecture that separates data ingestion, market analysis, decision-making, trade execution and historical memory.

## System Architecture

```mermaid
flowchart TD

    subgraph DATA["01 · DATA INGESTION"]
        direction TB
        A["Binance REST API"]
        B["RSS News Feeds"]
        C["15m OHLCV"]
        D["1h OHLCV"]
        E["News Ingestion"]

        A --> C
        A --> D
        B --> E
    end

    subgraph ANALYSIS["02 · MARKET ANALYSIS"]
        direction TB
        F["Technical Indicator Engine"]
        G["Higher-Timeframe Alignment"]
        H["FinBERT Sentiment"]
        I["MarketContext · Pydantic v2"]

        F --> I
        G --> I
        H --> I
    end

    subgraph DECISION["03 · AI DECISION ENGINE"]
        direction TB
        J["L1 · Deterministic Rules"]
        K["L2 · Heuristic Scoring"]
        L["L3 · GLM-5.1 Tool Calling"]
        M["DecisionOutput"]

        J -->|PASS| K
        K -->|PASS| L
        L --> M
    end

    subgraph EXECUTION["04 · EXECUTION AND RISK"]
        direction TB
        N["Risk Manager"]
        O["Limit Order Entry"]
        P["ATR Adaptive Trailing"]
        Q["Exit Management"]

        N --> O
        O --> P
        P --> Q
    end

    subgraph MEMORY["05 · PERSISTENCE AND MONITORING"]
        direction TB
        R[("SQLite Graph Memory")]
        S["Telegram Notifications"]
    end

    C --> F
    D --> G
    E --> H

    I --> J
    M -->|APPROVE| N
    Q --> R
    Q --> S
    O --> S
    R -.->|Historical Similarity| K

    J -->|REJECT| X["No Trade"]
    K -->|REJECT| X
    M -->|REJECT| X

    classDef data fill:#1e3a8a,stroke:#60a5fa,color:#fff
    classDef analysis fill:#155e75,stroke:#22d3ee,color:#fff
    classDef ai fill:#5b21b6,stroke:#a78bfa,color:#fff
    classDef execution fill:#065f46,stroke:#34d399,color:#fff
    classDef storage fill:#854d0e,stroke:#facc15,color:#fff
    classDef reject fill:#991b1b,stroke:#f87171,color:#fff

    class A,B,C,D,E data
    class F,G,H,I analysis
    class J,K,L,M ai
    class N,O,P,Q execution
    class R,S storage
    class X reject
```

## End-to-End Trade Sequence

The following sequence illustrates how the major components interact during an approved trading opportunity in live mode.

```mermaid
sequenceDiagram
    autonumber

    participant B as Binance
    participant S as Sentinel-X
    participant M as Graph Memory
    participant AI as GLM-5.1
    participant T as Telegram

    B->>S: 15m and 1h OHLCV
    S->>S: Calculate technical indicators
    S->>S: Build MarketContext
    S->>S: L1 deterministic validation

    alt L1 rejected
        S->>S: Discard signal
    else L1 passed
        S->>M: Retrieve similar setups
        M-->>S: Historical outcomes
        S->>S: L2 confidence scoring

        alt L2 rejected
            S->>S: Discard signal
        else L2 passed
            S->>AI: Send structured MarketContext
            AI-->>S: submit_trading_decision

            alt Trade approved
                S->>S: Validate risk constraints
                S->>B: Submit limit entry
                B-->>S: Order filled
                S->>T: Entry notification

                loop While position is open
                    B-->>S: Updated market data
                    S->>S: Evaluate ROI and ATR stop
                end

                S->>B: Submit exit order
                B-->>S: Exit filled
                S->>M: Store context and outcome
                S->>T: Exit and P&L notification
            else Trade rejected
                S->>S: Discard signal
            end
        end
    end
```

## Operating Modes

Sentinel-X separates historical simulation from real-time AI-assisted decision-making.

```mermaid
flowchart TD
    A["Sentinel-X"] --> B{"Operating Mode"}

    B --> C["Backtesting"]
    B --> D["Dry Run"]
    B --> E["Live Trading"]

    C --> F["Historical OHLCV"]
    F --> G["Technical Analysis"]
    G --> H["Historical Simulation"]

    D --> I["Real-Time Market Data"]
    E --> I

    I --> J["Full AI Decision Pipeline"]
    J --> K{"Execution Mode"}

    K -->|Dry Run| L["Virtual Orders"]
    K -->|Live| M["Real Binance Orders"]

    classDef test fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef dry fill:#854d0e,stroke:#facc15,color:#fff
    classDef live fill:#065f46,stroke:#34d399,color:#fff
    classDef ai fill:#5b21b6,stroke:#a78bfa,color:#fff

    class C,F,G,H test
    class D,L dry
    class E,M live
    class I,J,K ai
```

| Feature | Backtesting | Dry Run | Live |
|---------|:-----------:|:-------:|:----:|
| Technical Analysis | ✅ | ✅ | ✅ |
| Historical Simulation | ✅ | ❌ | ❌ |
| Real-Time Market Data | ❌ | ✅ | ✅ |
| GLM-5.1 Decision Layer | ❌ | ✅ | ✅ |
| Simulated Orders | ✅ | ✅ | ❌ |
| Real Exchange Orders | ❌ | ❌ | ✅ |
| Real Capital Exposure | ❌ | ❌ | ✅ |

---

# Technology Stack

| Layer | Technology | Role |
|-------|-----------|------|
| **Framework** | [Freqtrade 2026.3](https://www.freqtrade.io/) | Trading engine, backtesting and order management |
| **Language** | Python 3.12+ | Async-compatible implementation with full type annotations |
| **Technical Analysis** | [TA-Lib 0.6.8](https://github.com/TA-Lib/ta-lib-python) | C-compiled RSI, MACD, EMA, ATR, ADX and Bollinger indicators |
| **LLM** | [GLM-5.1 via z.ai](https://z.ai/) | OpenAI-compatible API with native tool and function calling |
| **NLP / Sentiment** | [FinBERT](https://huggingface.co/ProsusAI/finbert) | Finance-domain BERT running locally without per-request API costs |
| **Data Contracts** | [Pydantic v2](https://docs.pydantic.dev/) | Strict typed models including `MarketContext` and `DecisionOutput` |
| **Trade Memory** | SQLite + Graph Layer | Similarity-based historical context retrieval |
| **News Feed** | RSS Ingestion | Deduplication and time-decay relevance scoring |
| **Notifications** | Telegram Bot API | Rich HTML entry analysis, exit P&L and startup messages |
| **Testing** | pytest | 83 reported unit and integration tests across modules |

---

# Decision Pipeline

Sentinel-X uses a three-layer decision architecture to evaluate potential trades progressively.

```mermaid
flowchart TD
    A["MarketContext"] --> B

    subgraph L1["LAYER 1 · DETERMINISTIC"]
        B["Technical Validation"]
        B --> C{"All Rules Passed?"}
    end

    subgraph L2["LAYER 2 · HEURISTIC"]
        D["Historical Similarity"]
        E["Volatility Regime"]
        F["Signal Quality"]
        D --> G["Confidence Score"]
        E --> G
        F --> G
        G --> H{"Confidence Accepted?"}
    end

    subgraph L3["LAYER 3 · INTELLIGENT"]
        I["GLM-5.1 Reasoning"]
        I --> J["Structured Tool Call"]
        J --> K{"Entry Approved?"}
    end

    C -->|Yes| D
    C -->|Yes| E
    C -->|Yes| F
    C -->|No| X["Reject"]

    H -->|Yes| I
    H -->|No| X

    K -->|Yes| Y["Execute Trade"]
    K -->|No| X

    style X fill:#991b1b,stroke:#f87171,color:#fff
    style Y fill:#065f46,stroke:#34d399,color:#fff
    style G fill:#1e40af,stroke:#60a5fa,color:#fff
    style I fill:#5b21b6,stroke:#a78bfa,color:#fff
```

---

## L1 — Rule Engine

### Deterministic Technical Validation

The first layer evaluates market structure using predefined quantitative conditions.

Every condition must pass simultaneously before a candidate reaches the next layer.

```mermaid
flowchart TD
    A["Candidate Signal"] --> B{"EMA Trend Valid?"}
    B -->|Yes| C{"RSI Valid?"}
    C -->|Yes| D{"MACD Accelerating?"}
    D -->|Yes| E{"Volume Confirmed?"}
    E -->|Yes| F{"ADX Above 18?"}
    F -->|Yes| G{"ATR Regime Valid?"}
    G -->|Yes| H{"1h Trend Aligned?"}
    H -->|Yes| I["PASS · Forward to L2"]

    B -->|No| X["REJECT"]
    C -->|No| X
    D -->|No| X
    E -->|No| X
    F -->|No| X
    G -->|No| X
    H -->|No| X

    classDef rule fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef pass fill:#065f46,stroke:#34d399,color:#fff
    classDef fail fill:#991b1b,stroke:#f87171,color:#fff

    class B,C,D,E,F,G,H rule
    class I pass
    class X fail
```

### Technical Conditions

| Category | Indicator | Required Condition |
|----------|-----------|--------------------|
| Trend | EMA50 / EMA200 | `EMA50 > EMA200` |
| Trend | EMA Spread | `> 0.2%` |
| Trend | Closing Price | `Close > EMA50` |
| Momentum | RSI | `42 < RSI < 58` |
| Momentum | RSI Direction | Rising over 2 candles |
| Momentum | MACD Histogram | `> 0` |
| Momentum | MACD Acceleration | Increasing over 2 candles |
| Volume | Volume Z-Score | `> 0.5` |
| Market Regime | ADX | `> 18` |
| Volatility | ATR Percentile | `< 0.85` |
| Higher Timeframe | 1h Trend | Non-bearish |
| Higher Timeframe | 1h Close | `Close 1h > EMA50 1h` |

<details>
<summary><b>🔍 View complete rule logic</b></summary>

<br/>

```python
# Illustrative rule logic

# Trend structure
ema50 > ema200
ema_spread_pct > 0.2  # Percentage units
close > ema50

# Momentum
42 < rsi < 58
rsi_rising_2_candles
macd_histogram > 0
macd_accelerating_2_candles

# Volume and market regime
volume_zscore > 0.5
adx > 18
atr_percentile < 0.85

# Higher-timeframe alignment
trend_1h != "bearish"
close_1h > ema50_1h
```

</details>

### Purpose

- Confirm an established upward trend.
- Avoid overbought and oversold conditions.
- Identify increasing bullish momentum.
- Require above-average market participation.
- Avoid extreme volatility spikes.
- Confirm alignment with the higher timeframe.

---

## L2 — Heuristic Validator

### Historical and Statistical Confidence Scoring

The second layer evaluates the quality of signals that passed deterministic validation.

It combines three complementary sources of information.

```mermaid
flowchart TD
    A[("Graph Memory")] --> B["Historical Win Rate"]

    C["ATR Analysis"] --> D["Volatility Regime"]

    E["L1 Validation"] --> F["Signal Quality"]

    B --> G["Heuristic Confidence Score"]
    D --> G
    F --> G

    G --> H{"Confidence Accepted?"}

    H -->|Yes| I["Forward to GLM-5.1"]
    H -->|No| J["Reject Signal"]

    classDef input fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef score fill:#5b21b6,stroke:#a78bfa,color:#fff
    classDef success fill:#065f46,stroke:#34d399,color:#fff
    classDef danger fill:#991b1b,stroke:#f87171,color:#fff

    class A,B,C,D,E,F input
    class G,H score
    class I success
    class J danger
```

### Confidence Components

| Component | Description |
|-----------|-------------|
| **Graph Win Rate** | Historical win rate of structurally similar trading setups |
| **ATR Regime** | Volatility quality relative to the historical baseline |
| **L1 Quality Score** | How comfortably the candidate cleared deterministic thresholds |

The heuristic validator provides an intermediate confidence assessment before invoking the language model.

---

## L3 — LLM with Tool Calling

### Structured AI Reasoning

The final decision layer uses **GLM-5.1** through an OpenAI-compatible API with native tool calling.

The model receives a serialized `MarketContext` and must respond through the `submit_trading_decision` function.

Free-text responses are not accepted as trading decisions.

```mermaid
sequenceDiagram
    autonumber

    participant S as Sentinel-X
    participant P as Pydantic
    participant L as GLM-5.1
    participant G as Decision Gate

    S->>P: Construct MarketContext
    P-->>S: Validated context

    S->>L: Serialized context and tool schema

    Note over L: Evaluate market conditions

    L-->>G: submit_trading_decision

    G->>P: Validate DecisionOutput

    alt Valid structured decision
        P-->>G: Typed decision
        G-->>S: Approve or reject
    else Invalid or free-text response
        P-->>G: Validation failure
        G-->>S: No valid approval
    end
```

### Tool Definition

```python
submit_trading_decision(
    pair,
    action,
    confidence,
    reasoning,
    risk_level,
    market_regime
)
```

### Example Structured Decision

```json
{
  "function": "submit_trading_decision",
  "parameters": {
    "pair": "ETH/USDT",
    "action": "ENTER_LONG",
    "confidence": 0.84,
    "reasoning": "Strong EMA alignment with confirmed MACD acceleration on above-average volume. 1h trend supportive.",
    "risk_level": "LOW",
    "market_regime": "TRENDING_BULL"
  }
}
```

### Decision Contract

| Field | Example | Purpose |
|-------|---------|---------|
| `pair` | `ETH/USDT` | Target trading pair |
| `action` | `ENTER_LONG` | Requested trading action |
| `confidence` | `0.84` | Model confidence assessment |
| `reasoning` | `Strong EMA alignment...` | Human-readable justification |
| `risk_level` | `LOW` | Estimated risk classification |
| `market_regime` | `TRENDING_BULL` | Identified market conditions |

Structured tool calling provides predictable response formats, typed validation and auditable model decisions.

---

# News and Sentiment Analysis

Sentinel-X integrates financial news into its market analysis through RSS ingestion and local FinBERT inference.

## Sentiment Pipeline

```mermaid
flowchart TD
    A["RSS News Feeds"] --> B["News Ingestion"]
    B --> C["Duplicate Removal"]
    C --> D["Time-Decay Relevance"]
    D --> E["FinBERT Local Inference"]

    E --> F["Positive"]
    E --> G["Neutral"]
    E --> H["Negative"]

    F --> I["Sentiment Assessment"]
    G --> I
    H --> I

    E -.->|Fallback| J["LLM Sentiment Analysis"]
    J --> I

    I --> K["MarketContext"]
    K --> L["Decision Pipeline"]

    classDef process fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef ai fill:#5b21b6,stroke:#a78bfa,color:#fff
    classDef positive fill:#065f46,stroke:#34d399,color:#fff
    classDef neutral fill:#854d0e,stroke:#facc15,color:#fff
    classDef negative fill:#991b1b,stroke:#f87171,color:#fff

    class A,B,C,D,I,K,L process
    class E,J ai
    class F positive
    class G neutral
    class H negative
```

## FinBERT

[FinBERT](https://huggingface.co/ProsusAI/finbert) is a financial-domain language model used to classify the sentiment of financial text.

| Property | Description |
|----------|-------------|
| Model | `ProsusAI/finbert` |
| Architecture | Financial-domain BERT |
| Primary Inference | Local |
| Classification | Positive, Neutral, Negative |
| Local API Cost | $0 per inference |
| Fallback | LLM-based sentiment analysis |
| Input | Financial news from RSS feeds |

### News Processing Features

- RSS-based financial news ingestion.
- Duplicate detection and removal.
- Time-decay relevance scoring.
- Local financial sentiment inference.
- LLM fallback support.
- Integration into the broader market context.

Local inference reduces dependency on external sentiment APIs. Computing resources and external fallback requests may still incur costs.

---

# Graph Memory

Sentinel-X uses a SQLite-backed graph memory layer to retain historical trade context and outcomes.

The memory system allows the heuristic validator to retrieve structurally similar historical setups and incorporate their performance into future confidence assessments.

## Historical Feedback Loop

```mermaid
flowchart TD
    A["New Market Context"] --> B["Similarity Retrieval"]

    M[("SQLite Graph Memory")] --> B

    B --> C["Similar Historical Setups"]
    C --> D["Historical Win Rate"]
    D --> E["L2 Confidence Scoring"]

    E --> F["Decision Pipeline"]
    F -->|Approved| G["Trade Execution"]
    G --> H["Trade Closed"]

    H --> I["Store Context and Outcome"]
    I --> M

    F -->|Rejected| J["No Trade"]

    classDef memory fill:#854d0e,stroke:#facc15,color:#fff
    classDef analysis fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef decision fill:#5b21b6,stroke:#a78bfa,color:#fff
    classDef success fill:#065f46,stroke:#34d399,color:#fff
    classDef danger fill:#991b1b,stroke:#f87171,color:#fff

    class M,I memory
    class A,B,C,D analysis
    class E,F decision
    class G,H success
    class J danger
```

## Memory Responsibilities

| Operation | Purpose |
|-----------|---------|
| Context Storage | Preserve historical market conditions |
| Outcome Storage | Record completed trade results |
| Similarity Retrieval | Identify structurally related setups |
| Historical Scoring | Provide contextual win-rate information |
| Persistence | Maintain historical information using SQLite |

The feedback mechanism supports experience-based scoring through historical retrieval. It does not imply automatic retraining of the underlying language model.

---

# Risk Management

Sentinel-X combines position sizing, exposure guards, ROI targets and volatility-adaptive trailing stops.

## Conservative Risk Profile

| Parameter | Value |
|-----------|-------|
| Trading Mode | Spot |
| Position Direction | Long Only |
| Maximum Open Trades | 2 |
| Example Stake Amount | 100 USDT |
| Emergency Stop | -5% |
| Trailing Activation | +1.5% |
| Minimum Trailing Lock Target | +0.3% |
| Exit Profit Only | Enabled |
| Entry Order Type | Limit |
| Exit Order Type | Limit |

## Trade Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Validating

    Validating --> Rejected: Validation failed
    Validating --> PendingEntry: Entry approved

    Rejected --> [*]

    PendingEntry --> OpenPosition: Order filled

    OpenPosition --> Monitoring

    Monitoring --> Monitoring: Update market data
    Monitoring --> TrailingActive: Profit reaches 1.5%
    Monitoring --> ROIExit: ROI target reached
    Monitoring --> EmergencyExit: Hard stop triggered

    TrailingActive --> TrailingActive: Update ATR trail
    TrailingActive --> TrailingExit: Trailing stop triggered
    TrailingActive --> ROIExit: ROI target reached

    ROIExit --> Closed: Exit filled
    EmergencyExit --> Closed: Exit filled
    TrailingExit --> Closed: Exit filled

    Closed --> SaveOutcome
    SaveOutcome --> NotifyTelegram
    NotifyTelegram --> [*]
```

---

## ATR Adaptive Trailing Stoploss

The strategy dynamically adjusts its trailing distance according to current profitability and market volatility.

ATR stands for **Average True Range**, a volatility indicator used to measure the magnitude of price movements.

```mermaid
flowchart TD
    A["Current Trade Profit"] --> B{"Profit below 1.5%?"}

    B -->|Yes| C["Initial -5% Hard Stop"]
    B -->|No| D{"Profit below 3%?"}

    D -->|Yes| E["Trail at 1.0 × ATR%"]
    D -->|No| F{"Profit below 5%?"}

    F -->|Yes| G["Trail at 0.75 × ATR%"]
    F -->|No| H["Trail at 0.5 × ATR%"]

    E --> I["Apply +0.3% Lock Floor"]
    G --> I
    H --> I

    I --> J["Update Trailing Stop"]
    C --> K["Continue Monitoring"]
    J --> K

    classDef check fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef initial fill:#991b1b,stroke:#f87171,color:#fff
    classDef normal fill:#854d0e,stroke:#facc15,color:#fff
    classDef medium fill:#047857,stroke:#34d399,color:#fff
    classDef high fill:#065f46,stroke:#6ee7b7,color:#fff
    classDef lock fill:#5b21b6,stroke:#a78bfa,color:#fff

    class A,B,D,F check
    class C initial
    class E normal
    class G medium
    class H high
    class I,J,K lock
```

### Adaptive Trailing Levels

| Profit Range | Trailing Distance | Behavior |
|--------------|-------------------|----------|
| `< 1.5%` | Initial -5% hard stop | Room for recovery before activation |
| `1.5% → 3%` | `1.0 × ATR%` | Activate adaptive trailing |
| `3% → 5%` | `0.75 × ATR%` | Tighten protection |
| `≥ 5%` | `0.5 × ATR%` | Protect larger unrealized gains |

The ranges describe the trailing calculation before applying any existing stop protection.

### Trailing Formula

```python
trail = atr_percentage * multiplier

lock_floor = max(
    current_profit - trail,
    0.003
)
```

### Example Calculation

Assuming the current trade has reached a profit of **+3.2%** and the current ATR percentage is **1.2%**:

| Component | Value |
|-----------|-------|
| Current Profit | +3.2% |
| ATR | 1.2% |
| Multiplier | 0.75 |
| Trailing Distance | 0.9% |
| Calculated Stop Target | +2.3% |
| Minimum Lock Floor | +0.3% |
| Final Stop Target | **+2.3%** |

```mermaid
flowchart LR
    A["Profit 3.2%"] --> C["3.2% minus 0.9%"]
    B["ATR 1.2% × 0.75"] --> C
    C --> D["Stop Target 2.3%"]

    style A fill:#065f46,stroke:#34d399,color:#fff
    style B fill:#1e40af,stroke:#60a5fa,color:#fff
    style C fill:#5b21b6,stroke:#a78bfa,color:#fff
    style D fill:#065f46,stroke:#34d399,color:#fff
```

> [!NOTE]
> Once trailing activates, the configured minimum profit lock target is +0.3%. Actual execution prices may differ because of liquidity, price gaps, fees and order execution conditions.
>
> In Freqtrade reports, `trailing_stop_loss` may also include hard-floor exits emitted by `custom_stoploss`. The backtest results should be interpreted with this implementation detail in mind.

---

# Performance

<div align="center">

### Historical Backtest — Conservative Mode

<img src="https://img.shields.io/badge/Win%20Rate-92.3%25-16a34a?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Profit%20Factor-1.65-2563eb?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Drawdown-0.86%25-7c3aed?style=for-the-badge"/>

</div>

<br/>

## Backtest Environment

| Parameter | Configuration |
|-----------|---------------|
| Exchange | Binance Spot |
| Trading Profile | Conservative |
| Trading Pairs | BTC/USDT, ETH/USDT |
| Period | January 2025 – April 2026 |
| Duration | 15 months |
| Starting Capital | 1,000 USDT |
| Stake Amount | 100 USDT per trade |
| Trading Fee | 0.10% |
| Primary Timeframe | 15m |
| Informative Timeframe | 1h |
| LLM Inference | Disabled during backtesting |

## Performance Summary

| Metric | Value |
|--------|------:|
| Total Trades | 39 |
| Winning Trades | 36 |
| Losing Trades | 3 |
| **Win Rate** | **92.3%** |
| ROI Exit Win Rate | **100% (36 / 36)** |
| Total Profit | +9.163 USDT |
| Account Return | +0.9163% |
| **Profit Factor** | **1.65** |
| **Max Drawdown** | **0.86%** |
| Minimum Balance Ever | 996.436 USDT |
| Average Winning Trade | +0.65% |
| Average Losing Trade | -4.69% |
| Average Trade Duration | 12h 50m |

## Trade Distribution

```mermaid
flowchart TD
    A["39 Total Trades"]

    A --> B["21 ETH/USDT Trades"]
    A --> C["18 BTC/USDT Trades"]

    B --> D["21 Wins"]
    B --> E["0 Losses"]

    C --> F["15 Wins"]
    C --> G["3 Losses"]

    D --> H["36 Total Wins"]
    F --> H

    E --> I["3 Total Losses"]
    G --> I

    H --> J["92.3% Win Rate"]
    I --> J

    classDef total fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef pair fill:#5b21b6,stroke:#a78bfa,color:#fff
    classDef win fill:#065f46,stroke:#34d399,color:#fff
    classDef loss fill:#991b1b,stroke:#f87171,color:#fff

    class A,J total
    class B,C pair
    class D,E,F,H win
    class G,I loss
```

## Exit Breakdown

| Exit Reason | Count | Avg P&L | Win Rate |
|-------------|:-----:|:-------:|:--------:|
| `roi` | 36 | +0.65% | **100%** |
| `trailing_stop_loss` | 3 | -4.69% | 0% |

```mermaid
pie showData
    title Exit Reason Distribution
    "ROI Exits" : 36
    "Custom Stop Hard Floor" : 3
```

The three losing trades were attributed to the custom-stop hard floor in practice.

## Per-Pair Breakdown

| Pair | Trades | Wins | Losses | Win Rate | Net Profit |
|------|:------:|:----:|:------:|:--------:|-----------:|
| ETH/USDT | 21 | 21 | 0 | **100%** | +12.79 USDT |
| BTC/USDT | 18 | 15 | 3 | 83.3% | -3.624 USDT |

```mermaid
pie showData
    title Trading Activity by Pair
    "ETH/USDT" : 21
    "BTC/USDT" : 18
```

Individual pair values are rounded, which may produce a small difference from the reported aggregate profit.

## Performance Interpretation

The historical results demonstrate a high proportion of profitable trades within the tested period.

However, several factors must be considered:

- The sample contains only 39 completed trades.
- The average losing trade is significantly larger than the average winning trade.
- The reported account-level return is approximately 0.92%.
- ETH/USDT generated the positive net contribution.
- BTC/USDT recorded a negative net result.
- The historical backtest does not measure GLM-5.1 decision performance.

> [!WARNING]
> A high win rate alone does not establish profitability, robustness or future performance. Additional out-of-sample testing, forward testing and dry-run evaluation are necessary.

---

# Project Structure

The project separates trading strategy logic from reusable analytical, AI, persistence and communication modules.

## Repository Architecture

```mermaid
flowchart TD
    ROOT["sentinel-x"]

    ROOT --> USER["user_data"]
    ROOT --> TESTS["tests"]
    ROOT --> CONFIG["Configuration Files"]

    USER --> STRAT["strategies"]
    USER --> MOD["sentinel_modules"]

    STRAT --> MAIN["sentinel_x.py"]

    MOD --> ANALYSIS["Market Analysis"]
    MOD --> AI["Decision Intelligence"]
    MOD --> INFRA["Infrastructure"]
    MOD --> RISK["Risk and Monitoring"]

    ANALYSIS --> IND["indicators.py"]
    ANALYSIS --> NEWS["news_ingestion.py"]
    ANALYSIS --> SENT["sentiment_engine.py"]

    AI --> GATE["decision_gate.py"]
    AI --> GRAPH["graph_memory.py"]

    INFRA --> CONTRACT["contracts.py"]

    RISK --> RM["risk_manager.py"]
    RISK --> TG["telegram_notifier.py"]

    CONFIG --> ENV[".env.example"]
    CONFIG --> GIT[".gitignore"]
    CONFIG --> REQ["requirements.txt"]
    CONFIG --> DOC["README.md"]

    classDef root fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef folder fill:#5b21b6,stroke:#a78bfa,color:#fff
    classDef module fill:#155e75,stroke:#22d3ee,color:#fff
    classDef file fill:#065f46,stroke:#34d399,color:#fff

    class ROOT,MAIN root
    class USER,TESTS,CONFIG,STRAT,MOD folder
    class ANALYSIS,AI,INFRA,RISK module
    class IND,NEWS,SENT,GATE,GRAPH,CONTRACT,RM,TG,ENV,GIT,REQ,DOC file
```

## Strategy

| File | Responsibility |
|------|----------------|
| [`user_data/strategies/sentinel_x.py`](user_data/strategies/sentinel_x.py) | Freqtrade `IStrategy`, entry and exit logic, custom stoploss |

## Core Modules

Located in [`user_data/sentinel_modules/`](user_data/sentinel_modules/).

| Module | Responsibility |
|--------|----------------|
| [`contracts.py`](user_data/sentinel_modules/contracts.py) | Pydantic v2 contracts, `MarketContext`, `DecisionOutput` |
| [`indicators.py`](user_data/sentinel_modules/indicators.py) | Technical analysis library containing 12 indicators |
| [`decision_gate.py`](user_data/sentinel_modules/decision_gate.py) | Three-layer AI decision pipeline |
| [`sentiment_engine.py`](user_data/sentinel_modules/sentiment_engine.py) | FinBERT local inference and LLM fallback |
| [`news_ingestion.py`](user_data/sentinel_modules/news_ingestion.py) | RSS ingestion, deduplication and time-decay scoring |
| [`graph_memory.py`](user_data/sentinel_modules/graph_memory.py) | SQLite-backed historical trade context storage |
| [`risk_manager.py`](user_data/sentinel_modules/risk_manager.py) | Position sizing and exposure guards |
| [`telegram_notifier.py`](user_data/sentinel_modules/telegram_notifier.py) | Rich HTML Telegram notifications |

## Test Modules

| File | Coverage |
|------|----------|
| [`conftest.py`](tests/conftest.py) | Shared pytest configuration and fixtures |
| [`test_contracts.py`](tests/test_contracts.py) | Pydantic contract validation |
| [`test_indicators.py`](tests/test_indicators.py) | Technical indicator computation |
| [`test_decision_gate.py`](tests/test_decision_gate.py) | Decision pipeline validation |
| [`test_sentiment_engine.py`](tests/test_sentiment_engine.py) | Sentiment inference |
| [`test_news_ingestion.py`](tests/test_news_ingestion.py) | RSS ingestion and deduplication |
| [`test_graph_memory.py`](tests/test_graph_memory.py) | Historical memory operations |
| [`test_telegram_notifier.py`](tests/test_telegram_notifier.py) | Telegram message formatting |

## Root Files

| File | Purpose |
|------|---------|
| `.env.example` | Environment variable template |
| `.gitignore` | Version control exclusions |
| `requirements.txt` | Python dependencies |
| `README.md` | Project documentation |

---

# Installation

## Prerequisites

- Python 3.12+
- pip
- Git
- TA-Lib
- Freqtrade dependencies
- GLM-5.1 API credentials for AI-assisted operation
- Telegram Bot credentials (optional)

## Installation Workflow

```mermaid
flowchart TD
    A["Clone Repository"] --> B["Create Virtual Environment"]
    B --> C["Install TA-Lib"]
    C --> D["Install Dependencies"]
    D --> E["Configure Environment Variables"]
    E --> F["Configure Freqtrade"]
    F --> G["Run Tests"]
    G --> H["Download Historical Data"]
    H --> I["Backtesting"]
    I --> J["Dry-Run Validation"]

    classDef setup fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef config fill:#5b21b6,stroke:#a78bfa,color:#fff
    classDef ready fill:#065f46,stroke:#34d399,color:#fff

    class A,B,C,D setup
    class E,F config
    class G,H,I,J ready
```

## 1. Clone the Repository

```bash
git clone https://github.com/amenallahbarkaoui-github/sentinel-x.git

cd sentinel-x
```

## 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### Windows

```powershell
.venv\Scripts\activate
```

### Linux / macOS

```bash
source .venv/bin/activate
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

## 3. Install TA-Lib

The project uses TA-Lib for high-performance technical indicator calculations.

```bash
pip install TA-Lib==0.6.8
```

If a compatible wheel is unavailable, install the appropriate native dependencies for your operating system.

<details>
<summary><b>🪟 Windows — Manual installation</b></summary>

<br/>

Pre-built wheels may also be available from [ta-lib-build](https://github.com/cgohlke/talib-build).

Select a wheel compatible with your Python version, architecture and project dependency requirements.

```bash
pip install path/to/compatible-ta-lib-wheel.whl
```

The original manual installation pattern was:

```bash
pip install TA_Lib-0.4.xx-cpXX-cpXX-win_amd64.whl
```

Replace the placeholder with a compatible wheel. Older `0.4.x` wheels may conflict with the project's current dependency requirements.

</details>

<details>
<summary><b>🐧 Linux / macOS — Native installation</b></summary>

<br/>

For systems requiring manual compilation, follow the appropriate native installation instructions from [TA-Lib](https://ta-lib.org/).

The following is the legacy native `0.4.0` installation procedure:

```bash
wget https://prdownloads.sourceforge.net/ta-lib/ta-lib-0.4.0-src.tar.gz

tar -xzf ta-lib-0.4.0-src.tar.gz

cd ta-lib

./configure

make

sudo make install

cd ..
```

This legacy procedure is retained for reference. Verify native library compatibility with the Python wrapper before using it.

</details>

## 4. Install Dependencies

```bash
pip install -r requirements.txt
```

## 5. Configure Credentials

### Linux / macOS

```bash
cp .env.example .env
```

### Windows PowerShell

```powershell
Copy-Item .env.example .env
```

Edit the `.env` file with your credentials.

---

# Configuration

## Environment Variables

Create a `.env` file using the provided template.

```env
# ======================================
# GLM-5.1 — z.ai
# ======================================

LLM_API_KEY=your_api_key
LLM_BASE_URL=https://api.z.ai/api/coding/paas/v4
LLM_MODEL=glm-5.1

# ======================================
# Telegram — Optional but recommended
# ======================================

TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id
```

| Variable | Required | Description |
|----------|:--------:|-------------|
| `LLM_API_KEY` | AI Mode | z.ai API authentication key |
| `LLM_BASE_URL` | AI Mode | OpenAI-compatible API endpoint |
| `LLM_MODEL` | AI Mode | Selected language model |
| `TELEGRAM_BOT_TOKEN` | Optional | Telegram bot authentication |
| `TELEGRAM_CHAT_ID` | Optional | Notification destination |

Check [z.ai](https://z.ai/) for current free-tier availability, model access, pricing and usage limits.

## Freqtrade Configuration

Key fields for `user_data/config.json`:

```json
{
  "trading_mode": "spot",
  "max_open_trades": 2,
  "stake_currency": "USDT",
  "stake_amount": 100,
  "dry_run": true,
  "exit_profit_only": true,
  "exchange": {
    "name": "binance",
    "key": "",
    "secret": "",
    "pair_whitelist": [
      "BTC/USDT",
      "ETH/USDT"
    ]
  }
}
```

These are the relevant configuration fields. Merge them into a complete Freqtrade configuration.

## Configuration Reference

| Parameter | Value | Description |
|-----------|-------|-------------|
| `trading_mode` | `spot` | Restricts trading to spot markets |
| `max_open_trades` | `2` | Maximum simultaneous positions |
| `stake_currency` | `USDT` | Trading quote currency |
| `stake_amount` | `100` | Example capital allocation per trade |
| `dry_run` | `true` | Enables paper trading |
| `exit_profit_only` | `true` | Restricts applicable exit signals to profitable conditions |
| `pair_whitelist` | BTC and ETH | Permitted trading pairs |

> [!WARNING]
> Keep `dry_run` enabled during initial testing.
>
> Live trading requires setting `"dry_run": false` and configuring exchange API credentials. Complete independent risk assessment and forward testing before enabling real orders.

---

# Usage

## 1. Download Historical Data

Download historical OHLCV data for both supported timeframes.

```bash
freqtrade download-data \
  --config user_data/config.json \
  --timerange 20250101-20260401 \
  --timeframes 15m 1h
```

## 2. Run Backtesting

Execute the historical simulation with a monthly breakdown.

```bash
freqtrade backtesting \
  --strategy SentinelX \
  --config user_data/config.json \
  --timerange 20250101-20260401 \
  --breakdown month
```

## 3. Start Paper Trading

Start Sentinel-X with `dry_run` enabled.

```bash
freqtrade trade \
  --strategy SentinelX \
  --config user_data/config.json
```

## Execution Workflow

```mermaid
flowchart TD
    A["Historical Data Download"] --> B["Backtesting"]
    B --> C["Performance Evaluation"]
    C --> D["Dry-Run Trading"]
    D --> E["AI Decision Monitoring"]
    E --> F["Risk and Execution Review"]

    F --> G{"Validation Satisfactory?"}

    G -->|No| H["Review Configuration"]
    H --> B

    G -->|Yes| I["Independent Live Deployment Decision"]

    classDef process fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef review fill:#5b21b6,stroke:#a78bfa,color:#fff
    classDef warning fill:#854d0e,stroke:#facc15,color:#fff
    classDef finish fill:#065f46,stroke:#34d399,color:#fff

    class A,B,C,D process
    class E,F,G review
    class H warning
    class I finish
```

---

# Testing

<div align="center">

<img src="https://img.shields.io/badge/pytest-83%20Tests-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white"/>
<img src="https://img.shields.io/badge/Reported%20Status-All%20Passing-22c55e?style=for-the-badge"/>

</div>

<br/>

The project reports **83 passing tests** covering unit and integration behavior across its core modules.

## Test Coverage Architecture

```mermaid
flowchart TD
    A["pytest · 83 Tests"]

    A --> B["Data Validation"]
    A --> C["Trading Intelligence"]
    A --> D["News and NLP"]
    A --> E["Infrastructure"]

    B --> F["Pydantic Contracts"]
    B --> G["Technical Indicators"]

    C --> H["L1 Rule Engine"]
    C --> I["L2 Heuristic Validator"]
    C --> J["L3 Decision Gate"]

    D --> K["FinBERT Inference"]
    D --> L["RSS Deduplication"]

    E --> M["Graph Memory CRUD"]
    E --> N["Telegram Formatting"]

    classDef root fill:#065f46,stroke:#34d399,color:#fff
    classDef category fill:#5b21b6,stroke:#a78bfa,color:#fff
    classDef test fill:#1e40af,stroke:#60a5fa,color:#fff

    class A root
    class B,C,D,E category
    class F,G,H,I,J,K,L,M,N test
```

## Run the Full Test Suite

```bash
pytest tests/ -v
```

## Run Individual Modules

### Decision Pipeline

```bash
pytest tests/test_decision_gate.py -v
```

### Sentiment Engine

```bash
pytest tests/test_sentiment_engine.py -v
```

### Technical Indicators

```bash
pytest tests/test_indicators.py -v
```

### Data Contracts

```bash
pytest tests/test_contracts.py -v
```

### Graph Memory

```bash
pytest tests/test_graph_memory.py -v
```

### News Ingestion

```bash
pytest tests/test_news_ingestion.py -v
```

### Telegram Notifications

```bash
pytest tests/test_telegram_notifier.py -v
```

## Coverage Areas

- Technical indicator computation.
- Pydantic contract validation.
- All three decision gate layers.
- FinBERT sentiment inference.
- News ingestion and deduplication.
- Graph memory CRUD operations.
- Telegram message formatting.

---

# Telegram Interface

Sentinel-X integrates with Telegram for real-time monitoring, trading notifications and remote management.

## Communication Architecture

```mermaid
sequenceDiagram
    autonumber

    participant U as User
    participant T as Telegram Bot
    participant S as Sentinel-X

    S->>T: Startup notification
    T-->>U: Mode, pairs and wallet

    U->>T: /status
    T->>S: Request open positions
    S-->>T: Current trades and P&L
    T-->>U: Formatted response

    S->>T: Trade entry event
    T-->>U: Indicators and AI reasoning

    S->>T: Trade exit event
    T-->>U: Profit, duration and exit reason

    U->>T: /profit
    T->>S: Request performance summary
    S-->>T: Cumulative results
    T-->>U: Profit summary
```

## Available Commands

| Command | Action |
|---------|--------|
| `/status` | Display open trades and unrealized P&L |
| `/profit` | Display cumulative profit summary |
| `/balance` | Display wallet balance |
| `/trades` | Display the last 10 closed trades |
| `/forcebuy ETH/USDT` | Request manual entry, simulated in dry-run mode |
| `/forceexit all` | Request closure of all positions |
| `/stop` | Stop the bot |
| `/start` | Start the bot |

Manual command availability depends on the active Freqtrade version and configuration.

## Automatic Notifications

### 🚀 Startup Notification

- Trading mode.
- Supported trading pairs.
- Wallet information.
- Configuration summary.

### 📈 Entry Notification

- Technical indicator snapshot.
- LLM reasoning.
- Sentiment score.
- Confidence level.

### 📉 Exit Notification

- Realized profit and loss.
- Trade duration.
- Exit reason.

Notifications are formatted using rich Telegram HTML messages.

> [!CAUTION]
> Manual trading commands can affect real positions when live trading is enabled. Restrict Telegram access to authorized users.

---

# Security

Sentinel-X incorporates configuration restrictions, structured AI validation and conservative exchange permission practices.

## Security Architecture

```mermaid
flowchart TD
    A["Environment Credentials"] --> B["API Authentication"]

    B --> C["Binance Exchange"]
    B --> D["GLM-5.1 API"]
    B --> E["Telegram Bot API"]

    C --> F["Read Permission"]
    C --> G["Trade Permission"]
    C -.-> H["Withdrawal Disabled"]

    D --> I["Structured Tool Calling"]
    I --> J["Pydantic Validation"]

    E --> K["Authorized Access"]

    J --> L["Decision Gate"]
    L --> M["Runtime Risk Controls"]

    classDef auth fill:#1e40af,stroke:#60a5fa,color:#fff
    classDef secure fill:#065f46,stroke:#34d399,color:#fff
    classDef disabled fill:#991b1b,stroke:#f87171,color:#fff
    classDef ai fill:#5b21b6,stroke:#a78bfa,color:#fff

    class A,B,C,D,E auth
    class F,G,K,M secure
    class H disabled
    class I,J,L ai
```

The diagram illustrates the recommended credential and permission configuration.

## Security Guidelines

### Credential Protection

- Never commit `.env` to version control.
- `.env` is excluded through `.gitignore`.
- Never expose exchange API keys in public repositories.
- Keep Telegram bot tokens private.
- Protect LLM API credentials.
- Review configuration files before committing changes.

### Exchange Permissions

Use the minimum required Binance API permissions.

| Permission | Recommended Status |
|------------|:------------------:|
| Read Access | ✅ Enabled |
| Spot Trading | ✅ Enabled |
| Withdrawals | ❌ Disabled |
| Margin Trading | ❌ Disabled |
| Futures Trading | ❌ Disabled |

### Trading Safety

- Validate strategy behavior in dry-run mode before live deployment.
- Keep the conservative runtime guardrails enabled.
- Restrict trading to the approved pair whitelist.
- Use limit orders for entry and exit.
- Monitor API connectivity and order execution.
- Review risk exposure before changing stake amounts.

The strategy uses limit entry and exit orders to control acceptable execution prices and reduce exposure to market-order slippage. Limit orders may remain unfilled.

### AI Safety

- LLM inference is activated only in live and dry-run modes.
- Historical backtesting uses pure technical analysis.
- Free-text responses cannot directly authorize trades.
- Structured decisions are validated through typed contracts.
- Deterministic rules filter candidates before model invocation.
- Runtime trading restrictions remain independent of model reasoning.

---

# Disclaimer

> [!CAUTION]
> **For educational and research purposes only.**
>
> Cryptocurrency trading carries substantial risk of financial loss. Past backtest performance does not guarantee future returns.
>
> Never invest more than you can afford to lose.
>
> Always validate the strategy in dry-run mode before going live.

## Financial Disclaimer

Sentinel-X is an experimental software project provided for educational, research and development purposes.

Nothing in this repository constitutes financial advice, investment advice or a recommendation to purchase or sell any financial asset.

Users remain responsible for their trading decisions, exchange accounts, configuration choices and financial outcomes.

## Artificial Intelligence Disclaimer

AI-generated decisions may contain incorrect assumptions, incomplete assessments or inconsistent reasoning.

Structured tool calling and deterministic validation reduce certain implementation risks but cannot guarantee correct market predictions or profitable trading outcomes.

## Backtesting Disclaimer

Historical simulations are subject to limitations including:

- Limited sample size.
- Changing market conditions.
- Overfitting.
- Liquidity constraints.
- Trading fees.
- Execution differences.
- Historical data quality.
- Differences between simulated and live trading.

The reported backtest evaluates the technical strategy without the live LLM decision layer.

## Religious Disclaimer

Sentinel-X implements conservative, Sharia-oriented technical restrictions.

The project does not issue religious rulings, provide a fatwa or claim universal Halal certification.

Users should consult qualified Islamic scholars regarding the permissibility of cryptocurrency assets, stablecoins, exchange custody, settlement mechanisms and their individual trading practices.

---

<div align="center">

<br/>

# 🛡️ Sentinel-X

### Quantitative Analysis · Artificial Intelligence · Risk Management

<br/>

Built with

[Freqtrade](https://www.freqtrade.io/) ·
[FinBERT](https://huggingface.co/ProsusAI/finbert) ·
[GLM-5.1](https://z.ai/) ·
[Pydantic](https://docs.pydantic.dev/) ·
[TA-Lib](https://ta-lib.org/)

<br/>

<img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/AI-Structured%20Reasoning-7c3aed?style=flat-square"/>
<img src="https://img.shields.io/badge/Trading-Spot%20Only-059669?style=flat-square"/>
<img src="https://img.shields.io/badge/License-MIT-6366f1?style=flat-square"/>

<br/>
<br/>

**Developed by [Amenallah Barkaoui](https://github.com/amenallahbarkaoui-github)**

<br/>

[⬆ Back to Top](#%EF%B8%8F-sentinel-x)

<br/>

</div>