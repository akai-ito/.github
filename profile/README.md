# <img src="https://raw.githubusercontent.com/akai-ito/.github/main/profile/mark.svg" width="34" alt=""> Ito

**A companion for your whole life that you run on your own machine, with a native iPhone app.**

Life is scattered across mail, calendars, places and your own head, and it needs following up long
after any one conversation ends. In Ito, a companion called Kumo reads your mail as it arrives,
keeps your calendar and plans, remembers what you tell it in a git repository you own, and comes
back to things on its own when they need you. Each night it dreams over the day: it tidies its
memory, plans tomorrow and writes your journal. If you let it, it learns your places from your
phone and links the people in your life to your contacts.

On your iPhone, the **Desk** shows Kumo, what's waiting on you and the moon from last night's
dream; **Chat** is one continuous conversation, with side threads for subjects of their own; and
**Life** gathers your days, places, people, what's going on and the pages Kumo made you. Kumo
drafts, files and schedules, and records each action with an undo; it never sends mail, and the
bigger steps wait for your go-ahead.

<p align="center">
  <img width="190" alt="The Desk at 07:40: Kumo, the moon from last night's dream, and 2 for you"
    src="https://raw.githubusercontent.com/akai-ito/.github/9a0439547f097919949dd9bd240792a0169051f3/profile/screens/desk.jpg">
  <img width="190" alt="The chat: a reply with Kumo's trail, two side threads and a table"
    src="https://raw.githubusercontent.com/akai-ito/.github/9a0439547f097919949dd9bd240792a0169051f3/profile/screens/chat.jpg">
  <img width="190" alt="The moon's page: last night's dream, replayed as a weave, line by line"
    src="https://raw.githubusercontent.com/akai-ito/.github/9a0439547f097919949dd9bd240792a0169051f3/profile/screens/last-night.jpg">
  <img width="190" alt="Life, Going on: matters, projects and goals as threads beside time"
    src="https://raw.githubusercontent.com/akai-ito/.github/9a0439547f097919949dd9bd240792a0169051f3/profile/screens/going-on.jpg">
</p>
<p align="center"><sub>The Desk, the chat, last night's dream and Life's Going on, in the built app
with fictional data.</sub></p>

## Repositories

| Repository | What it holds |
| --- | --- |
| [ito-core](https://github.com/akai-ito/ito-core) | The server, in TypeScript on Node: the agent loop on Codex, the event log and client API, memory and the dream, mail and calendar, places and people, capabilities and voice. **Start here:** a five-minute demo and the architecture |
| [ari-ios](https://github.com/akai-ito/ari-ios) | The iPhone app, in SwiftUI (Ari is its name in the code) |
| [.github](https://github.com/akai-ito/.github) | The contribution guide, the checks every repository shares, and the original design map |
| [ito-capabilities](https://github.com/akai-ito/ito-capabilities) | Archived: the capability SDK now lives in ito-core's `capabilities` folder |

## The engineering, in short

- **A protocol first.** Commands in, one resumable event stream out, with numbered guarantees and
  golden transcripts that both the server and the app replay in their tests.
- **Durable by default.** Every change is an event in SQLite, committed before it's confirmed; a
  dropped connection resumes exactly where it left off, and a crash leaves no turn half-finished.
- **Codex behind a small seam.** The agent runs on OpenAI's Codex, in its sandbox, with Ito's own
  tools over MCP and larger areas as shell commands with skill files.
- **Memory in git.** Markdown pages and a journal, one commit per change, with hybrid search, and
  a nightly dream that tends it, plans tomorrow and writes the day's journal.
- **Your places stay home.** The phone's trail goes only to your own machine, which works out
  places, trips and the heat of where your time went; you can forget any of it.
- **Proactive, within limits.** Kumo sets itself wake-ups and wakes on new mail, calendar changes
  and your comings and goings; approvals pause the turn, mail is drafts only, and every action has
  a record.

Ito is a personal project, in use by its author on his own home server. It's single-user by design
and not packaged for others yet.

## The name

- 糸 (*ito*) is Japanese for thread.
- 意図, read the same way, means intention.
- 赤い糸 (*akai ito*), the organisation's name, is the red thread of fate, said to tie together
  people who are meant to meet.

---

<sub>Source-available under your choice of the
[PolyForm Noncommercial](https://polyformproject.org/licenses/noncommercial/1.0.0) or
[PolyForm Small Business](https://polyformproject.org/licenses/small-business/1.0.0) licence.</sub>
