<div align="center">

<img src="docs/banner.jpg" alt="Doctorac — دكتوراك Healthcare Platform Banner" width="100%" />

<br />

# Doctorac | دكتوراك

**All-in-One Arabic (RTL) Healthcare Mobile Application Built with Flutter & Supabase**

[![Flutter](https://img.shields.io/badge/Flutter-3.x%20%7C%20Dart%203.4%2B-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL%20%2B%20Auth%20%2B%20Storage-1A6B54?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)
[![Riverpod](https://img.shields.io/badge/State-Riverpod%202.6-52B79B?style=for-the-badge&logo=dart&logoColor=white)](https://riverpod.dev)
[![OpenStreetMap](https://img.shields.io/badge/Live%20Map-OSM%20%2B%20OSRM-1E88E5?style=for-the-badge&logo=openstreetmap&logoColor=white)](https://www.openstreetmap.org)
[![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-8B0000?style=for-the-badge)](LICENSE)

**Project Author:** Ziad Mohamed Abdo Hamdan  
**Role:** Sole Developer & Project Creator  
**Ownership:** Individual Project Owner (`Copyright © 2026 Ziad Mohamed Abdo Hamdan. All Rights Reserved.`)

</div>

---

## 1. Project Overview

**Doctorac (دكتوراك)** is an Arabic Right-to-Left (RTL) healthcare services mobile application built with **Flutter (Dart 3)**, **Riverpod**, **GoRouter**, **OpenStreetMap + OSRM**, and **Supabase** (`PostgreSQL`, `Auth`, and `Storage`).

Designed around Egyptian governorate and GPS coordinates (covering **all 27 Egyptian governorates** via `EgyptGovernorates`), Doctorac unifies medical service discovery, appointment scheduling, diagnostic preparation & safety guidance, pharmacy medication requests, prescription image uploads, live interactive mapping, and patient profile management in one cohesive mobile experience.

### Purpose & Objectives

- Centralize patient access to **doctors**, **medical laboratories**, **pharmacies**, and **radiology centers** in one RTL Arabic interface.
- Provide location-aware discovery using real device GPS (`geolocator` + `geocoding`) and governorate-based Haversine distance ranking (`EgyptGovernorates.distanceKm`).
- Deliver a shared appointment booking lifecycle (`SelectDateTimeScreen` -> `BookingConfirmationScreen` -> `BookingSuccessScreen` -> `MyBookingsScreen`) backed by PostgreSQL Row Level Security (RLS).
- Offer interactive OpenStreetMap exploration (`flutter_map`) with live GPS tracking and throttled OSRM driving route geometry, plus in-sheet appointment booking and pharmacy checkout.
- Maintain seamless offline/preview usability via `FallbackSeedData` when Supabase environment keys are not configured.

---

## 2. Main Features & Functionality

All capabilities documented below reflect the verified source implementation in `lib/`:

- **Authentication & Onboarding (`lib/features/auth/`):**
  - Animated `SplashScreen` with custom `CustomPainter` 3D medical cross logo (`DoctoracLogo`) checking live session state.
  - Email/password login (`LoginScreen`) with Arabic validation/error translation and Google OAuth PKCE deep linking (`io.doctorac.app://login-callback/`).
  - Full account registration (`SignUpScreen`) capturing name, email, phone, password, and optional GPS-filled address synced to `profiles`.
  - Real-time password strength checklist and update (`ResetPasswordScreen`) via `client.auth.updateUser`.
- **Home Dashboard, Unified Search & Location Engine (`lib/features/home/`, `lib/core/location/`):**
  - Persistent 5-tab `StatefulShellRoute.indexedStack` shell (`Home`, `Live Map`, `My Bookings`, `My Orders`, `Profile`).
  - Governorate picker covering all 27 Egyptian governorates + live GPS detection (`userLocationProvider`).
  - Unified search modal querying loaded doctors, labs/tests, pharmacies, and radiology centers/scans simultaneously.
- **Doctors Discovery & Details (`lib/features/doctors/`):**
  - Searchable directory (`DoctorsListScreen`) across 10 seeded doctors with 6 specialty chips, governorate-first + Haversine sorting.
  - `DoctorDetailsScreen` displaying biography, consultation fee, ratings, available slots, clinic directions via Google Maps (`ExternalLauncher`), and `BookingDraft` handoff.
- **Medical Laboratories (`lib/features/labs/`):**
  - Relational fetch (`.select('*, lab_tests(*)')`) flattening 4 laboratories and 14 lab tests into searchable cards (`LabsListScreen`).
  - `LabDetailsScreen` with dynamic test switching, price updates, `"Before Your Visit"` preparation notes (`prepNotes`), and booking wizard integration.
- **Pharmacies & Prescription Upload (`lib/features/pharmacies/`):**
  - Directory of 5 seeded pharmacies (`PharmaciesListScreen`) with open-now, delivery, search, and Haversine sorting.
  - `PharmacyDetailsScreen` supporting Camera/Gallery prescription capture (`ImagePicker`, `imageQuality: 85`) uploaded to Supabase Storage bucket `prescriptions`, plus a modal text medication order sheet.
  - *Implementation Note:* Pharmacy checkout uses baseline placeholder item charges (`150 + deliveryFee` for prescription uploads and `220 + deliveryFee` for manual text orders) because no per-medicine SKU table exists in the schema.
- **Radiology Centers (`lib/features/radiology/`):**
  - `RadiologyListScreen` with a `ShaderMask` (`BlendMode.dstIn`) MRI hero banner and a 2x2 grid computing lowest prices across MRI, CT, X-Ray, and Ultrasound across 4 seeded centers and 11 scans (falling back to baseline defaults `650`, `450`, `200`, `300` if absent).
  - `RadiologyDetailsScreen` showing scan-specific safety warnings (`safetyNotes`) and scheduling handoff.
- **Unified Appointment Booking (`lib/features/bookings/`):**
  - Shared `SelectDateTimeScreen` (`TableCalendar` in `ar_EG` locale + 3x2 slot grid) handling both new booking forward flow and direct rescheduling (`rescheduleBookingId`).
  - `BookingConfirmationScreen` syncing patient contact info from `profileProvider` with an inline edit dialog and inserting rows into `public.bookings`.
  - `BookingSuccessScreen` displaying generated references (`DRC-`, `LAB-`, `RAD-`), Google Calendar event export (`ExternalLauncher.addAppointmentToCalendar`), and `MyBookingsScreen` Upcoming/Past tabs with cancellation and rescheduling.
- **Live GPS Map, OSRM Routing & Orders (`lib/features/map/`, `lib/features/orders/`):**
  - `NearbyMapScreen` (`flutter_map` + OpenStreetMap tiles) streaming device GPS (`distanceFilter: 5`), throttling OSRM driving route API calls (`12s` cooldown, `10s` HTTP timeout with straight-line Haversine `~28 km/h` fallback), aggregating doctors/pharmacies/hospitals (adding synthetic nearby pins if fewer than 2 real places fall within 5 km), and opening `MapPlaceBottomSheet` for direct in-map appointment booking or product ordering.
  - `MyOrdersScreen` with category filters, 1-tap Reorder (`#ORD-XXXX`), order cancellation (`isCancellable` for `on_the_way` and `processing`), and modal tracking/lab-result sheets. (*Implementation Note:* `_showTrackingSheet` and `_showLabResultSheet` display static sample timeline steps and blood marker values for UI preview.)
- **User Profile (`lib/features/profile/`):**
  - View/edit user profile details synced with PostgreSQL `public.profiles`, upload profile avatars from Camera/Gallery to Supabase Storage bucket `avatars`, trigger GPS address lookup, and invalidate cached Riverpod state cleanly on sign-out.

---

## 3. Technologies & Frameworks Used

Verified from [`pubspec.yaml`](pubspec.yaml), [`supabase_schema.sql`](supabase_schema.sql), and [`android/app/build.gradle.kts`](android/app/build.gradle.kts):

| Layer | Technology / Library | Purpose |
| :--- | :--- | :--- |
| **Framework & Language** | Flutter & Dart (`>=3.4.0 <4.0.0`), Material 3 (`ar_EG` RTL) | Cross-platform mobile UI (`uses-material-design: true`) |
| **State Management** | `flutter_riverpod` `^2.6.1` | `FutureProvider`, `AsyncNotifierProvider`, `NotifierProvider`, `StateNotifierProvider` |
| **Routing** | `go_router` `^14.6.2` | Declarative routes + 5-tab `StatefulShellRoute.indexedStack` |
| **Backend & Database** | `supabase_flutter` `^2.8.1` (PostgreSQL + Auth PKCE + Storage) | 9 RLS-protected tables, triggers (`handle_new_user`), 3 Storage buckets |
| **Maps, GPS & Routing** | `flutter_map` `^7.0.2`, `latlong2` `^0.9.1`, `geolocator` `^14.0.0`, `geocoding` `^4.0.0`, `http` `^1.2.2` | OpenStreetMap rendering, live GPS stream, geocoding, OSRM route queries |
| **UI & Media Utilities** | `google_fonts` `^6.2.1` (`Cairo` & `Poppins`), `cached_network_image` `^3.4.1`, `shimmer` `^3.0.0`, `table_calendar` `^3.2.0`, `image_picker` `^1.1.2`, `url_launcher` `^6.3.1`, `intl` `^0.20.3` | Typography, image caching, skeleton loaders, Arabic calendar, camera/gallery upload, external intents |
| **Linting & Android** | `flutter_lints` `^5.0.0`, Kotlin DSL Gradle (`io.doctorac.doctorac`, Java 17) | Static lint rules ([`analysis_options.yaml`](analysis_options.yaml)) & Android manifest permissions |

---

## 4. Architecture & Folder Structure

Doctorac follows a **Feature-First Clean Architecture** layout separating `domain` models, `data` repositories/services, and `presentation` providers/screens inside each feature module under `lib/features/`, supported by shared infrastructure in `lib/core/`:

```text
doctorac-1.0.0/
├── .env.example                            # Environment variable template (SUPABASE_URL, SUPABASE_ANON_KEY)
├── .gitignore                              # Excludes build outputs, IDE files, keys, .env, and local archives
├── LICENSE                                 # Proprietary Copyright — All Rights Reserved
├── README.md                               # Project documentation & sole developer attribution
├── analysis_options.yaml                   # Dart static analysis & lint configuration
├── pubspec.yaml                            # Flutter dependencies & asset manifest
├── supabase_schema.sql                     # 9 PostgreSQL tables, RLS policies, Storage buckets & triggers
├── supabase_seed.sql                       # Seed catalog (10 doctors, 4 labs/14 tests, 5 pharmacies, 4 radiology/11 scans)
├── assets/
│   └── images/
│       ├── app_icon.png                    # Application icon asset
│       └── mri_banner.jpg                  # MRI hero image used in Radiology list
├── docs/
│   ├── banner.jpg                          # Repository showcase banner
│   └── screenshots/                        # 19 UI screenshots (01-splash.png .. 19-profile.png)
├── android/                                # Android Gradle Kotlin DSL configuration & AndroidManifest.xml
├── Mobile_Application_Documentation_Package/ # Preserved academic submission PDFs, presentations & UML diagrams
└── lib/
    ├── main.dart                           # Portrait lock, overlay styling, ar_EG locale init, Supabase init, ProviderScope
    ├── app.dart                            # MaterialApp.router + forced Directionality(rtl) + AppTheme.lightTheme
    ├── core/
    │   ├── config/supabase_config.dart     # PKCE Supabase config via --dart-define placeholders
    │   ├── data/fallback_seed_data.dart    # Local fallback mirror of seed SQL data for offline preview
    │   ├── location/                       # EgyptGovernorates (27 governorates + Haversine) & userLocationProvider
    │   ├── router/app_router.dart          # Complete GoRouter configuration & 5-tab ShellRoute
    │   ├── theme/                          # AppColors & AppTheme design tokens
    │   ├── utils/                          # ArabicDateFormatter & ExternalLauncher (Maps / Calendar / Support)
    │   └── widgets/                        # Shared UI kit (DoctoracLogo CustomPainter, headers, buttons, shimmer boxes)
    └── features/                           # 10 feature slices (domain / data / presentation)
        ├── auth/                           # Splash, Login, SignUp, Reset Password
        ├── bookings/                       # Select Date/Time, Confirmation, Success, My Bookings
        ├── doctors/                        # Doctors List & Doctor Details
        ├── home/                           # Home Dashboard, Global Unified Search & Location Picker
        ├── labs/                           # Labs Directory & Lab Details
        ├── map/                            # Live NearbyMapScreen, OSRM Routing & MapPlaceBottomSheet
        ├── orders/                         # My Orders, Reorder, Cancel & Tracking/Lab preview sheets
        ├── pharmacies/                     # Pharmacies Directory & Prescription Upload / Medicine Orders
        ├── profile/                        # Profile View/Edit & Avatar Storage Upload
        └── radiology/                      # Radiology List (MRI Banner) & Radiology Details
```

### Database Overview (`supabase_schema.sql`)

- **Public Catalog Tables (`SELECT` enabled under RLS):** `doctors`, `labs`, `lab_tests`, `pharmacies`, `radiology_centers`, `radiology_scans`.
- **User-Scoped Tables (`auth.uid() = user_id` RLS):** `profiles`, `bookings`, `orders`.
- **Database Triggers & Functions:** `handle_new_user()`, `touch_updated_at()`, and `seed_demo_activity_for_user()`.
- **Supabase Storage Buckets:** `avatars`, `prescriptions`, and `lab_results`.

---

## 5. Installation, Configuration & Running Locally

### Prerequisites

- **Flutter SDK** compatible with **Dart SDK `>=3.4.0 <4.0.0`**
- **Android SDK / Android Studio** (configured for Java 17 and Gradle Kotlin DSL in `android/app/build.gradle.kts`)
- A **Supabase** project (optional — without credentials, Doctorac runs in interactive preview mode backed by `FallbackSeedData`)

### Installation

```bash
git clone https://github.com/ziad6mohamed666-ops/doctorac-1.0.0.git
cd doctorac-1.0.0
flutter pub get
```

### Backend & Environment Variables Setup

1. Create a Supabase project and run [`supabase_schema.sql`](supabase_schema.sql) followed by [`supabase_seed.sql`](supabase_seed.sql) in the **Supabase SQL Editor**.
2. In **Authentication -> Providers**, enable Email/Password and Google OAuth, and add `io.doctorac.app://login-callback/` under **Authentication -> URL Configuration -> Redirect URLs**.
3. Copy [`.env.example`](.env.example) to `.env` (already gitignored) and supply your project values:

```env
SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
```

### Run Locally

```bash
# Option A: Load from your local .env file
flutter run --dart-define-from-file=.env

# Option B: Pass compile-time defines directly
flutter run \
  --dart-define=SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co \
  --dart-define=SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY

# Option C: Launch offline preview mode (uses local FallbackSeedData)
flutter run
```

### Build for Release

```bash
flutter analyze
flutter build apk --release --dart-define-from-file=.env
```

> **Note on Android Release Signing:** `android/app/build.gradle.kts` currently sets `signingConfig = signingConfigs.getByName("debug")` inside `buildTypes.release`. Before distributing a store release, configure `android/key.properties` (excluded in `.gitignore`) and release signing credentials.

---

## 6. Application Screenshots

Actual captured screens stored in [`docs/screenshots/`](docs/screenshots):

### Onboarding & Authentication

| Splash (`01-splash.png`) | Login (`02-login.png`) | Sign Up (`03-signup.png`) | Reset Password (`04-reset-password.png`) |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/01-splash.png" width="190" alt="Splash Screen" /> | <img src="docs/screenshots/02-login.png" width="190" alt="Login Screen" /> | <img src="docs/screenshots/03-signup.png" width="190" alt="Sign Up Screen" /> | <img src="docs/screenshots/04-reset-password.png" width="190" alt="Reset Password Screen" /> |

### Main Shell Tabs & Profile

| Home (`05-home.png`) | My Bookings (`11-my-bookings.png`) | My Orders (`18-my-orders.png`) | Profile (`19-profile.png`) |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/05-home.png" width="190" alt="Home Screen" /> | <img src="docs/screenshots/11-my-bookings.png" width="190" alt="My Bookings Screen" /> | <img src="docs/screenshots/18-my-orders.png" width="190" alt="My Orders Screen" /> | <img src="docs/screenshots/19-profile.png" width="190" alt="Profile Screen" /> |

> *Note: `NearbyMapScreen` (`/map`) does not currently have a captured image in `docs/screenshots/`.*

### Doctors & End-to-End Booking Flow

| Doctors List | Doctor Details | Select Date & Time | Booking Confirmation | Booking Success |
| :---: | :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/06-doctors-list.png" width="155" alt="Doctors List" /> | <img src="docs/screenshots/07-doctor-details.png" width="155" alt="Doctor Details" /> | <img src="docs/screenshots/08-select-date-time.png" width="155" alt="Select Date Time" /> | <img src="docs/screenshots/09-booking-confirmation.png" width="155" alt="Booking Confirmation" /> | <img src="docs/screenshots/10-booking-success.png" width="155" alt="Booking Success" /> |

### Labs, Pharmacies & Radiology

| Labs List | Lab Details | Pharmacies List | Pharmacy Details | Radiology List | Radiology Details |
| :---: | :---: | :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/12-labs-list.png" width="135" alt="Labs List" /> | <img src="docs/screenshots/13-lab-details.png" width="135" alt="Lab Details" /> | <img src="docs/screenshots/14-pharmacies-list.png" width="135" alt="Pharmacies List" /> | <img src="docs/screenshots/15-pharmacy-details.png" width="135" alt="Pharmacy Details" /> | <img src="docs/screenshots/16-radiology-list.png" width="135" alt="Radiology List" /> | <img src="docs/screenshots/17-radiology-details.png" width="135" alt="Radiology Details" /> |

---

## 7. About the Developer

**Project Author:** Ziad Mohamed Abdo Hamdan  
**Role:** Sole Developer & Project Creator  

**Doctorac (دكتوراك)** was individually designed, architected, implemented, configured, and documented by **Ziad Mohamed Abdo Hamdan** as the sole developer and exclusive owner of the software, responsible for its Flutter UI architecture, Riverpod state management, GoRouter navigation, Supabase PostgreSQL schema and storage integration, OpenStreetMap/OSRM routing integration, and repository maintenance.

### Academic Documentation Note

The folder [`Mobile_Application_Documentation_Package/`](Mobile_Application_Documentation_Package) preserves academic documentation, architecture diagrams, and presentation materials prepared for university coursework evaluation. Any module division schedules inside those academic submission files represent hypothetical academic role breakdowns only and do not represent multiple authors of this software. The software implementation and all intellectual property belong solely to **Ziad Mohamed Abdo Hamdan**.

---

## 8. Copyright & Usage Restrictions

**Copyright © 2026 Ziad Mohamed Abdo Hamdan. All Rights Reserved.**

See [`LICENSE`](LICENSE) for full terms.

- This repository is **publicly visible** on GitHub solely for viewing, code inspection, and evaluation.
- **No open-source license** (such as MIT, Apache, GPL, or BSD) is granted.
- You may **NOT** copy, clone for redistribution, modify, publish, distribute, sublicense, create derivative works from, or commercially use this codebase, its UI assets, database schemas, or documentation without **explicit prior written permission from Ziad Mohamed Abdo Hamdan**.
