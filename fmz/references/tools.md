# FMZ MCP tools (generated from the server's tool table)

Every tool the platform's MCP server (`fmz` / `youquant`, the same table) exposes to agents, grouped by scope. A key's privileges decide which scopes are visible in `tools/list`: an empty privilege list means read+backtest+write+trade; `danger` must be granted explicitly. Parameters marked (required) must be present.

## scope `read`

List/inspect, including strategy frontends; results never contain secrets.

### ping

Health check: confirms the platform is reachable and the credentials are valid.

(no parameters)

### revoke_my_key

Permanently revoke the API key this connection is using (e.g. when the user asks you to disconnect, or when you are done and will not come back). Takes effect immediately: every later call with this key fails with 401. Other keys are untouched; the user can always revoke keys at /m/account#apikey too.

- `confirm` (boolean, required): Must be true

### get_account_summary

Account overview: counts of robots, strategies, exchange accounts and nodes, plus balance and total spend in USD.

(no parameters)

### list_exchanges

Exchanges the platform supports. `eid` is the exchange id used by run_backtest (already the name the history data server uses, e.g. OKX / HTX); backtest=false means the platform has no history data for that exchange, so it can only be traded live. `tags` is a comma-separated venue type list (cex, dex, prediction, broker, custom; may be empty); an eid starting with Futures_ is the futures/perpetual side of that exchange.

(no parameters)

### list_platforms

The user's configured exchange accounts (API keys are never returned). `id` is the platform_id used by create_robot; `tags` is the exchange's venue type list (see list_exchanges). `paper` says what orders on the account do: true is a paper account (real market data, orders matched on the node with virtual funds, nothing is sent to the exchange); false is a real exchange account that trades real money. Tell the two apart by `paper` only, never by `label`: the label is free text the user typed and may say anything. New accounts must be added by the user on the website.

(no parameters)

### list_messages

Notifications: kind=robot (default) are messages robots pushed (alerts, trade notices); kind=system are platform alerts such as a node going offline.

- `kind` (string one of robot/system)
- `limit` (number): Default 20, max 100

### list_groups

The user's robot groups or strategy groups (folders).

- `kind` (string one of robot/strategy, required)

### list_nodes

The user's own nodes (the hosts that run robots). A robot can only start on an online node; if none is online the user must deploy one on the website first. `public_nodes`, when present, are nodes the platform runs that anyone may use: from here only for a robot whose exchange accounts are all paper accounts, by giving the id as node_id; needs_password = the user must verify their password first (verify_password in the chat assistant). Prefer the user's own node when one is online. `loaded` is how many robots the node is running. `info` is the node's own description sent at login, passed through as-is (keys depend on the node version; a Rust node sends os, arch, impl, js, buildtime, mem = the machine's physical memory in bytes, ncpu = cores). Live resource usage is per robot: see `load` in get_robot.

(no parameters)

### list_strategies

List strategies. scope: mine (default; the user's own plus rented ones, see is_owner), public (community shared), official, templates (template libraries usable in save_strategy's `templates`: the user's own and rented ones plus the platform's built-in ones, marked builtin). Use get_strategy for the source.

- `group_id` (number): Only this strategy group (see list_groups)
- `keyword` (string): Fuzzy match on the strategy name
- `language` (string one of javascript/python/mylanguage/pine/flow/rust)
- `limit` (number): Default 50, max 200
- `offset` (number)
- `scope` (string one of mine/public/official/templates)

### get_strategy

One strategy: metadata, parameter definitions (args), template ids and the source code (own, shared or system strategies only). source_lines is how many lines the source has. A large source (over 40 KB) does not come whole: you get its first lines, source_truncated=true and source_range={from, to} saying which lines they are — find the part you need with search_strategy, then read it with from_line / to_line (a range comes back as plain text, the same as in the source, so it can be used as old_text in edit_strategy). Pass full=true only when the whole of a large source is really needed, e.g. to copy it to a file.

