# kauffj.com

- Edit `next/` for design iterations and check [next.kauffj.com](https://next.kauffj.com/) on desktop and mobile. It is public and carries a noindex header. Keep assets local and the page usable without JavaScript.
- Jeremy writes the bio and the jokes. Use his own published words or edits he supplies. Keep the original phrasing, use plain labels for links and leave private drafts out of Git.
- Edit the video lists directly in `next/videos/index.html` and `next/videos/senate/index.html`. Use the original watch link, publisher and running time. Check that the recording features Jeremy and has video. Keep the homepage picks and counts in sync. Count entries with `grep -c '<li>' next/videos/{,senate/}index.html`. The 2022 campaign originals live on [Odysee](https://odysee.com/@Kauffman:9).
- `public/` serves [kauffj.com](https://kauffj.com/). Keep it identical to the last Pages release until Jeremy approves a switch. Run `git diff --exit-code 8feee32 -- public/` to compare it with the first unchanged import.
- The original homepage loads its photo from the old GitHub URL. Leave `master` at `b6b5e27` and keep the old repository name `kauffj.github.io` free so the link continues to work.
- The static worker runs `npm ci && npm run build` with zero package dependencies. It copies `public/` into `dist/` and seals `next/` alongside it. Keep non-public files out of both directories.
- Pushing `main` deploys both hosts on the shared server. Read `~/projects/server-config/SERVER.md` before hosting changes. After a push check the preview over HTTPS and verify that the apex still matches the original files.
