# OnRamp

A family fitness app for people on GLP-1 weight-loss medicines. It helps them keep muscle while the weight comes off: protein first, daily walks, strength work, and a family scoreboard that keeps everyone going.

> This repository documents the product and how it is built. The source code is private.

<p>
  <img src="docs/home.png" width="250" alt="Today: protein ring at 62 of 91 grams, a 10-day streak, a daily tip and one-tap foods">
  <img src="docs/week.png" width="250" alt="Week and family: daily marks for protein, walk, strength and steps, and a live family scoreboard">
  <img src="docs/setup.png" width="250" alt="Setup: name, weight, a protein goal filled in from weight, walk and step goals, and a family code">
</p>

*Screenshots use demo data.*

## Why it exists

On GLP-1 medicines, a large share of the weight people lose can be muscle unless they eat enough protein and do strength work. The medicine shrinks appetite, not protein needs, and the habits built while on it are what keep the weight off later. OnRamp makes those habits the whole game: hit your protein, take your walks, lift twice a week, and do it alongside your family.

## What it does

- **Protein first.** A daily protein ring, one-tap logging of common Indian foods by everyday portions (a palm of chicken, a katori of dal), free-text or spoken logging, and barcode scanning of packaged foods with the camera (protein looked up in Open Food Facts).
- **Daily goals.** Protein (suggested at about 1.3 g per kg of body weight, or the number a doctor gave), walk minutes, steps, strength sessions and other activities. A streak counts every day with at least one win.
- **Points and levels.** Weekly points and levels from Rookie to Hall of Famer.
- **Family scoreboard.** Everyone who enters the same family code shares one live weekly leaderboard, and can send their week to the family chat.
- **Reminders.** Push notifications for a morning walk, a post-lunch walk and a protein check, at the hours each person picks, in their own time zone.
- **A tip a day.** A short "why it matters" note explaining the reason behind each habit.
- **Coach.** An optional AI coach (Claude, through the Anthropic API). It is off by default; the tab then sends questions to a person on WhatsApp instead.
- **Owner dashboard.** Each family's activity over the last 14 days, behind a secret.

## How it works

```mermaid
flowchart LR
  subgraph Phone["Phone: installable web app"]
    UI["Single-page app<br/>HTML, CSS, JavaScript"] --- LS[("Local storage<br/>your own log")]
    SW["Service worker<br/>notifications"]
  end
  UI -- "weekly points, protein %, steps" --> API["Serverless functions<br/>Node.js on Vercel"]
  API --> R[("Upstash Redis<br/>scoreboards, steps,<br/>push subscriptions")]
  JOB["Scheduled reminder job"] --> API
  API -- "Web Push (VAPID)" --> SW
  UI -- "barcode" --> OFF["Open Food Facts API"]
  API -. optional .-> AI["Anthropic API<br/>AI coach"]
```

## Design decisions

- **Local first.** Each person's food log stays on their phone. The server holds only what the family shares (weekly points, protein progress, steps), push subscriptions, and a short daily summary for the owner dashboard, which expires after about a month.
- **No accounts or passwords.** A family code groups people together. The server validates every code and name it receives.
- **Free to run.** Everything fits in free tiers: Vercel hosting and functions, Upstash Redis and Web Push.
- **Reminders that respect people.** Each person picks their own reminder hours, reminders follow their time zone, expired subscriptions are cleaned up automatically, and in-app nudges are capped at two a day.
- **AI is optional.** The coach is off unless an API key is set, so the app works fully without it.
- **Owner tools stay locked.** The dashboard and the reminder job only run with secrets set as environment variables.
- **Not medical advice.** The app says so on the first screen and points people to their doctor for medication questions.

## Status

Version 1 was built in July 2026 and piloted with two users. Closed in December 2026: see the [case study](docs/case-study.md).

## Stack

HTML, CSS and JavaScript (no framework), Node.js serverless functions on Vercel, Upstash Redis, Web Push with VAPID keys, html5-qrcode, the Open Food Facts API, and the Anthropic API (optional).
