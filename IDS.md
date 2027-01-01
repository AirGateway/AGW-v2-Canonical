# Identifiers — the AGW ID policy

> **Normative for all new code.** Every identifier the API returns is either
> platform-issued, derived from a provider reference, or a real-world identifier
> passed through deliberately. Provider-internal handles are **never** exposed raw.
> If code contradicts this file, the code is wrong — except where *Known
> non-conformance* records a deliberate, tracked exception.

## The rule

**Mint handles. Pass through real-world identifiers.**

A **handle** is an identifier whose only purpose is to be echoed back to us: an
offer id, an offer item id, a segment or bound reference, a passenger reference, a
seat or service id, a list key, a shopping response id. It means nothing outside the
provider's own session. Exposing one raw leaks provider internals, couples every
client to a per-provider format, and — worse — makes the client the carrier of state
we then act on.

A **real-world identifier** has meaning outside our platform and the agent or
traveller needs it verbatim: the airline record locator (PNR), ticket and EMD
numbers, airline and airport codes, currency codes, fare basis codes, RFIC/subcodes.
These are data, not handles. Never mint them.

**A ticket number has one written form.** It is still the airline's number, but airlines
write it in several ways (`712-0000219487`, `030 2400030377`, with a check digit at the
end). The platform stores and returns the standard BSP form: 13 digits, the 3-digit
airline code followed by the 10-digit document number, with no separator. A 14th digit is
dropped only when it is the number's check digit. A value that cannot be brought to that
form is kept as the airline sent it, never cut or invented.

**A ticket's type is one of a closed list**, whatever code the airline uses:

| `typeCode` | `typeCodeDefinition` |
|---|---|
| `T` | Ticket |
| `J` | EMD-A (Associated) |
| `Y` | EMD-S (Standalone) |
| `C` | Conjunction |
| `PT` | Pseudo ticket |
| `PE` | Pseudo EMD-A (Associated) |
| `OTHER` | Other |

`PT` and `PE` are the documents the platform numbers itself for a ticketless airline, and
are used if and only if `fakeTicket` is true. They follow the same 13-digit form, so
nothing may tell a pseudo ticket from an airline's by the shape of its number. The type
exactly as the airline sent it is kept for admins and never returned by the API.

## Three kinds of id

| Kind | How it is produced | Examples |
|---|---|---|
| **Issued** | We generate it; it is the row's primary identity and is stable forever | order `AgwId` (`AGW` prefix, generated hub-side by `CreateOrder`); a document's own `file-` id, written by the pipeline that attached it; an airline notification's `notificationID`, the id of the row the OrderChangeNotif callback stored; a remark template's `rmk-` id, its own `public.remarks` key with the prefix in front (`AGWRemarkID`); a proposal's `PRP-` id, a proposal option's `OPT-` id and a proposal history entry's `PRH-` id, each the prefix plus a random uppercase suffix, generated hub-side |
| **Derived** | `prefix + UUIDv5(namespaceFor(prefix), seed)` — deterministic, recomputable, needs no storage of its own | `offer-`, `bound-`, `seg-`, `pax-`, `seat-`, `service-`, `ssr-`, `oseat-`, `oservice-`, `file-` (`adapters/agwid.go`) |
| **Passed through** | Returned verbatim; a ticket number in its one written form (above) | PNR / booking reference, ticket and EMD numbers, coupons, airline & airport codes |

When a provider handle has genuine diagnostic value to the client, expose it under an
explicitly external name **alongside** the AGW id — never as the primary id. The
precedent is already in the order response: `orderID` is the AGW id and
`externalOrderID` is the provider's own order id
(`adapters/huborderretrieve.go:41-42`). Follow that shape.

## The lifecycle

Five stages, one direction. Any new entity that needs an id follows this exactly.

1. **Requester returns provider values** — discrete typed fields, never an encoded
   blob. The requester never learns that AGW ids exist.
2. **API persists the provider values** — in the store, keyed so they can be found
   again. The store is the mapping table.
3. **API mints the AGW id in the response adapter** — the *only* place a
   client-facing id is produced. Use the `idMappingsCollector`
   (`adapters/apioffer.go`) so a provider ref yields the same AGW id everywhere a
   response mentions it.
4. **API resolves inbound** — `AGWIDResolver` (`adapters/agwidresolver.go`) turns
   AGW ids back into provider refs before validation and dispatch. Unknown ids pass
   through unchanged, which is what keeps a prefix rollout backward compatible.
