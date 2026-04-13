# README.md
## FASTLANDER: Make Landing Pages Fast

FASTLANDER is a ruleset designed for **Claude Code (Opus, Sonnet)** to replicate existing landing pages from MHTML files and rebuild them as clean, editable, developer-friendly code.

This repository contains two important files:

- `README.md` (this file): explains how to use FASTLANDER
- `FASTLANDER.md`: the ruleset Claude must follow

---

## What FASTLANDER does

FASTLANDER forces Claude Code to:

- copy the structure of an existing landing page
- rebuild it as modern production-ready code
- keep spacing and layout identical
- replace branding with your own assets
- implement modern motion design and responsiveness
- generate legal pages if requested

---

## How to use FASTLANDER with Claude Code

### Step 1: Get the landing page you want to copy
Download the landing page as a **Single Page MHTML file**.

Most browsers allow this via:
- Save Page As
- Format: Webpage, Single File (*.mhtml)

---

### Step 2: Prepare your project assets
You must prepare these assets for Claude:

- Fonts
- Brand identity (colors, logos, style rules)
- Content (headlines, paragraphs, CTAs)
- Any images/icons you want used
- Requested changes (edits, modifications, improvements)

---

### Step 3: Attach everything to Claude Code
In Claude Code, attach the following files:

- the MHTML reference file
- your fonts folder/files
- your content file(s)
- your brand identity file(s)
- any extra assets (images, logos)
- `FASTLANDER.md`

---

### Step 4: Tag attachments inside the prompt
In your Claude Code prompt, tag the assets like this:

- `@MHTML_REFERENCE`
- `@FONTS`
- `@CONTENT`
- `@BRAND_IDENTITY`
- `@ADDITIONAL_ASSETS`
- `@REQUESTED_CHANGES`

Example prompt:

```text
Rebuild this landing page based on the attached MHTML.

@MHTML_REFERENCE
@FONTS
@CONTENT
@BRAND_IDENTITY
@ADDITIONAL_ASSETS
@REQUESTED_CHANGES

Follow FASTLANDER.md strictly.
