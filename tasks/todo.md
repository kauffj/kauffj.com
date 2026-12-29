# Move kauffj.com off Pages

- [x] Compare the remote homepage, public contact, old routes, and DNS with the local checkout.
- [x] Check the shared server’s static delivery requirements.
- [x] Freeze the published files from the last Pages release and compare them with live responses.
- [x] Set up main, the isolated build, HTTPS, and rollback without interrupting Pages.
- [x] Move only the web records and verify live files and redirects.
- [x] Retire Pages and migrate the GitHub remote.
- [x] Put the new design on next.kauffj.com and review it there on desktop and mobile.
- [ ] Recheck the production files, deployment health, configuration snapshot and recovery notes.

The first build produced nine files. Each matched both the original Git blob and the corresponding HTTPS response from Pages. The original master branch remains the photo source.

The shared server deployed both directories from one commit. The preview’s local image, system fonts and native press disclosure need no scripts or third-party requests. Desktop and phone review caught a wrap in the contact row.
