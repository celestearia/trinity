# Design principles

*How Trinity looks, speaks and behaves.*

> [!NOTE]
> These are the principles the interface is being designed to. They describe intent, not a finished product.

Trinity is a tool people work in all day, often under pressure: a client waiting, a deadline at risk, an outage
in progress. Everything below follows from that. The interface should be calm enough for long sessions, dense
enough for serious work, and humane enough that a client, a technician and an administrator all feel they are
inside the same system.

## 1. One product, three registers

There is one design system, not three products. It is expressed at three intensities, depending on who is in
front of it:

| Register | Who | How it feels |
| --- | --- | --- |
| **Warm and inviting** | Clients and guests | Plain language, generous spacing, more guidance. *"I understand what I see, and why I can't see the rest."* |
| **Calm and legible** | Technicians | A working desk, not a dashboard. Dense when needed, never cluttered; reassuring under time pressure. |
| **Dense and precise** | Administrators | Keyboard-first, information-dense, with the consequences of every change made visible before it happens. |

All three share the same components, the same colours and the same motion. Only the density, spacing and pace
change.

## 2. A competent colleague

Trinity speaks like a **competent colleague**: composed, direct, observant, and economical with words. It does
not perform friendliness or expertise. It shows competence through useful facts, clear next steps, preserved
work and visible evidence.

- **Clear over clever.** If a sentence needs a second read, it gets rewritten.
- **Workflow words, not machinery.** Buttons say what happens: *Send reply*, *Assign*, *Escalate*, never
  *Submit* or *OK*. States read as *You own this* or *Waiting on you*, not as database values.
- **Calm under pressure.** Risks and failures are stated plainly with a next step. No alarm language, no walls
  of red, no exclamation marks.
- **Never blame the user.** The link expired; the field needs a value. Address the fix, not the fault.
- **Quiet acknowledgement.** *Reply sent.* *All checks passed.* *You're all caught up.* No confetti.
- **Apologies are earned.** The organisation may apologise to a client when something went wrong for them.
  The system does not apologise for an intentional boundary.

## 3. Honest about what it knows

Trinity never turns a guess into a fact. Every claim says what kind of claim it is:

| Kind | Example |
| --- | --- |
| **Known** | "Linked manually by Anna C." |
| **Derived** | "Assigned to Platform by rule R-14." |
| **Inferred** | "Likely the same asset · matched customer and hostname. **Review link**" |
| **Unknown** | "Related asset not confirmed." |

Confidence is shown as a band (*Likely*, *Possible*, *Uncertain*), not as a percentage that pretends to a
precision it does not have. Every inferred link can be corrected in one step.

## 4. Privacy you can see

When something is hidden, Trinity says so, and says why. A withheld value is never a blank field, an "N/A" or a
bare padlock.

- For a client: *"Some details are visible only to our staff. That's normal, and it keeps your account secure.
  **What's hidden and why?**"*
- For a technician: *"Restricted · staff only · **Why?** · **Request access**"*
- A redacted value shows a labelled placeholder that names the rule that hid it.

Restriction is shown as a boundary, not a warning: neutral wording, neutral colour, never danger language.

## 5. Machines say who they are

Anything a person did not type in this screen carries its source: *via email*, *by rule R-14*, *synced from
inventory*, *drafted by AI*. An integration's action or an AI draft is never presented as if a person did it.

AI assistance, where it exists, is a **quiet colleague**, not a decision-maker:

- It **suggests**; it never acts on its own. *"The assistant suggests a reply"* → **Insert draft** / **Not now**.
- Its output is always labelled and always reversible.
- Before it writes anything, it asks, naming the exact action, the target and the identity it will use.

## 6. Friction scales with consequence

Reversible, low-impact actions happen immediately, with an undo. Irreversible or wide-reaching actions ask first,
and name what will happen: how many things are affected, and what cannot be taken back. *"Are you sure?"* with
no stakes named is not a confirmation.

The interface updates as soon as you act. If the change fails, it visibly returns to where it was and explains
why. Standard actions never block you behind a spinner.

## 7. An instrument panel, not a tray of highlighters

- **Colour.** The palette is anchored on a deep, near-black teal. Roughly 90% of what you see is neutral surface,
  8% is brand teal, and 2% is reserved for states that really matter. Colour never carries meaning on its own.
- **Light and dark.** The dark theme is an instrument panel, not a hacker aesthetic. The light theme is a cool,
  near-neutral grey, not a mathematical inversion of the dark one.
- **Type.** IBM Plex Sans for the interface and IBM Plex Mono for identifiers and references, bundled with the
  appliance so nothing loads from the internet. Hierarchy comes from weight and size, in sentence case, not from
  capitals.
- **One primary action.** Each context has at most one filled button: the thing you most likely want to do next.
- **Motion with a job.** Motion shows continuity: a row *becomes* its detail and a ticket visibly deepens into an
  escalation. There is no bounce, no looping and no decoration.

## 8. Accessible by default

The target is WCAG 2.2 AA, as a design commitment rather than a certification claim:

- Everything works from the keyboard, with a visible focus indicator and a preserved focus order.
- State is always carried by text; colour only reinforces it.
- Contrast and touch-target sizes meet AA minimums.
- Reduced-motion preferences are respected, and motion is never needed to understand what happened.

## What the interface never shows

The names of Trinity's internal components never appear on screen. The interface talks about the work (tickets,
assets, calls, people), not about how Trinity is built.
