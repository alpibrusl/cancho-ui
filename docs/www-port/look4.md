# The look, round four: the buttons

> **Status: built 2026-12-14.** The owner looked at cancho.dev and called its buttons old-fashioned. They were right: each one was a solid accent pill, the chosen one of a group differed by a ring only, and the Copy button was one too.

## 1. What was wrong

The roles of an app (`ROLES_CSS`: a composer, a dock, a sheet) fill every button with the accent. The home page began to use one of those roles and got that fill on every button, over the design of rounds one to three. Nothing on the page said which button mattered, or which story was chosen.

## 2. What is decided

For a page with `scale: "display"`, and only there, so that an app's bytes do not change:

| Kind | Which | Drawn |
|---|---|---|
| **The one action** | `Link { appearance: "primary" }` | solid accent, radius 10 px, as before |
| **A button** | any other `Button`, and the secondary link | the surface, a hairline border, the text's colour; `soft` under the pointer |
| **One of two or three** | toggles in a `Row { role: group }` | one segmented control: a tinted track, and the chosen one raised on it |
| **One of many** | a group of four or more | outlined chips; the chosen one has the accent's border, text and tint |

* A segmented control does not wrap: under 30 rem its labels do. Four or more would not fit, so they are chips.
* The Copy pill is the one of [`look3.md`](look3.md) again.
* A disclosure has the same hairline and radius as a button.
* Every button keeps its 44 px, its focus ring and `aria-pressed`. With forced colours the chosen one has an outline, since the tints are gone there.

## 3. Checked

In Chromium, at 1280 and 390 px, light and dark: the smallest button is 44 px high, and nothing is wider than the screen. Not looked at: Safari, Firefox, a real phone.
