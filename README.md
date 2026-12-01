# cartwheel.fit

The landing page for [Cartwheel](https://cartwheel.fit): one static HTML page with its fonts and images. No build step and no dependencies.

## Preview

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish

Actions → **Publish** → Run workflow, on `main`. Pushing never publishes.

One-time setup: Settings → Pages → Source: **GitHub Actions**, then Custom domain `cartwheel.fit` with **Enforce HTTPS** on.

## The two links that change

Both live in the `window.CARTWHEEL` block at the top of `index.html`:

- `appOrigin`: where the web app lives (`https://app.cartwheel.fit`). Sign up, Sign in, Privacy and Support point at it. The page's own `href`s carry the same value so it works with scripts off, so update both.
- `appStoreUrl`: the App Store listing. Empty, the App Store links read "App Store, coming soon" and go nowhere; an `https://` URL turns them into links. The two App Store `href`s in the page carry the same URL so they work with scripts off, so update both.

## Keeping it honest

- It stays short: six sections, each a heading and a few lines. The app's screens do most of the explaining.
- It looks like the app: the same colour tokens in dark and light, the same type, radius and spacing (kata `src/app/globals.css`, `docs/design-system.md`). Dark is the default; a device set to light gets the app's light theme. The switch at the top right picks one theme for that browser and remembers it; without JavaScript it is hidden and the page follows the device.
- Every feature it shows is one the app has today.
- The cartwheel above the last call to sign up is the app's own (kata AND-1403: `ios/Kata/Domain/CartwheelTumble.swift` and `CartwheelTumbleView.swift`), ported to a canvas with the same keyframes and numbers. If the app's changes, port it again rather than tuning it here. It plays once when it scrolls into view; with reduced motion it shows the landed pose, and without JavaScript it is not shown.
- The screens in `img/` are real captures from the iOS app, signed in to a throwaway local test account, in both themes (`*-dark.webp`, `*-light.webp`, 720px wide). Retake them when the screens change.
- The phone beside "Then ask your AI." is not a capture. It is the iOS app's screens redrawn in HTML at about 0.78 of their size, with example data, so a visitor can tap through them. Each screen copies a file in `ios/Kata`: Home and its routine sheet (`HomeView.swift`, `RoutineViews.swift`), the workout and the drawer pill (`ActiveWorkoutView+SetRows.swift`, `SessionHeaderViews.swift`, `DrawerPill.swift`), Plan and the block (`ContextView.swift`, `PlanSections.swift`, `BlockScreenViews.swift`, `BlockTimeAwayViews.swift`), Library and an exercise (`ExercisesView.swift`, `ExerciseDetailView.swift`), History (`HistoryViews.swift`), and the colours (`KataTheme.swift`). Labels, order and formats (`7d`, `Up next`, `52:00`, `120 kg × 5`) are the app's. When one of those files changes what it shows, change the phone to match. Controls the demo does not run (Edit, search, Remove, End this block) are drawn but do nothing.
- The example chat beside it streams in once, the first time it scrolls into view, the way an AI answer arrives. The chips replay it with another question. With reduced motion it shows the finished answer at once; without JavaScript the chips are hidden and the hotel-gym example shows in full. Its dates and numbers match the phone's (today is Wednesday Dec 2, week 3 of a 6-week block).

## Licences

Geist, Geist Mono and Shippori Mincho are under the SIL Open Font License; see `fonts/`. The Cartwheel name, mark and screens are not licensed for reuse.
