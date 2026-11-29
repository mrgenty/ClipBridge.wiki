# Self-hosting the relay

The relay is a Cloudflare Worker with two Durable Objects (`RelayRoom`, `AdmissionGate`) in [`relay/`](https://github.com/mrgenty/ClipBridge/tree/master/relay). It only routes encrypted envelopes, so you do not have to trust whoever runs it. You may still want your own, for control over availability and metadata.

## 1. Deploy the Worker

Requirements: a Cloudflare account (the Workers free plan is enough for personal use) and Node.js 24.

```powershell
cd relay
npm ci
npm test
npx wrangler login
npx wrangler deploy
```

Change `name` in `relay/wrangler.jsonc` if you want a different Worker name. Wrangler prints the address, for example `https://clipbridge-relay.<your-subdomain>.workers.dev`. Your relay URL is then:

```
wss://clipbridge-relay.<your-subdomain>.workers.dev/ws
```

`/health` returns a small JSON status and is useful for an external uptime probe.

To deploy automatically from Git, connect the repository in the Worker settings (**Settings → Builds**) with root directory `/relay`, build command `npm ci && npm test` and build watch path `relay/*`.

## 2. Build the Windows client for your relay

The Windows client connects only to the relay compiled into it. Pass your URL at build time:

```powershell
dotnet publish src/ClipBridge.Windows/ClipBridge.Windows.csproj -c Release -r win-x64 --self-contained true `
  -p:ClipBridgeRelayUrl=wss://clipbridge-relay.<your-subdomain>.workers.dev/ws
```

The publish scripts accept the same value as `-RelayUrl`, or from the `CLIPBRIDGE_RELAY_URL` environment variable. A build without it uses the placeholder `wss://relay.example.invalid/ws`, which cannot connect.

## 3. Android

You do not need to rebuild the Android app. It connects to the relay contained in the pairing QR code, so it follows whatever relay your Windows build uses.

## Operating it

- Limits: 2 devices per room, 1.5 MiB per message, 120 messages and 16 MiB per minute per sender, 120 new rooms per minute per account.
- Do not log request query strings. The WebSocket URL contains public authentication material and the invitation admission secret.
- Set up Cloudflare usage alerts and, ideally, rate limiting on `/ws`.
- Roll back with Cloudflare deployment versions. Never restore old client state.
- When the protocol changes, update the clients first and the relay last.

More in [RELAY_OPERATIONS.md](https://github.com/mrgenty/ClipBridge/blob/master/docs/RELAY_OPERATIONS.md).

## Changing the relay later

The relay URL is part of every pairing. Switching a Windows build to a different relay invalidates existing pairings, and they must be paired again. Keep the old address running until everyone has re-paired.
