# Scenario format

A scenario is a UTF-8 JSON object of at most 1 MB. The harness validates it before doing anything else and rejects
unknown top-level and step keys, unknown check types and checks that name an unknown step, so a typo fails loudly
instead of silently skipping a check. Validate a file without running it:

```sh
python3 harness/lab.py --validate scenarios/*.json
```

## The lab environment

Every run starts from the same throw-away profile (`harness/user.js`):

| Item | Value |
|---|---|
| `account1` / `server1` | Local Folders (`mailbox://nobody@Local%20Folders/...`): `Drafts`, `Sent`, `Templates`, `Archives` |
| `account2` / `server2` | POP3 account `lab` on mailpit (`127.0.0.1:1110`); never fetched automatically |
| identity `id1` | `Lab User <lab@example.test>`, plain-text compose, drafts in Local Folders/Drafts, copies in Local Folders/Sent |
| SMTP `smtp1` | mailpit on `127.0.0.1:1025`, no authentication, no TLS |
| mailpit API | `http://127.0.0.1:8025` (used by the harness only) |
| `account3` / `server3` | Only with the [`imap`](#the-imap-account) key: IMAP account `tblab` on a local Dovecot server (`127.0.0.1:1143`), folders `imap://tblab@127.0.0.1/INBOX`, `imap://tblab@127.0.0.1/Drafts`, ... |
| identity `id3` | Only with `imap`: the identity of `account3`, the same person and folders as `id1` |

Use only reserved example domains (`example.com`, `example.test`, ...) in scenarios.

To seed messages in the POP3 inbox, fix its directory so that Thunderbird does not pick a different one:
`"prefs": {"mail.server.server2.directory-rel": "[ProfD]Mail/127.0.0.1"}`, then seed folder `127.0.0.1/Inbox`, whose
URI is `mailbox://lab@127.0.0.1/Inbox`.

## The IMAP account

A scenario with the top-level key `imap` gets a third account, on an IMAP server that the harness starts inside the
container before Thunderbird:

```json
"imap": {"folders": {"INBOX": ["raw RFC 5322 message", "..."], "Drafts": []}}
```

- `folders` names 1 to 10 folders of the server, each with the list of its messages (0 to 20 raw messages, 5 MB in
  total, stored in the order given and unread). A folder name is 1 to 32 letters, digits, `-` or `_`, starting with a
  letter or a digit; the inbox is `INBOX`, in capitals. Folders are not nested. A folder the scenario needs, `Drafts`
  for instance, must be listed, with `[]` when it starts empty; Thunderbird may create others itself (`Trash`).
- The server is Dovecot's `imap` program, one process per connection behind `socat` on `127.0.0.1:1143`, on a Maildir
  the harness writes under `/lab/imap`. It runs as the lab user and every connection is already authenticated (the
  greeting is `PREAUTH`): there is no password, no TLS and no login to test. Before it goes on, the harness checks that
  greeting and that every folder holds the number of messages the scenario gave (`phases.imap`).
- The harness adds the account to the profile itself: `account3` on `server3` (type `imap`, user `tblab`, named
  `Lab IMAP (Dovecot)`), with the identity `id3` (`Lab User <lab@example.test>`, SMTP `smtp1`). Like `id1`, `id3`
  composes in plain text and keeps its drafts, copies, templates and archives in Local Folders, so the `draft_*`
  checks see a draft saved for this account. The folder URIs are `imap://tblab@127.0.0.1/<folder>`.
- `"all_mail": true` (optional, next to `folders`) adds a folder `Virtual/All` that the server lists as `\All`: a view
  of the messages of every other folder but `Trash` and `Junk`, as Gmail's "All Mail" (Dovecot's `virtual` plugin). A
  message appears in it as soon as it is in a folder, and leaves it when it is deleted or moved to `Trash`.
  Thunderbird shows the folder as an archive folder, at `imap://tblab@127.0.0.1/Virtual/All`, and learns what changed
  in it only when it updates it. No folder of the scenario can then be named `Virtual`. With several connections to
  the server Thunderbird may keep watching the view; `"mail.server.server3.max_cached_connections": 1` in `prefs`
  makes it leave the view when it works in another folder (see `scenarios/imap-all-mail-view.json`).
