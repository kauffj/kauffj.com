# kauffj.com

- Edit `next/` for design iterations and check [next.kauffj.com](https://next.kauffj.com/) on desktop and mobile. It is public and carries a noindex header. Keep assets local and the page usable without JavaScript.
- `public/` serves [kauffj.com](https://kauffj.com/). Keep it identical to Pages commit `b6b5e27` until Jeremy approves a switch. Its HTML still uses the original public GitHub photo URL. Keep the public `master` branch frozen and the existing raw URL working.
- The static worker runs `npm ci && npm run build` with zero package dependencies. It copies `public/` into `dist/` and seals `next/` alongside it. Keep non-public files out of both directories.
- Pushing `main` deploys both hosts on the shared server. Read `~/projects/server-config/SERVER.md` before hosting changes. After a push check the preview over HTTPS and verify that the apex still matches the original files.
