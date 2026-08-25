# AGENTS.md

A single-purpose Python 3 script that creates **Push Campaigns** in production Localytics by
POSTing to the Campaigns API once per app listed in `config.py`.

The whole project is five files — `run.py`, `config.py`, `.env`, `requirements.txt`, `README.md` —
plus this document and one skill under `.cursor/skills/`. There is no package, no tests, no CI, no
linter, no `Makefile`, no `Dockerfile`, no `pyproject.toml`, no lockfile and no `.gitignore`. Run
`git ls-files` if you want to confirm nothing has been added since.

Both `run.py` and `config.py` are well under a hundred lines. Read each in full before changing
it; it costs nothing and there is no abstraction to hide behind.

This repository is **public** (`gh repo view localytics/services-campaigns-api-script` reports
`"visibility":"PUBLIC"`). It is distributed by download-and-unzip, not by `git clone` — the
README's setup instructions tell the user to edit the working copy in place.

## The three facts that override everything else

1. **`python3 run.py` writes to production on the first line of the loop.** There is no dry-run
   mode, no `--dry-run` flag, no confirmation prompt, and no staging host. The URL is hardcoded
   to `https://dashboard.localytics.com/api/v6/orgs/{ORG_ID}/apps/{app_key}/push/campaigns`
   (`run.py:34-37`). If `.env` holds real credentials, running the script creates one real
   campaign per entry in `config.apps_config` in a customer's dashboard. **Never run `run.py` to
   check whether your change works.** Use the payload preflight in
   `.cursor/skills/preflight-campaign-payload/SKILL.md`, which stubs `requests.post` and sends
   nothing. The script has no delete path; unwanted campaigns must be removed by hand.

2. **`status` is `draft` and must stay `draft` unless the human explicitly asks otherwise.**
   `config.py:6` sets `"status": "draft"`. The published API spec allows only `active` or
   `draft`, and says of `CreatePushCampaign`: *"campaigns with `active` status will be sent to end
   users upon the configured schedule with no further confirmation."* Flipping `draft` to
   `active` — including as a side effect of "making the template more realistic" — sends push
   notifications to real end users of every app in `apps_config`. Do not do it.

3. **`.env` is tracked on purpose. Do not gitignore it, and never commit real credentials.**
   The committed `.env` holds three `REPLACE_ME` placeholders and exists to show users the shape
   of the file. PR #2 added a `.gitignore` containing `.env`; PR #3 reverted it ten minutes later
   with the reason *"adding .env to gitignore doesn't work because .env is tracked. We want to
   show a base file. The change was useless."* Adding that `.gitignore` back would not untrack
   the file, and it would break the distribution model. Because the repository is public, a
   filled-in `.env` committed by mistake is a public credential leak.

## Layout

| Path | What it is |
| --- | --- |
| `run.py` | The whole program. Top-level code, no functions, no `if __name__ == "__main__"`. |
| `config.py` | Data only: `campaign_template` (the request body) and `apps_config` (the loop input). |
| `.env` | Tracked template with `REPLACE_ME` placeholders. Read by `python-dotenv`. |
| `requirements.txt` | Two unpinned names. |
| `README.md` | User-facing setup and run instructions for a non-engineer. |

### Where a change goes

- **The shape of the campaign being created** (name, goal, creatives, schedule, conversion event,
  audience type, control group) — `config.py`, in `campaign_template`.
