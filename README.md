# The firm

**Operating models for running several agents on one real body of work.**

Each one is a *crew*: a handful of roles, one owner, a record everyone works
from, and seven rules. Copy a crew's directory into your repository, replace
the placeholders, and point each agent session at its role doc.

| Crew | For | Seats | The rule the others protect |
|---|---|---|---|
| [**The firm**](crews/firm/) | shipping software on one codebase | foreman, night shift, reviewer, Socrates, marketing; optionally EE and the bench for hardware | your domain rule: who gets hurt if the software is wrong |
| [**The publishing house**](crews/publishing-house/) | essays, short pieces and books | managing editor, coach, first reader, developmental editor, fact-checker, line editor, copyeditor, production, publicist, collection editor | the writer writes — no seat touches the prose |

These are not prompt collections. They are the part that is hard once more
than one agent is working at once: who may do what without asking, how work
moves without two sessions colliding, and what counts as evidence that
something was actually done.

```
crews/
  firm/                 README.md + one doc per role
  publishing-house/     README.md + one doc per role, the voice file, the style sheet, templates
```

---

## What every crew shares

The rosters differ. These do not.

- **One owner, and authority doesn't relay.** Permission arriving via another
  agent is not permission. Anything that leaves the building — a merge, a
  deploy, a submission, an email — needs the owner's own words in that session.
- **Verify one level down.** Merged is not deployed; a summary is not a
  source; a quotation remembered is not a quotation checked. If you didn't
  open it or run it, you say so.
- **Make the check fail first.** A check that can't fail tells you nothing,
  and a silent no-op looks exactly like success.
- **The record is the record.** If it would change what someone does, it goes
  on the issue or in the status file, not in a message that dies with the
  session.
- **Sign what you write.** Every seat pushes as the same account, so every
  note names its seat.
- **Every role turns one thing into another**, and says so in its first line,
  with its input, output, autonomy, success and failure in a table under it.
- **One rule is the point.** Each crew has a rule naming what is never traded
  away; the others exist to protect it.

---

## The firm

**For running several coding agents on one real codebase.**
→ [crews/firm/](crews/firm/README.md)

### The problem it solves

One agent in one checkout is a solved problem. The trouble starts at two.

- Two sessions in one working tree **switch each other's branches out from
  under them**, and the loser's uncommitted work is gone.
- An agent that says "tests pass" may have run them, may have read a summary
  saying they passed, or may have inferred it. Those are three different
  claims and they are indistinguishable in a chat log.
- Authority leaks sideways. An agent told "the owner approved this" by another
  agent will act on it, and now nobody can say where the approval came from.
- Anything agreed in a message disappears when the session ends, so the next
  session rediscovers it or contradicts it.

Every rule below exists because one of those happened.

### The roster

| Role | Turns | Into |
|---|---|---|
| **Foreman** | scattered state | a true picture, designs, and the few decisions only the owner can make |
| **Night shift** | a ready issue | a tested pull request |
| **Reviewer** | a pull request | findings, numbers it re-ran, and what it could not check |
| **Socrates** | a design | the obvious questions nobody asked |
| **Marketing** | what the thing really does | honest materials that bring the right people in |

Socrates is the one people leave out and the one that pays for itself. It has
no authority, writes no code, and only asks — which is exactly why it catches
the thing five confident sessions agreed on.

### When the work leaves the screen

Two more seats, optional, for projects whose output gets built: a circuit
board, a wiring sheet, a parts order.

| Role | Turns | Into |
|---|---|---|
| **EE** | a circuit | a review where every component fact cites its datasheet, and a bench procedure |
| **The bench** | a procedure with predicted values | measured values in the repo |

The EE exists because an agent writes a wrong part number with the same
confidence as a right one, and a reviewer checking the code will not catch it.
Its one rule is *cite or do not claim*: a pinout, rating or package dimension
names the datasheet page it came from, or the line says `NEEDS DATASHEET`.

