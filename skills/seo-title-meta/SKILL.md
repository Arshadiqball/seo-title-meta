---
name: seo-title-meta
description: "Title is 15 to 60 characters, description is 50 to 160, and the title contains the keyword. Clickbait lines are banned. Use when writing a title tag, a meta description, or a search snippet."
license: MIT
---

# SEO title and meta

Title length, description length, and the keyword in the title. No you won't believe, shocking, or one weird.

This is for People writing a title tag and a meta description. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the keyword and the page's real point.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "keyword": "invoice total",
  "title": "Invoice total must match the lines",
  "description": "How to check that an invoice total equals the sum of its lines before you send it."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the title, the description, and both character counts.

Ask: Ship it, or change it?
