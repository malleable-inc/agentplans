# Agent Plans specification (draft 1)

An Agent Plan, or plan, is a folder that defines what an agent does, when it
asks people for input, and what happens next. Its `SKILL.md` is an
[Agent Skill](https://agentskills.io) that describes the process in prose.
A harness also reads `WORKFLOW.md` and the stage files, saves progress,
and resumes the execution when people respond.

The format only adds to a skill. A plan is a skill whose stages are
skills: each of its files is an Agent Skill's frontmatter (`name`,
`description`, …) plus fields of its own. The root and named skills use `SKILL.md`
with only the standard's fields, so every plan is still a valid
skill: an agent with no harness can load it and follow the prose in
one conversation, and a harness that knows the format enforces the rest.

Each file's shape is also a JSON Schema: `skill.schema.json`,
`workflow.schema.json` and `stage.schema.json`, each served under
`https://agentplans.co/schemas/`, such as
`https://agentplans.co/schemas/workflow.schema.json`. This document
says what the fields mean and the rules that span files.

## Terms

- A **plan** (Agent Plan) is a folder of files in this format.
- A **harness** is a program that runs plans: it keeps each execution's
  state, runs actions, shows forms to people and sends emails.
- An **execution** is one pass through a plan, from an entry point to its
  last stage.
- A **stage** is one step of a plan: a contract the harness enforces and
  guidance an agent follows.
- The **runner** is the AI agent that does a stage's work. A harness can run a
  model itself (a model runner), or guide an agent that is already running
  somewhere else, such as one in a chat client (a client runner).
- A **host** is an agent program an execution runs inside, when the runner is
  that program's own agent and can call that program's own tools.
- An **action** is something the harness does for a stage: run a script, send
  a request or an email, start a child plan or a subagent, call an MCP tool.
- A **component** is an action the plan defines once, by name, in
  `WORKFLOW.md`. Stages name the components they run and offer.
- A **stage effect** is an action the harness runs at a fixed point of a stage. A
  **tool** is an action the runner may call during its turn.
- A **handoff** is a named way for an existing execution to resume.

## Layout

```
team-offsite/
  SKILL.md                     # a standard Agent Skill; metadata.workflow names WORKFLOW.md
  WORKFLOW.md                  # data, MCP servers, components and entry points, in frontmatter
  ui/plan-offsite.tsx          # UI designs, emails and scripts sit in the plan's folders
  emails/date-picked.tsx
  stages/
    invite.md                  # one file per stage: contract in frontmatter, guidance in the body
    pick-a-date.md
  skills/
    ask-attendee/              # a child with its own WORKFLOW.md: the same layout, nested
      SKILL.md                 # its guidance; metadata.workflow names WORKFLOW.md
      WORKFLOW.md              # stages make it a child plan; none, a subagent
      ui/availability.tsx
      emails/ask.tsx
      stages/ask.md
```

- Every file's frontmatter starts with an Agent Skill's fields: a `name` (lowercase and hyphenated) and a `description` saying what it does, and optionally the standard's others.
- A stage is one file, `stages/<id>.md`.
- Paths resolve from the plan's folder, the one its `WORKFLOW.md` is in.
- The `# Title` heading that a `SKILL.md` or a stage opens with is its title, for people to read; the body below it is the runner's guidance.
- UI designs and emails are JSX files. Which tags they may use is up to the harness.

## SKILL.md

- Only the Agent Skills fields, so the standard's validator passes it: `name`, `description`, and optionally `license`, `compatibility`, `metadata` and `allowed-tools`.
- `name` is lowercase and hyphenated, and matches the folder.
- `metadata.workflow` names its `WORKFLOW.md`. It's what marks the skill as a plan, so the top `SKILL.md` must have it. `skill.schema.json` leaves it optional, since a skill in `skills/` may not be a plan.
- Title: what people see as the plan's name, in sentence case and as few words as possible, such as `# Expense approval`.
- Body: the process in prose, with links to the stage files. The runner reads it on every stage, and a plain skill harness follows it on its own.

## WORKFLOW.md

The plan's fields, which a `SKILL.md` can't carry: some skill hosts refuse
one with fields the standard doesn't define. Its frontmatter is an Agent
Skill's, with a `name` matching its folder and a `description`, and these.
The skill file holds the prose. `WORKFLOW.md` has only frontmatter.

- `model` (optional): a nonempty model preference, such as `anthropic/claude-opus-5.5` or a harness alias. Preserve unknown names. A harness that cannot resolve the name warns and uses its default. Without one, the harness picks. An agent that runs the execution itself is asked to use it.
- `data`: the collected data, one key each:
  - Write JSON Schema keywords flat or put them all inside `schema`. Mixing the two is invalid. Outer `description` describes the key. Inner `description` and `default` are schema annotations. Draft 1 reserves `schema`, `collect_by` and `as_file` here. Move any draft 0 custom schema keywords with these names inside `schema`. A schema that isn't valid JSON Schema is refused (`valid-data-schema`).
  - `collect_by` names the component responsible for gathering a value. Deterministic outputs use the producer's `returns`, including `append`.
  - `as_file: true` fetches an incoming URL before committing the write. Store a file handle and make the file available to the runner. A failed fetch fails the write.
  - `constant: true` marks a read-only key. Supply its value under `values` in the root `configuration.yml`. Omit `constant` for a mutable key. `constant: false` is invalid.
  - `default` gives a mutable key a starting value. Configuration can override it, and execution input takes precedence over both.
  - `secret: true` hides the value from the runner. Never put credentials in `WORKFLOW.md`.
  - Reserved names: `data`, `execution`, `answers`, `submitValue`, `result`, `handoffs`.
- `mcp_servers`: the MCP servers its `mcp` components call (see MCP).
- `components`: what its stages run and offer, by name (see Components).
- `memory`: tables that keep their rows across executions (see Memory).
- `skills` maps IDs to skill declarations (see Skills and child plans).
- `channels` optionally maps audience IDs to objects with a `description`.
- `entry_points` maps IDs to the ways an execution can start. A plan without stages has none (see Skills, subagents and child plans).

### Entry points

Each entry requires `next` (the first stage) and a `description` of when to
start here. The description guides selection but grants no permission.
An optional `name`, such as `Every Monday`, is what a harness can show people
in place of the entry's ID.
A plan with stages needs at least one (`require-entry-point`).
Choose one start kind:

- `form` names a `ui-design` component without `with`, since there is no data yet (see UI designs and emails). Submission supplies `answers` and `submitValue`.
- Omit both `form` and `event` for direct invocation. A caller supplies initial
  data. Only here may `required_inputs` guide callers. A person or program may
  leave some out. An `agent` component that starts the plan supplies them
  all, in `with` or `input` (`require-sub-workflow-input`).
