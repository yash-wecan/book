# Book

**Self-hosted booking for people and agents, by Quirq.**

Share a link, let visitors choose a time, and let your agent handle calendar checks
and invitations. Book provides a booking page, availability engine, request queue,
and private status links in one small Node.js application.

[Live demo](https://liftoff-20-xo-fn3q5xl.apps.hello-xo.nl/) ·
[Week view](https://liftoff-20-xo-fn3q5xl.apps.hello-xo.nl/?layout=week_view) ·
[Agent guide](docs/agents.md) · [Deployment guide](docs/deployment.md)

![Book's weekly calendar](docs/images/booking-week.png)

## Features

- Month and week calendars, week navigation, and a Today button.
- Visitor time zones, 12/24-hour clocks, and configurable meeting durations.
- Responsive forms and calendars, including a scrolling week on mobile.
- Shareable links preserving the date, layout, duration, and time zone.
- Booking holds, buffers, minimum notice, and configurable working hours.
- A bearer-authenticated HTTP API and CLI for agents or ordinary scripts.
- Private status links, confirmation updates, and cancellation of pending requests.
- Automatic booking pauses when published availability becomes stale.
- Atomic JSON persistence, Docker deployment, and no runtime dependencies or build step.

## How it works

1. An agent or script reads your calendar and publishes busy intervals to Book.
2. Book calculates available slots using those intervals and your scheduling rules.
3. A visitor requests a slot. Book holds it and creates a pending request.
4. Your agent checks the calendar again, creates the event and invitation, then
   confirms the request through Book's API. Otherwise, it declines the request.
5. The visitor's private status page displays the result.

Book's scheduling engine runs locally without an external scheduling service.
Calendar access, Google Meet creation, email delivery, and periodic agent runs
are supplied by your own integration. They are not built into this repository.
Any agent or script that makes HTTP requests can use Book; Claude is one option.

## Quick start

This fork ships **Yash Sanghvi**'s booking config (Cofounder & COO, Quirq AI) in
[`config/booking.json`](config/booking.json). That file is tracked and copied into
the Docker image, so a clean checkout deploys with his title, `Asia/Kolkata` hours
(`mon-fri 00:00-00:30,17:00-20:00,22:00-24:00`), and agent token hash. There is no
access code, and `invitesFrom` is unset. The raw token is not in the repo:
`config/agent-token` stays gitignored and out of the image. Do not run
`node tools/setup.mjs` on this checkout; it would replace the committed hash.

Use Node.js 22 or newer. The declared minimum is Node.js 20.12.
No `npm install` is necessary: there are no package dependencies.

```sh
git clone https://github.com/yash-wecan/book.git
cd book
# The image uses dataDir /app/data. For a local process, point DATA_DIR at the checkout:
DATA_DIR=data node src/server.js
```

Committed settings listen on port 3000 and store data in `/app/data` (the Launchpad
volume; the image also sets `DATA_DIR=/app/data`).

Open [localhost:3000](http://localhost:3000). Initially, the calendar displays
**Availability updating** until your agent publishes availability.

`config/booking.json` holds only the SHA-256 hash of Yash's agent token. Keep the
token itself in the agent's secret store. [`config/booking.example.json`](config/booking.example.json)
remains the upstream template.

### Connect an agent

In another terminal:

```sh
export BOOKING_URL=http://localhost:3000
export BOOKING_TOKEN_FILE="$PWD/config/agent-token"
node tools/agent.mjs state
node tools/agent.mjs pending
```

PowerShell:

```powershell
$env:BOOKING_URL='http://localhost:3000'
$env:BOOKING_TOKEN_FILE=(Join-Path (Get-Location) 'config/agent-token')
node tools/agent.mjs state
node tools/agent.mjs pending
```

Publish actual calendar intervals with `node tools/agent.mjs publish < availability.json`.
In PowerShell, use `Get-Content -Raw availability.json | node tools/agent.mjs publish`.
See [the agent guide](docs/agents.md) for payloads and the invitation workflow.

## Configuration

Settings come from `config/booking.json`, overridden by environment variables.
`CONFIG_FILE` selects another file. See [the example](config/booking.example.json).

| Setting | Environment variable | Purpose |
| --- | --- | --- |
| `title`, `hostName` | `TITLE`, `HOST_NAME` | Public title and host name |
| `timezone` | `TIMEZONE` | Host's IANA time zone, such as `Asia/Colombo` |
| `hours` | `HOURS` | Hours, e.g. `mon-fri 10:00-13:00,15:00-19:00` |
| `durations` | `DURATIONS` | Allowed minutes; array or comma-separated environment value |
| `stepMin`, `bufferMin` | `STEP_MIN`, `BUFFER_MIN` | Slot spacing and meeting buffers |
| `minNoticeHours`, `daysAhead` | `MIN_NOTICE_HOURS`, `DAYS_AHEAD` | Notice and horizon |
| `staleMinutes` | `STALE_MINUTES` | Pause after this long without a publish |
| `invitesFrom` | `INVITES_FROM` | Displayed sender; does not configure email |
| `accessCode` | `ACCESS_CODE` | Optional booking-page code |
| `agentTokenHash` | `AGENT_TOKEN_HASH` | SHA-256 of the agent token |
| `agentTokenFile`, `agentToken` | `AGENT_TOKEN_FILE`, `AGENT_TOKEN` | Runtime token alternatives |
| `maxPendingPerEmail` | `MAX_PENDING_PER_EMAIL` | Pending request limit per address |
| `port`, `dataDir` | `PORT`, `DATA_DIR` | HTTP port and data directory |
| `trustProxy` | `TRUST_PROXY` | Trust forwarded IPs for rate limits; only behind a trusted proxy |

The example offers 30/60-minute meetings, a 30-minute grid, 15-minute buffers,
12-hour notice, a 21-day horizon, and a 150-minute availability timeout. Its hours
are weekdays 10:00-13:00 and 15:00-18:00 in New York. An agent can change the hours,
or offer one-off windows, through the agent API without a redeploy.

Links support `layout=month_view` or `layout=week_view`, `date=YYYY-MM-DD`,
`duration=30`, `tz=Asia/Colombo`, and `timeFormat=12` or `24`. If an access code
is configured, share it separately or include `code=...` in the link.

## Docker

This fork is meant to deploy on XO Launchpad straight from the repo. `config/booking.json`
is not excluded by `.dockerignore`, and the Dockerfile copies `config/` into the image.
`config/agent-token` is excluded. No setup step is required before the build.

```sh
docker build -t yash-book .
docker run -d --name yash-book --restart unless-stopped -p 127.0.0.1:3000:3000 -v yash-book-data:/app/data -e TRUST_PROXY=false yash-book
```

The image includes Yash Sanghvi's settings and the agent token hash; the raw token is excluded.
Use HTTPS through a reverse proxy for public deployments. Mount persistent storage
at `/app/data` and run **one replica**: the store and booking lock are process-local.
See [deployment](docs/deployment.md) for Liftoff, health checks, and backups.

## Development

```sh
npm test
```

The 12 tests cover booking conflicts and holds, authentication, validation,
the agent client, scheduling rules, date boundaries, time zones, and DST.
The UI has also been checked at desktop, tablet, and phone sizes.
GitHub Actions runs the automated suite on pushes and pull requests.

| Path | Contents |
| --- | --- |
| `public/` | Booking UI, status page, calendar helpers, local assets |
| `src/server.js` | HTTP routes, authentication, static files, rate limits |
| `src/booking.js` | Holds, requests, agent actions, freshness checks |
| `src/slots.js`, `src/tz.js` | Slot calculation and time-zone conversion |
| `src/store.js` | Atomic JSON persistence |
| `src/config.js`, `config/booking.example.json` | Settings and example |
| `tools/` | Token setup and agent CLI |
| `test/` | Node's built-in test suite |

Contributions are welcome through issues and pull requests. Describe your change
and run `npm test` before submitting.

## Security and operational limits

- Agent routes require a bearer token and return 404 without valid authentication.
- Private status links keep the guest token in the URL fragment.
- Input validation, rate limits, a form honeypot, and same-origin POST checks are included.
- Browser security headers are set; fonts and assets are served locally.
- Pending and confirmed requests block overlapping slots within a single instance.
  The agent must still recheck the external calendar before sending an invitation.
- JSON files are not encrypted. Protect and back up the data volume.
- The raw agent token, calendar credentials, booking records, logs, and temporary test files
  are excluded from the repository. This fork does commit `config/booking.json`
  (host settings and the token hash only).

## License

[MIT](LICENSE). Inter uses the [SIL Open Font License](public/fonts/LICENSE.txt).
See [third-party notices](THIRD_PARTY_NOTICES.md) for font and branding information.

