---
name: preflight-campaign-payload
description: Print the exact JSON that run.py would POST to the Localytics Campaigns API, for every app in config.apps_config, without sending any HTTP request. Use before every change to config.py or run.py, and whenever the user asks to "test", "check", "try", "dry run", "preview" or "validate" the campaign, the template, an override, or a newly added app. This repository has no dry-run mode and no staging host, so running run.py directly creates real campaigns in production.
---

# preflight-campaign-payload

`run.py` has no dry-run flag, no confirmation prompt and one hardcoded production host. Running
it is the only way it knows how to work, and it writes on the first iteration of the loop. This
skill is the substitute: it loads `run.py` with `requests.post` replaced by a stub, so the
request body is built by the real code path and then printed instead of sent.

Use it for any change to `config.py` or `run.py`. Never run `python3 run.py` to find out whether
a change is correct.

## Order matters

The stub must be installed **before** `run.py` is loaded, and `run.py` must be loaded by
`runpy`, not by `import run`. Reasons, in the order they bite:

1. `run.py` has no `if __name__ == "__main__"` guard, so merely importing it performs the POSTs.
2. `run.py` looks up `requests.post` as an attribute at call time, so reassigning
   `requests.post` on the already-imported module is enough — but only if it happens first.
3. `run.py` does `import config` and `load_dotenv()`, both of which resolve relative to the
   process. The runner must therefore put the repository root on `sys.path` and be executed
   **from the repository root**.

Get any of these wrong and the failure mode is a real POST to
`https://dashboard.localytics.com`, not an error message.

## Procedure

### Step 1 — Confirm where you are and what credentials are loaded

```bash
pwd            # must be the repository root, the directory containing run.py
git status --short
```

Then look at `.env`. If it still holds the three `REPLACE_ME` placeholders, the preflight is
completely inert. If it holds real credentials, the preflight is still inert — nothing is sent —
but do not run `run.py` afterwards without the user explicitly asking.

### Step 2 — Ensure the dependencies are importable

Create the virtualenv **outside** the repository; there is no `.gitignore`, so a `.venv/` in the
tree shows up as untracked.

```bash
python3 -m venv /tmp/campaigns-venv
/tmp/campaigns-venv/bin/pip install -r requirements.txt
```

### Step 3 — Write the runner outside the repository

Write it to `/tmp/preflight_campaign_payload.py`. Do **not** create it inside the repository —
it must never be committed.

```python
import json
import os
import runpy
import sys

sys.path.insert(0, os.getcwd())

import requests

sent = []


class _StubResponse:
    status_code = 201
    text = ""


def _stub_post(url, json=None, auth=None, headers=None):
    sent.append({"url": url, "body": json, "auth": auth})
    return _StubResponse()


requests.post = _stub_post

runpy.run_path("run.py", run_name="__main__")

print()
for call in sent:
    print("=" * 72)
    print("POST", call["url"])
    print(
        "basic auth -> username set:", bool(call["auth"].username),
        "| password set:", bool(call["auth"].password),
    )
    print(json.dumps(call["body"], indent=2, ensure_ascii=False))
print("=" * 72)
print(f"{len(sent)} campaign(s) would be created. 0 HTTP requests were sent.")
```

It prints only whether the credentials are set, never their values, so the output is safe to
paste into a PR. The URL does contain `ORG_ID`.

### Step 4 — Run it from the repository root

```bash
cd /path/to/services-campaigns-api-script
/tmp/campaigns-venv/bin/python /tmp/preflight_campaign_payload.py
```

**Ignore the `✅ Created campaign for app …` lines at the top of the output.** They are `run.py`
reacting to the stub's fake `status_code = 201`. Nothing was created. The only trustworthy lines
are the ones after the first `====` separator, ending in `0 HTTP requests were sent.`

### Step 5 — Check the dump against the intent

Read every payload, not just the first. Confirm:

1. **One POST per entry in `config.apps_config`**, and the trailing count matches.
2. **The `app_key` in each URL** is the app you meant, and `orgs/<id>` is a real numeric org ID —
   not `REPLACE_ME`, not `None`.
3. **`audiences.target_rules.audiences`** holds the intended integer for *that* app. If you see
   `null`, that app's dict is missing its `audience_id` key and the campaign would be created
   against no audience. If you see the same ID under two different apps, check that it is not a
   copy-paste error — audience IDs are per app.
4. **`status` is `"draft"`.** If it is `"active"`, stop: on the configured schedule this sends
   push notifications to real end users, per the API documentation, with no further confirmation.
5. **`schedule.on_schedule.begin_date`** is in the future. The value committed in `config.py`
   (`2026-04-01T17:00:00.000Z`) is in the past.
6. **Overrides landed as intended.** An override replaces the entire top-level key and is applied
   *after* the `audience_id` substitution, so an `audiences` override wipes out both the per-app
   `audience_id` and the template's `control_group_percent`. If you overrode `audiences`, this
   dump is the only place you will see that.
7. **The creative text** — `push_title`, `push_message` — is the copy the user actually asked for,
   per app.

### Step 6 — Leave no trace

```bash
rm -f /tmp/preflight_campaign_payload.py
git status --short
```

If `__pycache__/` appears, `rm -rf __pycache__` before committing. `run.py` sets
`sys.dont_write_bytecode = True`, so it should not — but any other tool that imported `config`
will have created one, and there is no `.gitignore` to catch it.

## What this does and does not prove

It proves what the script would send: the merge of `campaign_template`, the per-app
`audience_id`, and any `override`, exactly as the shipped code computes it.

It proves nothing about whether the API accepts that body. Two shapes in `config.py` disagree
with the published spec at https://docs.localytics.com/campaigns_audiences_api.html — the code
sends `target_rules.audiences` where the spec declares `audience`, and `creatives` as an array
where the spec declares an object. A stub cannot tell you how the server reads either. Never
report a preflight as "the payload is valid"; report it as "this is what would be sent".

## Reporting

Quote the `audiences` block and `status` for at least one app, give the count from the last line,
and state explicitly that no HTTP request was sent.
