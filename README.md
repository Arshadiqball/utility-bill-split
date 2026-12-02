# utility-bill-split

Housemates splitting an electric and gas bill.

The lines add up to the bill total.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/utility-bill-split
```

Manual:

```bash
cp -r skills/utility-bill-split ~/.claude/skills/utility-bill-split
```

## Command

```bash
python skills/utility-bill-split/scripts/check.py check skills/utility-bill-split/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
