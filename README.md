# Sokkai · Design reconsidered

Interactive prototype of the Sokkai app, with 13 colour themes, 10 type options and 2 icon sets.

Open `index.html` to tap through the app inside a phone frame, or switch to "All screens" to see every screen grouped by flow. Switching theme, type or icons keeps you on the same screen, and your choices are remembered.

## What's in this version

- **Colour themes (13):** the five Figma themes (Lavender, Mint, Rose, Terracotta, Indigo), five softer versions (Soft lilac, Sage, Blush, Clay, Dusk) and three new directions (Lagoon, Plum and peach, Olive grove)
- **Type options (10):** Jost (current), DM Sans, Plus Jakarta Sans, Fraunces + Figtree, Nunito, SF Pro, Roboto, Inter, Open Sans and Noto Sans. SF Pro is not on Google Fonts, so it only shows on Apple devices and falls back to the system font elsewhere. The Kai logo and the Sokkai wordmark follow the chosen font too
- **App colour setting:** Rose is the default theme. The Settings screen has an App colour row where the user can switch between Rose, Lavender and Sage
- **Logo:** two-layer bubble (lighter back blob, rounder front shape, same-colour dot) with a dark wordmark. Used on splash, welcome, Health centre, setup markers, loaders, Subscription and the Brand page app icon. The splash screen has a plain white background
- **Icons switch:** the botanical icon set or the Sokkai app icon set
- **Home A · Today:** the client's agreed Today page, with Mood, Move and Nourish cards, plus the after-check-in state and the full daily check-in
- **Move, Nourish and Health:** the client's agreed pages, rebuilt in the botanical design system (Jost light headlines, outlined cards, accent hero cards, pill buttons), with logging, skipping, water, recipe filters, the cycle ring, calendar and an Insights tab
- **Home B · Your week:** a week view with a day strip, Kai score and "For you today"
- **Bottom bar and Kai:** the client's Move, Nourish and Health icons, the leaf Today icon from the Icon kit, and the client's Kai blob
- **Logos:** the Sokkai bubble logo on the splash, Welcome, Health cycle and Brand page; the flower stays in the corner of Sign in and Create account
- **Welcome button:** "Start feeling your best"
- **Real photos** for workouts, meals and mood, and a **workout player** with an exercise video area

## Structure

- `index.html`: prototype shell, screen list and the theme, type and icon switchers
- `screens/`: one HTML file per screen per theme, for example `Today-lavender.html`
- `img/`: photos used by the screens

The photos are placeholders for the prototype. Use licensed photography and real exercise clips before launch.
