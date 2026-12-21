# Order State Machine — Single Source of Truth

> **Canonical workflow — single source of truth.** This document is *the*
> authoritative definition of order **states**, **workflows**, and **events** for the
> AirGateway platform. All layers — persistence, controller/service, API, and front
> end — MUST conform to the exact names and transitions defined here. Do not invent
> states, rename identifiers, or add transitions without updating this file via PR.
>
> This file supersedes and replaces the retired skill
> `agw-v2-order-status-lifecycle`. There is no other authority; if any code, doc, or
> skill contradicts this file, this file wins and the other must be corrected.

## Naming conventions

- **States** — PascalCase (`Pending`, `Completed`). Stored values MUST match exactly;
  display labels may differ but stored values may not.
- **Coupon statuses** — lowercase `snake_case` (`flown`, `no_show`). Coupons are not
  order states and no order state is named after them; only the *order*-level names are
  PascalCase (see the Coupon model).
- **Workflows** — `Air`-namespaced **PascalCase** (`AirOrderCreate`,
  `AirOrderCreateAndIssue`, `AirOrderVoid`). Canonical layer.
- **Requests** — `air`-namespaced **camelCase** (`airShopping`, `airOfferConfirm`,
  `airOrderCreate`). API Requester layer.
- **Events** — PascalCase, past tense (`AirOrderCreated`, `AirOrderIssued`, `AirOrderReissued`).
  `AirOrderSplit` conforms despite matching its workflow name: the past participle of
  *split* is *split* — a syntactic overlap, not an exception to the rule.
- **Workflow naming rule** — a workflow takes its name from its **last (terminating)
  request** in the API Requester, **PascalCased**. The final request that completes the
  workflow is the one that gives the workflow its name (e.g. a sequence ending in the
  request `airOrderVoid` is the `AirOrderVoid` workflow).

### Case is the disambiguator: `AirOrderCreate` vs `airOrderCreate`

Because a workflow is named after its terminating request, the workflow and that last
request are *always* the same term. **Case is what tells them apart, and it is
normative:**

| | Layer | Case | Example | Cardinality |
|---|---|---|---|---|
| **Workflow** | Canonical (provider-agnostic) | `PascalCase` | `AirOrderCreate` | 1 transition + 1 event |
| **Request** | API Requester (provider-specific) | `camelCase` | `airOrderCreate` | 1..n per workflow |

So `AirOrderCreate` is the workflow `airShopping → airOfferConfirm → airOrderCreate`,
and `airOrderCreate` is only the third of those three requests. Reading
`AirOrderCreate` never means "one HTTP call"; reading `airOrderCreate` never means
"a state transition".

Two triggers are **requests only — they are not workflows**, and are therefore always
camelCase:

- `airOrderRetrieve` — the detection mechanism. Every airline-sourced state change is
  discovered by it; it is never invoked as a workflow and has no PascalCase form.
- `airOrderChangeNotif` — the inbound airline callback. Informational only, no
  transition, so no workflow exists to PascalCase.

`AirOrderIssueExternal` is the one PascalCase name that is **not** a workflow: it is a
named *detection transition* in the canonical layer (it drives one transition and emits
one event), discovered by an `airOrderRetrieve`. PascalCase marks canonical-layer
concepts; camelCase is reserved for things you actually call in the API Requester, and
`AirOrderIssueExternal` is never called.

## Diagrams — one per workflow

The lifecycle is drawn **one workflow at a time**. A single aggregate diagram forces the
reader to assemble a workflow from edges scattered across it; each diagram below is the
whole truth about one workflow and nothing else — the status it must start from, the API
Requester request sequence that fulfils it, the status it lands on, and the one event it
emits.

