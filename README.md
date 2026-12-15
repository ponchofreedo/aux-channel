<p align="center">
  <img src="docs/assets/aux-channel-logo.svg" alt="aux channel" width="360">
</p>

<p align="center">
  <strong>Your own TV guide and always-on channels, built from the Internet Archive and your own media.</strong>
</p>

<p align="center">
  <em>Early work in progress. Nothing runs yet. See the <a href="docs/ROADMAP.md">roadmap</a>.</em>
</p>

---

## What is this?

aux-channel is a self-hosted service that turns a pile of videos into something that feels like cable TV: a channel guide, and channels that are always "on", so you tune in mid-show instead of picking from a grid of thumbnails.

You pick a topic, like cartoons, westerns, lucha libre, drive-in movies, sci-fi or noir, and aux-channel builds a channel from matching public-domain content on the [Internet Archive](https://archive.org). Later, it will pull from your own media library too.

It runs as a single Docker container, aimed at a home NAS.

## How it works (the short version)

Channels are **"fake live"**. A channel is a playlist plus a start time. When you tune in, the server works out what should be playing right now from the clock, and your player jumps to that point in the video. Everyone watching sees the same thing at the same moment, and no streaming server is needed.

The guide is the same math, run for later times.

## Planned features

- Channel guide grid with what's on now and next
- Always-playing channels you can surf between
- Build channels by topic in a web UI
- Pluggable media sources: Internet Archive first, a local folder next
- Login, so only you (and people you invite) can change things
- An API for everything, so future TV apps (Android TV / Google TV, maybe Apple TV) work the same as the web UI
- Later: real HLS streaming, XMLTV/M3U export for Plex and Jellyfin, bumpers between shows

## Design principles

- **API first.** The API is the product. The web UI is its first client, and TV apps come later.
- **Mechanism over polish.** Scheduling and data come first; screens follow.
- **Self-hosted and simple.** One container, one SQLite file, easy to back up.

## Tech stack

TypeScript on both the server and the web UI, SQLite (with Drizzle), Zod for validation, and a vetted auth library. Packaged with Docker and Docker Compose. Details and open decisions are in the [roadmap](docs/ROADMAP.md).

## Status

Phase 0: writing the spec and sketching the API. Follow along in [docs/ROADMAP.md](docs/ROADMAP.md).

This is also a learning project: it's being built by a product designer learning full-stack development, with AI as a teacher, not a ghostwriter. Expect the code and the docs to grow together.

## Installing

Not yet. When there's something to run, this section will cover `docker compose up` on a NAS.

## Contributing

It's early, but ideas and issues are welcome. A contributing guide is planned for Phase 6.

## Content and licensing

aux-channel's code is released under the [MIT License](LICENSE).

aux-channel doesn't host or redistribute any video. It plays media from the sources you configure. Content from the Internet Archive has its own rights and licenses, which vary by item; check them before you share a channel publicly.