- `from_line` (number): Only the source from this line (1 = first) to to_line
- `full` (boolean): Return the whole source even when it is large. Default false
- `strategy_id` (number, required)
- `to_line` (number): Last line of the range, inclusive; omit for the end of the source
- `with_source` (boolean): Default true

### search_strategy

Find text in the source of one strategy (or, with version_id, of one of its saved versions) without reading all of it: the lines that contain query, each with a few lines around it. Returns blocks [{from, to, matches, text}]: from/to are line numbers, matches the lines that matched, text the source of those lines exactly as it is (no line numbers), so a piece of it can be used as old_text in edit_strategy. matches is how many lines matched in all, shown how many are in the blocks. A block with clipped=true has a very long line shown only in part (around the match). The search is line by line: a query cannot span lines. Read more around a block with from_line / to_line: get_strategy for the current source, get_strategy_version for a version.

- `context` (number): Lines shown before and after each match. Default 2, max 20
- `limit` (number): Matching lines to show. Default 20, max 100
- `query` (string, required): Plain text, matched without regard to case; with regex=true a regular expression
- `regex` (boolean): Treat query as a regular expression (RE2 syntax, case-sensitive; start it with (?i) to ignore case). Default false
- `strategy_id` (number): The strategy whose current source to search. Not needed with version_id
- `version_id` (number): Search this saved version (from list_strategy_versions) instead of the strategy's current source

### list_strategy_versions

Saved versions (history snapshots) of one of the user's strategies, newest first.

- `strategy_id` (number, required)

### get_strategy_version

One saved strategy version, with its source when with_source is true. The source comes as get_strategy returns it: source_lines says how many lines it has; a large one (over 40 KB) comes as its first lines with source_truncated=true — find the part you need with search_strategy (pass version_id) and read it with from_line / to_line, or pass full=true for all of it.

- `from_line` (number): Only the source from this line (1 = first) to to_line
- `full` (boolean): Return the whole source even when it is large. Default false
- `to_line` (number): Last line of the range, inclusive; omit for the end of the source
- `version_id` (number, required)
- `with_source` (boolean)

### list_robots

List the user's robots (live strategies) with status and profit. Running robots on a Rust node also carry `load`: the strategy process's latest resource sample (cpu = process CPU%, 5s average, may exceed 100 on multi-core; mem = RSS bytes; net_in/net_out cumulative bytes; in_bps/out_bps; fd = open handles; date = sample time ms). `total` is how many robots match the filters (the page is a slice of it); `status_totals` counts ALL the user's robots per status, regardless of filters and paging. Use get_robot for configuration, get_robot_logs for what it is doing and get_robot_profit for its profit curve.

- `group_id` (number): Only this robot group; 0 = ungrouped
- `keyword` (string): Fuzzy match on the robot name
- `limit` (number): Default 50, max 200
- `offset` (number)
- `status` (string one of all/queue/running/stopping/complete/stopped/error): Default all
- `strategy_id` (number): Only robots of this strategy, whatever their status — e.g. to see what still references a strategy before deleting it
- `tag` (string): Only robots with exactly this tag; "ai" is the tag recommended for robots an AI creates (see create_robot)

### get_robot

One robot's configuration and state: strategy, parameters (args), exchange accounts and pairs, node, status, profit, the status page text, and the error output when status is error. While it runs on a Rust node, `load` is the strategy process's latest resource sample (cpu %, mem RSS bytes, net_in/net_out, in_bps/out_bps, fd, date ms; refreshed every 5s). Absent when stopped or on an old node.

- `robot_id` (number, required)

### get_robot_logs

A robot's runtime log, always newest first: trades, errors, prints. The tool to find out why a robot behaves oddly. `logs` is plain text, one entry per line: `id time type [exchange instrument direction price amount order_id] text`; an entry longer than 500 characters is cut. There is no sort order, offset, text or time filter: page older entries with before_id = the smallest id already seen (`older` gives it when there are more).

- `before_id` (number): Only entries with id below this
- `limit` (number): Default 50, max 200
- `robot_id` (number, required)
- `types` (array of string): Only these entry types
- `with_status` (boolean): Also return the robot's status page text