These diagrams are the two normative tables ([§ Workflows → Transitions → Events](#workflows--transitions--events)
and [§ Workflow ↔ request catalogue](#workflow--request-catalogue)) drawn. Every row in
both tables links to the drawing for its workflow or trigger, and every drawing below is
reachable from the row that defines it. Where a diagram and a table disagree, the table
wins.

Shapes carry meaning and are identical in every diagram:

| Shape | Meaning |
|---|---|
| Rounded — `([Issued])` | A canonical order status |
| Rectangle — `[airOrderReshop]` | An API Requester request (camelCase) |
| Framed — `[[airOrderRebook]]` | The **terminating** request — the one the workflow is named after |
| Dashed edge | An optional request, a side effect, or a no-op |
| Label on the edge into a status | The canonical event emitted |

Nothing moves until the terminating request returns OK. An incomplete or failed
sequence leaves the order exactly where it was — no transition, no event (see
§ The binding rule).

### Entry points

Two workflows, and only these two, create an order.

#### `AirOrderCreate`

```mermaid
---
title: "AirOrderCreate — start → Pending"
---
flowchart LR
    S(["start"]) --> A["airShopping"] --> B["airOfferConfirm"]
    B -. optional .-> O["airSeatAvailability<br/>airServiceList"]
    O -.-> C
    B --> C[["airOrderCreate"]]
    C -- AirOrderCreated --> T(["Pending"])
```

The order is created but not issued; it now sits against the airline's payment time
limit.

#### `AirOrderCreateAndIssue`

```mermaid
---
title: "AirOrderCreateAndIssue — start → Issued"
---
flowchart LR
    S(["start"]) --> A["airShopping"] --> B["airOfferConfirm"]
    B -. optional .-> O["airSeatAvailability<br/>airServiceList"]
    O -.-> C
    B --> C[["airOrderCreateAndIssue<br/>carries form of payment"]]
    C -- AirOrderIssued --> T(["Issued"])
```

Technically the same path as `AirOrderCreate`; the terminating request carries a form of
payment, which issues the order immediately and skips `Pending` altogether.

### Issuing a pending order

#### `AirOrderIssue`

```mermaid
---
title: "AirOrderIssue — Pending → Issued"
---
flowchart LR
    S(["Pending"]) -. optional .-> R["airOrderReprice"]
    R -.-> I
    S --> I[["airOrderIssue"]]
    I -- AirOrderIssued --> T(["Issued"])
```

### Ending the order

#### `AirOrderCancel`

```mermaid
---
title: "AirOrderCancel — Pending → Cancelled, or Issued → Cancelled to a voucher"
---
flowchart LR
    S(["Pending"]) --> C[["airOrderCancel"]]
    I(["Issued"]) --> V[["airOrderCancel<br/>value kept as a voucher"]]
    C -- AirOrderCancelled --> T(["Cancelled<br/>terminal"])
    V -- AirOrderCancelled --> T
```

Cancellation applies to an order that was never issued, and to an issued order cancelled
**to a voucher**: the airline keeps the order's value as credit for the traveller instead
of refunding it. Both emit `AirOrderCancelled`; the voucher is recorded as the event's
transaction type, which is what tells the two apart. Any other issued order is ended by
`AirOrderVoid` or `AirOrderRefund`, never by `AirOrderCancel`.

#### `AirOrderVoid`

```mermaid
---
title: "AirOrderVoid — Issued → Voided"
---
flowchart LR
    S(["Issued"]) --> A["airOrderVoidCheck"] --> B[["airOrderVoid"]]
    B -- AirOrderVoided --> T(["Voided<br/>terminal"])
```

Both requests are required: if `airOrderVoidCheck` does not clear, the workflow does not
complete and the order stays `Issued`.

#### `AirOrderRefund`

```mermaid
---
title: "AirOrderRefund — Issued → Refunded"
---
flowchart LR
    S(["Issued"]) --> A["airOrderRefundQuote"] --> B[["airOrderRefund"]]
    B -- AirOrderRefunded --> T(["Refunded<br/>terminal"])
```

### Rebooking

#### `AirOrderRebook`

```mermaid
---
title: "AirOrderRebook — Issued → Pending"
---
flowchart LR
    S(["Issued"]) --> A["airOrderReshop"] --> B["airOrderReshopConfirm"] --> C[["airOrderRebook"]]
    C -- AirOrderRebooked --> T(["Pending"])
```

Rebooking without payment sends the order **backwards** to `Pending`, where it is subject
to a payment time limit again and must be issued by `AirOrderIssue`.

#### `AirOrderRebookAndIssue`

```mermaid
---
title: "AirOrderRebookAndIssue — Issued → Issued"
---
flowchart LR
    S(["Issued"]) --> A["airOrderReshop"] --> B["airOrderReshopConfirm"] --> C[["airOrderRebookAndIssue"]]
    C -- AirOrderReissued --> T(["Issued"])
```

Same first two requests as `AirOrderRebook`; the terminating request reissues in place,
so the order never leaves `Issued` and the event is `AirOrderReissued`, not
`AirOrderRebooked`.

### Structural

#### `AirOrderSplit`

```mermaid
---
title: "AirOrderSplit — Issued → Issued, plus a new Issued order"
---
flowchart LR
    S(["Issued<br/>source order"]) --> A[["airOrderSplit"]]
    A -- AirOrderSplit --> T(["Issued<br/>source order, status unchanged"])
    A -. "side effect: new PNR, new AGW id" .-> N(["Issued<br/>new order"])
```

The dashed edge is the one thing a pure state diagram cannot express: the split creates a
**second order**, already `Issued`. The source order's own status does not move, which is
why the canonical transition is a self-transition on `Issued`.

### Servicing

Four workflows that change what the order contains without changing its status. Each
still emits exactly one event.

#### `AirOrderAddServices`

```mermaid
---
title: "AirOrderAddServices — Issued → Issued (no status change)"
---
flowchart LR
    S(["Issued"]) --> A["airOrderServiceList"] --> B[["airOrderAddServices"]]
    B -- AirOrderServicesAdded --> T(["Issued<br/>status unchanged"])
```

#### `AirOrderAddSeats`

```mermaid
---
title: "AirOrderAddSeats — Issued → Issued (no status change)"
---
flowchart LR
    S(["Issued"]) --> A["airOrderSeatList"] --> B[["airOrderAddSeats"]]
    B -- AirOrderSeatsAdded --> T(["Issued<br/>status unchanged"])
```

#### `AirOrderRemoveServices`

```mermaid
---
title: "AirOrderRemoveServices — Issued → Issued (no status change)"
---
flowchart LR
    S(["Issued"]) --> B[["airOrderRemoveServices"]]
    B -- AirOrderServicesRemoved --> T(["Issued<br/>status unchanged"])
```

#### `AirOrderRemoveSeats`

```mermaid
---
title: "AirOrderRemoveSeats — Issued → Issued (no status change)"
---
flowchart LR
    S(["Issued"]) --> B[["airOrderRemoveSeats"]]
    B -- AirOrderSeatsRemoved --> T(["Issued<br/>status unchanged"])
```

Removal needs no listing request: what is already on the order is known.

### Detection — not workflows

Nothing below is invoked as a workflow. Every transition here is **discovered** by an
`airOrderRetrieve` against the airline (Rule 8), so `airOrderRetrieve` is drawn as the
request in each of them, with one exception: a **ticketless** order (one with no airline
tickets, so no coupons) is moved to `Started` and `Completed` by the flight schedule
(Rule 5).

#### `airOrderRetrieve` against a `Pending` order

```mermaid
---
title: "Detection on Pending — external issuance and expiry"
---
flowchart LR
    S(["Pending"]) --> R["airOrderRetrieve"]
    R -- "AirOrderIssuedExternal<br/>issued airline-side, outside the platform" --> A(["Issued"])
    R -- "AirOrderExpired<br/>payment time limit lapsed" --> B(["Expired<br/>terminal"])
    R -. "no change: no transition, no event" .-> S
```

`AirOrderIssueExternal` is the PascalCase name of the top transition. It is a *named
detection transition*, never a workflow — nobody calls it; it exists so Rule 8 has an
explicit `(Pending, Issued)` row. Only `Pending` can expire.

#### `airOrderRetrieve` against an `Issued` order — travel states

Two worlds of airlines, one outcome (Rule 9). A **ticketful** order (the airline issued
tickets) moves only on its coupon statuses, read by `airOrderRetrieve`. A **ticketless**
order moves only on its flight schedule. Both reach the same states and emit the same events.

```mermaid
---
title: "Travel states — Started and Completed, by coupons or by schedule"
---
flowchart LR
    S(["Issued"]) --> R["ticketful: airOrderRetrieve<br/>evaluate the coupon set"]
    S --> T["ticketless: flight schedule"]
    R -. "no coupon settled: stays Issued" .-> S
    R -- "AirOrderStarted<br/>any coupon flown or no_show" --> ST(["Started<br/>transitional"])
    R -- "AirOrderCompleted<br/>every coupon flown or no_show" --> C(["Completed<br/>terminal"])
    T -- "AirOrderStarted<br/>first segment departed" --> ST
    T -- "AirOrderCompleted<br/>last segment over" --> C
    ST --> R2["re-evaluate:<br/>airOrderRetrieve or schedule"]
    R2 -- AirOrderCompleted --> C
```

`Completed` is valid only when the trip is over by its own world's measure: every coupon
settled (ticketful), or the last segment over (ticketless). `Started` is the shape of "not
yet" and always ends on `Completed`. Whether each passenger flew or did not show is never an
order state: it is read on the tickets, coupon by coupon.

#### `airOrderRetrieve` reporting `Blocked` or `Unknown`

```mermaid
---
title: "Detection from any status — Blocked, Unknown, and recovery"
---
flowchart LR
    S(["any status<br/>terminal ones included"]) --> R["airOrderRetrieve"]
    R -- "AirOrderBlocked<br/>airline reports the order blocked" --> B(["Blocked"])
    R -- "AirOrderUnknown<br/>response does not map to a known status" --> U(["Unknown"])
    B --> R2["airOrderRetrieve"]
    U --> R3["airOrderRetrieve"]
    R2 -- "AirOrderUnblocked<br/>block cleared" --> P(["the prior status,<br/>restored exactly"])
    R3 -- "AirOrderRecovered<br/>status mappable again" --> P
```

Both statuses are universal and non-terminal: either can stem from a temporary error, so
the prior status MUST be persisted on entry and is the only status recovery may restore.

### Inbound

#### `airOrderChangeNotif`

```mermaid
---
title: "airOrderChangeNotif — inbound callback, no status change"
---
flowchart LR
    S(["any non-terminal status"]) --> N["airOrderChangeNotif<br/>pushed by the airline, carries a TYPE"]
    N -- "AirOrderChangeNotified<br/>carries the same TYPE" --> T(["the same status,<br/>untouched"])
```

The only trigger in the platform that emits an event without touching the state machine.
Its `TYPE` enum is below.

## States

There are exactly **10** canonical statuses. No others are valid.

`Started` and `Completed` mean the same for every order, whichever world its airline
belongs to (Rule 9); only what triggers them differs (Rule 5).

| State | Kind | Meaning |
|---|---|---|
| `Pending` | Entry / active | Order created but not yet issued. Awaiting ticketing/payment within the time limit. |
| `Issued` | Active | Order issued and held by the airline. The main operational state and central hub. |
| `Cancelled` | Terminal | Order cancelled via `AirOrderCancel`: before issuance, or after it to a voucher (the airline keeps the value as credit). |
| `Expired` | Terminal | Payment time limit lapsed while `Pending`. Time-driven, airline-side; surfaced via `airOrderRetrieve`. |
| `Voided` | Terminal | Issued order voided via `AirOrderVoid`. |
| `Refunded` | Terminal | Issued order refunded via `AirOrderRefund`. |
| `Started` | Transitional (never terminal) | Travel has begun. Ticketful: **some** coupons are on a dead-end status (`flown` or `no_show`), at least one is still open. Ticketless: the first segment has departed. Re-evaluated until it advances to `Completed`. |
| `Completed` | Terminal | Travel is over. Ticketful: **every** coupon is `flown` or `no_show`, in any mix. Ticketless: the last segment is over. |
| `Blocked` | Exceptional (non-terminal) | Airline reports the order as blocked. Reachable from **any** state via `airOrderRetrieve`. May stem from a temporary error, so a later `airOrderRetrieve` may return the order to the state it held before. |
| `Unknown` | Exceptional (non-terminal) | Airline response does not map to a known state. Reachable from **any** state via `airOrderRetrieve`. May stem from a temporary error, so a later `airOrderRetrieve` may return the order to the state it held before. |

## Workflows → Transitions → Events

The authoritative contract. Each row binds a **trigger** to a **transition** and the
**event** it emits. The **Direction** column distinguishes the three kinds of trigger:
*outbound* (workflows we invoke against the airline), *detection* (airline-side
outcomes surfaced via `airOrderRetrieve` — **every** detection transition is discovered by an `airOrderRetrieve`, not only `Blocked`/`Unknown`, except the *scheduled* travel transitions of ticketless orders), and *inbound* (callbacks the airline pushes to us).
Each trigger links to [its diagram](#diagrams--one-per-workflow).

| Workflow / trigger | Direction | From → To | Emitted event |
|---|---|---|---|
| [`AirOrderCreate`](#airordercreate) | outbound | start → `Pending` | `AirOrderCreated` |
| [`AirOrderCreateAndIssue`](#airordercreateandissue) | outbound | start → `Issued` | `AirOrderIssued` |
| [`AirOrderIssue`](#airorderissue) | outbound | `Pending` → `Issued` | `AirOrderIssued` |
| [`AirOrderCancel`](#airordercancel) | outbound | `Pending` → `Cancelled` | `AirOrderCancelled` |
| [`AirOrderCancel`](#airordercancel) (to a voucher) | outbound | `Issued` → `Cancelled` | `AirOrderCancelled` (transaction type voucher) |
| [`AirOrderVoid`](#airordervoid) | outbound | `Issued` → `Voided` | `AirOrderVoided` |
| [`AirOrderRefund`](#airorderrefund) | outbound | `Issued` → `Refunded` | `AirOrderRefunded` |
| [`AirOrderRebook`](#airorderrebook) | outbound | `Issued` → `Pending` | `AirOrderRebooked` |
| [`AirOrderRebookAndIssue`](#airorderrebookandissue) | outbound | `Issued` → `Issued` | `AirOrderReissued` |
| [`AirOrderSplit`](#airordersplit) | outbound | `Issued` → `Issued` (+ new order in `Issued`) | `AirOrderSplit` |
| [`AirOrderIssueExternal`](#airorderretrieve-against-a-pending-order) — `airOrderRetrieve` (order issued airline-side, outside the platform) | detection | `Pending` → `Issued` | `AirOrderIssuedExternal` |
| [`airOrderRetrieve`](#airorderretrieve-against-a-pending-order) (payment time limit lapsed) | detection | `Pending` → `Expired` | `AirOrderExpired` |
| [`airOrderRetrieve`](#airorderretrieve-against-an-issued-order--travel-states) (ticketful: some coupons settled, some still open) | detection | `Issued` → `Started` | `AirOrderStarted` |
| [`airOrderRetrieve`](#airorderretrieve-against-an-issued-order--travel-states) (ticketful: every coupon `flown` or `no_show`) | detection | `Issued` → `Completed` | `AirOrderCompleted` |
| [`airOrderRetrieve`](#airorderretrieve-against-an-issued-order--travel-states) (ticketful: remaining coupons settled) | detection | `Started` → `Completed` | `AirOrderCompleted` |
| [flight schedule](#airorderretrieve-against-an-issued-order--travel-states) (ticketless: first segment departed) | detection (scheduled) | `Issued` → `Started` | `AirOrderStarted` |
| [flight schedule](#airorderretrieve-against-an-issued-order--travel-states) (ticketless: last segment over) | detection (scheduled) | `Started` → `Completed` | `AirOrderCompleted` |
| [`airOrderRetrieve`](#airorderretrieve-reporting-blocked-or-unknown) (airline reports blocked) | detection | *any* → `Blocked` | `AirOrderBlocked` |
| [`airOrderRetrieve`](#airorderretrieve-reporting-blocked-or-unknown) (response unmappable) | detection | *any* → `Unknown` | `AirOrderUnknown` |
| [`airOrderRetrieve`](#airorderretrieve-reporting-blocked-or-unknown) (block cleared / temporary error resolved) | detection | `Blocked` → *prior state* | `AirOrderUnblocked` |
| [`airOrderRetrieve`](#airorderretrieve-reporting-blocked-or-unknown) (state mappable again / temporary error resolved) | detection | `Unknown` → *prior state* | `AirOrderRecovered` |
| `airOrderRetrieve` (no change detected) | detection | *none — state unchanged* | *none* |
| [`AirOrderAddServices`](#airorderaddservices) | outbound | `Issued` → `Issued` (servicing, no status change) | `AirOrderServicesAdded` |
| [`AirOrderAddSeats`](#airorderaddseats) | outbound | `Issued` → `Issued` (servicing, no status change) | `AirOrderSeatsAdded` |
| [`AirOrderRemoveServices`](#airorderremoveservices) | outbound | `Issued` → `Issued` (servicing, no status change) | `AirOrderServicesRemoved` |
| [`AirOrderRemoveSeats`](#airorderremoveseats) | outbound | `Issued` → `Issued` (servicing, no status change) | `AirOrderSeatsRemoved` |
| [`airOrderChangeNotif`](#airorderchangenotif) | inbound (airline callback) | *none — no status change* | `AirOrderChangeNotified` (carries `TYPE`) |

Any `(from, to)` pair not in this table is **invalid** and must be rejected.

Notes on the detection rows:

- **`AirOrderIssueExternal`** is a *named detection transition*, not an outbound
  workflow: the airline issued the order outside the platform and the fact is
  surfaced by an `airOrderRetrieve`. It exists so that Rule 8 (airline state
  overrides local state) has an explicit `(Pending, Issued)` row.
- **`Blocked` → *prior state*** and **`Unknown` → *prior state*** restore the exact
  state the order held immediately before entering `Blocked`/`Unknown` (which may be
  a terminal state). The prior state MUST be preserved when entering either status.
- **A no-change `airOrderRetrieve` is a no-op.** When the retrieve confirms the
  current state, no transition occurs and no event is emitted. The table row exists
  to make this explicit; it is the common case.

## `airOrderChangeNotif` — inbound callback

> Drawn in [§ `airOrderChangeNotif`](#airorderchangenotif).

`airOrderChangeNotif` is a callback the **airline sends to us**. It is strictly
associated with an order but has **no implication on order status** — it never
transitions the state machine. It may arrive while the order is in any non-terminal
state and must be treated as informational. Each notification is recorded with a
`TYPE`, and emits a single `AirOrderChangeNotified` event carrying that `TYPE`.

### `TYPE` values (canonical enum)

The notification `TYPE` is its own canonical list. `AirOrderChangeNotified` always
carries exactly one of the following values. None of them transition the state machine.

| # | TYPE |
|---|---|
| 1 | `Bereavement` |
| 2 | `ChangeByPassengerNotification` |
| 3 | `DocumentationUpdate` |
| 4 | `FakeNameClosed` |
| 5 | `FakeNameWarning` |
| 6 | `FlightBookingCancelledOutsideSchedule` |
| 7 | `FlightCancellation` |
| 8 | `FlightNumberChange` |
| 9 | `FlightTimeChange` |
| 10 | `Illness` |
| 11 | `LaborDisrupt` |
| 12 | `LoyaltyDetailsUpdate` |
| 13 | `NaturalDisaster` |
| 14 | `NeedDocumentation` |
| 15 | `NoReasonGiven` |
| 16 | `OrderDuplicated` |
| 17 | `OrderDuplicatedWarning` |
| 18 | `OrderItemAdded` |
| 19 | `OrderItemCancelled` |
| 20 | `PassengerContactDetailsChange` |
| 21 | `PassengerNameChange` |
| 22 | `PassengerNoShowNotification` |
| 23 | `PaymentTimeLimitChange` |
| 24 | `PaymentTimeLimitExpired` |
| 25 | `PermanentWithdrawal` |
| 26 | `ScheduleChange` |
| 27 | `SeatChange` |
| 28 | `SegmentDuplicatedClosed` |
| 29 | `SegmentDuplicatedWarning` |
| 30 | `ServiceStatusChange` |
| 31 | `Strike` |
| 32 | `UnacceptableReaccommodation` |
| 33 | `UnknownNotification` |
| 34 | `Voluntary` |
| 35 | `Weather` |

> 35 canonical values. `airOrderChangeNotif` remains informational-only — even types
> that *sound* status-changing (e.g. `FlightCancellation`, `PaymentTimeLimitExpired`)
> do **not** move the state machine. Any actual status change is discovered separately
> via `airOrderRetrieve` (detection). Use `UnknownNotification` as the fallback for
> unmapped values.

## `AirOrderSplit` — structural operation

> Drawn in [§ `AirOrderSplit`](#airordersplit).

`AirOrderSplit` divides one order's passengers into two: the original order **stays
`Issued`**, and a **new order** (new PNR, new ID) is created directly in
`Issued`. It is modelled as a self-transition on `Issued` because it does not
change the source order's status; the side effect is the creation of a second
`Issued` order. Pure state-diagram syntax cannot express the spawned order — the
`AirOrderSplit` diagram draws it as a dashed side-effect edge — hence this note is
normative.

## Coupon model (scope: ticketful travel states and ticket detail)

> **Scope.** Coupons appear in this document for **two purposes only**: to move a
> **ticketful** order to `Started` and `Completed`, and to show the agent, ticket by
> ticket, who flew which segment. They are **not** part of any other workflow, event, or
> transition, and no order state is named after a coupon status. A **ticketless** order has
> no coupons; its travel states come from the flight schedule (Rule 5).

A ticketful booking has **multiple coupons** — conceptually one per passenger per segment,
on that passenger's ticket. Each coupon resolves independently to a final value:

| Coupon status | Meaning |
|---|---|
| `flown` | The passenger flew that segment. |
| `no_show` | The passenger did not fly that segment. |

(A coupon may also be *open* — not yet resolved to either final value. A coupon whose
status the airline does not report, or reports in a form that does not map, counts as open.)

### Aggregation rule (ticketful order travel state)

The order's travel state is a pure function of its coupon set, evaluated on each
`airOrderRetrieve` (see
[§ travel states](#airorderretrieve-against-an-issued-order--travel-states)):

| Coupon set | Order state | Terminal? |
|---|---|---|
| Every coupon settled (`flown`/`no_show`), in any mix | `Completed` | Yes |
| **Some** coupons settled, at least one still **open** | `Started` | No — re-evaluate on next `airOrderRetrieve` |
| No coupon settled yet | stays `Issued` | — |

Segment dates and times never move a ticketful order: one whose flights have all departed
but whose coupons are all still open stays `Issued`.

## Rules

1. **Two entry points only.** An order begins at `Pending` (`AirOrderCreate`) or
   `Issued` (`AirOrderCreateAndIssue`). Nothing else creates an order.
2. **Terminal states are final.** `Cancelled`, `Expired`, `Voided`, `Refunded`,
   `Completed` end the lifecycle unconditionally.
   `Started` is **never** terminal (see Rule 5 and the Coupon model). The only thing
   that may follow a terminal state is `Blocked` or `Unknown`, and only as reported by
   `airOrderRetrieve` — and from there the only way forward is back to that same
   terminal state (Rule 3).
3. **`Blocked` and `Unknown` are universal and non-terminal.** Reachable from every
   state (including terminal ones) via `airOrderRetrieve`. Both can stem from a
   **temporary error**, so neither is terminal: a later `airOrderRetrieve` may return
   the order to the exact state it held before entering them (emitting
   `AirOrderUnblocked` / `AirOrderRecovered`). The prior state MUST therefore be
   preserved on entry. [The detection diagram](#airorderretrieve-reporting-blocked-or-unknown) draws these edges from a
   single *any status* node; the transition table is normative.
4. **`Expired` is time-driven, discovered by `airOrderRetrieve`.** It results from the
   payment time limit lapsing airline-side, not from a client operation; the lapse is
   *surfaced* to us via `airOrderRetrieve`. Only `Pending` can expire.
5. **Travel states: coupons for ticketful orders, schedule for ticketless ones.**
   `Started` and `Completed` are post-issuance outcomes of an `Issued` order — never
   triggered by an agent workflow. For a **ticketful** order they are an aggregation over
   its coupons, detected via `airOrderRetrieve` (see the Coupon model): `Started` = some
   coupons `flown` or `no_show`, at least one open; `Completed` = every coupon `flown` or
   `no_show`. Dates and times never move a ticketful order. For a **ticketless** order
   they come from its current flight schedule: `Started` once the first segment has
   departed, `Completed` once the last segment is over. Whether an order is ticketful is a
   fact of the order (the airline issued tickets for it), never a list of airlines.
6. **Rebook returns to `Pending`.** `AirOrderRebook` moves an `Issued` order back to
   `Pending`; `AirOrderRebookAndIssue` keeps it `Issued` and emits `AirOrderReissued`.
7. **`airOrderChangeNotif` never transitions state.** It is inbound, informational,
   and associated to the order; it only emits `AirOrderChangeNotified` with a `TYPE`.
8. **`airOrderRetrieve` is the mechanism for *every* airline-sourced detection.** All
   airline-sourced outcomes — external issuance (`AirOrderIssueExternal`), `Expired`,
   `Started` and `Completed` of a ticketful order, `Blocked`, `Unknown`, and
   `Blocked`/`Unknown` recovery — are discovered by an `airOrderRetrieve`, never by
   invoking a workflow — which is why the three detection drawings
   ([`Pending`](#airorderretrieve-against-a-pending-order), [travel states](#airorderretrieve-against-an-issued-order--travel-states),
   [`Blocked`/`Unknown`](#airorderretrieve-reporting-blocked-or-unknown)) all name it as their request.
   Airline state reported by `airOrderRetrieve` overrides local
   state when it maps to a known state; every such override corresponds to a detection
   row in the table.
   The one exception is the scheduled travel transitions of a ticketless order (Rule 5),
   which have no coupons to retrieve.
9. **One order-status experience for both worlds.** Ticketful and ticketless orders show
   the same states, emit the same events and read the same in every front end; only the
   trigger differs (Rule 5). A state or event that only one world could produce is not
   added. Flown and no-show detail lives on the tickets' coupons, never in the order state.
10. **A no-change `airOrderRetrieve` is a no-op.** When the retrieve confirms the
    order's current state, it drives no transition and emits no event.

## API Requester — provider-specific layer

Everything above this line is the **canonical layer**: states, workflows, and events.
It is **provider-agnostic** and never varies. This section defines the layer *below*
it, the **API Requester**, where each provider (airline) supplies the concrete request
sequence that fulfils a workflow.

### The binding rule

A canonical workflow maps to **one or more** provider requests in the API Requester
(normally between one and three). No matter how many requests it fans out into:

1. The workflow emits **exactly one** canonical event and drives **exactly one** state
   transition, as defined in the contract table above.
2. The transition is **atomic and commit-on-success only.** The state machine moves
   **only** when the workflow completes fully across all its provider requests. Any
   incomplete or failed sequence means **no state change** — the order stays exactly
   where it was. Retries, rollback, and partial-failure handling live entirely inside
   the API Requester and never surface as canonical states.
3. Provider adapters are **pure translations.** They may vary the *how* (number, order,
   and shape of airline requests); they may **never** invent states, events, or
   intermediate statuses, nor change which event a workflow emits.
4. **Requests are camelCase, workflows are PascalCase.** Everything named in this
   section is a *request* and is therefore camelCase; the `####` headings below name the
   *workflow* and stay PascalCase.

### Workflow ↔ request catalogue

The full mapping, in one place. `PascalCase` = canonical workflow, `camelCase` =
API Requester request. Every workflow's **last** request is its own name in camelCase —
that is the naming rule, and the case is the only thing distinguishing the two. Each
workflow links to [its diagram](#diagrams--one-per-workflow), where the same sequence is
drawn.

| Workflow (PascalCase) | Request sequence (camelCase) | Terminating request | Emitted event |
|---|---|---|---|
| [`AirOrderCreate`](#airordercreate) | `airShopping` → `airOfferConfirm` → *(opt. `airSeatAvailability`, `airServiceList`)* → `airOrderCreate` | `airOrderCreate` | `AirOrderCreated` |
| [`AirOrderCreateAndIssue`](#airordercreateandissue) | `airShopping` → `airOfferConfirm` → *(opt. `airSeatAvailability`, `airServiceList`)* → `airOrderCreateAndIssue` | `airOrderCreateAndIssue` | `AirOrderIssued` |
| [`AirOrderIssue`](#airorderissue) | *(opt. `airOrderReprice`)* → `airOrderIssue` | `airOrderIssue` | `AirOrderIssued` |
| [`AirOrderCancel`](#airordercancel) | `airOrderCancel` | `airOrderCancel` | `AirOrderCancelled` |
| [`AirOrderVoid`](#airordervoid) | `airOrderVoidCheck` → `airOrderVoid` | `airOrderVoid` | `AirOrderVoided` |
| [`AirOrderRefund`](#airorderrefund) | `airOrderRefundQuote` → `airOrderRefund` | `airOrderRefund` | `AirOrderRefunded` |
| [`AirOrderRebook`](#airorderrebook) | `airOrderReshop` → `airOrderReshopConfirm` → `airOrderRebook` | `airOrderRebook` | `AirOrderRebooked` |
| [`AirOrderRebookAndIssue`](#airorderrebookandissue) | `airOrderReshop` → `airOrderReshopConfirm` → `airOrderRebookAndIssue` | `airOrderRebookAndIssue` | `AirOrderReissued` |
| [`AirOrderSplit`](#airordersplit) | `airOrderSplit` | `airOrderSplit` | `AirOrderSplit` |
| [`AirOrderAddServices`](#airorderaddservices) | `airOrderServiceList` → `airOrderAddServices` | `airOrderAddServices` | `AirOrderServicesAdded` |
| [`AirOrderAddSeats`](#airorderaddseats) | `airOrderSeatList` → `airOrderAddSeats` | `airOrderAddSeats` | `AirOrderSeatsAdded` |
| [`AirOrderRemoveServices`](#airorderremoveservices) | `airOrderRemoveServices` | `airOrderRemoveServices` | `AirOrderServicesRemoved` |
| [`AirOrderRemoveSeats`](#airorderremoveseats) | `airOrderRemoveSeats` | `airOrderRemoveSeats` | `AirOrderSeatsRemoved` |

Detection and inbound triggers are **not workflows** and have no request sequence of
their own:

| Trigger | Kind | Case | Emitted event(s) |
|---|---|---|---|
| `airOrderRetrieve` | Detection request | camelCase | `AirOrderExpired`, `AirOrderIssuedExternal`, `AirOrderStarted`, `AirOrderCompleted`, `AirOrderBlocked`, `AirOrderUnknown`, `AirOrderUnblocked`, `AirOrderRecovered` |
| [`airOrderChangeNotif`](#airorderchangenotif) | Inbound callback | camelCase | `AirOrderChangeNotified` |
| [`AirOrderIssueExternal`](#airorderretrieve-against-a-pending-order) | Named detection transition (canonical, never called) | PascalCase | `AirOrderIssuedExternal` |

Each is drawn in [§ Detection — not workflows](#detection--not-workflows) and
[§ Inbound](#inbound): [against a `Pending` order](#airorderretrieve-against-a-pending-order),
[the travel states of an `Issued` order](#airorderretrieve-against-an-issued-order--travel-states),
[`Blocked`/`Unknown` from any status](#airorderretrieve-reporting-blocked-or-unknown), and
[`airOrderChangeNotif`](#airorderchangenotif).

Request-only names that never terminate a workflow, and so never have a PascalCase
counterpart: `airShopping`, `airOfferConfirm`, `airSeatAvailability`, `airServiceList`,
`airOrderReprice`, `airOrderVoidCheck`, `airOrderReshop`, `airOrderReshopConfirm`,
`airOrderRefundQuote`, `airOrderServiceList`, `airOrderSeatList`, `airOrderRetrieve`,
`airOrderChangeNotif`.

### Provider adapter matrix (template)

For each `(workflow, provider)` pair, declare the request sequence. Fill one table per
workflow that actually varies by provider; workflows that are identical everywhere need
no entry.

#### `AirOrderCreate` (example)

> Drawn in [§ `AirOrderCreate`](#airordercreate).

Minimal ("fastest") happy-path implementation. Additional optional requests exist and
may be inserted, but the minimal sequence is three requests:

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airShopping` → 2. `airOfferConfirm` → *(optional: `airSeatAvailability`, `airServiceList`)* → 3. `airOrderCreate` | step 3 returns OK | `AirOrderCreated` |

> All rows collapse to the same canonical transition (`start → pending`) and the same
> event (`AirOrderCreated`). Optional requests may extend the sequence, but the success
> condition remains the final `airOrderCreate` returning OK, and an incomplete sequence
> means **no order is created** (no state change).

#### `AirOrderCreateAndIssue` (example)

> Drawn in [§ `AirOrderCreateAndIssue`](#airordercreateandissue).

Technically the **same path** as `AirOrderCreate`. The only difference is the final
request: it includes a **form of payment**, which issues the order immediately and
lands it directly in `Issued` rather than `Pending`.

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airShopping` → 2. `airOfferConfirm` → *(optional: `airSeatAvailability`, `airServiceList`)* → 3. `airOrderCreateAndIssue` (with form of payment) | step 3 returns OK | `AirOrderIssued` |

> Same shopping/offer steps as `AirOrderCreate`; the final request differs by carrying a
> form of payment. Collapses to the canonical transition `start → issued` and the
> event `AirOrderIssued`. An incomplete sequence means no order is created (no state change).

#### `AirOrderIssue` (example)

> Drawn in [§ `AirOrderIssue`](#airorderissue).

Issues an unissued (`Pending`) order, moving it to `Issued`. Two steps, the first
of which is optional:

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | *(optional: 1. `airOrderReprice`)* → 2. `airOrderIssue` | `airOrderIssue` returns OK | `AirOrderIssued` |

> Collapses to the canonical transition `pending → issued` and the event
> `AirOrderIssued`. `airOrderReprice` is optional; an incomplete sequence means the order
> stays `Pending` (no state change).

#### `AirOrderVoid` (example)

> Drawn in [§ `AirOrderVoid`](#airordervoid).

Two required steps:

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airOrderVoidCheck` → 2. `airOrderVoid` | `airOrderVoid` returns OK | `AirOrderVoided` |

> Collapses to the canonical transition `issued → voided` and the event `AirOrderVoided`.
> Both steps required; an incomplete sequence means no state change (order stays `Issued`).

#### `AirOrderRebook` (example)

> Drawn in [§ `AirOrderRebook`](#airorderrebook).

Three required steps (named after its last request, per the naming rule):

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airOrderReshop` → 2. `airOrderReshopConfirm` → 3. `airOrderRebook` | `airOrderRebook` returns OK | `AirOrderRebooked` |

> Collapses to the canonical transition `issued → pending` and the event
> `AirOrderRebooked`. All three steps required; an incomplete sequence means no state change
> (order stays `Issued`).

#### `AirOrderAddServices` (example)

> Drawn in [§ `AirOrderAddServices`](#airorderaddservices).

Servicing operation on an already-issued order. **No state implication** — the order is
`Issued` and remains `Issued`. Two requests:

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airOrderServiceList` → 2. `airOrderAddServices` | `airOrderAddServices` returns OK | `AirOrderServicesAdded` |

> Self-transition on `Issued` (no status change); emits `AirOrderServicesAdded`. An
> incomplete sequence means no services are added (and, as always, no state change).

#### `AirOrderAddSeats` (example)

> Drawn in [§ `AirOrderAddSeats`](#airorderaddseats).

Same shape as `AirOrderAddServices`, for seats. **No state implication** — order is
`Issued` and remains `Issued`. Two requests:

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airOrderSeatList` → 2. `airOrderAddSeats` | `airOrderAddSeats` returns OK | `AirOrderSeatsAdded` |

> Self-transition on `Issued` (no status change); emits `AirOrderSeatsAdded`. An
> incomplete sequence means no seats are added (no state change).

#### `AirOrderRemoveServices` (example)

> Drawn in [§ `AirOrderRemoveServices`](#airorderremoveservices).

Remove counterpart of `AirOrderAddServices`. **No state implication** — stays `Issued`.

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airOrderRemoveServices` (single request) | `airOrderRemoveServices` returns OK | `AirOrderServicesRemoved` |

> Self-transition on `Issued` (no status change); emits `AirOrderServicesRemoved`.

#### `AirOrderRemoveSeats` (example)

> Drawn in [§ `AirOrderRemoveSeats`](#airorderremoveseats).

Remove counterpart of `AirOrderAddSeats`. **No state implication** — stays `Issued`.

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airOrderRemoveSeats` (single request) | `airOrderRemoveSeats` returns OK | `AirOrderSeatsRemoved` |

> Self-transition on `Issued` (no status change); emits `AirOrderSeatsRemoved`.

#### `AirOrderSplit` (example)

> Drawn in [§ `AirOrderSplit`](#airordersplit).

Single-request workflow (the request is the workflow name in camelCase, per the naming
rule). See the
structural note below — the source order stays `Issued` and a **new** `Issued`
order is spawned.

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airOrderSplit` (single request) | `airOrderSplit` returns OK | `AirOrderSplit` |

> Self-transition on `Issued` for the source order, plus creation of a new order
> directly in `Issued`. An incomplete request means no split and no state change.

#### `AirOrderCancel` (example)

> Drawn in [§ `AirOrderCancel`](#airordercancel).

Single-request workflow; valid on a `Pending` order, and on an `Issued` order cancelled
to a voucher, where the request carries the voucher option.

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airOrderCancel` (single request) | `airOrderCancel` returns OK | `AirOrderCancelled` |
| `PROVIDER_TEMPLATE` (to a voucher) | 1. `airOrderCancel` (single request, voucher option) | `airOrderCancel` returns OK | `AirOrderCancelled` (transaction type voucher) |

> Collapses to the canonical transition `pending → cancelled`, or `issued → cancelled`
> for a voucher cancellation. An incomplete request means no state change (order stays
> `Pending` or `Issued`).

#### `AirOrderRebookAndIssue` (example)

> Drawn in [§ `AirOrderRebookAndIssue`](#airorderrebookandissue).

Same path as `AirOrderRebook`, but the final request issues the order — landing it in
`Issued` instead of `Pending`.

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airOrderReshop` → 2. `airOrderReshopConfirm` → 3. `airOrderRebookAndIssue` | `airOrderRebookAndIssue` returns OK | `AirOrderReissued` |

> Collapses to the canonical transition `issued → issued`; emits `AirOrderReissued`.
> Same reshop/offer-confirm steps as `AirOrderRebook`; only the final request differs.

#### `AirOrderRefund` (example)

> Drawn in [§ `AirOrderRefund`](#airorderrefund).

Two required steps (workflow named after its last request, per the naming rule):

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airOrderRefundQuote` → 2. `airOrderRefund` | `airOrderRefund` returns OK | `AirOrderRefunded` |

> Collapses to the canonical transition `issued → refunded` and the event
> `AirOrderRefunded`. Both steps required; an incomplete sequence means no state change
> (order stays `Issued`).

Replace `PROVIDER_TEMPLATE` and the request names with real values as you onboard each
airline. Keep the last two columns invariant across rows — they are dictated by the
canonical contract, not by the provider.

### Layered view (canonical vs API Requester)

This diagram shows the two-layer contract at a glance: one canonical workflow up top,
fanning out into per-provider request sequences in the API Requester below, all
collapsing back into a single transition and a single event.

```mermaid
---
title: Canonical layer vs API Requester (AirOrderRefund example)
---
flowchart TB
    subgraph CANON["CANONICAL LAYER (provider-agnostic, invariant)"]
        direction LR
        S1["Issued"] -->|AirOrderRefund| S2["Refunded"]
        EV(["emits: AirOrderRefunded"])
        S2 -.-> EV
    end

    subgraph REQ["API REQUESTER (provider-specific)"]
        direction TB
        PT["PROVIDER_TEMPLATE<br/>1. airOrderRefundQuote<br/>2. airOrderRefund"]
    end

    S1 -->|"dispatch (per provider)"| REQ
    PT -->|"full success only"| DONE{{"workflow complete?"}}
    DONE -->|"yes: 1 transition + 1 event"| S2
    DONE -->|"no / partial: NO state change"| S1

    note1["Any number of provider requests (normally 1-3)<br/>collapse to exactly ONE transition<br/>and ONE canonical event.<br/>Per naming rule, the LAST request (airOrderRefund)<br/>PascalCased names the workflow (AirOrderRefund)."]
    note1 -.-> DONE
```

## Layer contract

- **Persistence.** Store status as an enum whose values exactly match the 10 state
  names above. Never store display labels. Additionally, persist the **prior state**
  whenever an order enters `Blocked` or `Unknown`, so recovery can restore it.
- **Controller / service.** Perform transitions only via the table above. Guard every
  status write against it; reject unlisted `(from, to)` pairs rather than coercing them.
- **API.** Serialize state, workflow, request, and event names as these exact strings,
  **case included**: workflows PascalCase, requests camelCase. Downstream consumers
  depend on the pair being canonical, and case is load-bearing — `AirOrderCreate` and
  `airOrderCreate` are different things and MUST NOT be normalised into one another.
- **Front end.** Map state names to display labels; never hardcode alternates and never
  invent intermediate/cosmetic statuses. Render derived views (e.g. "actionable",
  "closed") as presentation groupings over the 10 states. Treat `AirOrderChangeNotified`
  as informational, not a status change.
- **Tests.** Cover both entry points, every listed transition (including the voucher
  cancellation, `Issued` → `Cancelled`), terminal-state finality,
  `Blocked`/`Unknown` arriving from a terminal state **and recovering back to it**
  (prior-state restoration, including from non-terminal states), external issuance
  (`AirOrderIssueExternal`: `Pending` → `Issued` by detection), the no-op retrieve
  (no transition, no event), and that `airOrderChangeNotif` leaves status untouched.
  For travel states, cover both worlds: a ticketful order's coupon aggregation
  (some settled → `Started`; all settled in any mix, all-`no_show` included →
  `Completed`; flights departed but coupons open → stays `Issued`), a ticketless order's
  schedule (first departure → `Started`; last segment over → `Completed`), that both
  emit the same events, and that `Started` is never accepted as a final state.

## Changes

Update this file in the **same change** that alters platform behaviour, never after.
Any logic that contradicts this state machine requires a mandatory update here first.
This file is the sole authority; the former skill `agw-v2-order-status-lifecycle` is
retired and must not be reintroduced as a parallel source.
