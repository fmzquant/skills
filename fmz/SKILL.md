---
name: fmz
description: "Operate the FMZ Quant (fmz.com) and YouQuant (优宽, youquant.com) trading platforms through their MCP tools and write strategies for them in JavaScript, Python, Rust, Pine Script or MyLanguage (麦语言). Covers getting authorized and connected (device-code flow, API key, Bearer header, scopes), the platform model (exchange accounts, nodes, strategies, templates, robots, backtests, messages), every MCP tool and the REST extended API, the complete strategy API documentation with JavaScript/Python/Rust examples, TA/talib indicators, cloud backtest configuration and result reading, parameter tuning, strategy frontends (apps: web pages served at the strategy's address that talk to the running robot through ctx.app), and the safety rules of a real-money platform. Use whenever the fmz or youquant MCP server is connected, or when a task mentions FMZ, YouQuant or 优宽, their robots, strategies, backtests, nodes or API keys, or strategy code for either platform."
license: MIT
---
# FMZ / YouQuant platform via MCP

FMZ (fmz.com) is a quant trading platform: strategies written in JavaScript, Python, Rust, Pine, MyLanguage (麦语言) or Workflow run as "robots" (实盘) on the user's own nodes (托管者) against the user's exchange accounts. Everything below is done through the platform's MCP server. Not connected yet? See "Connecting" below.

**Two sites, one skill.** YouQuant (优宽, youquant.com) is the same platform for mainland China markets: same tools, same strategy languages, same API, but separate accounts, keys, nodes and strategies.

| | FMZ | YouQuant (优宽) |
|---|---|---|
| Site (`<site>` below) | `https://www.fmz.com` | `https://www.youquant.com` |
| MCP server name | `fmz` | `youquant` |
| Markets | crypto, prediction markets, some brokers | domestic futures (`Futures_CTP`), Futu Securities |
| API documentation | `references/api.en.md` / `references/api.zh.md` | `references/youquant-api.zh.md` |

Decide the site from the server that is connected, the markets the user names, or the URL they give; with both connected and no hint, ask. **On YouQuant read `references/youquant.md` first**: contract codes, connecting to the counter, open/close directions and the backtest configuration differ from the crypto examples in the other files. Where a file says fmz.com, the same path on youquant.com works for a YouQuant account.

This file is the entry point: the platform model, how to connect, the tool catalog and the safety rules. Everything else — writing code in each language, the full API documentation, indicators, backtesting — lives in `references/` and is listed in "Where to read next" at the end; read only the file the task needs.

## Connecting (authorization)

The authoritative, always-current version is `<site>/agent/setup.md`; this is the short form. `<site>` is `https://www.fmz.com` or `https://www.youquant.com`: a key works only on the site that issued it. The user never types a password for you and you never see one: you ask for an API key, the user approves once, in the phone app or in a browser.

1. **Request a key**: `POST <site>/api/agent/device/code` with JSON `{"name": "<your name @ machine>", "scopes": "read,backtest,write,trade"}`. The response has `device_code`, `user_code`, `verification_uri_complete` (`<site>/agent/authorize?code=XXXX-XXXX`), `verification_uri_app` (the same page inside the phone app; absent on a site that has not been updated), `expires_in` (600 s) and `interval` (5 s). Show the links to the user verbatim and say which one to use: `verification_uri_app` on a phone with the FMZ / YouQuant app installed, `verification_uri_complete` in a browser everywhere else. `name` is the key's identity: approving a request with the same name revokes the previous key, so re-running setup does not pile up keys.
2. **Poll**: `POST <site>/api/agent/device/token` with `{"device_code": "..."}` every `interval` seconds. `status` is `pending` (keep waiting), `slow_down` (back off), `denied` / `expired` (stop and tell the user) or `approved`, which returns `access_key`, `secret_key`, `mcp_url` (`<site>/api/mcp/<access_key>`) and the granted `scopes` — **once**. Write it to your MCP configuration immediately; never into the conversation, logs or a repository.
3. **Connect**: MCP Streamable HTTP at `mcp_url` with header `Authorization: Bearer <secret_key>` (the secret goes in the header only, never in the URL). Claude Code: `claude mcp add --transport http fmz "<mcp_url>" --header "Authorization: Bearer <secret_key>"` (name it `youquant` on YouQuant; both can be configured side by side); Cursor / Claude Desktop / other clients: the same URL and header in their MCP server configuration. A client that takes nothing but an address (Claude on the web, then also in its phone app) uses `<site>/api/mcp` and signs in by itself (OAuth). Then `tools/list`; the `instructions` returned by `server/discover` (or `initialize` on older protocol revisions) describe the recommended workflow.

