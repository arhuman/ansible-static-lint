# Using astl in an editor

astl writes the CodeClimate JSON that the Red Hat Ansible extension for VS Code
reads from its linter, so the extension can run astl in place of ansible-lint
and show its findings on open and save. The design is recorded in
[ADR 0011](adr/0011-codeclimate-for-editors.md).

## VS Code

Install astl, then set these in your user or workspace `settings.json`:

```json
{
  "ansible.validation.lint.enabled": true,
  "ansible.validation.lint.path": "/absolute/path/to/astl",
  "ansible.validation.lint.arguments": "",
  "ansible.validation.lint.autoFixOnSave": false,
  "ansible.executionEnvironment.enabled": false
}
```

- `lint.path` must be the absolute path to the binary (`which astl` prints it).
- `lint.arguments` stays empty. The extension already passes
  `-f codeclimate`, and adds `-c` with the nearest `.ansible-lint`, which
  astl reads. A flag astl does not know, such as `--profile`, makes every run
  fail; put that policy in `.ansible-lint` instead.
- `autoFixOnSave` must be off. With it on, the extension adds `--fix`, which
  astl refuses with a message naming this setting, since it never rewrites
  files.
- Execution environment mode runs `ansible-lint` inside the container and
  ignores `lint.path`, so it has to be off.

The extension sends `--offline` and `--nocolor` on every run. astl accepts
both and ignores them: it never uses the network and never colours its output.

## What you see

Each finding is a diagnostic at its line, and at its column when the rule
reports one. A warning, including a finding demoted by
`.ansible-lint-ignore`, shows as a warning; anything else as an error. The
rule name links to ansible-lint's page for it. `--ids native` in
`lint.arguments` switches the names and wording to astl's own taxonomy.

A file astl could not check, because it is unreadable or not valid YAML, shows
one `astl[unchecked]` error on line 1 carrying the reason.

## What you lose compared with ansible-lint

- The 11 ansible-lint rules that need the Ansible runtime are never evaluated;
  [docs/scope.md](scope.md) lists them. Their silence is not a pass.
- No automatic fixes: `--fix` is refused.
- No execution environment mode, unless astl is installed in the image.
- The diagnostics still read `ansible-lint` as their source, because the
  extension hard codes that label.
