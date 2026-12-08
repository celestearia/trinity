# A day with Trinity

*The two centimes, and other stories.*

> [!NOTE]
> This is the experience Trinity is being built to deliver, told as a story. It describes intent, not shipped
> software. The company, its clients and every person below are fictional.

## The setting

**Ardentis Software** is a 46-person software company in Grenoble. It builds and supports operational tools
for small French-speaking businesses: shops, workshops and studios with no IT department of their own, who still
need their software to work before the first customer walks in.

Among its products is **Blue Stone**, an invoicing application its clients use every day for quotes, invoices,
VAT and the ledger exports they send to their accountants. Blue Stone is not glamorous, but it is intimate
software. When it is wrong by even two centimes, someone has to stop the month-end close and find out whether the
books, the PDF or the software is lying.

**Trinity is Ardentis's support platform.** The technicians live in it all day. The clients never need to know it
exists: for them, support is a link, an email and a tracking page that speaks their language.

| Who | Role |
| --- | --- |
| **Camille Roux** | Support technician, first line. One clean question at a time; reproduce before escalating. |
| **Idris Ben Salem** | Senior engineer on Blue Stone, second line. Knows what changed in each release, and why. |
| **Yanis Morel** | Operations technician. Looks after the infrastructure Ardentis hosts for its clients. |
| **Bruno Keller** | Owner of a heating company. Does not like web forms; he calls. |
| **Margaux Deltour** | Office manager at a glasswork studio in Lyon. Precise, patient, allergic to unexplained numbers. |
| **Théo Garnier** | Workshop manager at the same studio. Knows enough to report a symptom cleanly. |

## Monday morning: Bruno calls

At 09:12 Bruno Keller calls from the reception desk of his heating company. Since Friday's Blue Stone 3.2
update, the application will not open: splash screen, spinner, nothing. He has eight invoices to send before
lunch.

Camille opens the intake form while he is still on the line. She creates the ticket **on Bruno's behalf**:
Camille is recorded as the creator, Bruno as the requester, and the channel as a phone call. Nobody has to
pretend Bruno filled in a form.

The ticket appears in the shared triage queue. Camille claims it, and in one action Trinity assigns it to her
and sends Bruno an acknowledgement. Applying that action twice never sends two acknowledgements.

