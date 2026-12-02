# chatty-web

React web app for Chatty, the team chat for channels, DMs and live messages.

- Talks to chatty-core (`/api/core/v1`, contract: `chatty-infra/docs/api-core.md`) and chatty-chat
  (`/api/chat/v1` and the WebSocket, contract: `chatty-infra/docs/api-chat.md`)
- The browser only talks to its own origin: in development the Vite dev server forwards the API paths, in Docker
  Nginx does. No CORS needed.

Stack: Vite, React 19, TypeScript, React Router, Tailwind CSS 4, shadcn/ui (Base UI), ESLint, Vitest.

## Requirements

- Node.js 24 (npm 11), the same as the Docker image and CI
- chatty-core and chatty-chat, from `chatty-infra`. Without them only the login page and `/status` work
- Internet access for the emoji picker: it loads its emoji data from jsDelivr (`cdn.jsdelivr.net`)

## Setup

```bash
npm install
cp .env.example .env    # optional: the defaults point at 127.0.0.1:8000 (core) and 127.0.0.1:8001 (chat)
```

## Run

```bash
npm run dev
```

Open http://localhost:5173. You can register, log in, create and join teams, use channels and DMs, and send,
edit, delete, reply to and forward messages, with reactions, pins, unread badges, read receipts in private
channels and DMs, presence dots and a typing indicator. A public channel you open without joining updates live
too. The logo opens the Home page (`/?home`); a team you aren't in sends you home.

