---
name: daycare-plan-pick
description: "Checks that the daycare plan you name is on the rate sheet. Use when enrolling or changing a daycare plan."
license: MIT
---

# Daycare plan

The plan is copied from the rate sheet.

This is for Parents choosing a plan from a rate sheet. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the quotes you were actually given, then the one you are choosing.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "quotes": [
    "three days 900",
    "five days 1400"
  ],
  "chosen": "three days 900"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show which quote you picked. Do not type a third price.

Ask: Ship it, or change it?
