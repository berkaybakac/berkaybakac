# Berkay Bakaç

**Backend and platform engineer.** As my company's only software engineer, I own each system after launch too: I deploy it to the customer's own servers and devices, monitor it and ship its updates.

- **Backend on what customers already run.** Services and APIs on customers' own servers, integrated with SQL Server ERPs, bank APIs, a partner's access platform and receipt printers.
- **IoT device fleets that cope without me.** Raspberry Pi turnstiles across seven cities request free passage at the gate when the partner's platform is down, and in-store players keep their schedule through network outages. I ship their updates remotely, with a version to roll back to.
- **AI with the facts kept in code.** In the AI gateway I built, Claude writes store announcements and ElevenLabs voices them, code puts in every price, copy with a stray digit is rejected, and each paid call checks a prepaid budget first.

Coding agents write much of my code. A reviewer on a different model checks important changes against the criteria I set, and I make the release call. **[How I ship production changes with AI coding agents](https://github.com/berkaybakac/ai-native-workflow-case-study)**

Software Engineer at Statek Stabil Teknoloji since December 2025 · Based in Türkiye · Open to international remote work, contracting and relocation.

[Case studies](case-studies.md) · [Portfolio](https://berkaybakac.vercel.app/en/) · [LinkedIn](https://www.linkedin.com/in/berkay-bakac/)

## Production work

- **[Turnstile Device Agent](https://github.com/berkaybakac/turnstile-case-study)** · When the partner platform that grants entry stops answering, the Raspberry Pi software I built at each gym and studio turnstile decides whether members still get through. I run the fleet across seven cities: 90,000+ recorded access approvals, and every update shipped remotely with a known-good version to fall back on.
- **[Tellal](https://github.com/berkaybakac/tellal-case-study)** · An AI gateway that keeps Claude away from prices and every paid call inside a prepaid budget. Claude writes and ElevenLabs voices Kadans's Turkish store announcements, and one production account has completed over 650 copy requests. Copy and speech settle separately, so retrying the speech never bills the copy twice.
- **[Kadans](https://github.com/berkaybakac/kadans-case-study)** · Spoken promotions over the music in a grocery chain with 20+ branches, driven by discounts in its SQL Server ERP. Stores follow a versioned plan instead of commands, so a Raspberry Pi player that loses the network keeps its schedule; one has reported 500+ completed plays. Each release passes an office canary before the customer's server installs it overnight.
- **[Restaurant Order Pickup](https://github.com/berkaybakac/restaurant-pickup-case-study)** · An order entered once at the till has to read the same on the receipt, the staff board, the pickup screen, the LED panel and the call over the music. A Raspberry Pi on site keeps them in step with no cloud behind it: over 15,000 orders, and October's volume about 2.5 times May's.
- **[Guardian Pickup (VeliGeldi)](https://github.com/berkaybakac/guardian-pickup-case-study)** · A kindergarten's pickup runs on its own Windows PCs, so registered families can still collect their children when the internet drops. Teachers decide each handover from the arrival photo, the school logs 2,000+ of these alerts a month, and I upgrade it through the school's filtered network with signed maintenance jobs.
- **[Retail Price Checker](https://github.com/berkaybakac/retail-price-checker-case-study)** · The same barcode can cost different amounts in two stores, so the .NET API I built resolves each kiosk's store and price list on the server before it reads the chain's SQL Server ERP. It has handled over 6,900 lookups, and on the Android kiosk a late reply never replaces the latest scan.
- **[AnnounceFlow](https://github.com/berkaybakac/announceflow-case-study)** · Store audio that staff run from a browser, built so each Raspberry Pi keeps its music and schedule when the office PC is off. I diagnose live audio from the PC with telemetry at both ends, and deployments are documented at four locations. [Source code](https://github.com/berkaybakac/announceflow)
- **[Havale Bildirim](https://github.com/berkaybakac/havale-bildirim-case-study)** · Tells a cashier that a bank transfer has arrived, typically within half a minute, at a till that handles about ten a day. Overlapping bank reads still record each transfer once, and a receipt that may already have printed comes out again only as a copy the cashier approves.

## Open-source & personal

- **[rag-supportbot](https://github.com/berkaybakac/rag-supportbot)** · Offline, document-grounded AI assistant for technical support teams: a full retrieval-augmented generation pipeline with LLaMA and FAISS.
- **[android-page-to-pdf](https://github.com/berkaybakac/android-page-to-pdf)** · Offline Android app that captures pages in order with automatic page turns and hands the PDF to Samsung Notes.
- **[rpi-location-audio-scheduler](https://github.com/berkaybakac/rpi-location-audio-scheduler)** · Location-aware audio scheduler for Raspberry Pi with systemd automation, offline caching and direct ALSA control.
