# xtoken

Find and kill the Claude Code tokens you pay for **every single turn**.

```
$ xtoken audit

all time — per-turn fixed overhead was paid on every one of your 20,740 turns

plugin                               skills   uses  tok/turn  cost so far
engineering-advanced-skills              79      0     7,782      $137.62  <- UNUSED, uninstall
caveman                                  13     23     1,402       $24.79
frontend-design                           1      0        72        $1.27
```

That first line is real: a plugin installed once, never invoked, silently adding
~7.8k tokens to the system prompt of **every turn of every session**. One
`claude plugin uninstall` made every future session cheaper and leaner — with
zero loss of capability, because it was never used.

## The insight

A token's real cost is not its size — it is `size x turns it stays in context`.
Every API turn re-reads your entire context: system prompt, plugin skill
descriptions, CLAUDE.md, all prior tool results.

Tools like [rtk](https://github.com/rtk-ai/rtk) shrink Bash output at injection
time and [caveman](https://github.com/juliusbrussee/caveman) shrinks model
prose — both attack injection size. xtoken attacks the third and largest sink:
**context residency**. Fixed overhead has the worst possible multiplier — it is
paid on every turn, forever. In the profiled sessions that built this tool, it
was **27% of all tokens processed**.

Leaner fixed context is not just cheaper. It means more headroom before
compaction kicks in and less irrelevant instruction noise in front of the
model — quality goes up, not down.

## Install

```bash
git clone https://github.com/<you>/xtoken && cd xtoken
chmod +x xtoken
ln -s "$(pwd)/xtoken" ~/.local/bin/xtoken
```

Single-file stdlib Python 3.8+. No dependencies. Reads your local `~/.claude`
session logs and **never sends anything anywhere**.

## Commands

### `xtoken profile [--days N]`

Where your tokens actually go — real usage fields from the session logs, priced
per model (cache reads at 0.1x input price, cache writes at 1.25x):

```
last 7 days | sessions 246 | turns 4,652

API usage and cost by model
  claude-opus-4-8     in 2,133,074  cache_r 366,605,282  cache_w 11,902,160  out 3,593,917  $358.20
  ...
  TOTAL (API-price equivalent)                                                              $417.32

context residency (the real bill)
  total context processed       413,432,780 tokens
  median context per turn            79,392
  fixed overhead per turn            24,294  (median first-turn context)
  fixed overhead total          113,015,688  (27% of everything, ~$114.08)

tool results injected (each replayed every later turn of its session)
  Read       443,612 tok  (425 calls, avg 1,043)
  Bash       235,719 tok  (809 calls, avg 291)
  ...
```

On a subscription plan you don't pay per token, but the dollar figure is still
the honest measure of compute you burn — and context headroom you lose.

### `xtoken audit [--days N]`

Dead weight in your fixed overhead:

- every installed plugin: skill count, tokens it adds to each turn's system
  prompt, what it has cost so far at your own blended rate — and whether you
  ever actually invoked it (cross-referenced against your logs)
- flags installed-but-never-used plugins
- global CLAUDE.md + imports size
- the skills and agents you genuinely use

### `xtoken fix [--days N] [--yes]`

Acts on the audit. Lists every plugin that is both heavy (>100 tok/turn) and
never invoked in your logs, then uninstalls each one via
`claude plugin uninstall` — asking for confirmation per plugin unless you pass
`--yes`:

```
plugins with zero invocations in your logs (all time):

  engineering-advanced-skills            7,782 tok/turn  (~$137.97 so far)

uninstall engineering-advanced-skills@claude-code-skills? [y/N] y
  uninstalled engineering-advanced-skills@claude-code-skills  (-7,782 tok/turn)

freed 7,782 tokens from every future turn
```

This is the only command that changes anything; `profile` and `audit` are
read-only.

## What to do with the results

| Finding | Fix | Risk |
|---|---|---|
| Plugin with 0 uses | `xtoken fix` | none — it was never used |
| Fat CLAUDE.md | compress it (caveman ships `/caveman:compress`) | low |
| Read dominates tool results | read file outlines/ranges instead of whole files; isolate fat reads in subagents | low |
| Huge median context per turn | `/clear` between unrelated tasks; let compaction run | low |

## Notes

- Token counts for tool-result text use a ~3.7 chars/token estimate; API totals
  and costs come from the exact usage fields in the logs.
- Pricing table is built in (Fable/Opus/Sonnet/Haiku, June 2026); unknown
  models are listed unpriced.
- "cost so far" in audit assumes the plugin was installed for the whole
  window; for recent installs it overstates the past, but the tok/turn figure
  is what you keep paying going forward.

## License

MIT
