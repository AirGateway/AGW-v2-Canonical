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

- **States** — PascalCase (`Pending`, `AllFlown`). Stored values MUST match exactly;
  display labels may differ but stored values may not.
- **Coupon statuses** — lowercase `snake_case` (`flown`, `no_show`). Coupons are not
  order states; only the *order*-level names are PascalCase (see the Coupon model).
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
request in each of them.

#### `airOrderRetrieve` against a `Pending` order

```mermaid
---
title: "Detection on Pending — external issuance, expiry and cancellation"
---
flowchart LR
    S(["Pending"]) --> R["airOrderRetrieve"]
    R -- "AirOrderIssuedExternal<br/>issued airline-side, outside the platform" --> A(["Issued"])
    R -- "AirOrderExpired<br/>payment time limit lapsed" --> B(["Expired<br/>terminal"])
    R -- "AirOrderCancelled<br/>cancelled airline-side" --> C(["Cancelled<br/>terminal"])
    R -. "no change: no transition, no event" .-> S
```

`AirOrderIssueExternal` is the PascalCase name of the top transition. It is a *named
detection transition*, never a workflow — nobody calls it; it exists so Rule 8 has an
explicit `(Pending, Issued)` row. Only `Pending` can expire. A hold the airline has already
cancelled becomes `Cancelled`, with the same event an `AirOrderCancel` emits.

#### `airOrderRetrieve` against an `Issued` order — voided or refunded

```mermaid
---
title: "Detection on Issued — voided or refunded airline-side"
---
flowchart LR
    S(["Issued"]) --> R["airOrderRetrieve"]
    R -- "AirOrderVoided<br/>voided airline-side" --> A(["Voided<br/>terminal"])
    R -- "AirOrderRefunded<br/>refunded airline-side" --> B(["Refunded<br/>terminal"])
```

The airline, or someone working in its own system, ended the order without the platform.

#### `airOrderRetrieve` against an `Issued` order — cancelled

```mermaid
---
title: "Detection on Issued — cancelled airline-side"
---
flowchart LR
    S(["Issued"]) --> R["airOrderRetrieve"]
    R -- "AirOrderCancelled<br/>the airline states that it cancelled the order" --> A(["Cancelled<br/>terminal"])
    R -. "not found, empty, timed out or unclear: stays Issued" .-> S
```

Only the airline's own statement is evidence: it reports the order as cancelled, reports
every item on it as cancelled, or answers with an error it uses only for a cancelled
booking. When it states that the tickets were voided or refunded, the order becomes
`Voided` or `Refunded` instead.

#### `airOrderRetrieve` against an `Issued` order — flown states

```mermaid
---
title: "Detection on Issued — coupon-derived flown states"
---
flowchart LR
    S(["Issued"]) --> R["airOrderRetrieve<br/>evaluate the coupon set"]
    R -. "no coupon settled: stays Issued" .-> S
    R -- "AirOrderAllFlown<br/>every coupon flown" --> A(["AllFlown<br/>terminal EXIT"])
    R -- "AirOrderAllNoShow<br/>every coupon no_show" --> B(["AllNoShow<br/>terminal EXIT"])
    R -- "AirOrderSomeFlown<br/>all settled, mixed outcome" --> C(["SomeFlown<br/>terminal EXIT"])
    R -- "AirOrderPartFlown<br/>some settled, one or more still open" --> D(["PartFlown<br/>transitional, never terminal"])
    D --> R2["airOrderRetrieve<br/>re-evaluate as coupons resolve"]
    R2 -- AirOrderAllFlown --> A
    R2 -- AirOrderAllNoShow --> B
    R2 -- AirOrderSomeFlown --> C
```

The three EXIT statuses are valid only when **every** coupon has settled. `PartFlown` is
the shape of "not yet": it is re-evaluated on each `airOrderRetrieve` and always ends on
one of the three.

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

There are exactly **12** canonical statuses. No others are valid.

The three coupon-derived EXIT statuses (`AllFlown`, `SomeFlown`, `AllNoShow`) are
valid **only** when every coupon has reached a dead end (`flown` or `no_show`) — that
coupon-level validation is what makes them terminal.