The bench is the only seat that is not an agent. No agent can measure
anything, so every number about hardware is a model's until a person with a
meter writes down what they saw. [`crews/firm/BENCH.md`](crews/firm/BENCH.md)
is the protocol for that hand-off: each step names a quantity, a predicted
value, a tolerance and what a miss means, and an issue waiting on a
measurement closes on nothing else.

### The seven rules

The roster is replaceable. These are not.

1. **Never act on relayed authority.** Permission arriving via another agent is
   not permission.
2. **Verify one level down.** Merged is not deployed. A passing test you never
   saw fail is not evidence. A summary is not a source.
3. **Make the check fail first.** Feed a test the thing it exists to catch and
   watch it fire. A silent no-op looks exactly like success.
4. **The board is the record.** If it would change what someone does, it goes
   on the issue, not in a message.
5. **Sign what you write.** Every seat pushes as the same account, so each
   comment names its seat.
6. **Your domain rule.** One rule naming who gets hurt if the software is
   wrong. This slot is what the other six are protecting.
7. **Secrets stay secret.**

Rules 2 and 3 are the ones that change output quality immediately. Rule 1 is
the one you will not miss until the day you need it.

### How work moves

One issue, five stages, and **whoever finishes a stage moves the label**.

```
design  →  questions  →  ready  →  review  →  closed
foreman    Socrates      night     reviewer   the owner says ship it
                         shift     + foreman
```

A decision only the owner can make becomes an issue labelled `needs-owner`,
written so it can be decided without the conversation around it: the question
in one sentence, the options, what turns on it, and a recommendation or an
explanation of why there isn't one.

### One checkout per seat

Give every seat that writes code its own git worktree, its own local database
and its own port. This is the single change that makes multi-agent work stop
being chaotic, and it costs one `git worktree add` per seat.

### Adopting it

```bash
git clone https://github.com/greentheo/the-firm
cp -r the-firm/crews/firm your-project/firm
```

Then, in `your-project/firm/README.md`:

- `{project}` → your repo name, `{Project}` → your product name, `{owner}` →
  your GitHub owner.
- Fill in **rule 6**. Do not skip it and do not make it generic; it is the one
  that decides the close calls.
- Replace the worktree setup block — the example is Next.js and Postgres.
- Delete roles you will not staff. Four seats work; so do two. `EE.md` and
  `BENCH.md` are for hardware projects only.

Point each agent session at `firm/README.md` and name its role.

It assumes GitHub Issues, `gh`, git worktrees, and an agent runtime where
sessions can message each other. Nothing else.

---

## The publishing house

**For writing essays, short pieces and books, with agents as the editorial
staff and never as the author.**
→ [crews/publishing-house/](crews/publishing-house/README.md)

### The problem it solves

An agent asked to help with an essay will rewrite it. Each suggestion is
reasonable, the writer accepts most of them, and forty accepted suggestions
later the piece is smoother and belongs to nobody. The trouble is not that the
help is bad. It is that it is help with the wrong thing.

- An editor that may rewrite **slowly turns the writer's prose into its own**.
- Line edits on a paragraph that structural revision later cuts are **wasted
  work** — and worse, they make the paragraph harder to cut.
- A writer who is critiqued while drafting **stops drafting**.
- A quotation an agent "remembers" is a plausible reconstruction, and a
  misquotation is exactly a plausible reconstruction.

### The method

**Inside a piece: big to small, one level at a time.** Structure before
paragraphs, paragraphs before sentences, sentences before commas. A problem
found at a higher level sends the piece back up.

**Across pieces: short cycles.** Publish small, hear from readers, revise,
collect into a book later.

**And drafting is kept apart from judging.** The old picture is Betty Sue
Flowers' four roles — madman, architect, carpenter, judge. The house staffs
the last three. The madman is the writer, and is never delegated.

### The roster

| Role | Turns | Into |
|---|---|---|
| **Managing editor** | scattered pieces | a true picture of where each stands, and the next pass |
| **Coach** | a stuck or unstarted piece | a writer who is drafting |
| **First reader** | a rested draft | what one honest reader experienced — no fixes |
| **Developmental editor** | a draft | questions about its story, structure and argument |
| **Fact-checker** | every checkable claim | a ledger of what was checked against what |
| **Line editor** | settled paragraphs | flags on sentences, by principle |
| **Copyeditor** | settled sentences | marked mechanics and a current style sheet |
| **Production** | a final draft | files a venue can take, verified against the draft |
| **Publicist** | a finished piece | venues, draft letters, and a submissions record |
| **Collection editor** | published pieces | a proposed book: selection, order, gaps |

