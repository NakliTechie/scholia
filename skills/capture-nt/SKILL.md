---
description: "Save a URL, file, PDF or chat share into the knowledge vault; commits and pushes."
argument-hint: "<url | file path>  [realm: knowledge|personal|work]"
allowed-tools: ["Bash", "Glob", "Grep", "Read", "Write", "Edit"]
entry: "knowledge vault present at the configured path"
exit: "schema'd source note written, linked, committed + pushed; relevant projects reported; idempotent on re-run"
writes: "the knowledge vault"
---

Capture something into the **knowledge vault** and wire it into the web of notes. Turns a raw link / file into a schema'd **source note** (what _they_ said), linked into the right **topic MOC**, with an optional **evergreen note** (what _you_ concluded) promoted on top.

**Vault location:** `$SCHOLIA_VAULT` if set, else `~/Code/knowledge` — call it `$VAULT` below. Its conventions live in `$VAULT/README.md` and `$VAULT/CAPTURE.md`; this command implements that flow.

## Step 1 — Resolve the input
`$ARGUMENTS` is a **URL** or a **file path** (optionally followed by a realm word — see Step 5). If empty, ask _"What am I capturing — a URL or a file path?"_ and use the next message. Classify:
- starts with `http(s)://` → **URL**. A `claude.ai/share/<id>` URL is a **chat session** — the chat-session rules in Steps 3–6 apply on top of the normal flow.
- otherwise → **file path** (expand `~`; confirm it exists). It may already live **inside** the vault — a PDF / doc dropped into `$VAULT/inbox/` or `$VAULT/assets/`. That's fine; capture it in place. A markdown file whose frontmatter declares `capture_mode: capture-file` — or that the user says is a chat's own capture/distillation — is a **pre-distilled chat session**: file it as `source_type: chat-session` (Step 6) and see the promote offer in Step 8.

If `$VAULT` doesn't exist, stop and say so — this command captures _into_ an existing vault, it doesn't create one.

## Step 2 — Orient (before fetching — this is the cheap step that saves the expensive one)
**Run this before you fetch anything.** Its job is to answer three questions in one shot: do we already have this, what is it near, and what should it be labelled. Skipping it is how the same source gets fetched twice and filed under a fresh tag nobody else uses.

If the `scholia` command is installed (`command -v scholia`), use it — it rebuilds its index from the markdown whenever a note has changed, so it is never stale:
```bash
scholia --vault "$VAULT" orient "<the url, path, or title>"
```
It prints three blocks, and you act on each:

1. **`== idempotency ==`** — if it says **ALREADY CAPTURED**, this is an **update**, not a new capture. Read the named note first and refresh it in place: keep its filename, its `captured` date, its `domain`, and every hand-written line of synthesis. Never write a second note for a source the vault already holds. If it reports no match, it is a new capture. If it says **no URL given** (a file path or title), it checked nothing: run the by-hand fallback below on the filename and title before treating it as new.
2. **`== nearby in the vault ==`** — the notes this one will sit beside. Read the top 2–3 before writing; they tell you what the vault already knows, so the new note can link to them (Step 7) and say what is genuinely *new* rather than restating a neighbour. Neighbours also catch the subtler duplicate: the same paper captured earlier under a different URL.
3. **`reuse these tags`** — the tags the neighbours already carry. **Reuse from this list before coining anything new.** A tag used once is nearly useless for retrieval; the whole point of the list is to stop tag cardinality drifting up. Coin a new tag only when nothing offered fits, and prefer an existing broader tag over a novel narrow one.

It also names **candidate topic MOCs** — that is your Step 7 target, decided before you write rather than after. When the vault keeps a `glossary/`, a last block lists **glossary terms** that match by title, alias or summary: the entries Step 7b maps to before creating new ones.

**Fallback when the index isn't installed** (no `scholia` on PATH), do it by hand:
```bash
rg -l -F "<the url or filename>" "$VAULT/sources/" 2>/dev/null
rg -il -e "<key term 1>" -e "<key term 2>" "$VAULT"/sources "$VAULT"/notes "$VAULT"/topics
```
Also try a normalized URL (strip `utm_*`, fragments, trailing slash). A match ⇒ update in place; none ⇒ new capture.

## Steps 3–8 — fetch, follow, file, link

On entering a step, read its Detail file first, then act; the Outcome column is the contract, not the procedure. Do not read ahead.

