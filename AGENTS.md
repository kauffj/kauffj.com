# kauffj.com

- `public/` is the existing website. Keep its files identical to the last Pages release at `b6b5e27` while the redesign is under review. The old homepage references the photo on the frozen public `master` branch.
- Keep the site plain HTML, CSS and local assets. The shared static worker runs `npm ci && npm run build` to copy the public files to `dist/`. There are no package dependencies.
- Pushing `main` deploys to the shared server. Read `~/projects/server-config/SERVER.md` before changing hosting. Check changes on the deployed URLs and compare the public files with the original release.
