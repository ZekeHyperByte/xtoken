<div align="center">

# ⚡ xtoken

**Cut Claude Code's biggest token sink — file reads — by 70–95%.<br>
Then kill the overhead you pay on every single turn.**

[![Python](https://img.shields.io/badge/python-3.8%2B-blue)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![Privacy](https://img.shields.io/badge/network%20calls-zero-orange)

*Single-file, stdlib-only Python. Reads your local `~/.claude` logs.<br>
Never sends anything anywhere.*

</div>

---

## The missing lane

Every turn, the API re-reads your **entire context**. So a token's real cost
is not its size — it's `size × turns it stays in context`. Profiling 292
real-world sessions (1.9B context tokens) showed where those tokens come from:

| Lane | Share of injected tool tokens | Guarded by |
|---|---:|---|
| **File reads (`Read`)** | **68%** | **nobody — until now** |
| Shell output (`Bash`) | 23% | [rtk](https://github.com/rtk-ai/rtk) |
| Model prose | — | [caveman](https://github.com/juliusbrussee/caveman) |

xtoken closes the Read lane — and audits the *fixed* overhead (plugins,
CLAUDE.md) that gets re-read on every turn of every session, forever.

---

## 🛡 The read guard

```bash
xtoken install-hook
```

From then on, when the model tries to swallow a 400+ line file whole, the
guard intercepts and hands back a **line-numbered outline** instead:

```
xtoken read guard: phase1_build_llm_augmentation.py is 554 lines (~5,988 tokens).
Instead of reading it whole, here is its line-numbered outline — Read only the
ranges you need using offset/limit.

    12  def llm_augment_bit_manipulation(examples, n_augment) -> ...
    74  def llm_augment_text_encryption(examples, n_augment) -> ...
   143  def llm_augment_number_bases(examples, n_augment) -> ...
```

The model then reads the 40 lines it actually needs.

> **5,988 tokens → ~600 tokens. A 90% cut on a single read** — multiplied by
> every later turn of the session, because context is re-read each turn.

**Designed to never get in the way:**

- 🎯 Ranged reads (`offset`/`limit`) are **never blocked** — that's the
  behavior the guard teaches
- 🗂 Knows definitions for Python, JS/TS, Go, Rust, Java/Kotlin/C#, Ruby,
  PHP, C/C++, shell, SQL, and Markdown headings; even-sampling fallback for
  everything else
- 🛟 **Fails open** — any error, any weird input, the read proceeds untouched
- 🔌 `XTOKEN_GUARD=off` bypasses for a session; `xtoken uninstall-hook`
  removes it (your settings are backed up on install)

Track the winnings, rtk-style:

```
$ xtoken gain
read guard: 31 big-file reads converted to outlines
tokens kept out of context: 187,422
```

---

## 🔍 The auditor

The guard attacks the per-session sink. The audit attacks the per-turn one —
the system prompt freight you pay before typing a single word:

```
$ xtoken audit

all time — per-turn fixed overhead was paid on every one of your 20,740 turns

plugin                               skills   uses  tok/turn  cost so far
engineering-advanced-skills              79      0     7,782      $137.62  <- UNUSED, uninstall
caveman                                  13     23     1,402       $24.79
frontend-design                           1      0        72        $1.27
```

That first line is real: a plugin installed once, never invoked, silently
adding ~7.8k tokens to **every turn of every session**. Plugin *bodies* load
on demand — but their *descriptions* sit in the system prompt always. That's
the ad space you're paying for.

```bash
xtoken fix        # uninstalls the flagged plugins, confirming each one
```

---

## 📊 The profiler

```
$ xtoken profile --days 7

last 7 days | sessions 246 | turns 4,652

API usage and cost by model (cache read 0.1x, write 1.25x input price)
  claude-opus-4-8    in 2,133,074  cache_r 366,605,282  cache_w 11,902,160  out 3,593,917  $358.20
  TOTAL (API-price equivalent)                                                             $417.32

context residency (the real bill)
  total context processed       413,432,780 tokens
  fixed overhead per turn            24,294  (median first-turn context)
  fixed overhead total          113,015,688  (27% of everything, ~$114.08)

tool results injected (each replayed every later turn of its session)
  Read       443,612 tok  (425 calls, avg 1,043)
  Bash       235,719 tok  (809 calls, avg 291)
```

Exact numbers from the API usage fields in your logs, priced per model. On a
subscription you don't pay per token — but the dollar figure is still the
honest measure of compute you burn and context headroom you lose.

---

## 🚀 Install

```bash
git clone https://github.com/ZekeHyperByte/xtoken && cd xtoken
chmod +x xtoken
ln -s "$(pwd)/xtoken" ~/.local/bin/xtoken

xtoken profile        # see your burn
xtoken audit          # find the dead weight
xtoken fix            # remove it
xtoken install-hook   # guard the Read lane
```

Python 3.8+, no dependencies, no network. `profile`, `audit`, and `gain` are
read-only; `fix` and `install-hook` confirm or back up before changing
anything.

## Commands

| Command | What it does | Touches your setup? |
|---|---|---|
| `xtoken profile [--days N]` | Per-model usage + cost, residency breakdown | no |
| `xtoken audit [--days N]` | Per-plugin tok/turn vs actual invocations | no |
| `xtoken fix [--yes]` | Uninstall heavy, never-used plugins | asks per plugin |
| `xtoken install-hook` | Enable the read guard | backs up settings first |
| `xtoken uninstall-hook` | Disable the read guard | yes |
| `xtoken gain` | Tokens the guard has saved | no |

## Notes

- Tool-result token counts use a ~3.7 chars/token estimate; API totals and
  costs come from exact usage fields.
- Pricing table built in (Fable / Opus / Sonnet / Haiku, June 2026); unknown
  models listed unpriced.
- Audit's "cost so far" assumes the plugin was installed for the whole
  window — for recent installs it overstates the past, but tok/turn is what
  you keep paying going forward.

## License

[MIT](LICENSE)