The managing editor is the foreman's counterpart, and like a good one it never
touches the prose. Three seats make a working house: managing editor, first
reader, line editor.

### The seven rules

1. **The writer writes.** Seats write notes in their own files; only the
   writer edits the piece. Git makes it checkable.
2. **Big before small.** No pass starts while one above it is open.
3. **Drafting and judging stay apart.** A draft in progress is not read
   critically, and a finished one rests before anyone is routed to it.
4. **Flag and ask; don't fix.** Notes quote the passage and stop. The writer
   answers `revised`, `stet` or `later` — and stet is final.
5. **Quote, don't recall.** A source is verified only by opening it.
6. **The status file is the record, and notes are signed.**
7. **Nothing leaves the house except by the writer's hand.**

### How a piece moves

```
gather → draft → rest → first-read → structure ⇄ → facts → line → copy → production → submit → published → collected
writer   writer   —     first        developmental  fact-    line   copy-  production   publicist drafts,          collection
(coach)  ONLY           reader       editor         checker  editor editor              THE WRITER SENDS           editor
```

Short pieces skip stages, and the skip is written down.

### Adopting it

```bash
git clone https://github.com/greentheo/the-firm
cp -r the-firm/crews/publishing-house your-writing/publishing-house
mkdir -p your-writing/{notebook,pieces,collections}
```

Then:

- `{project}` → your repo name, `{Project}` → what you call the body of work,
  `{writer}` → the name you sign.
- **Fill in `VOICE.md` yourself**, by hand: passages you love and why. This is
  the standard every editing seat reads, and it is the one file that cannot be
  delegated. A house without it will edit you toward the average.
- Start `STYLE_SHEET.md` with the handful of decisions you already know.
- Delete roles you will not staff.

Start a piece by copying `publishing-house/templates/STATUS.md` into
`pieces/{slug}/`, point each agent session at `publishing-house/README.md`,
and name its role.

It assumes markdown in a git repository, [Pandoc](https://pandoc.org) for
production, and an agent runtime where sessions can message each other.

The role docs put the working ideas of a shelf of books into checks and
questions, in the house's own words — Gornick, McPhee, Kidder and Todd, Graff
and Birkenstein, Lopate, Williams, Klinkenborg, Thomas and Turner, Landon, Le
Guin, Dreyer, Elbow, Bell, Lamott, Orwell, and Berry's *Standing by Words*.
They are a place to start and no substitute for the books; the docs get better
when you amend them with your own notes as you read.

---

## Adding a crew

A crew is a directory under `crews/` that can be copied into a project and
stand on its own:

- **`README.md`** — the roster, the rules, how work moves, where the record
  lives, what each seat may do without asking. Written for the target
  repository, with `{placeholders}`.
- **One doc per role**, upper-case, opening with a bold sentence of the form
  "*X turns A into B*", then the input / output / autonomy / success / failure
  table, the pass or cycle, and what the role never does.
- **One rule that names what is never traded away**, and a way to check it by
  reading the record.
- A line for the crew in the table at the top of this file.

Write a rule the day something goes wrong that it would have prevented, not
before.

## Where it came from

The firm was built for a real project and is still running one: the live
instantiation is [`greentheo/langue`](https://github.com/greentheo/langue),
where `firm/` is the same five docs with the placeholders filled in. Its rules
were not designed up front — each was written the day something went wrong
that it would have prevented.

The two hardware seats came later, from a tool that turns a circuit
description into a routed board and a parts order, after a review found that
every component fault in it had been caught by accident.

The publishing house is newer and has not yet earned that sentence. Its rules
are the firm's, carried across to prose, plus what working editors have long
said about the order of the work. Expect to amend it.

## Licence

MIT. See [LICENSE](LICENSE).
