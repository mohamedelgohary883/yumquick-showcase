# 🍔 YumQuick — Food Delivery App

A complete food-delivery app UI built with Flutter from a Figma design: 38 screens covering browsing, cart, checkout, orders, favorites, and profile, with local persistence throughout. UI-complete and fully navigable; data is local (no backend yet).

![YumQuick collage](assets/collage.jpg)

- **▶️ Live demo:** https://yumquick-three.vercel.app
- **📱 Download APK:** https://drive.google.com/file/d/10dCwwDXy6zv7dAPdqhK7HCimjxz38ONW/view?usp=drivesdk
- **👤 Developer:** [Mohamed Elgohary](https://github.com/mohamedelgohary883) — Flutter Developer

## ✨ Features

- **38 screens**: onboarding, auth flows, home, categories, restaurant/menu browsing, product details, cart, checkout, payment, order tracking, favorites, profile, and settings
- **Working cart** with quantities, totals, and promo handling, persisted locally
- **Favorites, orders, and profile** stored on-device, surviving app restarts
- **Implemented from a Figma design** — spacing, colors, and components matched to the design file
- **Phone-width frame on wide screens** so the web demo presents like the mobile app
- Clean, consistent design system with reusable components

## 🛠️ Tech Stack

| Technology | Why |
|---|---|
| **Flutter / Dart** | One codebase for Android and the web demo |
| **Cubit (flutter_bloc)** | Predictable state for cart, favorites, orders, and auth flows |
| **GoRouter** | Declarative navigation across 38 screens |
| **GetIt** | Dependency injection wiring repositories and cubits |
| **Local persistence** | Cart/favorites/orders/profile stored on-device; no backend dependency |

## 🏗️ Architecture

Feature-first structure with Cubit state management. Screens talk to cubits; cubits talk to repositories; repositories own local persistence. The data layer is deliberately isolated so a real API can replace the local catalogue without touching the UI.

```mermaid
flowchart TD
    subgraph Presentation
        Screens[38 screens & widgets]
    end
    subgraph Logic
        Cubits[Cubits: cart, favorites,<br/>orders, profile, auth]
    end
    subgraph Data
        Repos[Repositories]
        Local[Local persistence]
        Catalogue[Local catalogue data]
    end
    Screens --> Cubits
    Cubits --> Repos
    Repos --> Local
    Repos --> Catalogue
```

### Project structure

```
lib/
├── core/          # theme, routing, DI, shared widgets
└── features/      # auth, home, menu, cart, checkout,
                   # orders, favorites, profile, settings
```

*(Structure summarized; the source repository is private — see below.)*

## 💡 Key Technical Decisions

**1. Design fidelity from Figma.**
The app was implemented from a Figma design file, matching layout, spacing, and component states screen by screen across all 38 screens, rather than approximating the look.

**2. Local-first data with a replaceable data layer.**
Cart, favorites, orders, and profile persist locally so every flow works end-to-end with no backend. Repositories isolate persistence, so connecting a real API later means swapping data sources, not rewriting screens.

**3. Small files, clean analysis.**
Hand-written Dart files are kept under 200 lines by extracting widgets, keeping a 38-screen app navigable and reviewable.

**4. Honest scope.**
This is a UI-complete product build: every screen and flow works with local data. Payments, live restaurant data, and order dispatch require a backend and are intentionally out of scope for this version.

## ✅ Quality

- **20 automated tests** and static analysis clean (`flutter analyze`)
- Release APK built and published for direct install
- Web demo auto-deploys from the main branch

## 📸 Screenshots

| Home | Promo | Drinks | Menu |
|---|---|---|---|
| ![Home](assets/home.png) | ![Promo](assets/promo.png) | ![Drinks](assets/drinks.png) | ![Menu](assets/menu.png) |

| Payment | | | |
|---|---|---|---|
| ![Payment](assets/payment.png) | | | |

## 🔒 About the source code

The source code is kept in a **private repository** to protect the work. This page documents the architecture, structure, and decisions behind it. I am happy to grant temporary read access for evaluation, or walk through the code live in an interview.

**Contact:** mohamedelgohary883@gmail.com · https://github.com/mohamedelgohary883
