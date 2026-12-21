# FMZ Quant skill for AI agents

One [Agent Skill](https://agentskills.io) that teaches an AI coding agent (Claude Code, Codex, Cursor, Gemini CLI, ... anything that follows the format) how to operate the [FMZ Quant](https://www.fmz.com) and [YouQuant (优宽)](https://www.youquant.com) trading platforms through their MCP tools and how to write strategies for them in every supported language. The two sites run the same platform (YouQuant for domestic Chinese futures), so one skill covers both.

## Install

```bash
npx skills add fmzquant/skills --global --yes -a claude-code
```

Set `-a` to your agent (`npx skills add --help` lists them).

Connecting an agent to the platform (device-code authorization, MCP URL, permissions) is described at https://www.fmz.com/agent/setup.md (https://www.youquant.com/agent/setup.md for YouQuant) and in the skill itself — the agent can read either and do it by itself.

## Layout

```
fmz/
├── SKILL.md                  entry point: connecting, the platform model, every MCP tool, workflows, safety rules,
│                             and a routing table that says which reference to read for which task
└── references/
    ├── javascript.md python.md rust.md pine.md mylanguage.md          how to write a strategy in each language
    ├── fmz.d.ts fmz.zh_CN.d.ts ctx.d.ts events.md selfcheck.js        JavaScript declarations, native event API, self-check
    ├── fmz.pyi fmz.zh_CN.pyi talib.pyi selfcheck.py                   Python
    ├── fmz.rs selfcheck.rs                                            Rust
    ├── pine-builtins.md                                               built-ins the Pine engine implements
    ├── mylanguage-functions.md mylanguage-examples/                   麦语言 dictionary and official templates
    ├── api-docs.md api.en.md api.zh.md                                the complete strategy API documentation (en/zh)
    ├── indicators.md ta.md talib.md                                   TA.* and talib.*
    ├── backtest.md backtest-config.md backtest-local.md               cloud backtesting, local engine on the agent's machine
    ├── app.md                                                         strategy frontends: page SDK, ctx.app, the app tools
    ├── tools.md rest-api.md                                           MCP tool parameters, REST extended API
    ├── user-guide.en.md user-guide.zh.md                              the platform user guide as markdown
    ├── youquant.md                                                    what differs on YouQuant: domestic futures through CTP
    └── youquant-api.zh.md youquant-user-guide.zh.md                   YouQuant's own API documentation and user guide
```

The agent loads `SKILL.md` when a task concerns FMZ or YouQuant and reads only the reference files that task needs. The generated references come from the platform's own sources; `scripts/build-references.py` rebuilds them (see its header for inputs).

## License

MIT. The documentation and declaration files are published by FMZ for strategy authors; keep the attribution when redistributing.