| Step | Outcome | Detail |
|---|---|---|
| 3 Fetch | The **whole** readable text, by source type: WebFetch for open pages; the Chrome MCP for login-gated ones (x.com, LinkedIn, paywalls); the `pdf` / `docx` skills for documents (OCR a scanned PDF); `gh repo view` plus the README for a repo; the full transcript with its Human/Assistant turns for a `claude.ai/share` chat. Fetch fails → Chrome MCP → a stub note with `status: inbox`. Never fabricate. **Snapshot:** save the extracted text of every source (not only long ones) to `$VAULT/assets/<slug>.txt` and link it from the note as `Full text:`, so a dead link loses nothing. Text only — no saved HTML or PDF prints, unless the source *is* a PDF. | `references/fetch.md` |
| 4 Follow | Every item of a listicle gets a verified one-liner (real stars and license for a repo); an article's load-bearing links only; a repo or arXiv paper the content rests on gets its **own full source note**, wikilinked. Cap at ~15 followed; log what you skipped. A chat session lists its URLs under `## References mentioned` instead. | `references/fetch.md` |
| 5 Metadata | slug · publish-date prefix · `source_type` · `domain` (`knowledge` unless clearly personal or work; ask when sensitive; a `personal` note also gets tag `private`, a `work` note tag `work` — `scholia doctor` checks it) · tags reused from the vault first · author · published. Chat sessions add `platform`, `session_date`, `capture_mode`. | `references/note-schema.md` |
| 6 Source note | `sources/<date>-<slug>.md` with the vault frontmatter and, in order: TL;DR · Key claims & data · Quotes · Why it matters / connections · Open questions · raw link. What they said, not your opinion. | `references/note-schema.md` |
| 7 Link | One annotated line under the right topic MOC's `## Sources` — normally the MOC Step 2 already named (reuse a MOC before creating one); a backlink from the note; the MOC's `updated:` bumped. | `references/note-schema.md` |
| 7b Glossary | Every term a reader would look up and the capture explains (usually 1–5) **maps to a glossary entry**: an existing term gets this note added to its `Source:` lines; a missing one gets a new `glossary/<term>.md` in plain English, listed under the topic MOC's `## Glossary`. Search titles and aliases before creating. Skipped when the vault has no `glossary/` folder, and for `personal` or `work` captures. | `references/note-schema.md` |
| 8 Promote | An evergreen note in `notes/` only when the source shifts the user's thinking, offered by default for a chat capture file. Ask before creating unless already told to. | `references/note-schema.md` |

## Step 9 — Commit & push (automatic)
Capture isn't done until it's saved. Keep an explicit list of the repo-relative file paths changed by this capture — the source note, any new / updated topic MOC, any new / updated glossary term, a promoted note, any saved `assets/` file. List individual files, never whole directories or globs. Preserve unrelated worktree and index changes.

Stage and commit only those paths, then push, no prompt. Populate `capture_paths` from the files actually changed; the two paths below are examples:
```bash
capture_paths=("sources/<date>-<slug>.md" "topics/<theme>.md")
git -C "$VAULT" --literal-pathspecs add -- "${capture_paths[@]}"
git -C "$VAULT" --literal-pathspecs commit --only -m "Capture: <title>" -- "${capture_paths[@]}"
git -C "$VAULT" push
```
- `--only` keeps unrelated files already staged in the index out of this commit; leave those staged changes intact.
- Include only capture-owned files under `sources/`, `notes/`, `topics/`, `glossary/`, or `assets/` — `plan/` is gitignored and stays local.
- If there's **no `origin`** or the **push fails** (offline / auth), keep the local commit and say so — never lose the capture.
- Pushes to the **private** remote regardless of realm — by design, no waiting. Every realm is pushed; the vault's policy (2026-09-24, `$VAULT/README.md` → Realms) is one private repo, with personal/work notes marked by tag rather than kept off the remote.

**Then clean up the working files.** Once the commit has landed (local is enough), delete every file this capture wrote outside the vault: downloaded PDFs and pages, extracted text, images, scripts, in the session scratchpad or `/tmp`. The vault's `assets/` copy is the one that is kept. Delete them by name, only this capture's files; leave another session's scratch alone. If the commit failed, keep them and say so. Raw downloads such as a PDF whose text went to `assets/<slug>.txt` go too, unless the note links the PDF itself in `assets/`.

## Step 10 — Relevance: the vault and the projects
End every capture by asking where it matters. Two places:

1. **The vault** — already done in Step 2. The `orient` neighbours are what Step 7 linked the note to. Name the closest one or two in the confirm; do not search again.
2. **The projects** — the user's working repos, outside the vault:
   ```bash
   scholia --vault "$VAULT" projects <slug>
   ```
   It reads each project's current state only (`README.md`, `plan/pending.md`, `plan/workplan.md`; records like history and dated summaries are skipped) under `project_dirs` in `$VAULT/scholia.toml`. It ranks projects by the note's distinctive terms (terms found in >20% of projects are ignored), shows the matched terms rarest first with a snippet, and marks a project that **already cites this source**.

A keyword match is a lead, not a verdict. For each of the top hits, read the matched lines in context. Keep a project only when the source bears on something open there: a Now or Parked item, an open question, a design choice, a stated antenna. Write one line on why. Most captures match no project; say so plainly.

**Argue against each borrow before you offer it.** A new feature or added complexity needs a reason, and the default is to add nothing: the capture is kept for reference and the project stays as it is. For each project you kept, write the case for leaving the idea out, from the project's own files and not from the source:
- **The failure it fixes.** Name the failure, open item or stated need in that project. If you can name none, drop the idea.
- **Whether the evidence transfers.** Compare the source's conditions (model size, task, scale, sample size) with the project's. A result from a different setting is a lead, not a reason.
- **What already does the job.** Look for an existing command, rule or plain instruction that covers it.
- **What it costs.** Count the new state, options and rules, and quote any stated principle of the project it works against.

Offer only an idea that survives, with its strongest objection beside it. "None worth adding" is a normal result: say it in one line with the number considered, and do not pad the report with weak fits.

**Report; do not write.** A project's `plan/` changes only when the user said "note for <project>" in the capture request. For a surviving idea, offer that as the next step. A project that already cites the source needs no offer.

If the command prints `no project directories configured` or `not found on this machine` (a cloud session), write `projects: skipped (<that reason>)` and carry on.

## Step 10b — Second opinions from other models (angles)
Other models can show angles you would miss, but a panel costs time and model calls, so **this step is off by default**. Run it only when the user asks for it ("look from several angles", "ask other models", "panel"), or the capture is of unusual weight and the user has said such captures get one. Otherwise write `angles: not requested` in the confirm and move on. When it runs, run it after Step 10, only for a capture of a **public** source in the `knowledge` realm. Never send a `personal` or `work` note, or any text the user has not published, to a third-party model.

This is `/panel-nt` in **light mode**; its runner and rules are in `panel-nt/`.
1. Write the note's text to a scratch file with a short prompt: the reader's projects (read from `scholia.toml` `project_dirs` and each project's README line), then "give 4 to 6 angles the note does not cover: other uses, what a skeptic tests first (including the simplest standard fix that might give the same gain), prior art or contradicting evidence, one cheap experiment; one short bullet each; name what is unverified."
2. Run two or three providers from different model families through `panel-nt/scripts/panel.py`, in the background, each with a timeout of about four minutes. Providers that share local state run one at a time (the runner's `group` setting). If a provider fails or stalls, drop it and note it; never block the capture on this step.
3. Read the answers critically. Keep an angle only if it is checkable; drop restatements and hype. Add the kept ones to the note under `## Angles from other models` with the model family and "unverified" where it is. If every provider fails, write `angles: skipped (<reason>)` in the confirm and carry on.
4. Delete the scratch files after the commit, as in Step 9.

## Step 11 — Confirm
Short echo:
```
Captured → sources/<date>-<slug>.md  (<new|updated>)
  realm:  <knowledge|personal|work>
  tags:   <N reused / M newly coined>
  topic:  topics/<theme>.md
  links:  <N followed / M flagged>     (for listicles)
  glossary: <N new / M mapped to existing>  (or "skipped — <reason>")
  note:   notes/<slug>.md              (if promoted)
  status: <processed|inbox>
  pushed: <short-sha> → origin         (or "local only — <reason>")
  cleaned: <N temp files deleted, MB>  (or "kept — <reason>")
  near:   <closest vault note or two>
  angles:  <models used, N kept | skipped (<reason>)>
  projects: <project> — <one-line why; strongest objection>  (one line each; or "none relevant" / "none worth adding (<N> considered)" / "skipped (<reason>)")
```
Note any gaps honestly (couldn't reach a paywall, no quotes extracted, links not followed, stub only).

The one rule this command exists to enforce: **keep the source (what they said) separate from your synthesis (what you concluded).** Sources go in `sources/`, conclusions in `notes/`. Don't blur them.