Reply (on a message's toolbar, or swipe it to the right on a phone) shows the message above the composer, and the
sent reply shows a quote of it that follows its edits and delete and jumps to it on click. A reply to your
message counts like a mention for the unread badges and push.

The search button in a channel's header opens a panel with two tabs: Messages (`GET /search`) and Files
(`GET /search/attachments`, by name and by the colors, objects and text chatty-chat's labeler found in them; the
newest files until you type). A channel's details also have a Files tab (`src/features/search/`). Logging in needs chatty-core running, and messages need
chatty-chat. `/status` calls each backend's `/health` through the proxy, to check that the wiring works.

Emoticons typed in a message, such as `:)`, `:D` or `<3`, become emoji when a space, a new line or sending
finishes them. The list comes from the `emoticon` package, minus spellings that are also ordinary text,
such as the list markers `8)` and `x)` (`src/features/messages/utils/emoticons.ts`). Backspace right after
brings the text back, and code in backticks is left alone.

Messages can carry up to 10 files (📎, Ctrl+V or drag and drop): they upload while you write, straight to
MinIO (`src/features/files/`), and show as an image grid with a full-screen preview, or as file cards. A file
card opens a preview of PDFs (react-pdf), Word documents (docx-preview), CSV/TSV tables (papaparse), Markdown,
text and SVG: the page fetches the file from its presigned URL and draws it itself, so the bucket stays
private. Each viewer loads only when first opened (`src/features/files/ui/viewers/`). Sound and video play
inline in messages; opened from a channel's Files tab or a file search, they play in the same preview window,
streamed from the URL rather than downloaded first (`src/features/files/ui/media-preview.tsx`). Excel and
PowerPoint files download. The
account settings page uploads a profile photo and team settings a team icon; avatars show on messages, pins
and member lists. Uploads and downloads need MinIO running, from `chatty-infra`.

Photos are compressed in the browser before they upload (`src/features/files/utils/compress.ts`), the usual
way: resized so the long side is at most 2560 px for attachments and 512 px for avatars and team icons (never
upscaled), re-encoded as WebP at quality 0.82, and stripped of their metadata (location, camera, date) by
drawing only the pixels, after applying the EXIF orientation. It runs in a Web Worker
(`src/features/files/workers/compress.worker.ts`), so the composer stays responsive; the chip shows
"Compressing…" and then the size actually sent. Only JPEG, PNG and WebP of 300 KB or more are compressed:
GIFs (the animation would be lost), SVGs, other types and small files go as they are, and so does the
original whenever the new file isn't smaller. A browser that can't write WebP (Safari may hand back a PNG)
gets JPEG instead, with transparency turned white. Where workers or `OffscreenCanvas` are missing, or
anything fails or takes over 20 s, the original is sent. chatty-core still checks every file.

The 🎙 button records a voice message (`src/features/voice/`) with the browser's own `MediaRecorder`, no
library: Opus in WebM on Chrome, Edge and Firefox, AAC in MP4 on Safari, at 32 kbps (about 4 KB a second).
Done attaches it to the message like any other file, so text can go with it; Esc or the bin discards it.
A recording stops by itself after 5 minutes and is kept, and one under half a second is dropped. The
microphone is released as soon as a recording ends or the conversation closes. It needs a secure origin
(`localhost`, `127.0.0.1` or https) and the user's permission. Browsers write such WebM files without a
length, so the message's player looks it up when it loads (`src/features/messages/utils/media.ts`).

Forward (the ↪ on a message) sends a copy of any message you can see, also from a public channel you only
view, to up to 5 channels or DMs of the same team (D-20, `src/features/forward/`). An optional comment goes
first, as a normal message, in each one. Every message keeps its own `client_msg_id`, so Retry on a failed
destination sends only what it still misses and never twice. A forwarded message shows only "Forwarded":
never who wrote it, where or when.

DMs are ordered by their newest message, and the ✕ on a DM hides it until it gets a new message (D-04).
Opening a conversation puts the cursor in the message box.

The GIF button searches GIPHY straight from the browser (`src/features/gifs/`) and needs `VITE_GIPHY_API_KEY`
in `.env` (empty hides the button). A GIF is sent as a message whose whole body is its GIPHY link, so
chatty-chat needs no change; the web app shows such a message as the GIF. The key is built into the app, so
anyone can read it, and what people search for goes to GIPHY.

| Path in the browser | Forwarded to |
|---|---|
| `/api/core/...` | chatty-core (`CORE_API_TARGET`, default `http://127.0.0.1:8000`) |
| `/api/chat/...` (also the WebSocket) | chatty-chat (`CHAT_API_TARGET`, default `http://127.0.0.1:8001`) |
| `/health/core`, `/health/chat` | the backend's `/health` |

## Commands

```bash
npm run dev         # dev server with hot reload
npm run lint        # ESLint
npm run typecheck   # TypeScript
npm run build       # typecheck + production build into dist/
npm run preview     # serve dist/ locally
npm test            # Vitest, once
npm run test:watch  # Vitest, on every change
```

Tests sit next to the code as `*.test.ts`. They cover the logic without a browser: the message, unread,
presence, typing and read-receipt stores, reconnect helpers, permissions, when to reload the sidebar or watch a channel,
the file checks, which files have a preview, emoticons, the image grid layout, the DM order, which links count
as GIFs, the forward sends and their retries, and other pure functions.

CI (`.github/workflows/ci.yml`) runs `npm ci`, `lint`, `typecheck`, `test` and `build` on Node 24, on every pull
request and on pushes to `dev` and `main`.

## Docker

```bash
docker build -t chatty-web .
docker run --rm -p 8080:80 --network chatty_default chatty-web
```

Open http://localhost:8080. Nginx serves the built app and forwards the API paths to `http://core:8000` and
`http://chat:8001` on the infra network. Override them with `-e CORE_API_UPSTREAM=...` and
`-e CHAT_API_UPSTREAM=...`. Nginx starts even if a backend isn't running; its paths then return 502.
`-e MINIO_PUBLIC_URL=...` (default `http://127.0.0.1:9000`) must be chatty-core's `MINIO_PUBLIC_URL`: the CSP
allows uploads to it, images and media from it, and fetching files from it for previews.

The config is `nginx/default.conf.template`:

- **Security headers on every response:** `X-Content-Type-Options`, `Referrer-Policy` and
  `Content-Security-Policy`. A location with its own `add_header` drops the server-level ones, so `/assets/`
  and `/` repeat them: change all three copies together.
- **The CSP** is in `$csp`: only our own scripts, styles (inline too) and images, `connect-src` for the API, the
  WebSocket, jsDelivr (the emoji data), MinIO (uploads, files for previews) and GIPHY's API, images also from
  MinIO, GIPHY's media hosts and `blob:` (avatars, previewed pictures), and
  no framing. Adding a script, font or API from another origin
  means adding it there.
- **The access log** writes the path without the query string, because the WebSocket sends the access token
  as `?token=`.

Check the headers with `curl -I http://localhost:8080/`.

## Login and tokens

chatty-core's login returns an access token (a JWT, 15 minutes) and a refresh token (30 days, rotated on every
refresh); see `chatty-infra/docs/api-core.md`, Authorization. `src/lib/session.ts` keeps them:

- Both tokens are in `localStorage`, shared by the tabs. A reload or a new tab reuses the access token
  instead of refreshing.
- The refresh token is only read and rotated inside a Web Lock, so two tabs never send the same one (that
  would count as theft and log out every device). A tab that waited uses the token the other tab stored.
- The access token is refreshed about a minute before it expires. A request that still gets
  `401 unauthorized` refreshes once and is repeated (`src/lib/api.ts`).
- Logging in or out in one tab does the same in the others (`BroadcastChannel`).
- Every login gets a session id. A tab whose login was replaced by another one, maybe another user's, reloads
  instead of using the new token with the old user's data (`src/lib/session-sync.ts`).
- A rejected refresh token (`401`) or a deactivated user (`403`) ends the session everywhere. When
  chatty-core can't be reached, the session is kept and the app offers to try again.

## Live updates

The app shell opens one WebSocket per tab (`src/features/ws/ws-provider.tsx`), with the access token in the URL:

- A heartbeat goes out every 20 s, and when the tab is shown or hidden.
- A closed socket reconnects with backoff. Close code `4003` (deactivated user) logs out.
- About a minute before the token expires, a new socket opens with a fresh token, and the old one closes only
  once the new one is open, so others don't see you go offline and online. If the new one fails, the old one
  carries on.
- After every open, `POST /sync` fetches what was missed. Live messages wait until it answers
  (`src/lib/ws/sync-gate.ts`).
- A public channel you open without joining is followed with `watch`, sent again after every reconnect, and
  ended with `unwatch` when you leave it (`src/features/messages/hooks/use-watch-channel.ts`). The gateway
  ignores more than one `watch` per second per socket, so one sent sooner waits for its turn, and only the
  newest waiting one is sent (`src/lib/ws/watch-throttle.ts`).
- Read receipts (D-19), in private channels and DMs only (`src/features/reads/`): my own sent messages show
  ✓ when nobody else has seen them, a grey ✓✓ when some have, and a blue ✓✓ when everyone has; "Message
  info" lists who has seen it and who hasn't. The positions come from `GET /channels/{channel_id}/reads`
  when the channel opens, after every reconnect and after I change its members, and `read` messages keep
  them live in between. A position only goes up, so a late answer or message never undoes a newer one.
  Public channels have none, and no ticks show until the positions have loaded.
- No message says you were added to a channel or sent a new DM. The sidebar reloads after every reconnect, and
  when an event or unread count arrives for a channel it doesn't list, at most once a minute per channel
  (`src/features/channels/utils/unknown-channels.ts`).

The message store (`src/features/messages/`) keeps one state per loaded channel and applies events by `seq`, as
`chatty-infra/docs/events.md` says: it drops duplicates, applies the next event and fills gaps. Writes always go
through REST. A message shows as pending at once, then as sent or failed; a retry reuses its `client_msg_id`.

chatty-chat rate limits each user (`chatty-infra/docs/api-chat.md`, Rate limits). A `429 rate_limited` says how
long to wait, from its `Retry-After` (`src/lib/retry-after.ts`): a message that was not sent keeps its Retry
button, and reactions, pins, edits and search show the wait. A gap fill that gets a 429 tries again after the
wait; `POST /sync` doesn't, because live messages wait for it. A user can have at most 20 different reactions on
one message.

