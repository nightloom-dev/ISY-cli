# isy

> **ISY is closed.** The hosted service shut down in December 2026 and this
> repository is archived. The server, the web app and the detectors are open
> source in [ISY-app](https://github.com/nightloom-dev/ISY-app). To take the
> hooks off your machine, run `npx @nightloom/isy logout`.

Command-line client for [ISY](https://github.com/nightloom-dev/ISY-app). It reads the transcript of a
coding session — Claude Code, Codex CLI, Kimi CLI or Kimi Code — and uploads it, so the
review on your pull request can be about how the work was done and not only
about the diff that came out of it: a fix that was never run, an assumption
nobody checked, a file edited from stale context.

Nothing is posted anywhere until a pull request exists. Sessions are matched to
one by commit SHA, and the result is a single comment on that pull request.

## Install

```sh
npx @nightloom/isy init
```

`isy init` opens the browser, takes a key from it and writes it to
`~/.isy/config.json`. It also installs the session hooks for every agent CLI it
finds on the machine, and the git hooks of the repository you ran it in.

The hooks are written as `npx @nightloom/isy …`, and with nothing installed
globally every `isy …` here runs as `npx @nightloom/isy …`, which picks up new
releases on its own. `npm install -g @nightloom/isy` puts `isy` on your PATH,
but npx then runs that copy, hooks included, until you update it with
`npm install -g @nightloom/isy@latest`.

Two steps are left before a first analysis:

1. Install the [GitHub App](https://github.com/apps/iseeyaai) on the repository.
   It is what tells the server a pull request exists: without it sessions upload,
   no comment ever appears, and nothing on your machine can tell you why.
2. Work with your agent as usual, commit, push and open a pull request. The hooks
   send the session, and the analysis arrives as one comment on the pull request.

From there on nothing has to be run by hand.

## What's new in 1.0.8

- `isy upload --since <date>` sends each old session under the branch it was
  made on, with that branch's commits, wherever you run it from. Before, every
  session went under the branch checked out at that moment and could land on
  the wrong pull request. Run it once more after updating: sessions filed that
  way move to their own pull request. A session whose branch is not known is
  left out and counted.
- A git hook that git will not run is no longer reported as installed: one
  without its execute bit, or a shell hook saved with CRLF line endings.
  `isy status`, `isy check` and `isy health` say so, and the next session or
  `isy init` repairs it.
- A session that was stopped before its first edit ran is no longer counted
  among the sessions analysed on a pull request.
- The update notice no longer tells a copy run through npx to install isy
  globally.

Earlier versions: [releases](https://github.com/nightloom-dev/ISY-cli/releases).

## Commands

| Command | What it does |
| --- | --- |
| `isy init` | Pair with the server, install hooks |
| `isy status` | Account, plan, what is installed on this machine |
| `isy check` | Hook health, parked alerts, pending uploads |
| `isy upload` | Upload the current session |
| `isy sweep` | Upload every session that grew since last time |
| `isy upload --since 2026-10-01` | Upload this repository's sessions active since a date, such as the ones from before ISY was installed; an open pull request on their branch gets analysed, and a session whose branch is not known here is left out |
| `isy notes` | Print this branch's findings as prompts for a coding agent |
| `isy analyze <dir>` | Run the local detectors over transcripts, upload nothing |
| `isy settings` | Read or write the analysis settings on your account |
| `isy health --scan` | Where this machine keeps agent sessions |
| `isy --version` | The installed version |
| `isy logout` | Forget the key on this machine and take the hooks out; revoke the key itself at iseeyaai.com/settings/api_keys |

`isy analyze` is the whole first stage of the pipeline and it runs offline —
the fastest way to see what this thing looks at before giving it anything.

## What leaves the machine

The transcript of the session: prompts, tool calls, results, timings. Before it
is sent, the client rewrites it:

- **Secrets are redacted** — tokens, API keys, connection strings, private keys
  and anything matching the patterns you add in `extraRedactPatterns`.
- **Absolute paths are rewritten, not blanked** — a file under the repository
  becomes `src/a.ts`, anything else under your home becomes `~/…`. Your account
  name does not travel with the transcript.

The server redacts again on the way in, and every prompt it builds reads from
the redacted copy. See the [privacy policy](https://iseeyaai.com/privacy) for
what is stored and for how long.

## Repository configuration

A repository can narrow the analysis with `.isy.yml` on the pull request's
branch — turn categories off, ignore paths, raise thresholds. Per-account
settings (`isy settings`) narrow it further, never the other way around.

## Requirements

Node.js 20 or newer. Git. An account at [iseeyaai.com](https://iseeyaai.com)
and the [GitHub App](https://github.com/apps/iseeyaai) installed on the
repositories you want reviewed.

## License

MIT