- `event` declares a `type` and its configuration. Harnesses advertise supported
  configurations and payload schemas and validate deliveries before starting.

| Event type | Configuration and delivery |
| --- | --- |
| `app` | The optional `messages` field is a nonempty description of which messages match. Omit it when no additional message criteria apply. The harness selects conversations, checks grants and supplies message and source context. |
| `webhook` | `payload` optionally gives a JSON Schema for the request body: a request whose body doesn't match it is refused and starts nothing, and where it lists `properties`, `returns` can read only those. JSON Schema allows other fields unless `additionalProperties` is false. Without `payload`, only the data keys in `returns` check the body. `ignore_when` optionally lists expressions for requests to accept without starting an execution, such as keep-alives and changes the plan doesn't act on. Each is one `${{ }}` that reads only `execution.event`, the request body, and gives true or false. A request is ignored when any of them is true. One that fails or gives anything else ignores nothing, so guard a field that some requests lack: `has(execution.event.comment) && …`. The harness verifies a request, then checks it against `ignore_when`, and only then validates its body against the `payload` schema, so a rule can read fields `payload` doesn't declare. Handshakes start nothing either. |
| `email` | Describe matching mail. The harness supplies the address, message fields and attachment handles. |
| `schedule` | `cron` and an IANA `timezone`. The payload includes `scheduled_at` (the occurrence) and `fired_at` (dispatch time). |

Every kind accepts `returns`. Evaluate all mappings against the same validated
input before stage one. Use `{ value: … }` for a literal, an expression for
a computed value or `{ append: … }` for a list addition. Missing required paths,
invalid values or writes to constants reject the entire assignment. Only
event mappings and `ignore_when` see `execution.event`. A data key named
`event` remains accessible as `event` or `data.event`. Map payload fields into
data for later stages.
The runner receives the start context on its first turn.

```yaml
entry_points:
  every-monday:
    description: Start each Monday morning.
    event: { type: schedule, cron: "0 9 * * 1", timezone: America/Los_Angeles }
    next: set-the-week # collects weekOf from the message
  new-order:
    description: Start when the shop sends an order.
    event:
      type: webhook
      payload:
        type: object
        properties:
          customer: { type: string }
          note: { type: string }
        required: [customer]
      ignore_when:
        - ${{ has(execution.event.test) && execution.event.test == true }}
    returns:
      customer: ${{ execution.event.customer }}
    next: check-the-order
```

## Stage frontmatter

A stage is a skill within the plan: its frontmatter is an Agent Skill's,
whose `name` is the stage's id and whose `description` says in a sentence what
the stage does, and these.

| Field | Meaning |
| --- | --- |
| `preconditions` | What must hold before a stage may be entered; see Preconditions. Not on a stage an entry point starts at |
| `collects` | Data keys that must be set before the stage can finish |
| `on_begin` | Components run as the stage begins, in order |
| `waits_for.any_of` | Nonempty map of alternative triggers, even for a single trigger |
| `notify` | Components that contact people after triggers are armed. Only a stage with `waits_for` has them, and it may wait without any. A notifier can call a subagent but cannot start a child plan |
| `channels` | Optional audience hints |
| `skills` | Ordered skill IDs |
| `mcp_servers` | Discovery permissions by server ID |
| `tools` | Components the runner may call, by their names. A `ui-design` here is one it may open with `render-ui` |
| `on_complete` | Components run as the stage finishes |
| `next` | A stage id, or `[{ to, when }]` for the runner to choose from; omit it on the last stage |

`when` is prose the runner judges. A rule the harness enforces goes in the
next stage's `preconditions`.

Every stage is on a route from an entry point (`no-unreachable-stage`) to a
last stage (`no-endless-loop`). Stages can loop, as long as one of them also
leads out.

### Handoffs and audiences

Each key under `any_of` names one trigger, with optional `returns`. A key is
letters, digits and underscores, starting with a letter, so that
`handoffs.<key>.url` can read it:

- `form` names a `ui-design` component (see UI designs and emails). The components in the
  stage's `notify`, `tools` and `on_complete` can read its link as
  `handoffs.<key>.url`. A `ui-design` cannot read `handoffs`, even in `tools`.
  The harness resolves recipients, checks access and
  renders the form. Once the wait closes the link takes no more answers; what
  it shows then is up to the harness, say the answer or how the execution is
  going.
- `reply_to` names a component in this stage's `notify`. The harness correlates
  the reply with the message that component sent.
- `timer` is a duration measured from arming the group.

In a later stage, an effect (`on_begin`, `notify` or `on_complete`) can read
the link only if every route to that stage passes through the stage that
opens the form. A tool can reference the link even if a route skips that
stage because the runner can skip the call.

When the runner opens a form of its own on the stage (`render-ui`), `notify`
runs again, and `handoffs.<key>.url` is that form's link.

A tool that reads the link can nudge someone who hasn't answered, say once a
`timer` resumes the stage. The link can still be read after the form is
answered.

The link is there from `notify` on, which runs after `on_begin`, and for every
component of a later stage. If the stage runs again, the link is the newest
form's.

```yaml
# WORKFLOW.md
components:
  nudge:
    type: script
    path: scripts/send_message.ts
    description: Reminds the approver.
    input:
      text: { type: string }
    with:
      text: "${{ 'Still waiting on you: ' + handoffs.approval.url }}"
  approve:
    type: ui-design
    path: ui/approve.tsx
---
# stages/approve.md
waits_for:
  any_of:
    approval: { form: approve }
    no_answer: { timer: 1 day }
notify: [ask-approver]
tools: [nudge]
```

A harness uses a stage's `channels` to compose views. Omission
means everyone with access, `[]` means unattended, and a list names relevant
audiences or decision makers. Without declarations, default to a shared view
and warn about undeclared names. These hints confer no access and impose no
delivery, content filtering or rendering rules, even on unattended stages.

## Preconditions

When the runner calls `complete-stage`, the harness runs the current stage's
`on_complete`, then checks the destination stage's preconditions before leaving
the current stage. A precondition can therefore need what `on_complete` sets. If
one doesn't hold, the execution stays on the current stage (see Lifecycle).

- `kind: expression` evaluates bare CEL over the data. Use `name` to identify
  the condition.
- `kind: child_output` is met once a child started by the `agent`
  component `from` has settled and delivered `key` to the parent. The
  condition is identified by `key`.

Both are checked before the stage begins, so an expression can't read data that
only this stage or a later one sets, and an earlier stage runs the component in
`from` (`no-precondition-on-later-data`), whose `returns` set `key`
(`no-precondition-on-unreturned-data`). An expression can read a key no stage
sets, which a caller may supply.

Conditions are required by default. If any unmet required condition has no
running child that could satisfy it, the transition is blocked. With
`required: false`, the runner may pass the condition's identifier in
`acknowledgedUnmetConditions` to proceed without it.

