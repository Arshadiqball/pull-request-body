# pull-request-body

People opening a pull request reviewers can test.

The body contains Summary and Test plan. n/a is not a test plan.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pull-request-body
```

Manual:

```bash
cp -r skills/pull-request-body ~/.claude/skills/pull-request-body
```

## Command

```bash
python skills/pull-request-body/scripts/check.py check skills/pull-request-body/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
