# 0011. CodeClimate output for editors, and the flags vscode-ansible sends

Status: accepted

## Context

A user asked to run astl inside VS Code instead of ansible-lint (issue #18).
The Red Hat Ansible extension already lets a user replace the linter: its
`ansible.validation.lint.path` setting names the executable. Its language
server then runs, from the workspace folder:

```text
<lint.arguments> [-c "<nearest .ansible-lint>"] --offline --nocolor -f codeclimate [--fix] "<absolute file path>"
```

`--fix` is added only when `ansible.validation.lint.autoFixOnSave` is on,
which is not the default. The server parses stdout as a JSON array of
CodeClimate issues. It needs `check_name`, `location.path` (joined onto the
workspace folder) and a begin line, under either `location.positions.begin` or
`location.lines.begin`. It reads `severity` (`major` is an error, `minor` a
warning, anything else an error), `description` and `url`. On a non-zero exit
it still parses stdout when stdout is non-empty, and ignores the exit code; on
an empty stdout it shows the process error in a popup.

astl rejected `--offline` as an unknown flag and had no CodeClimate format, so
every save produced that popup.

## Decision

**`-f codeclimate` is a third output format, and like SARIF it answers to its
consumer, not to upstream** (ADR 0007). pep8 stays the only parity surface;
nothing compares astl's CodeClimate document with ansible-lint's.

Each finding becomes one issue:

| Field | Value |
|---|---|
| `type` | `"issue"` |
| `check_name` | the rule tag in the `--ids` taxonomy, upstream by default, so it matches `skip_list` and `# noqa` |
| `description` | the message in the same taxonomy |
| `severity` | `"minor"` for a warning finding, `"major"` otherwise |
| `url` | upstream's page for the base rule, as SARIF's `helpUri` |
| `location.path` | the path astl prints, relative to the working directory |
| `location.positions.begin` | `{line, column}`, when the finding has a column |
| `location.lines.begin` | the line, when it has none |

The positions/lines split is the shape ansible-lint emits, so a consumer
written against ansible-lint reads both. A column is never invented.

Ignored findings are kept, with `"minor"` severity, as in every other format.
The output is always a JSON array: `[]` on a clean run, never empty stdout.

**A file astl could not check is reported as an issue.** The language server
ignores the exit code whenever stdout holds JSON, so exit 3 alone would leave an
unparsable file looking clean. Each such file becomes an issue with
`check_name` `astl[unchecked]`, severity `"major"`, line 1, and the reason as
`description`, and the run still exits 3. The id is astl's own in both
taxonomies: it names no ansible-lint rule, so no `skip_list` entry or `# noqa`
can hide it. Failures that happen while walking a directory carry no file a
consumer could anchor to; they stay on stderr and in the exit code only.

**`--offline` and `--nocolor` are accepted and do nothing**, in every format:
astl never uses the network and never colours its output.

**`--fix` is refused**, with a message naming the setting to turn off, and exit
1. astl does not rewrite files, and accepting the flag would let the editor
imply that a fix ran. With stdout empty, the extension shows the message in a
popup, which is where the user needs it.

**Every other unknown flag stays fatal.** Flags such as `--profile`, `-x` or
`--rulesdir` change which findings a run reports. Dropping them would produce a
different verdict without saying so; the user moves that policy into
`.ansible-lint` instead.

## Alternatives rejected

- **No stdout on exit 3**, so the extension cannot miss it. It would raise a
  popup on every save of a half-typed file and discard that run's findings.
- **A permissive flag parser** ignoring unknown ansible-lint flags. Rejected for
  the reason above.
- **A user-side wrapper converting SARIF**, or a dedicated astl extension. The
  first needs `jq` and a script per user; the second duplicates the YAML and
  schema validation the existing extension already runs.
- **Parity with ansible-lint's CodeClimate output**, including its `fingerprint`
  and `categories`. No consumer in view reads them, and a published hash would
  become a contract astl cannot derive the same way.

## Consequences

- With `ansible.validation.lint.path` set to astl, `lint.arguments` empty and
  `autoFixOnSave` off, the extension shows astl's findings on open and save.
- Execution environment mode ignores `lint.path` and runs `ansible-lint` in
  the container, so it is out of reach unless astl is in the image.
- The diagnostics still read `ansible-lint` as their source: the extension hard
  codes it.
- The CodeClimate fields above are a published contract: a field's meaning does
  not change once released, and adding one is compatible.
