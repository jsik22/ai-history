# ai-history

English · [한국어](README.ko.md)

**A verbatim journal of your Claude Code and Codex conversations, kept as plain Markdown on your own machine.**

Every prompt you send and the final answer to it are appended, word for word, to one file per day. A small command, `aih`, searches those files and prints whole conversation blocks. Both tools write the same format, so one search covers both.

- **Verbatim.** No summaries and no embeddings. What you read is what was said.
- **Plain files.** Open them in any editor, `grep` them, or point a notes app at the folder.
- **Local only.** No database, no server, no LLM calls, no network access.
- **Nothing to install besides Python.** Python 3.9 or later, standard library only. Tested on macOS and Windows.

```text
===== 2026-10-04 12:30:45 | codex | ~/projects/demo | s:12345678 =====
> How should the retry queue handle a lock timeout?
Keep the event on disk and let the next hook process it. Nothing is
dropped, and the order is preserved because the queue is sorted by time.

```

## Why keep the raw text

Agents forget when a session ends or the context is cleared. Memory tools answer that with summaries, which are short but lossy, and you cannot check a summary against what was actually said.

ai-history keeps the source instead. You can read it yourself, and you can hand it to the agent:

```text
Check our earlier conversation with aih and pick up where we left off.
```

The agent runs `aih`, reads the same words you would, and continues from there.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/flow-dark.svg">
  <img src="docs/flow-light.svg" alt="Claude Code and Codex hooks send each prompt and final answer to an event queue. A shared writer appends every turn once to daily Markdown files, which the aih command searches. Earlier sessions are imported from the original JSONL transcripts by the backfill scripts." width="100%">
</picture>

Each collector knows its own tool's event format and decides what counts as a conversation. It saves the incoming event to disk before doing anything else, so a slow or interrupted hook loses nothing. The shared writer then handles what both tools have in common: writing at the same time, never writing a turn twice, and recovering from a crash. Live turns and imported ones end up in the same format.

<table>
<tr><th nowrap>Part</th><th>File</th><th>What it does&#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; </th></tr>
<tr><td nowrap>Claude collector</td><td><a href="bin/ai-history-claude">bin/ai-history-claude</a></td><td>Takes prompt, stop, and session-end events. Skips SDK runs.</td></tr>
<tr><td nowrap>Codex collector</td><td><a href="bin/ai-history-codex">bin/ai-history-codex</a></td><td>Takes prompt, stop, interrupt, and session-end events. Checks where the session came from. Also holds the Codex backfill engine.</td></tr>
<tr><td nowrap>Shared writer</td><td><a href="bin/ai_history_common.py">bin/ai_history_common.py</a></td><td>Record format, shared lock, per-turn identity, and transaction recovery.</td></tr>
<tr><td nowrap>Search command</td><td><a href="bin/aih">bin/aih</a></td><td>Finds conversation blocks by keyword, project, date, and tool.</td></tr>
<tr><td nowrap>Claude backfill</td><td><a href="scripts/backfill_claude.py">scripts/backfill_claude.py</a></td><td>Imports past turns from the original JSONL, matching each user entry to its final answer.</td></tr>
<tr><td nowrap>Codex backfill</td><td><a href="scripts/backfill_codex.py">scripts/backfill_codex.py</a></td><td>Runs the backfill engine inside the Codex collector.</td></tr>
</table>

[examples/](examples/) has hook settings with no personal configuration in them. [tests/](tests/) has regression tests that run on synthetic data in temporary directories.

## Install

The quickest way is to clone the repository and let your agent do it. It can see your real settings files, keep the hooks you already have, and use the right absolute paths for your system.

```text
Install ai-history following this repository's README and connect the
Claude Code and Codex hooks. Keep my existing settings.
```

To install by hand, run this from the repository root. Back up any earlier copy first.

