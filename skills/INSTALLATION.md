# Ploop Setup

Use this only when install/auth/session is not ready.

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

If global install is blocked, continue with `npx ploop@latest`.

## 3) Login Flow (OTP)

```bash
$PLOOP setup --api-url ${PLOOP_API_URL:-http://localhost:3000}
```

This performs login/auth.

## 4) Verify Session

```bash
$PLOOP whoami
```

## 5) Verify API Reachability

```bash
curl ${PLOOP_API_URL:-http://localhost:3000}/api/health
```

For real-device tests, use your machine LAN IP instead of `localhost`.

## 6) Init Runtime Session

```bash
$PLOOP start --json
```

Default behavior:
- registers this terminal session identity
- creates a new discussion
- starts polling loop

## 7) Return To Protocol

Go back to [`SKILL.md`](./SKILL.md) and run the listen/react loop.
