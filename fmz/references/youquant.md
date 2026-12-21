> Part of the `fmz` skill. File paths below are relative to the skill directory (the folder that holds `SKILL.md`).

# YouQuant (优宽, youquant.com)

YouQuant runs the same platform as FMZ for mainland China markets. The MCP tools, the languages, `args`, templates, robots, logs, frontends and the backtest engine are the same, so `SKILL.md` and the language files apply. This file is what differs. Accounts, keys, nodes and strategies are separate from fmz.com: a strategy id or key of one site means nothing on the other.

Venues: `Futures_CTP` (domestic futures, live and backtest) and `Futures_Futu` (Futu Securities, live only: the cloud backtest has no data for it). Ignore the crypto parts of the other files: `BTC_USDT`, `swap`, funding, `SetMarginLevel`, web3.

Documentation (Chinese): grep `references/youquant-api.zh.md` for a function (`#### exchange.SetContractType`) and `references/youquant-user-guide.zh.md` for concepts (`## 商品期货`, `### 模拟交易`, `## 托管者`). The `api.en.md` / `api.zh.md` files describe the crypto platform; where they disagree with the YouQuant files, the YouQuant files win.

## Strategy skeleton

The account is a connection to the futures company's front server. Until it is logged in, every call fails, and it drops outside trading hours, so check it in every pass of the loop:

```javascript
function main() {
    while (true) {
        if (!exchange.IO("status")) {
            LogStatus(_D(), "waiting for the futures counter");
            Sleep(1000);
            continue;
        }
        var info = exchange.SetContractType("rb2705");
        var t = info && exchange.GetTicker();
        if (t) {
            LogStatus(_D(), "last", t.Last);
            // signals and orders
        }
        Sleep(1000);
    }
}
```

`exchange.IO("isMarketOpen", "rb")` returns `{isOpen, ...}` for a product: do not order while it is closed. Futu needs no `IO("status")` check.

## Contracts

| Exchange | Code | Example |
|---|---|---|
| SHFE, INE, DCE | lower case + 4 digits | `rb2705`, `sc2703`, `i2705` |
| CFFEX | upper case + 4 digits | `IF2703` |
| CZCE | upper case + **3** digits | `MA705`, `TA705` |

- `rb888` = main continuous contract, `rb889` = second main, `rb000` = index. They trade **only in a backtest**. Live they give market data and an order on them is refused: order the concrete contract. For the current main contract, take `InstrumentID` from the object `exchange.SetContractType("rb888")` returns.
- Main contracts roll. A live strategy must notice that the main contract changed, close the old position and open the new one; keep the concrete code of the open position (`GetPositions()[i].Symbol`), do not assume it equals today's main.
- Amounts are lots (手), whole numbers. `VolumeMultiple` (contract multiplier), `PriceTick` and `MinLimitOrderVolume` are in the object `SetContractType` returns; `GetMarkets()` lists only contracts already subscribed.

## Opening and closing

The direction says both the side and open/close:

| Direction | Order | Meaning |
|---|---|---|
| `buy` / `sell` | buy / sell | open long / open short |
| `closebuy` / `closesell` | sell / buy | close long / close short (yesterday's position) |
| `closebuy_today` / `closesell_today` | sell / buy | close the part opened today |

`exchange.CreateOrder("rb2705", "closebuy", price, 1)`, or `SetDirection("closebuy")` followed by `Sell`. An opposite `sell` does not reduce a long position: it opens a short.

SHFE and INE keep today's and yesterday's positions apart, and closing with the wrong one is rejected live: read `GetPositions()` (`Type`: `PD_LONG`, `PD_SHORT`, `PD_LONG_YD`, `PD_SHORT_YD`) and close each part with its own direction. **The backtest does not separate them**, so this mistake never shows up there.

Limit prices must be on the tick and inside the day's limit-up/limit-down range.

## Push

`ctx.subscribe` / `ctx.poll` work with CTP: ticker, bbo, depth (5 levels only), trade, kline and private (orders and fills). There is no all-market `tickers` channel; pass an array of symbols instead. `ctx.order` places orders; `ctx.submit` works only on simulated-trading accounts. Details: `#### ctx.subscribe` in `references/youquant-api.zh.md`.

## Backtest

```json
{"strategy_id": 1, "begin": "2026-11-02", "end": "2026-11-06", "period": "1h",
 "exchanges": [{"exchange": "Futures_CTP", "pair": "FUTURES", "balance": 1000000}]}
```

`pair` is always `FUTURES`; the contract is chosen in the code. Balance is CNY: with the default 10000 many products cannot open one lot. `begin` / `end` are UTC, so `2026-11-02` starts at 08:00 Beijing time, and a night session (21:00 Beijing time) starts at 13:00 UTC. Commodity options have no history data.

The local engine (`references/backtest-local.md`) takes the same market in its header: `exchanges: [{"eid":"Futures_CTP","currency":"FUTURES","balance":1000000}]`; its `start` / `end` are the machine's local time.

A robot account works the same way: `exchanges: [{platform_id, pair: "FUTURES"}]`.

## Trying it before real money

When the user adds a CTP account on the website, "模拟交易" mode fills orders locally on the node against the live quotes of the real counter, and no money moves; it still needs a valid counter login. In a robot that uses only such accounts `IsVirtual()` is true, as in a backtest. SimNow accounts are the other way: a real connection to a simulated counter, where `IsVirtual()` is false. The label in `list_platforms` is only the user's own text: ask which account is a simulation, never infer it.

A `plugin_RunScript` probe has to wait for the login too, with a limit so that it returns when the counter is closed:

```javascript
function main() {
    for (var i = 0; i < 20 && !exchange.IO("status"); i++) Sleep(1000);
    if (!exchange.IO("status")) return "counter not connected (outside trading hours?)";
    return {contract: exchange.SetContractType("rb888"), account: exchange.GetAccount(), positions: exchange.GetPositions()};
}
```
