# Engineering case studies

Each of these systems is mine from the first conversation with the customer to support in the field. Every case study starts from the engineering problem, then shows the decisions that answered it, the real interface with test data and the field numbers behind them. The source code belongs to my employer.

**[How I ship production changes with AI coding agents](https://github.com/berkaybakac/ai-native-workflow-case-study)** · How I run coding agents on these systems: a brief that sets the scope and the evidence a change needs, one writer per repository, review by a different model, and a release call I make where the change is used.

[Turnstile Device Agent](#turnstile) · [Tellal](#tellal) · [Kadans](#kadans-tellal) · [Restaurant Order Pickup](#restaurant-pickup) · [Guardian Pickup (VeliGeldi)](#veligeldi) · [Retail Price Checker](#retail-price-checker) · [AnnounceFlow](#announceflow) · [Havale Bildirim](#havale-bildirim)

<a name="turnstile"></a>

## Turnstile Device Agent

**What should a gate do when the platform that grants entry goes silent? The Raspberry Pi agent I built answers that at gyms, studios and a swimming facility across seven cities, with 90,000+ recorded access approvals.**

The partner platform decides who may enter, and my agent owns the gate: the QR, the signal to the turnstile controller and the outage policy. After a grace period it requests free passage, and it clears that request only after a stable reconnect. I provision each device, watch the fleet with alerts that follow each venue's opening hours, and ship every update remotely with a known-good version to roll back to. A technician mounts the unit and checks passage on site.

[Full case study](https://github.com/berkaybakac/turnstile-case-study)

<a name="tellal"></a>

## Tellal

**An AI gateway built so the model never states a price and never spends beyond its budget. It writes and voices Kadans's store announcements, and one production account has completed over 650 copy requests and stored over 400 speech outputs.**

Claude writes around placeholders and code puts in the prices and dates; copy with a stray digit or a broken placeholder is rejected, and ElevenLabs reads the accepted text. Each project has a prepaid balance and spend limits that Tellal checks before a paid call. Copy and speech settle separately, so retrying the speech leaves the completed copy charge alone, and a completed request sent again is replayed without another charge. A retry after a reply was lost mid-call can still reach the supplier again.

[Full case study](https://github.com/berkaybakac/tellal-case-study)

<a name="kadans-tellal"></a>

## Kadans

**Spoken promotions for a grocery chain with 20+ registered branches, designed so a store keeps playing when it cannot reach headquarters. In the branch where it is active, the player has reported 500+ completed announcement plays.**

Eligible discounts from the chain's SQL Server ERP become Turkish announcements over the music, with the prices put in by code. Instead of sending play commands, the server publishes a versioned plan per branch, covering music, opening hours and prayer-time quiet periods, so Raspberry Pi players follow cached plans through network outages and send proof of play when they reconnect. Older players keep working during staged updates because the server still serves their plan format. After the office canary, the customer's server installs signed updates unattended, and if a player's restarted service fails its check, the updater tries to restore the previous version.

[Full case study](https://github.com/berkaybakac/kadans-case-study)

<a name="restaurant-pickup"></a>

## Restaurant Order Pickup

**Ordering and pickup for a restaurant in Türkiye that keeps working without the internet, on a Raspberry Pi on site. Over 15,000 orders recorded, and October 2026 brought about 2.5 times May's volume.**

The cashier enters each order once at the Windows till and prints the receipts. Ticket numbers follow the restaurant's business day, a failed print is retried without touching the order, and the ready call is committed with the status change, so the staff board, customer screen, LED panel and spoken calls agree. A screen that reconnects reloads the current orders from the Pi. I checked the Pi after its order service had run for over 100 days without a restart.

[Full case study](https://github.com/berkaybakac/restaurant-pickup-case-study)

<a name="veligeldi"></a>

## Guardian Pickup (VeliGeldi)

**Authorized pickup for a private kindergarten in Türkiye, where the teacher, not the software, decides each handover. In daily use since August 2026, with 2,000+ classroom alerts sent in each measured month.**

A guardian identifies at the entrance kiosk and takes an arrival photo. The school server sends it over SignalR to the child's classroom, where the teacher compares it with the registered portraits. Authorization stays on the school LAN so families can pick up during internet interruptions. A PostgreSQL transaction lets only one of two competing enrollments spend the last credit, while enrolled families can still pick up at zero balance. I upgrade the school's Windows server through signed maintenance jobs it fetches over outbound HTTPS, and a PostgreSQL checkpoint lets me restore the previous executable and database if recovery is needed.

[Full case study](https://github.com/berkaybakac/guardian-pickup-case-study)

<a name="retail-price-checker"></a>

## Retail Price Checker

**Android price-check kiosks that show the right store's price for the item just scanned. The API has handled over 6,900 lookups, with the ERP query averaging about 16 ms.**

The same barcode can cost different amounts in two stores, so the .NET API on the chain's Windows server resolves the store itself, reading the SQL Server ERP with the depot and price list assigned to the scanning terminal. On the kiosk, a slow reply for an earlier scan cannot replace the latest result. Staff manage branches, devices and the ad playlist from a web panel. Office checks exercised Android update staging and Windows rollback.

[Full case study](https://github.com/berkaybakac/retail-price-checker-case-study)

<a name="announceflow"></a>

## AnnounceFlow

**Store audio that keeps playing when the office PC is off. Staff run playlists, scheduled announcements and live audio from a Windows PC through a browser, with deployments documented at four locations.**

Each store's Raspberry Pi holds its saved music and schedule locally. I investigated live-audio interruptions with telemetry from both the sender and the receiver, and shipped field updates that kept each store's music and schedules. Receiver recovery only observes by default. When enabled, it spaces out restarts and checks again whether staff have stopped playback.

[Full case study](https://github.com/berkaybakac/announceflow-case-study) · [Source code](https://github.com/berkaybakac/announceflow)

<a name="havale-bildirim"></a>
<a name="bank-transfer-notifications"></a>

## Havale Bildirim

**A Windows app that tells cashiers a bank transfer has arrived, typically within half a minute, and counts each one once. One till handles about ten transfers a day.**

The app advances its bank checkpoint only after a complete read, and SQLite records each transfer once across overlapping reads. Pending alerts come back after a restart. If the app cannot tell whether a receipt was printed, the cashier can approve a reprint marked as a copy. At shift close, the app freezes an itemized report.

[Full case study](https://github.com/berkaybakac/havale-bildirim-case-study)

[Back to profile](README.md)
