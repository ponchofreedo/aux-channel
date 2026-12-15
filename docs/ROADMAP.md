# aux-channel roadmap

> **Working doc.** This is the living plan. Update it as phases finish, scope changes, or we learn something that changes the order. Check boxes as things land, and add a line to the [changelog](#changelog) at the bottom when the plan itself changes.

**Status:** Phase 0 (spec and setup). No app code yet.

## How to read this

aux-channel is also a learning project. Each phase lists:

- **Goal:** what exists when the phase is done.
- **Tasks:** the work, as checkboxes.
- **You'll learn:** the concepts the phase is meant to teach.
- **Done when:** a concrete check that the phase is finished.

The order matters: each phase builds on the last, and the API comes before the UI on purpose. The API is the product. The web UI, and later the TV apps, are clients of it.

## Guiding principles

1. **API first.** Every feature exists as an API endpoint before it gets a screen. If the UI can do it, a TV app can do it.
2. **Mechanism over polish.** Get scheduling, data and the source system right and scalable. UI can be plain until Phase 4.
3. **Small, testable pieces.** Pure functions for schedule math, so they can be tested without a server, a database or a video.
4. **No streaming server in v1.** Channels are "fake live" (see below). Real streaming is a later phase.
5. **Pluggable sources.** Internet Archive is the first source, not the only one. Nothing outside a source plugin should know where media comes from.

## The core idea: "fake live" channels

A channel is a **playlist** plus a **start time** (epoch). Nothing actually plays on the server.

When a client asks "what's on channel 3 right now?":

1. Take the current time and subtract the channel's start time. That's how long the channel has been "on air".
2. Divide by the total playlist length and keep the remainder (modulo). That's where we are in the current loop.
3. Walk the playlist to find which item that lands in, and how many seconds into it.
4. The client loads that video and seeks to that offset.

Every viewer gets the same answer at the same moment, so it feels like live TV. The guide is the same math run for future times.

## Stack (decided)

| Layer | Choice | Why |
| --- | --- | --- |
| Language | TypeScript, front and back | Grows JavaScript skills; one language everywhere |
| Runtime | Node or Bun (decide in Phase 0) | Both run TypeScript; pick one and stick with it |
| Database | SQLite, with Drizzle ORM | One file, easy to back up on a NAS, no extra container |
| Validation | Zod | Checks API input and output, and shares types with the client |
| Auth | A vetted auth library (pick in Phase 3) | Never roll our own password handling |
| Packaging | Docker image plus Compose file | Runs on a NAS with a mounted data volume |
| Future TV apps | React Native for TV (likely) | Keeps TypeScript; talks to the same API |

---

## Phase 0: Spec and setup

**Goal:** a clear spec, a sketched API, and a repo that runs "hello world".

- [x] Create the repo, license (MIT) and first README
- [x] Write this roadmap
- [ ] Write a one-page product spec: who it's for, what a channel is, what the guide shows
- [ ] Define the core nouns: Source, Media item, Channel, Playlist, Schedule slot, User
- [ ] **Sketch the API like a wireframe** before any code: list the endpoints, what each takes and returns, as plain Markdown (e.g. `docs/API.md`). Treat it like a low-fi flow: screens become endpoints, components become JSON shapes.
- [ ] Choose Node or Bun, and a package manager
- [ ] Set up the TypeScript project: `tsconfig`, lint, format, a test runner
- [ ] Add a `CONTRIBUTING.md` stub and a `.gitignore`

**You'll learn:** how a spec turns into data models; what an API is (requests, responses, HTTP methods, status codes, JSON); how a TypeScript project is wired together.

**Done when:** `docs/API.md` exists and you can explain every endpoint in it, and `npm test` (or `bun test`) runs one passing test.

## Phase 1: Internet Archive client

**Goal:** code that can search the Internet Archive and return clean, typed media items.

- [ ] Read the Internet Archive search and metadata APIs; note what fields we need (title, duration, video file URL, thumbnail, collection)
- [ ] Write a small client: `search(query)` and `getItem(id)`
- [ ] Validate responses with Zod and map them to our own `MediaItem` type
- [ ] Handle missing durations, odd file formats and rate limits
- [ ] A tiny script that prints, say, 10 public-domain cartoons with durations

**You'll learn:** calling someone else's API with `fetch`; `async`/`await` and promises; why you validate data you don't control; mapping an external shape to your own types.

**Done when:** the script prints real items with real durations and video URLs.

## Phase 2: Fake-live schedule logic

**Goal:** pure functions that answer "what's on now?" and "what's on later?" for any channel.

- [ ] `nowPlaying(channel, time)` returns the item and the offset in seconds
- [ ] `guide(channel, from, to)` returns the list of slots in a time window
- [ ] Unit tests: loop boundaries, a single-item playlist, very long playlists, time zones
- [ ] Decide how a playlist changes without "jumping" what's on (e.g. new start epoch, or append-only)

**You'll learn:** pure functions and why they're easy to test; working with time (epochs, durations, modulo); writing tests first for tricky logic.

**Done when:** tests pass, and a script prints a believable 24-hour guide for a test channel.

## Phase 3: Server, database and API (with auth)

**Goal:** a running API that stores sources, channels and playlists, and serves the guide.

- [ ] Pick an HTTP framework (e.g. Hono or Fastify) and stand up a health-check endpoint
- [ ] Drizzle schema and migrations for the Phase 0 nouns
- [ ] Endpoints from `docs/API.md`: channels CRUD, playlist editing, now-playing, guide
- [ ] Define the **source interface** (`search`, `getItem`, `resolvePlaybackUrl`) and plug the Internet Archive client into it
- [ ] Zod validation on every request body and query
- [ ] Auth: first-run admin setup, login, sessions, protected routes
- [ ] Generate API docs (e.g. OpenAPI) from the Zod schemas
- [ ] Integration tests that hit the real endpoints

**You'll learn:** how a server handles a request end to end; REST design; databases, schemas and migrations; sessions and auth basics; interfaces as a way to make things pluggable.

**Done when:** with only `curl` (or an HTTP client app), you can log in, create a channel from Internet Archive items, and get its guide.

## Phase 4: Guide UI and channel builder

**Goal:** the first client: a web UI to watch channels, browse the guide and build channels.

- [ ] Choose the front-end approach (e.g. React with Vite) and how it calls the API
- [ ] Guide grid: channels down, time across, now-line
- [ ] Watch view: loads now-playing, seeks to the offset, moves to the next item on end
- [ ] Channel builder: pick a topic, search sources, add and reorder items
- [ ] Login and first-run setup screens
- [ ] Apply the aux-channel brand (colors, type, channel graphics)

**You'll learn:** components and state; fetching from your own API; the `<video>` element and seeking; turning a design into a real, responsive UI (your home turf).

**Done when:** you can sit back and "channel surf" in a browser.

## Phase 5: Dockerize

**Goal:** one image and one Compose file that run the whole thing on a NAS.

- [ ] Write a multi-stage `Dockerfile` (build stage, small runtime stage)
- [ ] `compose.yaml` with a port, a data volume for SQLite, and environment variables
- [ ] Health check, sensible defaults, and a non-root user
- [ ] Test it on the NAS: survive a restart without losing data

**You'll learn:** images vs containers; layers and why multi-stage builds are smaller; volumes and why data must live outside the container; ports, env vars and Compose.

**Done when:** `docker compose up -d` on the NAS gives a working aux-channel, and data survives `docker compose down && docker compose up -d`.

## Phase 6: Polish and open source

**Goal:** something a stranger could install and trust.

- [ ] Test coverage on schedule logic, sources and API
- [ ] CI on GitHub Actions: lint, test, build
- [ ] Build and publish the image to GitHub Container Registry on release
- [ ] Install docs, configuration reference, screenshots
- [ ] Security pass: auth, input validation, dependency updates
- [ ] Issue templates, contributing guide, first tagged release (v0.1.0)

**You'll learn:** CI/CD; semantic versioning and releases; writing docs for people who aren't you; running an open-source project.

**Done when:** v0.1.0 is tagged, the image is published, and the README install steps work on a clean machine.

## Later

Not scheduled yet. Ordered roughly by interest.

- **Own media:** a local-folder source (scan a mounted NAS folder, read durations with ffprobe)
- **More sources:** other public-domain or self-hosted libraries, via the same source interface
- **Real streaming:** ffmpeg to HLS so every client gets a true live stream; possibly a small Go or Rust side service for transcoding
- **XMLTV / M3U export:** so channels show up in Plex, Jellyfin and other IPTV players
- **Bumpers and interstitials:** channel idents, "up next" cards, filler between shows
- **TV apps:** Android TV / Google TV first, maybe Apple TV, likely React Native for TV, using the same API
- **Multi-user:** profiles, per-user channels, parental controls

## Open questions

- Node or Bun?
- Which auth library?
- Which HTTP framework?
- How do edits to a playlist affect what's "on air" right now?
- How do we handle Internet Archive items with no reliable duration?

## Changelog

- 2026-12-15: First draft of the roadmap.
