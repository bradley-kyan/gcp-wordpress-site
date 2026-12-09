# Jetpack connection: the 403 on xmlrpc.php (December 2026)

Research only. Nothing on the live site, Cloudflare, DNS, WordPress or the VM was changed while writing this. All requests to the public site were anonymous GETs (plus one anonymous XML-RPC POST to `/xmlrpc.php`, which Cloudflare blocked before it reached WordPress).

- Site: https://kbradl.sbs (self-hosted WordPress 7.1.3, Jetpack 16.4, Wordfence 9.2.0), WordPress.com blog ID 258895792
- Infra: this repo, `src/infra/codebase` (Cloudflare tunnel + Access in front of a Docker WordPress on a GCE e2-micro)
- Date of checks: 9 Dec 2026, UTC
- Hosting note: the owner says the site is hosted locally, on their own machine, not on the GCE VM in this repo. The findings don't depend on where it runs. Every public response came through Cloudflare (`server: cloudflare`, the Access redirect on `wp-login.php`, the tunnel-served REST answers), so the Cloudflare rules in `edge.tf` and `access.tf` apply wherever the origin is. Only the Apache layer and option 2B's VM steps assume this repo's compose stack. On a local host, apply the `apache.conf` change wherever that file is mounted, then restart the WordPress container.

## Summary

1. **The 403 comes from this repo's own Cloudflare WAF custom rule "Block xmlrpc"** (`src/infra/codebase/edge.tf:14`). It blocks every request whose path contains `/xmlrpc.php`, from any IP, including WordPress.com. Behind it, Apache denies `xmlrpc.php` too (`src/infra/codebase/vm/apache.conf:5`). So removing only one layer would still return 403.
2. **The alternate endpoint works and is the better choice.** WordPress.com now posts to `https://kbradl.sbs/?for=jetpack&jetpack=comms`. Both block layers leave it alone, it serves only `jetpack.*` methods, and it needs Jetpack's request signatures. **Recommendation: stay on it and make no infra change.**
3. **The missing post tools have nothing to do with the 403.** The tool list was the same before and after the endpoint switch. The connector is also missing `docs`, a read-only tool that its own instructions say exists. So something above the site is filtering the tool list: the claude.ai connector's tool permissions, or the WordPress.com account's MCP settings (Write group, site exceptions, or a "Read only" approval). The owner can fix this in settings, with no infra change.

## 1. What returns the 403 on /xmlrpc.php

### Evidence

| Request (anonymous) | Result | Answered by |
|---|---|---|
| `GET /xmlrpc.php` | `403`, `server: cloudflare`, cf-ray `a67003896fae8a31-CMH`, HTML page "Attention Required! \| Cloudflare … Sorry, you have been blocked … This website is using a security service" | Cloudflare edge (WAF block page) |
| `POST /xmlrpc.php` (`demo.sayHello`) | `403` | Cloudflare edge |
| `GET /xmlrpc.php?for=jetpack` | `403` | Cloudflare edge |
| `GET /wp-json/`, `/?rest_route=/`, `/wp-json/jetpack/v4` | `200` JSON | WordPress (via tunnel) |
| `GET /?for=jetpack&jetpack=comms` (alternate endpoint) | `405` `XML-RPC server accepts POST requests only.` | WordPress (expected answer to a GET) |
| `GET /wp-login.php` | `302` to `black-snow-d893.cloudflareaccess.com` | Cloudflare Access |

The block page is Cloudflare's generic WAF "block" response, which returns HTTP 403 by default. That matches WordPress.com's error text exactly: "transport error - HTTP status code was not 200 (403)". The same 403 came back for every authentication mode (blog token, user token, none), so the request was refused before any WordPress code ran.

### Configuration in this repo

`src/infra/codebase/edge.tf`, the zone's only custom firewall rule (added in f2ceaf9, "Rework the entire infra because of PHP2Shell"):

```hcl
rules = [{
  description = "Block xmlrpc"
  expression  = "http.request.uri.path contains \"/xmlrpc.php\""
  action      = "block"
}]
```

There's no IP exception, so WordPress.com's servers are blocked too.

`src/infra/codebase/vm/apache.conf`, a second, independent layer at the origin:

