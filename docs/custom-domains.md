# Your own domain

An app normally runs at `https://<alias>.apps.it25a.de`. If your team owns a domain (for example `x-poll.de`), the app can run there instead:

| | Default | With the custom domain `x-poll.de` |
|---|---|---|
| Production | `https://x-poll.apps.it25a.de` | `https://x-poll.de` |
| `www` | – | `https://www.x-poll.de` redirects to `https://x-poll.de` |
| Preview of pull request 4 (optional) | `https://x-poll-pr4.apps.it25a.de` | `https://pr4.x-poll.de` |

The old address keeps working and redirects to the new one. You do not need a server, a certificate or an extra workflow: the platform requests the certificate and moves the app by itself. What you do is create a few DNS records at your domain provider.

## Before you start

- The app is registered. It can be public (*Who may open the app* = *Everyone*) or for course members only: the sign-in works on your domain too, see [Course members only](#course-members-only-on-your-domain).
- You can change the DNS records of the domain (log in at your provider, for example Cloudflare, IONOS or Namecheap).
- For previews on your domain: previews are switched on. They follow their own setting (*Who may open the previews*).
- **Every service with a `route` in `app.it25a.yml` must use `host: "@"`.** Additional services (an API, for example) go below a path (`path: /api`). A service with another host (`host: api`) is refused with the message *This app has a custom domain, so every service with a route must use host '@'*. This applies from the moment the domain is registered, so change the manifest first. Details: [`manifest.md`](manifest.md#reachability).

## Step by step

1. **Open the form.** In [`IT25A/apps-registry`](https://github.com/IT25A/apps-registry/issues/new/choose) choose *Custom domain*. Under *What do you want to do* keep *Add or change the custom domain*, then fill in the repository, the domain and the options (the form explains them). The same form removes a domain later (*Remove the custom domain*).
2. **Read the answer of the bot.** It checks your request within a minute and writes a comment with the **exact DNS records** for your domain, including the values to copy. If something is wrong, it says what. Fix it and write `/recheck` below the issue, or edit the issue.
3. **Create the DNS records** at your domain provider, exactly as the comment says. The table below explains what they are for.
4. **A maintainer merges the pull request** that the bot creates.
5. **Wait.** As soon as the records are found, the app moves. Usually it takes a few minutes, mostly for the certificate.

### The DNS records

The comment of the bot lists the records with your values. This is what they mean (`x-poll.de` as example):

| Record | Name | Value | Purpose |
|---|---|---|---|
| `CNAME` | `_acme-challenge` | `<12 characters>.acme.it25a.de` | Lets the platform request the certificate for your domain. The 12 characters are **unique for your claim**, copy them from the bot |
| `A` | `@` (the domain itself) | the IPv4 address from the comment | Points the domain to the platform. At a subdomain such as `myapp.example.org` use a `CNAME` to `apps.it25a.de` instead |
| `CNAME` | `www` | `apps.it25a.de` | Only if `www` is served (default for a domain such as `x-poll.de`) |
| `CNAME` | `*` | `apps.it25a.de` | Only if you use previews (`pr4.x-poll.de`, …) |

Rules that avoid the most common mistakes:

- **No proxy.** At Cloudflare the cloud next to the record must be **grey** (*DNS only*), not orange. The platform must see its own certificate.
- **Do not create `AAAA` records (IPv6) yourself.** If your provider creates them on its own (e.g. Cloudflare when it flattens a `CNAME` at the bare domain), that is fine, as long as they are the IPv6 addresses of `apps.it25a.de`. Any other `AAAA` record is refused, because visitors on IPv6 would end up on a different server.
- A `CNAME` is not allowed at the bare domain (`x-poll.de`) at most providers, and it clashes with e-mail records (`MX`). Use the `A` record there, or the `ALIAS`/`ANAME`/flattened `CNAME` of your provider if it has one.
- Your other records (`MX`, `TXT`, …) are not touched. E-mail on the same domain keeps working.
- The values are not secret. The `_acme-challenge` record only hands the certificate challenge for this one name to the platform; it gives no access to anything else.

## What you will see

The deployer checks the domain on its own and reports a state:

| State | Meaning | What happens |
|---|---|---|
| `pending` | The records are not complete yet, or the certificate is not ready | The app keeps running at the default address. Checked every 10 seconds at first, then every minute, after about an hour every 10 minutes. After 7 days without success the request is marked `failed` |
| `active` | Everything works | The app runs on your domain. The default address redirects to it. Checked once an hour |
| `degraded` | It worked, but a record is missing or the certificate has a problem now | The app stays reachable on **both** addresses (no redirect). Checked every 5 minutes. After 7 days: `failed` |
| `failed` | Gave up | The app runs at the default address again. Nothing is deleted. It is still checked every hour, so it recovers by itself when you fix the records |

You see the state in the [app directory](https://apps.it25a.de) **only while it is not `active`**, as a small label on the card of your app with a **Check now** button. After a fix, press it: the page counts down 20 seconds and then shows the new state. Without the button the platform finds your fix by itself, within the intervals above. For an active domain the card just shows the address.

## What changes for your app

- **The address moves without a new deployment.** When the domain becomes `active` (or goes back), the platform deploys the running version again with the new address in its environment variables. No workflow run is needed.
- **Re-run the workflow once if you use `{{ url.x }}` or `{{ host.x }}` in `build.args`.** Build arguments are baked into the image, so a frontend that was built with the old address keeps it. Until you re-run the workflow, such a frontend can fail to reach its backend (for example with CORS errors). Open the *Actions* tab of your repository, the last run of the deploy workflow, and choose **Re-run all jobs**. It builds the images again with the new address. Placeholders in `environment` need nothing. The simplest way to avoid all of this: let the frontend call the API with a relative address (`/api/...`) instead of a full URL.
- **Sign-in with the course identity provider (OIDC):** the platform accepts the addresses of your custom domain for production and previews automatically. Keep the registered redirect address (for example `https://x-poll.apps.it25a.de/auth/callback`); the path must stay the same.
- **Mail, other subdomains, the rest of the domain** are yours. With the default settings a claim for a bare domain such as `x-poll.de` also covers its subdomains, so no other app can register `blog.x-poll.de` on the platform. A claim for a subdomain (`myapp.example.org`) leaves the rest of the domain alone.

## Course members only on your domain

If the app (or its previews) is set to *Course members only*, visitors sign in as usual. On your domain this works in a slightly different way, which you do not have to do anything for:

1. A visitor opens your address and is sent to the sign-in at `apps.it25a.de` (the first time only).
2. After the sign-in the platform sends the visitor back to your domain with a one-time code. Your domain then receives its own session cookie `it25a_custom`.
3. Your app gets the same two headers as always (`It25a-User`, `It25a-Name`).

Things to know:

- The cookie is valid for your whole domain, including `www` and the previews, so one sign-in covers all of them. Other websites that run on subdomains of the same domain can see the cookie as well. It contains only a random number, and it works only for your domain.
- Signing out at `apps.it25a.de` ends the session on your domain too. A session lasts 8 hours, like on the platform.
- The path `/_it25a/` is reserved on your domain. Your app must not use it.
- Public apps and public previews do not need any of this.

## Something is not working

| Symptom | Likely cause | What to do |
|---|---|---|
| The bot says a record is missing or wrong | Typo, wrong name, or the record is not saved yet | Compare the name and value with the comment. Some providers want only the part before the domain (`_acme-challenge`, not `_acme-challenge.x-poll.de`, and they add the domain themselves). Then press **Check now** or write `/recheck` |
| `pending` for a long time, records look right | A proxy is on (orange cloud), or an `AAAA` record points somewhere else | Switch the proxy off, delete the foreign `AAAA`, press **Check now** |
| `pending` although `_acme-challenge` is right | Waiting for the certificate | Usually minutes. Press **Check now** after a while; if it takes more than an hour, ask a maintainer |
| `degraded` | A record was changed or deleted, or the provider is down | Look at the label for the reason, restore the record, press **Check now** |
| The domain opens but shows an old address inside the app | Build argument with the old address | Re-run the deploy workflow (see above) |
| The deploy workflow fails with *every service with a route must use host '@'* | A service uses `host: api` or another host | Use `host: "@"` with `path: /api` for it |
| The browser shows a certificate warning | The certificate is not ready, or a proxy replaces it | Wait a few minutes; make sure the proxy is off |
| It works for you but not for a friend | DNS caches (the records are new) | Wait a little; another network (for example mobile data) often helps. The TTL of your records decides how long old answers stay |

Check the records yourself:

```bash
dig +short CNAME _acme-challenge.x-poll.de
dig +short A x-poll.de
dig +short AAAA x-poll.de      # nothing, or the same IPv6 address as: dig +short AAAA apps.it25a.de
```

(Windows: `nslookup -type=CNAME _acme-challenge.x-poll.de`.)

## Change or remove the domain

- **Change** options (`www`, previews) or the domain itself: use the same form *Custom domain* with *Add or change the custom domain* and fill in all fields again. A new domain needs new DNS records and goes through the same states.
- **Remove:** use the same form with *Remove the custom domain*. After the merge the app runs at `https://<alias>.apps.it25a.de` again, without a new deployment (re-run the workflow once if you use placeholders in `build.args`). Afterwards you may delete the DNS records. Do that **after** the removal, not before: the platform would otherwise report `degraded` first.
- **A domain that you no longer own** (it expired, for example) must be removed from the registry. Ask a maintainer if you cannot do it yourself.