5. **Requester receives provider values** — exactly what it returned in stage 1.

Two mapping sources, both already in use — prefer the second:

- **Stored pairs**: `domain.Order.IdMappings` holds AGW↔provider pairs for bounds,
  segments and passengers (`adapters/orderidmappings.go`). Survives a namespace or
  prefix change, at the cost of a payload to keep in sync.
- **Recompute**: hash the persisted provider values on read to rebuild the map
  (`NewOrderAGWIDResolver`, `AGWIDResolver.AddSegmentRef`). No storage, nothing to
  keep in sync, one deterministic function. Correct default. Only reach for stored
  pairs when the entity outlives a plausible namespace change — orders live for
  months, a shopping session does not.

### Layer rules

- Minting happens **only** in `adapters/`, in a response converter.
- Resolution happens **only** in `adapters/`, called from `service/` before
  validation and dispatch.
- `store/` holds provider values. Never persist a minted id as the authority for
  anything; it is always recomputable. The one exception is a passenger the
  airline renumbered at booking (see *A passenger keeps the id it was booked
  with*): nothing on the order can recompute that id.
- Because a minted id is meaningless without its mapping source, **every dispatch
  path must load it** — and the request converter is where that happens, not the
  call site. `RequestSeatsToRv2`, `RequestServicesToRv2` and
  `RequestSpecialServicesToRv2` each take an `*AGWIDResolver`, register their own
  id space from the `stored` argument they already hold, and resolve as their
  first act. A dispatch path therefore cannot leak an AGW id by forgetting a
  step: the resolver is a required parameter, so forgetting is a compile error.
- A service still resolves the request **before validation**, because validation
  compares against the stored provider values. That pass and the converter's are
  the same idempotent operation — a provider ref resolves to itself — so the two
  never disagree. Keep the order `resolve → validate → dispatch`; validating an
  unresolved request compares an AGW id against a provider value and rejects a
  legitimate request (or, where a guard fails open, waves through one it should
  have caught).

### Namespaces

One namespace per **entity type**, seeded from a fixed string under
`uuid.NameSpaceURL` (`adapters/agwid.go`), so two entity types that hash the
same provider string still produce distinct ids. Never share a namespace across two
id spaces that are not interchangeable: the ids become visually identical and
mutually unusable, and a client that mixes them gets a misleading "not available"
error instead of an obvious mismatch.

`agwID` strips the UUID's dashes, so the body remains valid input to Postgres' `uuid`
type once the prefix is removed. Keep that. `StripAGWPrefix` must list every prefix.

### Seeding

Most ids hash the provider's own reference. That is only sound while the reference
is unique across everything the id is shown next to, and a provider's DataList keys
(`SEG1`, `FL1`, ...) are unique inside **one provider response message** and nowhere
else. AirShopping merges many messages into one response — one per provider, and
several per provider when a search fans out per cabin, fare value or preset — each
numbering from `SEG1` again, so a ref-seeded `seg-` id named four different flights
in one live response.

Flight segments and bounds therefore seed on the **flight they describe**:
marketing carrier + flight number (carrier prefix and leading zeros dropped) +
departure airport + departure day + arrival airport for a segment, and its
segments' seeds in order for a bound (`agwSegmentID` / `agwBoundID`, fed by
`rv2SegmentSeed` / `hubSegmentSeed` and their bound counterparts). The same flight
gets the same id in every response, flow and provider — shopping, OfferPrice, seat
map, service list and the order agree however each numbered it — and different
flights never share one. The departure time is excluded so a retiming inside the day
keeps the id. A segment without that content (or a bound with any such segment)
falls back to its ref, which is what `AGWIDResolver.AddSegmentRef` recomputes.

Resolution stays a recompute: the `idMappingsCollector` memoises on the ref, so a
bare reference (a seat's or coupon's segment) takes the id of the segment it names,
and `NewOrderAGWIDResolver` rebuilds the pairs through the same collector the order
view mints with. It also registers each order ref's pre-content id, so ids handed out
before content seeding keep resolving. A collector must never span two provider
responses; each one covers a single offer, OfferPrice / seat map / service list
response, or order.

