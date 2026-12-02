# claudestuff

> Plugins and skills I've built for Claude Code. Install what's useful, study the patterns, build your own.

```bash
# Add the marketplace
/plugin marketplace add bloknayrb/claudestuff

# Browse and install plugins
/plugin

# Or install one directly
/plugin install docket@claudestuff-marketplace
```

## What's here

Sixteen plugins in two kinds:

- **Claude Code mods** change Claude Code itself: panels, buttons above the prompt, status lines, and checks on
  tool calls. They need a recent Claude Code with function-hook mods.
- **Skill, agent and command plugins** give Claude domain knowledge, specialist agents and slash commands. They don't
  need the function-hook mod API.

| Plugin | Kind | Use it when you want to… |
|---|---|---|
| [docket](#docket) | Mod | keep track of everything Claude said is yours to decide or do |
| [bridge](#bridge) | Mod | answer Claude's decisions from a pane while it keeps working |
| [quartermaster](#quartermaster) | Mod | choose a model for each subagent and see a usage cap coming |
| [claim-ledger](#claim-ledger) | Mod | catch "tests pass" or "I've pushed" when no such run happened |
| [anti-slop](#anti-slop) | Agent + hook | audit a branch before you open a PR |
| [dev-tools](#dev-tools) | Command + skill + hook | run GitHub Actions or GitLab CI locally before pushing |
| [documentation-updater](#documentation-updater) | Skill | audit and update a repo's README, CHANGELOG and code docs |
| [professional-agents](#professional-agents) | Agents | have role-based agents (tech lead, QA, product owner…) |
| [android-dev](#android-dev) | Agent + skills | build an Android app with Kotlin and Jetpack Compose |
| [ms-office-suite](#ms-office-suite) | Skills | create and edit Word, Excel, PowerPoint and PDF files |
| [ghostwriter](#ghostwriter) | Commands + agent + skill | have Claude learn your writing style and write in it |
| [nanobanana](#nanobanana) | Skill | write better prompts for the Nano Banana image MCP server |
| [personal-finance](#personal-finance) | Agents + skills | budget, plan debt payoff, and analyze a portfolio |
| [career-coach](#career-coach) | Agents + skills | review a résumé, practice interviews, negotiate an offer |
| [focus-tools](#focus-tools) | Command + skill | get unstuck and find one next action |
| [example-plugin](#example-plugin) | Everything | learn how a plugin is put together |

---

## Claude Code mods

These four use Claude Code's function-hook mod API, which is early access and changes between releases. Each
README lists the Claude Code version it was built against.

### docket

**Never lose an ask that scrolled away.** Docket reads Claude's replies and lists everything it said is yours to
decide or do: "your call: SQLite or Postgres?", "you'll need to run `gh auth login`". An item clears when you answer
it or act on it, when Claude reports it done, or when you dismiss it.

![Rendering of docket's own UI output: the Docket panel with two decisions and one to-do, and the amber button above the prompt](docs/images/docket.png)

- An amber button above the prompt shows how many items are open; click it or type `/docket` to open the panel.
- Each item has **Reply here**, **/btw** (ask Claude about it on the side), **Done** and **✕**. **Reply new** answers
  in a new window on Windows.
- **Walk through** has Claude take you through the open decisions or to-dos one at a time.
- Vim keys (`j` `k` `h` `l` `g` `o` `dd`), and the list survives `--resume` and can carry to your next session.

Requires Claude Code 2.1.317 or newer. [Full README →](plugins/docket/README.md)

### bridge

**Decisions without stopping.** Instead of blocking on a question, Claude posts the decision to a queue with its
context, its options and the one it recommends, then keeps working. You answer from a pane with one key.

![Rendering of bridge's own UI output: the Bridge pane with two pending decisions, each with options, a recommendation and its reasons](docs/images/bridge.png)

- Each card shows the question, context, options, Claude's recommendation, why it recommends it, and why the call is
  yours rather than Claude's.
- Keys act on the oldest card: `1`–`4` pick an option, `m` ("Make it so") takes the recommended one, `o` lets you
  write your own answer.
- A flag above the prompt counts what is pending; `/bridge` opens the pane.

Requires Claude Code 2.1.292 or newer. [Full README →](plugins/bridge/README.md)

### quartermaster

**Deliberate subagent spending.** Quartermaster asks Claude to choose a model when it spawns a general-purpose
subagent without one, and warns before a heavy-model spawn late in the five-hour window.

![Rendering of quartermaster's own output: the /quartermaster report, a 50% toast, a soft-denied Agent call, and the pace status line](docs/images/quartermaster.png)

- **Soft deny:** a spawn with no `model` is refused once with guidance; re-issuing the same call runs it anyway.
- **Heavy-model guard:** past 75% of the five-hour window, an `opus` or `fable` spawn is refused once, with the
  reading and the projected cap time.
- **Pace line:** one status line with when you'll hit the five-hour and weekly caps at the current pace, and how many
  subagents ran on which model.
- **`/quartermaster`** shows both windows, burn rate, the guards' counts and the config.

Requires Claude Code 2.1.292 or newer and a subscription that reports rate limits (for the pace line and toasts).
[Full README →](plugins/quartermaster/README.md)

### claim-ledger

**Claims checked against what actually ran.** When Claude ends a turn saying tests pass, the build is clean, or it
pushed, Claim Ledger looks for the tool call that backs it and adds a line beneath the answer when there isn't one.

![Rendering of claim-ledger's own output: Claim Ledger flagging "All tests pass" with no test run after the last edit, and "I've pushed" with no git push](docs/images/claim-ledger.png)

- Covers tests, builds and type-checks, and shipping (`git commit`, `git push`, `gh pr create`, merges).
- Understands masked exit codes (piped into `tail`, `; echo`) and reads the output for a result instead.
- Makes no model calls and never blocks a tool. With `tellModel` on, Claude sees the flags on its next request.
- `/claim-ledger` reports how often a flagged claim was later backed.

[Full README →](plugins/claim-ledger/README.md)

> **About these screenshots:** each one is drawn from the mod's own code. The UI tree came from running the plugin
> under `claude plugin test` (`ui.drawn()` for panes and bands; the returned text for status lines, toasts, denies
> and notes), then rendered in a terminal-style frame. The window chrome and colors approximate Claude Code; the
> layout and every word inside the panes are the mod's real output.

---

## Developer tools

### anti-slop

A pre-PR auditor agent. It checks that the PR description matches the diff, that commits are clean, that the PR
template is filled in and that `Closes #N` is there when it should be. A hook reminds Claude to run it before `gh pr create`.
[README →](plugins/anti-slop/README.md)

### dev-tools

`/wrkflw` validates and runs `.github/workflows` and GitLab pipelines locally with the
[`wrkflw`](https://github.com/bahdotsh/wrkflw) CLI, and a pre-push hook reminds you when the repo has CI files.
Requires `wrkflw` (`cargo install wrkflw` or `brew install wrkflw`); Docker or Podman only for those runtimes.
[README →](plugins/dev-tools/README.md)

### documentation-updater

A skill for the whole documentation lifecycle: it detects the project type, audits doc quality, and generates or
updates README, CHANGELOG, CONTRIBUTING and code docs. [SKILL.md →](skills/documentation-updater/SKILL.md)

### professional-agents

Eight role-based agents: Developer, Tech Lead, Product Owner, UX Designer, QA Reviewer, Researcher, Strategic PM and
DOCX Editor. Useful as-is and as examples of agent design. [README →](plugins/professional-agents/README.md)

### android-dev

An Android routing agent with four skills: architecture (MVVM, Hilt, project setup), Compose UI (components, state,
navigation), platform APIs and permissions, and build, test and Play Store publishing.
[README →](plugins/android-dev/README.md)

## Documents, writing and images

### ms-office-suite

Skills for PPTX, DOCX, Word styles, XLSX and PDF: create and edit Office documents from Claude Code. Requires Python
packages (openpyxl, pypdf and others), Node.js and LibreOffice. [README →](plugins/ms-office-suite/README.md)

### ghostwriter

`/learn-my-style` builds a named voice profile from your writing samples; `/ghostwrite` and the Ghostwriter agent
then draft, rewrite, critique and tone-shift text in that voice. [README →](plugins/ghostwriter/README.md)

### nanobanana

A prompting skill for the Nano Banana image-generation MCP server (Gemini image models): model choice, prompt
structure, visual grounding, multi-image editing and cost. Requires the Nano Banana MCP server.
[README →](plugins/nanobanana/README.md)

## Personal

### personal-finance

Budgeting, investing and financial-planning skills grounded in Bogleheads principles, plus Budget Analyst and
Portfolio Analyzer agents: spending analysis, debt payoff comparison, three-fund portfolios, tax-advantaged accounts
and goal projection. Educational, not financial advice. [README →](plugins/personal-finance/README.md)

### career-coach

A Career Coach agent with Résumé Reviewer and Mock Interviewer agents, and skills for career exploration (GROW,
RIASEC), job search (ATS keywords, résumé writing, networking) and interviews (STAR practice, salary negotiation).
[README →](plugins/career-coach/README.md)

### focus-tools

`/sos` cuts through overwhelm to one next action, backed by an executive-function support skill. It is a reference
implementation that expects a task state file, so adapt the paths for your setup.
[README →](plugins/focus-tools/README.md)

## Learning

### example-plugin

One of every component: a `/hello` command, a Code Reviewer agent, an example skill, a post-tool hook and an MCP
config. Start here to see how a plugin fits together. [README →](plugins/example-plugin/README.md)

---

## Standalone skills

Skills in [`skills/`](skills/) work without a plugin:

| Skill | Purpose |
|-------|---------|
| [skill-creation](skills/skill-creation/) | Guide for creating effective skills |
| [testing-best-practices](skills/testing-best-practices/) | Unit and integration test patterns |
| [api-design](skills/api-design/) | RESTful API design principles |
| [security-review](skills/security-review/) | OWASP-based security patterns |
| [documentation-updater](skills/documentation-updater/) | Doc audit and generation (also installable as a plugin) |

## Creating your own

### Minimum viable plugin

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json
└── README.md
```

```json
// plugin.json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "What my plugin does"
}
```

### Adding components

| Component | Location | File Format |
|-----------|----------|-------------|
| Commands | `commands/` | `name.md` with YAML frontmatter |
| Agents | `agents/` | `name.md` with YAML frontmatter |
| Skills | `skills/name/` | `SKILL.md` |
| Hooks | `hooks/` | `hooks.json` |
| MCP | root | `.mcp.json` |

Standard locations are discovered automatically; don't list them in `plugin.json`. See
[example-plugin](plugins/example-plugin/) for a complete reference, and [docket](plugins/docket/) or
[bridge](plugins/bridge/) for function-hook mods with tests (`claude plugin test plugins/<name>`).

## Documentation

| Document | Purpose |
|----------|---------|
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute, showcase philosophy |
| [SECURITY.md](SECURITY.md) | Security considerations for plugins |
| [CHANGELOG.md](CHANGELOG.md) | Version history and roadmap |
| [docs/test-protocol.md](docs/test-protocol.md) | How to test plugins |

## Philosophy

This repository is a **showcase**, not a product.

- Plugins are reference implementations to study; the value is in the patterns and documentation.
- Bug fixes and documentation improvements are welcome.
- Making everything plug-and-play and support SLAs are not goals.

## External resources

- [Claude Code documentation](https://docs.claude.com/en/docs/claude-code)
- [Creating commands](https://docs.claude.com/en/docs/claude-code/commands)
- [Creating agents](https://docs.claude.com/en/docs/claude-code/agents)
- [Creating skills](https://docs.claude.com/en/docs/claude-code/skills)
- [MCP protocol](https://modelcontextprotocol.io/)

## License

This marketplace and its plugins are provided as-is for the Claude Code community.
