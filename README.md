# Prompt Deck - a data-only DSH Mobile plugin

Prompt Deck is a **sample.prompt-deck** declarative plugin pack for DSH Mobile: a prompt library for
AI chat that lives entirely in one JSON file. The app interprets the file with its own renderer; the
repository contains no code.

## What it does

- Adds a non-docked **Prompt Deck** page (`deck`, dock icon spark) with four decks of three copy-ready
  prompts each: Writing, Coding, Review and Research.
- A **SURPRISE ME** randomizer over eight prompt starters, for when the empty composer is the
  problem rather than the wording.
- A **flashcard deck** on prompt anatomy (context, role, output shape, stop condition) and a chips row
  of quick asks.
- A banner with the review prompt one tap away, plus four page copy actions (one per deck) that put
  the flagship prompt on the clipboard through the new **copy** action.
- A **PROMPT DECK** card on the Your computers page with the library stats and a shortcut into the
  deck.
- Two composer chips, **PROMPT** and **REVIEW**, that insert starter text into the draft.

## Component showcase

| Surface | Components | Local interaction |
|---|---|---|
| Prompt Deck page | heading, paragraph, randomizer, flashcards, chips, accordion, banner | random pick on SURPRISE ME, flashcard reveal and paging |
| Profile card (Your computers) | stats | none (action only) |
| Composer | PROMPT / REVIEW chips | inserts text into the draft |

This pack is the component-ecosystem showcase for the two content-heavy interactive families: the
randomizer picks one of eight starters without leaving the page, and the flashcards flip in place.
Neither writes anything; state dies with the page.

## Actions

| Where | Label | Type | Effect |
|---|---|---|---|
| Deck page | COPY WRITING | copy | copies the writing prompt template |
| Deck page | COPY CODING | copy | copies the coding prompt template |
| Deck page | COPY REVIEW | copy | copies the hostile-review prompt |
| Deck page | COPY RESEARCH | copy | copies the research prompt |
| Deck page | OPEN SESSIONS | open-screen | switches the dock to Sessions |
| Deck banner | COPY REVIEW / OPEN SESSIONS | copy / open-screen | same review prompt, or Sessions |
| Profile card | OPEN DECK | open-page | opens the deck page |

Every copied prompt is real working text with angle-bracket slots for you to fill. The review prompt
is the flagship: it asks for the three weakest claims, the missing evidence and the first question a
reviewer will ask, then a rewrite of the section that matters most.

## Install from Git

1. Open the app and go to **Settings -> Plugins**.
2. Tap **INSTALL PLUGIN**.
3. Choose **FROM GIT REPOSITORY**.
4. Paste the repository URL:

   https://github.com/James0507-cell/dsh-plugin-prompt-deck

5. Check the preview (id `sample.prompt-deck`, name "Prompt Deck", version `1.0.0`) and confirm.

The archive is fetched, `dsh-plugin.json` is found at the repository root, the file is validated against
the pack schema, and only then installed as `files/plugins/sample.prompt-deck.json`.

## Or install from the raw file

Download <https://raw.githubusercontent.com/James0507-cell/dsh-plugin-prompt-deck/main/dsh-plugin.json>,
then use **Settings -> Plugins -> INSTALL PLUGIN -> FROM FILE**.

## It is data only

- No code, no scripts, no network calls, no storage. The packed prompts are strings; copying one
  writes to the clipboard and shows a toast.
- Actions are the app's closed vocabulary: `open-screen`, `open-page`, `toast`, `copy`,
  `set-plugin-enabled` and `set-config`.
- Strict JSON: an unknown field is an install error, not a silently ignored key.
- Limits: 64 KiB, 12 pages, 8 blocks per slot, 24 rows and 6 actions per body/card, 18 components per
  body/card, 12 entries per list component, 8 composer chips.

## Files

- `dsh-plugin.json` - the whole plugin (pack schema `apiVersion` 1).
- `README.md` - this file.
- `LICENSE` - MIT.

The plugin id `sample.prompt-deck` is reserved by this repository.