The pre-order flows (`AirOfferPaymentInfo`, `AirOrderCreate`,
`AirOrderCreateAndIssue`) share one resolver, `NewOfferResolver`, over the segment
pairs the offer row keeps: the search's, the price's, and the seat map's and service
list's. They must share it: the payment-info quote is kept under the resolved
selection and the paid step looks it up under its own (`service/airlinepay`). A seat
map or service list that numbers the offer's flights its own way can mint a `seg-` id
the search and the price never showed, so its pairs are kept too; an id the search or
the price already holds keeps their ref, which is the one the booking sends.

Two consequences of seeding on content rather than the ref:

- **The current order beats stored pairs for flight ids.** A renumbering retrieve
  keeps each flight's id while moving the ref behind it, so a stored pair can name
  the flight's *previous* ref — now possibly another flight's. `NewOrderAGWIDResolver`
  lays the order over the stored pairs, and `MergeOrderIDMappings` lets the derived
  bound/segment pair replace a stored one with the same id. Passengers, still
  ref-seeded, keep stored-wins.
- **Two refs for the same flight in one collector never share an id.** The first ref
  keeps the content id and the next falls back to its ref-seeded id
  (`idMappingsCollector.flightID`), so no id resolves ambiguously. Registration
  follows the response's own order, so the outcome is deterministic.

Seats and services have no single
provider reference, so they hash the values that **determine the provider request**
— `offerItemID` + row + column for a seat, `offerItemID` + segments for a service
(`AGWSeatID` / `AGWServiceID`). Two consequences worth preserving:

- Any two entries that hash alike would also dispatch identically, so a seed
  collision cannot mis-book.
- The passenger and the offer/response ids are deliberately **excluded**: one offer
  item covers every eligible passenger (the request names the chosen one
  separately), and excluding the offer ids means re-querying a seat map does not
  churn ids the client already holds — resolution goes through the persisted map,
  which always carries the current offer coordinates.

A provider that exposes no offer item of its own (Kyte) seeds on its own per-entry
reference instead; without that fallback every such entry would seed alike.

### A shopping passengerRef never reaches the airline

The `passengerRef` an AirShopping request names its passengers by is the client's
handle: unique only within that request, of any length, and the spec's own
examples are 36-character `pax-` ids. Airlines bound theirs (Iberia refuses a
PassengerID over 20 characters), so the airline is sent refs we choose instead:
the passenger type plus a per-type counter, `ADT0`, `ADT1`, `CHD0`, `INF0`, with
each guardian's infant ref renumbered to match
(`adapters.AssignShoppingPassengerRefs`). These are stage-1 provider values like
any other: the airline echoes them, the response mints `pax-` ids from them, and
the offer row stores them, so every later request sends the airline the same
short refs. The client's own `passengerRef` is not returned; the minted id is
what it uses from then on.

### A passenger keeps the id it was booked with

A passenger id is seeded on the provider's ref, and an airline is free to number a
new order's passengers its own way. Lufthansa sorts them by name: booked with JOHN
as `T1` and JANE as `T2`, the order comes back with JANE as `T1`. Seeded on the
order's refs, the id the client holds for JOHN then names JANE, and every later
request keyed to it — a name correction, a document, a seat — lands on the other
person.

The order keeps the airline's refs, because every later message must name the
passenger the airline's way (FLX 17.2 accepts only its own). The id is what moves.
`BookedOrderIDMappings` pairs each returned passenger with the one the create
request booked: by type and full name (birth date first, which tells apart two
passengers of one name), then by ref for a name the airline restated, then by
elimination within a type. For each passenger whose ref changed it stores the pair
returned ref ↔ the id the requested ref hashes to. Nothing on the order can
recompute that pair, so it is the one minted id persisted as an authority.

The order collector (`newOrderIDMappingsCollector`) mints a stored *booked* pair —
one whose id is not its own ref's hash — instead of hashing the ref, so the order
view, the resolver, and the order seat map and service list agree on it. Every
write that rebuilds the payload carries the booked pairs forward for the passengers
the order still holds: the retrieve's merge, rebook, rebook-and-issue and the split
parent. `AGWIDResolver.AddPassengerRefs` never re-points an id it already holds,
because a booked id is the hash of a ref that now names someone else. Two
passengers never share an id: a booked id that is the hash of a ref the order
holds without one of its own is dropped.

A passenger the matching cannot place keeps its own ref's id, which is no worse
than before. Orders booked before this rule keep the ids they were handed.

### An ancillary on an order is not the catalogue entry it came from