```sh
mkdir -p "$HOME/.local/bin"
cp bin/aih bin/ai-history-claude bin/ai-history-codex bin/ai_history_common.py "$HOME/.local/bin/"
chmod 700 "$HOME/.local/bin/aih" "$HOME/.local/bin/ai-history-claude" "$HOME/.local/bin/ai-history-codex"
chmod 600 "$HOME/.local/bin/ai_history_common.py"
```

Add `~/.local/bin` to your PATH and check that `python3 --version` reports 3.9 or later. Hook processes must be able to find Python too. If they cannot, put the absolute path of `python3` in the hook command.

### Windows

In PowerShell, from the repository root:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The script copies the files to `%USERPROFILE%\.local\bin`, adds that folder to your user PATH, and prints the commands to put in your hook settings. `python --version` must report 3.9 or later. `aih` runs through the bundled `aih.cmd`, so it works in a new PowerShell or cmd window.

For the hooks, take the [Claude example](examples/claude-hooks.windows.json) or the [Codex example](examples/codex-hooks.windows.toml) and replace `<사용자>` with your Windows user name. The paths are absolute and use `/`, which works from cmd, PowerShell, and Git Bash alike.

Windows has no POSIX file modes, so the records are protected by the access rules of your user profile folder instead. Working directories are recorded with their original separators, as in `~\projects\demo`. `aih` replaces characters the console code page cannot show with `?`. Set `PYTHONUTF8=1` to get the original text.

### Claude Code

Merge the three events from the [example settings](examples/claude-hooks.json) into the `hooks` section of `~/.claude/settings.json`. Do not overwrite the file.

### Codex

Merge the [example settings](examples/codex-hooks.toml) into `~/.codex/config.toml`. Keep your existing `notify`, other hooks, and `[hooks.state]`. If an event is already there, add a handler to it and avoid registering the same one twice.