More: the `chatty-docs` repo, `services/web/index.md` and `architecture/flows/from-login-to-logout.md`.

## Push notifications

chatty-chat's push worker sends a Web Push for new messages while Chatty isn't on screen (D-13). Here
(`src/features/push/`, `public/sw.js`):

- **Setup:** set `VITE_VAPID_PUBLIC_KEY` in `.env` to `VAPID_PUBLIC_KEY` from `chatty-chat/.env` (made by
  chatty-infra's `setup.bat`). Without it the settings page says push isn't set up. For Docker, pass it with
  `--build-arg`. Push needs a secure origin: `localhost`, `127.0.0.1` or https.
- **Turning it on:** Account settings → Notifications asks for permission, registers `/sw.js`, subscribes with
  the key and saves the subscription (`POST /push/subscriptions`).
- **App start:** a browser that turned it on saves its subscription again, because browsers sometimes change
  it. A subscription made for another key is replaced.
- **Turning it off and logging out:** `DELETE /push/subscriptions` and unsubscribe, before chatty-core's
  logout, so the next person on this browser doesn't get pushes they didn't turn on.
- **A session that ends without the logout button** (expired, revoked, deactivated, or logged out in another
  tab): the browser is unsubscribed too. There is no token left for the `DELETE`; the push service answers
  410 to the next push and the worker deletes the row.
- **The service worker** shows "New message", "New reply to your message" or "You were mentioned", one
  notification per channel (a newer one replaces it). A click opens
  `/teams/{team_id}/channels/{channel_id}` in an open Chatty tab, or in a new one.

## Project layout

Each feature keeps its API calls, state and components together; pages only put features together.

```
src/
  main.tsx              entry point: theme, AuthProvider, RouterProvider
  app/
    routes.tsx          all routes
    layouts/            AuthLayout, AppLayout (the shell and its providers), RequireAuth, GuestOnly
    pages/              one thin component per screen
  components/
    ui/                 generic components (Button, Input, FormField, ...; shadcn ones too)
    app/                the app shell: team rail, sidebar, header, user menu, ...
  features/<name>/      auth, channels, files, forward, gifs, invites, messages, presence, profile, push,
                        reads, search, teams, typing, unread, voice, ws
    fetchers/           API calls
    hooks/              state and logic
    store/              messages, presence, reads, typing, unread, forward: the pure state changes, tested
                        without a browser
    ui/                 the feature's components
    utils/              pure helpers (validation, error messages, ...)
    types.ts            the feature's types (from the contracts)
    index.ts            what other code may import
  hooks/                shared hooks (useTheme, useConfirm, useTabVisible, useCountdown)
  lib/
    api.ts              API client: Authorization header, refresh on 401, contract error body -> ApiError
    api-error.ts        ApiError and how a response becomes one
    config.ts           API base paths, VAPID public key, GIPHY key
    retry-after.ts      how long a 429 asks to wait, as text and as a countdown
    session.ts          the tokens: storage, refresh, other tabs
    session-sync.ts     whether a token another tab shares belongs to this tab's login
    theme.ts            light and dark theme
    toast.ts            toast messages
    utils.ts            cn() helper
    uuid.ts, chunk.ts, fetch-all-pages.ts   small helpers (UUIDs over plain http, batching, paging)
    ws/                 one WebSocket connection, reconnect delays, the sync gate, message types
nginx/                  Nginx config for the Docker image
```

Other code should import a feature through its `index.ts`. A few imports still reach inside a feature, and
`invites` has no `index.ts` yet.

## Contributing

One Jira ticket per branch and PR (`CHAT-<n>/<short-name>`), and `npm run lint`, `npm run typecheck`,
`npm test` and `npm run build` must pass before you push; CI runs the same.
