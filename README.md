<div align="center">

# 🛡️ Sentinel-X

**A Freqtrade strategy for long-only spot trading on Binance**

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Freqtrade](https://img.shields.io/badge/Freqtrade-2026.3-0284c7?style=flat-square)
![FinBERT](https://img.shields.io/badge/FinBERT-local-059669?style=flat-square)
![GLM](https://img.shields.io/badge/GLM--5.1-tool%20calling-7c3aed?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-64748b?style=flat-square)

[Architecture](#architecture) · [Entry decisions](#entry-decisions) · [Exits](#exits) · [Backtest](#backtest) · [Quick start](#quick-start) · [Code map](#code-map)

</div>

Sentinel-X looks for rising momentum on **15-minute candles** and checks the **hourly trend** before considering a purchase. In dry-run and live modes, it compares each candidate with past trades and asks GLM-5.1 to review the market data and news sentiment. Freqtrade manages orders and exits.

## Architecture

```mermaid
flowchart TD
    B["Binance Spot"] -->|15m candles| I["Trend, momentum and volume"]
    B -->|1h candles| H["Hourly trend"]
    R["RSS news"] --> D["Remove duplicates and weight by age"]
    D --> F["FinBERT sentiment"]
    I --> C["MarketContext"]
    H --> C
    F --> C
    C --> G["Entry review"]
    G -->|Approved| T["Freqtrade order management"]
    T -->|Closed trade| M[("SQLite trade memory")]
    M -.->|Similar setups| G
    T -->|Entry and exit alerts| N["Telegram"]
    classDef focus fill:#164e63,color:#fff,stroke:#0891b2
    class C,G focus
```

**What changes by mode?** The historical results below cover technical analysis only. The full decision process runs in dry-run and live trading.

```mermaid
flowchart TD
    A["15m and 1h technical signals"] --> B{"Run mode"}
    B -->|Backtest| C["Simulate historical trades"]
    B -->|Dry run or live| D["Three-stage entry review"]
    D -->|Approved in dry run| E["Simulate an order"]
    D -->|Approved in live mode| F["Submit a Binance spot order"]
```

### Startup checks and Sharia review

The strategy refuses to start if trading mode differs from `spot`, margin mode is set, shorting is enabled, or the whitelist includes any pair outside **BTC/USDT** and **ETH/USDT**.

These checks support a Sharia-oriented trading profile. They do not establish religious certification. Consult a qualified scholar about the assets, USDT settlement and exchange custody.

## Entry decisions

An early rejection skips the remaining stages. For example, a bearish hourly trend rules out an entry even if 15-minute momentum is rising. That candidate never reaches GLM-5.1.

```mermaid
flowchart TD
    A["Candidate setup"] --> L1{"1. All rules pass?"}
    L1 -->|Yes| L2{"2. Enough confidence?"}
    M[("Similar trades")] -.-> L2
    L2 -->|Yes| L3{"3. GLM-5.1 approves?"}
    L1 -->|No| X["Skip entry"]
    L2 -->|No| X
    L3 -->|No| X
    L3 -->|Yes| Y["Limit entry"]
    style X fill:#881337,color:#fff,stroke:#e11d48
    style Y fill:#065f46,color:#fff,stroke:#10b981
```

### 1. Technical rules

| Check | Required conditions |
| --- | --- |
| Trend | EMA50 above EMA200, spread above 0.2%, close above EMA50 |
| Momentum | RSI strictly between 42 and 58 and rising over two candles |
| MACD | Positive histogram with two-candle acceleration |
| Participation | Volume z-score above 0.5 |
| Market conditions | ADX above 18 and ATR percentile below 0.85 |
| Hourly confirmation | Non-bearish trend and hourly close above hourly EMA50 |

### 2. Confidence score

The validator combines the win rate of similar historical setups, current volatility relative to its baseline, and how far the indicators cleared the first stage’s thresholds.

### 3. Structured model decision

GLM-5.1 receives a serialized `MarketContext` through the z.ai API. The strategy requires a `submit_trading_decision` tool call. A free-text answer cannot authorize an entry.

<details>
<summary>Example tool arguments for ETH/USDT</summary>

```json
{
  "pair": "ETH/USDT",
  "action": "ENTER_LONG",
  "confidence": 0.84,
  "reasoning": "MACD momentum is rising on above-average volume. The hourly close remains above EMA50.",
  "risk_level": "LOW",
  "market_regime": "TRENDING_BULL"
}
```

</details>

## Exits

After a fill, the strategy monitors its return on investment (ROI) target and protective stop. As profit grows, it tightens the trailing distance using average true range (ATR), a measure of price movement.

```mermaid
flowchart TD
    O["Open position"] --> R{"ROI target met?"}
    R -->|Yes| E["Request exit"]
    R -->|No| T{"Trailing active?"}
    T -->|No| H["Initial stop at -5%"]
    T -->|Yes| A["ATR-based trailing stop"]
    H --> S{"Stop reached?"}
    A --> S
    S -->|Yes| E
    S -->|No| O
    E -->|Filled| C["Record outcome and send alert"]
```

| Profit threshold reached | Trailing distance |
| --- | --- |
| Below +1.5% before activation | Initial stop only |
| +1.5% | 1.00 × ATR% |
| +3.0% | 0.75 × ATR% |
| +5.0% | 0.50 × ATR% |

After activation, the target stop is `max(current profit − trailing distance, +0.3%)`. At **+3.2%** profit with **1.2%** ATR, the distance is **0.9%**, giving a target stop of **+2.3%**. Actual fills can differ. Protective stops can close a losing trade even with `exit_profit_only` enabled.

## Backtest

**36 of 39 trades won (92.3%).** The reported net gain was **9.163 USDT**, about **0.92%** of the starting balance. The average loss was over seven times the average win.

```mermaid
flowchart TD
    A["39 closed trades"] --> B["ETH/USDT · 21 trades"]
    A --> C["BTC/USDT · 18 trades"]
    B --> D["21 wins · +12.79 USDT"]
    C --> E["15 wins, 3 losses · -3.624 USDT"]
    style D fill:#065f46,color:#fff,stroke:#10b981
    style E fill:#881337,color:#fff,stroke:#e11d48
```

Binance Spot · 1 Jan 2025 to 1 Apr 2026 · 1,000 USDT starting balance · 100 USDT per trade · 0.10% fee

| Profit factor | Max drawdown | Lowest balance | Average duration |
| ---: | ---: | ---: | ---: |
| 1.65 | 0.86% | 996.436 USDT | 12h 50m |

| Reported exit | Trades | Average return | Wins |
| --- | ---: | ---: | ---: |
| `roi` | 36 | +0.65% | 36 |
| `trailing_stop_loss` | 3 | −4.69% | 0 |

The three losses came from the initial protective stop. Freqtrade can group these under `trailing_stop_loss` because the strategy uses `custom_stoploss`. Pair figures are rounded.

> This small historical sample does not measure the effect of GLM-5.1 or establish expected live returns. Cryptocurrency trading can result in substantial losses.

## Quick start

Use Python 3.12+ and a compatible [TA-Lib](https://github.com/TA-Lib/ta-lib-python) installation. The project lists TA-Lib 0.6.8 and [Freqtrade](https://www.freqtrade.io/) 2026.3.

### 1. Install dependencies

```bash
git clone https://github.com/amenallahbarkaoui-github/sentinel-x.git
cd sentinel-x
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on Linux or macOS, or `.venv\Scripts\Activate.ps1` in Windows PowerShell.

```bash
python -m pip install -r requirements.txt
```

### 2. Configure paper trading

If you do not have a configuration, run `freqtrade new-config --config user_data/config.json`. Merge these fields into the complete configuration. Leave margin mode unset.

```json
{
  "trading_mode": "spot",
  "dry_run": true,
  "max_open_trades": 2,
  "stake_currency": "USDT",
  "stake_amount": 100,
  "exit_profit_only": true,
  "exchange": {
    "name": "binance",
    "key": "",
    "secret": "",
    "pair_whitelist": ["BTC/USDT", "ETH/USDT"]
  }
}
```

Copy `.env.example` to `.env` and fill in the model credentials for dry-run or live mode. Telegram is optional.

```dotenv
LLM_API_KEY=your_api_key
LLM_BASE_URL=https://api.z.ai/api/coding/paas/v4
LLM_MODEL=glm-5.1

TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=
```

Keep credentials out of version control. For live use, restrict exchange permissions to reading and trading. Disable withdrawals.

### 3. Run a historical simulation

```bash
freqtrade download-data --config user_data/config.json --timerange 20250101-20260401 --timeframes 15m 1h
freqtrade backtesting --strategy SentinelX --config user_data/config.json --timerange 20250101-20260401 --breakdown month --dry-run-wallet 1000 --fee 0.001
```

### 4. Start paper trading

Confirm that `dry_run` is `true` before starting. This mode exercises the model review without submitting real orders.

```bash
freqtrade trade --strategy SentinelX --config user_data/config.json
```

## Telegram

Startup alerts summarize the configuration, wallet and pairs. Entry alerts include indicators, sentiment, confidence and model reasoning. Exit alerts report profit or loss, duration and exit reason.

| Command | Purpose |
| --- | --- |
| `/status` | Inspect open trades and unrealized returns |
| `/profit`, `/balance` | Review cumulative returns or wallet balance |
| `/trades` | Show recent closed trades |
| `/stop`, `/start` | Stop or resume trading |
| `/forcebuy ETH/USDT`, `/forceexit all` | Request manual entry or close all positions, where enabled |

Manual commands can affect real positions in live mode. Restrict access to authorized users.

## Code map

Start with [sentinel_x.py](user_data/strategies/sentinel_x.py) for Freqtrade callbacks, entry and exit logic, and the custom stop. Supporting modules live in [user_data/sentinel_modules](user_data/sentinel_modules/).

| Module | Responsibility |
| --- | --- |
| [contracts.py](user_data/sentinel_modules/contracts.py) | Validate `MarketContext` and `DecisionOutput` with Pydantic v2 |
| [indicators.py](user_data/sentinel_modules/indicators.py) | Calculate technical indicators with TA-Lib |
| [news_ingestion.py](user_data/sentinel_modules/news_ingestion.py) | Collect, deduplicate and weight RSS items |
| [sentiment_engine.py](user_data/sentinel_modules/sentiment_engine.py) | Score news with local [FinBERT](https://huggingface.co/ProsusAI/finbert) inference and an LLM fallback |
| [decision_gate.py](user_data/sentinel_modules/decision_gate.py) | Evaluate rules, confidence and model decisions |
| [graph_memory.py](user_data/sentinel_modules/graph_memory.py) | Store trade outcomes in SQLite and retrieve similar setups |
| [risk_manager.py](user_data/sentinel_modules/risk_manager.py) | Check position size and exposure |
| [telegram_notifier.py](user_data/sentinel_modules/telegram_notifier.py) | Format and deliver Telegram alerts |

## Testing

The project reports 83 tests covering contracts, indicators, entry decisions, sentiment, RSS deduplication, trade memory and Telegram formatting.

```bash
python -m pytest tests/ -v
python -m pytest tests/test_decision_gate.py -v
python -m pytest tests/test_sentiment_engine.py -v
python -m pytest tests/test_indicators.py -v
```