| State | Kind | Meaning |
|---|---|---|
| `Pending` | Entry / active | Order created but not yet issued. Awaiting ticketing/payment within the time limit. |
| `Issued` | Active | Order issued and held by the airline. The main operational state and central hub. |
| `Cancelled` | Terminal | Order cancelled via `AirOrderCancel`: before issuance, or after it to a voucher (the airline keeps the value as credit). An order cancelled airline-side, held or issued, is surfaced via `airOrderRetrieve`. |
| `Expired` | Terminal | Payment time limit lapsed while `Pending`. Time-driven, airline-side; surfaced via `airOrderRetrieve`. |
| `Voided` | Terminal | Issued order voided via `AirOrderVoid`, or airline-side and surfaced via `airOrderRetrieve`. |
| `Refunded` | Terminal | Issued order refunded via `AirOrderRefund`, or airline-side and surfaced via `airOrderRetrieve`. |
| `AllFlown` | Terminal (EXIT) | Every coupon resolved to `flown`. Derived, terminal. |
| `SomeFlown` | Terminal (EXIT) | Every coupon settled, with a **mixed** outcome (some `flown`, some `no_show`). Derived, terminal. |
| `AllNoShow` | Terminal (EXIT) | Every coupon resolved to `no_show`. Derived, terminal. |
| `PartFlown` | Transitional (never terminal) | **Some** coupons are on a dead-end status, at least one is still open. Temporary by definition; re-evaluated on every `airOrderRetrieve` and eventually advances to `AllFlown`, `SomeFlown`, or `AllNoShow`. |
| `Blocked` | Exceptional (non-terminal) | Airline reports the order as blocked. Reachable from **any** state via `airOrderRetrieve`. May stem from a temporary error, so a later `airOrderRetrieve` may return the order to the state it held before. |
| `Unknown` | Exceptional (non-terminal) | Airline response does not map to a known state. Reachable from **any** state via `airOrderRetrieve`. May stem from a temporary error, so a later `airOrderRetrieve` may return the order to the state it held before. |

## Workflows → Transitions → Events

