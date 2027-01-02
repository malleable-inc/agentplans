# Agent Plans specification (draft 1)

An Agent Plan is a folder that describes a process an agent can follow.
Write the process in `SKILL.md` as an [Agent Skill](https://agentskills.io)
so an agent can follow it in one conversation without an engine.
Put the rules the Agent Plans engine enforces in `WORKFLOW.md` and the stage
files. The engine saves progress and resumes the execution when people respond.

## Layout

```
team-offsite/
  SKILL.md                     # Agent Skill with metadata.workflow set to WORKFLOW.md
  WORKFLOW.md                  # data, MCP servers, components and entry points, in frontmatter
  ui/plan-offsite.tsx          # form
  emails/date-picked.tsx
  stages/
    invite.md                  # one file per stage
    pick-a-date.md
  skills/
    ask-attendee/              # child Agent Plan
      SKILL.md                 # points to the child’s WORKFLOW.md
      WORKFLOW.md
      ui/availability.tsx
      emails/ask.tsx
      stages/ask.md
```

Paths start at the folder containing `WORKFLOW.md`. The example Agent Plan
is named `team-offsite`. The YAML examples below show file fragments.
A `---` between fragments separates files.

## Terms

- An **execution** follows an Agent Plan from an entry point to a final stage.
- A **stage** combines rules for the engine with instructions for the **runner**,
  the AI agent doing the work. The engine can run a model directly (a model
  runner) or guide an agent already running elsewhere (a client runner).
- A **harness** hosts the agent. A **host** can supply its own agent and tools
  for an execution (see Hosts).
- A **component** defines an action by name. The engine runs a **stage effect**
  automatically. The runner decides when to call a **tool**.
- A **handoff** names a way to resume an existing execution.

## Files

Start each Markdown file with YAML frontmatter between two `---` lines.
Use the standard Agent Skills fields in all three kinds of file.
In the tables below, angle brackets mark names you supply.

| Field | Value |
| --- | --- |
| `name` | Required. Match the folder name, or the stage ID for a stage file. Use up to 64 lowercase letters and digits with single hyphens between words. |
| `description` | Required. Explain what the skill or stage does and when to use it in 1–1,024 characters. |
| `license` | Optional license name or file name. |
| `compatibility` | Optional environment requirements in 1–500 characters. |
| `metadata` | Map names to strings. See SKILL.md for the required workflow reference. |
| `allowed-tools` | Optional space-separated tool names. |

The JSON Schemas for frontmatter are `skill.schema.json`, `workflow.schema.json`
and `stage.schema.json` under `https://agentplans.co/schemas/`.
This specification also covers rules that span files.

## SKILL.md

Use only the standard fields. Some agents reject extra fields. In the root
skill, set `workflow` under `metadata` to `WORKFLOW.md`. The schema allows
omission because a skill under `skills/` can stand alone.

After the frontmatter, write a short sentence-case title such as
`# Expense approval`. Describe the process below it and link to the stage
files. The runner reads these instructions at every stage.

## WORKFLOW.md

Use frontmatter only. For each mapping, choose an ID for each item and put
its fields under that ID.

| Field | Value |
| --- | --- |
| `data` | Mapping of keys to value definitions. |
| `entry_points` | Mapping of IDs to starting conditions. Required for an Agent Plan with stages. |
| `components` | Mapping of names to actions. |
| `skills` | Mapping of IDs to skill declarations (see Skills, subagents and child plans). |
| `mcp_servers` | Mapping of names to servers for components or stage discovery (see MCP). |
| `memory` | Mapping of names to tables shared across executions (see Memory). |
| `channels` | Mapping of IDs to groups of people (see Channels). |
| `model` | Optional nonempty model ID such as `anthropic/claude-opus-5.5` or a harness alias. The engine chooses a model if omitted and warns before falling back to its default for an unknown name. Preserve unknown names. A client runner receives the preference. |

## Data

Declare each key under `data`. The format reserves `data`, `execution`,
`answers`, `submitValue`, `result` and `handoffs`.

| Field under each key | Value |
| --- | --- |
| `description` | Tell the runner what the key holds. |
| `schema` | Put all JSON Schema keywords here or write them all alongside these fields. Mixing the two is invalid. Inside `schema`, `description` and `default` are annotations only. |
| `default` | Starting value for a mutable key. Use `null` if it may stay unset. |
| `constant` | Set to `true` for a read-only key and supply its value in `configuration.yml`. Omit for mutable keys. `false` is invalid. |
| `secret` | Set to `true` to hide the value from the runner. Keep credentials out of `WORKFLOW.md`. |
| `collect_by` | Name the component responsible for gathering the value. For deterministic outputs use the producer’s `returns`, including `append`. |
| `as_file` | Set to `true` to download an incoming URL and store a file handle the runner can use. A failed download fails the write. |

Invalid JSON Schema fails `valid-data-schema`. Draft 1 reserves `schema`,
`collect_by` and `as_file` at this level. Move any draft 0 custom schema
keywords with these names inside `schema`.

### Configuration

Use one `configuration.yml` next to the root `SKILL.md`. Omit it if both
sections are empty. Prefix child keys in either section with the child’s path,
as in `skills/tally/limit`.

- `values` maps data keys to constants, secrets and overrides. Supply every
  constant and remove its declaration and value together. For mutable keys,
  execution input takes precedence over configuration, then `default`.
  A configured value follows the same rules for later writes as a default.
- `harness` holds unevaluated settings defined by the harness. A setting’s
  own name cannot contain `/`. Preserve unknown settings. A harness that
  cannot preserve one must refuse the Agent Plan and name the setting.

Put secrets only in `values` and keep files with real credentials private.
Editors show harness settings in full and mask each secret as `"[redacted]"`.
Keep that string to retain the stored secret for the same key or replace it
to change the secret. It cannot initialize a secret. For other keys it is
ordinary text.

In this example, `max_retries` overrides a default of 3. An execution that
supplies 2 starts at 2. Removing the override restores 3 for future executions.

```yaml
# configuration.yml
values:
  api_key: "[redacted]"
  max_retries: 5
  skills/tally/limit: 10
harness:
  some_setting: anything
```

## Entry points

Define at least one entry point under `entry_points` when there are stages
(`require-entry-point`). Omit entry points when there are no stages.
Choose `form` or `event`, or omit both for a direct call.

| Field under each entry point | Value |
| --- | --- |
| `next` | Required ID of the first stage. That stage cannot have preconditions. |
| `description` | Required text explaining when to start here. It grants no access. |
| `name` | Optional display name such as `Every Monday`. Defaults to the ID. |
| `form` | Name of a `ui-design` component. Omit `with` on that component because there is no execution data to pass into the form. Entry points always display the original form. |
| `event` | Event definition with a required `type` and the settings below. |
| `required_inputs` | Optional list of mutable data keys for direct calls only. A person or program may supply partial data. An `agent` component must declare or bind every listed key in `input` or `with` (`require-sub-workflow-input`). |
| `returns` | Optional mapping from data keys to values to save before the first stage. |

The engine evaluates all `returns` against the same validated input. Use
`{ value: … }` for a literal, an expression for a computed value or
`{ append: … }` to add to a list. A missing required path, invalid value or
write to a constant rejects the entire assignment. The runner receives the
start context on its first turn.

### Inside `event`

Check which configurations and payloads the harness supports. It validates
deliveries before starting an execution. Map fields from `execution.event`
into data with `returns` for later stages. A data key named `event` remains
available as `event` or `data.event`.

| `type` | Fields beside `type` and delivery rules |
| --- | --- |
| `app` | Optional `messages` is nonempty text describing which messages qualify. Omit it for no extra criteria. The harness selects conversations, checks grants and supplies message and source context. |
| `email` | Describe matching mail in the entry point’s `description`. The harness supplies the address, message fields and attachment handles. |
| `schedule` | Supply `cron` and an IANA `timezone`. The payload gives the occurrence as `scheduled_at` and dispatch time as `fired_at`. |
| `webhook` | Optionally set `ignore_when` and `payload` as described below. |

Schedules skip occurrences before activation or while disabled. After downtime
the engine starts one execution for the latest missed occurrence.

### Webhook delivery

The harness verifies each request first. Handshakes never start an execution.
Use `ignore_when` for keep-alives or changes the Agent Plan should skip.

1. `ignore_when` is a nonempty list of expressions, each a single `${{ … }}`
   reading only the request body as `execution.event`. Accept the request
   without starting an execution if any expression returns `true`. Errors and
   non-Boolean results do not match. Guard optional fields with
   `has(execution.event.comment) && …`. These checks precede validation and
   can read fields absent from `payload`.
2. `payload` is a JSON Schema for the body. Reject a mismatch without
   starting an execution. Without it, only the target data keys in `returns`
   check the body.
3. When `payload` lists `properties`, `returns` can read only those fields
   unless you explicitly set `additionalProperties: true`. The schema itself
   accepts extra fields by default. Use `additionalProperties: false` to
   reject them.

```yaml
entry_points:
  every-monday:
    description: Start each Monday morning.
    event: { type: schedule, cron: "0 9 * * 1", timezone: America/Los_Angeles }
    next: set-the-week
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

## Stages

Write each stage as an Agent Skill in `stages/<id>.md`. Set `name` to the ID
and describe the stage in one sentence. After the frontmatter, write a
`# Title` for people and instructions for the runner below it.

| Frontmatter field | Value |
| --- | --- |
| `preconditions` | List of conditions for entering this stage. Omit on a starting stage. |
| `collects` | List of data keys that must have values before the stage can finish. A key that was set to `null` counts. |
| `on_begin` | Ordered list of component names to run on entry. |
| `waits_for` | Put a nonempty mapping of triggers under `any_of`, even for a single trigger. |
| `notify` | Optional list of component names to run after opening the triggers. Requires `waits_for`. A notifier can call a subagent but cannot start a child Agent Plan. |
| `tools` | List of component names the runner can call. Use `render-ui` to open a listed form. |
| `skills` | List of skill IDs in display order. |
| `mcp_servers` | Mapping of server IDs to discovery permissions for this stage (see MCP). |
| `channels` | List of channel IDs (see Channels). |
| `on_complete` | Ordered list of component names to run before checking the next stage’s preconditions. |
| `next` | Stage ID or list of choices, each with a required `to` stage ID and optional `when` instructions. Omit on a final stage. |

Use `when` for decisions the runner should make. Put rules the engine must
enforce in the destination stage’s `preconditions`. Every stage must be
reachable from an entry point (`no-unreachable-stage`) and have a route to
a final stage (`no-endless-loop`). Loops need an exit.

### Lifecycle

1. The engine runs `on_begin`, opens all triggers together and runs `notify`
   once. A stage with triggers waits for one to fire (see Waiting for responses).
2. The runner works with the available tools, then calls `complete-stage`.
   The engine rejects an invalid destination before running `on_complete`.
   It also rejects the call if a missing `collects` key cannot be set by
   `on_complete`.
3. The engine runs `on_complete`, checks `collects` again and evaluates the
   destination’s preconditions. If a check fails, the runner learns why and
   stays in the current stage. On the next attempt the engine repeats only
   the `on_complete` actions that failed.
4. On success the engine closes this stage’s handoffs and starts the next
   stage. After a final stage it ends the execution and passes the data to
   the parent, if any.

The engine saves state after every step and resumes active executions on
restart. Make effects safe to repeat because a crash can cause another
attempt. A model runner continues one conversation across all stages.

### The runner’s tools

Reserve these names even when a stage has its own `tools`. Also reserve
`write-file`, `fail-execution`, `show-artifact` and
`sleep-until-sub-workflows-complete` for tools a harness can add.

| Built-in tool | Use |
| --- | --- |
| `collect-data` | Set mutable, non-secret data keys. Use `overwrite: true` to replace a collected value. |
| `complete-stage` | Finish the stage. For a list of destinations, pass the chosen ID as `next`. See Preconditions for `acknowledgedUnmetConditions`. |
| `render-ui` | Pass a listed form’s name as `design` or one `<Form>` as `source`. The form opens as a handoff. The runner resumes with the answer as the tool result. |
| `read-file` | Read a URI from the tool description. Request the resource itself, a CEL expression’s value or the rows from a SQL SELECT. |

## Preconditions

Each item in `preconditions` has a `kind`, an optional `description` and
`required` (default `true`). The engine checks these after the previous
stage’s `on_complete`.

| `kind` | Required fields beside `kind` |
| --- | --- |
| `expression` | `name` identifies the condition. Write bare CEL over the data in `expression`. It must evaluate to true. |
| `child_output` | `from` names an earlier `agent` component. The child must finish and deliver `key` to the parent. The key identifies the condition. |

An expression cannot rely on data set only in this stage or later, but can
read a key supplied only by a caller. An earlier stage must run the component
in `from` (`no-precondition-on-later-data`) and its `returns` must set `key`
(`no-precondition-on-unreturned-data`).

An unmet required condition blocks the transition if no active child can
satisfy it. To proceed past an unmet optional condition, pass its identifier
in `acknowledgedUnmetConditions`.

Otherwise, if a child can satisfy a pending condition the runner hasn’t
acknowledged, the engine waits for **all** children of this execution to finish.
The runner receives `child-completed` or `child-failed` tool results in the
current stage and calls `complete-stage` again. Any optional condition still
unmet needs acknowledgment to proceed.

```yaml
# stages/approved.md
preconditions:
  - kind: expression
    name: approved
    expression: route == "approve_now" || decision == "approved"
```

## Waiting for responses

Give each trigger a name under `waits_for.any_of`. Start with a letter and
use only letters, digits and underscores. Choose one field below per trigger.
Add `returns` beside it to save data from the response.

| Field | Value |
| --- | --- |
| `form` | Name of a `ui-design` component. The engine resolves recipients, checks access and displays the form. |
| `reply_to` | Name of a component in this stage’s `notify`. The engine matches replies to the message it sent. |
| `timer` | Duration from the moment the engine opens the triggers. |

The first accepted trigger resumes the runner with its name and payload.
The engine applies each trigger’s `returns` only when it fires. A form submission or reply
closes all alternatives. A timer closes only itself, so another response can
still reach the runner until the stage ends. Late responses cannot start
another execution.

### Form links

Use `handoffs.<key>.url` with the trigger name. The link becomes available
after `on_begin`, in `notify`, `tools` and `on_complete`. A `ui-design`
cannot read links, even as a tool.

In later stages an effect can read a link only if every route passes through
the stage that opened the form. A tool may reference the link even when some
routes skip the form. On those routes the runner can skip the call.

Opening a form with `render-ui` runs `notify` again with the new link.
Repeating a stage also gives the newest link. The link remains readable
after the wait closes, but accepts no more answers. The harness decides
whether to show the answer, execution progress or another view.

In this fragment, `ask-approver` is a separately defined notifier. After
the timer fires the runner can call `nudge` to send a reminder.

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

## Components

Define each action once under `components` in `WORKFLOW.md`. Use lowercase
letters and digits with single hyphens or underscores between words. Stages
can reuse a component by name. Child Agent Plans use their own components.

Across all stages, list a component in only one of `on_begin`, `notify`,
`tools` or `on_complete`. To use the same action in
`tools` and `on_begin`, or at different points in a stage, define separate
components. List each effect only once per stage.

Tool names and entry point IDs must be distinct and cannot match generated
effect names such as `compute-pi-on-begin-1` for the first `on_begin` action
of `compute-pi`.

| Required `type` | Fields beside `type` |
| --- | --- |
| `script` | TypeScript `path`. Declare inputs and outputs to match the file (see Scripts). |
| `request` | HTTP `url`. See Requests for `method`, `headers` and body options. |
| `email` | JSX `path`, `to`, `subject` and optional `attachments` (see Forms and emails). |
| `agent` | `skill` ID for a subagent or child Agent Plan (see Skills, subagents and child plans). |
| `web` | `tool` is `search` or `fetch` (see Web tools). |
| `mcp` | `server` and `tool` (see MCP). |
| `custom-tool` | `tool` supplied by the engine (see Custom tools). |
| `sleep` | `duration`. Use only in a stage’s `tools` (see Sleep). |
| `ui-design` | JSX `path` and optional `guidance`. Use only as a form or in `tools` (see Forms and emails). |

### Shared fields

| Field | Value |
| --- | --- |
| `name` | Display name such as `Request approval`. Defaults to the component key. Always reference the key. |
| `description` | Explain what the action does so the runner can decide when to call it. |
| `input` | Map argument names to JSON Schemas. Omit for `sleep` and `ui-design`. |
| `output` | Scripts only. Map exported names to JSON Schemas. |
| `with` | Map argument names to fixed values or expressions. Omit for `sleep`. |
| `returns` | Map declared data keys to expressions over `result`. Use `{ append: … }` to add to a list. Omit for `email`, `sleep` and `ui-design`. For `agent`, see Returning child data. |
| `design` | Message template for the runner (see Message designs). |
| `retry` | Set `attempts` to the total number of tries (integer ≥ 1). Optionally set `delay` to a duration between attempts. |
| `on_failure` | After retries, `halt` stops the execution and reports the error. `continue` reports failure to the caller and allows progress. Effects default to `halt` and tools to `continue`. |

### Arguments and results

The runner sees and supplies only the arguments left open by `with`.
For an effect, bind every declared input through `with`
(`no-unset-effect-input`), including required fields of partially bound objects.

- `startTime.timeZone: ${{ timeZone }}` binds one field and leaves the rest
  to the runner. Each step in a dotted path must appear in `properties`.
  You cannot bind list items or an input whose own name contains a dot.
- `startTime: { … }` binds the whole object with just the fields supplied.
  Use one binding style per object.

If a direct `result` path is missing, for example the first item of an empty
list, the engine leaves that data key unchanged, sets the others and tells
the runner. Computing with a missing value fails the action.

### Retries and durations

Explicit retries apply to any failure. By default an action runs once.
A script that crashes or times out can run up to three times in total,
unless another script called it. A script’s own thrown error gets no automatic
retry. Use `retry: { attempts: 1 }` for scripts unsafe to repeat.

A failed action satisfies no missing requirement and commits no outputs
except partial child results (see Skills, subagents and child plans).

Write durations as a positive number followed by seconds, minutes, hours,
days or weeks, singular or plural. The maximum is 30 days unless a field
specifies a shorter limit.

```yaml
# WORKFLOW.md
components:
  compute-pi:
    type: script
    path: scripts/pi.ts
    input:
      digits: { type: integer, minimum: 1, description: "How many decimal places." }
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
the results list and its objects. A `cache` duration permits reuse of a successful
result for identical inputs and access scope up to that age. `false` permits none.
If omitted, the harness decides.

### Sleep

Use `sleep` when the runner should pause between checks on a slow operation
and report progress. Use a `timer` trigger to limit how long a stage waits
for a response.
Set `duration` to a fixed interval such as `15 minutes` or use `{ max: … }`
to let the runner choose each time.

The call ends the turn and tells a client runner when the same stage will
resume. A form response wakes it early. An overdue sleep wakes on restart.
The harness and client decide whether to resume the runner automatically.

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

### Message designs

Use `design` for a message template and `ui-design` for a form someone opens.
Give `design` a `type` of your choice and any fields it needs. Optional `name`
and `description` identify the template and explain when to use it.
The harness advertises the types it renders and preserves others unchanged.

By convention, `slack_message` uses `text` for standard Markdown, `surface`
for `message` (default) or `canvas`, and `notes` for the runner.

The runner receives the template with the tool and fills each `{{placeholder}}`.
The engine evaluates no expressions here. In `${{amount}}`, the dollar sign
is literal. A template for an input hidden by `with` has no effect.
The harness controls presentation.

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

## Expressions

Write [CEL](https://cel.dev) inside `${{ … }}`. A single expression keeps
its type. Inside text the engine interpolates the result as a string.
Write bare CEL in a precondition’s `expression` field.

Quote YAML values containing `: ` or ` #`, as in `'${{ a ? b : c }}'`.
Inside `{ }`, quote text containing commas, as in
`{ type: string, description: "The amount, before tax." }`.

| Name | Where it is available |
| --- | --- |
| `execution.id` | Throughout the execution. |
| `<key>` or `data.<key>` | A declared data key with a value. Use `data.type` for a reserved CEL word or `data["unit.name"]` for a key with punctuation. For a key named `total`, test presence with `has(data.total)`. |
| `execution.event` | The event payload in an event entry point’s `returns` or webhook `ignore_when`. |
| `answers`, `submitValue` | Form entry point or form trigger `returns`. Answers are keyed by question, with `""` for blanks. `submitValue` is the chosen button’s value. |
| `result` | Action, reply or timer `returns`. |
| `handoffs.<key>.url` | See Form links for the allowed stages and components. |
| `inputs.<name>` | An email’s `subject` can read its own inputs from `with` or the runner. |

### When data is available

A direct reference such as `${{ key }}` must have a value on every route
to each use (`no-unset-data`). This includes references inside text in `with`,
email recipients and subjects, request headers and form bindings. The validator
checks a reused component at each call site.

- Constants and keys with defaults start with values. At stage entry, count
  keys guaranteed by every incoming route and required `child_output`
  preconditions. Each `on_begin` action can also read earlier results in that list.
- Triggers open after `on_begin`. Notifications precede the runner’s turn.
- For the turn and `on_complete`, the validator also counts `collects` and
  keys returned by **every** trigger. Collect a value before calling a tool
  that needs it.

The check assumes effects succeed regardless of `on_failure`. Use `collects`
to enforce availability at runtime before leaving a stage. Neither tool calls
nor `required_inputs` guarantee a value. For a nonblocking child, require a
precondition that guarantees the key. The check skips compound expressions
such as `${{ a ? b : c }}`.

### CEL extensions

JSON numbers become decimals. Arithmetic operators `+ - * / %` accept mixed
integers and decimals, so `count * 10` works. These extensions also apply
in preconditions.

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

A field present on only some list items reads as `null` on the others,
including nested lookups such as `events.map(e, e.place.city)`. A field
missing from every item is an error. So is a missing field on an individual
value such as `events[1].place`.

## Forms and emails

Set `path` to a JSX file. The harness defines the tags available in forms,
`render-ui` source and email bodies. A component supplies data to its JSX
through `with`.

### Forms

Include questions and at least one submit button. Choose how to open the form.

| Where to name the `ui-design` | How to use the answers |
| --- | --- |
| Entry point or trigger `form` | Put `returns` on the entry point or trigger. Read `answers` and `submitValue` there. |
| Stage `tools` | The runner calls `render-ui` and saves answers with `collect-data`. Omit forms already shown by this stage’s `waits_for` or an entry point leading to it. |

The harness decides how to present submissions to the runner. The runner
interprets them using the form and stage instructions.

Forms appear as written by default. To adapt a form before display, use
`guidance` to say what the agent should add, fill in or reword. Omit `with`
when using `guidance`. Only stage waits and tools apply guidance. For a
tool, the runner passes the adapted form as `source`. To vary guidance by
stage, define components with the same `path`.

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

### Emails

Set `to` to one address or expression, or a nonempty list of them.
Set `subject` to text that can include data or `${{ inputs.<name> }}`.
Set `attachments` to a file handle, an `https:` URL or a list of either.
Omit it to let the runner add attachments when calling the component.

## Channels

Give each channel an ID under `channels` in `WORKFLOW.md` and a required
`description` of who needs to see or act on the work. List channel IDs
in a stage’s `channels` to guide the engine’s choice of view. Omit the field
for everyone with access or use `[]` for an unattended stage. Without channel
declarations, use a shared view and warn about undeclared IDs. Channels grant
no access and impose no delivery, filtering or rendering requirements.

## Skills, subagents and child plans

Declare each skill by ID under `skills` in `WORKFLOW.md`. Set `path` to
`skills/<name>/SKILL.md`. Match the skill’s `name` to its folder. Optional
`how_it_runs` describes timing without scheduling anything.

### Choosing how to run a skill

- **In the current conversation**, list the skill ID in the stage’s `skills`.
  The runner uses the current execution’s data and the stage’s tools.
- **In a new conversation**, use an `agent` component. Set `skill` to the
  declared ID. The child’s `SKILL.md` must set `metadata.workflow` to
  `WORKFLOW.md`. Give the child the same folder layout as its parent.

A child **without stages** runs as a subagent. Omit `entry_points`. The runner
uses the child’s `model` preference and can call any of its components as
tools as often as needed. It ends with `complete-stage` once every key the caller’s
`returns` lists or reads from `result` has a value. Give keys that
may remain unset a `default` such as `null`. A subagent cannot pause, use
`render-ui` or sleep. It can start only other subagents and must wait for them.

A child **with stages** runs as a child Agent Plan. Define at least one
entry point without `form` or `event`. The engine uses the first such entry
point in declaration order. The child has its own data,
components, stages and assets and can wait for people.

### Calling a child

The component’s `input` arguments and `with` values initialize the child’s
data. Declare each passed key in the child’s `data` and cover every key in
the selected entry point’s `required_inputs`.
Each tool call or automatic invocation starts one execution.

| Field on the `agent` component | Effect |
| --- | --- |
| `blocking` | Defaults to `true`. Wait for completion or timeout to use results in the same stage. Set to `false` to continue immediately and start parallel executions, one call per person. |
| `timeout` | Optional duration. On timeout the engine requests cancellation, merges available results once and reports the timeout. It stops waiting and ignores late writes even if cancellation fails. External effects remain and preconditions still apply. |
| `returns` | Read the finished child’s data as `result`. Use `append` for one entry per child. Two child Agent Plans in a stage can write the same key only if both append (`no-conflicting-returns`). |

A later stage can wait for results with a `child_output` precondition whose
`from` names the component. If a child Agent Plan fails, stops or times out,
the engine tells the parent and applies only mappings that read at least one
`result` key and have every key they read. This preserves partial results.

A child that the caller waits for can start well and fail, stop or time out
later. That also counts as the action failing, so `on_failure: halt` stops the
caller after saving those partial results. With `blocking: false`, `on_failure`
covers only a failure to start.

### Returning child data

For both kinds of child, `returns` controls what the caller learns and what
the engine saves in the caller’s data. Omit it to report only completion.
Use a mapping to save values, or a nonempty list to combine keys, mappings
and the quoted wildcard `"*"`.

| `returns` | Saved in the caller’s data | Reported to the caller |
| --- | --- | --- |
| `{ summary: "${{ result.summary }}" }` | The mapped summary | The summary |
| `[passed, reason]` | Nothing | The two named values |
| `"*"` | Nothing | Every value the child set |
| `["*", { summary: "${{ result.summary }}" }]` | The mapped summary | Every value the child set |

The wildcard includes values that differ from both the initial inputs and
their defaults. The engine never reports secrets. A list cannot name a
secret (`no-secret-in-returns`).

When a stage effect starts a subagent, map any values the stage needs.
The stage’s runner did not call the subagent and may never see its response.
For other component types the runner sees the whole result and `returns`
accepts only a mapping.

### Examples

The caller waits for this subagent.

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

Here the runner starts one child Agent Plan per attendee. The next stage
checks the response count with an optional precondition.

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

## Scripts

Set `path` to a TypeScript file. Write top-level code without an exported
entry function. Declare the same names and types in both files.

| In the `script` component | In TypeScript |
| --- | --- |
| `input` maps each input to a JSON Schema. | Declare each with `declare const`. The engine validates the value from `with` or the runner before supplying it. |
| `output` maps each output to a JSON Schema. | Export a top-level variable for each output. These variables form `result`. An unset output fails the action. |

The engine rejects mismatched names or types when loading the Agent Plan.
Use `string`, `number`, `boolean`, `null`, `unknown`, literals, arrays,
`Record<string, …>`, object types or unions of these. Map integers to `number`
and `{}` to `unknown`. Mark properties outside `required` as optional (`?`).
Keep descriptions and constraints such as `minimum`, `format` and
`additionalProperties: false` in the schema. When the shape cannot be inferred
from a schema such as `allOf` or `$ref`, any supported type is acceptable.

```yaml
# WORKFLOW.md
components:
  compute-pi:
    type: script
    path: scripts/pi.ts
    input:
      digits: { type: integer, minimum: 1, description: "How many decimal places." }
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

### Calling tools

List the script’s permissions in its own `tools`, independently of the
runner’s tools. List component names (except forms) or the built-in tools
below. Use `await tools.call(name, input)` with logical component
and stage IDs. The engine resolves them. A script called as a tool returns
`{ success, message, output }`. Failed calls throw.

- `collect-data` takes `{ data: [{ key, value }], overwrite? }`. Each key must
  be declared, mutable and non-secret. Its value must match its schema.
  To replace an existing value, set `overwrite` unless the value is unchanged
  or replaces a default. The call saves valid entries, returns `savedKeys`
  and `errors` and throws if it saves nothing.
- `complete-stage` takes `{ nextStageStableId }`. Use `null` for the ID to end
  the execution. An open form or invalid destination returns
  `{ success: false, error }`. Success ends the script immediately with the
  outputs set so far. After saving outputs, the engine follows the usual
  completion checks (see Lifecycle). For a script in `on_begin`, all actions
  in that list must succeed. If completion fails the runner gets the stage
  back with the reason.
- `read-file` and `write-file` have harness-specific inputs and results.
  Use `files` for portable file access and `memory` for tables (see Memory).

### Environment

| Optional field | Value |
| --- | --- |
| `dependencies` | Map npm package names to versions as in `package.json`. The harness may reject versions outside the npm registry, including URLs and Git repositories. |
| `network` | List the domains this sandboxed script can reach. Defaults to no network access (see Sandbox). |
| `system_packages` | List command-line packages such as `[ffmpeg]`. The harness refuses packages it cannot provide. |
| `timeout` | Duration in whole minutes up to 30. |
| `globals` | List additional globals the harness must provide. Declare the parts you need with their types. |

The harness rejects missing or incompatible globals. Without a declaration
the script gets the harness’s own type and may fail on other harnesses.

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

### Built-in globals

Omit `tools`, `data`, `files` and `memory` from `globals`. Inputs can hide
built-in globals. An input cannot share a name with a listed global.
A harness can extend these interfaces. Declare extensions you use, as in
`declare const memory: Memory & { search(text: string): Promise<unknown[]> };`.

Prefer `with` and `returns` so `WORKFLOW.md` shows the script’s inputs and
outputs. Use `data` to read large values only when needed or save progress
before the script finishes.

```ts
interface Data {
  /** The key's current value: null if nothing has set it and its default is null. */
  get<Key extends keyof DataValues>(key: Key): Promise<DataValues[Key]>;
  /** Sets the key. Throws if the value doesn't fit its schema, or if it already has one and `overwrite` isn't true. */
  set<Key extends keyof SettableDataValues>(key: Key, value: SettableDataValues[Key], options?: { overwrite?: boolean }): Promise<void>;
}
```

`DataValues` gives each data key’s type. `SettableDataValues` excludes
constants. Neither includes secrets. Supply those as inputs.

```ts
const orders = await data.get("orders");
for (const [index, order] of orders.entries()) {
  await ship(order);
  await data.set("shippedCount", index + 1, { overwrite: true });
}
```

Call `data.get` and `data.set` directly with literal keys so the validator
can check them. Each key you read needs a value on every route to the stage
or a default. A script might never reach a write. Use `returns` or list the
key in `collects` to guarantee it for later stages.

A key with `as_file: true` holds a file handle. Pass it unchanged to `files`.

```ts
/** A reference to a stored file, which is what an `as_file` key holds. Pass it to `files.read` for the contents. Its format depends on the harness, so don't parse it. */
type FileHandle = string;

interface Files {
  read(file: FileHandle): Promise<File>;
  save(file: File): Promise<FileHandle>;
}
```

`files.read` returns a standard `File` with its original name, type and bytes.
Here `invoice` is an input. Map `summary` to an `as_file` key in `returns`.

```ts
declare const invoice: string;

const file = await files.read(invoice);
const text = `${file.name} has ${file.size} bytes`;
export const summary: string = await files.save(
  new File([text], "summary.txt", { type: "text/plain" }),
);
```

Both calls throw on failure, including files over the harness’s size limit.
A harness without storage rejects `as_file` keys and scripts that use `files`.

### Sandbox

By default scripts can read the Agent Plan’s folder and a temporary folder.
They can write only to the temporary folder. They inherit no environment
variables or credentials from the harness. Use a request or MCP tool
for a service that needs credentials.

Set `network` on each script component. List domains without a scheme, port
or path. In this example, `*.example.org` covers subdomains but excludes
`example.org` itself. Use `"*"` for all domains only when you cannot
identify them in advance. The harness rejects lists it cannot support and
must say if it does not enforce them.

```yaml
components:
  fetch-rates:
    type: script
    path: scripts/fetch-rates.ts
    network: [api.example.com, "*.example.org"]
    output:
      rates: { type: object }
```

Use `unsandboxed: true` only for work that requires the user’s computer,
such as starting a coding agent in a repository. The script runs as that
user with access to their files, home folder, network and command-line
tools. The harness keeps its keys private and should identify these actions
to the user.

```yaml
components:
  start-update:
    type: script
    path: scripts/start-update.ts
    unsandboxed: true
```

## Credentials

Use `{ connection: <name> }` for a request header that needs a credential.
The harness selects the account, supplies the credential and controls where
it can be sent. If no connection fits, reference a `secret: true` data key
as in `Bearer ${{ webhookToken }}`. Anyone with the files can read fixed
header text. Never put credentials there.

## Requests

Set `type` to `request` and supply an HTTP or HTTPS `url`. The engine returns
`{ status, headers, body }` as `result`, parsing JSON bodies. A status outside
2xx fails the action.

| Optional field | Value |
| --- | --- |
| `method` | `GET`, `POST` (default), `PUT`, `PATCH` or `DELETE`. |
| `headers` | Map names to text with optional expressions or to connections (see Credentials). |
| `destination` | To choose a server at execution time, set `input` to the selector’s name and `origins` to a nonempty list of permitted HTTPS addresses with optional ports and no path or query. Require an exact match. Keep the path and query from `url` and exclude the selector from the body and query. |
| `body_schema` | JSON Schema for validating body fields. |
| `body_type` | `json` (default) or `multipart` for one form part per body input. |
| `files` | Nonempty list of multipart inputs to send as files. Each supplies a file handle or a list of handles. |
| `response_type` | JSON Schema hint for the expected response. |
| `response_schema` | JSON Schema the response body must match before `returns` runs. |

### Routing inputs

Use `:name` for an argument from `input` or `with`. Start the name with a
letter or `_` and use letters, digits, `_` and `-`. The engine URL-encodes
each substitution.

- **Path**. Start a segment with the placeholder. A suffix such as
  `:batchUpdate` in `/:id:batchUpdate` stays literal. Supply a value for
  every path placeholder. Values that change the rest of the path fail the
  action. For example, `..` as `id` in `/projects/:id/tasks` would send the
  request to `/tasks`.
- **Query**. Use a placeholder as the entire parameter value, as in
  `?assignee=:assigneeGid`. The engine omits missing or null parameters and
  repeats a parameter for each item in a list.
- **Body**. Remaining inputs go in the body. For `GET` and `DELETE`, account
  for every input in the URL because there is no body. For JSON without
  `body_schema` or declared body inputs, the runner may supply arbitrary fields.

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

Declare servers under `mcp_servers` in `WORKFLOW.md`. Use lowercase letters
and digits with single hyphens between words. Each server needs an HTTPS
`url` identifying its Streamable HTTP endpoint. Optionally describe the
service in `description`. The harness can connect with the user’s credentials
or the host can use an existing connector (see Hosts). For work that requires
the user’s computer, use an unsandboxed script.

A child Agent Plan can also use the top-level Agent Plan’s servers.
Use servers the harness supplies without declaring them. Their names are
reserved and the Agent Plan requires a harness that supplies them.

### Choosing tools

- To let the runner choose tools for one stage, put the server name under
  that stage’s `mcp_servers`. Under the name, set `tools` to `all` or list
  permitted tool names. An empty list allows none. Optional `guidance` maps
  tool names to instructions.
- To call a specific tool, define an `mcp` component with `server` and `tool`.
  Supply arguments through `input` and `with`. Offer it in `tools` or run it
  automatically as an effect.

In `returns`, `result` holds structured content if available, otherwise
text parsed as JSON when possible. An error result or a response with
neither structured content nor text (such as images alone) fails the action.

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

### Tool contracts

To restrict calls and detect changes, map tool names to interfaces under
the server’s `tools` in `WORKFLOW.md`. Record each `inputSchema` and the
`outputSchema` if the provider declares one. The result must match the
provider’s output schema.

With this mapping the caller rejects unlisted tools and compares each
interface before calling through a server or host connector. It rejects
changes except for descriptions, titles, examples and list order in fields
such as `required` and `enum`.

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

## Memory

Use `memory` in `WORKFLOW.md` for tables that keep their rows across executions,
such as a record of work already handled. Most Agent Plans need no tables.
Use letters, digits and underscores for table names. Avoid SQL keywords such
as `order`. SQL treats `PrId` and `prId` as one column, so keep casing consistent.

| Field under each table | Value |
| --- | --- |
| `description` | Required. Explain what the table holds and when to read or write it. The runner sees this for each accessible table at every stage. |
| `schema` | Optional JSON Schema each row must match. |
| `runner_access` | `append-only` (default) allows reads and appends. `read-write` also allows updates and deletes. `script-only` blocks direct access, including SQL joins. |

A child must declare each table it uses. A table with the same name as a
parent table shares its rows and must have the same `schema` and `runner_access`.
Scripts always have full access. For `script-only`, enforce access in the
script and return only rows the runner may see.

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

### Runner access

The harness supplies URIs for the list of accessible tables and each table.

- `read-file` with `mode: "raw"` on the list returns names, columns and row
  counts. On one table it returns rows. Use `mode: "sql"` on the list to run
  a SQLite SELECT across accessible tables and return only matching rows.
  Each `rowid` is stable and increases with insertion.
- Use `write-file` with `memory-append-rows` to add rows. For `read-write`
  tables, `memory-delete-rows` and `memory-update-rows` apply only when a
  SQLite `where` matches exactly `expectedRowCount` rows.

Keep rows small. Each table holds up to 50,000 rows of at most 64 KB each.
For a growing table, give the stage a query that selects only what it needs,
such as `WITH fetched(id) AS (VALUES ('12'), ('15')) SELECT id FROM fetched WHERE id NOT IN (SELECT prId FROM reminded)`.
Append a record after handling it so a failure leaves the work pending.

### Script access

Access tables by name under `memory`. The row type comes from `schema` or
defaults to `Record<string, unknown>`. Write only strings, numbers, booleans
or null as field values. Use SQLite conditions for `where` and `expectedRows`
for the count.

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

`memory.query(sql)` returns rows from a SQLite SELECT. Use it to reach a
table named `query`. The script supplies the result type without a check
against the query.

```ts
await memory.reminded.append([{ prId: "12", remindedAt: "2026-01-05" }]);
const seen = await memory.query<{ prId: string }>("SELECT prId FROM reminded");

const where = "remindedAt < '2026-01-01'";
const [old] = await memory.query<{ n: number }>(
  `SELECT count(*) AS n FROM reminded WHERE ${where}`,
);
await memory.reminded.delete({ where, expectedRows: old?.n ?? 0 });
```

## Custom tools

Use `custom-tool` for an engine-specific capability such as a shell or browser.
Set `tool` to the name the engine recognizes. It defines the inputs and result
and reports unknown tools as unsupported. The harness may accept extra fields.

Omit `input` to use the tool’s own inputs. To limit the arguments the runner
can supply, declare them in `input` and bind fixed arguments in `with`.
A harness that restricts the runner allows calls only in stages offering
the tool.

## Hosts

A host can use its built-in tools and signed-in connectors for actions its
own agent runs. The engine keeps execution state and enforces the stage’s
tool and argument restrictions. The host and engine choose how to communicate.

### MCP components on a host’s connector

Match the connector to the server’s `url` and recorded `tools`. Declare
arguments the runner supplies under `input`. Bind constants and expressions
in `with`, including all required arguments for effects. The host must pass
every bound argument exactly as specified.

### Passing results between calls

Save a value under a declared data key with `returns` and use it in a later
action’s `with`. When the engine enforces host calls, `collect-data` cannot
overwrite keys set by `returns`.

This example uses the `tracker` server from Tool contracts. The first call
saves the ticket ID for the second. The runner supplies only `text` each time.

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

## Editing and portability

Preserve shared binding names. Keep account identity, deployment endpoints,
transport, credentials, memory rows, activation and in-flight state outside
the shared folder. Export effective retry and failure policies when harness
defaults differ. Keep reporting preferences in deployment settings.

Allow editing before bindings exist. A read-only view can show `no-unset-data`
as a warning so the author can open and fix the files. Preserve unfamiliar
component types and fields, events and designs. Reject a lossy save and
identify the file and field path. Explain unsupported features before running
an Agent Plan and block activation until required capabilities and bindings
are available.
