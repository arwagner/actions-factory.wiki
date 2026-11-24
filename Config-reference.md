> Generated from `src/config/schema/` at v1.0.2. Edit it there: changes made here are overwritten on the next release.

Every field of `factory.yml` and `template.yml`. A field you leave out takes its default. Unknown fields are errors. The merge rule and layers are on [Customizing](Customizing).

## factory.yml

| Field | Type | Default | Description |
|---|---|---|---|
| `schemaVersion` | `1` |  | The config format's version. Always `1`. |
| `template` | string | `"default"` | A shipped template name (`default`), a folder in the client repo (`./factory/my-template`), or another repo pinned like an action (`owner/repo/path@ref`). |
| `agent` | `claude` \| `codex` \| `copilot` \| `fake` | `"claude"` | Which agent CLI runs the task. (`fake` is for the factory's own tests.) |
| `model` | string |  | Model name passed to the adapter. Defaults to the adapter's default. |
| `timezone` | string | `"UTC"` | IANA time zone for schedules. |
| `runsOn` | string \| list of string | `"ubuntu-latest"` | Runner label or labels for the agent job. |
| `container` | string |  | Container image for the agent job. |
| `checks` | list of string | `[]` | Shell commands run after the agent. |
| `instructions` | string |  | Added to every task's prompt. |
| `assignee` | string |  | A login assigned whatever waits on a person: outcomes with `waitsOnPerson`, parked items, factory PRs no factory review reads. |
| `operatorIssue` | integer |  | An issue where refusals and failures with no subject are posted, at most once a day each. |
| `throttles` | object | `{}` | Limits on runs. |
| `labels` | map |  | Map of label name to `{color, description}`. |
| `tasks` | map |  | Map of task name to task. A layer removes a task with `null`. |

### throttles

| Field | Type | Default | Description |
|---|---|---|---|
| `throttles.runsPerDay` | integer | `50` | Factory runs a day, repo-wide, counted in `timezone`. Over it, items keep their label and later ticks start them. |
| `throttles.concurrentRuns` | `1` \| `"unlimited"` | `"unlimited"` | `1` runs one agent job at a time across the repo; `unlimited` leaves it to the account's Actions limit. |

## template.yml

A template's manifest. It can also set every top-level field above (except `schemaVersion` and `template`), as defaults its clients can override.

| Field | Type | Default | Description |
|---|---|---|---|
| `name` | string |  | The template's name. |
| `description` | string |  | One sentence on what it's for. |
| `schemaVersions` | list of integer |  | The `schemaVersion`s of `factory.yml` it supports. |
| `extends` | string |  | A shipped template name (`default`), a folder in the client repo (`./factory/my-template`), or another repo pinned like an action (`owner/repo/path@ref`). |

## Tasks: `tasks.<name>`

In `factory.yml` or a template. Fields left out of a task take the top-level value where there is one (`agent`, `model`, `runsOn`, `container`).

| Field | Type | Default | Description |
|---|---|---|---|
| `label` | string |  | Trigger label. Must start with `agent:`. Omit for a schedule-only task. |
| `subject` | `issue` \| `pr` \| `batch` \| `repo` |  | What a run is about: an issue, a pull request, a batch of issues (`query`), or the repo. |
| `query` | string |  | Issue search query, with `subject: batch`. |
| `schedule` | object |  | Run on a schedule as well as (or instead of) a label. |
| `prompt` | string |  | Path to the prompt file. |
| `instructions` | string |  | Added after the prompt. |
| `skills` | map | `{}` | Map of skill name to path. A layer removes a skill with `null`. |
| `agent` | `claude` \| `codex` \| `copilot` \| `fake` |  | Which agent CLI runs the task. (`fake` is for the factory's own tests.) |
| `model` | string |  | Model name passed to the adapter. Defaults to the adapter's default. |
| `runsOn` | string \| list of string |  | Runner label or labels for the agent job. |
| `container` | string |  | Container image for the agent job. |
| `timeout` | integer | `60` | Minutes for the agent step. |
| `permission` | `read-only` \| `edit-workspace` | `"read-only"` | `read-only`: the agent changes no files. `edit-workspace`: it may edit the checkout. |
| `checksGate` | boolean | `true` | Checks must pass before a push. |
| `branch` | `run` \| `subject` | `"run"` | Where an issue task pushes: a new branch per run (`agent/issue-<n>-<run>`), or one branch per issue (`agent/issue-<n>`) that every run continues. |
| `turns` | integer | `1` | Rounds of agent then checks. |
| `writes` | object | `{}` | What the plan may ask for. See below. |
| `outcomes` | map |  | Map of outcome name to the labels it adds or removes. |
| `planSchema` | string |  | Path to a JSON schema of extra plan fields. |
| `hooks` | object |  | Scripts from the template's folder, run by the factory, never inside the agent. |
| `allowWorkflowChanges` | boolean | `false` | Allow the agent's changes to touch `.github/workflows/`. The token then needs Workflows: write. |

### schedule

| Field | Type | Default | Description |
|---|---|---|---|
| `schedule.cron` | string |  | Five-field cron, in `timezone`. |
| `schedule.subject` | integer |  | The issue or PR a scheduled run is about, and where its refusals and failures go. |

### writes

What the task's plan may ask the factory to do. Anything not allowed here is refused.

| Field | Type | Default | Description |
|---|---|---|---|
| `writes.comment` | boolean | `true` | The plan may post a comment. |
| `writes.labels` | list of string | `[]` | Labels the plan may add or remove. |
| `writes.pullRequest` | `false` \| object | `false` | `false`, or `{draft: boolean}` to let the plan open a pull request. |
| `writes.push` | boolean | `false` | Push to an `agent/*` branch. |
| `writes.closeIssue` | boolean | `false` | Close the subject issue (in a batch, each item's issue). |
| `writes.createIssues` | integer | `0` | Cap on issues the plan may create. |
| `writes.merge` | boolean | `false` | Valid only on a task triggered by a label a person adds. |

### outcomes: `outcomes.<name>`

The agent picks exactly one outcome per item. Its labels are how one task hands off to the next.

| Field | Type | Default | Description |
|---|---|---|---|
| `addLabels` | list of string | `[]` | Labels added to the item. `agent:merge` is never allowed. |
| `removeLabels` | list of string | `[]` | Labels removed from the item. |
| `waitsOnPerson` | boolean | `false` | The item now waits on a person: `assignee` is assigned. |

### hooks

| Field | Type | Default | Description |
|---|---|---|---|
| `hooks.before` | string |  | Runs in the agent job before the prompt is built, with read access. What it writes to `$FACTORY_WORK_DIR/context.md` goes into the prompt. |
| `hooks.after` | string |  | Runs in the apply job after every write, with `FACTORY_TOKEN`. |

## Labels: `labels.<name>`

| Field | Type | Default | Description |
|---|---|---|---|
| `color` | string |  | Six hex digits, no `#`. |
| `description` | string |  | The label's description in GitHub. |