- `"quota": "1M"` (optional, next to `folders`) puts a storage limit on the whole account, as a hosting provider sets
  one: Dovecot's `quota` plugin, under the quota root `User quota`, and the IMAP QUOTA extension (RFC 2087) that lets
  Thunderbird read it. The value is a size, 1 to 6 digits followed by `k` or `M`. Thunderbird learns the quota of a
  folder when it opens it (see `scenarios/imap-quota.json`).
- These preferences are written before the scenario's own `prefs`, which can change any of them. To keep the drafts on
  the server: `"prefs": {"mail.identity.id3.draft_folder": "imap://tblab@127.0.0.1/Drafts"}`. The `draft_*` checks and
  `draft_subject` read the mbox files of the profile and do not see such drafts: check them through a tool instead,
  e.g. `tool_result_contains` on a `searchMessages` step on that folder. A scenario that sets
  `mail.accountmanager.accounts` itself must keep `account3` in it.
- Messages are fetched from the server on demand: nothing is downloaded for offline use, so the profile holds no copy
  of a message body, and a tool that reads a message makes Thunderbird ask the server for it.
- Thunderbird logs in at startup and lists the folders by itself, a few seconds after the extension is ready. A
  reliable recipe: a first step with a `wait_after` of about 10 s, then a `listFolders` step with `refresh: true` and a
  `retry` on each folder the scenario uses, then a `searchMessages` step with a `retry` (see
  `scenarios/imap-reply-forward-draft.json`). After a tool has stored a message on the server, give Thunderbird a few
  seconds (`wait_after`) before a step that lists or searches that folder.

A scenario without `imap` runs exactly as before: no server is started and the profile has two accounts.

## Top-level keys

