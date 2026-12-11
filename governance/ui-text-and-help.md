# UI Text: Labels, Helper Text and Tooltips

> Authoritative standard for every piece of explanatory text in an interface: field labels, helper text, tooltips, info icons, option descriptions, empty states and confirmation copy. Written for someone who has never used the app.

## Purpose

Help text can be accurate and still useless. The common failure is text written by someone who already understands the system: options named after the data model, a required step hidden in a hover tooltip, a percentage field with no example. The person who built the screen reads it and nods; the person using it for the first time cannot work out what to do.

This standard makes explanatory text work for that first-time reader. It is mandatory for every application: web, desktop and mobile, including admin-only screens.

Related standards: [Settings Pages](/standards/governance/settings-pages), [UI Consistency](/standards/governance/ui-consistency), [Accessibility Standards](/standards/governance/accessibility-standards), [Notifications & Confirmations](/standards/governance/notifications-and-confirmations), [Documentation Standards](/standards/governance/documentation-standards).

## The Rules

1. **Write for someone who has never seen the app.** A capable adult, in a plain, respectful tone. Never assume they know how the system works inside.
2. **Say what it does in the reader's words.** No table, column, enum or code names ("Applies the discount to every line on the invoice", not "Sets `line_discount_mode` to `ALL`").
3. **When a setting depends on another screen, say where to go and what to click**, using the exact labels on that screen: "Open the client, click **Edit**, then choose a rate under **Billing**."
4. **Say what happens when a field is left empty.** "Leave empty to use the workspace's default currency."
5. **Give an example for every number, percentage, date or format.** "Enter 15 to keep 15% back: an invoice of £200 then pays out £170."
6. **Give every non-obvious option a one-line description.** Put the recommended option first and label it "(recommended)". Never use an unexplained "(default)": describe in words what happens if nobody changes it.
7. **Keep it short.** One idea per sentence, under about 20 words. Helper text at most three sentences; a tooltip at most about 50 words. Anything longer belongs in the documentation, linked.
8. **Required information is never tooltip-only.** Tooltips are invisible on touch screens and easy to miss with a keyboard. Anything a person needs to complete the field goes in always-visible helper text. Info icons are focusable, have an accessible name, and open on tap (MUI: `enterTouchDelay={0}`).
9. **Use the same word for the same thing everywhere.** If it is a "project" on one screen, it is never a "workspace" or "job" on another.
10. **Keep it true.** Change the text in the same pull request as the behaviour it describes.
11. **House style.** UK English, sentence case, never an em dash. No "simply", "just" or "easily": if it were easy, it would not need help text. Dates and times in examples and copy are UK: "14/12/2026" or "Mon 14 Dec", 24-hour "15:30", never a US date or AM/PM.

## Where Each Kind of Text Goes

| Text | Put it in | Not in |
| ---- | --------- | ------ |
| What the field is | The **label**: a noun or short imperative, sentence case | A placeholder (it disappears on typing) |
| What it does, what empty means, an example | **Helper text** under the field, always visible | A tooltip |
| How to make an option work (a step on another screen) | Helper text under the control, updated to match the chosen option | The option's label |
| Optional background, the "why" | A **tooltip** or info icon beside the label | Required steps |
| What each choice in a select or radio group means | A one-line **description** under each option | A separate help page |
| Why a list is empty, or only shows some items | The **empty state** or the picker's helper text: which items are listed and why | Silence |
| What a switch changes elsewhere | One sentence of helper text under the switch | Nowhere |

## Patterns

### A select with explained options

Keep each option's label, one-line summary and "how to make this work" text in **one constant array** beside the component, so the menu, the caption and any guide stay in step:

```tsx
const PAYOUT_OPTIONS = [
  {
    value: 'monthly',
    label: 'Monthly (recommended)',
    summary: 'Paid on the first working day of each month.',
    howTo: 'Nothing else to set up.',
  },
  {
    value: 'on-request',
    label: 'On request',
    summary: 'Paid only when someone asks for it.',
    howTo: 'Open the person, click **Edit**, then turn on **Can request payouts**.',
  },
] as const;
```

- Render each menu item on two lines: the label (`body2`), then the summary (`caption`, `whiteSpace: 'normal'`).
- Set the select's `renderValue` to show only the label; otherwise MUI shows both lines in the closed box.
- Under the select, show the chosen option's `howTo` text.
- Reordering options and rewording labels changes no stored values. Never change a stored value to fix wording.

### Rewriting a confusing screen

Read the code each setting drives before writing a word. Then, for every field: name it in the reader's words, say what empty does, add a worked example to any number, and add a sentence under any switch that changes how something behaves elsewhere.

## Anti-Patterns

| Anti-pattern | Instead |
| ------------ | ------- |
| Option names taken from the enum or column | The reader's words, with a one-line description |
| A required step only in a hover tooltip | Always-visible helper text |
| "Enter a percentage" with no example | A worked example with real-looking numbers |
| "(default)" after an option | "(recommended)" first, and what happens untouched, in words |
| A picker that silently lists only some items | Helper text saying which items appear and why |
| Help text describing old behaviour | Text changed in the same PR as the behaviour |
| "Simply click…", "Just enter…" | The instruction, without the reassurance |

## Checklist

- [ ] Every string read against the code it describes
- [ ] No table, column, enum or code names in labels, helper text or options
- [ ] Every cross-screen dependency says where to go and what to click, with exact labels
- [ ] Every field says what empty means; every number, date or format has an example
- [ ] Every non-obvious option has a one-line description; recommended first; no bare "(default)"
- [ ] Nothing required lives only in a tooltip; info icons are focusable, named and open on tap
- [ ] Sentences under about 20 words; helper text at most three sentences; tooltips at most about 50 words
- [ ] Same word for the same thing on every screen
- [ ] UK English, sentence case, no em dash, no "simply", "just" or "easily"
- [ ] Dates and times shown the UK way (14/12/2026, 15:30), including in examples and placeholders
