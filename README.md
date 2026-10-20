# submission template: pi on claude opus 5.5

a working entry for the physical-engineering’s last exam harness competition: the [pi](https://github.com/badlogic/pi-mono) coding agent calling `google-cloud/claude-opus-5-5`.

## use it

1. click **use this template**. public works. make it private if you add a `.env` with api keys or want to keep your code to yourself, and install the [ple-submission](https://github.com/apps/ple-submission) app on it.
2. clone it next to the competition repository and set `name` in `submission.yaml`.
3. from the competition repository, check the entry and run the dev set (a `google-cloud` model needs a local proxy, see `docs/models.md`):
   ```bash
   uv run python -m kit check ../your-repo
   uv run python eval/run.py ../your-repo     # writes artifacts/
   ```
4. commit everything, `artifacts/` included, push, and submit the commit on the competition site.

`artifacts/` already holds a dev-set run of pi on claude opus 5.5 over all 29 dev tasks, so the template can be submitted unchanged. once you change anything, `name` included, step 3 replaces it with your harness's run.

## files

| file | purpose |
|---|---|
| `submission.yaml` | the model, and the install and start commands |
| `serve.py` | the websocket endpoint: hands each task to `harness.solve` |
| `harness.py` | runs pi on each task. edit `note` (prompt), `thinking`, or `unknown_model` (limits for a model pi doesn't know) |
| `task-tools.ts` | points pi's `read`, `write`, `edit` and `bash` tools at the task container |
| `taskbridge.py` | the competition protocol |
| `package.json`, `package-lock.json` | pi 1.1.0 and every package it uses, pinned. to upgrade, edit `package.json`, run `npm install --package-lock-only`, commit both |
| `artifacts/` | the dev-set artifacts the portal grades, one folder per dev task |
| `agents.md` | the full rules, for a coding agent working on your entry |
