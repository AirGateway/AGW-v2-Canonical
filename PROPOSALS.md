# Proposal State Machine — Single Source of Truth

> **Canonical spec — single source of truth.** This document is *the* authoritative
> definition of proposal **statuses**, **option statuses**, and the **transitions**
> between them for the AirGateway platform. All layers — hub persistence, AGW API V2,
> BookingPad, the traveller app — MUST conform to the exact names and transitions
> defined here. Do not invent statuses, rename them, or add transitions without
> updating this file via PR.
>
> If any code, doc, or skill contradicts this file, this file wins and the other must
> be corrected.

## What a proposal is, and what it is not

A proposal is a **traveller's request for a trip, and the options an agency attaches
to it** — held orders, or offers the platform reshops each time they are shown (see
[Two kinds of option](#two-kinds-of-option)). It is an independent wrapper around
orders — **not** a projection of them.

This is the single most important rule in this document, and everything below follows
from it:

- **No proposal status changes because an order changed — with one recorded
  exception.** A proposal moves on an explicit action against the proposal itself: an
  agent takes it, attaches an option, sends it, or cancels it; the traveller approves,
  rejects every option, asks for changes, or cancels; the sweep expires it. The exception is the ticket: **an
  approved option's order reaching `Issued` confirms the proposal.** See
  [Confirmed follows the ticket](#confirmed-follows-the-ticket) for why that one, and
  only that one, is allowed.
- **No order status changes because a proposal changed.** Holding, cancelling and
  issuing orders remain workflows in [ORDER-STATE-MACHINE.md](ORDER-STATE-MACHINE.md),
  invoked separately. Nothing in the proposal machine writes an order, ever. Booking,
  issuing and releasing the orders behind options is the **proposals robot**'s job, a
  background task that *invokes* those workflows after a recorded decision (see
  [The traveller decides, the robot acts](#the-traveller-decides-the-robot-acts)).

A proposal carries several orders (one per attached order option, and one per booked offer
option), so there is no single order
status it could mirror even if that were wanted. The two machines run side by side and
are read together for display.

## Naming conventions

- **Statuses** — PascalCase (`New`, `Pending`). Stored values MUST match exactly;
  display labels may differ but stored values may not.
- **Transitions** — named by the API operation that causes them, in **camelCase**
  (`proposalSend`, `proposalApprove`), matching the AGW API V2 `operationId`.
  There is no PascalCase workflow layer here: unlike orders, a proposal transition is
  **one action in one kick**, never a provider-specific request sequence, so the
  workflow/request distinction that [ORDER-STATE-MACHINE.md](ORDER-STATE-MACHINE.md)
  needs has nothing to disambiguate.
- **History actions** — PascalCase, past tense (`ProposalRaised`, `OptionApproved`).

### The namespace: `/v2/proposals`, outside `air`

Proposals live at the **root**, under `/v2/proposals`, and their operations are
`proposal*` — never `airProposal*`. The rule is normative in
[NAMING.md](NAMING.md); the short form of it is:

**A proposal is a container an agent fills, and a container is named for the container,
not for what is put inside it.** An agent attaches air orders and air offers as options
today because air is what the platform sells today. The proposal itself has no provider, no offer and
no PNR — it has a traveller, a request, a status, an assignee and a history, and every
one of those reads identically the day the option attached is a hotel, a rail leg or an
insurance policy. Naming the container after its current contents would bake today's
product scope into a public URL, in the one place the platform cannot cheaply correct it.

This is the same call already recorded for profiles (*"outside `air`, because no airline
is involved in creating one"*) and already made for the agency roster, whose
`/v2/air/agency/agents` was replaced by `/v2/agency/agents`.

Options are a **sub-resource** of a proposal, so their operations are
`proposalOptionOffer`, `proposalOptionWithdraw`, `proposalOptionDiscard` and
`proposalOptionReject` — namespace, resource, verb last — not `proposalOfferOption`.

### `Pending` means two different things, and both are correct

`Pending` is a **proposal** status *and* an **order** status, and they do not mean the
same thing:

| | Means |
|---|---|
| **Proposal** `Pending` | The ball is with the **agency**. The traveller has approved an option, and an agent now owes them a ticket. |
| **Order** `Pending` | The order is **held with the airline**, unticketed, inside its payment time limit. |

This overlap is **deliberate and recorded**, not an oversight: `Pending` is what agents
actually say about a proposal, so the name is kept and the cost is paid here instead:

- **Never write or say a bare "Pending".** In code, in logs, in UI copy and in support
  conversations it is always *proposal status* `Pending` or *order status* `Pending`.
- A response can legitimately carry a proposal in `Pending` containing an order in
  `Pending`, meaning two unrelated things. Anything rendering both MUST label which is
  which.
- Field names carry the entity: `proposal.status` and `options[].order.status` are never
  flattened into one `status` in the same object.

## The 7 proposal statuses

**These seven are the complete set.** A proposal is always in exactly one of them, and
no other value may ever be written to `proposal.status`.

| Status | Meaning | Waiting on | Terminal |
|---|---|---|---|
| `New` | Fresh new traveller-initiated proposal request. | the agency | no |
| `Open` | Proposal request accepted and/or assigned to an agent. The agency's draft: options attached here are not shown to the traveller until the proposal is sent. Also where a proposal returns when the traveller has rejected every option or asked for changes. | the agency | no |
| `Sent` | The proposal has at least one option attached and has been sent to the traveller for review/approval. | the traveller | no |
| `Pending` | Requires agent action. The traveller has approved one or more options. Can be **resent** while nothing is `Approved`, which sets it to `Sent` again. | the agency | no |
| `Expired` | The expiration time of the proposal is due. | — | **yes** |
| `Cancelled` | The proposal was actively cancelled: by the traveller, or by the **agency** at any time and from any live status — including a cancellation the traveller gave them outside the platform. | — | **yes** |
| `Confirmed` | The traveller has approved one or more orders among the options, their orders have been issued, and the proposal is fulfilled. Reached the moment an approved option's order reaches `Issued`, or by an agent confirming explicitly. | — | **yes** |

### Why each one exists

**`New`** — the entry status for a traveller-initiated request that nobody has picked
up. It is the only status meaning *nobody is on this*, which is exactly what an agency
inbox needs to count.

**`Open`** — the working status. Splitting it out of `New` answers a question `New`
alone could not: **is anyone on this?** Without it, a request assigned to an agent three
days ago is indistinguishable in the inbox from one that arrived a minute ago, and an
agency cannot tell an untouched backlog from a busy one.

**`Sent`** — the traveller has something to look at. Note that attaching an option and
sending are **two separate acts**: an agent assembles options while the proposal is still
`Open` — the traveller sees nothing of them — then sends. Every send after the first is a
**resend**, allowed from `Sent` and from `Pending` (while nothing is `Approved`), and each
one reaches the traveller again (see [Traveller access](#traveller-access-email-and-magic-link)).

**`Pending`** — the agency owes the traveller a ticket: the traveller **approved** one or
more options, and the agent must issue and confirm.

A traveller who **asks for changes** does not reach `Pending`. The proposal goes back to
`Open`, the agency's draft, exactly as when every option is rejected: the agency owes a
revised set of options, which is what `Open` already means, and `Pending` stays the one
status that says *an option was chosen*. The trail (`ChangesRequested`) says why it
reopened.

**`Expired`** — nothing was agreed in time: the deadline the agent set lapsed, or every
live option stopped being valid (see [Deadlines](#deadlines-the-proposals-and-the-options)).

**`Cancelled`** — the engagement was called off on purpose. An *active* decision, which
is what separates it from `Expired`: being turned down and nobody acting in time are
different signals for an agency, and an agency that cannot tell them apart cannot tell
whether its options were bad or merely late.

**Either side may cancel, from any live status.** The traveller cancels in the traveller
app; an **agency agent may cancel a proposal in `New`, `Open`, `Sent` or `Pending`**, at
any point, from BookingPad. See
[Cancellation is either side's](#cancellation-is-either-sides) — the agency path is not a
lesser one, and it is the one that carries the traveller's decision when that decision
arrived by phone, email or chat rather than through the traveller app.

**`Confirmed`** — the only status meaning the trip is agreed. Reached in two ways that
record the same fact: the approved option's order reaching `Issued` — the ticket is what
fulfils the request, so the proposal follows it, on the trail against **the actor who
approved the option**, naming the order — or an agent confirming by hand, for an order
ticketed outside the platform. See
[Confirmed follows the ticket](#confirmed-follows-the-ticket). It is never reached from
any other order status, and never while nothing is `Approved`.

## Diagram

```mermaid
---
title: AirGateway Proposal Status State Machine
---
stateDiagram-v2
    direction LR

    [*] --> New:  proposalCreate (traveller-initiated, unassigned)
    [*] --> Open: proposalCreate (agent-raised, or with an assignee)

    New  --> Open: proposalAssign / proposalOptionOffer
    Open --> New:  proposalAssign (agent_id null - back to the queue)
    Open --> Open: proposalAssign (reassign) / OptionOffer / OptionWithdraw

    Open --> Sent: proposalSend (needs at least one attached option)
    Sent --> Sent: proposalOptionOffer / proposalOptionWithdraw / proposalOptionReject
    Sent --> Sent: proposalSend (RESEND after an edit)
    Sent --> Open: every option rejected (System)

    Sent    --> Pending: proposalApprove (traveller, OR agent recording the traveller's choice)
    Sent    --> Open:    proposalRequestChanges (traveller, OR agent recording it)
    Pending --> Pending: proposalOptionOffer / proposalOptionWithdraw / proposalOptionReject
    Pending --> Sent:    proposalSend (RESEND - only while nothing is Approved)

    Pending --> Confirmed: approved option's order reaches Issued (trail names the approver)
    Pending --> Confirmed: proposalConfirm (agent, by hand)

    New     --> Cancelled: proposalCancel (traveller OR agency)
    Open    --> Cancelled: proposalCancel (traveller OR agency)
    Sent    --> Cancelled: proposalCancel (traveller OR agency)
    Pending --> Cancelled: proposalCancel (traveller OR agency)

    New  --> Expired: expiry sweep
    Open --> Expired: expiry sweep
    Sent --> Expired: expiry sweep

    note right of Cancelled
        Cancel is EITHER SIDE's, from any live status: the
        traveller in the traveller app, or an agency agent in
        BookingPad - who is often recording a cancellation the
        traveller gave them by phone, email or chat.

        Expiry is the CLOCK's, and never applies to Pending:
        in Pending the ball is with the agency, and an
        agency's own inaction must not expire its customer's
        request. Extend the deadline instead.

        Assignment is recorded on a proposal in ANY status,
        but only MOVES it between New and Open. A Sent or
        Pending proposal that is reassigned stays put.

        Approve, like cancel, is EITHER SIDE's to record:
        the decision is always the traveller's, but an agent
        may enter one given by phone or email, with a
        comment naming the channel.

        Confirmed FOLLOWS THE TICKET: issuing the approved
        option's order confirms the proposal. The one
        order-driven transition, and one-directional.

        Sent -> Open happens when a rejection leaves no
        option Offered or Approved, or when the traveller
        asks for changes: the ball goes back to the
        agency, which offers again and resends.
    end note

    Confirmed --> [*]
    Cancelled --> [*]
    Expired   --> [*]
```

## Transitions — the normative table

Every valid `(from, to)` pair, the operation that causes it, who may cause it, and the
history entry it writes. **Anything not in this table is invalid** and MUST be rejected
with `409 Conflict`.

| From | To | Operation | Actor | History written |
|---|---|---|---|---|
| — | `New` | `proposalCreate` (no assignee) | Traveller | `ProposalRaised` |
| — | `Open` | `proposalCreate` (with assignee) | Agent | `ProposalRaised`, `AgentAssigned` |
| `New` | `Open` | `proposalAssign` (`agentId` given) | Agent, Admin | `AgentAssigned` |
| `New` | `Open` | `proposalOptionOffer` — attaching claims it for the acting agent | Agent | `AgentAssigned`, `OptionOffered` |
| `Open` | `New` | `proposalAssign` (`agentId` null) | Agent, Admin | `AgentAssigned` |
| `Open` | `Open` | `proposalAssign` (different agent) | Agent, Admin | `AgentAssigned` |
| `Open` | `Open` | `proposalOptionOffer` / `proposalOptionWithdraw` | Agent | `OptionOffered` / `OptionWithdrawn` |
| `Open` | `Sent` | `proposalSend` | Agent | `ProposalSent` |
| `Sent` | `Sent` | `proposalOptionOffer` / `proposalOptionWithdraw` | Agent | `OptionOffered` / `OptionWithdrawn` |
| `Sent` | `Sent` | `proposalOptionReject` (an option stays `Offered` or `Approved`) | Traveller, Agent (comment required) | `OptionRejected` |
| `Sent` | `Sent` | `proposalSend` (resend) | Agent | `ProposalSent` (`resend: true`) |
| `Sent` | `Open` | `proposalOptionReject` leaves no option `Offered` or `Approved` | Traveller, Agent (comment required); the move is System's | `OptionRejected`, then `ProposalReopened` (`reason: AllOptionsRejected`) against `System` |
| `Sent` | `Pending` | `proposalApprove` | Traveller, Agent (comment required) | `OptionApproved` |
| `Sent` | `Open` | `proposalRequestChanges` | Traveller, Agent (on the traveller's behalf) | `ChangesRequested` (agent-recorded entries carry `on_behalf_of_traveller: true`) |
| `Pending` | `Pending` | `proposalOptionOffer` / `proposalOptionWithdraw` | Agent | `OptionOffered` / `OptionWithdrawn` |
| `Pending` | `Pending` | `proposalOptionReject` | Traveller, Agent (comment required) | `OptionRejected` |
| `Pending` | `Sent` | `proposalSend` (resend) | Agent | `ProposalSent` (`resend: true`) |
| `Pending` | `Confirmed` | an `Approved` option's order reaches `Issued` | the ticket; the entry carries **the actor who approved the option** | `ProposalConfirmed` (`trigger: OrderIssued`, `order`, `option`) |
| `Pending` | `Confirmed` | `proposalConfirm` | Agent | `ProposalConfirmed` |
| `New` | `Cancelled` | `proposalCancel` | Traveller, Agent, Admin | `ProposalCancelled` |
| `Open` | `Cancelled` | `proposalCancel` | Traveller, Agent, Admin | `ProposalCancelled` |
| `Sent` | `Cancelled` | `proposalCancel` | Traveller, Agent, Admin | `ProposalCancelled` |
| `Pending` | `Cancelled` | `proposalCancel` | Traveller, Agent, Admin | `ProposalCancelled` |
| `New` | `Expired` | expiry sweep | System | `ProposalExpired` |
| `Open` | `Expired` | expiry sweep | System | `ProposalExpired` |
| `Sent` | `Expired` | expiry sweep | System | `ProposalExpired` |

### The guards, stated once

- **`proposalSend` from `Open` requires at least one option in `Offered`.** Sending an
  empty proposal is not a thing a traveller can review.
- **`proposalSend` requires the main contact to have an email address**, rejected `422`
  naming the missing email otherwise. Every send emails the traveller; a proposal that
  cannot reach anybody is not sent.
- **`proposalSend` from `Sent` is a resend** and always allowed; it records
  `ProposalSent` with `resend: true` and reaches the traveller again.
- **`proposalSend` from `Pending` (resend) is rejected `409` while any option is
  `Approved`.** Resending over an approval would silently discard the traveller's
  decision. Withdraw the approved option first, or confirm.
- **`proposalConfirm` requires at least one option in `Approved`.** `Confirmed` means
  the trip is agreed; nothing else may claim it. The order-driven path carries the same
  guard by construction: it fires only for an order that backs an `Approved` option, and
  only while the proposal is `Pending`.
- **`proposalApprove` is open to the traveller *and* to the agency**, only from `Sent`.
  The choice is always the traveller's; the scope says who typed it, and an agency-side
  approval **MUST carry a comment** naming the channel the choice arrived through. See
  [Approval is the traveller's decision, either side's to record](#approval-is-the-travellers-decision-either-sides-to-record).
- **`proposalOptionReject` is open to the traveller *and* to the agency**, on an `Offered`
  option of a `Sent` or `Pending` proposal, with the same comment rule as approve: an
  agency-side rejection **MUST carry a comment** naming the channel.
- **`proposalRequestChanges` is open to the traveller *and* to the agency**, only from
  `Sent`, and moves the proposal back to `Open`. The request is always the traveller's;
  an agent records one the traveller made by phone or email, on the same reasoning as
  cancel. Its comment is **mandatory for both sides**: a request for changes that does
  not say what to change is one nobody can serve. The options are left as they are; the
  traveller has not rejected them, and withdrawing one is the agent's call, made with the
  airline holds in view. One belonging to another traveller is reported **not found**,
  never forbidden — the two must be indistinguishable to a caller guessing ids. The same
  not-found rule applies to every traveller- or agency-scoped operation on this page.
- **`proposalCancel` is open to the traveller *and* to the agency**, from any live
  status — `New`, `Open`, `Sent` or `Pending`. It is the one operation both sides hold.
  Terminal is `409`, and it is the only guard on the transition itself: there is no
  status, no attached option and no approval that blocks a cancel.
- **Cancelling a proposal moves every non-terminal option to `Expired`, `Approved` ones
  included.** The airline holds have to be released whichever way the proposal died, so
  an approved option is no exception — cancelling a `Pending` proposal is normal, not a
  corner case.
- **Assignment never moves a proposal out of `Sent`, `Pending`, or a terminal status.**

### Cancellation is either side's

**A proposal may be cancelled by the agency at any time, from any live status.** Not only
from `New`, and not only before it was sent: `Open`, `Sent` and `Pending` all cancel, and
an approved option does not lock the proposal open.

The reason is that **the platform is not the only channel the traveller has.** A
traveller who has decided not to travel says so wherever it is easiest — a phone call, a
reply to the agent's email, a WhatsApp message — and very often *never* returns to the
traveller app to press the button. That decision is a fact the moment it is made. If the
only way to record it were the traveller's own click, the agency would be left holding a
live proposal and live airline holds on a trip everybody involved knows is off, until the
clock eventually turned it into `Expired` — which would then be a lie about what
happened.

So the agency path exists to record the traveller's decision, not to overrule it:

- **The status is the same `Cancelled`.** There is no separate agency-cancelled status,
  and none is wanted: what happened is that the proposal was called off, and that is one
  fact however it reached the system.
- **An agency-side cancel MUST carry a comment**, unlike the traveller's, where it stays
  optional. The comment names **where the decision came from** — "traveller confirmed by
  phone", "per traveller's email of 12 May". This is the whole point of the path: without
  it the trail says an agency cancelled its own customer's request for no recorded
  reason, and the traveller, who reads this trail, has no way to see their own decision
  in it.
- **`ProposalCancelled` records the actor**, so agency-recorded and traveller-pressed
  cancellations are told apart by *who*, never by a different status.
- **The agent MUST belong to the proposal's own agency.** One belonging to another agency
  is reported **not found**, exactly as it is for the traveller's own operations — the two
  must be indistinguishable to a caller guessing ids.
- **It is visible to the traveller.** `ProposalCancelled` is in the traveller's trail
  (see [The two trails](#the-two-trails)) — a cancellation entered on their behalf is
  exactly the kind of entry they must be able to check.

What this path is **not**: it is not *the agency declined this*. `Cancelled` says the
engagement was called off, and an agent using it is asserting the traveller called it
off. Recording an agency's own refusal to serve a request is still a separate, open gap
— see [Known gaps](#known-gaps).

### Approval is the traveller's decision, either side's to record

**An agent may approve an option on the traveller's behalf.** The reason is the same
out-of-band channel that makes cancellation either side's: a traveller who has picked an
option by phone, or by replying to the agent's email with "the 07:40 one, please", has
decided — and very often never returns to the app to press the button. An agency that
cannot record that decision is blocked by its own process design, sitting on a `Sent`
proposal and three airline holds it has been told which one to ticket.

So, exactly as for cancel:

- **The status and the option outcome are the same.** `Sent` → `Pending`, the option
  `Approved`, its siblings left `Offered`, whichever side entered it.
- **The trail says who typed it.** An agency-side approval is `OptionApproved` with the
  agent as actor and `details.on_behalf_of_traveller: true`; the traveller's own carries
  neither.
- **An agency-side approval MUST carry a comment**, where the traveller's stays optional.
  It names where the decision came from — "traveller confirmed by phone, 08 Sep 11:20".
  Without it the trail would show an agency choosing on its own customer's behalf for no
  recorded reason, and the traveller, who reads this trail, would have no way to see
  their own decision in it.
- **The agent MUST belong to the proposal's own agency**, reported not found otherwise.
- **It is visible to the traveller.** `OptionApproved` is in the traveller's trail.

What this is **not**: it is not the agency choosing for the traveller. An agent using it is
asserting the traveller chose; the comment is the evidence.

### Confirmed follows the ticket

**When an `Approved` option's order reaches `Issued`, the proposal moves `Pending` →
`Confirmed`.** This is the one place the order machine drives the proposal machine, and it
is deliberate, narrow and one-directional.

Why this one is allowed when every other order-driven transition is banned: at that
moment the traveller has approved, and the agency has ticketed exactly what they approved.
There is nothing left for the proposal to wait on, and no fact an agent could add by
pressing a second button. Requiring one would only leave finished proposals sitting in
`Pending` — in the agency's "Require Action" tab, and on the traveller's screen next to
the booking that already fulfils it. The traveller's experience is the point: **the
proposal turns into a booking**, and the app shows the booking.

The guards that keep it narrow:

- The order MUST back an option in **`Approved`**. Issuing an `Offered` sibling, a
  `Rejected` one, or an order that backs no option moves nothing.
- The proposal MUST be in **`Pending`**. Any other status moves nothing.
- Only the transition *to* `Issued` fires it. No other order status — `Cancelled`,
  `Expired`, `Voided`, `Started`, `Completed` — ever moves a proposal. Those remain facts about the order,
  read alongside the proposal for display and nothing more.
- It writes **`ProposalConfirmed` against the actor who approved the option** — read back
  from that option's `OptionApproved` entry — with `details.trigger: "OrderIssued"`,
  `details.order` and `details.option`, so a reader tells it from an agent confirming by
  hand. It is **neither `System` nor `Task`**, and that is the point: the ticket carries
  out a decision the traveller (or the agent recording them) already made, and a robot
  issuing it under auto ticketing changes who did the typing, not whose decision it was.
  Attributing the confirmation to the platform or to the robot would lose the one name
  the entry exists to keep.
- It happens in the **same transaction** as the order's status write, on every path that
  writes `Issued` — the order update agw-api-v2 sends after `airOrderIssue`, and the
  airline-notification status route alike.

**`proposalConfirm` remains** for the order ticketed outside the platform, or ticketed
before this transition existed. Same guard: at least one option `Approved`.

### Transitions that deliberately do NOT exist

- **`Sent` → `New`, and `Sent` → `Open` by withdrawing.** Withdrawing every option does
  not walk a proposal back: the agency pulled its own options, and nothing the traveller
  did is recorded. Attach another option and resend, or let it expire. The one way back
  to `Open` is the **traveller rejecting every option** — then the ball really is with the
  agency, and `ProposalReopened` says why.
- **`Pending` → `Expired`.** See the diagram note — the ball is with the agency.
- **Anything out of a terminal status.** `Confirmed`, `Cancelled` and `Expired` are
  final. A change of mind is a **new proposal**, not a resurrection: the trail of the
  first one has to survive intact.
- **Anything derived from an order's status, other than the ticket.** Named again because
  it is the rule most likely to be broken by accident: a backing order reaching
  `Cancelled`, `Expired` or `Voided`, or an *unapproved* order reaching `Issued`, moves
  **nothing** on the proposal. The one exception is spelled out in
  [Confirmed follows the ticket](#confirmed-follows-the-ticket), and it is not a template
  for a second one.

## Assignment is a status change only between `New` and `Open`

`assignedAgentId` is a field on every proposal and may be set, changed or cleared in any
status. Its effect on the status is narrow and total:

| Proposal is | `agentId` given | `agentId` null |
|---|---|---|
| `New` | → `Open` | no-op |
| `Open` | stays `Open` (reassigned) | → `New` |
| `Sent`, `Pending` | no status change | no status change |
| terminal | rejected `409` | rejected `409` |

Two guards, both enforced before anything is written:

- The assignee MUST be a member of **this** agency. The id comes from a picker, and a
  stale or hand-edited one must not be able to park an agency's work on somebody outside
  it. Non-members are rejected `422`.
- Assigning to whoever already holds it is a **successful no-op**, not an error, so a
  double-tapped picker does not litter the trail.

## The 6 option statuses — a DIFFERENT vocabulary

> **These are not proposal statuses and never appear in `proposal.status`.** An option
> is one attached order or offer; it carries its own status on its own axis. Three vocabularies
> meet on a proposal and must never be mixed: the **proposal's** seven statuses above,
> an **option's** six below, and each backing **order's** own statuses in
> [ORDER-STATE-MACHINE.md](ORDER-STATE-MACHINE.md). `Expired` exists in all three and
> means something different in each.

Option statuses record the **selection outcome only** — whether the backing order was
actually cancelled or issued is carried by that order's own status, and the two are
legitimately out of step while an asynchronous cancel is in flight.

| Status | Meaning |
|---|---|
| `Offered` | Attached and choosable. An order option's backing order is held with the airline in order status `Pending`; an offer option has no order yet and is reshopped each time it is shown. |
| `Approved` | The traveller chose this one. **One or more per proposal** — see below. |
| `Rejected` | The traveller turned this one down (`proposalOptionReject`), or it was still `Offered` when the proposal reached `Confirmed` (not chosen). An order option's backing order is cancelled, or on its way to being cancelled; an offer option has nothing to release. |
| `RejectionFailed` | As `Rejected`, but releasing the airline hold failed permanently. An agent must intervene; this status exists so that need is visible rather than buried in a job log. |
| `Withdrawn` | An agent pulled the option back before the traveller acted on it. |
| `Expired` | The backing order's payment time limit lapsed, or the proposal was cancelled or expired. Reached from `Offered` **and** from `Approved`: a cancelled proposal releases its holds whether or not the traveller had chosen this one. |

### A proposal may have MORE THAN ONE approved option

`Confirmed` is defined as *"the traveller approved **one or more** orders among the
options"*. A traveller booking an outbound from one carrier and a return from another is
one proposal with two approved options.

This is a **change from the earlier single-selection model** and it is load-bearing:

- The partial unique index that enforced *at most one* `Approved` option per proposal is
  **removed**. The service enforces *at least one* on confirm instead.
- `proposalApprove` takes a **list** of option ids, applied in one statement. Offered
  siblings not in that list **stay `Offered`, with their holds**, while the proposal is
  `Pending`. They move to `Rejected` only when the proposal reaches `Confirmed` — if
  issuing the chosen option fails, the alternatives are still there to fall back on.
- Approving is **not** incremental: a second `proposalApprove` replaces the selection
  wholesale rather than adding to it. Two calls that each approve one option leave one
  approved, not two — which is why the operation takes a list.

### Option transitions

| From | To | Cause |
|---|---|---|
| — | `Offered` | `proposalOptionOffer` |
| `Offered` | `Approved` | `proposalApprove` names this option |
| `Offered` | `Rejected` | `proposalOptionReject` names this option |
| `Offered` | `Rejected` | the proposal reaches `Confirmed` with this option still `Offered` (not chosen) |
| `Offered` | `Withdrawn` | `proposalOptionWithdraw` |
| `Offered` | `Expired` | `proposalCancel`, the expiry sweep, or — for an order option — the backing order's payment TTL lapsing |
| `Approved` | `Expired` | `proposalCancel` — the proposal was called off after this option was chosen, so its hold is released |
| `Approved` | `Rejected` | a later `proposalApprove` drops it from the selection |
| `Approved` | `Withdrawn` | `proposalOptionWithdraw` — the only way to undo an approval, and it returns the proposal to a resendable state |
| `Rejected` | `RejectionFailed` | the cancellation dispatch reports a permanent failure |

### Rules on attaching an option

- The proposal MUST be in `New`, `Open`, `Sent` or `Pending`. Terminal is `409`.
- For an **order option**, the order MUST exist, belong to the **same agency** as the
  proposal, still be **held** (order status `Pending`), and not already back another
  option. Each is checked explicitly, so a rejection says which rule it broke rather than
  surfacing a database error.
- **There is no maximum number of options**, of either kind. How many to offer is the
  agent's decision, and an option is never refused because of how many the proposal has.
- This operation **attaches**; it never shops or holds. For an order option the agent
  shops and holds through the normal order flow, then attaches the result. For an offer
  option it stores the **replay record** of a search the agent already ran. This is also
  the entry point for the reverse journey: an agent finishing a booking may attach that
  order to any of their agency's proposals in `New`, `Open`, `Sent` or `Pending`.
- **Every option carries an optional service fee of its own**, and the proposal an optional
  **default service fee**. An option's **effective fee** is its own when set, otherwise the
  proposal's default, otherwise none. It follows the default live, options offered before
  the default was set included, and clearing an option's own fee returns it to the default.
- **The effective fee is what counts.** With none, the agency charges nothing: nothing is
  shown and nothing is copied to the order. A value, zero included, is added when the
  option is presented and copied into the order's service fee when the option is booked or
  its order confirmed. The fee is never read from the order, and a later change to the
  default never changes a fee already written to one.
- **Fees can be changed in `New`, `Open` and `Sent`**, with `proposalUpdate` (the default)
  and `proposalOptionUpdate` (an option's own). From `Pending` on both are `409`, so a fee
  does not move after the traveller agreed to it. The agency sees whether each option's fee
  is its own or the default (`serviceFeeSource`: `Option` or `Proposal`); the traveller sees
  only the fee, per the fee display.

## Two kinds of option

An option is an **order option** or an **offer option**. There is no third kind.

| | Order option | Offer option |
|---|---|---|
| What is stored | The held order (`order_id`) | A **replay record**: the original search request, the exact flights chosen (carrier, flight number and departure date per segment) and the fare brand |
| Price shown | The order's price, live from the order | Reshopped from scratch each time the option is presented, reused only within its `offerExpiration` |
| Clock shown | The order's `paymentTimeLimit` — a held price | The offer's `offerExpiration`, typically minutes — a live price that may change next time |
| Valid until | Its `paymentTimeLimit` (or `priceGuaranteeTimeLimit`, if earlier) passes | Its first flight departs, or a reshop no longer finds the combination |
| Airline record | PNR from the start | None until booked; then the new order is linked to the option |

Offer options exist because many carriers, low-cost carriers above all, cannot hold: an
agency could never otherwise put their flights in front of a traveller. **The offer itself
is never stored as the truth** — it is perishable; only the path that produced it is.

Rules that follow:

- **A reshop that no longer finds the combination** (same segments, same fare brand)
  returns the option as **not available**, with no price and nothing to approve, and
  writes `OptionUnavailable` against `System` once per change into that state. That is a
  presentation state, not an option status: a later reshop that finds it again makes it
  available again.
- **The traveller approves an offer option at the live price they were shown**, with no
  agent check. An approval that arrives after that price's `offerExpiration` is answered
  with a fresh reshop, and the traveller approves again.
- **Fee display** is fixed on the proposal when it is sent, from the agency's setting or the
  agent's choice: `Transparent` shows the fare and the service fee apart, `TotalOnly` shows
  one total and discloses no fee to the traveller. The agency always sees both.

## The traveller decides, the robot acts

The traveller's operations — approve, reject, request changes, cancel, message — **record a
decision and return**. None of them books, issues or cancels anything, and no airline call
runs inside them. Airline work is the **proposals robot**'s: a background task that
observes proposals and nothing else.

- **Auto ticketing** is a flag fixed on the proposal when it is sent, from the agency's
  setting (`Off`, `On`, or left to the agent). With it on, an approval queues the robot,
  which books an offer option on hold (`airOrderCreate`, then links the order to the
  option) and issues it (`airOrderIssue`), or issues an order option's held order, paying
  with the **default form of payment of the governing payment rule**. It writes
  `OptionAutoTicketed`; the order reaching `Issued` then confirms the proposal by
  [Confirmed follows the ticket](#confirmed-follows-the-ticket), unchanged.
- **If issuing fails** — including when the rule has no default — the option stays
  `Approved`, an order already booked for it stays linked and held, never issued unpaid,
  the siblings keep their holds, and `OptionAutoTicketFailed` names the reason.
- **With auto ticketing off**, the approved option waits for an agent, who reshops and
  issues it at the price then; that price is the agency's risk.
- **Releasing holds** — rejected options, and siblings not chosen once `Confirmed` — is the
  robot's too, as the cancellation dispatch was.

**Everything the robot writes is a `Task` entry**, labelled `AGW Tasks` and naming the
task and the work it was doing: `OptionOffered` for the order it booked and linked,
`OptionAutoTicketed` / `OptionAutoTicketFailed`, `OptionCancelFailed`, and the
`OptionCancelRequested` of its own release sweep. None of those is `System` — a robot's
act is the robot's, and an agency chasing a stuck ticket needs the trail to say which
automation stopped. The one thing the robot does **not** sign is the confirmation:
`ProposalConfirmed` carries the approver, because issuing is how the robot carries out
their decision rather than a decision of its own.

This is why approval moves the proposal to `Pending`, not `Confirmed`: the traveller has
decided, and the agency (by hand or through its robot) still owes the ticket.

## Origin

Where a proposal came from. Both origins run the **identical** lifecycle and both are
approved by the traveller, so this records provenance rather than behaviour.

| Origin | Meaning | Entry status |
|---|---|---|
| `Traveller` | The traveller raised it in the traveller app. | `New` |
| `Agent` | An agent raised it in BookingPad on a traveller's behalf. | `Open` — an agent raising one has already taken it |

## Actors

**These five are the complete set**, and every entry carries exactly one of them.

| Actor | Who |
|---|---|
| `Agent` | An agency agent, acting in BookingPad. |
| `Traveller` | The proposal's **main contact**: one traveller profile of the agency, the sole approver. Acts in the traveller app, or in the travellers web app through a magic link. |
| `Admin` | An AirGateway operator acting through the hub console. Kept distinct from the agency's own agents so a support intervention is never mistaken for something the agency did. |
| `Task` | An **AirGateway automation** — one agw-tasks task — carrying out work somebody has already decided on: the proposals robot booking an offer option, auto ticketing an approved one, releasing a hold it was told to release. Kept distinct from `System` because a robot is a *named thing* an agency can be told about and an operator can go and look at, where "the platform" is not: "the proposals robot could not ticket this" is an answer, "the system could not" is not. Labelled **`AGW Tasks`**. |
| `System` | **The platform's own act**, with no task and nobody at a keyboard behind it: drawing a consequence from a decision somebody else made — the move back to `Open` once every option is rejected, marking the unchosen siblings of a confirmed proposal for release — a reshop finding an offer gone, the expiry sweep. Kept because those entries are nobody's doing and must not be attributed to whoever happened to act just before them. Labelled **`AGW System`**. |

### `Task` and `System` are told apart by who *initiated*, never by the action

The same action can be written by either, so the rule is about the work, not the name:

- **Anything an agw-tasks task does is a `Task` entry**, whatever it did. A task's action
  is a task action, not a system action.
- **`System` is the platform acting on its own**, inside a transaction somebody else's
  decision started, or on a sweep the platform itself runs.
- Where one entry point has **both callers**, the entry follows the caller rather than the
  endpoint. The cancellation dispatch is the live case: agw-tasks' own sweep names itself
  and writes `Task`; AGW API V2's order-status scheduler names no task, and that run is
  `System`. `OptionCancelRequested` is therefore legitimately one or the other, and a
  reader must not infer the actor from the action.

Two properties that follow, and are normative:

- **A `Task` entry carries no actor id.** It carries the task's own `taskName` and
  `taskAction`, both mandatory — a task is identified by what it is and what it did, never
  by the run that happened to execute it. An entry missing either is refused rather than
  written half-formed.
- **The two platform labels are `AGW Tasks` and `AGW System`**, a pair on purpose, so a
  reader meets two platform actors rather than one name and one mystery. `AGW System`
  replaces the `AirGateway` label new entries used to carry; **entries already written keep
  the label they were written with**, because the trail is append-only and a relabelling
  pass would be a rewrite of what the history says.

## History actions

The trail is **append-only**. An entry has no `updated_at` and is never rewritten — a
correction is a further entry. The actor's name is stored as it stood at the time rather
than joined, so an agent who later leaves or is renamed cannot rewrite what the history
says they did.

| Action | Recorded when |
|---|---|
| `ProposalRaised` | The proposal was created. Always the first entry in a trail. |
| `AgentAssigned` | An agent took the proposal, or it was reassigned or unassigned. |
| `OptionOffered` | An agent attached an option. Details name it and the order backing it. Also written against `Task` when the proposals robot books an offer option and links the order to it, with `details.booked_by: "ProposalsRobot"`. |
| `OptionWithdrawn` | An agent pulled an option back. |
| `ProposalSent` | The proposal was sent to the traveller. `details.resend` is `true` for every send after the first, so the trail shows the round trips rather than flattening them. |
| `OptionRejected` | An option was rejected — by `proposalOptionReject` (traveller, or agent with `details.on_behalf_of_traveller: true` and a **mandatory** comment), or against `System` with `details.reason: "NotChosen"` when the proposal was confirmed without it. |
| `ProposalReopened` | A rejection left no option `Offered` or `Approved`, so the proposal went back to `Open`. `System` actor, `details.reason: "AllOptionsRejected"`. |
| `OptionUnavailable` | A reshop no longer found an offer option's flights. `System` actor. |
| `OptionAutoTicketed` | The proposals robot issued an approved option. Details name the order. `Task` actor — the robot is an agw-tasks task, and the entry names it. |
| `OptionAutoTicketFailed` | The proposals robot could not issue an approved option. Details carry the reason. `Task` actor, naming the robot: the agency reading this needs to know *which* automation stopped, not that "the system" did. |
| `ChangesRequested` | The traveller asked for different options or added detail. Their comment is in the details. |
| `OptionApproved` | One or more options were approved. Details name **all** of them; siblings stay `Offered`. Normally the traveller's own act; when an agent recorded a choice the traveller gave them outside the app, the actor is the agent, `details.on_behalf_of_traveller` is `true` and `details.comment` (**mandatory** there) names the channel. |
| `ProposalCancelled` | The proposal was cancelled. The actor says by which side. Comment **optional for the traveller** — forcing one produces filler rather than insight — and **mandatory for an agent or admin**, where it names the external channel the traveller's decision arrived through. |
| `ProposalConfirmed` | The proposal reached `Confirmed`. Against **the actor who approved the option** — the traveller, or the agent who recorded their choice — with `details.trigger: "OrderIssued"`, `details.order` and `details.option` when the approved order's ticket confirmed it; against the agent when confirmed by hand. Never `System` and never `Task`: ticketing carries out an approval somebody gave, and the trail names them. |
| `ProposalExpired` | The deadline fell due. `System` actor — the expiry sweep is the platform's own clock, not a task and nobody's decision. |
| `ExpiryChanged` | The deadline was set, extended or cleared. Details carry old and new. |
| `ServiceFeeChanged` | An agent changed the proposal's default service fee, or an option's own. Details carry `previous_service_fee` and `new_service_fee`, and `option` when it is an option's. Visible to the agency only. |
| `NoteAdded` | An internal free-text note. The agency talking to itself. |
| `TravellerMessaged` | An agent wrote **to the traveller**. Kept apart from `NoteAdded` because the trail is evidence an agency shows that customer, so which of the two it was has to be legible. |
| `AgencyMessaged` | The traveller wrote **to the agency**. The other half of `TravellerMessaged`, and the reason the trail needs no separate messages resource: the pair *is* the thread, each entry carrying its text in `details.message`, and the direction is legible from the action alone rather than inferred from the actor. Both are visible to both sides. |
| `OptionCancelRequested` | A rejected option's airline hold was handed to the cancellation dispatch (the proposals robot's release job). One entry **per attempt**, so the trail shows the retrying rather than hiding it. **`System` or `Task`, by who queued it**: `System` when the release was queued as the direct consequence of a rejection or of a confirmation releasing the siblings, `Task` when agw-tasks' own sweep picked the option up. The action alone does not say which — read the actor. |
| `OptionCancelFailed` | Releasing a rejected option's hold failed permanently. `Task` actor: only the robot that attempted the release reports this, and the agent it is written for needs to know which automation gave up. |

### The two trails

An agency reads **all** of it. A traveller reads the story of their own request —
raised, sent, offered, withdrawn, approved, changes requested, cancelled, confirmed,
expired, deadline changed, and both halves of the conversation they are party to
(`TravellerMessaged`, `AgencyMessaged`) — **including a `ProposalCancelled` or an
`OptionApproved` an agent entered on their behalf, comment and all**, and **not** the
parts where the agency is talking
to itself: `NoteAdded`, `AgentAssigned`, `OptionCancelRequested`, `OptionCancelFailed`,
`ProposalReopened`, `OptionUnavailable`, `OptionAutoTicketed`, `OptionAutoTicketFailed`,
and anything an `Admin` did. `OptionRejected` is in the traveller's trail. That split is why an internal note and a message to the
traveller are separate actions rather than one.

## Activity — the trail, aggregated

The trail answers *what happened to **this** proposal*. An agency has to answer the same
question from the other end: **what has happened that nobody here has seen yet** —
across every proposal at once, newest first — because the alternative is an agent
opening twenty requests to find the one customer who is waiting on them.

That is **one read over the same entries**, never a second store. Nothing below adds a
row to a trail, changes what a trail contains, or gives a proposal a second history:

| Operation | Path | What it does |
|---|---|---|
| `proposalActivityList` | `GET /v2/proposals/activity` | Every history entry in the caller's scope, newest first, each flagged seen or unread, each naming the proposal it belongs to. |
| `proposalActivityAcknowledge` | `POST /v2/proposals/activity/acknowledge` | Records that the caller's side has seen one proposal's trail — or every trail in scope — up to a given entry. |

### Scoped by audience, never by status

The feed is scoped exactly as every other proposal read is: an agency sees its own
proposals' entries, a traveller sees their own, and a traveller sees only the half of
each trail [the two trails](#the-two-trails) rule already grants them.

**There is no `status` filter, by design — not as a default, not as an option.** A
terminal proposal cannot produce new activity, so filtering by status buys nothing and
costs the feed its integrity: the moment a proposal reached `Confirmed` or `Cancelled`,
every entry on it would vanish from the feed **including the entry that just recorded
it**, and a feed that can never show a confirmation is not a feed.

The stronger reason is the cancellation dispatch. It is asynchronous and writes
`OptionCancelRequested` / `OptionCancelFailed` some time after the rejection or
confirmation that queued them, so one of those entries can land on a proposal that has gone terminal in between.
A status-filtered feed would hide precisely the `OptionCancelFailed` that needs an
agent, on precisely the proposals nobody is looking at any more. Time ordering already
buries dead proposals; that is the whole mechanism required.

### Seen is the agency's, not each agent's

An agency inbox is worked by a desk, not by one person. **Seen means seen by anybody on
that side**: one agent opening a request clears it for all of them, which is what stops
five agents chasing the same message.

The cost is real and is accepted rather than hidden: an agent cannot tell *nobody has
read this* from *a colleague read it and did nothing*. So an entry reports **who**
cleared it and **when**, and a surface says so — "read by maria@ 20 min ago" — instead
of merely dropping a dot. If a desk ever needs *unread by me*, that is a second audience
row and not a redesign.

The two sides count independently. An agent reading the trail does not mark it read for
the traveller, and the traveller reading it in their app does not clear the agency's
badge.

### The watermark is an entry id, never a timestamp

Seen state is a **watermark per (proposal, audience)**: the highest entry the audience
has seen. Unread is everything above it. One row per proposal rather than one per entry,
and one write per proposal opened.

**It is keyed on the entry's identity, never on `occurred_at`.** `occurred_at` is when
the action *happened*, which is deliberately not when the row was written — a queued job
stamps the moment it acted. A timestamp watermark would therefore swallow, in silence,
every entry written after a watermark that already covers its timestamp. The identity
only ever goes up.

Two corollaries that follow from that and are normative:

- **The watermark only moves forward.** Acknowledging an older entry than the one
  already recorded is a successful no-op, so a re-read, a double-tapped button and two
  agents acting at once cannot un-see anything.
- **Seen is computed per entry, not per proposal.** A proposal read an hour ago that the
  traveller has written on twice since comes back with those two entries unread and
  everything under them seen. A per-proposal flag would collapse exactly the distinction
  the feed exists to draw.

### Acknowledging is an explicit write

**Reading a trail does not mark it seen.** `proposalHistory` and `proposalActivityList`
are safe, repeatable reads and must stay that way: a `GET` that moves the watermark
means a browser prefetch, a re-render, or a partner polling the trail silently clears an
agency's unread state, and it makes the history endpoint unsafe to retry.

So a surface acknowledges deliberately — when it has actually put the trail in front of
a person, and from an explicit "mark all as read". Acknowledging with no proposal named
covers every proposal in scope.

### Activity is read, not delivered — to the agency

Nothing here delivers anything **to the agency**; the feed is a thing an agent looks at,
and a message reaches its recipient when they next read it. That is a known gap below,
not a property of the design — when delivery arrives it hangs off these same entries.
The **traveller** is emailed on three events; see
[Traveller access](#traveller-access-email-and-magic-link).

### The layer contract for activity

| Layer | What it owns |
|---|---|
| **hub persistence** | `bookings.proposal_history_seen` — the watermark, keyed `(proposal_id, audience, audience_id)` with `audience` in (`Agency`, `Traveller`). **Mutable by design, which is exactly why it is not a column on an entry**: the trail stays append-only and carries no record of who read it. |
| **hub-api-v2** | `GET /agw/proposals/activity`, `POST /agw/proposals/activity/acknowledge`, scoped by the same `agency_id`-or-`traveller_id` pair every other proposal read takes. The traveller's narrower trail is applied by the one existing filter, never re-implemented per endpoint. |
| **agw-api-v2** | The two operations above. Page size is **50, both maximum and default** — hub's pager caps at 50 and a spec that promised more would 500. |
| **BookingPad** | The bell and the feed live **inside the Proposals views only**: right-aligned on the status-tab row, with the feed as a view of the existing `/proposals` route rather than a route of its own. An agent elsewhere in the product sees no badge, deliberately, for now. |
| **Traveller app**, **travellers web app** | May read the same endpoint under the `Traveller` audience. Not required to. |

**An unknown action must still render.** Every surface reading the feed shows an action
it does not recognise under its raw name rather than dropping the row — the rule the
trail already follows, and what lets one layer lag another by a deploy without losing
entries.

## The traveller's view: a proposal becomes a booking

The traveller app has two lists, and the rule for each is short:

- **Proposals** shows the traveller's **live** proposals — `New`, `Open`, `Sent`,
  `Pending` — plus `Cancelled` and `Expired` as history. **`Confirmed` is not shown
  there.** A confirmed proposal has turned into a booking, and the booking is what the
  traveller now looks at.
- **Bookings** shows every order **from `Issued` onwards** — issued, started, completed —
  that the traveller is a passenger on, **whether or not a proposal ever existed for it**.
  An agency may deliver a ready-to-fly booking with no proposal at all, and it appears
  exactly like one that came out of a proposal; the proposal process is a way to get to a
  booking, not a prerequisite for one.

Two consequences worth stating:

- **A held order is not a booking.** Orders in order status `Pending` are not listed
  under Bookings. They are the agency's shelf — options an agent is assembling, possibly
  not yet `Sent` — and showing them would leak the shelf to the traveller before the
  agent decided to show it, as well as presenting an unticketed hold as a trip.
- **Cancelled options disappear on their own.** When confirmation rejects the unchosen siblings and
  the dispatch cancels their holds, those orders leave order status `Pending` for
  `Cancelled`, and were never bookings in the first place.

This is why [Confirmed follows the ticket](#confirmed-follows-the-ticket) matters to the
traveller and not only to the agency: the moment the ticket is issued, the proposal leaves
one list and the booking appears in the other, with no button pressed by anyone.

## Traveller access: email and magic link

The first traveller channel is **email**, ahead of any app. It reaches every traveller
with nothing installed.

- **Recipient.** The proposal's main contact, at the email address on their profile, read
  when the email is sent. Nobody else.
- **Three emails**, each with a magic link: **proposal sent** (every `proposalSend`, resends
  included); **expiry warning**, for an order option still `Offered` or `Approved`, a
  set number of hours (agency setting, default 2) before the earlier of its order's
  `paymentTimeLimit` and `priceGuaranteeTimeLimit`, once per option and deadline — never
  for offer options, whose disappearance nobody can predict; **booking confirmed**, when the
  proposal reaches `Confirmed`.
- **Minimal content.** The agency's branding (logo, name, address — the agency's, never
  the consumer's), route, dates, passenger counts by type and one button. No options,
  prices, names or other personal data. English, from `proposals-noreply@bookingpad.app`;
  replies are not read.
- **The magic link** signs the traveller in with no password and is scoped to **that one
  proposal**: any other proposal, the same traveller's included, is not found. It is
  reusable and valid for the proposal's whole life, in every status — read-only outside
  `Sent`. Every send issues a new link; earlier ones stay valid.
- **Changing the profile's email revokes every link sent to the old address**, at once:
  a mistyped address may already be a leak. Access returns only with a new send.
- **The risk is accepted for now:** whoever holds the link acts as the traveller, an
  approval with auto ticketing on included. Stronger, agency-chosen traveller
  authentication is future work and changes nothing else on this page.

The link opens the **travellers web app**, which shows one proposal: its options side by
side with their clocks and prices under the fee display, and approve, reject and comment
on `Sent`. After an approval it says only that the agency will be in touch. On a
`Confirmed` proposal the traveller sees **only the option or options whose orders were
issued**; the others are not listed. The agency's view is unchanged.

## Deadlines: the proposal's, and the options'

Three clocks, and conflating them is a bug:

- **The proposal's `expiresAt`** is the deadline the agent set, extendable. When it falls
  due, the **proposal** moves to `Expired` — but only from `New`, `Open` or `Sent`.
- **Each option's validity.** An order option stops being valid when its order's
  `paymentTimeLimit` passes — that lapse also moves the **option** to `Expired`. An offer
  option stays valid until its first flight departs, or a reshop no longer finds it.
- **The proposal also expires when it has live options (`Offered` or `Approved`) and none
  of them is valid any more**, from `New`, `Open` or `Sent`. Whichever of this and
  `expiresAt` comes first.

`Pending` never expires, as before. A proposal with no deadline and no live options never
expires on its own.

## The layer contract

Hub is the **only** layer that persists this vocabulary. It declares the closed sets in
code and reconciles them into `bookings.proposal_statuses`,
`bookings.proposal_option_statuses` and `bookings.proposal_history_actions` at start-up,
which the foreign keys on the status columns make load-bearing: an undeclared status is
rejected at the write boundary rather than created on demand.

| Layer | Where the names live | Rule |
|---|---|---|
| **hub-api-v2** | `domain/proposal.go` — `ProposalStatuses`, `ProposalOptionStatuses`, `ProposalHistoryActions` | The single place the taxonomy is edited. Every guard uses the declared constants, never a string literal. |
| **hub persistence** | `bookings.proposal_statuses` and siblings, reconciled at start-up | FK-enforced. A status not declared in code cannot be written. |
| **hub tests** | `testdata/database/seeds/proposal_statuses.json` and siblings | The harness does **not** run start-up reconciliation, so a new status needs a matching seed row or every test touching it fails. |
| **agw-api-v2** | the `status` enum in `specs/ndcjsonapiv2.openapi.yaml` | Mirrors hub's set. Never writes one hub does not declare. |
| **BookingPad** | `shared/utils/proposal-status.utils.ts`, `features/proposals/models/proposal-status-tabs.ts` | Mirrors hub's set. Labels may differ from stored values; stored values may not. |
| **Traveller app** | its own status mirror | Same rule. |
| **Travellers web app** | its own status mirror | Same rule. Reads through bookingpad-backend with a magic link session, never with a Hub token. |

**Adding or renaming a status touches all seven.** Behaviour changes and spec changes land
in the same PR — this file is updated first, never after the fact.

## Known gaps

Deliberate, tracked, and never precedent.

| Gap | Status |
|---|---|
| **Nothing is delivered to the agency.** No email, push or webhook reaches an agency: it learns a traveller wrote by looking, which is what makes the feed load-bearing rather than a convenience. The traveller's three emails are built in hub and agw-tasks, but agw-tasks does not send them on live yet. | Open |
| **Magic links and the travellers web app are specified here and not finished.** Tracked in agw-v2-specs as `add-travellers-web-app`. Offer options, rejecting one by one, reopening and the proposals robot are built, under `add-proposal-offer-options`. | In progress |
| **The expiry sweep is not live yet.** Hub's `POST /agw/proposals/expiry/dispatch`, called by AGW API V2's order-status scheduler, moves due proposals to `Expired`. It is on release and staging, not yet on live. | In progress |
| **An agency cannot record that *it* turned a request down.** The agency can now cancel from any live status, but `Cancelled` asserts the **traveller's** decision however it was entered, so *the agency declined this* is still not recordable and "how often did we turn work away?" cannot be answered apart from "how often did customers say no?". An agency-side terminal status is the fix if that question is ever asked — reusing `Cancelled` for it is not, because it would corrupt the one thing that status means. | Open |
| **The vocabulary is migrated in hub; the other layers follow.** hub-api-v2 stores the seven statuses above, the six option statuses and the action names on this page (migration `20260908135533_proposals_canonical_vocabulary`), and ships `proposalCancel` (both scopes, any live status), `proposalApprove` (both scopes) and Confirmed-on-issue. AGW API V2, BookingPad and the traveller app are being migrated in the PRs that follow hub's; until each lands, that layer still speaks the older set. | In progress |
| **`Task`, and the `AGW System` label, land with `add-order-history-actors`.** The five actor types, the `taskName` / `taskAction` pair and the two platform labels above are specified here and ship across hub-api-v2, AGW API V2, agw-tasks, BookingPad and hub-web-v2 in that change. Until each layer's PR lands, it writes or renders the older four types, and a surface that does not yet know `Task` must show it under its raw name rather than drop the entry. **Entries written before the change keep the `AirGateway` label and the actor they were written with**; nothing is rewritten, so a long trail legitimately carries both labels. | In progress |
| **Approve takes one option, not a list.** `proposalApprove` on every layer approves a single `option_agw_id`. The siblings stay `Offered` until `Confirmed`, as specified; the list is not implemented. | Open |
| **Expired options' airline holds are not released.** Cancelling a proposal moves its `Offered` and `Approved` options to `Expired`, but the cancellation dispatch follows `Rejected` options only, so those orders stay held with the airline until their own payment time limit lapses. Extending the dispatch to `Expired` options of a `Cancelled` proposal is the fix; naming a failure there `RejectionFailed` would be wrong, so it wants its own status or a rename first. | Open |
| **BookingPad has no agent-side approve or cancel yet.** Both exist on hub; BookingPad's action bar still shows the status-gated "Reject" that the old close carried, and no per-option approve. Follows in the BookingPad PR. | In progress |
