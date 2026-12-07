# Deploying Classic Parallax

Live site: [jackiesantana.net](https://jackiesantana.net/). This guide documents the December 2026 Linode deployment. The previous Express app was left running so the domain could be switched back without rebuilding it.

> **Build input:** Use the tested Classic Parallax release bundle (site files and Firebase contact service), not a clean checkout of this repository's original `master`. This PR records the process; it does not add that bundle to source control. Keep the release archive, its SHA-256, and its corresponding source in private release storage.

## 1. Get access and establish the baseline

- In Akamai Cloud Manager, open the Linode assigned to the portfolio. If SSH is unavailable, use **Launch LISH Console**. Sign in with the server's Ubuntu account, not the Cloud Manager username. The account owner enters credentials directly; wait for a shell prompt.
- Identify the Nginx virtual host for the domain and note the current upstream. Verify the old homepage over HTTPS, both the apex and `www`, and confirm there is enough space for a second release. Do not change DNS or reissue certificates when this is a same-server swap.
- Keep the existing upstream running. Back up the active virtual-host config outside any Nginx include directory. Write down the rollback action before making changes.

## 2. Stage and test on Linode

1. Assemble the release: Classic Parallax HTML, CSS, JS, the intended portrait, soundtrack, approved résumé, project thumbnails and demos, plus the server-side contact handler. Run the build and contact checks locally; verify that the mobile project links open their intended destinations. Exclude private files, environment files, keys and any private preview or admin route.
2. Upload the archive by an authenticated transfer to the server, compare `sha256sum` with the recorded build hash, and extract into a new versioned release directory. Do not unpack over the live site's files. Give the service user read access to release code and assets, not write access.
3. Start the new app as an unprivileged service user on a separate **loopback-only** port. Reuse the existing server-side Firebase configuration without copying keys into the release, front-end code, logs, or GitHub. Do not change Firestore rules to make the form work. Use the system's existing credential configuration; validate that the app can start without depending on an interactive shell.
4. Verify the new homepage, portrait, music, résumé and project routes on that port. Check that the contact form rejects invalid data and only reports success after Firestore commits. Submit a clearly labeled synthetic message; confirm the actual document exists in **Firestore Database → `portfolioContact`**. A successful HTTP response alone is not the whole check. Email forwarding is off for this release.
5. Install the persistent service without changing the old service. Validate the service unit (for systemd, `systemd-analyze verify`), start it, and repeat the loopback check against the persistent process. Keep staging out of search; remove only staging's noindex settings when the release is ready to go public.

## 3. Switch traffic and verify

1. Change only the portfolio virtual host's upstream to the verified loopback port. Leave domain names, certificate settings and redirects intact.
2. Run `sudo nginx -t`. If it passes, run `sudo systemctl reload nginx`. If it fails, restore the saved config and validate it before any reload.
3. Open [jackiesantana.net](https://jackiesantana.net/) from outside the server. Verify the Classic design, mobile navigation, project links, profile image, music control, and contact form. Check that `www` also reaches the intended site.
4. Submit one labeled public test and confirm both the success text and the Firestore record. Record the release, test result and location of the rollback copy in the private deployment log. Leave the old upstream running until the new release is stable.

## Roll back

If the new homepage, routing, TLS or contact saves fail, restore the saved virtual host (or point it back at the recorded original upstream). Run `sudo nginx -t`, then `sudo systemctl reload nginx`; verify the original homepage from outside the server. Leave the new release directory and Firestore records intact so nothing is lost while investigating. Rollback should not require a DNS change or a server reboot.