A seat on a seat map and the seat the airline now holds are two different things —
one is on offer, the other is a booking to be given back — so they are two id
spaces, with two prefixes and two namespaces: `seat-` / `service-` for the
catalogue, `oseat-` / `oservice-` for what an order holds
(`AGWOrderSeatID` / `AGWOrderServiceID`). They are not interchangeable and must
never be minted from one namespace.

The order ids cannot be seeded the way the catalogue ones are, for two reasons:

- **The provider handles disagree about what they hold.** `domain.Seat.ListKey` is
  the service id at BA, IB, AFKLM, Amadeus, Navitaire and FLX v24, and the order
  item id at LA, Flyr and FLX v17; `domain.Seat.Refs` holds whichever of the two the
  other one does not. Seeding on either would give the same seat a different
  identity per airline. `domain.Service.Ref` is the one that agrees: every NDC
  provider fills it with the order item id (AER and Kyte are the exceptions, and
  they fall back to the rest of the tuple).
- **Nothing on the row survives.** Hub replaces an order's seats and services
  wholesale on every update — "no stable conflict key across provider responses" —
  so the row id churns on each `AirOrderRetrieve` while the id a client is holding
  must not. Stored pairs are no escape either: the pair's own key would churn with
  it. Content is the only stable seed, which is the recompute default arrived at
  from the other direction.

So the seeds are the entry's identity **on the order**, which is also what a request
against it names: segment + passenger + row + column for a seat (a passenger holds
at most one seat per segment), and order item + service id + passenger + segments
for a service. The order item leads the service seed because it is what separates
two identical purchases — the same bag bought twice for one passenger on one
segment is two order items, and either must be nameable on its own.

Resolution is `AGWIDResolver.OrderSeat` / `OrderService`, registered by
`NewOrderAGWIDResolver` from the order itself. These return the whole entry rather
than a ref, because removal names the airline's order item and not any single
value, and they report an unknown id as unknown: an ancillary on an order has no
single provider ref to pass through to, so there is nothing to guess with. The flat
`Resolve` still carries these ids, degrading to the airline's own handle, so a
stray one can never reach a provider as an AGW value.

The provider handles stay visible as `externalSeatID` / `externalServiceID`,
alongside the minted id — the `orderID` / `externalOrderID` shape. They are
diagnostics, not identifiers to send back.

### A platform-issued id is passed through, not re-minted

`file-` is the one prefix that appears in two rows of the table above, and the
order matters: the document records on an order already carry an id, minted by
the pipeline that attached the file rather than by a provider
(`file-<consumer prefix><counter>` in the legacy API). It is ours, it is opaque,
and a client may already be holding it — so `AGWFileID` returns it unchanged and
mints a derived id only for a record that has none, seeded on the order and the
storage path.

The rule generalises: **mint what a provider named, pass through what we named.**
Re-minting a platform-issued id buys nothing — there is no provider internal to
hide — and invalidates every id already in a client's hands. `ResolveOrderFile`
therefore accepts both forms and scans the order's own records for the match,
which is the same recompute-on-read the rest of this file prefers to stored pairs.

What is *not* passed through is the record's `file` field: that is the
object-storage path, it is carried on the hub hop so the API can fetch the blob,
and `hubFiles` drops it. A path is not an identifier — it is the location behind
one, and the download endpoint is what turns the id back into it.

### A platform key takes a prefix, not a hash

A remark template (agency or company, one table) is ours: its id is the row's
primary key in `public.remarks`, and there is no provider value behind it to hide.
It is still returned in the AGW shape, so a client can tell it from every other id
on the order: `rmk-` plus the key's 32 hex characters, dashes stripped the way
`agwID` strips them (`AGWRemarkID`). Nothing is hashed, because the key is already
an opaque UUID and hashing it would only add a mapping to keep.

`ParseRemarkID` takes the prefix off again, and also accepts the bare UUID clients
were given before the prefix existed. That is the migration path: every request
field and `{remarkId}` path parameter accepts both forms, and every response
returns `rmk-`. The order's remark columns keep the bare key whichever form was
sent, so stored remarks never mix the two, and a remark stored before the change
comes back as `rmk-` like any other.

### An unpaid item carries no id

An order's `pendingItems` — what the airline has booked and not been paid for — are
not given an id of any kind. A client never names one: AirOrderIssue settles them
from the order items stored against the order — on an issued order, and on a hold a
deferred rebook left — so there is nothing to hand back.

