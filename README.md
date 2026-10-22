# bot_army_decomp_coach

**Retired 2026-10-22.** This repo is kept for history. It has no pillar flag
(`services:bots:decomp_coach:enabled` is `false`), no state in `salt/top.sls`,
no installed release, and no caller. Nothing on the bus subscribes to
`coach.decompose`, `coach.session_anchor` or `coach.energy_check`.

## What it was meant to do

Three on-demand request/reply services — never a background loop:

| Subject | Intent |
|---|---|
| `coach.decompose` | A vague project goes in; 3–5 clarifying questions and a GTD task holding them come out, so fog becomes a first step. |
| `coach.session_anchor` | After an interruption or context switch, return the current task, the last note and one sentence to get back in. |
| `coach.energy_check` | How long has she been at this, and should she continue / break / pivot / wrap up. |

The design was pull, not push: a TUI or the bridge would ask. The bot itself
never scheduled anything.

## Why it was retired

Evidence gathered 2026-10-22, before any code was written:

- **It never ran.** `mini:/opt/ergon/releases/decomp_coach_bot/releases` was
  empty (created 2026-08-17, never populated). Air had no release directory at
  all. No launchd plist existed on either host. The only GitHub release is
  `v0.1.0` (2026-08-17), never installed.
- **It could not have run.** `Services.DecomposeService` and the handlers call
  `BotArmyLibraryCore.NATS.request/3`, which does not exist, and the consumer
  replied through `BotArmyLibraryCore.NATS.Connection.pub/3`, which does not
  exist either. Every subject would have raised `UndefinedFunctionError`.
- **Nothing called it.** The three subjects appeared nowhere outside this repo,
  the bridge's three proxy arms, and `scripts/unblock_chain.py`'s first rung —
  which already fell through to `llm.request.chat` when the coach did not
  answer, as it had not for two months.
- **The work is live elsewhere.** `gtd.coach.chat` and `gtd.decomposition.*`
  own decomposition, with her real projects in front of the model; the panel's
  timer strip and timers card hold session length; the panel's *What's next*
  card does reconnection.

## If you are tempted to resurrect it

Read `config/retired_bots.txt` and
`docs/architecture/…` in `ergon_top_directory` first, and note that the
decomposition flow it was built for now lives in `bot_army_gtd`. A new bot needs
an external trigger — a real caller or a paying user — not a name that already
exists in a pillar file.