If the transition isn't blocked, the harness waits when a running child
could satisfy an unmet required condition or an unmet optional condition
the runner hasn't acknowledged. It waits for all children of the current
execution to settle. The runner resumes in the current stage with child
outcomes as `child-completed` or `child-failed` tool results
and calls `complete-stage` again. An unmet optional condition still needs
acknowledgment if the runner wants to proceed without it.

```yaml
# stages/approved.md
preconditions:
  - kind: expression
    name: approved
    expression: route == "approve_now" || decision == "approved"
```

## Components

A plan defines each action once, by name, under `components` in
`WORKFLOW.md`. A stage names the ones it runs as effects (`on_begin`,
`notify`, `on_complete`) and offers as tools (`tools`); a tool is called by
its component's name. Stages that name the same component run the same
thing. A child plan's stages name its own components.

A component goes in only one of `on_begin`, `notify`, `tools` and
`on_complete`, whichever stages list it, and a stage's effects list it once.
To offer an action as a tool and also run it as an effect, or to run it at two
points, define a component for each.

Tools, entry points and effects share one set of names. An effect runs under
its stage's name and its place, such as `compute-pi-on-begin-1` for the first
`on_begin` of `compute-pi`. A tool can't have an entry point's name, and
neither can have an effect's.

- `type`: what it is, with its own fields beside it:
  - `script`, with its `path` (see Scripts);
  - `request`, with `method`, `url` and `headers` (see Requests);
  - `email`, with its `path`, `to`, `subject` and optional `attachments`;
  - `agent`, with the child `skill`: a subagent or a child plan (see Skills, subagents and child plans);
  - `web`, with a harness-provided `tool` (`search` or `fetch`);
  - `mcp`, with a `server` and a `tool` (see MCP);
  - `custom-tool`, with a `tool` the harness knows by name (see Custom tools);
  - `sleep`, with its `duration` (see Sleep);
  - `ui-design`, with its `path` and optional `guidance` (see UI designs and emails).
- `description`: what it does; the runner reads a tool's to decide when to call it.
- `input`: JSON Schema per input.
- `output`: on a script, JSON Schema per output (see Scripts).
- `with`: values bound up front, each a whole input or a field inside an object
  input. On a tool call, the runner sees and fills in only what's left
  (partial application). No runner fills in an effect's, so bind every one
  through `with` (`no-unset-effect-input`).
  - `startTime.timeZone: ${{ timeZone }}` binds one field of `startTime` and
    leaves the others to the runner. Go deeper with more dots. Each step has to
    be under `properties` in the input's schema, so a list's items can't be
    bound. `with` can't bind an input whose own name has a dot.
  - `startTime: { … }` binds the whole input, with only the fields it gives.
    Don't bind an object both ways.
  - If an effect binds individual fields of an object, bind all of that
    object's required fields.
- `name`: what a harness can show people in place of its key, such as `Request approval`. Left out, they see the key. Everything that refers to it uses the key.
- `returns`: data keys set from `result`. An `agent` component's also says what its caller is told (see Skills, subagents and child plans). A key set to `{ append: … }` adds to a list instead. A script's `result` is its outputs. When a path of `result` isn't there, such as the first item of an empty list, its key is left as it was, the other keys are set, and the runner is told. An expression that computes from a missing value fails the action.
- `design`: an optional presentation hint (see Message designs).
- `retry`: total `attempts` and optional `delay` between attempts, after any
  failure. Left out, an action runs once, except that a script that crashes or
  runs out of time may run again, up to three times in all. It doesn't when it
  throws an error of its own, or when another script called it. A script that
  isn't safe to repeat needs `retry: { attempts: 1 }`.
- `on_failure` applies after retries. `halt` stops the execution and surfaces
  the error. `continue` returns the failure to the caller and allows progress.
  Left out, a failed effect halts and a failed tool call continues.
  A failed action commits no outputs and satisfies no missing requirement.
  Export effective policies when harness defaults differ. Preserve reporting
  preferences in deployment settings.

Only a stage's `tools` can name a sleep, and only an entry point, a wait or a
stage's `tools` can name a `ui-design`. Preserve unfamiliar component types
and fields when editing. A harness must report unsupported features before
running a plan that requires them.

```yaml
# WORKFLOW.md
components:
  compute-pi:
    type: script
    path: scripts/pi.ts
    input:
      digits: { type: integer, minimum: 1, description: How many decimal places. }
      groupSize: { type: integer }
    output:
      piDigits: { type: string }
    with:
      groupSize: 10            # the runner sees only `digits`
    returns:
      piDigits: ${{ result.piDigits }}
---
# stages/compute-pi.md
tools: [compute-pi]
```

### Web tools

A `web` component works without a host. `search` takes a string `query` and
returns `{ results: [{ title, url, snippet }] }`. `fetch` takes a string `url`
and returns `{ url, text }` with the final URL. All fields are strings except
the results list and its objects. `cache` defaults to `false`. A duration permits
reuse of a successful result for identical inputs and access scope up to that age.

### Message designs

A component can supply a `design`: a template for what it sends, such as a
chat message. A screen a person opens is a `ui-design` component instead (see
UI designs and emails). A design's `type` can be any name, with any fields. A
harness advertises the types it renders, and keeps the others as written. It
may include a `name` and a `description` of when to use it. By convention, a
Slack message is:

| `type` | Fields |
| --- | --- |
| `slack_message` | `text`: the message, in standard markdown. `surface`: `message` (the default) or `canvas`. `notes`: what else to know when filling it in |

```yaml
components:
  send-reminder:
    type: mcp
    server: chat
    tool: post_message
    input:
      text: { type: string }
    with:
      channel: ${{ channelId }}
    design:
      type: slack_message
      name: Meeting reminder
      text: |
        **{{title}}** starts at {{time}}.
```

A harness gives the runner the design along with the tool. The runner writes
the text itself, with a value in place of each `{{placeholder}}`. A design
isn't an expression: nothing in it is evaluated, and `${{amount}}` in one is a
dollar sign and a placeholder. A design is a hint: one for an input the runner
doesn't see, such as an input bound in `with`, has no effect. The harness
controls presentation.

### Configuration

Put one `configuration.yml` beside the top-level `SKILL.md`. It has two
sections, both optional: `values` and `harness`. Omit the file if both are empty.

```yaml
values:
  api_key: "[redacted]"
  max_retries: 5
  skills/tally/limit: 10
harness:
  some_setting: anything
```

#### Values

`values` holds constants, secrets and overrides. Use the key names from `data`.
Prefix a child key with its path, for example `skills/tally/limit`.

For example, a mutable `max_retries` with `default: 3` starts at 5 with
this file. An execution that supplies 2 starts at 2. Removing the override
restores 3 for future executions. A configured value remains replaceable
during execution under the same rules as a default.

