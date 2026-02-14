# Installation & Setup

Use this only for first-time setup or recovery.

## 1) Choose CLI

```bash
if command -v ploop >/dev/null 2>&1; then
  PLOOP="ploop"
else
  PLOOP="npx ploop@latest"
fi
```

## 2) Install (if needed)

```bash
npm i -g ploop
```

If global install is blocked, keep using `npx ploop@latest`.

## 3) Sign In

```bash
$PLOOP setup --api-url ${PLOOP_API_URL:-http://localhost:3000}
```

This handles OTP auth only.

## 4) Verify Session

```bash
$PLOOP whoami
```

## 5) Verify API Health

```bash
curl ${PLOOP_API_URL:-http://localhost:3000}/api/health
```

For real-device testing, use your machine LAN IP instead of `localhost`.

## 6) Start Runtime

```bash
$PLOOP start --json
```

`start` registers this terminal session, creates a discussion by default, and starts polling.

Return to [`SKILL.md`](./SKILL.md) and run the runtime loop.
