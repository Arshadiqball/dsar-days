# dsar-days

People stating the deadline for a data access request.

The day count is the number in the policy.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/dsar-days
```

Manual:

```bash
cp -r skills/dsar-days ~/.claude/skills/dsar-days
```

## Command

```bash
python skills/dsar-days/scripts/check.py check skills/dsar-days/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
