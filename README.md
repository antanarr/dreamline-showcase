# Dreamline

**[Dreamline on the App Store](https://apps.apple.com/us/app/dreamline-dream-journal/id6754887729)** · an iPhone and Apple Watch app for dream journaling, personal daily readings and sleep insights

I designed and built Dreamline, covering the native apps, the Firebase backend and the AI layer. The code is private because it runs a live App Store product.

<p>
  <img src="images/01-today.jpg" width="200" alt="Today screen">
  <img src="images/02-journal.jpg" width="200" alt="Dream journal">
  <img src="images/07-dream-reading.jpg" width="200" alt="Dream reading">
  <img src="images/06-body-readiness.jpg" width="200" alt="Body readiness from Apple Health">
</p>

## What it does

People write or record a dream, even a fragment, and get a reading they can come back to as their perspective changes. Dreamline tracks recurring symbols across entries, writes a daily reading about work, relationships and everyday decisions, and includes a birth chart, relationship insights and longer optional reports. With permission, it reads sleep, heart rate and heart rate variability from Apple Health and turns them into a readiness view. The Apple Watch app and widgets carry the daily view to the wrist and home screen.

## How it fits together

```mermaid
flowchart LR
  subgraph Apple["Apple devices"]
    iOS[iPhone app<br/>SwiftUI]
    Watch[Watch app<br/>and complications]
    Widgets[Widgets]
    HK[(Apple Health<br/>opt-in)]
  end
  subgraph Firebase
    AC[App Check]
    Fn[Cloud Functions<br/>TypeScript]
    Policy[Model policy<br/>and usage gate]
    Cache[(AI cache<br/>and locks)]
    FS[(Firestore)]
  end
  LLM[Language model API]
  SK[StoreKit<br/>subscriptions]
  HK --> iOS
  Watch <--> iOS
  iOS --> Widgets
  iOS -->|callable request| AC --> Fn
  Fn --> Policy --> Cache --> LLM
  LLM -->|schema-validated output| Fn --> FS
  SK --> iOS
  SK -->|server reconciliation| Fn
```

The apps are about 144,000 lines of Swift across iPhone, Watch and widget targets, and the backend is about 130,000 lines of TypeScript on Firebase Cloud Functions, with nearly 300 test files between them.

## The AI layer

**The server chooses the model.** Every AI feature, from dream interpretation and follow-up chat to the daily reading and longer reports, is a named endpoint. One server-side policy function resolves the model for every endpoint and checks it against an allowlist. The app never sends a model name, so a modified client can't choose its own model. Callable endpoints require App Check, and the server reconciles App Store subscriptions itself, so tier limits don't depend on what the client claims.

**Budgets are enforced in a transaction.** Each endpoint has per-tier limits over day, week, month, year or lifetime windows, and limits can combine, such as three interpretations in total on the free tier with a separate daily cap. A Firestore transaction checks and records usage in one step, so simultaneous requests can't slip past a limit.

**Identical work runs once.** Results are cached by a hash of their inputs, and a short lease lock makes concurrent requests for the same reading wait for the first one, so the same reading is never paid for twice.

**Structured output, validated.** Readings come back as JSON that has to match a schema before it's saved or shown, and a response that doesn't match is rejected. The schema also keeps the model's observations of the dream separate from its interpretation.

**Prompts are evaluated on fixed fictional dreams.** An evaluation script runs the interpretation and follow-up prompts on fictional dreams and records the model, latency, token usage, finish reason and a SHA-256 of the exact prompt version, and each saved reading stores its prompt version. A separate script estimates AI cost per feature.

## Privacy

Apple Health access is optional, and Dreamline prefers derived scores and summaries to raw biometric data. AI narrative features require explicit consent. A single ownership contract lists the Firestore paths that hold each user's data, and an audit script checks that the data export and account deletion code covers every one of them.

<p>
  <img src="images/08-chart.jpg" width="200" alt="Birth chart">
  <img src="images/03-rhythm.jpg" width="200" alt="Rhythm view">
</p>

## Stack

Swift, SwiftUI, WidgetKit, WatchKit, WatchConnectivity, HealthKit, StoreKit · TypeScript, Firebase Cloud Functions, Firestore, Firebase Auth, App Check, Zod · Fastlane

---

Built by [Anthony Anarr, DMSc, PA](https://github.com/antanarr)