The authoritative contract. Each row binds a **trigger** to a **transition** and the
**event** it emits. The **Direction** column distinguishes the three kinds of trigger:
*outbound* (workflows we invoke against the airline), *detection* (airline-side
outcomes surfaced via `airOrderRetrieve` — **every** detection transition is discovered by an `airOrderRetrieve`, not only `Blocked`/`Unknown`), and *inbound* (callbacks the airline pushes to us).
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
| [`airOrderRetrieve`](#airorderretrieve-against-a-pending-order) (hold cancelled airline-side) | detection | `Pending` → `Cancelled` | `AirOrderCancelled` |
| [`airOrderRetrieve`](#airorderretrieve-against-an-issued-order--voided-or-refunded) (order voided airline-side) | detection | `Issued` → `Voided` | `AirOrderVoided` |
| [`airOrderRetrieve`](#airorderretrieve-against-an-issued-order--voided-or-refunded) (order refunded airline-side) | detection | `Issued` → `Refunded` | `AirOrderRefunded` |
| [`airOrderRetrieve`](#airorderretrieve-against-an-issued-order--cancelled) (order cancelled airline-side) | detection | `Issued` → `Cancelled` | `AirOrderCancelled` |
| [`airOrderRetrieve`](#airorderretrieve-against-an-issued-order--flown-states) (all coupons flown) | detection | `Issued` → `AllFlown` | `AirOrderAllFlown` |
| [`airOrderRetrieve`](#airorderretrieve-against-an-issued-order--flown-states) (some coupons settled, some still open) | detection | `Issued` → `PartFlown` | `AirOrderPartFlown` |
| [`airOrderRetrieve`](#airorderretrieve-against-an-issued-order--flown-states) (all coupons settled, mixed outcome) | detection | `Issued` → `SomeFlown` | `AirOrderSomeFlown` |
| [`airOrderRetrieve`](#airorderretrieve-against-an-issued-order--flown-states) (all coupons no_show, itinerary elapsed) | detection | `Issued` → `AllNoShow` | `AirOrderAllNoShow` |
| [`airOrderRetrieve`](#airorderretrieve-against-an-issued-order--flown-states) (remaining coupons flown) | detection | `PartFlown` → `AllFlown` | `AirOrderAllFlown` |
| [`airOrderRetrieve`](#airorderretrieve-against-an-issued-order--flown-states) (all coupons settled, mixed outcome) | detection | `PartFlown` → `SomeFlown` | `AirOrderSomeFlown` |
| [`airOrderRetrieve`](#airorderretrieve-against-an-issued-order--flown-states) (remaining coupons no_show) | detection | `PartFlown` → `AllNoShow` | `AirOrderAllNoShow` |
| [`airOrderRetrieve`](#airorderretrieve-reporting-blocked-or-unknown) (airline reports blocked) | detection | *any* → `Blocked` | `AirOrderBlocked` |
| [`airOrderRetrieve`](#airorderretrieve-reporting-blocked-or-unknown) (response unmappable) | detection | *any* → `Unknown` | `AirOrderUnknown` |
| [`airOrderRetrieve`](#airorderretrieve-reporting-blocked-or-unknown) (block cleared / temporary error resolved) | detection | `Blocked` → *prior state* | `AirOrderUnblocked` |
| [`airOrderRetrieve`](#airorderretrieve-reporting-blocked-or-unknown) (state mappable again / temporary error resolved) | detection | `Unknown` → *prior state* | `AirOrderRecovered` |
| `airOrderRetrieve` (airline changed the itinerary, or the seats and services) | detection | *any non-terminal — no status change* | `AirOrderChangedExternally` |
| `airOrderRetrieve` (no change detected) | detection | *none — state unchanged* | *none* |
| [`AirOrderAddServices`](#airorderaddservices) | outbound | `Pending` / `Issued` → same state (servicing, no status change) | `AirOrderServicesAdded` |
| [`AirOrderAddSeats`](#airorderaddseats) | outbound | `Pending` / `Issued` → same state (servicing, no status change) | `AirOrderSeatsAdded` |
| [`AirOrderRemoveServices`](#airorderremoveservices) | outbound | `Issued` → `Issued` (servicing, no status change) | `AirOrderServicesRemoved` |
| [`AirOrderRemoveSeats`](#airorderremoveseats) | outbound | `Issued` → `Issued` (servicing, no status change) | `AirOrderSeatsRemoved` |
| [`AirOrderAcceptDisruption`](#airorderacceptdisruption--answering-a-notification) | outbound | `Pending` / `Issued` / `PartFlown` → same state (no status change) | `AirOrderDisruptionAccepted` |
| [`AirOrderIssue`](#airorderissue--paying-pending-items) (pay pending items) | outbound | `Issued` → `Issued` (no status change) | `AirOrderPendingItemsPaid` |
| [`airOrderChangeNotif`](#airorderchangenotif) | inbound (airline callback) | *none — no status change* | `AirOrderChangeNotified` (carries `TYPE`) |

Any `(from, to)` pair not in this table is **invalid** and must be rejected.

Notes on the detection rows:

- **`AirOrderIssueExternal`** is a *named detection transition*, not an outbound
  workflow: the airline issued the order outside the platform and the fact is
  surfaced by an `airOrderRetrieve`. It exists so that Rule 8 (airline state
  overrides local state) has an explicit `(Pending, Issued)` row.
- **Cancelled, voided and refunded airline-side** share their transition and their event
  with `AirOrderCancel`, `AirOrderVoid` and `AirOrderRefund`. The event's actor tells
  them apart: a detected one is the platform's own (the system), never the agent who ran
  the retrieve. A detected cancellation also carries the reason `CancelledByAirline` and
  the airline's own message, when it sent one.
- **`Blocked` → *prior state*** and **`Unknown` → *prior state*** restore the exact
  state the order held immediately before entering `Blocked`/`Unknown` (which may be
  a terminal state). The prior state MUST be preserved when entering either status.
- **`AirOrderChangedExternally`** is the one detection row that drives **no
  transition at all**. The airline changed the *itinerary* — retimed, renumbered or
  cancelled a flight — or the *seats and services* the order holds, without changing the
  order's status, so none of the rows above fire and this event is the entire record that
  it happened. It is emitted whenever the retrieve's itinerary or items differ from the
  stored ones, independently of the status rows,
  and only from a non-terminal state: a settled order's itinerary is history, not news.
  The event carries the before/after diff of the affected segments, and each item that was
  added, left the order or changed its [item status](#order-item-statuses), with its
  passenger, its flight, its last status and the airline's reason when it gave one.
- **A no-change `airOrderRetrieve` is a no-op.** When the retrieve confirms the
  current state, the itinerary *and* the items, no transition occurs and no event is emitted. The
  table row exists to make this explicit; it is the common case.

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

## `airOrderRetrieve` on an ended order

An order in a terminal state is not retrieved from the airline. Its lifecycle is over
(Rule 2), so there is nothing left to detect, and whatever the airline says about it
now cannot move it. `airOrderRetrieve` serves the stored order instead, whichever mode
was asked for: no provider request, no write, no event, no log entry.

A client that asked for the airline explicitly (`Ag-OrderRetrieve-Mode: airline`) is
told so: the stored order comes back with a warning saying it was not retrieved from
the airline. A client that sent no mode gets the stored order without comment, the
same as a `cached` retrieve.

`PartFlown`, `Blocked` and `Unknown` are not terminal and are still retrieved. That is
what lets a `Blocked` or `Unknown` order return to the state it held before, terminal
or not.

## `airOrderRetrieve` when the order's airline cannot be used

An order whose airline this API may not use is not retrieved from the airline either.
That covers a provider switched off for AGW API v2 (its `apis.v2` provider flag), a
provider deactivated platform-wide, and a connection the consumer no longer holds. A
consumer connection that is only inactive or switched off by the agency is not one of
these: it stops new sales of that airline to the consumer, but its existing orders are
retrieved from the airline and serviced as usual. `airOrderRetrieve` serves the stored
order as a `cached` retrieve does: no provider request, no write, no event, no log
entry, and no allowed actions on the response.

Unless the client asked for `cached`, the response carries a warning saying the order
was not retrieved from the airline and why. The order itself is untouched, but no
detection transition (Rule 8) can happen for it through this API until its airline is
usable again. Every outbound workflow on it is refused (422 `AGW_airline_disabled`, or
401 `AGW_providers_missing` when the consumer holds no connection to the provider), so
it moves no status either.

## `AirOrderAcceptDisruption` — answering a notification

`AirOrderAcceptDisruption` is the agency's answer to an airline-initiated change
reported by `airOrderChangeNotif`: it accepts the change. It is the only outbound
workflow that answers a notification, and like the notification itself it moves **no**
status — the order stays in the state it held. What it records is the acceptance: the
notifications it covers are marked as responded to, and it emits
`AirOrderDisruptionAccepted`. Whatever the change did to the order's status was already
discovered by `airOrderRetrieve`, never by accepting it.

It runs from `Pending`, `Issued` and `PartFlown` only. A terminal order has nothing left
to accept, and `Blocked` / `Unknown` are no state to answer the airline from.

It covers only the notifications that ask for the change to be accepted (`AcceptChange`
in their follow-up actions). An informational notification asks nothing, and a provider
whose `accept_change` follow-up is off does not offer accepting at all.

It is the one workflow that may map to **zero** provider requests. Some airlines take no
acceptance message at all (TK has no `AcceptChange` node); for those the acceptance is
recorded platform-side only. Where the airline does take one, the binding rule applies
unchanged: the acceptance is recorded only when the airline confirms it.

## `AirOrderIssue` — paying pending items

`AirOrderIssue` is the one workflow that pays for something already booked. On a
`Pending` order it is the issue row above: the order moves to `Issued` and emits
`AirOrderIssued`. That holds for a hold a deferred `AirOrderRebook` left as well; the
rebook it settles is what the order's stored list says it owes.

On an `Issued` order it pays what the order holds unpaid — seats or services added with
deferred payment, a rebook still to be settled — and moves **no** status: the order
stays `Issued` and the workflow emits `AirOrderPendingItemsPaid`. It is not a second
issuance, so it never emits `AirOrderIssued`.

The client never names what is paid. The items are the ones stored against the order
(its pending list, `pendingItems` in the API), all of them, and the payment must be
exactly what `AirOfferPaymentInfo` quotes for them. An issued order with nothing
pending has nothing to pay and is refused, as is every other status: a terminal order
is over, and `Blocked` / `Unknown` are no state to pay the airline from. Commit on
success applies as everywhere: the items are recorded as paid only when the airline
confirms the payment.

What is owed is paid first. While a ticketed order (an issued or part-flown one, or the
hold a deferred rebook left) still lists pending items, it is not rebooked
(`AirOrderRebook`, `AirOrderRebookAndIssue`) or split. While one of them is a rebook,
no seats or services are added to it either. These workflows are refused
(`AGW_order_has_pending_items`) and `allowedRequests` answers `false` for them and for
their read-only steps: reshop, seat map and service list. A hold that was never
ticketed is not held back: what it lists is paid with the order at issue. For the same
reason it shows no `pendingItems`: the seats and services added to it stay in the
order's `seats` and `services`, without `paymentStatus: pending`, and are listed as
pending only if the issue leaves them unpaid.

## Order item statuses

Every seat and service held on an order carries exactly one of **four** statuses, in the
field `itemStatus` (`item_status` in Hub). They say where that one item stands. An item
status never moves the order's status, and no workflow or event exists for it alone.

| Item status | Meaning |
|---|---|
| `Pending` | Requested; the airline has not accepted it yet. |
| `ReadyToBePaid` | Accepted and priced by the airline; payment is owed. |
| `Paid` | Charged and paid. End state. |
| `Confirmed` | Included in the fare or bundle; nothing to pay. End state. |

A charged item never becomes `Confirmed`, and an included one never becomes
`ReadyToBePaid` or `Paid`. An item sold separately that the airline states no price for is
charged: its amount is unknown, not zero.

| From | To | Set by |
|---|---|---|
| (new) | `Pending` / `ReadyToBePaid` | `AirOrderCreate`, `AirOrderAddSeats`, `AirOrderAddServices` (charged items) |
| (new) | `Paid` | `AirOrderCreateAndIssue`, `AirOrderAddAndIssueSeats`, `AirOrderAddAndIssueServices` |
| (new) | `Confirmed` | any create or add workflow, for an item the fare or bundle includes |
| `Pending` | `ReadyToBePaid` / `Confirmed` | `airOrderRetrieve` (the airline accepted it) |
| `Pending` | `Paid` | `airOrderRetrieve` (accepted and paid since the order was last read: both steps in one answer) |
| `ReadyToBePaid` | `Paid` | `AirOrderIssue`, on a hold or paying pending items; `airOrderRetrieve` (paid outside the platform) |
| `ReadyToBePaid` | `Pending` | `airOrderRetrieve` (the airline withdrew its acceptance) |
| any | (off the order) | `AirOrderRemoveSeats`, `AirOrderRemoveServices`, `AirOrderRebook`, `AirOrderRebookAndIssue`, `airOrderRetrieve` (cancelled, refused or no longer held) |

Any other pair is invalid and must be rejected.

- **A removed item has no status: it leaves the order**, also when the airline still lists
  it as cancelled or refused. Its EMD stays among the order's documents. The order's
  history is the only place that names it.
- **An ended order keeps its items as last held.** When an order becomes `Cancelled`,
  `Expired`, `Voided` or `Refunded`, its seats and services stay on it with their last item
  status; the order's own status says they are no longer valid.
- **On an `Issued` order every `ReadyToBePaid` item is in `pendingItems`.** The reverse does
  not hold: an unpaid item the airline has not accepted yet may be listed there as `Pending`.
- **The airline's codes are mapped in the API Requester**, per vendor or provider. A code
  without a mapping leaves the stored item status as it is and is written to the order's
  logs.

## `AirOrderSplit` — structural operation

> Drawn in [§ `AirOrderSplit`](#airordersplit).

`AirOrderSplit` divides one order's passengers into two: the original order **stays
`Issued`**, and a **new order** (new PNR, new ID) is created directly in
`Issued`. It is modelled as a self-transition on `Issued` because it does not
change the source order's status; the side effect is the creation of a second
`Issued` order. Pure state-diagram syntax cannot express the spawned order — the
`AirOrderSplit` diagram draws it as a dashed side-effect edge — hence this note is
normative.

## Coupon model (scope: flown-state derivation only)

> **Scope.** Coupons appear in this document for **one purpose only**: to derive the
> four flown-related order states (`AllFlown`, `SomeFlown`, `AllNoShow`,
> `PartFlown`). They are **not** part of any workflow, event, or transition elsewhere,
> and no other layer logic should key off coupons.
>
> **Naming note.** The coupon-level status keeps the name `no_show`; only the
> *order*-level state is called `AllNoShow` (all coupons `no_show`).

A booking has **multiple coupons** — conceptually one per passenger per segment. Each
coupon resolves independently to a final value:

| Coupon status | Meaning |
|---|---|
| `flown` | The passenger flew that segment. |
| `no_show` | The passenger did not fly that segment. |

(A coupon may also be *open* — not yet resolved to either final value.)

### Aggregation rule (order flown-state)

The order's flown state is a pure function of its coupon set, evaluated on each
`airOrderRetrieve` — drawn in
[§ `airOrderRetrieve` against an `Issued` order](#airorderretrieve-against-an-issued-order--flown-states):

| Coupon set | Order state | Terminal? |
|---|---|---|
| Every coupon `flown` | `AllFlown` | Yes — EXIT status |
| Every coupon `no_show` | `AllNoShow` | Yes — EXIT status |
| Every coupon settled (`flown`/`no_show`), **mixed** outcome | `SomeFlown` | Yes — EXIT status |
| **Some** coupons settled, at least one still **open** | `PartFlown` | No — transitional; re-evaluate on next `airOrderRetrieve` |
| No coupon settled yet | stays `Issued` | — (no flown-state derivation applies) |

**The only legitimate dead end is when all coupons are in a final state** — that is
what validates the three EXIT statuses (`AllFlown`, `SomeFlown`, `AllNoShow`).
`PartFlown` is **never** terminal: it exists precisely because at least one coupon is
still open, and it advances to one of the three EXIT statuses as the remaining coupons
resolve.

## Rules

1. **Two entry points only.** An order begins at `Pending` (`AirOrderCreate`) or
   `Issued` (`AirOrderCreateAndIssue`). Nothing else creates an order.
2. **Terminal states are final.** `Cancelled`, `Expired`, `Voided`, `Refunded`,
   `AllFlown`, `SomeFlown`, `AllNoShow` end the lifecycle unconditionally.
   `PartFlown` is **never** terminal (see Rule 5 and the Coupon model). No workflow
   runs against a terminal order, and it is not retrieved from the airline again
   (see [*`airOrderRetrieve` on an ended order*](#airorderretrieve-on-an-ended-order)).
   The machine still lets `Blocked` or `Unknown` follow a terminal state, and from
   there the only way forward is back to that same terminal state (Rule 3), but no
   request triggers that edge any more.
3. **`Blocked` and `Unknown` are universal and non-terminal.** Reachable from every
   state via `airOrderRetrieve` — in the machine, terminal ones included, though an
   ended order is no longer retrieved from the airline (Rule 2). Both can stem from a
   **temporary error**, so neither is terminal: a later `airOrderRetrieve` may return
   the order to the exact state it held before entering them (emitting
   `AirOrderUnblocked` / `AirOrderRecovered`). The prior state MUST therefore be
   preserved on entry. [The detection diagram](#airorderretrieve-reporting-blocked-or-unknown) draws these edges from a
   single *any status* node; the transition table is normative.
4. **`Expired` is time-driven, discovered by `airOrderRetrieve`.** It results from the
   payment time limit lapsing airline-side, not from a client operation; the lapse is
   *surfaced* to us via `airOrderRetrieve`. Only `Pending` can expire.
5. **Flown states are coupon-derived.** `AllFlown`, `SomeFlown`, `AllNoShow`, and
   `PartFlown` are post-travel outcomes of an `Issued` order, detected via
   `airOrderRetrieve` — never triggered by an agent workflow. They are **aggregations
   over the order's coupons** (see the Coupon model): `AllFlown` = all coupons
   `flown`; `AllNoShow` = all coupons `no_show`; `SomeFlown` = all coupons settled
   with a mixed outcome; `PartFlown` = some coupons settled, at least one still open.
   The first three are EXIT statuses, valid **only when every coupon is in a final
   state** (`flown` or `no_show`); `PartFlown` is transitional and advances to one of
   them as the remaining coupons resolve.
6. **Rebook returns to `Pending`.** `AirOrderRebook` moves an `Issued` order back to
   `Pending`; `AirOrderRebookAndIssue` keeps it `Issued` and emits `AirOrderReissued`.
7. **`airOrderChangeNotif` never transitions state.** It is inbound, informational,
   and associated to the order; it only emits `AirOrderChangeNotified` with a `TYPE`.
8. **`airOrderRetrieve` is the mechanism for *every* detection transition** — on an
   order that has not ended (see [*`airOrderRetrieve` on an ended order*](#airorderretrieve-on-an-ended-order)). All
   airline-sourced outcomes — external issuance (`AirOrderIssueExternal`), `Expired`,
   a cancellation, void or refund made airline-side,
   `AllFlown`, `SomeFlown`, `AllNoShow`, `PartFlown`, `Blocked`, `Unknown`, and
   `Blocked`/`Unknown` recovery — are discovered by an `airOrderRetrieve`, never by
   invoking a workflow — which is why the detection drawings
   ([`Pending`](#airorderretrieve-against-a-pending-order), [voided or refunded](#airorderretrieve-against-an-issued-order--voided-or-refunded), [cancelled](#airorderretrieve-against-an-issued-order--cancelled), [flown states](#airorderretrieve-against-an-issued-order--flown-states),
   [`Blocked`/`Unknown`](#airorderretrieve-reporting-blocked-or-unknown)) all name it as their request.
   Airline state reported by `airOrderRetrieve` overrides local
   state when it maps to a known state; every such override corresponds to a detection
   row in the table.
9. **A no-change `airOrderRetrieve` is a no-op — but "no change" means no *status*
   change.** When the retrieve confirms the order's current state, it drives no
   transition. It still emits `AirOrderChangedExternally` if the airline changed the
   **itinerary**, or the seats and services it holds, while leaving the status alone,
   which is what a retiming, a renumbering or a refused seat looks like: the order stays `Issued` and no detection row above fires,
   so that event is the only record the change happened. It transitions nothing, like
   the servicing rows and `AirOrderChangeNotified`. A retrieve that confirms both the
   status, the itinerary and the items emits nothing at all, and is the common case.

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
| `airOrderRetrieve` | Detection request | camelCase | `AirOrderExpired`, `AirOrderIssuedExternal`, `AirOrderCancelled`, `AirOrderVoided`, `AirOrderRefunded`, `AirOrderAllFlown`, `AirOrderPartFlown`, `AirOrderSomeFlown`, `AirOrderAllNoShow`, `AirOrderBlocked`, `AirOrderUnknown`, `AirOrderUnblocked`, `AirOrderRecovered` |
| [`airOrderChangeNotif`](#airorderchangenotif) | Inbound callback | camelCase | `AirOrderChangeNotified` |
| [`AirOrderIssueExternal`](#airorderretrieve-against-a-pending-order) | Named detection transition (canonical, never called) | PascalCase | `AirOrderIssuedExternal` |

Each is drawn in [§ Detection — not workflows](#detection--not-workflows) and
[§ Inbound](#inbound): [against a `Pending` order](#airorderretrieve-against-a-pending-order),
[voided or refunded](#airorderretrieve-against-an-issued-order--voided-or-refunded), [cancelled](#airorderretrieve-against-an-issued-order--cancelled),
[the flown states against an `Issued` order](#airorderretrieve-against-an-issued-order--flown-states),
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
>
> Not every airline takes a hold. `AirOrderCreate` is refused, before anything is sent to
> the airline, for a provider with `pre_order.force_payment_booking` on and for every
> Kyte airline whatever its flags (403 `AGW_booking_on_hold_not_allowed`). These airlines
> enter only through `AirOrderCreateAndIssue`; a Kyte airline is booked at
> `AirOfferPaymentInfo` first (see below). Kyte orders already held stay payable
> (`AirOrderIssue`) and cancellable (`AirOrderCancel`).

#### `AirOrderCreateAndIssue` (example)

> Drawn in [§ `AirOrderCreateAndIssue`](#airordercreateandissue).

Technically the **same path** as `AirOrderCreate`. The only difference is the final
request: it includes a **form of payment**, which issues the order immediately and
lands it directly in `Issued` rather than `Pending`.

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airShopping` → 2. `airOfferConfirm` → *(optional: `airSeatAvailability`, `airServiceList`)* → 3. `airOrderCreateAndIssue` (with form of payment) | step 3 returns OK | `AirOrderIssued` |
| Kyte (`FR`, `U2`, `W6`, `HV`, `LS`, `V7`) | at `AirOfferPaymentInfo`: 1. `orderCreate` (book the passengers, or reuse the offer's booking) → 2. `orderAddSeats` → 3. `orderAddServices` → 4. `orderRetrieve` → *(card sent: 5. card fees)*; then at `AirOrderCreateAndIssue`: 6. `orderIssue` (pay that booking) → 7. `orderRetrieve` | step 6 returns OK | `AirOrderIssued` |

> Same shopping/offer steps as `AirOrderCreate`; the final request differs by carrying a
> form of payment. Collapses to the canonical transition `start → issued` and the
> event `AirOrderIssued`. An incomplete sequence means no order is created (no state change).
>
> Kyte books in the offer stage: the booking made at `AirOfferPaymentInfo` is an airline
> hold on the offer, **not an AGW order**, so it is no state and emits no event. The order
> begins only when `AirOrderCreateAndIssue` pays it. A refused seat or service, or a
> refused payment, creates no order; the booking stays on the offer for the next quote,
> and an unused one expires at the airline (it is never cancelled).

#### `AirOrderIssue` (example)

> Drawn in [§ `AirOrderIssue`](#airorderissue).

Issues an unissued (`Pending`) order, moving it to `Issued`. Two steps, the first
of which is optional:

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | *(optional: 1. `airOrderReprice`)* → 2. `airOrderIssue` | `airOrderIssue` returns OK | `AirOrderIssued` |
| `FLX` (17.2), `LH` / `LHG` | *(when a stored seat/service is `HN`: 1. `airOrderRetrieve`, repeated until no seat/service is `HN`)* → 2. `IATA_OrderChangeRQ` (17.2, order + payment) | returns tickets | `AirOrderIssued` |

> Collapses to the canonical transition `pending → issued` and the event
> `AirOrderIssued`. `airOrderReprice` is optional; an incomplete sequence means the order
> stays `Pending` (no state change).
> A hold booked with seats or services on FLX holds them `HN` for a few seconds after the
> create, and an issue sent before FLX confirms them is not refused: it tickets the
> flights and issues no EMD for them. So the issue waits as paying pending items does, and
> an item still `HN` when the wait gives up means no issue and no state change
> (`AGW_pending_item_not_confirmed`). Whatever an issue leaves unpaid stays on the issued
> order as its pending items.

Paying an issued order's pending items is the same workflow on another provider request:

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airOrderIssue` (pay pending items: order + form of payment, no items named) | `airOrderIssue` returns OK | `AirOrderPendingItemsPaid` |
| `LHG` (FLX 24.1) | *(when a stored seat/service is `HN`: 1. `airOrderRetrieve`, repeated until no seat/service is `HN`)* → 2. `IATA_OrderChangeRQ` (order + `PaymentFunctions`, amount left to the airline) | returns an `IATA_OrderViewRS` | `AirOrderPendingItemsPaid` |
| `FLX` (17.2) | *(when a stored seat/service is `HN`: 1. `airOrderRetrieve`, repeated until no seat/service is `HN`)* → 2. `IATA_OrderChangeRQ` (`Payment>OrderItemID` = the pending items, amount 0.00) | `IATA_OrderChangeRQ` returns OK | `AirOrderPendingItemsPaid` |

> Self-transition on `Issued`; an incomplete request pays nothing (no state change, no
> event). Only providers with `order.ticketed.method_pay_pending_items` on are asked.
> FLX confirms an ancillary added unpaid a few seconds later (`HN` → `HD` on 17.2,
> `HN` → `HK` on LH's 24.1) and refuses to be paid for it before then. An item still
> `HN` when the wait gives up means no payment and no state change; the item stays on
> the order, unpaid (`AGW_pending_item_not_confirmed`).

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

Servicing operation on a held or issued order. **No state implication** — the order stays
`Pending` or `Issued`. On a held order the services are added unpaid and paid with the order
at issue (`AirOrderAddAndIssueServices` is refused there). Two requests:

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airOrderServiceList` → 2. `airOrderAddServices` | `airOrderAddServices` returns OK | `AirOrderServicesAdded` |

> Self-transition on `Pending` or `Issued` (no status change); emits `AirOrderServicesAdded`. An
> incomplete sequence means no services are added (and, as always, no state change).

#### `AirOrderAddSeats` (example)

> Drawn in [§ `AirOrderAddSeats`](#airorderaddseats).

Same shape as `AirOrderAddServices`, for seats. **No state implication** — the order stays
`Pending` or `Issued`; on a held order the seats are paid with the order at issue. Two requests:

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airOrderSeatList` → 2. `airOrderAddSeats` | `airOrderAddSeats` returns OK | `AirOrderSeatsAdded` |

> Self-transition on `Pending` or `Issued` (no status change); emits `AirOrderSeatsAdded`. An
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

#### `AirOrderAcceptDisruption` (example)

One request, or none (see [`AirOrderAcceptDisruption` — answering a notification](#airorderacceptdisruption--answering-a-notification)).
**No state implication** — the order stays where it was.

| Provider | Request sequence | Success condition | Emits |
|---|---|---|---|
| `PROVIDER_TEMPLATE` | 1. `airOrderAcceptDisruption` (single request) | `airOrderAcceptDisruption` returns OK | `AirOrderDisruptionAccepted` |
| `TK` | *(none — no acceptance message exists)* | recorded platform-side | `AirOrderDisruptionAccepted` |

> Self-transition on the current state; emits `AirOrderDisruptionAccepted`. An
> incomplete request means nothing is accepted (no state change, no event). The
> `PROVIDER_TEMPLATE` row is ported for no airline yet.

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

- **Persistence.** Store status as an enum whose values exactly match the 12 state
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
  "closed") as presentation groupings over the 12 states. Treat `AirOrderChangeNotified`
  as informational, not a status change.
- **Tests.** Cover both entry points, every listed transition (including the voucher
  cancellation, `Issued` → `Cancelled`), terminal-state finality,
  `Blocked`/`Unknown` arriving from a terminal state **and recovering back to it**
  (prior-state restoration, including from non-terminal states), external issuance
  (`AirOrderIssueExternal`: `Pending` → `Issued` by detection), a cancellation, void or
  refund made airline-side (on an `Issued` order, a cancellation only when the airline
  states it), the no-op retrieve
  (no transition, no event), and that `airOrderChangeNotif` leaves status untouched.
  For flown states, cover the coupon aggregation rule explicitly: `AllFlown` (all
  coupons flown), `AllNoShow` (all no_show), `SomeFlown` (all settled, mixed
  outcome), and transitional `PartFlown` (some settled, some open) advancing on
  re-`airOrderRetrieve` to each of the three EXIT statuses — plus that `PartFlown`
  is never accepted as a final state.

## Changes

Update this file in the **same change** that alters platform behaviour, never after.
Any logic that contradicts this state machine requires a mandatory update here first.
This file is the sole authority; the former skill `agw-v2-order-status-lifecycle` is
retired and must not be reintroduced as a parallel source.
