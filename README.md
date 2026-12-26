# Mandate

**Mandate** is a political strategy game inspired by *Reigns*, built with Next.js 16 and Framer Motion. Step into the shoes of a leader navigating Indian civic and national dilemmas—making binary swipe decisions while trying to keep four competing metrics in balance.

**Live Demo:** [mandate-web.vercel.app](https://mandate-web.vercel.app)

![Mandate scenario selection screen](./docs/preview.jpg)

## How to Play

- **Swipe Left or Right:** Respond to each scenario or crisis card with a binary choice.
- **Balance Four Metrics:** Every choice shifts:
  - **Health** — public health and well-being
  - **Economy** — financial stability
  - **Votes** — popularity and electoral support
  - **Relations** — diplomatic ties and alliances
- **Survive Your Term:** Push any metric too low (or too high) and your mandate ends early.

## Features

- **Themed Story Arcs:** Choose from scenarios including **Delhi Smog Crisis**, **Mumbai Chaos**, and **GenZ Dilemma**, mixed with broader national crises.
- **Smooth Card Physics:** Gesture-driven card swiping and overlays powered by Framer Motion.
- **Dynamic Consequences:** Choices trigger immediate shifts across metrics and breaking-news events.

## Tech Stack

- **Framework:** Next.js 16 (App Router), React 19, TypeScript
- **Styling & Motion:** Tailwind CSS 4, Framer Motion, Lucide Icons
- **Analytics & Hosting:** Vercel Analytics, Speed Insights, Vercel

## Local Development

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.
