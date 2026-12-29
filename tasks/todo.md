# Plain homepage preview

- [x] Compare the original homepage and the first preview.
- [x] Restore the original wording and visible links with a small, responsive stylesheet.
- [x] Compare photo placement, check mobile sizing and verify all original destinations.
- [ ] Deploy to next.kauffj.com and verify the live preview and unchanged apex.

# Move kauffj.com off Pages

- [x] Compare the remote homepage, public contact, old routes, and DNS with the local checkout.
- [x] Check the shared server’s static delivery requirements.
- [x] Freeze the published files from the last Pages release and compare them with live responses.
- [x] Set up main, the isolated build, HTTPS, and rollback without interrupting Pages.
- [x] Move only the web records and verify live files and redirects.
- [x] Retire Pages and migrate the GitHub remote.
- [x] Put the new design on next.kauffj.com and review it there on desktop and mobile.
- [x] Recheck the production files, deployment health, configuration snapshot and recovery notes.

Review — The shared server pulled the renamed repository and served both sites from separate directories. All nine original files matched Pages over HTTPS. The old photo URL still works through the frozen `master` branch. The preview loaded only local files and passed layout checks at 18 widths after a fix to the contact row. Both slide decks, redirects, certificate renewal, DNS and deployment checks passed.
