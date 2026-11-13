# Gridfinity Layout Tool Docker-Host Stack

Template for the self-hosted [Gridfinity Layout Tool](https://github.com/andymai/gridfinity-layout-tool)
(AGPL-3.0). Upstream ships no Dockerfile; this stack serves a prebuilt static
`dist/` from `nginxinc/nginx-unprivileged:alpine`.

Expected live layout:

```text
/opt/stacks/gridfinity-layout-tool/
  .env                  GRIDFINITY_VERSION pin
  Dockerfile
  docker-compose.yml
  nginx.conf
  dist/                 built static export (~33 MB, untracked)
  dist.previous/        prior release, kept for rollback
  incoming/             drop zone for autodeploy dist tarballs
```

Deployment flow:

```sh
cd /opt/stacks/gridfinity-layout-tool
docker compose up -d
```

`dist/` is not tracked here — it is a ~33 MB build output including two
WebAssembly geometry kernels (`brepkit` ~4.8 MB, `occt` ~22 MB). Build it from
an upstream release tag and copy the tree into place:

```sh
git clone https://github.com/andymai/gridfinity-layout-tool
cd gridfinity-layout-tool && git checkout gridfinity-layout-tool-vX.Y.Z
pnpm install && pnpm build
```

Upstream requires **Node >=24 and pnpm >=11**; releases are source-only, with
no prebuilt dist attached. Keep `.env`'s `GRIDFINITY_VERSION` in step with
whatever is in `dist/version.json`.

## Notes

- Container listens on 8080 and is published on **8093**; TLS on **8196** is
  terminated in front of it.
- `absolute_redirect off` is required. Without it a request for `/designer`
  without a trailing slash is redirected to the container's own `:8080`, which
  on the LAN lands the browser on AdGuard Home instead.
- `location /assets/` returns a real 404 for missing files so the SPA fallback
  cannot answer a missing chunk or `.wasm` kernel with `index.html` and a 200.
  Do not add an `add_header` to that block — a nested `add_header` drops every
  inherited one, which would strip COOP/COEP from asset responses.
- COOP `same-origin` + COEP `credentialless` are mandatory: the geometry worker
  needs cross-origin isolation. The bin and baseplate designers hang on a
  spinner without it. Brave suppresses isolation even when the headers are
  correct — see the wiki entity page for that diagnosis.
