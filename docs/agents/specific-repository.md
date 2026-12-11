# Triage Labels

The skills speak in terms of five canonical triage roles. This file maps those roles to the actual label strings used in this repo's issue tracker.

| Label in mattpocock/skills | Label in our tracker | Meaning                                  |
| -------------------------- | -------------------- | ---------------------------------------- |
| `needs-triage`             | `needs-triage`       | Maintainer needs to evaluate this issue  |
| `needs-info`               | `needs-info`         | Waiting on reporter for more information |
| `ready-for-agent`          | `ready-for-agent`    | Fully specified, ready for an AFK agent  |
| `ready-for-human`          | `ready-for-human`    | Requires human implementation            |
| `wontfix`                  | `wontfix`            | Will not be actioned                     |

When a skill mentions a role, use the corresponding label string from this table.

Edit the right-hand column to match whatever vocabulary you actually use.

## Session inbox and coordination

Marcio's decisions of 2026-12-11 09:05 and 10:15 BRT (ai-memory messages
`01a2648a-8f5c` and `01a26499-22c0`), recorded in each repository because
rules live per project, not in global files. It replaces the earlier rule of sending every decision through
two channels.

- **mandatory**: Every session of this repository runs the inbox watcher
  `~/.vault/scripts/vigiar-caixa.sh` as a background Bash command, with no
  model in the loop: start it when the session opens, handle what it
  announces (`memory_message_list`, then `memory_message_pop` by id), and
  start it again after each handled message. A Roundfix Run session
  (`ROUNDFIX_RUN_ID` set) is exempt and sends no messages.
- **mandatory**: The protocol, in Marcio's words:

  > Um canal só: a caixa do ai-memory, com a vigia ligada. O aviso direto
  > fica só para quem não tem vigia. Não se manda "recebido" nem
  > confirmação de confirmação: responde-se só com resultado, bloqueio ou
  > pergunta, e as mensagens são agrupadas. Run e fila são acompanhados só
  > por script sem modelo, que acorda a sessão apenas em exceção.

- **prohibited**: Do not follow a Run, the Delivery Queue or any other wait
  with Monitor, `/loop`, ScheduleWakeup, CronCreate or repeated model
  queries. Use a script with no model that exits, and so wakes the session,
  only on an exception.
- **mandatory**: The project `.claude/settings.json` sets
  `CLAUDE_CODE_AUTO_COMPACT_WINDOW=300000` and
  `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS=100000`. Effort stays medium.

## TypeSafe AI / Jev

Marcio's decision of 2026-12-11 10:15 BRT (ai-memory message `01a26499-22c0`)
moved this rule from the global agent instructions to every repository that
installs the `typesafe-ai` skill.

- When a task involves programmable semantic judgment—such as routing, ranking, extraction, or verification—or explicitly mentions TypeSafe or Jev, load and follow the `typesafe-ai` skill before planning or changing code.
- Treat the live TypeSafe documentation as the source of truth. Use `jev-latest` unless the user or task pins a model version, and never invent request or response fields.
- Log the versioned `model` ID that each response reports. Once thresholds are tuned against a version, pin that ID instead of the alias, because the alias moves with new releases.
- Keep questions and thresholds in one reviewable location and validate judgments against representative cases. Jev is strongest in English, so validate Portuguese or other non-English content before relying on its confidence.
- Read `TYPESAFE_API_KEY` from the environment only. Never print or commit it, and do not make live API calls unless the task authorizes sending the data and incurring API usage.

