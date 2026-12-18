# Skills and agents for Claude Code

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**Start here:** [Where each skill fits](docs/lifecycle.md) says which skill to run at the start, middle and end of a session, and takes four everyday situations through them step by step: a new idea, a bug report, stopping for the day, picking up tomorrow.

## Why

Before coding agents, the practices that keep a codebase sound were held in place by people and by friction. The test came first because the team had agreed it would. A second person read the change because the pull request would not merge until they had. The plan came before the build because the build was going to take a week. Writing code was the slow part, so the checks fit around it.

An agent writes the code in minutes. The checks cost what they always did, but next to the agent they feel slow, so they get skipped, or the agent was never asked to do them and nobody noticed. The engineer's work shifts from writing the change to deciding what to build and verifying what came back, and there are more of those decisions, closer together, than there used to be.

Most mistakes in software are not hard decisions made badly. They are easy checks skipped because the moment to make them had passed. The test that would have failed was never written. The reviewer had watched the code being written and saw what was meant, not what was there. The push happened before anyone asked whether it should. This collection takes the engineering and project-management practices that used to live in people and process and builds them into the agent's own workflow, each one at the point where it is cheapest to skip, so that the careful path is also the path of least resistance. Good decisions should be the default, not an act of discipline.

What that looks like in practice:

- In a `ticket` pass, the build does not start until you have seen the plan and said go, and nothing leaves your machine (no push, no pull request, no comment on the ticket) until you have seen the result and said go again.
- In `debug` and `tdd`, a fix is not a fix until a test has failed for the reported cause and then passed.
- The `reviewer` agent sees the diff with no memory of how it was written, and its verdict shows what it ran.
- `handoff` ends a session with a note whose verified checks are commands, so `pickup` can rerun them tomorrow instead of trusting them.

