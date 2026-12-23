# ♻️ Waste to Value

### *One factory's waste is another factory's raw material.*

A frontend prototype of an industrial circular-economy marketplace: factories list their by-products instead of paying to dump them, and manufacturers buy those materials instead of paying full price for virgin stock. Same material, two problems solved.

**▶️ Live demo:** https://Keshav-Dhoopar.github.io/waste-to-value-prototype

> **Honest label:** this is a **frontend-only prototype** built for demonstration and learning. There is no backend, no database, and no real authentication — every user, listing, requirement, and order is mock data held in React state. Refresh the page and the world resets. That's deliberate: the goal was to prototype the product flow end to end, not to run a real marketplace (yet).

---

## The problem

Industrial by-products — plastic offcuts, scrap metal, textile waste — are routinely landfilled at a cost to the producer, while other manufacturers pay premium prices for raw materials that are chemically almost identical. The missing piece isn't supply or demand; it's a matchmaker. Waste to Value prototypes that matchmaker.

## Try the flow (2 minutes)

Pick a role on the login screen — login is simulated, so any email/password works for Provider and Buyer (the demo admin password is shown on the login form itself: `admin123`).

1. **As a Waste Provider** — see your listings and sold count, then publish a new listing (material, quantity, price per unit, location).
2. **As a Buyer** — search the marketplace by material, hit **Request** on a listing, and watch it flip to *Sold* while a *Pending* order is created. Then post a **material requirement** (volume, target price, quality specs) so providers can find you.
3. **As Admin** — get the platform-wide view: total listings, active requirements, order volume in dollars, recent activity, and a disputes/alerts panel.

Because all three roles share the same in-memory state, actions in one role are visible when you switch to another — list something as a provider, then go buy it as a buyer.

## What's actually in here

- **Three role-based dashboards** (Provider / Buyer / Admin) behind role-guarded routes, with a role-aware sidebar
- **Simulated multi-role login**, including a mock "Continue with Google" path for non-admin roles
- **Marketplace** with live search over available listings, showing quantity, location, and price per unit
- **Listing creation** for providers, seeded with sample materials (HDPE plastic, scrap steel, textile waste)
- **Purchase request flow** — confirm, create a pending order, mark the listing sold
- **Material requirements ("surveys")** — buyers post what they need monthly, at what price, and to what quality spec
- **Admin overview** with aggregate stats computed from the shared state
- **Landing + Learn More pages** explaining the circular-economy pitch for each side of the market
- Dark, glass-panel UI with Lucide icons

## Tech stack

| Layer | Choice |
|---|---|
| Framework | React 19 + Vite 8 |
| Routing | React Router 7 (`HashRouter`, so it works on GitHub Pages) |
| State | React Context API — `AuthContext` + `AppContext`, seeded from `src/data/mockData.js` |
| Icons | lucide-react |
| Styling | Hand-written CSS (per-component stylesheets, CSS variables) |
| Deployment | GitHub Pages (`gh-pages`) |

`recharts` is in `package.json` but not used yet — it's earmarked for the analytics views in the roadmap below.

## Project structure

```
src/
├── App.jsx                  # Routes + role-guarded route wrapper
├── contexts/
│   ├── AuthContext.jsx      # Simulated login/logout, current user
│   └── AppContext.jsx       # Listings, requirements, orders (in-memory)
├── data/
│   └── mockData.js          # Seed users, listings, surveys, orders
├── components/              # Navbar, Sidebar, Card
└── pages/
    ├── Home.jsx             # Landing page
    ├── LearnMore.jsx        # Mission / value proposition
    ├── Login.jsx            # Role picker + simulated sign-in
    ├── ProviderDashboard.jsx
    ├── BuyerDashboard.jsx   # Marketplace + search + request flow
    ├── Surveys.jsx          # Buyer material requirements
    └── AdminDashboard.jsx   # Platform overview
```

## Run it locally

```bash
git clone https://github.com/Keshav-Dhoopar/waste-to-value-prototype.git
cd waste-to-value-prototype
npm install
npm run dev
```

Then open the URL Vite prints (usually `http://localhost:5173`).

Other scripts: `npm run build` (production build), `npm run preview`, `npm run lint`, `npm run deploy` (build + publish to GitHub Pages).

## Limitations (known and owned)

- **No persistence** — state lives in memory only; a refresh restores the seed data. (An earlier version of this README claimed localStorage; the code never actually used it.)
- **No real auth or security** — passwords aren't checked for Provider/Buyer, and the admin password is a hardcoded demo value. Never reuse this pattern in production.
- **No matching algorithm yet** — the landing page describes algorithmic matching; today, matching is a human searching the marketplace and posting requirements.
- **Order lifecycle stops at "Pending"** — there's no approve/ship/deliver flow, and the buyer's Orders page is a placeholder. The admin panel is read-only (no approve/reject actions yet).
- **The Messages sidebar link** points to a route that doesn't exist yet.
- Listing images are hot-linked stock photos, and new listings all share one placeholder image.

## Roadmap

1. Real backend + database (Node.js or Firebase) with proper authentication and per-user data
2. Full order lifecycle: request → approved → shipped → delivered, with an orders page for both sides
3. Admin moderation actions (approve/reject listings, resolve disputes)
4. Smarter matching between listings and buyer requirements, plus filters by material, location, and price
5. Analytics charts (that's what `recharts` is waiting for) — volumes diverted from landfill, by material
6. Messaging between providers and buyers

## What I learned building this

Designing one shared state model that three different roles read and write from — and keeping the UI honest about what's simulated. Role-guarded routing, context-based state without a state library, and deploying a SPA to GitHub Pages (hello, `HashRouter`) were the practical lessons; the bigger one was scoping a prototype so the *flow* can be judged before any backend exists.

## Author

**Keshav Dhoopar** — BTech, AI & Data Science

## Licence

MIT — see [LICENSE](LICENSE).
