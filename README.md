<p align="center">
  <img src="assets/cover.png" width="100%" alt="Gestiora — Every week, a new story. Privacy-first pregnancy tracking.">
</p>

<h1 align="center">Gestiora</h1>

<p align="center"><strong>Engineering a local-first pregnancy tracker</strong></p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.jecsdev.gestiora">Google Play</a> ·
  <a href="https://gestiora.jecsdev.com/en/">Product website</a> ·
  <a href="https://gestiora.jecsdev.com/en/privacy/">Privacy policy</a> ·
  <a href="https://jecsdev.com/">Jecsdev portfolio</a>
</p>

A user can open Gestiora in a waiting room with no signal, look up a previous consultation and add a follow-up appointment. This scenario illustrates the design constraint behind Gestiora. The phone holds the prenatal history, schedules reminders and serves the learning library. A separate service handles optional paid access.

I built the mobile app with Kotlin Multiplatform, designed its storage and recovery paths, and developed the subscription backend. The Android app is available on Google Play and supports English, Spanish and French. This repository documents the engineering decisions behind the product. The application and service source code are proprietary.

<p align="center">
  <img src="assets/home.webp" width="29%" alt="Pregnancy dashboard with the current week and estimated due date">
  <img src="assets/calendar.webp" width="29%" alt="Local appointment calendar and reminder tabs">
  <img src="assets/library.webp" width="29%" alt="Offline learning library with search and saved articles">
</p>

*Android product screenshots from the [official Gestiora website](https://gestiora.jecsdev.com/en/).*

## What shipped and what is still in progress

| Status | Scope |
| --- | --- |
| Published on Android | Account-free pregnancy tracking, appointments, local reminders, notes, prenatal records, offline articles and favorites, and password-protected backup and restore. |
| Implemented in the mobile project | Premium features include a journal, attachments, statistics and prenatal PDF reports. The website describes these benefits. |
| Commercial activation pending verification | The Android billing integration and entitlement service are implemented. The checked-in service profiles disable checkout. Live purchase availability requires separate verification. |
| iOS development | Shared screens, platform adapters and a simulator build are in place. Physical-device validation and App Store distribution remain open. |
| Future work | The project defers account-based sign-in and cloud synchronization. Users currently control transfers through backup files. |

## System architecture

The mobile app owns the clinical data. The service owns the decision about paid access. This boundary lets a user keep working with local records during a service outage and limits what the service needs to process.

```mermaid
flowchart LR
    UI["Compose screens"] --> VM["ViewModels"]
    VM --> Domain["Use cases and repository contracts"]
    Domain --> Local["Local storage adapters"]
    Local --> Records["Protected prenatal records"]
    Local --> Library["Offline learning library"]
    Domain --> Reminders["Platform notifications"]
    UI --> Billing["Android billing client"]
    Billing <--> Play["Google Play"]
    Billing <--> Service["Entitlement service"]
    Service <--> Play
    Service --> State["Subscription and access state"]
```

### Kotlin Multiplatform strategy

I shared the presentation and domain layers because both platforms need the same pregnancy calculations, form behavior and navigation. For example, a user can start with a last menstrual period, an estimated due date or a clinical dating reference. Shared logic turns those inputs into the timeline the dashboard displays.

Compose Multiplatform renders the screens. ViewModels expose state and invoke use cases. The use cases depend on repository contracts. Koin connects those contracts to platform implementations. Android hosts the shared UI directly. The iOS host links a static Kotlin framework through Xcode.

The platform boundary matters most for storage and notifications. Android combines Room with Android Keystore. The iOS implementation uses Keychain-backed stores. Sharing the contract keeps platform-specific persistence decisions out of the screens, while each platform still needs its own integration tests.

## Local-first data and privacy

### Moving existing records safely

An upgrade that stops halfway through a migration can leave a user with two competing copies of a prenatal history. On Android, I grouped legacy imports into Room transactions. Each transaction writes the protected payloads and records completion together. A retry can skip a completed group. If the destination already contains unexpected data, the importer stops before overwriting it.

The Android app encrypts clinical payloads with AES-GCM using a key held by Android Keystore. Room stores ciphertext. Encrypting collections at the application layer keeps the storage format independent of the UI, at the cost of doing some filtering and aggregation after decryption.

### Recovery across devices

A device-bound key protects local storage but cannot serve as a portable recovery credential. The Android backup format uses a separate password-derived key with Argon2id and authenticated encryption with AES-GCM. The app supports earlier text-only backups and a newer format that includes binary attachments.

```mermaid
flowchart LR
    Source["Local records"] --> Export["Export from Settings"]
    Export --> File["Encrypted backup file"]
    File --> Restore["Restore during initial setup"]
    Restore --> Check["Authenticate and validate"]
    Check -->|Valid| Commit["Transactional local import"]
    Check -->|Invalid| Stop["Reject before import"]
```

The user chooses where to keep the file and must retain the password. Losing the device without a usable backup can mean losing the records. A PDF report is a separate export intended for sharing, so its recipient and storage location matter.

### Offline behavior

The bundled educational catalog supports local search and favorites. Search handles differences in case and accents. Shipping articles with the app makes them available on first use and ties content corrections to app releases.

Reminder scheduling uses local calendar dates and times. A reminder for the previous day must follow the user's calendar even when a daylight saving transition changes the length of that day. Delivery also depends on operating-system permissions and scheduling behavior.

## Subscriptions and entitlements

A purchase records a commercial transaction. An entitlement describes the features a user can access. The Android client uses Google Play Billing for purchases and requests an access decision from the backend. The backend checks purchase state with Google Play and maintains the entitlement lifecycle.

The backend targets Cloudflare Workers with TypeScript and Hono. Cloudflare D1 stores subscription state and durable work for purchase acknowledgment and reconciliation. Persisting work lets the service retry after a transient failure. The domain layer uses adapters for external dependencies, which lets tests exercise billing decisions with simulated responses.

The service handles purchase and access information independently of prenatal records. Core tracking works without an account. Both tiers are ad-free, and the app excludes usage analytics tools. Purchase and online entitlement operations require connectivity.

## Testing and delivery

| Layer | What the tests exercise |
| --- | --- |
| Kotlin host tests | Pregnancy logic, reminder eligibility across time-zone changes, backup round trips, incorrect passwords, modified files and attachment compatibility. |
| Android instrumented tests | Room transaction rollback, repeated imports, database reopening, missing keys and restore behavior after clearing a profile. |
| Backend tests | Vitest exercises the service against an ephemeral D1 database with simulated Google responses. These fixtures cover billing behavior without real purchases. |

GitHub Actions builds Android variants, runs host and emulator tests, and publishes build artifacts and reports. A macOS job links the shared framework and packages an unsigned iOS Simulator app. The backend workflow runs TypeScript checks, lint, tests and production configuration checks.

Android distribution uses a signed release bundle and Google Play. The service has a separate Wrangler deployment process with explicit D1 migrations. Building an artifact and releasing it are separate decisions.

## Production readiness

Google Play lists the Android app publicly. The test suites and workflows describe the engineering checks in place. The remaining release questions are whether the deployed billing configuration supports a complete purchase lifecycle and how the iOS implementation behaves on physical devices. Simulator builds and billing fixtures alone cannot answer those questions.

The central trade-off is recovery. Keeping prenatal history on the device reduces the amount of sensitive data a server must hold and keeps everyday tasks available offline. It also puts responsibility for a usable backup in the user's hands.