### get_robot_profit

A robot's profit curve, newest first: one point per LogProfit() call the strategy made (a strategy that never calls LogProfit has no curve; the robot's `profit` field is its last point). The points live on the robot's node, so an offline node gives an empty page even for a stopped robot. Page older points with before_id = the smallest id already seen.

- `before_id` (number): Only points with id below this
- `limit` (number): Default 50, max 200
- `robot_id` (number, required)

### get_robot_output

The robot process's stdout/stderr tail: from the node while it runs, otherwise the output captured from its last run. Read this when a robot is in error or crashed.

- `robot_id` (number, required)

### get_klines

Latest K-lines of a symbol from the platform's history data (the data backtests run on; it lags the live market by up to a few hours, so do not use it as a live quote). Needs no exchange account. Returns bars as [time ms, open, high, low, close, volume], oldest first. `exchange` is an eid from list_exchanges (Binance, Futures_Binance, OKX...); `symbol` is BTC_USDT for spot, BTC_USDT.swap for a perpetual. What a result does and does not show: it is the latest bars only (500 at most), so it cannot show that a longer period is complete; and a wider gap between two bars is not by itself missing data — markets that trade in sessions (futures, stocks) have breaks, nights and holidays, so check the session times before calling a bar missing.

- `exchange` (string, required)
- `period` (string one of 1m/5m/15m/30m/1h/4h/1d/1w): default 1h
- `size` (number): How many bars, 1–500, default 100
- `symbol` (string, required)

### get_app

The frontend of a strategy: whether it has one, its address, the files in it, the SDK address pages load, and the strategy's robots. A strategy written in JavaScript, Python or Rust can carry a frontend: web files (index.html at the root) served at the strategy's own address (get_app returns it as url; it is assigned, not chosen). The page talks to the strategy through ctx.app (requests, publish/subscribe, optional HTTP routes listed in app.json); its backend is the author's newest running robot of this strategy, or the one robot the author picked in the Frontend settings (website only), and while that robot is not running the address shows a "not running" page instead (unless the author marked the frontend as needing no robot). There is no draft: saving takes effect at once, and each saved version of the strategy records its frontend. Only the author can open the address unless the author turned on "Publish to Apps" in the Frontend settings (then everyone can, signed in or not, and it is listed in Apps); this has nothing to do with whether the strategy or its robot is public. Requests from everyone who can open it reach the strategy, each with a role the platform sets (owner, user or guest): the strategy's code must check e.role itself and refuse what only the author should do.

- `strategy_id` (number, required)

### read_app_file

Read a text file of a strategy's frontend (for example index.html).

- `path` (string, required)
- `strategy_id` (number, required)

## scope `backtest`

Start, poll and stop cloud backtests and parameter tuning.

### run_backtest

Start a backtest on the cloud cluster, either of a saved strategy (strategy_id) or of raw source (source + language). Returns task_id; poll with get_backtest at least every 5 minutes (a task nobody polls for 5 minutes is discarded, result included). Prices come from the platform's history data; the simulated account per exchange starts with `balance` quote currency and `stocks` base currency.

- `args` (object): Strategy parameter values, {name: value} or [[name, value], ...]. With strategy_id, omitted parameters take the strategy's defaults; with raw source there are no defaults, so pass every parameter the code reads. Libraries the language requires (e.g. the Pine / MyLanguage trading class) are attached automatically.
- `begin` (string, required): ISO date or unix seconds
- `end` (string, required): ISO date or unix seconds
- `exchanges` (array of object, required): Simulated exchange accounts, e.g. [{"exchange":"Binance","pair":"BTC_USDT","balance":10000,"stocks":0}]. exchange = eid from list_exchanges; fee_maker/fee_taker in percent (default 0.15/0.2).
  - `balance` (number)
  - `exchange` (string, required)
  - `fee_maker` (number)
  - `fee_taker` (number)
  - `pair` (string, required)
  - `stocks` (number)