Scopes: `read`, `backtest`, `write`, `trade` are granted by default; `danger` (delete / publish) is never included unless you ask for it explicitly and tell the user why. The user can untick scopes on the approval page and change a key's privileges later at `/m/account#apikey`. A key created by hand on that page works the same way (same `mcp_url` form, same header).

Scripts can use the same key against the signed REST API instead (`references/rest-api.md`). To disconnect for good, call `revoke_my_key` with `confirm: true`.

## The platform model

| Object | What it is | How you reach it |
|---|---|---|
| Exchange account (`platform`) | One exchange API key the user added on the website (spot, futures, or a CTP futures counter). The agent never sees or enters keys. | `list_platforms` → pick by `id` (`platform_id`). `paper: true` marks a paper account (real market data, orders matched on the node with virtual funds); go by that field, not the label. |
| Node (`node`, 托管者) | The host process that runs robots: the user's own docker/binary, or a platform-hosted one. A robot can only start on an online node. | `list_nodes`; `delete_node` is `[danger]`. |
| Strategy | Source code + language + parameter definitions (`args`) + optional templates. Has versions (snapshots), a group (folder), a visibility (private/shared/verify/premium/system). Rented or public strategies can be run but their source may be hidden. | `list_strategies` (scope mine/public/official/templates), `get_strategy`, `search_strategy`, `save_strategy`, `edit_strategy`, `save_strategy_version`. |
| Template | A strategy of category "template" whose functions a strategy imports (`$.` namespace in JS). Listed in `save_strategy.templates` by id. | `list_strategies` with `scope: templates`. |
| Robot (实盘) | A running instance: strategy (+ pinned version) + `exchanges: [{platform_id, pair}]` (none for a strategy that uses no exchange, e.g. a crawler) + `args` + `period` + node. Prepaid by the hour from the account balance. A user can give other people access to a robot (view or control) on the website; robots others shared with the user are not reachable with an API key. Has a log database (trades, errors, prints), a status page (`LogStatus`), stdout/stderr output, and a profit curve (`LogProfit`). | `list_robots`, `get_robot`, `get_robot_logs`, `get_robot_output`; `create_robot` / `start_robot` / `stop_robot` / `restart_robot` / `send_robot_command` are `[trade]`. |
| Frontend (app) | Optional web files (`index.html` at the root) carried by a JavaScript/Python/Rust strategy and served at the strategy's own address. The author's newest running robot of the strategy is its backend and answers the page through `ctx.app`. Only the author can open it until "Publish to Apps" is turned on (website only); then anyone can, and the strategy must check each request's `role`. Tags, the Apps description and "needs no robot" are set with `set_app_settings`. | `get_app`, `read_app_file`; `write_app_file`, `delete_app_file`, `upload_app_bundle`, `set_app_settings` (write). See `references/app.md`. |
| Backtest | A cloud task that replays history data through the strategy with simulated accounts. Holds a concurrency slot until collected or stopped. | `run_backtest`, `get_backtest`, `list_backtests`, `stop_backtest`; `tune_parameters`, `finish_tuning` to search for parameter values; `save_strategy_backtest` to show a result on the strategy's page (see `references/backtest.md`). |
| Messages | Robot push messages (`Log("...@")`, trade notices) and system alerts (node offline, robot stopped). | `list_messages`, `delete_messages`, `set_robot_alert`, `set_node_alert`. |
| Groups | Folders for robots or strategies. | `list_groups`, `save_group`, `move_to_group`, `delete_group`. |

Robot `status` values: `queue` (waiting for a node), `running`, `stopping`, `complete` (strategy returned), `stopped`, `error` (read `error` and `get_robot_output`).

## Workflow

