# Keyboard shortcuts & quick entry

A one-page reference for driving the Caseload Manager without reaching for the mouse.

> **⌘ vs Ctrl** — on macOS use **⌘ Command**; on Windows/Linux use **Ctrl**.
> Everything else is identical.

## Global

| Shortcut | Action |
| --- | --- |
| **⌘/Ctrl + K** | Open or close the **command palette** (works from any screen) |
| **Alt + E** | **New task** quick entry, from anywhere (ignored while a dialog is already open) |
| **Esc** | Close the front-most thing, one layer at a time: command palette → dialog → patient panel |
| **Tab** / **Shift + Tab** | Move between the fields of an open dialog; focus wraps around and stays trapped inside it |

## Command palette — ⌘/Ctrl + K

The palette is the fastest way to move around the app.

| Key | Action |
| --- | --- |
| **↑ / ↓** | Move through the results |
| **Enter** | Run the highlighted result |
| **Esc** | Close the palette |

The top result is highlighted the moment the palette opens, so **Enter** runs it immediately. Just start typing to filter.

Things you can do from the palette:

- **Jump** to Today, Tasks, Patients, Diary or Settings
- **Filter** the task list: Overdue, Tasks due today, Quick wins
- **Long waits** — open the Patients view filtered to long-waiting patients
- **New task…** and **New patient…**
- **New document…** — pick a letter template (outcome letter, assessment summary, supervision record)
- **Run a template by name** — type “outcome” and pick the template
- **Open a patient** — type a name or patient ID
- **Open a task** — type part of its title
- **Create a task on the spot** — type anything and pick **Add task "…"**

## Letter templates

Open **Settings → Letter templates** to edit the built-ins or create your own. A template is a name, a list of form fields and a body with `{{placeholders}}`.

- **Run one:** patient panel → **＋ New document**, or **Ctrl/⌘ + K** → the template’s name.
- **Fill it in:** the form asks only for the clinical content; patient details, today’s date and your letterhead fill themselves in.
- **Copy it:** **Generate letter** shows the finished text, then **Copy letter** puts rich text on the clipboard — bold, italics and bullets survive a paste into Word, Outlook or most email tools. Nothing generated is stored.
- **Formatting in the body:** `**bold**`, `*italic*`, `- bullet`, `## heading`. Wrap optional sections in `{{#if field}} … {{/if}}` and they vanish when the field is empty.
- **Placeholders:** start typing `{{` and use the chips under the body editor. Every field you add is available as `{{fieldKey}}`; date fields also offer `{{fieldKeyISO}}` and `{{fieldKeyShort}}`.

### Custom forms with rich choices

- **Field types:** text, textarea, number, date or dropdown. Each field gets a short *label* (what the form asks) and a *token* (its placeholder in the body).
- **Choices with a pasted sentence:** in a dropdown field, enter one choice per line in the options box — a short label on its own (`Healthy`) or `Label | sentence to paste` (`Mild | symptoms of depression were mild`). The form shows the short label; the letter pastes the full sentence.
- **Conditional questions:** under a field, pick *Show only when* → another dropdown field, *answer is exactly* / *answer contains* → the matching answer. Those questions stay hidden until the answer fits, and an unanswered hidden question is skipped (never blocks on Required).
- **Dropdown rules:** a dropdown whose every choice has an empty value (e.g. `No |`) leaves the placeholder blank rather than writing “No” into the letter.
- **Automatic PHQ-9 / GAD-7 categories:** when a template has a `pHQ9Score` or `gAD7Score` field alongside its category dropdown, typing the score selects the severity automatically — 0–4 minimal/none, 5–9 mild, 10–14 moderate, PHQ-9 15–19 moderately severe, PHQ-9 20–27 / GAD-7 15–21 severe. You can still change the dropdown by hand; the next score edit re-applies the band.

### Import an Obsidian form

If you use the Obsidian **Modal Forms** + **Templater** workflow, bring it over instead of rebuilding it: **Settings → Letter templates → Import Obsidian form…**

1. **Choose Forms.json** — your Modal Forms export. Each form becomes a template: dropdowns keep their short labels and paste the long sentences, and conditions (isExactly / contains) become *Show only when* rules.
2. **Choose letter .md** *(optional)* — the Templater letter that fills the form. Anything written as `<% result.get("Field") %>` or `result.get("Field")` becomes a `{{fieldToken}}` in the body, keeping all your prose, bold and bullets. Fields named in the letter but missing from the form are added as plain text fields.
3. **Create template** — then open **Edit** to check the body; only the letterhead (`{{letterhead.clinic}}`, `{{letterhead.clinician}}`, `{{letterhead.role}}`) and patient details fill themselves in, exactly as in the app’s own templates.

Without a letter file the importer starts every field out on its own `**Label**` line, ready to restructure.

## Quick-add a task (Tasks view)

In the Tasks view, type into the **"Add a task…"** box and press **Enter** (or click **Add**). The text understands simple dates and durations:

| Type this | And it sets |
| --- | --- |
| `today`, `tomorrow`, `tom` | the due date |
| `next week` | due in 7 days |
| `in 3 days`, `in 2 weeks` | a relative due date |
| `monday` … `fri` (or `next mon`) | the next matching weekday |
| `30m`, `1h`, `45 min` | the estimated duration |

Examples:

- `call Sam tomorrow 30m` → task "call Sam", due tomorrow, 30 min
- `chase GP referral in 2 days 15m`
- `write letter next friday 1h`

After adding, focus stays in the box so you can keep typing the next task.

## Dialogs (task, patient, event, import)

| Key | Action |
| --- | --- |
| **Esc** | Close the dialog without saving |
| **Tab** / **Shift + Tab** | Cycle through fields (focus stays inside the dialog) |

## Patient panel (the drawer)

Opening a patient shows their details as an editable form, so you can change any value by hand and save.

| Key | Action |
| --- | --- |
| **Enter** (in Name, Pathway, Status or Days) | Save the details |
| **Esc** | Close the panel |

Patient ID is fixed (linked tasks use it), and **Notes** has its own **Save notes** button.

## Not keyboard, but handy

- **Diary (Day view):** click an empty time slot to create a 30-minute event, or click-and-drag down a column to set a custom length. Click an existing event to edit it.
- **Today:** click the **Overdue** / **Quick wins** pills to expand the people and tasks behind the count.

## Not available yet

These are **not** bound to keys at the moment:

- Switching views directly (use **⌘/Ctrl + K** → "Go to …")
- Moving between days/weeks/months in the Diary
- Completing a task from the keyboard

Only the global shortcuts above plus the quick-add field are keyboard-driven.
