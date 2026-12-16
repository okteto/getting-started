# AGENTS.md

Instructions for coding agents (Claude Code and others) working in this repository.

## Application

Kube Movies, a small catalog of movies that runs on Okteto, defined in `okteto.yaml`:

- `frontend` (React, `frontend/`): the web UI.
- `api` (Node.js / Express, `api/`): serves the movies from MongoDB.
- `chart/` (Helm): deploys `frontend`, `api`, MongoDB (official `mongo` image), and a `seed` job
  that loads the data.
- `e2e/` (Playwright): end-to-end tests that run against the deployed app.

Images, deploy steps and tests are all declared in `okteto.yaml`. Use the `okteto` CLI for
everything; do not run the app or its end-to-end tests with local `npm` or `docker`, so that what
you validate is what CI and Preview Environments run.

## Namespace

Each Claude Code session works in its own Okteto namespace, named `claude-` followed by the first 8
characters of `$CLAUDE_CODE_SESSION_ID`. Some Okteto instances require namespace names to start
with a fixed prefix, so the name gets that prefix:

| Okteto context | Required prefix | Namespace name |
| --- | --- | --- |
| `https://staging.okteto.dev` | `staging-` | `staging-claude-<8 chars>` |
| `https://okteto.demo.dev.okteto.net` | `demo-` | `demo-claude-<8 chars>` |
| `https://okteto.pchico83.dev.okteto.net` | `pchico83-` | `pchico83-claude-<8 chars>` |
| any other | none | `claude-<8 chars>` |

At the start of the session, work out the name and create the namespace:

```sh
NS="claude-${CLAUDE_CODE_SESSION_ID:0:8}"
case "$(okteto context show | jq -r .name)" in
  https://staging.okteto.dev) NS="staging-$NS" ;;
  https://okteto.demo.dev.okteto.net) NS="demo-$NS" ;;
  https://okteto.pchico83.dev.okteto.net) NS="pchico83-$NS" ;;
esac
okteto namespace create "$NS"
echo "$NS"
```

If there is no Okteto context or you are not logged in, stop and ask the user to run
`! okteto context use <okteto-url>`. Do not guess the Okteto URL.

If `okteto namespace create` fails with `'name' must start with '<prefix>-'`, the instance needs a
prefix that is not in the table: prepend it, create the namespace again, and add the instance to
the table and the `case` above in the same pull request as your other changes.

Shell variables do not persist between commands, so remember the printed name and write it
literally in later commands (`<namespace>` below).

`okteto namespace create` also switches the user's current Okteto context to the new namespace.
Mention this in your report so the user can switch back with
`okteto namespace use <their namespace>`.

The final summary of the session **must** include a clickable link to the namespace in the Okteto
UI, so the user can open it directly. The link is the context URL followed by
`/#/spaces/<namespace>`, for example
`https://okteto.demo.dev.okteto.net/#/spaces/demo-claude-1a2b3c4d`. Get the context URL from
`okteto context show | jq -r .name`.

Pass `--namespace <namespace>` to every `okteto` command that accepts it (`build`, `deploy`,
`test`, `endpoints`, `destroy`, ...), and `-n <namespace>` to every `kubectl` command. Never rely
on the current Okteto context or kubeconfig namespace: it is shared with other sessions and with
the user.

## Devflow

Run this loop after every round of changes, without waiting to be asked, and do not report the
work as done until every step passes.

### 1. Deploy

```sh
okteto deploy --wait --namespace <namespace>
```

This builds every image in the `build` section (skipping unchanged ones) and runs the `deploy`
commands: `helm upgrade --install movies chart` with the built images.

### 2. If the build fails, troubleshoot one image at a time

Build only the failing image, using its key from the `build` section of `okteto.yaml`:

```sh
okteto build api --namespace <namespace>
okteto build frontend --namespace <namespace>
```

Fix the error, rebuild that image until it succeeds, then go back to step 1.

### 3. Make sure the deploy finished and all pods are healthy

After `okteto deploy` succeeds, check the namespace at the Kubernetes level:

```sh
okteto kubeconfig
kubectl get pods -n <namespace>
```

The `frontend`, `api` and `mongodb` pods must be `Running` and `READY`, with no restarts piling
up, and the `seed` pod `Completed`. If not, troubleshoot:

```sh
kubectl describe pod <pod> -n <namespace>
kubectl logs deploy/<name> -n <namespace>              # frontend, api, mongodb
kubectl logs deploy/<name> -n <namespace> --previous   # after a crash
kubectl logs job/seed -n <namespace>
okteto endpoints --namespace <namespace>               # public URLs of the app and its API
```

Fix the cause and go back to step 1.

### 4. Run the tests

```sh
okteto test --namespace <namespace>
```

This runs the tests of the `test` section of `okteto.yaml`:

- `api`: the unit tests of the API (Jest), in a Node.js container.
- `e2e`: Playwright against the public endpoint of the deployed app. Reports are written to
  `e2e/playwright-report/` and `e2e/test-results/`.

To run only one of them, pass its name: `okteto test api --namespace <namespace>`.

The unit tests of `frontend` (Vitest) aren't in the Okteto Manifest: when you change that folder,
run `npm ci && npm test` in it too.

If a test fails, read the output and the Playwright report, fix the root cause, and go back to
step 1. Never disable, skip, or weaken a test to make it pass unless the user explicitly asks for
it.

### 5. Open a pull request

Once every step above passes, open a pull request without waiting to be asked:

```sh
git checkout -b <short-descriptive-branch>   # if still on main
git add <changed files>
git commit -m "<summary>"
git push -u origin HEAD
gh pr create --base main --label preview --title "<summary>" --body "<what changed and how it was verified>"
```

Every pull request must have the `preview` label: CI deploys a preview environment and runs the
tests only for pull requests that have it. If the pull request already exists without the
label, add it with `gh pr edit <number> --add-label preview`.

Stage the files you changed by name; never use `git add -A` or `git add .`. The working tree can
contain untracked local files (for example Kubernetes dumps with tokens) that must not be
committed. Review `git status` and `git diff --staged` before committing.

Include the PR URL in your report, together with the result of each step, the endpoints from
`okteto endpoints`, and the link to the namespace in the Okteto UI (see [Namespace](#namespace)).
For later rounds of changes on the same task, push new commits to the same branch instead of
opening another PR. Never push to `main` directly or merge the PR.

## Notes

- Tests run in the namespace of the app. They reach it through its public endpoint
  (`https://movies-$OKTETO_NAMESPACE.$OKTETO_DOMAIN`) and MongoDB through its service name
  (`mongodb`).
- Leave the namespace running at the end of the session so the user can inspect it. MongoDB keeps
  its data in a persistent volume: `okteto destroy -v --namespace <namespace>` deletes the app and
  its volumes, and `okteto namespace delete <namespace>` deletes everything, so confirm with the
  user before running either.
- CI (`.github/workflows/preview.yaml`) deploys a preview environment named `pr-<number>` for each
  pull request with the `preview` label and runs the tests against it.
