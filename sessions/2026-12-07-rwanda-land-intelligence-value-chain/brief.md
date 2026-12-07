# Roast Room Brief: Rwanda Land Intelligence Value Chain

Date: 2026-12-07
Mode: Full council, fresh session
Seats: Bezos, Graham, Hormozi, Gary V, Martell, Wickman, Buffett, Naval

## Question
What is the real value chain of Rwanda Land Intelligence, from raw land and market data to a decision a customer will pay for? Identify value creation, delivery, capture, bottlenecks, defensibility, and what Taiseel should own, partner for, or outsource.

## Business context from the current project repository
Rwanda Land Intelligence is a Rwanda-first, map-led property intelligence product, initially focused on Kigali and Bugesera. Its intended buyer journey begins with a UPI or property listing and resolves to a connected property profile with three distinct evidence layers:
1. Land Intelligence: parcel identity, mapped boundary, area, zoning and constraints.
2. Development and Regulatory Intelligence: linked projects, developers, registration, approvals and compliance evidence.
3. Marketplace and Market Intelligence: advertisers, listings, asking prices, comparables and completed-transaction evidence.

The repository is explicit that a mapped parcel is not proof of title, ownership, encumbrances, access, buildability or current value. Zoning is not a permit. Asking prices are not completed sales. A listing joins a parcel only through an explicit, independently checked listing-to-UPI relationship.

## Current evidence and constraints
- Kigali administrative boundaries and parcel layer are connected in the prototype. Commercial reuse, caching and redistribution terms still need confirmation.
- Bugesera parcel data is publicly reachable, but its licence field is blank. Written reuse permission, completeness and survey accuracy remain unconfirmed.
- The current product has parcel/UPI lookup in pilot geographies, with variable coverage and quality.
- Development/project directory routes exist, but an authorised, current developer/project feed is not connected; verified published records are zero.
- Market adapters and area-level price references exist, but production listing feeds, parcel-linked comparables and parcel-specific completed-transaction history are not connected as a complete live service.
- The land price snapshot is provisional; observation dates and weighting methods are not disclosed, and there is an unresolved Nyarugenge discrepancy between dashboard pages.
- Transaction volume and other official summary feeds are identified but not integrated. Data access does not automatically confer redistribution rights.
- The platform must show source, observation date, permission status, evidence state and limitations fact by fact.

## Decision options to score
A. Own the whole stack: build and operate data acquisition, verification, intelligence, marketplace, and transaction workflow end to end.
B. Own the intelligence core: own canonical property identity, evidence graph, quality/provenance, and decision product; license/partner for authoritative data and transaction services.
C. Be a listings marketplace: focus on listing inventory, lead generation and advertising, with limited proprietary land/regulatory intelligence.

## Success horizon and constraints
Founder-led, early-stage, limited capital. The immediate objective is to discover a painful, frequent, monetisable customer decision before expanding coverage or hiring. No reliable CAC, conversion, revenue, retention, customer interview or willingness-to-pay figures are supplied. Do not invent them. Make assumptions explicit and define tests.

## Required output
Map the value chain from source rights and data acquisition through normalization, identity resolution, evidence validation, intelligence, user decision, distribution, monetization, feedback and compounding data advantage. Separate customer value from platform activity. Recommend what to own, partner, outsource or defer. Name the first paying customer and first paid offer to test, while flagging uncertainty.

## Chair's initial hypothesis, to challenge
The defensible asset may not be the map or raw public data. It may be the trusted, continually updated relationship between parcel identity, planning/regulatory evidence, listings and market observations, with explicit provenance and confidence. But this is only a hypothesis until a buyer pays for a better decision.

## Assumptions
- The initial market is Rwanda, with Kigali as the first commercial wedge and Bugesera as a pilot geography.
- A consumer-facing map can be free to attract and educate users, but free traffic is not itself a business model.
- Banks, developers, agencies, valuers, lawyers, land professionals or serious buyers may pay for different outcomes. None is yet validated as the best first payer.
- Official data permission and customer willingness to pay are gating risks, not implementation details.