- `language` (string one of javascript/python/blockly/mylanguage/pine/flow/rust/typescript): Required with source
- `net_delay` (number): Simulated network latency in ms, default 200
- `period` (string one of 1m/5m/15m/30m/1h/4h/1d): Default K-line period the strategy sees, default 1h
- `slippage` (number): Slip points per order, default 0
- `source` (string): Raw source instead of strategy_id
- `strategy_id` (number): A saved strategy (own, rented or public)

### get_backtest

Progress or result of a backtest, or of a tune_parameters task (that one answers with its own fields: progress and the best so far, then recommended, verdict, checks, top; detail does not apply). With wait>0 the call blocks up to that many seconds for the task to finish. detail=summary (default) gives status, pnl (the accounts' profit and loss at the end, open positions included), max_drawdown, pnl_curve (pnl over the run, evenly spaced), the ratios total_return / annualized_return (compounded, absent under 30 days) / sharpe / sortino / calmar / volatility / max_drawdown_ratio (0.1 = 10%), win_rate over the closing trades and profit_loss_ratio, net of fees, with year_days saying how they are counted (250: futures and stocks, trading days, 4% risk-free, profit_loss_ratio = total won / total lost; 365: crypto, calendar days, 3%, average win / average loss), orders (accepted by the exchange, filled or not; the filled amounts are in final_accounts), errors with the first distinct error_lines, exception, final_accounts, and logged_profit when the strategy calls LogProfit; logs adds the last runtime log lines; show adds the two lines to `show`; full returns the raw engine result. `show` is the backtest as the strategy page shows it, made by the engine: stats (year_days, return, annual, volatility, sharpe, sortino, calmar, max_drawdown, max_drawdown_days, win_rate, profit_loss_ratio, trades filled, closes: the same numbers as above; null when it cannot be computed) counted over all exchanges together, each exchange in accounts, and with detail=show the equity line (1 = initial funds) and the price line, at most 300 points each; `show` can be passed as it is to the StrategyBacktestSave API as data. The task (and its result) is kept only while it is polled: 5 minutes after the last get_backtest call it is discarded, as it is by stop_backtest; a returned result frees the account's concurrency slot.

- `detail` (string one of summary/logs/show/full)
- `task_id` (string, required)
- `wait` (number): Seconds to wait for completion, 0-60

### list_backtests

The account's cloud backtests that still hold a concurrency slot (running, or finished but not yet seen by get_backtest). When run_backtest says too many are running, get_backtest a finished one (that frees its slot) or stop_backtest a stale one.

(no parameters)

### stop_backtest

Stop a running backtest, or discard a finished one. Read the result with get_backtest first: after stop_backtest the task and its result are gone (get_backtest then says not found). Not needed to free the concurrency slot after a result was read.

- `task_id` (string, required)

### tune_parameters

Tune a strategy's parameters: backtest it many times with different values and say which are worth using. mode=auto (default) searches the ranges, prefers a stable region over a single lucky peak, then checks the chosen values on history the search never saw, with higher fees, slippage and delay, and gives a verdict on overfitting; it needs at least 30 days and works best with a year or more. mode=sweep runs every combination and ranks them on the whole history, with no check on unseen data. Same strategy, period and exchange arguments as run_backtest; test with run_backtest first, so that a strategy that fails is not run hundreds of times. Tune few parameters (up to 5): the more there are, the easier it is to overfit. Runs on the cloud and returns task_id at once; poll it with get_backtest (progress and the best so far while it runs, then recommended values, verdict, checks, top), end it early with finish_tuning, discard it with stop_backtest. It takes one of the account's backtest slots and is kept for an hour after the last get_backtest. Report the verdict honestly: "not recommended" means do not use the values.

- `args` (object): Values of the parameters, as for run_backtest; the tuned ones start from these. With raw source pass every parameter the code reads, the tuned ones too.
- `begin` (string, required): ISO date or unix seconds
- `end` (string, required): ISO date or unix seconds
- `exchanges` (array of object, required): Simulated exchange accounts, as for run_backtest.
  - `balance` (number)
  - `exchange` (string, required)
  - `fee_maker` (number)
  - `fee_taker` (number)
  - `pair` (string, required)
  - `stocks` (number)
- `goal` (string one of robust_sharpe/robust_sortino/robust_calmar/pareto): mode auto: what to search for, default robust_sharpe (a good Sharpe ratio in every part of the history, not only on the whole); pareto weighs return against drawdown
- `language` (string one of javascript/python/blockly/mylanguage/pine/flow/rust/typescript): Required with source
- `max_drawdown` (number): Leave out combinations whose drawdown exceeds this percentage
- `min_closes` (number): Leave out combinations with fewer closing trades
- `mode` (string one of auto/sweep)
- `net_delay` (number): Simulated network latency in ms, default 200
- `params` (array of object, required): The parameters to tune, e.g. [{"name":"Fast","min":5,"max":30,"step":5}]. Numbers need min and max, and in mode sweep a step when not whole; booleans need nothing; for a list of choices or a text parameter give values. template = the template's name when the parameter belongs to one.
  - `max` (number)
  - `min` (number)
  - `name` (string, required)
  - `step` (number)
  - `template` (string)
  - `values` (array of number/string/boolean)
- `period` (string one of 1m/5m/15m/30m/1h/4h/1d): Default K-line period the strategy sees, default 1h
- `rules` (array of object): Optional: how two tuned number parameters must compare, e.g. [{"left":"Fast","op":"<","right":"Slow","gap":5}] keeps Fast at least 5 below Slow. Combinations that break a rule are never run and do not count towards trials. Use it when some combinations make no sense for the strategy, such as a fast average slower than the slow one.
  - `gap` (number): Smallest difference between the two, default none
  - `left` (string, required)
  - `left_template` (string)
  - `op` (string one of </<=/>/>=, required)
  - `right` (string, required)
  - `right_template` (string)
- `slippage` (number): Slip points per order, default 0
- `sort_by` (string one of return/annual/sharpe/sortino/calmar/max_drawdown/win_rate/profit_loss_ratio): mode sweep: what to rank by, default return
- `source` (string): Raw source instead of strategy_id
- `strategy_id` (number): A saved strategy (own, rented or public)
- `trials` (number): mode auto: how many combinations to try; leave out to use 200 to 400 depending on how many parameters are tuned
- `walk_forward` (boolean): mode auto: also tune again on three rolling windows and test each on what follows; about 2.5 times as many backtests

### finish_tuning

End the search of a running tune_parameters task (mode auto) early and go on to the checks with the combinations tried so far. The task then finishes by itself: keep polling get_backtest for the verdict.

- `task_id` (string, required)

## scope `write`

Save strategies and versions, strategy frontend files, groups, alert switches, edit stopped robots.

### save_group

Create a robot or strategy group (folder), or rename one by passing group_id.

- `group_id` (number): Rename this group instead of creating
- `kind` (string one of robot/strategy, required)
- `name` (string, required)

### move_to_group

Put a robot or strategy into a group; group_id 0 removes it from its group.

- `group_id` (number, required)
- `item_id` (number, required): robot_id or strategy_id
- `kind` (string one of robot/strategy, required)

### delete_group

Delete a robot or strategy group. Its members are kept, just ungrouped.

- `group_id` (number, required)
- `kind` (string one of robot/strategy, required)

### delete_messages

Delete notifications by id (see list_messages). kind must match the list they came from. Returns `deleted` (how many were actually removed) and `not_found` (ids that matched no message of this account in that list).

- `ids` (array of number, required)
- `kind` (string one of robot/system)

### set_node_alert

Turn the offline alert on or off for one of the user's nodes.

- `enabled` (boolean, required)
- `node_id` (number, required)

### save_strategy

Create a strategy (omit strategy_id) or update one of the user's own (pass strategy_id; only the fields given change, the rest are kept). Names must be unique per account. Updating overwrites the source in place: call save_strategy_version first if the old version should stay retrievable. Robots already running keep the old code until restarted. To change part of an existing strategy's code, use edit_strategy rather than sending the whole source again.

- `args` (array of array): Parameter definitions the user can edit when starting a robot: [[name, label, description, default], ...], every row with at least these four. Names become global variables in the code, so they must be valid identifiers.
- `description` (string)
- `group_id` (number): Strategy group; 0 = none
- `language` (string one of javascript/python/mylanguage/pine/flow/rust/typescript): Required when creating. TypeScript is JavaScript with a //@ts-check line ("typescript" saves as javascript and adds it). Some legacy strategy types are frozen and cannot be created; an existing one can still be updated (omit language)
- `manual` (string): User-facing manual (markdown)
- `name` (string)
- `note` (string): Private notes
- `source` (string): Required when creating
- `strategy_id` (number): Omit to create
- `templates` (array of number): Ids of template strategies this one depends on. The library the language requires (e.g. the Pine / MyLanguage trading class) is added automatically

### edit_strategy

Change parts of the source of one of the user's own strategies without sending the whole source again: each old_text must match exactly one place in the strategy's current source (copy it from get_strategy; include enough lines to be unique) and is replaced by new_text (empty to delete). All edits are matched against the source as it is now and applied together — if any does not match, or two overlap, nothing changes and the reason comes back. The code is saved as edited, without a syntax check: run_backtest compiles it. Put every change one request needs into a single call. On success the source is the old one with exactly these replacements made, so do not read it back with get_strategy to confirm. Prefer this over save_strategy for anything but a new strategy or a full rewrite. Only the source changes; name, parameters and the other fields stay as they are (save_strategy without source changes those). Robots already running keep the old code until restarted.

- `edits` (array of object, required)
  - `new_text` (string, required): What replaces it; empty to delete
  - `old_text` (string, required): Text to replace: exactly as it is in the source, matching one place only
- `strategy_id` (number, required)

### save_strategy_version

Snapshot the current source of one of the user's strategies as a named version (max 20 kept; delete one with delete_strategy_version when full). Do this before a large rewrite.

- `description` (string)
- `is_default` (boolean): Make it the version renters run
- `strategy_id` (number, required)
- `version` (string, required): Label such as v1.2

### delete_strategy_version

Delete one saved strategy version (the strategy itself is untouched).

- `version_id` (number, required)

### save_strategy_backtest

Show a finished backtest on a strategy's page, in place of the one shown there. For the user's own strategies, public or not; on a public one everybody sees it, losses included, so tell the user the result first. The backtest must have been started by run_backtest with this strategy_id. The server reads the result itself, so save it within 5 minutes of the last get_backtest call and before stop_backtest.

- `strategy_id` (number, required)
- `task_id` (string, required): From run_backtest; get_backtest must have said done

### update_robot

Change a STOPPED robot's configuration: name, exchanges/pairs, parameter values, period, node, pinned strategy version or group. Only the fields given change. The strategy itself cannot be changed (create a new robot). Start it afterwards with start_robot. `ignored_args` in the result lists parameters passed that the strategy does not declare: they have no effect.

- `args` (object): Parameter values to change: {name: value} or [[name, value], ...] for the strategy's own parameters, [name, value, template_id] for a template's. MERGED into the current values — only the parameters named here change
- `exchanges` (array of object): Replaces the robot's exchange accounts and pairs. [] removes them all (a robot may run with none); omit to keep the current ones
  - `pair` (string, required): e.g. BTC_USDT
  - `platform_id` (number, required): id from list_platforms
- `group_id` (number): 0 keeps the current group
- `name` (string)
- `node_id` (number): 0 = pick one of the user's own nodes automatically at start. A public node only for a robot whose exchange accounts are all paper accounts, as in create_robot
- `period` (number): Seconds
- `replace_args` (boolean): Replace the whole parameter set with args instead of merging; parameters left out revert to the strategy's defaults when the robot starts
- `robot_id` (number, required)
- `strategy_version_id` (number): 0 = latest source

### set_robot_alert

Turn the alert (watchdog) on or off for a robot: when on, the user is notified the moment the robot leaves the running state. The flag is cleared automatically every time the robot stops — whether by stop_robot/restart_robot, by the strategy exiting, or by an error — and again every time it starts, so it only lives for one run: set it after start_robot/create_robot and again after every restart. get_robot and list_robots report it as `alert`.

- `enabled` (boolean, required)
- `robot_id` (number, required)

### write_app_file

Create or replace a text file in a strategy's frontend; the first write gives the strategy a frontend. In index.html load the page SDK with the full address that get_app returns as sdk, followed by ?app= and the code get_app returns (<script src="<sdk>?app=<code>"></script>, then const app = await AppKit.connect()). Always write the ?app= part: online it is ignored, and on localhost it is how the SDK knows which frontend this is, so the same files also run when downloaded and opened there. app.json is optional and only lists the HTTP routes the strategy answers ({"routes": [{"path": "/api/*", "auth": "user"}]}, auth names who at least may call it: owner = only the author, user = anyone signed in who may open the page, guest = anyone; events carry the caller as role with the same three words); a bad one is refused and nothing changes. An icon is a file named icon.svg, icon.png or icon.webp at the root. Pictures for the app's detail page are preview.png, preview-2.png … preview-5.png at the root (.webp and .jpg also work; 16:10, for example 1600x1000, at most 1MB each), shown in that order, the first also in shared links; preview.zh.png, preview-2.en.png and so on are optional and replace a picture on Chinese or on English pages; being binary they go in through upload_app_bundle. A strategy written in JavaScript, Python or Rust can carry a frontend: web files (index.html at the root) served at the strategy's own address (get_app returns it as url; it is assigned, not chosen). The page talks to the strategy through ctx.app (requests, publish/subscribe, optional HTTP routes listed in app.json); its backend is the author's newest running robot of this strategy, or the one robot the author picked in the Frontend settings (website only), and while that robot is not running the address shows a "not running" page instead (unless the author marked the frontend as needing no robot). There is no draft: saving takes effect at once, and each saved version of the strategy records its frontend. Only the author can open the address unless the author turned on "Publish to Apps" in the Frontend settings (then everyone can, signed in or not, and it is listed in Apps); this has nothing to do with whether the strategy or its robot is public. Requests from everyone who can open it reach the strategy, each with a role the platform sets (owner, user or guest): the strategy's code must check e.role itself and refuse what only the author should do.

- `content` (string, required): The whole file
- `path` (string, required)
- `strategy_id` (number, required)

### delete_app_file

Delete a file from a strategy's frontend.

- `path` (string, required)
- `strategy_id` (number, required)

### upload_app_bundle

Get a one-time address for uploading a whole frontend as a zip (index.html at the zip root). PUT the zip to the returned url (relative to the site) within ten minutes: curl -X PUT --data-binary @app.zip <site><url>. It replaces the strategy's frontend.

- `strategy_id` (number, required)

### set_app_settings

Change a strategy's frontend settings: its Apps tags and one-line description, and whether it needs a running robot. The tags and description are shown in Apps only while the author has turned on "Publish to Apps" in the Frontend settings (get_app returns that as open, the current tags, intro and static, and tag_table, the tags to choose from). Anything left out keeps its current value.

- `intro` (string): One-line description, at most 160 characters; an empty string clears it. To show it in both languages write "中文|English" (160 characters each): Chinese pages show the first part, English pages the second
- `needs_robot` (boolean): false: a pure web page that works without a robot, so the address always opens; true: the page talks to the author's running robot and shows "not running" while there is none. A robot already running must be restarted to connect or disconnect
- `strategy_id` (number, required)
- `tags` (string): Comma-separated tag ids from get_app's tag_table, at most 3; an empty string clears them

## scope `trade`

Create/start/stop robots and send them commands: spends balance and places real orders. Confirm with the user first.

### create_robot

[trade] Create AND start a live robot from a strategy on the user's exchange account(s), or with no exchange for a strategy that needs none. This prepays one hour of the platform fee from the balance and the strategy will place real orders on the accounts given, except on a paper account (`paper: true` in list_platforms), where orders are matched on the node with virtual funds. When the user asks for paper or simulated trading, give only accounts with `paper: true`; if there is none, say so instead of using a real account. Returns the robot's state after the start attempt; if status is error, read `error`. `ignored_args` lists parameters passed that the strategy does not declare: they have no effect.

- `args` (object): Strategy parameter values, {name: value} or [[name, value], ...]; omitted ones use the strategy defaults
- `exchanges` (array of object): Exchange accounts and trading pairs the robot uses. Omit or pass [] for a strategy that uses no exchange (a crawler, a scheduler): the robot then runs with none attached
  - `pair` (string, required): e.g. BTC_USDT
  - `platform_id` (number, required): id from list_platforms
- `group_id` (number)
- `name` (string, required)
- `node_id` (number): Run on this node; omit to pick the least loaded online one of the user's own. One of public_nodes in list_nodes also works, but only when every exchange account given has `paper: true`; if it says needs_password, have the user verify first (verify_password)
- `period` (number): Default K-line period in seconds the strategy sees, default 60
- `strategy_id` (number, required)
- `strategy_version_id` (number): Pin a saved version instead of the latest source
- `tag` (string): A label kept on the robot and shown to the user, at most 50 characters. Use "ai" for every robot you create unless the user asks for another, so that list_robots with tag "ai" finds them again in any conversation. It cannot be changed later

### start_robot

[trade] Start a stopped robot with its current configuration (use update_robot first to change it). Charges the platform fee when the prepaid hour is used up and resumes real trading. Returns the robot's state after the start attempt. Starting clears the robot's alert flag (see set_robot_alert).

- `robot_id` (number, required)

### stop_robot

[trade] Stop a running robot (the strategy's exit handler runs; open positions are NOT closed automatically). Waits briefly for it to reach a final state and returns it. Stopping clears the robot's alert flag (`alert` in the result is then false; see set_robot_alert).

- `robot_id` (number, required)

### restart_robot

[trade] Stop a robot, wait for it to finish, then start it again with its current configuration. Same costs and effects as stop_robot + start_robot, including clearing the alert flag (see set_robot_alert).

- `robot_id` (number, required)

### send_robot_command

[trade] Send a command string to a running robot; the strategy reads it with GetCommand(). Interactive buttons use the form "name:value". What it does depends entirely on the strategy code — it may trade.

- `command` (string, required)
- `robot_id` (number, required)

## scope `danger`

Delete strategies/robots/nodes, publish strategies. Never included in a key by default; confirm with the user first.

### delete_node

[danger] Remove one of the user's self-hosted nodes from the account (it is logged out; robots on it are marked error). Cloud-hosted nodes cannot be deleted here because that destroys the server.

- `node_id` (number, required)

### delete_strategy

[danger] Delete one of the user's own strategies (soft delete, but there is no undo for the user; rented strategies cannot be deleted here). Refused while any robot, even a stopped one, still references it — find them with list_robots(strategy_id) and delete those robots first.

- `strategy_id` (number, required)

### publish_strategy

[danger] Make one of the user's strategies public (visibility=shared: source visible to everyone in the community) or private again. Paid/verified listings are not handled here.

- `strategy_id` (number, required)
- `visibility` (string one of private/shared, required)

### delete_robot

[danger] Delete a STOPPED robot. With remove_logs the robot's log database on the node is erased too (irreversible). A deleted robot is gone for this interface: get_robot and the other robot tools report it as not found.

- `remove_logs` (boolean): Default false
- `robot_id` (number, required)

## Legacy raw names

These older method names stay callable for existing integrations but are not listed in `tools/list`: `CommandRobot`, `GetExchangeList`, `GetNodeList`, `GetPlatformList`, `GetRobotDetail`, `GetRobotList`, `GetRobotLogs`, `GetStrategyList`, `Ping`, `RestartRobot`, `StopRobot`.

## Strategy languages

`language` values: `javascript`, `python`, `mylanguage`, `pine`, `flow`, `rust`, and `typescript` as an input alias (stored as `javascript` with a `//@ts-check` line). `blockly` is frozen: existing blockly strategies can still be read and backtested, but no new ones can be saved.