1. **Orient**: `ping`, `get_account_summary`, `list_platforms`, `list_nodes`. No online node → the user must start one (website: Nodes); nothing you do will run until then. Before writing live-trading code, **look at the real account instead of guessing**: `plugin_RunScript` runs a short JavaScript `main()` on the user's node with the account(s) in `pids` (the `id` from `list_platforms`) and returns what it returns. Read the contract code, price/amount precision and minimum sizes from `GetMarkets()`, the shape of `GetAccount()` / `GetPositions()`, and whether a call is supported at all. `plugin_SpeedTest` (`url`) shows whether the node reaches the exchange and how fast. Both need the `trade` scope, and the script runs with the user's real keys: a probe only reads. Never put an order, cancel, transfer or leverage call in it unless the user asked for exactly that.
2. **Write**: pick the language skill and write the code. Check the syntax locally before uploading: `node --check file.js` or `python3 -m py_compile file.py`. There is no syntax-check tool on the platform: a backtest compiles the code, and syntax or compile errors come back in its `errors` / `error_lines` (step 4).
3. **Save**: `save_strategy` with `name`, `language`, `source`, `args` (`[[name, label, description, default], ...]`; all four in every row; names become globals in the code, so they must be valid identifiers), optional `description`, `manual`, `note`, `templates`, `group_id`. Returns `strategy_id`. Updating: pass `strategy_id` and only the changed fields; to change part of the code use `edit_strategy` (`strategy_id`, `edits: [{old_text, new_text}]`: each `old_text` must match exactly one place in the current source; all edits apply together or not at all) instead of sending the whole source again. A source over 40 KB does not come whole from `get_strategy` (you get its first lines, `source_lines` and `source_truncated`): find the place with `search_strategy` (`strategy_id`, `query`), read it with `get_strategy` `from_line` / `to_line`, and pass `full: true` only when the whole file is needed (e.g. to copy it to disk). Saved versions read the same way: `get_strategy_version` takes `from_line` / `to_line` / `full`, and `search_strategy` with `version_id` searches a version. Call `save_strategy_version` first if the old code must stay retrievable (max 20 versions; `delete_strategy_version` when full).
4. **Backtest**: `run_backtest` with `strategy_id` (or raw `source` + `language`), `begin`, `end`, `period`, `exchanges: [{exchange: eid, pair, balance, stocks, fee_maker, fee_taker}]`, optional `args`, `slippage`, `net_delay` → `task_id`. Then `get_backtest` with `wait` up to 60 and `detail` summary/logs/show/full → `pnl`, `max_drawdown`, `pnl_curve`, the ratios (`total_return`, `sharpe`, `calmar`, `win_rate`, `profit_loss_ratio`, ...), `orders`, `errors` with `error_lines`, `final_accounts`. These come from the simulated accounts, so the strategy need not call `LogProfit` (its own value, if any, is `logged_profit`). `orders` counts accepted orders, not fills. Always `stop_backtest` when you have what you need; slots are limited. `eid` values come from `list_exchanges`. For the fast write–run–fix loop on a JavaScript/Python strategy, run the local engine on this machine instead (`references/backtest-local.md`, seconds per run, no slot) and use the cloud for the confirming run. To look for better parameter values use `tune_parameters`, not a hand-made loop of backtests: it checks the values it recommends on history the search never saw and says whether they look overfitted. Pass its verdict on to the user as it is.
5. **Go live** (`[trade]`, confirm with the user first): `create_robot` with `name`, `strategy_id`, `exchanges: [{platform_id, pair}]` (omit it for a strategy that uses no exchange), optional `args`, `period` (seconds, default 60), `node_id` (omit = least loaded online node), `strategy_version_id` (pin a version), `group_id`. It prepays one hour and starts the robot; the result is the robot after the start attempt. `status: error` → read `error`, `get_robot_output`, `get_robot_logs`.
6. **Watch**: `get_robot` (configuration, status, profit, status page text, last error), `get_robot_logs` (newest first; `before_id` pages back; `types` filters; `with_status` adds the status page), `get_robot_profit` (the LogProfit() curve, newest first, read from the node), `get_robot_output` (process stdout/stderr tail), `list_messages`.
7. **Change**: `stop_robot` → `update_robot` (only stopped robots; `exchanges: []` detaches every exchange account; `args` merges into the current values — pass just the parameters to change, `replace_args: true` to reset the whole set; `ignored_args` in the result of `create_robot` / `update_robot` lists names the strategy does not declare: they had no effect, usually a typo; the strategy itself cannot change, create a new robot for that) → `start_robot`. `restart_robot` = stop + start. `send_robot_command` delivers a string to a running robot's `GetCommand()`; interactive buttons use the `name:value` form.
8. **Frontend** (optional): `get_app` for the addresses and the SDK script, `write_app_file` for `index.html` (and `app.json` for HTTP routes), the strategy answers with `ctx.app`; a running robot is the backend. Requests from anyone who can open the page reach the strategy: guard owner-only actions with `e.role === "owner"`. Details: `references/app.md`.
9. **Finish**: `stop_robot` does not close positions — say so. Delete only on explicit request (`delete_robot` needs a stopped robot; `remove_logs` is irreversible). When the user asks you to disconnect, `revoke_my_key` with `confirm: true` revokes only the key this connection uses.