- **Which apps and audiences are targeted** — `config.py`, in `apps_config`. Each entry takes
  `app_key` (string, the App Key from the dashboard's Settings page), `audience_id` (integer) and
  an optional `override` dict:

```python
{
    "app_key": "app-3-key",
    "audience_id": 778899,
    "override": {}
}
```

  `override` is optional and almost always omitted — see the override trap below before using it.

- **How the request is built, sent, or reported** (URL, auth, error handling, override merge
  semantics) — `run.py`.
- **Anything a person running the script needs to know** — `README.md`.

Do not add modules, packages, a `src/` directory, `argparse`, `logging`, a test framework, a
`setup.py` or a class hierarchy. Nothing here imports anything except `config`, and that is the
design. If a task seems to need new structure, say so and ask first.

## Versions

- **Python 3.6 or newer is required**, because `run.py` uses f-strings at lines 35-37, 47 and
  50-51. Verified: running it under Python 2 fails with a `SyntaxError` at the first f-string.
  Nothing pins an interpreter beyond that floor — there is no `.python-version`, no
  `pyproject.toml`, no `tox.ini` and no CI matrix — so 3.6 is a minimum, not a target.
- **`requirements.txt` is deliberately unpinned** and there is no lockfile. It names packages
  without versions:

```
requests
python-dotenv
```

  `requirements.txt` is the source of truth for dependencies. Read it rather than trusting a
  version number written down anywhere else, including in this file. Because nothing is pinned,
  two installs weeks apart can resolve to different releases, so an install or runtime failure
  that looks like your change may just be a newer `requests`. **Do not add version pins as a side
  effect of another change** — PR #1 introduced this file with bare names deliberately.
- The README correctly tells macOS users `python3` / `pip3` and Windows users `python` / `pip`.
  On a Mac, `python` may still be Python 2; use `python3`.

## Traps

### `override` replaces a whole top-level key, and runs *after* the audience substitution

`run.py:19-32` does two things in this order: substitutes the per-app `audience_id` into
`campaign_body["audiences"]["target_rules"]["audiences"]`, and *then* assigns each `override` key
straight onto `campaign_body`. So an override of `audiences` silently discards both the app's
`audience_id` and the template's `control_group_percent`. Verified by stubbing `requests.post`
for an app declaring `"audience_id": 999999` **and** an `audiences` override:

```
audiences: {"campaign_type": "saved_audience", "target_rules": {"audiences": [111]}}
```

`999999` never appears, and `control_group_percent: 5` is gone. The README lists `audiences`
among the objects you may override; if you do, you must restate every key you still want,
including the audience IDs, and `audience_id` on that app becomes dead weight. Prefer setting
`audience_id` and overriding something else.

### The audience substitution is conditional and fails silently

- `run.py:24` guards it with `campaign_body.get("audiences", {}).get("campaign_type") ==
  "saved_audience"`, so it is skipped rather than raising if the template says anything else. The
  spec also allows `everyone` and `new_audience`; under either of those, `audience_id` is never
  read and is silently ignored.
- An app dict with no `audience_id` key produces `"target_rules": {"audiences": [null]}` and is
  still POSTed. Verified. Nothing warns you.

### One bad response aborts the run; one exception aborts it harder

There is no `try`/`except` anywhere. `run.py:46` treats **only** `status_code == 201` as success;
anything else, including any other 2xx, prints `❌ Failed for app …` with the status and body and
the loop continues. But an exception — DNS failure, proxy, timeout, TLS —
propagates and terminates the process with exit code 1, leaving every later app in `apps_config`
unattempted while the earlier ones already have campaigns. Verified: with no route to
`dashboard.localytics.com` the script died on `app-1-key` and never attempted `app-2-key`; exit
code 1. **A failed run is not a no-op. Check what was already created before re-running.**

### Credentials are never validated

`run.py:14-16` reads `API_KEY`, `API_SECRET`, `ORG_ID` with `os.getenv` and never checks them.
Verified behaviour:

- With the committed placeholder `.env`, the URL becomes `…/orgs/REPLACE_ME/apps/…` and basic
  auth is `('REPLACE_ME', 'REPLACE_ME')`.
- With no `.env` at all, the URL becomes `…/orgs/None/apps/…` and auth is `(None, None)`.

Both are sent. The API answers 401 and the script prints `❌`. If you are debugging a 401, check
`.env` before anything else. `python-dotenv` does strip the spaces in `API_KEY = value`, so the
README's spaced format is fine — `dotenv_values('.env')` returns `{'API_KEY': 'REPLACE_ME', …}`.

### `sys.dont_write_bytecode = True` is load-bearing — leave it

`run.py:1-3` sets it before `import config` so that an edited `config.py` is never shadowed by a
stale `config.pyc`. It also keeps the working tree clean, which matters because there is no
`.gitignore`: any `__pycache__/` that does appear shows up as untracked and can be committed by
accident. Verified both ways — `python3 run.py` leaves no `__pycache__`, while
`python -m py_compile run.py config.py` creates one even with `-B`. Do not delete those three
lines, and delete any `__pycache__/` you create before committing.

### Importing `run.py` executes it

There is no `if __name__ == "__main__"` guard. `import run` performs the POSTs. Anything that
inspects the module — a REPL, a test, a linter that imports — will hit production. This is why
the preflight skill stubs `requests.post` *before* loading `run.py`.

### The default `begin_date` is in the past

`config.py:32` sets `"begin_date": "2026-04-01T17:00:00.000Z"`, which is already past. Update it
for any real use. Whether the API rejects a past `begin_date` on a `draft` campaign is **not
verified here** — no credentials were available. The spec also offers `begin_immediately`,
`recurring` and `optimized` as alternatives to `on_schedule`; note that `begin_immediately`
combined with `status: active` removes even the schedule delay.

### Two shapes in `config.py` disagree with the published spec — do not "fix" them

Compared against `https://docs.localytics.com/campaigns_audiences_api.html` (fetched, HTTP 200),
whose `CreatePushCampaign` path matches `run.py`'s URL exactly:

| What the code sends | What the spec declares |
| --- | --- |
| `target_rules: {"audiences": [id]}` (plural) | `TargetRulesAudienceExisting.audience`, singular, array of integers |
| `creatives: [ {...} ]` (array) | `creatives: $ref CreativesAttributes`, an object |

The README reports observed `201 Created` responses, so the API evidently tolerates at least
enough of this to create a campaign. **Nothing here proves the audience was actually applied** —
a 201 is not evidence that `target_rules.audiences` was read rather than ignored. Do not change
either shape on the strength of the spec alone, and do not assume they are correct either. This
is the open question flagged to the reviewer.

For reference, the spec's required `PushCampaignParams` keys are `name`, `status`, `goal`,
`audiences`, `schedule`, `creatives`; `goal` must be one of `activate`, `drive_behavior`,
`nurture`, `monetize`, `reengage`, `notify` (`config.py` uses `notify`); documented responses are
201, 401 and 422. The `{app_id}` path segment is documented as *"The App Key … found under the
settings page of your Dashboard"*, so passing `app_key` there is correct.

## Style

There is no linter and no formatter configured, so match the file you are editing and change
nothing else.

- 4-space indent in `run.py`. `config.py` is a hand-aligned literal whose indentation is not
  consistent with itself — copy the block next to yours rather than tidying the file.
- Double-quoted strings throughout. Trailing commas are used inside the dict literals.
- `run.py`, `config.py` and `.env` have **no trailing newline**; `README.md` and
  `requirements.txt` do. All files are LF. Do not add or remove a trailing newline — in a
  repository this small a whitespace diff is pure review noise.
- Leave the `✅` / `❌` prefixes in the output strings; the README quotes that exact output.

### Comments

`run.py` and `config.py` contain comments of two kinds, both of which stay:

- constraint comments, e.g. `# this ensures the script doesn't use a cached config file from a
  previous run` on `sys.dont_write_bytecode`;
- placeholders addressed to the user editing the template, e.g. `# add more creatives here`,
  `# Add more apps here`.

Do not add a comment that restates the code, and never leave a comment explaining a change you
just made — that belongs in the commit message or the PR body.

## Verification

There is no test suite and nothing runs on push. These are the only checks available, and you
must run them yourself. Create the virtualenv **outside** the repository — there is no
`.gitignore`, so a `.venv/` in the working tree shows up as untracked.

```bash
python3 -m venv /tmp/campaigns-venv
/tmp/campaigns-venv/bin/pip install -r requirements.txt
```

None of this is a gate — there is no CI to run it for you. And because the dependencies are
unpinned, an install that breaks may be a new release of `requests` or `python-dotenv` rather than
anything you did; check that before assuming your change is at fault. Judge yourself on whether
you introduced a failure, not on whether every command is green.

Syntax-check both files without writing bytecode into the tree:

```bash
/tmp/campaigns-venv/bin/python -c "import ast,pathlib
for f in ('run.py','config.py'): ast.parse(pathlib.Path(f).read_text()); print('OK', f)"
```

Then inspect the exact JSON that *would* be POSTed, without sending anything, by following
`.cursor/skills/preflight-campaign-payload/SKILL.md`. This is the real check; do it for every
change to `config.py` or `run.py`.

Finally, confirm you left nothing behind:

```bash
git status --short
```

`__pycache__/` in that output means you must `rm -rf __pycache__` before committing.

## Config and secrets

`API_KEY`, `API_SECRET` and `ORG_ID` come from `.env` via `python-dotenv` and are used as HTTP
basic auth (`API_KEY` as username, `API_SECRET` as password) plus the `{ORG_ID}` path segment.
There is no other configuration mechanism, no secret manager, no profile and no environment
switch — one hardcoded production host, one set of credentials.

Never commit a real key, secret or org ID. The only acceptable content for tracked `.env` is the
`REPLACE_ME` placeholders it has today. Before every commit, run `git diff -- .env` and confirm
it is empty.

## Delivery

- Default branch is `master`. Branch from it and open a PR against it.
- History is short and entirely human — nothing here is bot-authored. Mahmoud Gad wrote almost
  all of it, including everything recent; Derick Thompson has a couple of commits. For the current
  split, run `git log --format='%an' | sort | uniq -c | sort -rn`.
- **The code is barely touched.** The large majority of commits are `Update README.md`. `run.py`
  and `config.py` have only a couple of commits between them, both from January 2026, the later
  being `c1ed99b "optimized script for saved audiences"` — that commit is where the
  `campaign_type == "saved_audience"` special case came from, so it is deliberate, not an
  oversight. Treat any change to `run.py` as unusual and explain why it is needed.
- PRs are merged with merge commits rather than squashes:
  `Merge pull request #N from localytics/<branch>`. Branch names so far are descriptive slugs
  (`adjust-requirements-file`, `update-gitignore`).
- **Nothing validates a PR.** There are no GitHub Actions workflows and `gh run list` returns
  nothing. Cursor Bugbot has commented on a PR here before, but it is not a gate. If you did not
  run a check yourself, it did not run.

## Prohibited

- Running `run.py` against a real `.env`, for any reason, without explicit instruction.
- Changing `"status"` from `draft` to `active`.
- Adding `.env` to a `.gitignore`, untracking it, or replacing its placeholders with real values.
- Pinning, upgrading or adding a dependency as a side effect of another change.
- Removing `sys.dont_write_bytecode = True`, or the `deepcopy` at `run.py:21` — without the copy,
  the first app's audience substitution would leak into every later app.
- Restructuring `run.py` into functions, adding a `__main__` guard, adding `argparse`, or
  introducing a test framework, unless that is the task you were given.
- "Fixing" `target_rules.audiences` or the `creatives` array to match the spec.
- Committing `__pycache__/`, a virtualenv, or a filled-in `.env`.
- Reformatting or reindenting a file you were not asked to change, or adding a trailing newline
  to one that does not have one.

## Output expectations

When you finish, state:

- which files you changed;
- the exact commands you ran and what they printed — the `ast.parse` check and the preflight
  payload dump, quoting the `audiences` block for at least one app;
- that you did **not** send any HTTP request, or, if you were told to, exactly which apps were
  POSTed and what came back per app;
- anything you could not verify because there are no credentials and no staging environment.

Never claim a campaign was created, or that a payload is accepted by the API, on the basis of a
stubbed preflight. The preflight proves what the script *would* send. It proves nothing about
what the API does with it.
