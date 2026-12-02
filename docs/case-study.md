# OnRamp case study: built, piloted, closed

**Status:** closed in December 2026. Version 1 stays online on free tiers for the pilot users.

## The bet

People on GLP-1 weight-loss medicines can lose a lot of muscle along with fat unless they eat enough protein and do strength work. OnRamp's bet was that a simple daily game would build those habits: hit protein, take walks, lift twice a week, and keep score with your family. The [README](../README.md) lists the features and explains how it was built.

## What I built

In July 2026 I built an installable phone web app with:

- a protein ring with one-tap Indian food portions, plus barcode scanning
- daily goals, streaks and levels
- a live family scoreboard
- push reminders in each person's time zone
- an optional AI coach

It runs entirely on free tiers (Vercel, Upstash Redis, Web Push).

## The pilot

Two people used it, and only lightly. Two problems showed up:

1. **Friction.** A web app you have to open is easy to forget, even with reminders.
2. **No reason to switch.** Both users already tracked food in an established app with the same core features. Better habit design wasn't enough to make them move.

An AI coach wouldn't have fixed this either. Any general chatbot can give the same advice, so a coach is a feature, not a reason to switch.

## What the market looked like (December 2026)

- **Cheap drugs, more patients.** India's semaglutide patent expired on 20 March 2026, and generics launched within days at about ₹325–4,200 a month ([ThePrint](https://theprint.in/india/rs-325-4200-month-dr-reddys-sun-pharma-glenmark-kick-off-generic-semaglutide-price-war/2885525)).
- **The patient side is full.** HealthifyMe runs its own GLP-1 programme, [HealthifyRx](https://rx.healthifyme.com). [Apollo 24/7](https://www.apollo247.com/weight-loss-by-ask-apollo), [MediBuddy](https://www.medibuddy.in/health-services/glp), Tata 1mg and the doctor-led [MetaGO](https://yourstory.com/2026/07/kunal-kapoor-launches-metago-doctor-led-metabolic-health-platform) offer similar programmes.
- **The clinician side is taken too.** [Tracky](https://www.biospectrumindia.com/news/90/27536/tracky-unveils-new-platform-to-track-patient-outcomes-for-glp-1-therapies.html) gives doctors and drug makers a GLP-1 monitoring dashboard. Dr Reddy's launched its generic with its own patient support app, SemaKare ([Business Today](https://www.businesstoday.in/latest/corporate/story/dr-reddys-plans-beyond-the-pill-strategy-for-semaglutide-517068-2026-02-19)).

## Pivots I checked before building anything

For each idea I asked three questions:
- Why is this a product, not a chatbot prompt or a feature of an app people already use?
- Who pays?
- How would it reach its first 100 users?

| Idea | Why I dropped it |
|---|---|
| GLP-1 follow-up tool for doctors | Tracky and drug makers' own apps already do this. Doctors' record systems could add it as a feature. |
| Back-office for independent dietitians | India already has many tools for this (e.g. [mealPlan.fit](https://www.producthunt.com/products/mealplan-fit), [MealStack](https://www.g2.com/products/mealstack/reviews), [NutriCRM](https://www.capterra.in/software/1100259/NutriCRM)), many with WhatsApp. |
| Daily health check-in for parents, with reports to their adult children | Sensor-based services such as [Dozee Shravan](https://cxotoday.com/press-release/dozee-shravan-ai-powered-remote-parent-health-monitoring-service-launched-for-nris/) and staffed elder-care services already exist. Health data brings liability, and it was unclear anyone would pay. |
| Scam checking for parents | [Pehchano](https://www.producthunt.com/products/pehchano-scam-detector-for-india/reviews) runs a free WhatsApp bot for this, other apps exist, and WhatsApp itself is blocking "digital arrest" scams. |
| Parents' life stories, told by voice in their own language and printed as a book | A real gap: Storyworth prints only Latin-script languages ([help page](https://help.storyworth.com/en_US/getting-started/what-languages-are-supported)). But I found no evidence that the families it targets would pay for it. |

## What I'd do differently

1. **Prove people will switch or pay before building.** The pilot's real finding was about switching cost, not features.
2. **Test by hand first.** A week of reminders sent by hand on WhatsApp would probably have shown the switching problem before I wrote any code.
3. **Start from a customer group, not a feature.** Most ideas that begin as "an app for X" turned out to exist already. A better route is to pick a group of people first, then find the work they already struggle with or pay for.

## What I'm taking with me

- Shipping a full-stack app on free infrastructure: push notifications, serverless functions, Redis, and an AI integration.
- Running a small pilot and reading what users did, not what they said.
- Doing structured market research, and deciding to stop when the evidence said to.
