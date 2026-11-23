# Microcopy

[Vale](https://vale.sh) styles for the text inside an interface: button and
menu labels, error messages, empty states, confirmations, tooltips, and
placeholder text. Labels that name what they do, errors that say what to do
next, and confirmations that ask about the action rather than the reader.

Works on UI strings in two places: the i18n files an app loads them from,
read through the `I18n` View the package ships, and the
[Markdown](https://docs.vale.sh/formats/markdown) or
[HTML](https://docs.vale.sh/formats/html) where a spec or a help page quotes
them. The label rules, `SentenceCase`, `ButtonVerb`, `LabelLength`,
`LabelPeriod`, and `Ellipsis`, run only on locale files, where the View can
tell a label from a message by its key; in a document, the rest of the rules
run on all the prose.

## Install

Requires Vale 3.21.0 or later.

```ini
StylesPath = styles
Packages = Microcopy

[*.{md,html}]
BasedOnStyles = Microcopy

[locales/*.{json,yml}]
BasedOnStyles = Microcopy
View = I18n
```

```console
$ vale sync
```

`Microcopy` is in the [package library](https://vale.sh/explorer), so the
name is enough. To pin a version, give its release URL instead:
`https://github.com/jdkato/microcopy/releases/download/<version>/Microcopy.zip`.

## Rules

| Group | Rules | Examples flagged |
| ----- | ----- | ---------------- |
| Labels | `SentenceCase`, `ButtonVerb`, `LabelLength`, `LabelPeriod`, `Ellipsis` | `Save Changes`, `OK`, `Submit`, a ten-word button, `Billing details.`, `Copy…` |
| Errors | `Blame`, `Harsh`, `Vague` | `You entered an invalid date`, `Illegal character`, `Something went wrong.` |
| Filler | `Please`, `Successfully` | `Please enter your email`, `File successfully uploaded` |
| Links | `ClickHere`, `ClickTo` | `click here`, `Click here to reset your password` |
| Confirmations | `AreYouSure`, `WantTo` | `Are you sure?`, `Do you want to delete this file?` |
| Tone | `Exclamation` | `Saved!` |
| Empty states | `EmptyState` | `No data`, `Nothing here` |

Every rule file starts with a comment explaining what it checks. Rules with
one right answer carry a fix: `Save Changes` becomes `Save changes`,
`Click here to reset` becomes `Reset`, `Copy…` becomes `Copy`, and an
editor can apply it in one step. Rules that need a decision only you can
make, such as which verb belongs on an `OK` button, say what to write and
leave the writing to you.

## The I18n View

The View reads every string in a JSON or YAML locale file, flat keys and
nested ones alike, and lints each once. A string is a `label` when its key
names a control, and a `message` otherwise:

- A key that ends in `button`, `btn`, `cta`, `action`, `label`, `menu`,
  `tab`, `title`, `heading`, or `link`, on its own or as the last part of a
  longer name: `save_button`, `saveButton`, `settings.pageTitle`.
- Any key directly inside a map named `buttons`, `actions`, `labels`,
  `menu`, `tabs`, `nav`, `links`, or `titles`.

```json
{
  "nav": { "home": "Home", "accountSettings": "Account settings" },
  "editor": {
    "saveButton": "Save",
    "saved": "Project saved."
  }
}
```

Here the two `nav` strings and `saveButton` are labels, and `saved` is a
message. The label rules read labels only; the rest read every string. An
alert points at the string in the locale file.

Two limits follow from how the View works:

- A string that appears more than once can be reported on the line of its
  first appearance. Vale places a value by searching for its text, so two
  identical strings, one a label and one a message, can trade lines.
- Strings in a list, such as `"buttons": ["Save", "Cancel"]`, are read as
  messages. Only a map groups labels.

## Configuration

Limits are parameters, so you can change them without editing the rule:

```ini
[locales/*.json]
BasedOnStyles = Microcopy
View = I18n
Microcopy.LabelLength[max] = 3
Microcopy.Exclamation = NO
```

`SentenceCase` lowers every word after the first, so add product names and
other proper nouns to a [vocabulary](https://docs.vale.sh/keys/vocabularies)
to keep them capitalized.

## What it doesn't check

Whether a label fits its button, whether a string is translated, and whether
an error appears at the right moment are in the interface, not the text. A
rule reads one string at a time, so it can't tell that the title of a dialog
and its buttons disagree, or that an ellipsis is on a command that really does
open a dialog: `Ellipsis` flags only commands that almost never do, such as
`Save` and `Copy`.

## Sources

Each rule links to the guidance it enforces, and an alert carries that link.

| Rules | Source |
| ----- | ------ |
| `SentenceCase` | [Microsoft Style Guide: Capitalization](https://learn.microsoft.com/en-us/style-guide/capitalization) |
| `LabelLength`, `LabelPeriod` | [Windows apps: Writing style](https://learn.microsoft.com/en-us/windows/apps/design/style/writing-style) |
| `Ellipsis` | [Windows 7 design guidelines: Menus, using ellipses](https://learn.microsoft.com/en-us/windows/win32/uxguide/cmd-menus) |
| `ButtonVerb`, `AreYouSure`, `WantTo` | [Nielsen Norman Group: Confirmation dialogs](https://www.nngroup.com/articles/confirmation-dialog/) |
| `Blame`, `Vague` | [Nielsen Norman Group: Error-message guidelines](https://www.nngroup.com/articles/error-message-guidelines/) |
| `Harsh` | [GOV.UK Design System: Error message](https://design-system.service.gov.uk/components/error-message/) |
| `Please` | [Microsoft Style Guide: please](https://learn.microsoft.com/en-us/style-guide/a-z-word-list-term-collections/p/please) |
| `Exclamation` | [Microsoft Style Guide: Exclamation points](https://learn.microsoft.com/en-us/style-guide/punctuation/exclamation-points) |
| `ClickHere`, `ClickTo` | [W3C: Don't use "click here" as link text](https://www.w3.org/QA/Tips/noClickHere) |
| `EmptyState` | [Nielsen Norman Group: Designing empty states](https://www.nngroup.com/articles/empty-state-interface-design/) |

`Successfully` has no link: no published guide states it as a rule.

## Development

`./test.sh` runs each rule's own cases with `vale test --coverage`, then
checks `fixtures/page.md` and `fixtures/en.json` against the golden files in
`testdata/` and requires their rewrites in `fixtures/clean/` to pass clean.
`./test.sh -u` rewrites the golden files.
