# TurfHub: Sports Turf Booking SPA

A client-side, single-file web application for reserving sports grounds
(cricket, football, badminton, tennis, kabaddi, basketball). It implements a
rule-based dynamic pricing engine, a stateful search-to-checkout flow, and a
responsive UI built with modern CSS. No framework, bundler or runtime
dependencies.

## Architecture

| Concern        | Implementation                                              |
|----------------|-------------------------------------------------------------|
| Rendering      | Imperative DOM manipulation, template-string HTML injection |
| State          | Module-scoped variables (`selectedSport`, `selectedField`)  |
| Styling        | CSS custom properties (design tokens), Grid, Flexbox        |
| Pricing        | Pure functions over time slot, duration and weather         |
| Data layer     | In-memory array (`fieldTemplates`), no persistence          |
| Networking     | None. Fully client-side and simulated                       |
| Assets         | Font Awesome and Google Fonts via CDN                       |

## Features

- **Dynamic pricing engine** with time-of-day multipliers and weather discounts
- **Multi-stage flow:** sport selection, filter form, results grid, checkout modal
- **Live price recalculation** when equipment add-ons are toggled
- **Itemised invoice** covering base rate, duration, add-ons, discount and 10% tax
- **Sport-specific court visualisations** rendered in pure CSS (gradients and pseudo-elements)
- **Player enrolment form** with required name, phone and email, plus optional team name and government ID
- **Client-side validation** (non-empty name, 10+ digit phone, email format)
- **Unique booking ID** generated from `Date.now()`
- **Responsive layout** with breakpoints at 480px, 768px and 900px

## Pricing Model

Hourly rate = `baseRate × timeMultiplier × (1 − weatherDiscount)`

| Condition              | Modifier |
|------------------------|----------|
| 06:00 to 08:59 (early bird) | ×0.8 |
| 09:00 to 16:59 (standard)   | ×1.0 |
| 17:00 to 19:59 (peak)       | ×1.5 |
| 20:00 onwards (night)       | ×1.2 |
| Rainy weather               | −25% |
| Cloudy weather              | −10% |

Total = `(hourlyRate × duration + addOns) × 1.10` (10% tax)

## Project Structure

```
turfhub-sports-booking/
├── index.html    # Markup, styles and script (single file)
└── README.md
```

## Getting Started

Open `index.html` directly in a modern browser, or serve it locally:

```bash
git clone https://github.com/<your-username>/turfhub-sports-booking.git
cd turfhub-sports-booking
python -m http.server 8000
# visit http://localhost:8000
```

## Deployment

Static hosting works out of the box: GitHub Pages, Netlify, Vercel or
Cloudflare Pages. For GitHub Pages, go to
**Settings > Pages > Deploy from branch > `main` / root**.

## Known Limitations

- Field inventory, availability and weather are mocked (`Math.random()` for weather)
- No backend, database or authentication, so bookings are not persisted
- Payment is simulated, with no gateway integration
- SMS and email confirmations are UI text only
- User input is interpolated into `innerHTML` in the confirmation view and
  should be sanitised or switched to `textContent` before any production use

## Roadmap

- [ ] REST API (Node/Express or FastAPI) with PostgreSQL for slot inventory
- [ ] Slot locking and double-booking prevention
- [ ] Payment gateway integration (Razorpay / Stripe) with webhook confirmation
- [ ] Real weather data via OpenWeatherMap
- [ ] SMS/email notifications (Twilio, SendGrid)
- [ ] Admin dashboard for ground owners
- [ ] Migration to a component framework with TypeScript
- [ ] Unit tests for the pricing functions

## License

MIT
