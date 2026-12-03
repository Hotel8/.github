# Hotel8 - Hospitality Platform

**Autonomous, Quantum-Safe, Ultra-Low-Latency Hospitality Operations.**

**Built on [Sentin8](https://sentin8.dev), which is [OpenID Certified](https://sentin8.dev/certification)** - the platform underneath this vertical is certified by the OpenID Foundation.

Hotel8 is the hospitality vertical of the Sentin8 platform - an end-to-end hotel management system: from rate shopping and direct booking through front-desk arrival, restaurant meals charged to the room, upsell offers, loyalty points, channel distribution, to the nightly close. All running on one tenant-isolated model with one identity plane and one event stream.

## Infrastructure independence

**Sentin8** and Hotel8 redefine infrastructure independence by delivering
massive scale directly onto bare-metal, private cloud, and all major
public cloud environments - including **AWS, GCP, and Azure**. Engineered
to bypass the complexity and overhead of Kubernetes or heavy service
meshes, Sentin8 features native auto-scaling and self-healing capabilities
built directly into its core with **minimal to no external dependencies**.
It is purpose-built for ultra-low latency and maximum efficiency, proven
in testing to power real-time services with a blistering throughput of
5,000,000 transactions per second (TPS). With Sentin8, you get
cloud-native resilience and elite performance, stripped of the operational
tax.

Architected for ultimate versatility, Sentin8 is being designed and tested
to power infrastructure across the entire business spectrum, from
**Tier 1 global enterprises to fast-growing startups**. Whether you are
managing massive legacy workloads at the highest enterprise scale or
launching a lean, high-velocity application from a garage, Sentin8
provides the exact same battle-tested reliability and performance to
match your operational needs.

> **A note on our history.** If you found your way here looking for
> **PRIME** - `authPrime`, `exchangePRIME`, and family - you're in the
> right place. Those projects are this one: our open-source
> work is now rebranded to **Sentin8** (this vertical is **Hotel8**) to
> avoid confusion with other brand names and products. At the same
> time we left our self-hosted **Apache SVN** behind and moved
> everything to GitHub. The lineage goes back further than you might
> expect - here's a fun LinkedIn read from 2017, when the platform was
> still called PRIME and still lived on SVN:
> [Advanced Hybrid Securities Exchange](https://www.linkedin.com/pulse/advanced-hybrid-securities-exchange-hamid-jahanzad/).

## Services

| Service | Domain | What it does |
|---|---|---|
| **[Hotel8:PMS](https://github.com/Hotel8/hotel8-pms)** | Property Management System | Properties, rooms/types, rate plans, reservations (create/edit/cancel/split), front desk, folios, housekeeping, groups & banquet events, night audit, digital keys, reporting |
| **[Hotel8:POS](https://github.com/Hotel8/hotel8-pos)** | Restaurant & Room Service | Table service, menus with modifiers, splitting/merging transfers, manager approvals, room charges into the PMS folio, offline queue, guest room-service |
| **[Hotel8:Upsell](https://github.com/Hotel8/hotel8-upsell)** | Revenue Growth | Rules-as-data offers (upgrades, early check-in, amenities) generated on booking events, A/B tested, guest one-tap accept with bill8 payment |
| **[Hotel8:Distrib](https://github.com/Hotel8/hotel8-distrib)** | Channel Distribution | OTA/GDS/wholesaler onboarding, mappings, per-channel markup, ARI push, reservation intake from channels |
| **[Hotel8:Meta](https://github.com/Hotel8/hotel8-meta)** | Metasearch Presence | Partner channels (Google Hotel Ads et al.), rate ads derived from live availability, click attribution feeding eBooking |
| **[Hotel8:Loyalty](https://github.com/Hotel8/hotel8-loyalty)** | Loyalty Program | Programs, tiers, points earning on stays, redemptions at hotel and restaurant touchpoints, catalog management |

## Flutter Apps

| Repository | Description |
|---|---|
| [`hotel8-ebooking`](https://github.com/Hotel8/hotel8-ebooking) | Commission-free guest booking funnel under the hotel's brand with metasearch attribution |
| [`hotel8-ecorpbooking`](https://github.com/Hotel8/hotel8-ecorpbooking) | Negotiated-rate portal with policy-guarded search, traveler rosters, credit methods |
| [`hotel8-eguest`](https://github.com/Hotel8/hotel8-eguest) | Pre-registration, mobile check-in, room service ordering, upsell accepts, digital key |
| [`hotel8-ekiosk`](https://github.com/Hotel8/hotel8-ekiosk) | Self-service lobby: check-in/out with add-on sales and payment, express walk-in booking |
| [`hotel8-epms`](https://github.com/Hotel8/hotel8-epms) | Staff console: reservations, front desk, housekeeping, cashiering, rates, events |
| [`hotel8-epos`](https://github.com/Hotel8/hotel8-epos) | Restaurant & room service terminal app |
| `hotel8-admin` | Vertical admin console (SDUI) |

## SDK & Tooling

| Repository | Contents |
|---|---|
| [`hotel8-sdk`](https://github.com/Hotel8/hotel8-sdk) | The `hotel8` facade crate: typed clients and wire contracts for every hotel8 service |
| [`hotel8-site`](https://github.com/Hotel8/hotel8-site) | The public website at [hotel8.dev](https://hotel8.dev) |

## Platform Dependencies

Hotel8 depends on these Sentin8 platform services for cross-cutting concerns:

| Platform Service | What Hotel8 gets from it | Dependency direction |
|---|---|---|
| **[Sentin8:Auth](https://github.com/Sentin8/sentin8-auth)** | Identity, sign-in, consent | hotel8 → Auth (verification + M2M identity) |
| **[Sentin8:BFF](https://github.com/Sentin8/sentin8-bff)** | Client token custody & proxying | hotel8 ← BFF (user tokens proxied to services) |
| **[Sentin8:Bus](https://github.com/Sentin8/sentin8-bus)** | Durable event transport, outbox relay, consumer groups, DLQ | hotel8 → Bus (produce + consume domain events) |
| **[Sentin8:Flow](https://github.com/Sentin8/sentin8-flow)** | Workflow orchestration (retries, wait states) | hotel8 → Flow (workflow execution) |
| **[Sentin8:Cron](https://github.com/Sentin8/sentin8-cron)** | Scheduled & workflow execution timing | hotel8 → Cron (schedule registration) |
| **[Sentin8:Func](https://github.com/Sentin8/sentin8-func)** | Tenant-authored executable hooks | hotel8 ← Func (proxy-back handlers for hooks) |
| **[Sentin8:Storage](https://github.com/Sentin8/sentin8-storage)** | Object storage (documents, images) | hotel8 → Storage (document PUT/GET) |
| **[Sentin8:Stat](https://github.com/Sentin8/sentin8-stat)** | Business metrics aggregation and telemetry | hotel8 → Stat (event ingestion) |
| **[Sentin8:Sys](https://github.com/Sentin8/sentin8-sys)** | Organization/environment lifecycle, service enablement, audit ingest | hotel8 → Sys (env-init events, audit API) |
| **[Bill8:Payments](https://github.com/commerce8/bill8-payments)** | Card capture, payment settlement, ledger | hotel8 → Bill8 (payment processing) |
| **[Bill8:Ledger](https://github.com/commerce8/bill8-ledger)** | Balance management & financial postings | hotel8 → Bill8 (financial data) |
| **[Sentin8:Post](https://github.com/Sentin8/sentin8-post)** | Email transport (confirmation emails, receipts) | hotel8 → Sentin8:Post (email delivery) |

## Key Invariants

- **Idempotent creation** - a reservation, check, offer, or member record is created exactly once per request (idempotency keys on every event-triggered path)
- **Money moves only through bill8** - charges + balance transactions; no vertical service computes or stores balances
- **No integration tax** - reservations, folios, menus, offers, rewards, and channel availability live in one tenant-isolated model with one identity plane and one event stream
- **One source of truth** - staff/guest apps share the same authorized domain model; no per-app copies of business rules

---

**Architecture & Design:** hotel8 and its underlying concepts were designed by [Hamid Jahanzad](https://www.linkedin.com/in/hamidjahanzad/).
