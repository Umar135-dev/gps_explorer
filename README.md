# GPS Explorer (Android)

A travel and navigation app for Android. The product vision is to find the user's current location and the shortest route to where they want to go, together with tools such as an Earth map, Street View, nearby and famous places, a GPS camera, a compass and a parking reminder.

## Project status

This project is **in active development**. The app foundation is built and working. The map and location features are planned.

### Implemented

- **Navigation**: single-activity structure with Home, Planner and Tools fragments, a custom bottom navigation bar, back-stack handling (Back returns to Home before exiting) and state restoration after rotation
- **Splash screen** (Android Splash Screen API) with animation
- **Onboarding**: four steps (feature selection, experience level, how the user found the app, completion) with an animated segmented progress bar. Answers are saved in SharedPreferences and onboarding is shown only on first launch
- **Language switching** for English, Spanish, French, German, Arabic, Portuguese and Hindi, with a searchable list and native language names, applied app-wide through `AppCompatDelegate.setApplicationLocales`
- **Monetization screens**: subscription paywall (3-day trial, yearly plan, trial reminder toggle), gift and offer flow with an "Are you sure?" bottom sheet, and a lifetime purchase screen
- **Billing abstraction**: `BillingService` and `BillingListener` interfaces with a `FakeBillingManager` for testing, and a `Premium` helper. This is a **test implementation, not live Google Play Billing**
- **Settings**: notification preference, feedback by email, rate the app with a web fallback, share the app, policy links and dynamic version display
- Edge-to-edge UI, Material Components, view animations and a custom `SquareImageView`

### Planned

- [ ] Live location access and runtime permission flow
- [ ] Shortest-route Route Finder
- [ ] Earth / Live map and Street View
- [ ] Nearby and Famous Places
- [ ] GPS Camera, Compass and Parking Reminder
- [ ] AI trip planner and assistant
- [ ] Google Play Billing integration

## Tech Stack

| Area | Technology |
|------|------------|
| Language | Kotlin |
| UI | XML layouts, Material Components (MaterialSwitch, BottomSheetDialog), RecyclerView, Fragments |
| Local data | SharedPreferences |
| Other | AndroidX AppCompat, Core Splashscreen, ObjectAnimator and OvershootInterpolator animations |
| SDK | minSdk 24, targetSdk 37 |

## Project Structure

```
app/src/main/java/com/example/gps_explorer/
 ├── Splash / Onboarding*      launch and first-run flow
 ├── MainActivity, Home/Planner/Tools fragments
 ├── LanguageActivity          localization
 ├── Premium*, Offer, Gift, Lifetime, Pro activities    monetization UI
 ├── BillingService, FakeBillingManager, Premium        billing abstraction
 └── SettingsActivity
```

## Getting Started

1. Clone the repo and open it in **Android Studio**.
2. Run on a device or emulator (API 24+).

Placeholders to replace before release: the support email and privacy policy URL in `SettingsActivity`.

## Author

**Muhammad Umar** – Android Developer
[LinkedIn](https://linkedin.com/in/muhammad-umar-009048267) · umarajmal162@gmail.com
