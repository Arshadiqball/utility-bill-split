---
name: utility-bill-split
description: "Checks a utility split against the bill total. Use when dividing a household utility bill."
license: MIT
---

# Utility split

The lines add up to the bill total.

This is for Housemates splitting an electric and gas bill. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste each line amount, then the total you want to state.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "rows": [
    {
      "name": "electric",
      "amount": 40
    },
    {
      "name": "gas",
      "amount": 22
    }
  ],
  "total": 62
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the lines and the total. Do not send it until the total matches.

Ask: Ship it, or change it?
