<h1 align="center">scholia</h1>

<p align="center">
  <strong>A commonplace book for the agent era: capture what you read into plain Markdown, then search it, check it, and ask it with citations.</strong>
</p>

<p align="center">Python 3.11 standard library. macOS, Linux. No server, no daemon, no account, no telemetry. Markdown is the source of truth.</p>

<p align="center">
  <a href="LICENSE"><img alt="license: MIT" src="https://img.shields.io/badge/license-MIT-0891b2?style=flat-square"></a>
  <img alt="dependencies: stdlib" src="https://img.shields.io/badge/dependencies-stdlib-0891b2?style=flat-square">
  <img alt="server: none" src="https://img.shields.io/badge/server-none-0891b2?style=flat-square">
  <img alt="account: none" src="https://img.shields.io/badge/account-none-0891b2?style=flat-square">
</p>

![A /capture-nt run that files a link as a source note and commits it, and an /ask-nt answer that cites the note it used](marketing/social.png)

Three skills do the work:

| Skill | What it does |
|---|---|
| `/capture-nt <url \| file>` | **Add.** Checks the vault first, writes a source note, saves the text, links it into a topic, commits. |
| `/ask-nt <question>` | **Query.** Answers only from your vault, in at most four search rounds, and cites every note it used. A question the vault cannot answer goes to `gaps.md` (`scholia gap`). |
| `/panel-nt <question>` | **Second opinions.** Puts one question to several different models, keeps their answers apart, ranks what comes back by how many proposed the same thing. |

## Install

| What | Command |
|---|---|
| The CLI | `git clone https://github.com/NakliTechie/scholia ~/Code/scholia && ln -s ~/Code/scholia/bin/scholia ~/Code/scholia/bin/scholia-eval ~/.local/bin/` |
| The agent skills (Claude Code) | `cp -r ~/Code/scholia/skills/* ~/.claude/skills/` |
| A new vault | `cp -R ~/Code/scholia/template ~/Code/knowledge && cd ~/Code/knowledge && git init` |

Run it anywhere inside the vault, or point at one with `--vault DIR` or `SCHOLIA_VAULT`. Each command first checks, by file size and modification time, whether any note changed. It rebuilds the index from your Markdown in well under a second only when one did, so it is never stale; `scholia build` always rebuilds. Check the install and the vault:

```bash
scholia stats
```

No config file, no background process. The skills expect the vault at `~/Code/knowledge` unless `SCHOLIA_VAULT` says otherwise. No vault yet? `sh tests/smoke.sh` builds a throwaway one and exercises every command.

## Why

You read something worth keeping, file it somewhere, and three months later you cannot find it. Or you find it, but you cannot tell whether a line in your notes is what the author said or what you concluded. Or the link is dead.

scholia keeps the old commonplace-book discipline and adds an index an agent can drive. A **source note** records what someone else said, with their numbers and quotes. A **note** records what you concluded, citing the exact claim it rests on (`[[source#^claim-id]]`). Topic maps are kept by hand. `/capture-nt` checks the vault before it fetches, writes the source note, and saves the extracted text so a dead link loses nothing. `/ask-nt` answers only from the vault, in at most four search rounds, and cites every note it used.

**Use something else if** you want an agent memory that runs itself: [gbrain](https://github.com/garrytan/gbrain) runs a daemon, keeps a database as its source of truth, and serves it over MCP. For a graph view and editing, [Obsidian](https://obsidian.md) opens a scholia vault as-is.

## Cite the claim, not the file

End a load-bearing bullet in a source note with a block ID: `- MIT is the most common licence. ^mit-most-common`. Cite it from a note as `[[2026-01-01-example-paper#^mit-most-common]]`. It is plain Obsidian syntax and `rg` finds it. `scholia doctor` lists every anchor that does not resolve, `scholia backlinks <slug>` shows which claim each linking note cites, and `scholia entity <name>` gathers every claim that names a lab, model or person.

## Search by meaning

Keyword search misses a note that says the same thing in other words. The optional semantic layer embeds each note's title, TL;DR and key claims with the frozen `all-MiniLM-L6-v2` encoder (about 90 MB, downloaded once to `~/.cache/scholia/models`). It needs `fastembed`, pinned in `requirements-semantic.txt`. Without it, `semantic` prints an install hint and every other command runs unchanged.

Install it in scholia's own virtual environment, so its pins never change the Python you use for other tools. `scholia` finds that environment (`~/.local/share/scholia/venv`, or `$SCHOLIA_VENV`) and runs semantic commands under it:

```bash
python3 -m venv ~/.local/share/scholia/venv
~/.local/share/scholia/venv/bin/pip install -r ~/Code/scholia/requirements-semantic.txt
scholia semantic copying a big model into a tiny one
```

Or run it once through `uv` with no install: `uv run --no-project --with-requirements ~/Code/scholia/requirements-semantic.txt ~/Code/scholia/bin/scholia semantic <text>`.

## Find when and why, from a project's plan

`scholia history <terms>` searches one ntkit `plan/` folder, `_archive/` included, and needs no vault. Each top-level bullet or paragraph is one entry, dated from its own text, its heading or its file name, ranked by relevance or newest first with `--chrono`.

```bash
scholia history exporter dropped --plan ~/Code/myrepo --since 2026-09-01
```

## Commands

```bash
scholia search <terms> [--kind --tag --realm --since]  # ranked: all terms first, then any term
scholia related <slug | free text> [--semantic]        # neighbours by text, tags and links
scholia orient <url | path>                            # before a capture: already held? what is near? which glossary terms?
scholia projects <slug | text> [--dir DIR]             # after a capture: which projects it bears on
scholia history <terms> [--plan DIR --since --chrono]  # no vault: when and why, from a plan/ folder
scholia semantic <text>                                # optional: nearest notes by meaning
scholia entity <name>                                  # every claim that names a lab, model, person
scholia backlinks <slug>                               # what links here, with the #^claim cited
scholia tags [tag]                                     # every tag with counts, or one tag's notes
scholia doctor                                         # offline hygiene worklist
scholia linkcheck                                      # network: which source urls are dead
scholia gap "<question>" [--why] | --list              # log a question the vault could not answer; list open ones
scholia stats                                          # vault shape at a glance
scholia-eval [--queries FILE] [--impl OLD]             # score retrieval on labelled questions
```

The agent face is the three skills above, in `skills/`.

## Verify it yourself

```bash
sh tests/smoke.sh     # 59 checks on a throwaway vault and plan/ folder; exit 0 = pass
scholia-eval          # recall@10 and MRR@10 on <vault>/eval/queries.tsv
```

The smoke test covers vault discovery, spelling-variant search, anchor checks, backlinks, entities, project matching, plan history search with no vault, the missing-fastembed path, eight parallel rebuilds, skipped and forced rebuilds, and the `/panel-nt` runner's timeout, serial-group, retry and probe paths. Retrieval quality is only as good as your labels: `scholia-eval --pool` prints each question's candidates for judging, and `--impl` scores an older engine file with the same labels, so a ranking change gets a before and after.

## License

MIT. Vault conventions: [template/README.md](template/README.md) · capture flow: [template/CAPTURE.md](template/CAPTURE.md) · [CHANGELOG](CHANGELOG.md)