> *Bonjour Bruno, j'ai pris votre demande en charge. Je vais vérifier ce qui bloque Blue Stone depuis la mise à
> jour 3.2 et je reviens vers vous dès que j'ai une piste reproductible.*
>
> (Hello Bruno, I've taken your request. I'm checking what has been blocking Blue Stone since the 3.2 update,
> and I'll get back to you as soon as I can reproduce it.)

## Wednesday evening: the two centimes

At 16:38 on the last day of the month, Margaux Deltour runs the invoicing batch at the glasswork studio and
exports the ledger file for her accountant. Then she checks one invoice against it.

The PDF says **1 247,66 €**. The export says **1 247,64 €**.

Two centimes: small enough to look silly, large enough to make the books wrong. She checks three more invoices.

| Invoice | PDF total | Export total | Difference |
| --- | --- | --- | --- |
| #2026-0847 | 1 247,66 € | 1 247,64 € | 0,02 € |
| #2026-0848 | 839,15 € | 839,14 € | 0,01 € |
| #2026-0849 | 312,00 € | 312,00 € | 0,00 € |
| #2026-0850 | 2 084,31 € | 2 084,30 € | 0,01 € |

She remembers installing Blue Stone 3.2 on Monday. She will not send her accountant numbers that do not
reconcile, so she follows the *Support* link on the Blue Stone website.

**No account. No password.** The request page is in French from the first screen. She describes the problem,
gives her email address, and types back the code she receives. Her request becomes a ticket, and she gets a
private tracking link that opens this one ticket and nothing else.

Camille claims it and asks one clean question:

> *Bonjour Margaux, merci pour les numéros de facture. Quel format votre comptable importe-t-elle : CSV ou FEC ?*
>
> (Hello Margaux, thank you for the invoice numbers. Which format does your accountant import: CSV or FEC?)

Margaux answers from her tracking page that afternoon: **FEC**, the French standard ledger format. Her page shows
the conversation and where things stand. It does not show internal notes, who the ticket is assigned to, or
whether it has been escalated.

## Thursday: from symptom to cause

At 09:41 Camille builds a test file with the same pattern: several lines, mixed VAT rates, a global discount.
The mismatch reproduces. She can see *that* it happens, but not *why*, and rounding on invoices is not something
a first-line technician should guess about. She records her reproduction steps in an internal note and
escalates to the second line.

Idris recognises it within the hour. **Version 3.2 changed VAT rounding to per-line in the PDF, but the ledger
export still rounds on the total.** A fix is scheduled for 3.2.2. Until then, there is a workaround: set the
export to round per line, and the two will match.

Camille passes it on, in words Margaux can act on:

> *En attendant le correctif 3.2.2, ouvrez Paramètres > Export comptable et choisissez « Arrondi : par ligne »,
> puis régénérez l'export. Le total doit alors correspondre au PDF.*
>
> (Until the 3.2.2 fix, open Settings > Accounting export, choose "Rounding: per line", then regenerate the
> export. The total should then match the PDF.)

At 11:07 Margaux confirms: *Les totaux correspondent maintenant. Merci.* The totals match. Camille resolves the
ticket with a summary of the cause, the workaround and the fix. Margaux's page now shows the resolution in plain
words, not Idris's internal note.

### One ticket becomes everyone's answer

Another client hits the same defect that morning, and more will before 3.2.2 ships. So Camille **promotes** the
resolved ticket into a knowledge-base article.

The draft keeps what helps the next person (product, version, symptom, cause, workaround, fixed release) and
leaves out what belongs to Margaux: her name, her studio, her customers, her invoice numbers and her private
conversation.

And because every step was recorded, the ticket's history reads as one unbroken chain, from the moment Margaux
submitted her request to the moment the article was published.

## The next Monday: the locked door

At 08:47 Théo Garnier opens the glasswork studio. The office computer starts. Email works. The printer works. But
the shortcut to their **hosted** Blue Stone, which runs on a server at Ardentis, spins for thirty seconds and
fails.

He opens the same support page and describes the problem. His request becomes its own ticket, with its own
tracking link. Théo and Margaux work at the same company, but **Théo cannot open Margaux's ticket, and Margaux
cannot open Théo's.** Sharing an employer does not mean sharing everything.

Camille's first test separates the symptom from the product. From outside, the hosted server cannot be reached;
from inside Ardentis's network, it answers. Blue Stone is not down. The door to it is locked from the outside.

Trinity shows Camille the infrastructure behind the ticket: the hosted server, the network switch in front of
it, the firewall at the edge. She links the ticket to the server. What Théo sees is different:

> *Nous vérifions un problème d'accès côté hébergement.*
>
> (We are looking into an access problem on the hosting side.)

No server names, no switch names, nothing about how Ardentis's network is built. **The client sees the truth,
at the depth that is safe for them to see.**

At 09:18 Camille finds the cause: weekend maintenance on a network switch misapplied a setting for the hosted
applications. This is not a Blue Stone bug and not a question for Idris. She **hands the ticket to Operations**
with two summaries: one safe to show the client, and one with the technical detail Yanis needs.

Yanis accepts the handoff, corrects the switch at 09:42, checks that the server is reachable from outside again,
and hands the work back. Camille closes the loop with Théo:

> *Le problème venait d'une configuration réseau sur notre hébergement. L'accès Blue Stone est rétabli.*
>
> (The problem came from a network configuration on our hosting. Access to Blue Stone is restored.)

At 09:51 Théo confirms the session opens. The internal record keeps every technical detail for the audit trail;
the client's record keeps a clear explanation. Same story, two depths, nothing leaked.

## What the story shows

- **Clients never need an account to get help.** A verified email address and a private link are enough, and
  they only ever open the client's own request.
- **Every request starts in one place**, whether it came from a phone call or a web form, and creator and
  requester are never confused.
- **Escalation and handoff are visible to staff and invisible to clients**, who see progress, not machinery.
- **Knowledge is reused without exposing anyone.** A resolved ticket becomes a public answer, minus the
  personal details.
- **Different people see the same truth at different depths.** Nobody is lied to; some people are simply told
  less.
- **Everything leaves a trail.** Each ticket's history reads as one chain, from first contact to resolution.

*Ardentis Software, Blue Stone and everyone in this story are fictional.*