## Tool catalog

`references/tools.md` is the complete, generated list (52 tools: every parameter, type, default). By scope:

| Scope | Tools | Granted |
|---|---|---|
| `read` | get_app, read_app_file, ping, revoke_my_key, get_account_summary, list_exchanges, list_platforms, list_nodes, list_strategies, get_strategy, search_strategy, list_strategy_versions, get_strategy_version, list_robots, get_robot, get_robot_logs, get_robot_profit, get_robot_output, list_messages, list_groups, get_klines | default |
| `backtest` | run_backtest, get_backtest, list_backtests, stop_backtest, tune_parameters, finish_tuning | default |
| `write` | write_app_file, delete_app_file, upload_app_bundle, set_app_settings, save_strategy, edit_strategy, save_strategy_version, delete_strategy_version, save_strategy_backtest, update_robot, save_group, move_to_group, delete_group, set_robot_alert, set_node_alert, delete_messages | default |
| `trade` | create_robot, start_robot, stop_robot, restart_robot, send_robot_command | default (device-flow keys); costs money and places real orders |
| `danger` | delete_strategy, delete_robot, delete_node, publish_strategy | never by default; the user grants it explicitly |

A tool missing from `tools/list` means the key lacks that scope; the user can edit the key's privileges at `/m/account#apikey` (scope names, tool names, `*`, `!name` to exclude). Tools named `plugin_*` (`plugin_RunScript`, `plugin_SpeedTest`, `plugin_GetTicker`, `plugin_CreateOrder`, ...) also appear; they act directly on an exchange account through a node, without a robot, and need the `trade` scope. `plugin_CreateOrder`, `plugin_BatchCreateOrders` and `plugin_CancelOrders` touch real orders: confirm first.

## Conventions

- `args` everywhere: `{name: value}` object or `[[name, value], ...]`; omitted parameters keep the strategy defaults. Values are typed by the default (number / string / boolean).
- Enumerations are words, not numbers: robot `status` queue/running/stopping/complete/stopped/error; strategy `visibility` private/shared/verify/premium/system; `language` javascript/python/mylanguage/pine/flow/rust.
- Times: ISO 8601 or unix seconds in; ISO UTC out. Backtest `period`: 1m/5m/15m/30m/1h/4h/1d. Robot `period` is in seconds.
- Pairs: `BTC_USDT` (spot); on YouQuant the pair of a futures account is `FUTURES` (`references/youquant.md`). Futures contracts are chosen in code with `exchange.SetContractType("swap" | "quarter" | ...)`, so the robot pair stays `BTC_USDT`. The full symbol notation and the failure/null rules of every API call are the `## Conventions` chapter of `references/api.en.md`.
- Backtest `exchanges[].exchange` is the `eid` from `list_exchanges` (e.g. `Binance`, `Futures_Binance`, `Futures_CTP`); robots use `platform_id` from `list_platforms` instead.
- All list tools paginate with `offset` / `limit` (max 200). Results never contain secrets.

## Safety rules

- Tools whose description starts with `[trade]` spend the user's balance and place real orders; `[danger]` tools delete or publish. Ask the user before each such call and say what it will do.
- Never configure exchange API keys; never ask the user for them. They add accounts on the website, you choose by `platform_id`.
- Never paste `secret_key` or any credential anywhere; tool results never contain them.
- `stop_robot` does not close positions. Say so when stopping a robot that may hold positions.
- Prefer a paper account (`paper: true` in `list_platforms`) or a tiny amount for a first live run, after a backtest with no `error_lines`.
- Do not create robots in a loop or retry `create_robot` blindly: each attempt prepays an hour.
- Deleting is the user's decision, named explicitly, every time.

### In the strategy code you write

- **`null` is "unknown", not "no".** `GetOrder`, `GetOrders`, `CancelOrder` and `GetPositions` return `null` when the call failed; the order may still be live, filled or cancelled. Do not place a replacement until a later query says what happened to the old order, or the position doubles. The same goes for an order call that returned `null`: check `GetOrders` before sending it again.
- **Do not re-price on every tick.** Move a resting order only when the target price differs from its price by more than a threshold (a few ticks or some basis points), keep a minimum interval between changes, and when the exchange answers with a rate limit (429, "too many requests") back off with a growing wait instead of retrying at once.
- **Say why nothing happens.** Show on the status page (`LogStatus`) the current signal, the position, the open orders and the reason no order was placed (spread too small, below the minimum size, limit reached, waiting for data). Otherwise a robot that is waiting looks the same as a broken one.