Every constant needs a configured value. Remove its declaration and entry
together. Secret values belong only in configuration.

An editor shows each secret as `"[redacted]"`. Leave that string in place
to keep the stored secret for the same key, or replace it to change the
secret. It cannot initialize a new secret. For non-secret keys the string
is ordinary data. Files with actual credentials must stay private.

#### Harness settings

`harness` holds settings that belong to the harness, not to the format. The
harness defines their names and what they hold. This format gives them no
meaning, and nothing in them is evaluated. Prefix a child's setting with its
path, as in `values`. A setting's own name can't contain `/`.

A tool that edits the files keeps every setting, including ones it doesn't
know. A harness that can't keep a setting refuses the plan and names the
setting. Don't put secrets here: an editor shows these settings as they are.

### When data is available

A direct reference such as `${{ key }}` requires `key` to be set on every path
to the point where the reference is evaluated. This applies to `with`, an
email's `to` and `subject`, a request's headers, and form bindings,
including when the reference appears inside text. A component's references are checked where each stage runs it.
The validator names this rule `no-unset-data`. A harness may show a break as
a warning where it only reads a plan, so that its author can open and fix it.

- A constant or a key with a default is set at the start. Use a null default
  when a key may otherwise stay unset.
- At stage entry, keys guaranteed by all incoming entry mappings or earlier stages and by required
  `child_output` preconditions are available. Each `on_begin` effect can
  also read keys returned by earlier effects in that list.
- Triggers arm after `on_begin`. Notifiers run before the runner's turn.
- During the turn and in `on_complete`, count the stage's `collects` and
  only the keys every trigger returns. Collect a key before calling a tool
  that reads it.

This check covers the order things run in, not whether they succeed: an
effect's `returns` count whatever its `on_failure` says. At runtime,
`collects` is the contract: a stage can't finish while one of its keys is
missing. Collect what later stages rely on.

Tool returns give no guarantee, since the runner may not call the tool.
Nonblocking child returns count when a required precondition guarantees the
key. An entry point's `required_inputs` also gives no guarantee. Compound expressions such as
`${{ a ? b : c }}` are outside the direct-reference check.

## Skills, subagents and child plans

Each named skill is a standard Agent Skill at `skills/<name>/SKILL.md`.
Its `name` matches its folder. In `WORKFLOW.md`, each skill declaration
requires a `path` to its `SKILL.md`. Optional `how_it_runs` describes timing
without scheduling anything.

A skill whose `SKILL.md` sets `metadata.workflow: WORKFLOW.md` is also a
plan of its own, a child: its folder, `skills/<name>/`, holds a `WORKFLOW.md` beside the
skill and has the same layout as the top plan's.

A skill runs in one of three ways:

- **In a stage.** A stage lists skill IDs in `skills`, in display order. The
  runner follows the skill in the execution's own conversation, with the
  stage's tools and the execution's data.
- **As a subagent.** When the child's `WORKFLOW.md` has no stages, an `agent`
  component naming the skill starts a subagent: a runner in a new conversation
  that follows the skill, with every one of the child's components as a tool.
  Its `data` is what it's given and what it hands back, and its `model` is the
  one its runner should use. It can't complete until it has set every key the
  calling component's `returns` lists or reads from `result`; give a key it may leave
  unset a `default`, such as `null`. It has no entry points. It can
  call its tools as often as it needs, and ends with `complete-stage`, but it
  can't pause, since its caller is waiting for it: it doesn't get `render-ui`,
  can't sleep, and starts only subagents, which it waits for.
- **As a child plan.** When the child's `WORKFLOW.md` has stages, the
  component starts it at the first invoked entry point it lists. The child has
  its own data, components, stages and assets, and can wait on people.

An `agent` component names the skill by key in `skill`. The component's
inputs and `with` values become the child's initial data.

- As a tool, each call starts one execution. Calling it once per person fans out, and the calls run in parallel.
- By default (`blocking: true`) the call waits for completion or timeout, and mapped results are available in the same stage. With `blocking: false` the parent continues immediately; that's how a tool fans out.
- At `timeout`, request cancellation, merge available mapped partial results once, close the join and report the timeout. Don't wait for cancellation or accept late writes, even if cancellation fails. External effects remain and required preconditions still apply.
- A child plan that fails, is stopped or times out still hands back the data it had set: each entry of `returns` whose keys of `result` it had all set runs. The others, and entries that read nothing from `result`, are skipped. This is the exception to failed actions committing no outputs. The parent is told that it failed.
- When a child finishes, its `returns` run with the child's data as `result`. Use `append` to collect one entry per child.
- `returns` says what the caller gets back when the child finishes, for both kinds of child. List keys to tell the caller those values, or use `"*"` for every value the child set. Use a map to also save values in the caller's data. A list can mix all three. Without `returns`, the caller is told only that the child finished.

  | `returns` | Saved in the caller's data | Told to the caller |
  | --- | --- | --- |
  | `{ summary: "${{ result.summary }}" }` | what the map reads | the same |
  | `[passed, reason]`: keys of the child's data | nothing | those keys |
  | `"*"`, with its quotes | nothing | every value the child set |
  | `["*", { summary: "${{ result.summary }}" }]` | what the map reads | every value the child set |

  A child's secret is never told, and a list can't name one (`no-secret-in-returns`). Every value the child set means those that differ from what it was given and from their defaults. When a stage effect starts a subagent, no runner called it, so don't count on the stage's runner being told: map whatever the stage needs. Other components' runners see the whole result, so their `returns` is only a map.
- Two child plans on one stage can't set the same key unless both `append` to it (`no-conflicting-returns`).
- A later stage can use preconditions to wait for child results, naming the component in `from`.
- An effect can start one too, once each time it runs.

A subagent, called and waited for:

```yaml
# skills/summarize-thread/WORKFLOW.md: no stages, so a subagent
name: summarize-thread
description: Summarizes a support thread in two sentences.
data:
  threadUrl: { type: string, format: uri }
  summary: { type: string }
components:
  fetch-thread: { type: web, tool: fetch }
---
# WORKFLOW.md
skills:
  summarize-thread: { path: skills/summarize-thread/SKILL.md }
components:
  summarize-thread:
    type: agent
    skill: summarize-thread
    input:
      threadUrl: { type: string, format: uri }
    returns:
      summary: ${{ result.summary }}
```

A child plan per attendee, joined by a precondition:

