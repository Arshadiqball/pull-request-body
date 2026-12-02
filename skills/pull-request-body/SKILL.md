---
name: pull-request-body
description: "Requires Summary and Test plan headings, and the test plan is at least three words. Use when writing a pull request description."
license: MIT
---

# Pull request body

The body contains Summary and Test plan. n/a is not a test plan.

This is for People opening a pull request reviewers can test. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

List the files you touched and what you ran.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "files": [
    "invoice.py"
  ],
  "body": "Summary: Reject an invoice whose lines do not add up. Test plan: Ran the invoice total tests locally."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the body.

Ask: Ship it, or change it?