## Errors you will see

- `no online node` → the user must start a node. Nothing was created or charged.
- `too many backtests running` → `list_backtests`, then `stop_backtest` the stale one (a tuning task holds a slot too).
- `Tool not allowed` / tool missing from `tools/list` → the key lacks that scope.
- `strategy ... not usable` → not owned/rented, deleted, or a version that is not the author's.
- `robot is not stopped` on `update_robot` / `delete_robot` → `stop_robot` first and wait for `stopped`.
- `still referenced by a robot` on `delete_strategy` → `list_robots` with `strategy_id` lists them (stopped ones count); delete those robots first.
- Robot `status: error` right after `create_robot` → compile/runtime failure: `get_robot_output` shows the traceback; insufficient balance and expired rented strategies are reported in `error`.
- Pine / MyLanguage compile errors come back with their line numbers, several at once: fix them all before the next run.
- Backtest `errors > 0` → `get_backtest` with `detail: logs` and read `error_lines`; data gaps for the pair/period/date range are the usual cause.

## REST instead of MCP

Scripts and schedulers can use the signed REST "extended API" with the same key: `references/rest-api.md` has the endpoint, the signature, the return codes, the robot status codes and the method list (GetRobotList, GetRobotDetail, GetRobotLogs, CommandRobot, StopRobot, RestartRobot, NewRobot, GetNodeList, GetPlatformList, ...). The REST surface is older and lower-level than the MCP tools; prefer MCP when it is available.

## Where to read next

| Task | Read |
|---|---|
| Write or review a strategy in JavaScript | `references/javascript.md` (signatures: `references/fmz.d.ts`, Chinese `references/fmz.zh_CN.d.ts`; native event API `references/ctx.d.ts` + `references/events.md`; known-good sample `references/selfcheck.js`) |
| Anything on YouQuant / 优宽 (domestic futures, CTP) | `references/youquant.md` first, then the language file; API entries in `references/youquant-api.zh.md`, platform concepts in `references/youquant-user-guide.zh.md` |
| Python | `references/python.md` (`references/fmz.pyi`, `references/fmz.zh_CN.pyi`, `references/talib.pyi`, `references/selfcheck.py`; WebSocket push `ctx`: `references/events.md` section "Python") |
| Rust | `references/rust.md` (`references/fmz.rs`, `references/selfcheck.rs`) |
| Pine Script | `references/pine.md` (built-ins the engine implements: `references/pine-builtins.md`) |
| MyLanguage (麦语言) | `references/mylanguage.md` (`references/mylanguage-functions.md`, official templates in `references/mylanguage-examples/`) |
| Exact signature / return fields / failure behaviour of one API call, structure or constant | `references/api-docs.md` explains how to grep `references/api.en.md` (English, 1 MB, JavaScript/Python/Rust examples) or `references/api.zh.md` |
| What differs between exchanges: supported functions, contract/option codes, exchange-specific `exchange.IO` commands, margin and demo modes, DEX/Web3 commands | `## Exchanges` in `references/api.en.md`: `### Capability Matrix`, then the brand page (`#### Binance`, `#### OKX`, `#### Hyperliquid`, `#### Uniswap`, `#### Web3`, ...); how to grep it is in `references/api-docs.md` |
| Indicators (`TA.*`, `talib.*`) | `references/indicators.md` (`references/ta.md`, `references/talib.md`) |
| Configure, run, debug or interpret a backtest | `references/backtest.md` (every config key: `references/backtest-config.md`) |
| Backtest locally in seconds on this machine (Python engine; no cloud slot) | `references/backtest-local.md` |
| Give a strategy a web frontend (dashboard, control panel), or answer its page with `ctx.app` | `references/app.md` |
| Exact parameters of an MCP tool | `references/tools.md` (generated from the server) |
| Scripts that call the platform without MCP | `references/rest-api.md` |
| Platform concepts as written for people (nodes, robots, templates, parameters, interactive controls, options, debugging tool...) | `references/user-guide.en.md` / `references/user-guide.zh.md` (grep the `## ` chapter and `### ` page titles) |

Read one language file plus `references/api-docs.md` for a coding task; `references/backtest.md` before the first backtest; nothing else unless the task calls for it.