None of this is new. [Built on](#built-on) says where the ideas came from.

## What this is

Seventeen Claude Code skills and eight agents that take a change from first idea to handoff: planning, building, reviewing, shipping, and picking the work up again in a later session.

The difference is in how the collection is built. Every skill that ships a script ships its tests, about 2,700 across the repository, and the lint refuses a script without a `tests/` directory. Every change is reviewed before merge by a reviewer with no context of the build, and code changes also by a second model family. A fix lands with mutation evidence in its pull request: the guarded line reverted, the test shown failing, then passing again with the fix restored. Each skill works from a plain install with no sibling checkout, and the CI check proves it by installing the whole set into an empty home directory.

## How it fits together

```mermaid
flowchart LR
    subgraph plan["Explore and plan"]
        P["kickoff<br>sharpen<br>shape<br>teach"]
    end
    subgraph build["Build"]
        B["ticket<br>tdd<br>debug<br>builder-core"]
    end
    subgraph review["Review"]
        R["review<br>reviewer"]
    end
    subgraph ship["Ship"]
        S["pr<br>document"]
    end
    subgraph next["Continue"]
        N["handoff<br>pickup<br>topic<br>retro"]
    end
    plan --> build --> review --> ship --> next
    next -.->|next session| plan
```

Four everyday situations, as the skills you run in order:

- **A new idea.** `kickoff`, then `sharpen` on any requirement still vague, then `shape` once the direction is firm, then tickets in your tracker, each worked with `ticket`.
- **A bug report.** `debug`, then `review`, then `pr`. If the bug has a ticket, run `ticket` instead: it delegates the build and keeps the card.
- **Stopping for the day.** Inside a ticket pass, stop at a go and note the pass id: the card holds everything else. On a topic, update the note. Anything else, `/handoff` (`sdlc:handoff`). Then `/retro` (`sdlc:retro`) if the session taught you something about your setup.
- **Picking up tomorrow.** `/pickup` (`sdlc:pickup`) from a handoff note, `/topic <slug>` (`sdlc:topic <slug>`) from a topic, or `ticket` (`sdlc:ticket`) with the key and the pass id you noted yesterday.

**[Where each skill fits](docs/lifecycle.md)** is the full guide. It has each of these as a numbered walkthrough, the session on one diagram (what to run at the start, in the middle and at the end), the project from idea to documented code, and three which-one-when tables: `kickoff`, `sharpen` or `shape`; `handoff`, `topic` or the ticket card; `debug`, `tdd` or `ticket`.

The research agents (`researcher`, `api-contract-tracer`, `dependency-auditor`) serve the first stage, and the three `doc-*` agents serve `document`. `humanizer`, `humanizer-finance` and `memory-gardener` are not tied to a stage. For open-ended reading of a codebase, Claude Code's built-in Explore agent is the right tool, and Plan mode outlines the steps for a change; the agents here are for jobs with a fixed contract, such as a draft pull request that is never merged, or a review that shows what it ran.

## Skills

| Skill | What it does | Standalone? |
| --- | --- | --- |
| `debug` | Finds the cause of a bug by reproducing it, testing a hypothesis and isolating the fault, then fixes it behind a test that fails first and passes after. | Yes |
| `document` | Writes documentation pages for a module, service or app by running the doc researcher, writer and verifier agents, and writes only under the repository's docs folder, or the README when you ask for it, through a guard script. | Needs Python 3 and the `doc-researcher`, `doc-writer` and `doc-verifier` agents. The plugin install includes them; otherwise `./install.sh --agent <name>` for each. |
| `handoff` | Writes one redacted, size-capped resume note so a fresh session can continue the work. | Yes (Python 3) |
| `humanizer` | Revises prose to sound natural, or points out robotic phrasing in a draft. | Yes |
| `humanizer-finance` | Applies the writing review to market and financial analysis while preserving useful technical terms and figures. | Needs `humanizer` |
| `kickoff` | Turns an early project idea into a researched plan through questions and review points. | Yes (Python 3) |
| `memory-gardener` | Reconciles a Claude memory directory. It reports stale, duplicated or oversized notes first, and only applies changes after you review the report. | Yes (Python 3) |
| `pickup` | Resumes from a handoff note, lists its verified commands, reruns only the ones you approve, and demotes any that fail or are not rerun. | Yes (Python 3); reads notes written by `handoff` |
| `pr` | Prepares a pull request for the current branch using the project's conventions. | Needs the GitHub CLI (`gh`) |
| `retro` | Reads a session and proposes changes to its environment, such as hooks, checks and instruction files. Edits to skills or rules are shown as diffs and only applied after you approve them. | Yes (Python 3) |
| `review` | Checks code changes for bugs and security problems. | Yes; Python 3 for the optional structured output |
| `shape` | Tests a proposed design for risks and missing considerations before implementation, and saves the ranked brief as a dated file. | Yes (Python 3 to save the brief; it finds the folder through `sharpen`) |
| `sharpen` | Asks focused questions to clarify requirements and records the answers in a brief. | Yes (Python 3); `config.json` can point it at your own routing documents; with the ledger on, it links the brief to the open topic and records your ratification as an election |
| `tdd` | Applies a test-first loop when you change behavior yourself: a failing test, the smallest passing change, then a refactor, with the red-then-green evidence handed to the reviewer. | Yes |
| `teach` | Explains how a codebase works with a system overview, component tour, and traced example. | Yes; the optional HTML output uses a separate `artifact-design` skill |
| `ticket` | Takes one ticket from intake through a plan, review rounds and an approved outward step to close, stopping for your approval before building and before anything leaves the machine, and keeps a resume card in the repository's ignored scratch. | Needs Python 3 and the `researcher`, `builder-core` and `reviewer` agents; works with a local JSON ticket or an ad-hoc ask it drafts into a ticket, and live tickets come through your tracker's connector; with the ledger on, the resume card is kept as the events of one item in an external ledger CLI that meets the contract in its `SKILL.md`, and a ledger item with a spec can itself be the ticket, as `/ticket <ITEM-ID>` (`sdlc:ticket <ITEM-ID>`; [walkthrough](docs/lifecycle.md#a-bug-report-with-the-ledger-on)) |
| `topic` | Keeps the notes for an ongoing, focused discussion in one file. | Yes (Python 3); `config.json` can set the notes directory or route topics to an external ledger CLI, where each thread is one ledger item and no note file is written; its close then ends with the ledger's resume summary |

## Agents

| Agent | What it does |
| --- | --- |
| `api-contract-tracer` | Follows an API endpoint from its handler to its callers to find mismatched expectations. |
| `builder-core` | Builds one ticket in its own worktree under a floor of safety rules (draft pull request only, never merges) and a turn cap. |
| `dependency-auditor` | Compares dependency versions across projects and flags differences. |
| `doc-researcher` | Gathers code facts and examples for a documentation draft. |
| `doc-verifier` | Checks specific documentation claims against the code. |
| `doc-writer` | Writes a documentation page from a research brief. |
| `researcher` | Answers a focused question about code or an external API with a structured answer, where Explore returns free-form notes. |
| `reviewer` | Reviews a change with no prior context, checks that its tests would fail without it, and backs its verdict with what it ran. Raise its effort per spawn for an adversarial review. |

## Install

You need Claude Code, `git` and `bash`; Python 3 and `gh` only where the tables above say so. Without the ledger, the two commands below are the whole install. With it, two routes: the plugin route (default tier) skips the setup step; the terminal route keeps the four steps below in order, of which step 4 is the two commands.

**Using the ledger.** Two routes.

**Default tier (plugin, no pin).** With the ledger's plugin (`ledger-hooks`) installed and its options set (`ledger_db`, `ledger_operator`, `ledger_harness`), a Claude Code session puts that plugin's `ledger` on PATH and exports `LEDGER_DB`, `LEDGER_OPERATOR` and `LEDGER_HARNESS` for the session's commands. The four ledger-using skills (`topic`, `sharpen`, `shape` and `ticket`) then find `ledger` on PATH and `LEDGER_DB` in the environment with no `ledger_cli` pin. Skip the setup step on this route: `setup` refuses a ledger that lives inside Claude Code's plugin cache (`ledger_cli_setup_plugin_command`), because a pinned versioned cache path turns into `ledger_cli_moved` at the next plugin update. The skills still follow the existing PATH rule: `LEDGER_DB` must name an existing file, so until that file exists they stay off (`not configured`). The ledger plugin does not create the database when a session begins, but its prompt capture (the `UserPromptSubmit` hook) does: the first submitted prompt that capture does not skip creates the file `LEDGER_DB` names (capture skips prompts the harness injects, prompts from folders you opted out, and every prompt when `capture_prompts` is false in the ledger's `config.json`). Until that prompt, or a ledger CLI write (terminal route step 2 below), a person sees `not configured`; the skills will not make a write while the file is absent. pipx and the setup pin stay for the terminal route below.

**Terminal route.** Do these four steps in this order; each needs the one before it. The first three are the ledger's: follow its README for their commands rather than copying them from here.

1. Install the ledger CLI at a release tag, following Install in the README of the `ledger` repository, which is under the same GitHub account as this one. Its start-here page, `docs/start-here.md` in that repository, walks steps 1 to 3 in this same order, from nothing.
2. Set the environment in the shell you run `ledger` from, and in the `env` block of Claude Code's settings. In the shell:

   ```sh
   export LEDGER_DB=/absolute/path/to/home/.local/share/ledger/<system>.db
   export LEDGER_OPERATOR="<your name>"
   export LEDGER_HARNESS=cli
   ```

   In `~/.claude/settings.json`, add these keys inside the `env` object (create `env` only if there is none) and keep every key that is already there; nothing else in that file changes:

   ```json
   "LEDGER_DB": "/absolute/path/to/home/.local/share/ledger/<system>.db",
   "LEDGER_OPERATOR": "<your name>",
   "LEDGER_HARNESS": "claude-code"
   ```

   When `~/.claude/settings.json` does not exist yet, create it (and the `~/.claude` folder if it is missing) as this whole file:

   ```json
   {
     "env": {
       "LEDGER_DB": "/absolute/path/to/home/.local/share/ledger/<system>.db",
       "LEDGER_OPERATOR": "<your name>",
       "LEDGER_HARNESS": "claude-code"
     }
   }
   ```

   `LEDGER_DB` names the database file, conventionally under `~/.local/share/ledger/` with one file per system; write it as an absolute path in the settings file, because `~` is not expanded there. `LEDGER_OPERATOR` is the human the writes are attributed to; set it yourself. `LEDGER_HARNESS` says where a write came from, and it has one convention: the shell profile exports `cli`, because there you typed the command yourself, and Claude Code's settings `env` block carries `claude-code`. The settings value wins over a `cli` the session inherits from the shell, so a session started from that shell still records `claude-code` (checked with Claude Code 2.1.328: a session launched from a shell that exported `cli`, with `claude-code` in the settings `env` block, saw `claude-code`). Nothing needs clearing from the shell before you start Claude Code. The ledger's own plugin is also being changed so that its hook at the start of a session replaces an inherited `cli` with `claude-code`; the settings value does not depend on that change.

   Then make the ledger's first write, step 6 of its start-here page. There is no separate init step: that write creates the database (with the ledger's plugin installed, the first submitted prompt that its capture does not skip creates it too). Do it now, before any check below, because the `PATH` rule waits for that file and until it exists the ledger stays off unless `ledger_cli` names the command.
3. Install the ledger's own plugin, `ledger-hooks` (ledger v0.2.0 or later), following the Claude Code plugin section of its README. It prints the ledger's brief at the start of each session and records your submitted prompts and question-picker answers; this plugin does neither. It runs the first `ledger` on the `PATH` Claude Code runs hooks with and takes no `ledger_cli` setting. An earlier release of this plugin (0.12.0) printed the brief itself; with that release installed beside the ledger's plugin the brief may print twice, so update this plugin.
4. Install this plugin (the two commands below), then pin the ledger command with the setup step, `python3 <skills>/_lib/ledger_cli.py setup`, where `<skills>` is the `skills` folder of the plugin's install. For a plugin install, the first line below prints that folder and the second runs the setup step with it:

   ```sh
   SKILLS=$(python3 -c 'import json, os; p = os.path.expanduser("~/.claude/plugins/installed_plugins.json"); e = json.load(open(p))["plugins"]["sdlc@skills"]; u = [x for x in e if x.get("scope") == "user"]; print((u or e)[-1]["installPath"] + "/skills")')
   python3 "$SKILLS/_lib/ledger_cli.py" setup
   ```

   The first line reads the `installPath` recorded for `sdlc@skills` in `~/.claude/plugins/installed_plugins.json` and appends `/skills`, so it never guesses a version folder; that folder is `~/.claude/plugins/cache/skills/sdlc/<version>/skills`, where `<version>` is the plugin's version. The file can record more than one install of `sdlc@skills`; the command takes the last one whose `scope` is `user`, and the last one listed if none has that scope. If it ends in a `KeyError` for `sdlc@skills`, the plugin is not installed that way: use the folder below. For an `install.sh` copy it is `~/.claude/skills`, and from a clone it is the clone's `skills` folder. The step finds `ledger` once on your `PATH` (run it from a shell whose `PATH` you trust, because it runs that `ledger` once for the compatibility check), checks that it passes, and writes its absolute path as `ledger_cli` in `~/.claude/skill-config/topic.json`, keeping every other key. By default it never changes a setting that is in force: an existing `ledger_cli` (a path that still runs, a bare name, `none`) is refused as `ledger_cli_setup_exists` and the file is left as it was. The one exception is a pinned path that no longer exists, which is exactly the case where a skill told you to rerun setup. To move a machine to a new install of the ledger while the old pinned path still runs, run the step with `--replace` (`python3 "$SKILLS/_lib/ledger_cli.py" setup --replace`). It finds and checks the new `ledger` first, then replaces an existing `ledger_cli` that is an absolute path, prints the old and the new path, and keeps every other key. A `ledger_cli` of `none` or a bare command name is a deliberate setting: `--replace` refuses it as `ledger_cli_setup_replace_not_path` and the file is left as it was. It also refuses, with the file unchanged, a new `ledger` that is inside Claude Code's plugin cache, one that fails the check, or none on your `PATH`. This step is optional: the four skills would also find a `ledger` on your `PATH` once the `LEDGER_DB` of step 2 names a database, but the pinned path keeps them from running whichever `ledger` comes first on `PATH`. Until you run it, the manual form is the same pin: set `ledger_cli` to the output of `command -v ledger`.

Add this repository's GitHub marketplace pinned to a release tag, then install the `sdlc` plugin, which carries every skill and agent:

```sh
claude plugin marketplace add https://github.com/smithadifd/skills.git#vX.Y.Z
claude plugin install sdlc@skills
```

`vX.Y.Z` stands for a release tag from the [tags](https://github.com/smithadifd/skills/tags) page. A tag's number is not the plugin's version: tag v1.3.0 installs `sdlc` 0.13.0, so `claude plugin list` shows 0.13.0 after installing it, and v1.2.0 installs 0.12.0. The changelog's headings are plugin versions, so the entry that says what a tag carries is the one for that tag's plugin version; [CHANGELOG.md](CHANGELOG.md) opens with a table of every tag and its plugin version. Tags before v1.2.0 predate the changelog and have no entry. The `#vX.Y.Z` suffix pins the marketplace to that tag, so the plugin is not served from a branch that keeps moving; without the suffix Claude Code follows the default branch. For the ledger's setup step, take a tag whose entry lists that step. To try a local clone instead, run `claude plugin marketplace add ./` from the clone: a bare `.` is refused as `Invalid marketplace source format`, because a local path has to start with `./` or `../`, or be absolute. To move to another tag, newer or older, on a machine that already has the marketplace, run `claude plugin marketplace remove skills` (it uninstalls the plugins installed from that marketplace), add the marketplace again at that tag, and install again; a rollback is these same steps with the older tag. The setup step's `ledger_cli` pin names the ledger command, not this plugin's folder, so it stays in force across the move. The remove is only for an existing install: on a machine that never added the marketplace it exits 1 with `Marketplace 'skills' not found`, and there you go straight to the add and the install above.

This command prints the newest release tag of this repository; its output is the tag to put after `#`:

```sh
git ls-remote --tags --refs --sort=-v:refname https://github.com/smithadifd/skills.git 'v*' | sed -n '1s|.*refs/tags/||p'
```

A plugin install prefixes every command with the plugin's name and a colon. Where this README writes `/review`, a plugin install also answers to `sdlc:review` typed after the slash, and the same goes for every other skill. The examples below give the bare form first and the plugin form in parentheses, with the slash left for you to type. An `install.sh` install has only the bare names.

The alternative is `install.sh`, which copies skills into `~/.claude/skills/` and agents into `~/.claude/agents/` with no marketplace involved. Use one route, not both. It also installs `_lib` beside the skills: a small shared folder (it is not a skill) that finds the optional ledger CLI.

**The ledger setting.** One rule, in `skills/_lib/ledger_cli.py`, decides whether the ledger is on for `topic`, `sharpen`, `shape` and `ticket`. An explicit setting wins: `ledger_cli` in the `topic` skill's config (`~/.claude/skill-config/topic.json` over the shipped file), and for `ticket` also `TICKET_LEDGER_CLI`, which comes first. `none` turns the ledger off. With no setting, `topic`, `sharpen`, `shape` and `ticket` turn the ledger on when you invoke them, a `ledger` on your `PATH` passes the compatibility check (`ledger append-many --help` names `--expect-revision`), and `LEDGER_DB` names an existing database file. Such a skill runs the first `ledger` on your `PATH`, as `ticket` has since 0.12.0, so a writable folder put on `PATH` ahead of the real install could plant one. The setup step (step 4 of "Using the ledger", above) ends that lookup by writing the real CLI's absolute path as `ledger_cli`; setting `ledger_cli` by hand to an absolute path, or to `none`, does the same. While any setting names a CLI, no skill reads `PATH` for `ledger`. A pinned path that is later moved or removed is refused by name, in one line that starts with `ledger_cli_moved:` and gives the setup command to rerun; nothing falls back to `PATH`. To move to a new install of the ledger while the old pin still runs, rerun the setup step with `--replace`. Anything else leaves it off, and every skill behaves as it always did. Each skill's first ledger line names the rule that chose: `explicit setting`, `off by setting`, `ledger on PATH with LEDGER_DB` or `not configured`. This plugin declares no hooks: the ledger's brief at the start of a session, and the capture of your submitted prompts and question-picker answers, come from the ledger's own plugin (step 3 above). The release notes for each version are in [CHANGELOG.md](CHANGELOG.md).

The question pickers (the capture of your question-picker answers) and the ledger's pane need an interactive Claude Code session; neither works under `claude -p`. The `/plugin` commands do not run there either, so install plugins from your shell with `claude plugin`.

[Where each skill fits](docs/lifecycle.md#the-same-four-situations-with-the-ledger-on) takes the four everyday situations through the skills with the ledger on.

Already installed? Follow the 0.12.0 [Upgrading](CHANGELOG.md#upgrading) steps in the changelog.

```sh
./install.sh pr                  # one skill        (--all for every skill)
./install.sh --agent reviewer    # one agent        (--all-agents for every agent)
./install.sh --uninstall pr      # also --uninstall --all, --agent <name>, --all-agents
```

To update an `install.sh` install, pull the clone and rerun the install command; the installer replaces the installed copy.

**Uninstall the plugin route.** In your shell:

```sh
claude plugin uninstall sdlc@skills
claude plugin marketplace remove skills
```

Removing the marketplace also uninstalls every plugin installed from it, so the second command alone is enough. Neither command removes the environment keys you added or this plugin's configuration file, so then:

- **The environment keys.** If you added `LEDGER_DB`, `LEDGER_OPERATOR` and `LEDGER_HARNESS` to the `env` block of `~/.claude/settings.json` for this and nothing else you run reads them (the ledger's plugin does), delete those keys and keep every other key. Remove their `export` lines from your shell profile too.
- **The skill configuration file.** `~/.claude/skill-config/topic.json` holds the `ledger_cli` pin that the setup step wrote, and any other keys you set. Delete the `ledger_cli` key, or the whole file when nothing else is in it. Setup may also have left `topic.json.lock`, `topic.json.setup-backup` and `topic.json.setup-previous.<timestamp>-<pid>` beside it; remove those once no editor has them open.
- **What Claude Code's plugin cache keeps.** The cache belongs to Claude Code, not to this plugin. An uninstall marks the plugin's version folder under `~/.claude/plugins/cache/skills/sdlc/` with an `.orphaned_at` marker, and a background cleanup removes the folder 14 days later. That cleanup runs only while at least one plugin is installed, so after you uninstall your last plugin the folder stays until you install another. Claude Code removes the plugin's data folder under `~/.claude/plugins/data/` on uninstall unless you pass `--keep-data`; this plugin writes nothing there.

The ledger CLI, your database and `ledger-hooks` are the ledger's: its README says how to remove them, and uninstalling this plugin never deletes the database.

## Writing and checking a skill

If you write your own skill, this is the path:

- Draft and tune it with the `skill-creator` plugin.
- Run `/skill-doctor` to see what a skill costs in context and which installed skills go unused.
- Run `/doctor prompt-audit` to find instructions that conflict with each other.
- Run `claude plugin validate .` to check the plugin's structure.
- Run `claude plugin eval` to check how the skill behaves.
- Run `ci/lint-skills.sh` to check this repository's own contract: a trigger and a NOT-for case in each description, size limits, a `tests/` directory for every skill that ships a script, a README row for every skill and agent, and no hard-coded install paths.
- Run `python3 -m pytest skills/<name>/tests -q` for a skill's tests.
- Run `ci/check.sh` for the whole repository: it installs everything into a throwaway home, checks the installed files for outside references, runs the lint and the lint's own fixtures, and ends with a stand-alone check of the ledger hooks against a pinned ledger release. It needs:
  - `LEDGER_E2E_URL`, set to the clone URL of the ledger repository. The last step clones the ledger's `v0.2.0` tag from it and compares the clone with a pinned commit, so any URL that yields that commit works. With it unset, `ci/check.sh` stops at that step with `ledger-e2e step setup: LEDGER_E2E_URL is unset; set it to the ledger repository's clone URL`, after the earlier checks have run. CI sets it from the repository owner.
  - Network access to that URL, for the one clone, and `git`.
  - PyYAML for the `python3` on your `PATH` (`python3 -m pip install PyYAML`; CI installs 6.0.3). The lint and the installed-file check read frontmatter with it, and stop with `PyYAML cannot be imported` when it is missing.
  - A `python3` on your `PATH` that is 3.11 or newer. The ledger step checks it and refuses an older one with `the pinned ledger needs Python 3.11 or newer`. The lint and the frontmatter parser check no version of their own.
  - Optionally, `NO_PERSON_DENY`, a grep extended regular expression of private words to scan the installed files for. Unset, that scan is skipped with a notice, except that the lint refuses an unset or empty value when `CI` or `GITHUB_ACTIONS` is `true`.

## Built on

Little here is new. Each line names what this repository took from the source; some skill files carry their own prior-art sections with more detail.

- [pstack](https://github.com/cursor/plugins/tree/main/pstack), by Lauren Tan: the shape of this collection. Small, situational skills that each work on their own and install together as one plugin, so you can adopt one without the rest. In `retro`, the three parallel reviewers with a synthesizer come from `reflect`, and the rule that a repeated mistake becomes a check before it becomes a rule comes from `correct`.
- [Matt Pocock's skills](https://github.com/mattpocock/skills): with pstack, the model for a repository of standalone skills, each one a file you can read in a few minutes and use alone. `sharpen` adapts the relentless one-question interview of `grill-me` and `grilling`, and records what it kept and changed; `retro` takes the idea of a retrospective on the agent's environment, sorted by severity, from his `retro`.
- [Kent Beck, Canon TDD](https://newsletter.kentbeck.com/p/canon-tdd): the red, green, refactor loop in `tdd`, and the rule that a test must fail before the change in `debug` and `builder-core`.
- [Gary Klein, "Performing a Project Premortem"](https://hbr.org/2007/09/performing-a-project-premortem) (Harvard Business Review, 2007): the failure-modes lens in `shape`, which assumes the plan has already failed and asks why.
- [Mutation testing](https://en.wikipedia.org/wiki/Mutation_testing) (DeMillo, Lipton and Sayward, 1978): the `reviewer` agent's step of breaking the guarded line to see a test fail, done by hand rather than with a tool.
- [Anthropic's Agent Skills format](https://code.claude.com/docs/en/skills): the `SKILL.md` file with frontmatter that every skill here is written in.
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), maintained by WikiProject AI Cleanup: the pattern catalog in `humanizer`. The way that catalog is organised was inspired by [blader/humanizer](https://github.com/blader/humanizer), which built on the same page first.
- `kickoff` has its own prior-art table, crediting Harper Reed, Simon Willison, `interview-me`, `spec-kit` and `launch-your-agent` for the interview-then-spec shape.

## Contributing and support

To report a problem or ask a question, open an issue on the repository's GitHub issue tracker. Say which skill or agent it concerns, what you ran, what you expected and what happened.

To propose a change, open a pull request from a branch. Keep it to one change, and add or update a test that fails without it. Before you ask for review, `ci/check.sh` (with the setup listed under "Writing and checking a skill"), `ci/lint-skills.sh` and every skill's test suite (`python3 -m pytest skills/<name>/tests -q`) must pass.

## License

MIT. See [LICENSE](LICENSE).
