# Engineering case studies

I work on the production systems below from the first conversation with the customer through deployment and support in the field. Each of their case studies starts with the engineering problem, then covers the decisions behind the solution, the real interface with test data and the field numbers. The source code of these systems, except android-page-to-pdf, belongs to my employer.

[Turnstile Device Agent](#turnstile) · [Kadans](#kadans-tellal) · [Tellal](#tellal) · [Restaurant Order Pickup](#restaurant-pickup) · [Guardian Pickup (VeliGeldi)](#veligeldi) · [Retail Price Checker](#retail-price-checker) · [AnnounceFlow](#announceflow) · [Havale Bildirim](#havale-bildirim) · [android-page-to-pdf](#android-page-to-pdf) · [AI agent workflow](#ai-workflow)

<a name="turnstile"></a>

## Turnstile Device Agent

**Raspberry Pi software that connects turnstiles to a partner's access platform at gyms, studios and a swimming facility across seven cities, with 90,000+ recorded access approvals.**

The partner platform decides who may enter. The device agent handles the QR code, the signal to the turnstile controller and the site's outage policy. Where that policy permits, it requests free passage after a grace period if the partner remains unreachable. It clears the request only after a stable reconnect.

I provision each device and monitor the fleet with alerts that follow each venue's opening hours. Updates ship remotely, with a known-good version to roll back to. A technician mounts the unit and checks passage on site.

[Full case study](https://github.com/berkaybakac/turnstile-case-study)

<a name="kadans-tellal"></a>

## Kadans

**In-store music and spoken promotions for a grocery chain. In a November 2026 sample, the chain had 20+ registered branches, and the player in the one active branch had reported 500+ completed announcement plays.**

Eligible discounts from the chain's SQL Server ERP become Turkish announcements played over the music, with the prices put in by code. The server publishes a versioned plan for each branch, covering music, opening hours and prayer-time quiet periods. Raspberry Pi players follow their cached plans through network outages and send proof of play when they reconnect.

Older players keep working during staged updates because the server still serves their plan format. By default, a release is offered only after it installs successfully on the office canary. The customer's server can then install the signed update unattended. If a player's restarted service fails its check, the updater tries to restore the previous version.

[Full case study](https://github.com/berkaybakac/kadans-case-study)

<a name="tellal"></a>

## Tellal

**An LLM and speech gateway that writes and voices store announcements for Kadans. One production account has completed over 650 copy requests and stored over 400 speech outputs.**

Claude writes around placeholders, and code puts in the prices and dates. Copy with a stray digit or a broken placeholder is rejected. ElevenLabs then reads the accepted text.

Each project has a prepaid balance and spend limits, and Tellal checks the estimated cost against them before a paid call. Copy and speech settle separately, so retrying the speech leaves the completed copy charge alone. A completed request sent again is replayed without another charge. If a reply is lost mid-call, a retry can still reach the supplier a second time.

[Full case study](https://github.com/berkaybakac/tellal-case-study)

<a name="restaurant-pickup"></a>

## Restaurant Order Pickup

**Ordering and pickup for a restaurant in Türkiye, running on a Raspberry Pi on site so it keeps working without the internet. It has recorded over 15,000 orders, and October 2026 brought about 2.5 times May's volume.**

The cashier enters each order once at the Windows till and prints the receipts. Ticket numbers follow the restaurant's business day, and a failed print is retried without touching the order.

The ready call is committed together with the status change, so the staff board, customer screen, LED panel and spoken calls agree. A screen that reconnects reloads the current orders from the Pi. At one check, the order service had been running for over 100 days without a restart.

[Full case study](https://github.com/berkaybakac/restaurant-pickup-case-study)

<a name="veligeldi"></a>

## Guardian Pickup (VeliGeldi)

**Authorized pickup for a private kindergarten in Türkiye, where the teacher decides each handover. It has been in daily use since August 2026, with 2,000+ classroom alerts logged as sent in each measured month.**

A guardian identifies at the entrance kiosk and takes an arrival photo. The school server sends it over SignalR to the child's classroom, where the teacher compares it with the registered portraits. Authorization stays on the school LAN, so families can pick up during internet interruptions.

A PostgreSQL transaction lets only one of two competing enrollments spend the last credit, while enrolled families can still pick up at zero balance. The school's Windows server is upgraded through signed maintenance jobs that it fetches over outbound HTTPS. A PostgreSQL checkpoint allows the previous executable and database to be restored if recovery is needed.

[Full case study](https://github.com/berkaybakac/guardian-pickup-case-study)

<a name="retail-price-checker"></a>

## Retail Price Checker

**Android price-check kiosks that show the store's own price for the item just scanned. The API had handled over 6,900 lookups by November 2026, with the ERP query averaging about 16 ms.**

The same barcode can cost different amounts in two stores. The .NET API on the chain's Windows server therefore resolves the store itself, reading the SQL Server ERP with the depot and price list assigned to the scanning terminal. On the kiosk, a slow reply for an earlier scan cannot replace the latest result.

Staff manage branches, devices and the ad playlist from a web panel. Android update staging and Windows rollback have been exercised in office checks.

[Full case study](https://github.com/berkaybakac/retail-price-checker-case-study)

<a name="announceflow"></a>

## AnnounceFlow

**Store audio with playlists, scheduled announcements and live audio, run by staff from a Windows PC through a browser. Deployments are documented at four locations.**

Each store's Raspberry Pi holds its saved music and schedule locally, so both keep playing when the office PC is off. I investigated live-audio interruptions with telemetry from the sender and the receiver, and shipped field updates that kept each store's music and schedules.

Receiver recovery only observes by default. When enabled, it spaces out restarts and checks again whether staff have stopped playback.

[Full case study](https://github.com/berkaybakac/announceflow-case-study)

<a name="havale-bildirim"></a>
<a name="bank-transfer-notifications"></a>

## Havale Bildirim

**A Windows app that tells cashiers a bank transfer has arrived, typically within half a minute. One till handles about ten transfers a day.**

The app advances its bank checkpoint only after a complete read, and SQLite records each transfer once across overlapping reads. Pending alerts come back after a restart.

If the app cannot tell whether a receipt was printed, the cashier can approve a reprint marked as a copy. At shift close, the app freezes an itemized report.

[Full case study](https://github.com/berkaybakac/havale-bildirim-case-study)

<a name="android-page-to-pdf"></a>

## android-page-to-pdf

**An Android app that works offline and turns a sequence of pages into a PDF.**

It captures pages in order with automatic page turns and hands the finished PDF to Samsung Notes.

[Source code](https://github.com/berkaybakac/android-page-to-pdf)

<a name="ai-workflow"></a>

## Working with AI coding agents

Each task starts with a brief that sets the scope and the evidence the change needs. Agents can work at the same time in different repositories, with one writer in each. A different model reviews important changes, and I check the user-visible result before deciding to release.

[How I ship production changes with AI coding agents](https://github.com/berkaybakac/ai-native-workflow-case-study)

[Back to profile](README.md) · [Portfolio](https://berkaybakac.com/en/?utm_source=github&utm_campaign=profile) · [LinkedIn](https://www.linkedin.com/in/berkay-bakac/)