```yaml
# WORKFLOW.md
skills:
  ask-attendee: { path: skills/ask-attendee/SKILL.md }
components:
  ask-attendee:
    type: agent
    skill: ask-attendee
    blocking: false
    input:
      attendeeEmail: { type: string, format: email }
    with:
      dateOptions: ${{ dateOptions }}
    returns:
      responses:
        append: '${{ {"attendee": result.attendeeEmail, "dates": result.availableDates} }}'
---
# stages/invite.md
tools: [ask-attendee]
next: pick-a-date
---
# stages/pick-a-date.md
preconditions:
  - kind: expression
    name: everyone-answered
    expression: size(responses) == size(invitees)
    required: false
```

## Lifecycle

1. **Begin** by running `on_begin`, arming all alternatives together, then dispatching `notify` once.
2. **Wait** if there are triggers. The first accepted event wins. Commit only its `returns`, expose its key and payload to the runner and close all alternatives. Late responses cannot start another execution. A timer resumes the stage without completing it and closes only itself: until the stage completes, a response to another alternative still reaches the runner.
3. **Continue:** the runner takes a turn with the stage's tools and the three every stage has (see The runner's tools), and ends every stage with `complete-stage`. `complete-stage` is refused, before `on_complete` runs, when the chosen stage can't follow this one, or when `collects` lacks something that no `on_complete` component can set.
4. **Complete:** run `on_complete`, then check that everything in `collects` is set and that the next stage's preconditions hold. If so, close the stage's handoffs, then begin the next stage, or finish the execution and hand its data to the parent. If not, the execution stays on the stage and the runner is told why. When it calls `complete-stage` again, the `on_complete` components that succeeded don't run again, and the ones that failed do.

A harness saves state after every step and resumes running executions when it
restarts. Effects can run again after a crash, so they must be safe to repeat.

A schedule starts executions while the harness is running. A harness that
wasn't running when a schedule came due, once or several times, starts one
execution when it next runs, for the latest time it missed. Skip occurrences before activation or while disabled.

A model runner keeps one conversation per execution, across its stages, and
each turn continues it.

### The runner's tools

Every turn has these beside the stage's own `tools`, which can't take their
names, or `write-file`, `fail-execution`, `show-artifact` or
`sleep-until-sub-workflows-complete`, which a harness can add:

| Tool | What it does |
| --- | --- |
| `collect-data` | Sets data keys. It can't set a constant (`constant: true`) or a secret, and replaces a value already collected only with `overwrite: true` |
| `complete-stage` | Ends the stage. With a `next` list, it takes the `next` stage the runner chose; it takes `acknowledgedUnmetConditions` to enter a stage whose optional preconditions are unmet |
| `render-ui` | Shows a person a form: a `ui-design` the stage's `tools` list, by its name as `design`, or one the runner writes, as one `<Form>` `source` (see UI designs and emails). It opens as a handoff, and the runner continues once it's answered, with the answer as the call's result |
| `read-file` | Reads or queries a resource by its URI: the resource as it is, what a CEL expression over it gives, or the result rows of a SQL SELECT over it. A harness lists the URIs it offers in the tool's description |

### Sleep

A stage's tools can include a sleep: the runner calls it to end its turn and
gets the stage again later to check on something slow, like a job it started,
and report as it goes. `sleep` is a
duration such as `15 minutes`, or `{ max: … }` to let the runner pick each
time, up to 30 days; units run from `second` to `week`. The execution waits
until then; a form answered during the sleep wakes the stage early. A sleep
that came due while the harness wasn't running wakes when it next runs.
The sleep's result tells a client runner when the stage comes back. Whether the
runner resumes automatically depends on the harness and the client.

```yaml
# WORKFLOW.md
components:
  check-later:
    type: sleep
    duration: { max: 1 hour }
    description: Waits before checking on the update again.
---
# stages/watch.md
tools: [check-later]
```

## Expressions

