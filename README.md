# Sleepy

A Claude skill for writing business updates, memos and letters that explain their reasoning instead of announcing conclusions. It is an homage to Nick Sleep and Qais Zakaria and the letters they wrote to the partners of the Nomad Investment Partnership.

## Why the Nomad letters

From 2001 to 2014, Nick Sleep and Qais Zakaria ran the Nomad Investment Partnership and wrote to their partners twice a year. The fund did very well, but the letters are why people still talk about it. They were patient and candid. They took the reader's intelligence for granted and were funny in a dry, English way. They taught as much as they reported. They named mistakes in the first person, with numbers. They went back to what earlier letters had predicted and marked their own homework. And they kept asking where the business would be in ten years, not next quarter.

Most business writing does the opposite: it reports the number, explains away the miss and promises remediation. Sleepy tries to bring some of the Nomad habits to ordinary work. That means quarterly updates, programme letters, post-mortems and the Slack post about the migration running late.

The skill copies the way of thinking, not the subject. It is not about investing, and it won't drop Nomad's vocabulary into your status report.

### Read the originals

Stripe Press has published the full collection as a book. It includes a new prologue by Nick Sleep and a foreword by John Collison:

**[Nomad Letters: The Full Collection of the Nomad Investment Partnership Letters to Partners, 2001–2014](https://stripe.press/book/nomad-letters)** (Stripe Press)

If you like what this skill does, buy the book. Everything good here comes from it.

## What the skill does

- **Explains the why.** A section usually runs from a provocation to a concrete story, then a principle, a test of that principle, and what it means for the reader.
- **Owns mistakes.** Mistakes are named early, in the first person, with numbers. It separates the things done wrong from the things not done.
- **Keeps score.** In a series, it goes back to what earlier pieces claimed and says how that held up.
- **Fits the medium.** You get a full letter, a memo, or a 200-word note.
- **Invents nothing.** It asks for the facts, anecdotes and quotations it needs, or leaves `[placeholders]`.
- **Sounds English.** The humour is dry and understated, the spelling is British by default, and the words are plain.

## Example

**Before:**

> Q3 adoption of the AI assistant was 34% against a 50% target, driven by change-management challenges. Remediation actions are underway.

**After:**

> Adoption reached a third of staff, against our hope of a half. Oh dear. It would be convenient to blame the calendar, but the truer answer is that we built the tool before we understood the job it was meant to do: a mistake, and mine.
>
> So, what is to be done? A curious thing happened in the one team where usage doubled. Nobody trained them. Their manager simply stopped accepting first drafts that had not been run past the assistant. The tool did not change; the default did.

## Install

### Claude Code

Add this repository as a plugin marketplace, then install the plugin:

```
/plugin marketplace add blanchomme/sleepy
/plugin install sleepy@sleepy
```

### Claude.ai or the Claude desktop app

Download [`skills/sleepy/SKILL.md`](skills/sleepy/SKILL.md), put it in a folder named `sleepy`, zip the folder, and upload it under **Settings → Capabilities → Skills**.

## Use

Ask for it by name:

> Write this quarter's update to the leadership team in Sleepy style. Here are the numbers and what went wrong: …

> Sleepy, short note: the migration is two weeks late because the old data was dirtier than we thought.

The more specifics you give it, the better it writes. The style depends on real numbers, real stories and real mistakes. If you leave any of them out, it will ask for them.

## Credits

This skill is an independent homage. It has no connection to Nick Sleep, Qais Zakaria, the Nomad Investment Partnership or Stripe Press, and none of them endorse it. It contains no text from the letters.

## Licence

[MIT](LICENSE)
