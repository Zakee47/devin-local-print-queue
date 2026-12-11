<h1 align="center">Devin Local · Keychain Print Queue</h1>

<p align="center">
  <b>Upload a keychain. Follow the print queue. Vote on the designs.</b><br/>
  <sub>The submission, printing and voting app for the Devin Local: London 3D-printing challenge.</sub>
</p>

<p align="center">
  <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-111827?style=flat-square&amp;logo=nextdotjs"/>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white"/>
  <img alt="Convex" src="https://img.shields.io/badge/backend-Convex-E34C26?style=flat-square"/>
  <img alt="Clerk" src="https://img.shields.io/badge/Clerk-6C47FF?style=flat-square&amp;logo=clerk&amp;logoColor=white"/>
  <img alt="Three.js" src="https://img.shields.io/badge/Three.js-111827?style=flat-square&amp;logo=threedotjs"/>
</p>

<p align="center">
  <img src="docs/assets/queue-demo.gif" alt="The venue TV cycles through two active print jobs beside the leaderboard and upcoming queue" width="100%"/><br/>
  <sub>The TV queue cycles through two print jobs. Captured locally with seeded demo data; not event footage.</sub>
</p>

<p align="center">
  <a href="#pipeline-at-a-glance">Pipeline</a> ·
  <a href="#demo">Demo</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="https://luma.com/wn0h6ffm">London event</a>
</p>

---

## The problem

At [Devin Local: London](https://luma.com/wn0h6ffm), checked-in guests needed a place to submit 3D keychain designs, staff needed a way to manage a shared print queue, and the room needed to see what was printing. This app ties those workflows together: guests can upload up to two STL or 3MF files, select a design for the competition and request a print of the same or a different file. Staff review print requests, the venue TV shows the queue, and participants can cast up to two votes on other entrants' designs.

## Pipeline at a glance

```mermaid
flowchart LR
    A["Check in and register"] --> B["Upload STL or 3MF"]
    B -->|"Print request"| C["Staff review"]
    C -->|"Approved"| D["Queued → Printing → Done"]
    D --> E["Venue TV"]
    B -->|"Competition entry"| F["Design gallery and voting"]
    F -->|"Standings"| E
```

| Stage | What happens |
| --- | --- |
| **Check in** | The owner imports the [Luma guest list](convex/guests.ts). [Registration](convex/participants.ts) matches a verified email to the list and asks the entrant to choose a username. |
| **Upload** | [My entries](app/submit/page.tsx) lets entrants choose Vote, Print or Both. The [upload backend](convex/submissions.ts) applies file limits, and the [model viewer](components/ModelViewer.tsx) previews STL and 3MF models. |
| **Review and print** | The [admin console](app/admin/page.tsx) and [queue mutations](convex/queue.ts) let staff review requests, assign printers and update print status. |
| **Vote and display** | The [voting backend](convex/votes.ts) counts eligible votes and locks them when voting closes. The [TV view](app/tv/page.tsx) subscribes to [public Convex queries](convex/tv.ts) for the queue and standings. |

## Demo

<p align="center">
  <img src="docs/assets/event-home.webp" alt="London event page with STL and 3MF upload instructions and two keychain designs" width="100%"/><br/>
  <sub>The London challenge page at <code>/london-01</code>, captured locally while signed out with demo data.</sub>
</p>

## Quick start

Use Node.js 22 and npm. From the repository root, install the dependencies and start the local Convex backend:

```bash
npm install
CONVEX_AGENT_MODE=anonymous npx convex dev
```

Keep Convex running. In another terminal at the repository root, set its auth issuer and owner email. Replace the example issuer and email with your Clerk development domain and verified email for signed-in flows; the placeholders are enough to preview the public TV view.

```bash
npx convex env set CLERK_JWT_ISSUER_DOMAIN https://your-instance.clerk.accounts.dev
npx convex env set OWNER_EMAIL you@example.com
npm run dev
```

Open [the London event](http://localhost:3000/london-01) or [the venue TV](http://localhost:3000/tv). To populate the TV with mock entries, run this once on your **local** backend:

```bash
npx convex run tv:seedDemo '{}'
```

For sign-in and admin flows, add your Clerk development keys to the `.env.local` that Convex created, using [`.env.example`](.env.example) as the field reference. Create a Clerk JWT template named `convex` with `email` and `email_verified` claims. Restart Next.js, then seed a checked-in guest using the same email you plan to sign in with:

```bash
npx convex run seed:dev '{"adminEmail":"you@example.com"}'
```

Run the [Vitest suite](package.json) with:

```bash
npm test
```