- `${{ cel }}`, using [CEL](https://cel.dev).
- A value that is one expression keeps its type; expressions inside text are interpolated.
- Quote a YAML value whose expression has `: ` (a ternary or a map) or ` #`: `'${{ a ? b : c }}'`. In `{ }`, quote any text with a comma: `{ type: string, description: "The amount, before tax." }`.
- In scope:
  - every data key, as `total` or `data.total`, plus `execution.id`. `data` reads a key whose name CEL keeps for itself (`data.type`) or that isn't a plain word (`data["unit.name"]`), and tells whether one is set: `has(data.total)`;
  - `answers` (every question, `""` when blank) and `submitValue` in entry and trigger form `returns`;
  - `result` in action, reply and timer `returns`;
  - `handoffs.<key>.url` in `notify`, `tools` and `on_complete`, and in later
    stages' `on_begin`. Effects require the form on every route. A `ui-design`
    cannot read the link (see Handoffs and audiences);
  - in a request's header text, the data;
  - `inputs.<name>` in an email's `subject`: one of the email's own inputs, bound in `with` or written by the runner.
- Data is JSON, whose numbers are decimals in CEL. `+ - * / %` take a whole number and a decimal together, so `count * 10` works.

A harness evaluates standard CEL plus the following, in preconditions as well as
in `${{ }}`:

| Expression | Gives |
| --- | --- |
| `sum(list)` | The total of a list of numbers, 0 when it's empty |
| `avg(list)`, `min(list)`, `max(list)` | The average, lowest or highest of a list of numbers, `null` when it's empty |
| `keys(map)` | The map's keys, as a list |
| `list.slice(from)`, `list.slice(from, to)` | The items from one index up to, but not including, another. A negative index counts from the end. Text has it too |
| `text.includes(part)`, `list.includes(item)` | Whether it's there |
| `text.toLowerCase()`, `text.toUpperCase()` | The text in that case |
| `list.some(x, test)`, `list.every(x, test)` | The same as CEL's `exists` and `all` |
| `list.find(x, test)` | The first item that passes, or `null` |
| `{name: value}` | A map whose key is the text `name`, as `{"name": value}` is. A variable that the expression itself declares, like `x` in `list.map(x, {x: 1})`, is read instead |

A key that only some of a list's items have reads as `null` for the rest, and so
does anything read through it: `events.map(e, e.place.city)`. A key that no item
has is an error, and so is one missing from a single value, such as
`events[1].place`.

## UI designs and emails

A `ui-design` component's `path` and an `email` component's `path` are each a JSX
file the harness draws, as is `render-ui`'s source: a UI design as a screen a
person opens, an email as a message body. Which tags they may use is up to the harness.
This format fixes only what a plan passes in and reads back:

- A source is given its component's `with` values as its data.
- An entry point or a wait shows a UI design as its `form`, which someone
  submits. It asks questions and offers one or more submit buttons. The runner
  interprets a submission in the context of the form and the stage's
  guidance, and the harness can choose how to present it to the runner. In a
  declarative form's `returns`, which go on the entry point or the wait that
  shows it, expressions can look up answers by question, and the chosen
  button's value is available as `submitValue`.
- A UI design is shown exactly as written, unless its component has `guidance`. Then
  an agent tailors it to the execution before someone sees it, following the
  guidance: what to add, fill in or reword. A UI design has `with` or `guidance`,
  not both, and one with `guidance` needs a stage that waits for it or lists it
  in `tools`: an entry point always shows one as written. For different
  guidance on two stages, define two components with the same `path`.
- A stage's `tools` can list UI designs for the runner to open when its guidance
  calls for one: a review partway through its work, or one of several
  follow-ups. The runner opens one with `render-ui`. One with `guidance` it
  tailors itself, passing the result as `source`. It sets data from the
  answers with `collect-data`. A stage's `tools` can't list one that its
  `waits_for`, or an entry point that leads to it, already shows.
- An email's `to` accepts one address or expression, or a nonempty list of them. Its
  `subject` can read the values its source is given, as `${{ inputs.<name> }}`.
- An email's optional `attachments` are the files sent with it, as file handles or
  `https:` URLs.

```yaml
# WORKFLOW.md
components:
  approve-expense:
    type: ui-design
    path: ui/approve-expense.tsx
    with:
      amount: ${{ amount }}
  daily-check-in:
    type: ui-design
    path: ui/daily-check-in.tsx
    guidance: |
      Above the questions, show what they planned yesterday. Keep every
      question as it is.
---
# stages/check-in.md
waits_for:
  any_of:
    check_in: { form: daily-check-in }
```

## Scripts

A script is TypeScript run as top-level code, with no function to export. Its
component lists what it takes and gives, each as a JSON Schema: every input
under `input` and every output under `output`. The script declares the same
ones with their TypeScript types, so that an editor can check its code:

- Each input is a `declare const`. The harness sets it, already checked
  against its schema, from `with` or the runner.
- Each output is an exported top-level variable. The action's `result` is
  those variables, and one the script doesn't set fails the action.

```yaml
# WORKFLOW.md
components:
  compute-pi:
    type: script
    path: scripts/pi.ts
    input:
      digits: { type: integer, minimum: 1, description: How many decimal places. }
      groupSize: { type: integer }
    output:
      piDigits: { type: string }
```

```ts
// scripts/pi.ts
declare const digits: number;
declare const groupSize: number;

export const piDigits: string = computePi(digits, groupSize);
```

A plan doesn't load when one side lists an input or output that the other
doesn't, or when a type isn't the one the schema implies. The types are
`string`, `number`, `boolean`, `null`, `unknown`, literals, arrays,
`Record<string, …>`, object types and unions of them. An integer is a `number`,
`{}` is `unknown`, and a property that isn't in `required` is optional (`?`).
Descriptions, and rules a type can't say such as `minimum`, `format` or
`additionalProperties: false`, are only in the schema. Where a type can't say
the schema's shape, as with `allOf` or `$ref`, any of these types will do.

A script calls only its declared `tools` with `await tools.call(name, input)`.
This list is independent of runner access. It can include components,
`collect-data` (`{ data: [{ key, value }], overwrite? }`) and
`complete-stage` (`{ nextStageStableId }`, null to end the execution). A script
tool answers `{ success, message, output }`. A script reads and writes files and
memory tables through `files` and `memory`, below. It can also list `read-file`
and `write-file`, but what those take and return there is up to the harness, so
such a script may not run on another.

- `collect-data` checks each key on its own: declared, not a constant or a
  secret, fitting its schema, and not collected already unless `overwrite`
  is set, the value is the same, or it replaces the key's default. It saves
  the keys that pass and answers with their names in `savedKeys` and the
  others' `errors`.
- `complete-stage` returns `{ success: false, error }` when the stage can't
  complete that way: a form still open, or a next stage it can't take.
  Otherwise the script ends there, with the outputs it has set. Once the
  action ends and its outputs are saved, the stage completes as it does for
  the runner (see Lifecycle), and, for a script in `on_begin`, only if nothing
  in `on_begin` failed. If not, the runner
  gets the stage back with the reason.
- A call that fails throws, and so does a `collect-data` that saves
  nothing.

Use logical stage and component IDs in scripts. The harness resolves them.
`dependencies` maps the npm packages it imports to versions, as `package.json`
does; a harness may refuse a version that isn't from the npm registry, such as
a URL or a git repo. `system_packages` lists the command-line tools it runs, by
package name, like `[ffmpeg]`; a harness refuses one it can't provide.
`timeout` bounds runtime, in whole minutes up to 30.

`globals` lists what else a script uses that its harness defines, such as a web
browser. The format doesn't say what a global offers. The script declares the
parts it needs, with their types:

```yaml
components:
  read-headline:
    type: script
    path: scripts/read-headline.ts
    globals: [browser]
    output:
      headline: { type: string }
```

```ts
// scripts/read-headline.ts
declare const browser: {
  createSession(): Promise<unknown>;
  navigate(url: string): Promise<unknown>;
  getText(selector: string): Promise<string>;
};

await browser.createSession();
await browser.navigate("https://example.com");
export const headline: string = await browser.getText("h1");
```

The format defines three globals itself, which `globals` doesn't list: `data` and
`files`, below, and `memory` (see Memory). A harness provides them as defined, and can add
to them. A script that uses such an addition declares it with
`declare const memory: Memory & { search(text: string): Promise<unknown[]> };`.
An input with the name of one hides it.

Give a script its values with `with` and save its results with `returns`: then
`WORKFLOW.md` shows what it reads and sets. `data` is for the rest, such as a
large value only some runs need, or progress to save before the script ends:

```ts
interface Data {
  /** The key's current value: null if nothing has set it and its default is null. */
  get<Key extends keyof DataValues>(key: Key): Promise<DataValues[Key]>;
  /** Sets the key. Throws if the value doesn't fit its schema, or if it already has one and `overwrite` isn't true. */
  set<Key extends keyof SettableDataValues>(key: Key, value: SettableDataValues[Key], options?: { overwrite?: boolean }): Promise<void>;
}
```

`DataValues` has the type of each key under `data`, and `SettableDataValues` of
each one that isn't a constant. Neither has the secrets, which a script gets as
inputs.

```ts
const orders = await data.get("orders");
for (const [index, order] of orders.entries()) {
  await ship(order);
  await data.set("shippedCount", index + 1, { overwrite: true });
}
```

Write each key out, in a direct call as here, so that a plan can be checked
without running it. A key the script reads must be set on every route to the
stage, or have a default, as for `${{ orders }}`. Setting a key here
doesn't count as setting it for a later stage, since the script may not get to
that line. Use `returns` for that, or list the key in the stage's `collects`.

`files` reads and saves files. A key with `as_file: true` holds a handle, not the
file itself:

```ts
/** A reference to a stored file, which is what an `as_file` key holds. Pass it to `files.read` for the contents. Its format depends on the harness, so don't parse it. */
type FileHandle = string;

interface Files {
  read(file: FileHandle): Promise<File>;
  save(file: File): Promise<FileHandle>;
}
```

`File` is the standard one, with a `name`, a `type` and its bytes, which `read`
gives as they were stored. Here `invoice` is an input, and `returns` sets an
`as_file` key from `summary`:

```ts
declare const invoice: string;

const file = await files.read(invoice);
const text = `${file.name} has ${file.size} bytes`;
export const summary: string = await files.save(
  new File([text], "summary.txt", { type: "text/plain" }),
);
```

Pass a handle on as it is. Both calls throw when they can't do it, such as for a
file over the harness's size limit. A harness that can't store files refuses an
`as_file` key and a script that uses `files`.

A harness refuses a global it doesn't provide, and one that doesn't fit what the
script declares. A script that declares nothing for a global gets the harness's
own, and may not run on another.

A harness sandboxes scripts. A script reads only its plan's folder and a
temp folder, writes only the temp folder, gets none of the harness's
environment and no credentials, and reaches only the domains its component
lists under `network`, none by default. A service that needs a credential
is called with a request or an MCP tool.

```yaml
components:
  fetch-rates:
    type: script
    path: scripts/fetch-rates.ts
    network: [api.example.com, "*.example.org"]
    output:
      rates: { type: object }
```

Each entry is a domain without a scheme, port or path. `*.example.org` covers
its subdomains but not `example.org` itself, and `"*"` alone covers every
domain. List the domains a script needs; use `"*"` only when they aren't known
ahead of time. A harness refuses a list it can't support, and says so if it
doesn't hold scripts to it.

`unsandboxed: true` on a script runs it on the user's computer as
them instead: their files, network and command-line tools, with their home
folder but not the harness's keys. Use it for work only the user's own
machine can do, like starting a coding agent in a repo. A harness should show
the user which actions run this way.

```yaml
components:
  start-update:
    type: script
    path: scripts/start-update.ts
    unsandboxed: true
```

## Credentials

A plan doesn't hold credentials, or say how they're set up: whose
account to use differs for each person who runs it. A request's header
names one as `{ connection: <name> }`, and the harness supplies it. When no
connection fits, the header can read a data key declared `secret: true`, as in
`Bearer ${{ webhookToken }}`. A header's fixed text is part of the plan, for
anyone who can read it, so it never holds a secret. How a
harness is given credentials, and where it lets each be sent, is the
harness's own configuration, outside this format. Keep shared binding names intact. Account identity, endpoints, transport,
credentials, memory rows, activation and in-flight state stay outside the folder.
Allow editing without configured bindings.
Preserve unsupported events, designs and other features, explain limitations
and block activation until required capabilities and bindings are available.
Reject a lossy save with the file and field path.

## Requests

A `request` component sends an HTTP request:

- `method`: `GET`, `POST` (the default), `PUT`, `PATCH` or `DELETE`.
- `url`: where to send it. A `:name` at the start of a path segment is
  filled from the input or `with` of that name; what follows it, like
  `:batchUpdate` in `/:id:batchUpdate`, stays as written. A query parameter's
  whole value can be a `:name` too, as in `?assignee=:assigneeGid`. A name
  holds letters, digits, `_` and `-`, and starts with a letter or `_`.
- `headers`: text, which may hold `${{ }}` expressions, or a credential the
  harness supplies (see Credentials).
- `destination` optionally selects the URL origin from a named `input`. Require
  an exact match in `origins` (HTTPS only). Keep the path and query from `url`.
  Exclude the selector from the body and query.
- `body_schema` validates body fields.
- `body_type`: `json` (the default) or `multipart`, which sends the body as a
  form with a part for each input. `files` lists the inputs sent as files, each a
  file handle or a list of them.
- `response_type` is a JSON Schema hint. Only `response_schema` enforces
  validation of the response body before mappings run.

Every value a `:name` takes is URL-encoded. A path input needs a value, which
can fill only its own segment of the path. The action fails if the value would
change the rest of the path. For example, with `/projects/:id/tasks`, an `id` of
`..` would send the request to `/tasks`, so the action fails.

A query parameter is left out when its input is null or has no value, and
repeated for each item of a list. So the runner may leave out an input that the
URL names only in its query.

Inputs the URL doesn't name go in the body, as JSON by default. A `GET` or `DELETE` has no
body, so its URL names every input. When a request has a JSON body but no
`body_schema`, and no `input` for the body, the runner may put any fields in it. `result` is `{ status, headers, body }`,
with the body parsed when it's JSON. A response outside 2xx fails the action.

```yaml
components:
  open-issues:
    type: request
    method: GET
    url: https://api.github.com/repos/:owner/:repo/issues?state=:state&per_page=50
    headers:
      Authorization: { connection: github }
    description: Lists the repo's open issues.
    input:
      state: { type: string, enum: [open, closed] }
    with:
      owner: acme
      repo: app
    returns:
      issues: ${{ result.body }}
```

## MCP

A plan lists the MCP servers it expects under `mcp_servers` in
`WORKFLOW.md`, by name: each one's `url`, which names the service, and a
`description`. It says which service, not how to reach it or whose account
to use: a harness may call the server itself with the user's credentials,
or a host may reach it through a connector its user already signed in to.
A child plan uses its own servers and the top plan's. For work that
needs the user's computer, use an unsandboxed script.

For discovery, a stage's `mcp_servers` names each server it can use. Set
`tools` to `all` or an explicit list (empty permits none). Optional `guidance`
maps tool names to instructions. Discovery applies only to that stage.

An `mcp` component calls one `tool` on a `server`, with its input as the
tool's arguments. `input`, `with` and `returns` work as for a child plan. `result`
is the tool's structured content, else its text, parsed when it's JSON. A
result with neither, such as one that is only images or files, fails the
action, and so does a tool's error result.

```yaml
# WORKFLOW.md
mcp_servers:
  github:
    url: https://api.githubcopilot.com/mcp/
    description: GitHub, for the repo's issues
components:
  find-issues:
    type: mcp
    server: github
    tool: search_issues
    input:
      query: { type: string }
    returns:
      issues: ${{ result }}
---
# stages/triage.md
tools: [find-issues]
```

A harness may provide MCP servers of its own, under names it reserves. A
plan calls their tools without listing them, can't list a server of its
own under one of those names, and runs only on harnesses that provide them.

### Tool contracts

A server can record the interface of each tool the plan calls, so that
whatever carries out a call can be checked against what the plan
expects: the harness calling the server, or a host calling through a
connector its user already signed in to (see Hosts).

```yaml
mcp_servers:
  tracker:
    url: https://tracker.example/mcp
    tools:
      create_ticket:
        inputSchema:
          type: object
          properties:
            project: { type: string }
            text: { type: string }
          required: [project, text]
          additionalProperties: false
        outputSchema:           # optional when the provider supplies none
          type: object
          properties:
            id: { type: string }
          required: [id]
      add_comment:
        inputSchema:
          type: object
          properties:
            ticket: { type: string }
            text: { type: string }
          required: [ticket, text]
          additionalProperties: false
        outputSchema:
          type: object
          properties:
            id: { type: string }
          required: [id]
```

`tools` holds each tool's `inputSchema`, and its `outputSchema` when it
declares one. A server that records them is called only on those tools.
Before a call, whatever makes it compares the tool it found with the
recorded interface, and refuses a tool that differs. The comparison ignores
descriptions, titles and examples, and the order of lists such as `required`
and `enum`. When the provider declares an output schema, the result must
match it.

## Memory

`memory` in `WORKFLOW.md` declares tables a plan keeps across its
executions, for state one execution leaves for the next: a ledger of records
already handled, a running log, a tally, or decisions on cases the stages
didn't anticipate. Most plans need none. Each table has:

- `description`: what it holds, and when the runner reads it or writes to it.
  The runner sees it beside each directly accessible table on every stage.
- `schema`: optional JSON Schema for one row. Every row written must match it.
- `runner_access` controls direct access by the runner. `append-only` (the default)
  allows reads and appends. `read-write` also allows updates and deletes.
  `script-only` blocks all direct reads and writes, including SQL joins.
  Scripts have full access in every mode. Use `script-only` when a script
  should decide which rows to return or change. Keep the access checks in
  the script and return only the data the runner may see.

A table's name is letters, digits and underscores, and not a SQL keyword
like `order`. A child plan declares the tables it uses; they're the same
tables as its parent's of that name, so it declares them with the same
`runner_access` and `schema`. Row keys that differ only in case are one
column to SQL, so a row can't add `PrId` to a table with `prId`.

```yaml
memory:
  reminded:
    description: PRs already reminded about, one row per PR. Append a row once its reminder is sent.
    schema:
      type: object
      properties:
        prId: { type: string }
        remindedAt: { type: string }
      required: [prId]
```

The runner reaches the tables through two tools, `read-file` and
`write-file`, whose names a stage's own tools can't take. Each harness has its
own URIs for the list of accessible tables and for each table, and tells the
runner what they are:

- `read-file` on the list: `mode: "raw"` returns each table's name, columns and
  row count, and `mode: "sql"` runs a SQLite SELECT over all of them and
  returns only the result rows; `rowid` is a row's stable id, increasing with
  insertion. On one table, `mode: "raw"` returns its rows.
- `write-file` with `memory-append-rows`. For a `read-write` table, also
  `memory-delete-rows` and `memory-update-rows`, which change the rows a
  SQLite `where` matches, and only when it matches `expectedRowCount` rows.

Keep rows small, a key and a time rather than the record: a table holds at
most 50,000 rows of up to 64 KB each. A table that grows on every execution
shouldn't be read whole: give the stage the exact query that reduces it, like
`WITH fetched(id) AS (VALUES ('12'), ('15')) SELECT id FROM fetched WHERE id NOT IN (SELECT prId FROM reminded)`.
Append a record once it's handled, not when it's picked, so a failed
execution doesn't mark it done.

A runner's query can only read tables it can access directly.

A script has the tables of its plan in `memory`, each under its name, with
rows typed as its `schema` says, or as `Record<string, unknown>` without one:

```ts
interface MemoryTable<Row> {
  /** Every row, oldest first. */
  rows(): Promise<Row[]>;
  append(rows: Row[]): Promise<void>;
  /** Changes every row matching `where`, a SQLite condition like "id = '12'". Throws, changing nothing, if `expectedRows` isn't how many match. */
  update(change: { where: string; set: Partial<Row>; expectedRows: number }): Promise<void>;
  /** Deletes every row matching `where`, with the same check. */
  delete(match: { where: string; expectedRows: number }): Promise<void>;
}
```

`memory.query(sql)` returns the rows a SQLite SELECT over the tables gives, so
a table named `query` is reached only that way. The script gives their type, and
nothing checks it against the query.

```ts
await memory.reminded.append([{ prId: "12", remindedAt: "2026-01-05" }]);
const seen = await memory.query<{ prId: string }>("SELECT prId FROM reminded");

const where = "remindedAt < '2026-01-01'";
const [old] = await memory.query<{ n: number }>(
  `SELECT count(*) AS n FROM reminded WHERE ${where}`,
);
await memory.reminded.delete({ where, expectedRows: old?.n ?? 0 });
```

`where` is as for the runner's tools. A script can delete and update the rows of
any declared table, whatever its `runner_access`. A value in a row it writes is a
string, a number, a boolean or null.

## Custom tools

A `custom-tool` component calls a tool the format doesn't define, such as a
shell or a browser. `tool` is a name the harness knows it by. The format says
nothing of what the tool takes or returns: that is between the plan and the
harnesses it runs on. A harness that knows no tool by that name reports the
component unsupported.

With no `input`, the tool's own inputs apply. A plan can declare the ones
the runner may give under `input`, and fix others under `with`, as for other
actions. A harness can take fields of its own beside these.

A harness that restricts its runner lets it use the tool only in the stages
that offer it.

## Hosts

When the runner is a host's own agent, the host can carry out a stage's
actions with its own tools: the connectors its user already signed in to,
and tools built into it. The harness still keeps the execution's state and
holds the host to the stage: which tools it may call, and with which
arguments.

How a harness and a host talk is theirs to define. The format has two
things for it.

### MCP components on a host's connector

An `mcp` component on a server that records its tools can run through the
host's connector to the service at the server's `url`, matched to the
recorded `tools`. Use `input` to describe arguments the runner can supply on
a tool call. Use `with` to supply constants or expressions, including all
required arguments for effects. The host must pass each bound argument exactly as specified.

### Passing results between calls

Use `returns` to save a value under a declared data key. A later action can
bind that key to an input with `with`.

```yaml
# WORKFLOW.md
data:
  ticketId: { type: string }
  commentId: { type: string }
components:
  create:
    type: mcp
    server: tracker
    tool: create_ticket
    input:
      text: { type: string }
    with:
      project: ENG
    returns:
      ticketId: ${{ result.id }}
  comment:
    type: mcp
    server: tracker
    tool: add_comment
    input:
      text: { type: string }
    with:
      ticket: ${{ ticketId }}
    returns:
      commentId: ${{ result.id }}
---
# stages/create-ticket.md
collects: [ticketId]
tools: [create]
next: comment
---
# stages/comment.md
tools: [comment]
```

The first call saves the ticket ID for the second call to use. The runner
supplies only `text` for each call.

Where a harness enforces a host's calls, the runner's `collect-data` can't
overwrite keys set by `returns`.
