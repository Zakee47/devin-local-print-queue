<h1 align="center">Keychain Print Queue</h1>

<p align="center">
  <b>Upload a keychain. Follow the print. Vote on the finished designs.</b><br>
  <sub>A submission, print-queue, and voting app for Devin Local: London.</sub>
</p>

<p align="center"><a href="https://devin-local-print-queue.vercel.app/"><b>Visit Devin Local</b></a> · <a href="https://luma.com/wn0h6ffm">Event listing</a></p>

![The London event recap card on the running Devin Local site](docs/readme/overview.jpg)

## ▍The demo

![Scrolling from the public event card through the London recap](docs/readme/demo.gif)

The clip shows the public landing page, not an authenticated submission or vote.

## ▍From file to finished print

```mermaid
flowchart LR
    A["Checked-in guest uploads STL or 3MF"] --> B["Choose one entry to print"]
    B --> C["Organizer reviews and queues"]
    C --> D["Printing → done"]
    D --> E["Finished designs open for voting"]
```

- **Participants** (checked-in Luma guests only) upload up to two STL/3MF files,
  pick one to print, request a colour (not guaranteed), and track it through
  queued → printing → done, or read the organizer's rejection comment.
- **Organizers** (`/admin`) upload the Luma guest CSV, review submissions,
  download files with clear names, reject with a comment, and drive the queue.
- **TV** (`/tv`) shows the live queue on the venue screen.
- **Voting** (`/vote`) lets each participant vote for two finished designs.

## ▍Run it

See [the local setup](AGENTS.md#local-development-no-cloud-accounts-needed) for the local Convex backend, Clerk keyless development, and demo seeding. The public homepage is at `/`; the event app is at `/london-01`.

The project builds on [dabit3/vending-machine](https://github.com/dabit3/vending-machine).
