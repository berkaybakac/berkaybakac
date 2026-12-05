# Berkay Bakaç

**I design, build and run software that connects customers' existing systems with devices in the field.** I work out with each customer what the system must do, integrate it with what they already run, deploy it to their servers and devices, and keep it monitored and updated after launch.

- **Backend on systems customers already run.** Services and APIs on customers' own servers, integrated with SQL Server ERPs, bank APIs, a partner's access platform and receipt printers.
- **Device fleets that keep working through outages.** Raspberry Pi turnstiles across seven cities request free passage when the partner's platform is down, and in-store players keep their schedule when the network drops. I ship their updates remotely, with a version to roll back to.
- **Applied AI with the facts kept in code.** In the AI gateway I built, Claude writes store announcements and ElevenLabs voices them. Code puts in every price, copy with a stray digit is rejected, and each paid call checks a prepaid budget first.

**How I work.** I design how my coding agents work. I set the technical approach, the scope of each task and the evidence a change needs before I accept it. Agents implement in parallel, and a different model reviews important changes against the same criteria. I weigh the findings against the code, the tests and how the system is used on site, then decide what gets fixed and what reaches production. **[How I ship production changes with AI coding agents](https://github.com/berkaybakac/ai-native-workflow-case-study)**

**Stack** Python, Go, C# / .NET, TypeScript · FastAPI, ASP.NET Core · PostgreSQL, SQL Server, SQLite · MQTT, Prometheus, Grafana · Docker, GitHub Actions · Linux, Raspberry Pi

Software Engineer at Statek Stabil Teknoloji since December 2025, its sole software engineer · Based in Türkiye · Open to international remote work, contracting and relocation.

[Case studies](case-studies.md) · [Portfolio](https://berkaybakac.com/) · [LinkedIn](https://www.linkedin.com/in/berkay-bakac/)

## Production work

- **[Turnstile Device Agent](https://github.com/berkaybakac/turnstile-case-study)** · When the partner platform that grants entry stops answering, the Raspberry Pi software I built at each gym and studio turnstile applies the venue's outage policy: it requests free passage and keeps reconnecting. I run the fleet across seven cities, working with the partner's engineers and an on-site technician: 90,000+ recorded access approvals, and every update shipped remotely with a known-good version to fall back on.
- **[Kadans](https://github.com/berkaybakac/kadans-case-study)** · Music and spoken promotions driven by SQL Server ERP discounts for a grocery chain with 20+ registered branches; in the branch where it is active, the Raspberry Pi player has reported 500+ completed announcement plays. The server publishes a versioned plan instead of commands, so players keep their schedule through network outages and older players keep working during staged updates. Each release passes an office canary before the customer's server installs it overnight.
- **[Tellal](https://github.com/berkaybakac/tellal-case-study)** · An AI gateway that keeps Claude away from prices and every paid call inside a prepaid budget. Claude writes and ElevenLabs voices Kadans's Turkish store announcements, and one production account has completed over 650 copy requests. Copy and speech settle separately, so retrying the speech never bills the copy twice.
- **[Restaurant Order Pickup](https://github.com/berkaybakac/restaurant-pickup-case-study)** · An order entered once at the till has to read the same on the receipt, the staff board, the pickup screen, the LED panel and the call over the music. A Raspberry Pi on site keeps them in step with no cloud behind it: over 15,000 orders, and October's volume about 2.5 times May's.
- **[Guardian Pickup (VeliGeldi)](https://github.com/berkaybakac/guardian-pickup-case-study)** · A kindergarten's pickup runs on its own Windows PCs, so registered families can still collect their children when the internet drops. Teachers decide each handover from the arrival photo, the school has logged 2,000+ of these alerts as sent in each measured month, and I upgrade it through the school's filtered network with signed maintenance jobs.
- **[Retail Price Checker](https://github.com/berkaybakac/retail-price-checker-case-study)** · The same barcode can cost different amounts in two stores, so the .NET API I built resolves each kiosk's store and price list on the server before it reads the chain's SQL Server ERP. It has handled over 6,900 lookups, and on the Android kiosk a late reply never replaces the latest scan.
- **[AnnounceFlow](https://github.com/berkaybakac/announceflow-case-study)** · Store audio that staff run from a browser, built so each Raspberry Pi keeps its music and schedule when the office PC is off. I diagnose live audio from the PC with telemetry at both ends, and deployments are documented at four locations. [Source code](https://github.com/berkaybakac/announceflow)
- **[Havale Bildirim](https://github.com/berkaybakac/havale-bildirim-case-study)** · Tells a cashier that a bank transfer has arrived, typically within half a minute, at a till that handles about ten a day. Overlapping bank reads still record each transfer once, and a receipt that may already have printed comes out again only as a copy the cashier approves.

## Open source

- **[android-page-to-pdf](https://github.com/berkaybakac/android-page-to-pdf)** · Offline Android app that captures pages in order with automatic page turns and hands the PDF to Samsung Notes.