What is stored for each is the airline's order item id and a `Reference` that is an
airline handle as well (a seat's order item, a service's definition, a rebook's
passenger refs — the v1 meaning, which v1 still reads from the shared column). Neither
is returned. Do not put the reference back as a `ref`: minting it would need a seat
or service to resolve to, and a pending item is not always one, while passing it
through is exactly the raw handle this file forbids.

What a client does need is which seat or service an amount is for: two seats of one
price are otherwise indistinguishable. So a `seat` or `service` item names the order
seats or services it bills, as data, by the ids the order view already gives them —
`seatIDs` (`oseat-`) and `serviceIDs` (`oservice-`), never a new id space. The link is
the airline's order item id, which the pending item and the seat or service both carry
(the seat in `ListKey` or `Refs` depending on the provider, the service in `Ref`), and
it is recomputed on every read (`convertPendingItems`). One airline item can bill
several seats or services, so the ids are lists, and one airline item is one pending
item even where a provider repeats it per passenger. The seats and services named this
way carry `paymentStatus: pending`; the rest carry nothing, since a provider without a
pending list cannot say they are paid. A rebook item names instead the passengers whose
new fare it is, in `passengerRefs`: its stored `Reference` is their airline refs, rendered
through the order's own passenger collector, so the ids match `passengerRef` (booked pairs
included) and a ref that is not a passenger on the order is dropped. A penalty names
nothing: nothing stored ties it to anything on the order.

A rebook item also says what it changes in the itinerary, in `itineraryChange`: the
flights it replaces and the ones it books, as the old/new segment pairs the history
shows for an airline's own change. That is flight data, not a handle. The rebook
records it when it is booked (`attachItineraryChange`), because the write that follows
replaces the stored itinerary and nothing on the order describes the replaced flights
afterwards. What is stored is the provider's refs and the flight content, and the ids
are minted on read as the history mints them (`hubItineraryDiff`): each segment's
`flightSegmentID` seeds on the flight it describes, so a booked flight carries its id
in `bounds` and a replaced one the id the client held for it before the rebook. A
replaced flight's id resolves to nothing any more, since the order no longer holds it.
It is a label, never something to send back.

### A coupon names what it pays for by the order's ids

An EMD coupon pays for a seat or a service the order holds, and the client needs to
know which one: three passengers' bags of one price are otherwise indistinguishable.
So each coupon names them in `seatIDs` (`oseat-`) and `serviceIDs` (`oservice-`), the
ids the order view already gives them, never a new id space. Like `pendingItems`, the
link is the airline's order item: requesterv2 stores it as the coupon's service
reference (FLX and AFKLM), and the order's services keep it in `Ref` and its seats in
`ListKey` or `Refs`. One order item can hold a service for several passengers or
segments, so the match is narrowed to the ticket's passenger and then to the coupon's
segment (`couponLinks`, `adapters/hubordercoupons.go`). It is recomputed on every read.

The coupon's `serviceRefs` still carries the airline's reference, the one raw handle
the order view returns as a reference. It is documented as a diagnostic, matches no id
in the response, and is kept so existing readers don't break. Don't add another field
like it.

For a coupon to point at something the client still holds, the `oservice-` id must not
change between retrieves. It hashes the service's `ServiceId`, so that has to be a
value the airline keeps from one order view to the next. LH's FLX 24.1 order view
writes new service definition ids every time, so requesterv2 stores the order's own
`ServiceID` there for FLX 24.1 instead.

## Known non-conformance

Tracked, deliberate, and to be closed — not precedent.

- **TK drops seats and services at `AirOrderCreate`.** `AirOrderCreate` puts the
  client's selection into `OfferRef.Ancillaries`, and BT, Iberia and FLYR send it in
  their OrderCreate; Kyte airlines take no hold at all. TK's hold message carries no
  ancillaries, so TK books the flights alone. It is no longer silent: the requester
  returns a warning naming what it did not send, and `AirOrderCreate` passes it on in
  the response's `warnings` and the order's log, so the agent adds them with
  `AirOrderAddSeats` / `AirOrderAddServices`. `AirOrderIssue` used to drop them the
  same way; it now refuses them (`AGW_bad_request`), since a held order takes its
  ancillaries through `AirOrderAddSeats` / `AirOrderAddServices` and pays them at issue.
