# AGENTS.md

Agile Design llc company website (`https://agiledesignlab.com`).

- **Hosting & deploy:** GitHub Pages auto-builds Jekyll on push using `_config.yml` (`jekyll-theme-primer`) and `CNAME`.
- **DNS:** Managed in **Cloudflare** (`agiledesignlab.com` → GitHub Pages apex).
- **Analytics & SEO/GEO:** See `_includes/head-custom.html` (`Organization` + `OfferCatalog` JSON-LD schema + PostHog snippet sharing the `agiledigitalworker.com` project, UTM injection on `mailto:` links, scroll milestones, `details_toggled`, and `/?no_track` self-exclusion).
- **Voice & content:** Strictly **company voice (`"we"`, `Agile Design llc`, `info@agiledigitalworker.com`)** — keep separate from personal-voice `sergey.agiledesignlab.com` and product-only `agiledigitalworker.com`. Copy approved sections verbatim per `_Current/company-website-plan.md`.
- **Strategy & pricing source of truth:** See `C:\Work\Projects\DigitalWorker\Docs\Sales\` (`services-strategy.md`, `sales-messaging.md`, `decisions-justification.md`, `Sales-Logs/channel-state.md`, `Sales-Logs/sales-journal.md`).