| Key | Type | Meaning |
|---|---|---|
| `name`, `description` | string | Free text, copied into the result. |
| `steps` | list (<= 50) | MCP tool calls, in order (see below). |
| `checks` | list (1 to 200) | Assertions evaluated at the end (see below). Required. |
| `prefs` | object | Preferences appended to the profile's `user.js` (boolean, integer or string <= 2000). |
| `startup_timeout` | integer 10-540 | Seconds to wait for the extension to start (default 150). |
| `tb_sandbox` | boolean | `false` disables Thunderbird's own process sandbox (default `true`; the container is the boundary either way). |
| `schema_watch` | list of tool names | Records the `inputSchema` property names of these tools (`phases.mcp.schemas`). |
| `tools_dump` | list of tool names | Records the full `tools/list` definitions (`tools_detail`) and a canonical SHA-256 of each (`tools_detail_sha256`), e.g. to compare a pull request with a release. |
| `bridge_env` | object (<= 10) | Environment variables for the bridge process only. Names must match `COMMONPOST_MCP_[A-Z0-9_]+` (e.g. `COMMONPOST_MCP_READ_ONLY`) or `THUNDERBIRD_MCP_[A-Z0-9_]+`; values are printable ASCII (<= 500). |
| `seed` | list (<= 10) | `{"folder": "127.0.0.1/Inbox", "messages": ["raw RFC 5322 message", ...]}` (1 to 20 messages, 5 MB in total): appended to mbox files of the profile before Thunderbird starts. |
| `imap` | object | `{"folders": {"INBOX": ["raw RFC 5322 message", ...], "Drafts": []}}`: starts a local IMAP server with these folders and messages and adds an IMAP account (`account3`, identity `id3`) to the profile. See [The IMAP account](#the-imap-account). |
| `seed_files` | list (<= 5) | `{"path": "Mail/<server folder>/msgFilterRules.dat", "content": "..."}` (<= 200 000 characters): filter rules written before Thunderbird starts, e.g. a rule made "by hand" in the filter editor. |
| `watch_prefs` | list of prefixes (<= 20) | Re-reads `prefs.js` every 0.2 s and records every change of matching lines (`prefs_timeline`); steps get `prefs_before`, `prefs_at_response` and `prefs_after_wait`. Thunderbird writes `prefs.js` about 0.5 s after a change, so shorter-lived states can be missed. |
| `inspect` | object | `{"prefs": [prefixes], "files": [paths]}`, see below. |
| `bridge_first` | `true`, `false` or seconds 0-60 | The MCP client starts before Thunderbird: the bridge is started and gets `initialize` and `tools/list` before Thunderbird. With `true`, Thunderbird is started once that `tools/list` is answered; with a number, that many seconds after it was sent, while it may still wait. The harness then waits up to 15 s for `notifications/tools/list_changed` and records it all in `cold_start` (see the `cold_start` check); the steps follow without a second `initialize`. |
| `xpi` | string | Path, relative to the received tree, of a prebuilt XPI to install instead of zipping `extension/` (e.g. a release artifact). |

Seeded mbox files have no `.msf` summary and Thunderbird does not index them by itself. A reliable recipe: an
`applyFilters` step on the folder with a `retry`, then a `getMessage` step with a `retry` until the message is found
(see `scenarios/attachments.json`).

## Steps

```json
{"id": "draft", "tool": "saveDraft", "arguments": {"to": "a@example.com"}, "timeout": 90,
 "draft_subject": "[x1]", "draft_wait": 30,
 "probes": [{"header": "To", "needle": "a@example.com"}]}
```

| Key | Meaning |
|---|---|
| `id` | Unique name `[A-Za-z0-9._-]`, referenced by checks. |
| `tool` | MCP tool name. |
| `arguments` | Tool arguments (object). May contain generators and values of earlier results (below). |
| `timeout` | Seconds, 1-180 (default 60). |
| `note` | Free text for readers. |
| `draft_subject` | After the call, wait up to `draft_wait` seconds (1-120, default 30) for a draft whose subject contains this text, and record its raw headers (`draft`). |
| `probes` | Up to 10 `{"header", "needle"}`: where did `needle` end up in that draft? See [Probes](#probes). |
| `part_probes` | Same, applied to the headers of each MIME part of the draft (3 levels, 30 parts). |
| `batch` | Consecutive steps with the same batch name are sent together and their responses awaited in parallel. |
| `retry` | `{"attempts": 1-20, "delay": 1-30}`: call again until the step succeeds (not with `batch`). |
| `wait_after` | Pause 0-120 s after the step (e.g. to let a timer fire). |
| `force_call` | Call the tool even when it is missing from `tools/list` (e.g. disabled by the user), to record the refusal. |

A step succeeds (`ok`) when the call returns a result that is not `isError` and whose text is not a JSON object with
an `error` field.

**Generators.** Anywhere in `arguments`, an object whose only key is `$lab_base64`, e.g.
`{"$lab_base64": {"bytes": 65536, "byte": 0}}`, is replaced when the call is sent by the base64 of `bytes` bytes
(1 to 32 MiB) of value `byte` (0-255, default 97). The result keeps the compact form and records the size, base64
length and SHA-256 in `generated_arguments`. This keeps scenarios and results small.

**Values of earlier results.** Anywhere in the `arguments` of a tool call, an object whose only key is `$lab_value`,
e.g. `{"$lab_value": {"step": "open", "path": "review.eventId"}}`, is replaced when the call is sent by the string or
number found at that dotted path (1 to 8 names of `[A-Za-z_][A-Za-z0-9_]*`) in the JSON value that starts the full
response text of the step `step`; whatever follows that value in the text (a note that a server adds after its JSON)
is ignored. This is how a scenario passes an identifier that a tool made up (a `reviewId`, an `eventId`) to a later
call. `step` must be an earlier step that is not in the same `batch`; this is checked when the scenario is loaded. A
boolean, `null`, a list, an object, `NaN` or an infinity is not a value. When the step has no text, its text does not start with JSON or
the path leads to no value, the call is not sent: the step fails (`ok` false) with an error such as `eventId: step
saved-state has no value at review.eventId`, it is not retried, and a step that names it fails the same way. The result keeps the compact
form.

**`labHttpIdle`.** A step whose `tool` is `labHttpIdle` calls no MCP tool: the harness opens a TCP connection to the
extension's HTTP port (read from its connection file), sends `arguments.send` (at most 4096 characters; by default a
request line and one header, never the end of the headers), then waits up to `arguments.wait` seconds (1-120, default
45) for the server to close the connection. The step's text is a JSON object `{"closed": bool, "closedAfter":
seconds, "received": first bytes}`, so `tool_result_contains` checks work on it. Use it outside a `batch`.

**`labKeys`.** A step whose `tool` is `labKeys` calls no MCP tool: it presses keys in a window of Thunderbird, as a
user would, to drive a dialog that a tool opens for review (the dialogs of `createEvent` and `createTask`; no scenario
drives a compose window). The harness uses `xdotool` on the lab's Xvfb display, which has no window manager: it waits
up to `arguments.wait` seconds (1-60, default 20) until exactly one visible window has `arguments.window` (printable
ASCII, 1-100 characters) in its title, gives that window the input focus, then sends `arguments.keys` (1 to 10 key
names, 150 ms apart) through the XTEST extension. A key name is a lowercase letter, a digit, `Escape`, `Return`, `Tab`,
`space` or `F1` to `F12`, with up to three of `ctrl+`, `shift+`, `alt+` in front, e.g. `ctrl+s`. With `arguments.gone`
true, the harness then waits up to `wait` seconds for that window to close. The step fails when no window, or more than
one, has the text in its title, when the window cannot be focused, or when `xdotool` fails or is not installed. The step's text is a JSON
object `{"window": title, "keys": [...], "windows": [titles of the visible windows before the keys], "closed": bool}`
(`closed` only with `gone`), so `tool_result_contains` checks work on it, e.g. `"closed": true`. The title of
Thunderbird's event dialog is `New Event: <title>`, and `Edit Event: <title>` once the event has been saved; that of
its task dialog is `New Task: <title>`. Use it outside a `batch` and without `retry`; `wait_after` applies.

## Checks

Every check is an object with a `type`, optional `note`, and optional `xfail` (a reason, e.g. a link to a publicly
tracked issue). A check marked `xfail` is reported as `xfail` when it fails and as `xpass` when it passes; neither
fails the run. The run passes when no check has status `fail` and the harness reported no error.

| Type | Keys | Passes when |
|---|---|---|
| `tool_ok` | `step` | the step succeeded |
| `tool_error_contains` | `step`, `contains` | the step failed and its error or text contains the text |
| `tool_result_contains` | `step`, `contains`, `present` (default true) | the step succeeded and its full response text contains (or does not contain) the text |
| `tool_result_count` | `step`, `contains`, `equals` | the step succeeded and its full response text contains the text exactly `equals` times (an integer, 0 or more; matches do not overlap) |
| `cold_start` | any of `answered`, `tools`, `min_tools`, `max_seconds`, `list_changed`, `capability_list_changed` (needs `bridge_first`) | the first `tools/list` of a `bridge_first` run was answered with a list (`answered`), of exactly `tools` or at least `min_tools` tools, within `max_seconds` of the request; `notifications/tools/list_changed` came after Thunderbird was up (`list_changed`); `initialize` declared `tools.listChanged` (`capability_list_changed`) |
| `tools_list_has` | `tool`, `present` (default true) | the tool is in `tools/list` (or, with `present: false`, is not) |
| `schema_has` | `tool`, `property` | the property is in the tool's `inputSchema` (tool listed in `schema_watch`) |
| `tool_json_equals` / `tool_json_contains` | `tool`, `path` (dotted, empty = whole tool), `equals` / `contains` | the value at that path of the tool definition equals / contains the value |
| `draft_exists` | `subject` | a draft's subject contains the text |
| `draft_count` | `subject`, `equals` | that many drafts match |
| `draft_header_contains` | `subject`, `header`, `contains` | a matching draft has that header containing the text |
| `draft_body_contains` | `subject`, `contains` | the full raw body (MIME included) of a matching draft contains the text |
| `draft_attachment` | `subject`, `filename`, `bytes`, `byte` (optional) | the decoded attachment has that size (and every byte equals `byte`) |
| `mailpit_total` | `equals` | mailpit captured exactly that many messages |
| `mailpit_header_contains` | `subject`, `header`, `contains` | a captured message whose subject contains `subject` has that header containing the text |
| `mailpit_body_contains` | `subject`, `contains` | the full raw body of such a message contains the text |
| `prefs_js_line` | `contains`, `present` (default true) | a line of the final `prefs.js` (read through `inspect.prefs`) contains the text, or none does |
| `file_contains` | `file`, `contains`, `present` (default true) | an inspected profile file contains (or does not contain) the text |
| `listed_filter` | `step`, `name`, optional `account`, `action_types`, `action_values`, `terms`, `enabled`, `absent` | exactly one filter with that name in the response of a `listFilters` step matches (`null` in `action_values` = not checked) |
| `filter_rule` | `file`, `name`, optional `actions`, `action_values`, `condition`, `condition_contains`, `condition_same_as`, `enabled`, `filter_type`, `absent` | exactly one rule with that name in an inspected `msgFilterRules.dat` matches; `condition_same_as` compares the condition byte for byte with another rule of the file |

## Inspection

- `inspect.prefs` (prefixes): Thunderbird is stopped cleanly (SIGTERM) after the steps so that it writes `prefs.js`;
  matching lines are recorded in `prefs_js`.
- `inspect.files` (<= 10 paths relative to the profile, e.g. `Mail/127.0.0.1/msgFilterRules.dat`): size, SHA-256 and
  content are recorded in `files`; a `msgFilterRules.dat` is also parsed into `filter_rules` (rules with name,
  enabled, type, condition and actions, as Thunderbird serialised them).
- Always recorded: up to 20 drafts (raw header lines, header names, lines with a bare CR, body excerpt), the size of
  every mbox file, and up to 20 messages captured by mailpit with their raw headers.

## Probes

A probe reports where a string ended up in a saved draft. Every occurrence is listed, and the probe gets the first
status in this order:

| Status | Meaning |
|---|---|
| `OWN_HEADER` | on a line of its own that starts with the named header (`Name:` in column 0) |
| `IN_BODY` | after the end of the header block |
| `FOLDED` | on a continuation line of some header |
| `EMBEDDED` | on the same line as another header |
| `RFC2047_ENCODED` | only in encoded form (`=?...?=`) |
| `ABSENT` | nowhere |
| `NO_DRAFT` | no draft matched `draft_subject` |

## Result

The result JSON contains, among others: `ok`, `errors`, `summary` (`pass`, `fail`, `xfail`, `xpass` counts),
`checks` (each with `check`, `ok`, `status` and `detail`), `pid1` (whether the harness runs as PID 1 of the
container) and `nondumpable`, `phases` (versions of Thunderbird, mailpit, Node.js and the extension, MCP server info,
XPI hash; with `imap`, the version of Dovecot and the number of messages the server reports per folder), `tools`,
`steps` (arguments, timing, response text), `drafts`, `mbox_folders`, `mailpit`, the optional inspection results, and
the tail of the Thunderbird, bridge, mailpit and Xvfb logs (`logs`; with `imap`, also that of the IMAP server). When
the add-on under test was instrumented for coverage (`scripts/coverage/instrument.cjs` in commonpost/thunderbird-mcp),
`coverage_hex` holds the hex bitmap of the statements of `api.js` it ran, read from `<profile>/cp-coverage.txt` (hex
digits only, at most 65,536); a normal build has no such field.

It is produced next to the code under test: treat it as data.
