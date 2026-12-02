# log-field-allow

People adding structured log fields that exist.

Every field is on the log schema.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/log-field-allow
```

Manual:

```bash
cp -r skills/log-field-allow ~/.claude/skills/log-field-allow
```

## Command

```bash
python skills/log-field-allow/scripts/check.py check skills/log-field-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