In a new Codex session, review the command and its source with `/hooks` and mark it trusted. Do not use flags that bypass trust. Sessions that are already open may not reload the settings. See the [official hooks documentation](https://learn.chatgpt.com/docs/hooks).

After that, just work as usual. Codex sessions are recorded only when they come from the interactive terminal or the VS Code extension. Claude runs started through the SDK are skipped.

## Search

```sh
aih                          # everything from today
aih "retry queue" timeout    # blocks that contain every argument
aih -t codex -l              # Codex only, headers and first prompt line
aih -p demo -d 2026-10       # one project, one month
aih -n 5 -t claude           # the last five Claude blocks
aih s:12345678               # one session, by the ID in the header
```

Matching ignores case. `-p` matches part of the working directory, and `-d` is a date prefix such as `2026-10` or `2026-10-04`.

Imported records may not be in time order across tools within a file, and `-n` takes the last blocks in file order without re-sorting them.

The help text of `aih` and the markers below are currently written in Korean.

## Storage format

Records go to `~/.ai_history/YYYY-MM/YYYY-MM-DD.md`. The date is the **local time** the prompt was sent. Each block is a header line, the prompt with `> ` before every line, then the final answer exactly as it was given.

When there is no ordinary answer to store, a fixed marker is written in its place:

<table>
<tr><th nowrap>Marker</th><th>Meaning&#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; </th></tr>
<tr><td nowrap>(이어서)</td><td>Shown as the prompt. The assistant finished again with no new prompt, so this block continues the one before.</td></tr>
<tr><td nowrap>(이 턴의 답변 기록 없음)</td><td>No answer arrived for this prompt before the next one. If you sent a message while the assistant was still working, its answer is in the next block of the same session.</td></tr>
<tr><td nowrap>(텍스트 답변 없음)</td><td>The turn ended without a text answer.</td></tr>
<tr><td nowrap>(답변 필드 없음 …)</td><td>The hook event did not carry the answer field.</td></tr>
</table>

Next to the Markdown files, `.pending/` holds incoming events and prompts still waiting for their answer, and `.claude-state/` and `.codex-state/` hold per-turn markers and the recovery transaction. `.lockfile` is the shared write lock and `.errors` is the collectors' error log. Directories are created with mode 700 and data files with 600.

## Import earlier sessions

Both scripts only report what they would do unless you add `--apply`.

```sh
python3 scripts/backfill_codex.py
python3 scripts/backfill_codex.py --apply

python3 scripts/backfill_claude.py
python3 scripts/backfill_claude.py --apply
# an output path and a local cutoff time can be given too
python3 scripts/backfill_claude.py /path/to/archive "2026-10-04 00:00:00"
```

A turn that is still in progress is left alone until it finishes. If an existing record cannot be matched to exactly one user entry in the Claude transcript, the import refuses to apply. Deleting the per-turn marker files can make a later run write duplicates.

## Checks and recovery

```sh
python3 -m unittest discover -s tests -v
ai-history-codex --drain
```

The tests run against the code in the repository and never touch real conversations. They cover normal recording, crash recovery, byte-exact text, concurrent writers, and repeated imports, on Python 3.9 and 3.14 for macOS and Windows. On Windows, set `$env:PYTHONUTF8 = '1'` before running them. The collectors and `aih` do not need it.

If a hook cannot finish, its event stays in the queue and the next hook processes it. For Codex, `--drain` does that on demand and exits with code 1 if anything is left. The Codex hook gives itself 2.5 seconds per run.

Every time `aih` runs, it warns on stderr about events that have waited in the queue for more than ten minutes and about hook errors from the last 24 hours, so a collector that has stopped working does not go unnoticed.

Events from Codex sessions that never produce a transcript, such as internal automatic sessions, are moved to `.pending/codex-dropped/` after 24 hours. A recovery transaction that does not match the bytes already in the file is kept for inspection, and the file is not overwritten.

<table>
<tr><th nowrap>Area</th><th>How&#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; </th></tr>
<tr><td nowrap>Language</td><td>Python 3.9 or later, standard library only.</td></tr>
<tr><td nowrap>Integration</td><td>Command hooks that receive one JSON event on stdin.</td></tr>
<tr><td nowrap>Storage</td><td>Daily Markdown for conversations. JSON files for the event queue, in-progress prompts, and per-turn markers.</td></tr>
<tr><td nowrap>Concurrent writes</td><td>Both collectors take a kernel lock on one <code>.lockfile</code> (<code>fcntl.flock</code> on macOS, <code>msvcrt.locking</code> on Windows). The OS releases it however the holder dies.</td></tr>
<tr><td nowrap>Crash safety</td><td>A transaction file, <code>fsync</code>, and <code>os.replace</code>. An append that was cut short is finished on the next run.</td></tr>
<tr><td nowrap>No duplicates</td><td>A SHA-256 key over the session and turn IDs. Claude turns are tied to the user entry UUID in the transcript when it can be confirmed.</td></tr>
<tr><td nowrap>Search</td><td>A regular expression finds block boundaries; filters are plain substring matches.</td></tr>
<tr><td nowrap>Tests</td><td><code>unittest</code> with temporary directories, subprocesses, and concurrent writers. GitHub Actions runs them on macOS and Windows.</td></tr>
</table>

<table>
<tr><th nowrap>Variable</th><th>Purpose&#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; &#12288; </th></tr>
<tr><td nowrap>AI_HISTORY_DIR</td><td>Where records are stored and searched. Tests point it at a temporary path.</td></tr>
<tr><td nowrap>AI_HISTORY_CODEX_SESSIONS</td><td>Where the original Codex JSONL lives.</td></tr>
<tr><td nowrap>AI_HISTORY_CLAUDE_PROJECTS</td><td>Where the Claude backfill reads original transcripts from.</td></tr>
</table>

## Privacy

Everything stays under `~/.ai_history` on your machine. The collectors and `aih` make no network connections.

The records are the raw text of your conversations, so anything you pasted into a prompt is in them, including keys and tokens. Do not put the folder in a synced or shared location, and do not upload it. To remove records, delete the files.

This repository contains code, tests, and example settings only. It holds no conversations, state files, personal settings, or credentials.

## License

[MIT](LICENSE). You may use, modify, redistribute, and sell it as long as the copyright and license notice are kept. The software comes with no warranty.
