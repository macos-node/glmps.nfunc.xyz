# glmps.nfunc.xyz

> Public Nostr discography — releases as kind:31237 events.

**Live**: <https://glmps.nfunc.xyz>

## Stack

- [Vite](https://vitejs.dev/) + React 18 + TypeScript
- Tailwind CSS
- [nostr-tools](https://github.com/nbd-wtf/nostr-tools)
- lucide-react

## Nostr

- **Login**: NIP-07 (browser extension) + NIP-55 (Amber callback URI)
- `kind:31237` — release event
- `kind:7` — reactions
- `kind:0` — profile lookup

Owner = `nurture@nfunc.xyz` (`OWNER_NPUB` in `src/config.ts`). Owner-only publish; any signed-in user can react. **nginx vhost needs SPA fallback** for `/r/<naddr>` deep links.

## Develop

```bash
npm install
npm run dev
```

## Build + deploy

```bash
./deploy.sh
```

Refuses unless the checkout is a clean `main` that matches `origin/main` (so a
box that has not pulled can't roll the site back), then builds, rsyncs `dist/`
to the deploy host and checks the live site serves the new build. The script
names the server by an SSH host alias (`nfunc.xyz` in `~/.ssh/config`), which
carries the user, port and key.

> The nginx vhost for this site uses an SPA fallback:
> `location / { try_files $uri $uri/ /index.html; }`
> so client-side routes resolve. A reference copy is in
> `nginx-glmps.nfunc.xyz.conf`.

## The two forks

glmps is published twice, from two repos that differ only in a handful of
per-site files: the coral one and this monochrome one. An earlier emerald one
is archived. Both carry all three themes; tapping the `glmps` wordmark cycles them.
This fork's default is `mono`.

---

_Sister repo: <https://github.com/macos-node/glmps.upleb.uk> · archived: <https://github.com/adjmx/glmps.fizx.uk>_
