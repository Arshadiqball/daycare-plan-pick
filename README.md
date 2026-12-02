# daycare-plan-pick

Parents choosing a plan from a rate sheet.

The plan is copied from the rate sheet.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/daycare-plan-pick
```

Manual:

```bash
cp -r skills/daycare-plan-pick ~/.claude/skills/daycare-plan-pick
```

## Command

```bash
python skills/daycare-plan-pick/scripts/check.py check skills/daycare-plan-pick/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
