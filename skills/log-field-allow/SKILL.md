---
name: log-field-allow
description: "Checks that every log field is on the schema. Use when writing a log line or a logging guide."
license: MIT
---

# Log fields

Every field is on the log schema.

This is for People adding structured log fields that exist. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "request_id",
    "invoice_id",
    "status"
  ],
  "used": [
    "request_id",
    "status"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