```apache
<Files xmlrpc.php>
  Require all denied
</Files>
```

Even with the Cloudflare rule removed, Apache would still answer 403 (from Apache, not Cloudflare). I can't see this from outside because the edge blocks first, so it's an inference from the config.

### Ruled out

- **Cloudflare Access / Zero Trust**: the Access apps cover only `wp-admin*`, `wp-login.php*` (owner email) and a bypass for `admin-ajax.php` (`access.tf`). An Access denial is a 302 redirect to `*.cloudflareaccess.com`, not a 403 block page.
- **Tunnel ingress**: `tunnel.tf` sends every other path on the apex host to `http://wordpress:80`. There's no rule for xmlrpc.
- **Wordfence**: in 9.2.0, the Login Security option "Disable XML-RPC authentication" works through WordPress's `xmlrpc_enabled` filter, which returns an XML-RPC fault, not an HTTP 403 page. Wordfence code never ran here, because the request was stopped at the edge.
- **Security plugin replacing xmlrpc.php**: same reason.

### Ranked root cause

1. **Cloudflare custom rule "Block xmlrpc"** (certain: matching block page and cf-ray).
2. Apache `<Files xmlrpc.php> Require all denied` (certain from config, hidden behind #1).

### Open question (does not change the fix)

The rule has existed since the Oct 2026 rework, but WordPress.com only flagged it on 9 Dec. `last_contact` is still `2026-12-08T18:39:30Z` after the switch, per a status check at about 9 Dec. Likely explanations:

- Jetpack's connection *setup* falls back to the REST API when XML-RPC is blocked (Automattic/jetpack#8230), so connecting worked.
- Most day-to-day traffic is site-to-WordPress.com (outbound), which isn't affected.
- Only the inbound health probes and a few inbound features need XML-RPC.

To confirm, open Cloudflare dashboard → Security → Events, filter Rule = "Block xmlrpc" and ASN = 2635 (Automattic), and look at when the first hit was.

## 2. Allow xmlrpc.php for Jetpack, or stay on the alternate endpoint?

### What the alternate endpoint is (from Jetpack 16.4 source)

`jetpack_vendor/automattic/jetpack-connection/src/class-manager.php`, `setup_xmlrpc_handlers()` and `alternate_xmlrpc()`:

- URL: a POST to the front controller, `https://kbradl.sbs/?for=jetpack&jetpack=comms` (not `/xmlrpc.php`).
- The code comment says it exists because "a lot of hosts use a hammer approach … and just blanket block all requests to /xmlrpc.php".
- It defines `XMLRPC_REQUEST`, serves the request from `template_redirect`, and **removes every XML-RPC method that isn't `jetpack.*`** (`remove_non_jetpack_xmlrpc_methods`). So core methods (`wp.getUsersBlogs`, `system.multicall`, `pingback.ping`) aren't available there.
- It clears cookies and removes all `authenticate` filters except Jetpack's own signature check (`require_jetpack_authentication`).
- Which endpoint WordPress.com uses is stored on WordPress.com's side and set by the connector's `switch_endpoint` action. I found no official Jetpack support page that documents it. Jetpack's public docs still describe XML-RPC as the main transport ("we intend to stick with XML-RPC for as long as we can", jetpack.com/support/jetpack-and-xml-rpc/).

### Jetpack's published IP ranges (checked 9 Dec 2026)

`https://jetpack.com/ips-v4.txt` (also `.json`; the support page was last updated 28 Oct 2026):

```
122.248.245.244/32
54.217.201.243/32
54.232.116.4/32
192.0.80.0/20
192.0.96.0/20
192.0.112.0/20
195.234.108.0/22
192.0.64.0/18
```

The page says "These IP addresses are subject to change", that WordPress.com "connects to your site over IPv4 only", and that the allowlist shouldn't be applied site-wide. It recommends a Cloudflare rule of the form `(http.request.uri.path contains "xmlrpc.php" and not ip.src in {…})`. Some third-party guides use only `192.0.64.0/18` or ASN 2635, which leaves out the three `/32` addresses and `195.234.108.0/22`, so they'd block real Jetpack traffic.

### Options

| | A. Stay on alternate endpoint **(recommended)** | B. Allow xmlrpc.php from Jetpack IPs | C. A plus a Cloudflare rule limiting `?for=jetpack` to Jetpack IPs |
|---|---|---|---|
| Change needed | None | `edge.tf` rule + `apache.conf`, then `terragrunt apply`, then re-run the VM startup script and restart Apache | One more custom rule in `edge.tf`, then `terragrunt apply` |
| Exposure | `/xmlrpc.php` stays closed to everyone at two layers. The alternate endpoint is public but serves only signed `jetpack.*` methods. | `/xmlrpc.php` with **all** core methods (brute force through `wp.getUsersBlogs`/`system.multicall`, pingbacks) is open to Automattic's ranges. Any WordPress.com-hosted code or user that can make requests from those ranges can reach it. | Same as A, and unsigned requests to the alternate endpoint from anywhere else are dropped at the edge |
| Upkeep | Nothing | The IP list must be kept in sync in **two** places (Cloudflare and Apache). If it drifts, the connection breaks again without warning. | The IP list must be kept in sync in one place. If it drifts, the connection breaks without warning. |
| Fragility | Depends on a feature that is in the code but undocumented, and on WordPress.com keeping the setting (see §3) | Uses Jetpack's documented main path | Both: undocumented feature and IP drift |
| Effort | 0 | About 30–45 min plus a VM step over SSH | About 15 min |
| Fits the repo's intent ("Rework … because of PHP2Shell") | Yes | Re-opens a surface the rework closed on purpose | Yes |

**Recommendation: A.** It's already in place and healthy. It keeps `xmlrpc.php` closed at both layers, and the alternate endpoint's attack surface is smaller than `xmlrpc.php` even with an IP allowlist. Option C adds little: the endpoint already rejects unsigned calls except Jetpack's own authorize and bootstrap methods, which `xmlrpc.php` would expose the same way. It would also add a failure mode that is easy to miss. Keep B as the fallback if WordPress.com ever drops the alternate endpoint.

If B is chosen later, here are the exact edits. They're not applied.

```hcl
# edge.tf
expression = "http.request.uri.path contains \"/xmlrpc.php\" and not ip.src in {122.248.245.244/32 54.217.201.243/32 54.232.116.4/32 192.0.80.0/20 192.0.96.0/20 192.0.112.0/20 195.234.108.0/22 192.0.64.0/18}"
```

```apache
# apache.conf: mod_remoteip already sets the client IP from CF-Connecting-IP.
# The origin is reachable only through the tunnel, so Cloudflare sets that header.
<Files xmlrpc.php>
  Require ip 122.248.245.244 54.217.201.243 54.232.116.4 192.0.80.0/20 192.0.96.0/20 192.0.112.0/20 195.234.108.0/22 192.0.64.0/18
</Files>
```

Then run `terragrunt apply` in `src/infra/env/prod`. Because `apache.conf` is delivered through the instance's startup-script metadata, also run `sudo google_metadata_script_runner startup` on the VM, followed by `sudo docker compose -f /opt/wordpress/compose.yaml restart wordpress` (or reboot the VM).

## 3. Keeping the alternate endpoint healthy

The endpoint needs WordPress.com's anonymous POST to `https://kbradl.sbs/?for=jetpack&jetpack=comms` to reach WordPress's front controller unchanged. Things that would break it:

**Cloudflare (edge.tf, dashboard)**
- Any custom or managed rule that matches the query string `for=jetpack` / `jetpack=comms`, or POSTs to `/`. For example, a broadened "block xmlrpc" rule that matches `XMLRPC` or query strings.
- Bot Fight Mode / Super Bot Fight Mode, "Block AI bots", Under Attack mode, or a JS/managed challenge on `/`. WordPress.com's servers can't solve challenges.
- A rate-limiting rule on POST `/`.
- A Cloudflare Access application covering `kbradl.sbs/` or `kbradl.sbs/*`. Today Access covers only `wp-admin*` and `wp-login.php*`.
- Changing the tunnel ingress so the apex catch-all no longer goes to `http://wordpress:80`.
- Moving the site to another hostname without reconnecting Jetpack.

**Local host uptime**
- WordPress.com can only reach the endpoint while the machine is awake, online and running the `cloudflared` and `wordpress` containers. If the host sleeps, reboots without the containers restarting, or loses its connection, Cloudflare returns 502/530 (error 1033, tunnel offline). WordPress.com then reports the site as unreachable, which can look like a broken endpoint. Keep the containers on `restart: unless-stopped` and turn off sleep on the host. A brief outage recovers by itself, so there's no need to switch endpoints again unless the status check still shows errors once the site is back.

**Origin (apache.conf, compose)**
- Apache rules on `index.php` or on that query string. The existing `<Files xmlrpc.php>` rule doesn't affect it.
- Container memory pressure. `MaxRequestWorkers 6` and `mem_limit: 384m` are tight, so a 5xx under load looks the same as a broken endpoint.

**WordPress**
- Deactivating or disconnecting Jetpack. After a disconnect and reconnect, WordPress.com may go back to `/xmlrpc.php` (not verified). Run the status check again and switch back if needed.
- Plugins that take over `template_redirect` before Jetpack: maintenance or coming-soon mode, redirect plugins, full-page cache plugins that answer before WordPress loads.
- Changing `WP_HOME` / `WP_SITEURL` (set in `compose.yaml.tftpl`).
- Wordfence firewall rules or "Disable XML-RPC authentication". This is probably fine, since Jetpack's methods use their own signature auth rather than `login()`, but check after changing Wordfence settings.

**WordPress.com side**
- WordPress.com stores the endpoint choice. If it's reset, the health check will show the 403s again. The fix is the connector's `switch_endpoint` again (owner approval needed).

**How to check (read-only)**
- WordPress.com connector: Jetpack connection status for `kbradl.sbs` should show `healthy: true`, `errors: []`, `recommended_action: none`. As of 9 Dec it does.
- WP Admin → Jetpack → Debug ("Connection test") should report no XML-RPC errors.
- `curl -s -o /dev/null -w '%{http_code}' 'https://kbradl.sbs/?for=jetpack&jetpack=comms'` should return `405` (WordPress's XML-RPC server refusing GET). A `403` or `503` with `server: cloudflare` and an HTML body means the edge is blocking or challenging it.
- `curl -s -o /dev/null -w '%{http_code}' https://kbradl.sbs/xmlrpc.php` should still return `403`, which shows the block is still in place.

## 4. Why the connector offers no post tools, and how to get drafts

### Evidence
- In cloud sessions, the WordPress connector exposed exactly 5 tools: Jetpack connection (status/repair), Jetpack connection status, 2 Stats tools and domain transfer-in readiness. This was the same before and after the endpoint switch, and the same again when the connector reconnected during this session.
- The connector's own server instructions mention a `docs` tool, post create/edit flows and "remote ability tools" for Jetpack sites. None of them were exposed, **not even the read-only `docs` tool**.
- Official sources (read 9 Dec 2026):
  - wordpress.com/support/mcp: "Self-hosted WordPress sites connected through Jetpack can also use MCP, with no Jetpack plan required."
  - jetpack.com/support/…/mcp: "AI agents are free to connect on every Jetpack site, including sites on the Free plan."
  - Some third-party blogs say a paid plan is needed after 30 Nov 2026. No official page says so.
- Tool availability "depend[s] on the MCP settings on the user's WordPress.com account, the site's plan, and the user's role on the site" (developer.wordpress.com/docs/mcp). Read and Write are separate groups, and choosing "Read only" when approving the connection "turns off all Write tools". Site-level settings can disable tools for all users, and the account can exclude sites ("Site exceptions"). Clients cache tool lists.
- Post tools (`wpcom-mcp-posts-create` / `-update`) are listed in the tools reference with no plan requirement, under Write → Content Authoring.
- No official source links the Jetpack transport (XML-RPC vs alternate) to which tools appear.

### Ranked causes
1. **Tools turned off in claude.ai's connector settings** (or capped by an org admin). This fits best, because even the read-only `docs` tool is missing.
2. **WordPress.com account MCP settings**: Write tools off, "Read only" chosen when the connector was approved, or kbradl.sbs listed under site exceptions.
3. **Site-level AI tools overrides** (WordPress.com site Settings → AI tools, or WP Admin → Jetpack → Jetpack AI → "MCP and Connectors").
4. The XML-RPC 403 or the plan. Unlikely, given the evidence above.

### Options for drafts

| | A. Turn on WordPress.com MCP write tools **(recommended)** | B. Core REST API + Application Password | C. Draft locally, paste into the editor |
|---|---|---|---|
| What changes | Account and connector settings only | Wordfence setting + a stored credential | Nothing |
| Security | Uses the existing WordPress.com OAuth link, scoped by the Read/Write groups. Writes are confirmed in the client. | A long-lived password that can do anything its user can, through `/wp-json` (which is not behind Cloudflare Access). Wordfence 9.2.0 **disables Application Passwords by default** (`loginSec_disableApplicationPasswords = true`). The site's REST index shows no `application-passwords` auth, which matches that, so this means turning a Wordfence protection off. | None |
| Effort | About 5 min | About 20 min (Author-role user, Wordfence toggle, app password, environment secret) | Manual for each post |

**Recommendation: A.** Steps for the owner, all in their own browser:
1. https://my.wordpress.com/me/preferences/mcp: turn on "Enable MCP access", make sure **Write → Content Authoring** (posts) is on, and make sure kbradl.sbs isn't listed under site exceptions.
2. In the site's settings (WordPress.com → kbradl.sbs → Settings → AI tools, or WP Admin → Jetpack → Jetpack AI → MCP and Connectors), check that post create/update aren't disabled for the site.
3. https://claude.ai/customize/connectors → WordPress: sign in again if asked (an expired connector sign-in can also hide tools). Then under tool permissions, allow the post tools (and `docs`). "Ask before use" is fine for writes. If an organization admin has capped the connector, the option to allow them won't be shown. If the connector was approved as "Read only", disconnect it and reconnect with Read and Write.
4. Start a **new** cloud session, since tool lists are cached per session.

**Check it worked:** the new session lists `wpcom-mcp-posts-create` (and `docs`). Then ask it to create a one-line test post with `status: draft`, confirm in WP Admin → Posts → Drafts that it's there and **not published**, and delete it.

If B is ever chosen: create a dedicated **Author**-role user (not the admin), turn off Wordfence → Login Security → "Disable WordPress application passwords", create the app password under that user's profile, and save it as an environment secret for host `kbradl.sbs` through the cloud session's credential form. Never paste it into chat. Revoke it when it's no longer needed.

## Recommended fix, for approval

1. **Jetpack transport:** keep the alternate endpoint (option 2A). No change to `edge.tf`, `apache.conf`, Cloudflare or WordPress. Re-check health with the status tool after any Cloudflare, Wordfence or Jetpack change, and after any reconnect.
2. **Post drafts:** the owner turns on WordPress.com MCP write tools and allows them in claude.ai's connector settings (option 4A, steps above), then opens a new session.
3. Optional: look at Cloudflare Security Events for rule "Block xmlrpc" with ASN 2635 to date when WordPress.com first got blocked.

## Sources
- This repo: `src/infra/codebase/edge.tf`, `access.tf`, `tunnel.tf`, `vm/apache.conf`, `vm/compose.yaml.tftpl`
- Jetpack 16.4 plugin source (downloads.wordpress.org), `jetpack_vendor/automattic/jetpack-connection/src/class-manager.php`
- Wordfence 9.2.0 plugin source, `lib/wfConfig.php`, `lib/wordfenceClass.php`, `modules/login-security/classes/controller/wordfencels.php`
- https://jetpack.com/support/how-to-add-jetpack-ips-allowlist/ and https://jetpack.com/ips-v4.txt
- https://jetpack.com/support/getting-started-with-jetpack/fixing-jetpack-connection-issues/
- https://jetpack.com/support/jetpack-and-xml-rpc/
- https://github.com/Automattic/jetpack/issues/8230
- https://developers.cloudflare.com/support/third-party-software/content-management-system-cms/wordpress-jetpack-and-cloudflare/
- https://wordpress.com/support/mcp/
- https://developer.wordpress.com/docs/mcp/ and https://developer.wordpress.com/docs/mcp/tools-reference/
- https://jetpack.com/support/create-better-content-with-jetpack-ai/mcp/
