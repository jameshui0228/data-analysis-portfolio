# Daily Friends | Fact-Grounded AI Persona Social App (iOS & Web)

[한국어](daily-friends.ko.md) | **English**

**Role:** AI Pipeline, Backend/DB, and iOS/Web Feature Lead (3-Person Startup Team)<br>
**Format:** 3-person team startup product & AI-assisted full-stack engineering (`Oct 2026 – Present`)<br>
**Live Web Service:** [daily-friends-web.vercel.app](https://daily-friends-web.vercel.app)<br>
**iOS Distribution:** TestFlight internal beta (`1.0.0`, build 8 — App Store Connect processed `VALID`)

![Daily Friends Service Overview Banner](../assets/daily-friends/hero-og-card.png)

## Problem & Motivation

Photo-first social apps create profile fatigue before two people ever discover shared tastes, while unconstrained persona chatbots frequently hallucinate personal facts, invent feelings, or leak private context.

**Daily Friends** introduces a pixel-avatar social flow where users build a structured taste notebook and speak with each other's **fact-grounded AI persona**—opening 1:1 human chat only after both sides complete AI conversations and explicitly opt in. Because the operating repository contains team code, OAuth/infrastructure configuration, internal research drafts, and live member data, the repository itself remains private while this case study documents the shareable architecture, AI grounding design, privacy audit, multi-platform delivery, and automated test verification.

## Product Previews (Synthetic / Test Profile Data)

| Conversational LLM Memory Extraction & Speech Profiling | Pixel MyRoom & 6-Category Taste Board |
| :---: | :---: |
| <img src="../assets/daily-friends/synchro-memory-extraction.png" alt="Synchro conversational memory extraction view" width="320" /> | <img src="../assets/daily-friends/myroom-taste-board.png" alt="MyRoom structured taste board view" width="320" /> |

## System Architecture

```mermaid
flowchart LR
    A["Web PWA (Vercel CDN)\n& iOS SwiftUI App\n(TestFlight · APNs · On-Device STT)"] --> B["Supabase Edge Functions\n(TypeScript / Deno REST API)\n& Realtime Presence"]
    B --> C["LLM Inference & Grounding Layer\nVertex AI (Gemini OAuth2) / OpenAI API\nJSON Schema · Quote & FactID Checks"]
    B --> D["Korean Colloquial NLP Engine\nSentence Endings · Cadence · Markers\nRegister Lock (speechLock)"]
    B --> E["PostgreSQL + Fail-Closed RLS\n11 SQL Migrations\nMasked Public Views · Coarse Coords"]
```

## Shareable Engineering Highlights

### 1. Structured JSON Outputs & Hallucination Guardrails
- **Source-Quote Memory Verification**: When extracting new tastes or daily episodes from user chat or on-device Korean speech transcription (`SFSpeechRecognizer`, no raw audio saved), the server verifies that every candidate `quote` is an exact substring of the user's current utterance before offering it for user review.
- **Approved `factIDs` Attribution**: Any factual reply (`kind = "facts"`) must cite at least one UUID from the owner's currently approved profile facts; unapproved IDs or unsupported claims are rejected at parse time.
- **Data-vs-Instruction Separation**: Profile records and conversation turns are passed strictly as JSON data payloads, with explicit response states separating factual replies (`facts`), unknown topics (`unknown`), non-delegable human decisions (`humanDecision`), and privacy boundaries (`boundary`).

```json
{
  "text": "Relaxing with a favorite YouTube channel and good delivery food sounds great! ...",
  "kind": "facts",
  "factIDs": ["approved-fact-uuid"],
  "synchroRate": 19.0,
  "learnedFacts": [
    { "kind": "favorite", "topic": "video", "value": "Favorite YouTube channel" },
    { "kind": "activity", "topic": "activities", "value": "Ordering delivery food and relaxing at home" }
  ]
}
```

### 2. Korean Colloquial Syntactic Fingerprinting & 10-Criteria Scoring
- **Rule-Based NLP + Low-Latency LLM**: Extracts Korean sentence-ending distributions, discourse markers, average utterance length, and punctuation habits (`Syntactic Fingerprint`) to keep persona replies consistent with the owner's tone on top of Vertex AI (Gemini) JSON inference.
- **Anti-Contamination Controls**: Blocks suggested prompt chips (`fromChip`) and private 1:1 human chat text from polluting the public AI speech corpus, adds explicit `speechLock` (`polite` / `casual` / `auto`) to prevent short inputs from flipping formality, and suppresses repetitive laugh-marker spam.
- **10-Criteria Synchro Audit**: Scores persona completeness across 10 concrete dimensions (taste topic breadth, genres, named favorites, reasons, daily episodes, speech habits, activities, and conversational cadence).

### 3. Security, Privacy & Fail-Closed RLS Hardening (`v27–v41`)
- **Database View Masking & Coarse Location**: Rebuilt PostgreSQL public views across 11 SQL migrations to mask `age` as `NULL` whenever `agePublic = false`, strip birth fields (`v31`) plus internal `speechProfile` and `likedByIDs` fields, coarsen opted-in coordinates to `0.1°` (`NULL` when location consent is off), and enforce fail-closed RLS hardening (`v41`).
- **Zero-Storage Visitor Transcripts & Mutual AI Gate**: Visitor AI chat text is not persisted on disk; only integer turn counters (`aiTurnCounts`) are updated, and the server enforces a 3-turn bidirectional AI chat requirement plus mutual `web_intents` before enabling 1:1 messaging.
- **Operational Hardening**: Migrated Vertex AI inference to service-account OAuth2 authentication, removed full-table scans on persona updates, moved static assets to Vercel CDN serving, and added server-side contact-leak detection and bidirectional report/block enforcement.

### 4. Multi-Platform Delivery: Native iOS TestFlight & Web Parity (`v30–v41.5`)
- **iOS Native App & Push Notifications**: Built the SwiftUI client (`iOS 17+`) with interactive 2D pixel Plaza exploration, MyRoom taste customization, Mini-Game Arcade, and end-to-end APNs push notifications (`apns_push_tokens` migration + Edge Function dispatch), shipping internal beta build `1.0.0 (8)` via App Store Connect TestFlight.
- **Real-Time Plaza & iOS–Web Parity (`v41.5`)**: Connected Supabase Realtime Presence for live avatar movement, aligned the Vercel web client (`daily-friends-web.vercel.app`) with the iOS v41.5 navigation, icons, and layouts, and verified live Edge Function (`v67`) and fail-closed `HTTP 401` unauthenticated route responses in production.

## Automated Verification (`2026-11-26` Snapshot)

| Layer | Command / Suite | Result | Verified Coverage |
| --- | --- | --- | --- |
| **iOS Core (Swift)** | `swift test` | **106 passed** (`93 XCTest + 13 Swift Testing`) | Onboarding, multi-topic tastes, memory approval/revocation, grounding, privacy policy, 2D Plaza physics/world engine, Realtime Presence parser, mini-games, mutual consent & blocking |
| **Backend & DB (Node / PGlite)** | `cd backend && npm test` | **67 passed** | Sequential execution of all 11 SQL migrations in PGlite, fail-closed RLS/view masking, structured LLM grounding & rejection tests |
| **Web Rendering & Parity (Node)** | `node --test web/avatar-presets.test.mjs web/room-scenes.test.mjs web/world-scenes.test.mjs web/v41-parity.test.mjs` | **33 passed** | Integer-pixel avatar presets, room/world scene renderers, and v41 iOS–web parity checks |

*Disclosure on web test scope:* A legacy UI fixture file (`web/mobile-ux-tasks.test.mjs`) has 18 failing assertions against pre-v41 layouts after the v41.5 redesign and is excluded from the passing count above until updated.

## Role & Tech Stack

- **My Contributions**: Product flow & AI grounding architecture, Vertex AI (Gemini) / OpenAI structured inference and Korean colloquial NLP engine, Supabase PostgreSQL migrations (11) & Edge Functions REST API, APNs push integration, `v27–v41` security/privacy hardening, SwiftUI iOS TestFlight & Vercel production deployment, and automated/visual verification.
- **Stack**: Swift / SwiftUI (`iOS 17+`, `SFSpeechRecognizer`, APNs, TestFlight), TypeScript, Deno (Supabase Edge Functions), PostgreSQL (RLS & Masked Views), Supabase Realtime, Vertex AI (Gemini OAuth2), OpenAI API, HTML/CSS/JS PWA, Vercel, PGlite, Node `test`, `XCTest` / Swift Testing.

## Public Scope & Limitations

- **Kept Private**: The 3-person operating repository, API/OAuth credentials, infrastructure identifiers, internal research/IP drafts, and any live user records remain private for security and privacy protection.
- **Team & AI-Assisted Disclosure**: Built collaboratively within a 3-person team using AI-assisted coding workflows; architectural decisions, security audits, deployments, and automated verification records are presented transparently rather than claiming unaided solo authorship.
- **Current Boundaries**: The web PWA is deployed live ([daily-friends-web.vercel.app](https://daily-friends-web.vercel.app)) and the native iOS SwiftUI app is distributed via **TestFlight internal testing (`1.0.0`, build 8)**, while public App Store release is not yet launched. Unmeasured user-growth or retention metrics are not claimed.

[Back to Portfolio](../README.md)
