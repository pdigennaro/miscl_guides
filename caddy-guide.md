# The Complete Caddy Guide

A practical, end-to-end guide to Caddy 2: installing it, writing Caddyfiles, running it in production, and fixing it when it misbehaves.

> **Version note.** This guide targets Caddy 2.x and was written in November 2026 against **Caddy 2.11.9**. Caddy v1 is long dead and its config syntax is incompatible, so ignore any tutorial that uses `caddy -conf` or directives like `proxy` and `tls off`. Run `caddy version` to see what you have, and read the [release notes](https://github.com/caddyserver/caddy/releases) before upgrading: several 2.11 patch releases carry security fixes and hardening-related breaking changes (summarized in [section 16](#16-upgrading)).

> **How the examples were checked.** The new static site, hybrid routing and staging examples were reviewed against the documentation only. The original guide reports that each supported standalone example was run through `caddy adapt` and `caddy validate` on the stock 2.11.9 binary, so their syntax is known to be accepted. Many were also run against a live server and checked with `curl`: path matchers, directive ordering, `handle_path`, forwarded headers, error pages, redirects, the SPA, CORS, basic-auth, IP-allowlist, maintenance-mode and body-limit recipes, log filtering, the admin API calls, metrics, and the items listed at the start of Part II. Not exercised live: PHP, forward auth, active health checks, and public-CA certificate issuance. A December 2026 pass re-ran every `caddyfile` block through `caddy validate` on 2.11.9; all passed except the three that need a plugin. Three kinds of example could **not** be validated at all and are marked where they appear: configs that need a plugin (DNS providers, rate limiting, layer 4, Redis storage), the Go module source in section 22, and anything that depends on a real public domain, a CDN, systemd or Docker.

---

## Table of contents

1. [What Caddy is and when to use it](#1-what-caddy-is-and-when-to-use-it)
2. [Installation](#2-installation)
3. [Five-minute quick start](#3-five-minute-quick-start)
4. [Core concepts](#4-core-concepts) — [Forward and reverse proxies](#forward-and-reverse-proxies)
5. [The Caddyfile in depth](#5-the-caddyfile-in-depth)
6. [Recipes](#6-recipes) — [Subfolders and subdomains](#subfolders-and-subdomains)
7. [HTTPS and TLS](#7-https-and-tls) — [Test with Let’s Encrypt](#testing-without-burning-rate-limits)
8. [Running Caddy in Docker](#8-running-caddy-in-docker)
9. [Running Caddy under systemd](#9-running-caddy-under-systemd)
10. [The admin API and JSON config](#10-the-admin-api-and-json-config)
11. [Logging and metrics](#11-logging-and-metrics)
12. [Plugins and custom builds](#12-plugins-and-custom-builds)
13. [Security hardening](#13-security-hardening)
14. [Performance tuning](#14-performance-tuning)
15. [Troubleshooting](#15-troubleshooting)
16. [Upgrading](#16-upgrading)

**Part II: Advanced**

17. [Reverse proxy internals](#17-reverse-proxy-internals)
18. [Advanced Caddyfile techniques](#18-advanced-caddyfile-techniques)
19. [PKI and advanced TLS](#19-pki-and-advanced-tls)
20. [JSON config and API automation](#20-json-config-and-api-automation)
21. [Observability in depth](#21-observability-in-depth)
22. [Extending Caddy](#22-extending-caddy)
23. [Operating at scale](#23-operating-at-scale)

**Reference**

24. [Cheat sheet](#24-cheat-sheet)
25. [Further reading](#25-further-reading)

---

## 1. What Caddy is and when to use it

Caddy is an open-source web server and reverse proxy written in Go, licensed under Apache 2.0. It ships as a single static binary with no runtime dependencies.

What sets it apart:

- **Automatic HTTPS.** Give a site a domain name and Caddy obtains a certificate, renews it, and redirects HTTP to HTTPS, with no extra configuration.
- **A small config language.** A working reverse proxy with TLS is two lines.
- **Modern protocols by default.** HTTP/1.1, HTTP/2 and HTTP/3 (QUIC) are all on out of the box.
- **Live reconfiguration.** Config reloads are graceful and zero-downtime, driven by a REST API.
- **Modular design.** Almost everything is a module, and you can compile extra modules in (DNS providers, rate limiting, layer-4 proxying, WAFs).
- **Memory safety.** Being written in Go rules out a class of bugs common in C servers.

### Caddy vs. the alternatives

| | Caddy | nginx | Traefik | Apache |
|---|---|---|---|---|
| Automatic HTTPS | Built in, on by default | External tool (certbot, acme.sh) | Built in, needs config | External tool |
| Config style | Caddyfile or JSON | Custom DSL | YAML/TOML + labels | Custom DSL + `.htaccess` |
| Zero-downtime reload | Yes | Yes | Yes (dynamic) | Graceful restart |
| HTTP/3 | On by default | Supported, opt-in | Supported, opt-in | No (as of writing) |
| Container auto-discovery | Via plugin | No | Core feature | No |
| Extending | Go modules, recompile | C modules / Lua / njs | Plugins | C modules |

**Pick Caddy when** you want HTTPS handled for you, a config you can read in one sitting, or you front a handful to a few thousand sites and services.

**Look elsewhere when** you depend on nginx-specific modules, need `.htaccess` semantics, or want label-driven container routing as a first-class feature (Traefik's home turf, though `caddy-docker-proxy` covers much of it).

---

## 2. Installation

### Debian / Ubuntu / Raspberry Pi OS

```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' \
  | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' \
  | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy
```

The package creates a `caddy` user, installs a systemd unit, and starts the service with `/etc/caddy/Caddyfile`.

### Fedora / RHEL / CentOS Stream

```bash
sudo dnf install 'dnf-command(copr)'
sudo dnf copr enable @caddy/caddy
sudo dnf install caddy
sudo systemctl enable --now caddy
```

### Arch Linux

```bash
sudo pacman -S caddy
```

### macOS

```bash
brew install caddy
brew services start caddy   # optional: run as a background service
```

### Windows

```powershell
winget install CaddyServer.Caddy
# or: choco install caddy
# or: scoop install caddy
```

### Docker

```bash
docker run -d --name caddy \
  -p 80:80 -p 443:443 -p 443:443/udp \
  -v "$PWD/conf":/etc/caddy:ro \
  -v caddy_data:/data \
  -v caddy_config:/config \
  caddy:2
```

Put your `Caddyfile` in `./conf` first. See [section 8](#8-running-caddy-in-docker) for a full Compose setup.

### Static binary

Download a build for your platform from <https://caddyserver.com/download> (where you can also tick plugins to include) or from the GitHub releases page, then:

```bash
chmod +x caddy
sudo mv caddy /usr/local/bin/
caddy version
```

If you run a manually installed binary as a non-root user, allow it to bind ports 80 and 443:

```bash
sudo setcap cap_net_bind_service=+ep /usr/local/bin/caddy
```

### Where things live (Linux package install)

| Path | Purpose |
|---|---|
| `/usr/bin/caddy` | The binary |
| `/etc/caddy/Caddyfile` | Main config |
| `/var/lib/caddy/.local/share/caddy/` | Data dir: certificates, keys, local CA. **Back this up.** |
| `/var/lib/caddy/.config/caddy/` | Config dir: last-applied JSON autosave |
| `/usr/share/caddy/` | Default web root with the welcome page |
| `journalctl -u caddy` | Logs |

---

## 3. Five-minute quick start

You don't need a config file to try Caddy.

**Serve the current directory:**

```bash
caddy file-server --listen :8080 --browse
```

**Reverse proxy to a local app with HTTPS on localhost:**

```bash
caddy reverse-proxy --from localhost --to :3000
```

Caddy generates a locally trusted certificate for `localhost`. It may ask for your password once to install its root CA into the system trust store.

**Now with a Caddyfile.** Create a file named `Caddyfile`:

```caddyfile
localhost {
	respond "Hello from Caddy"
}
```

Run it from the same directory:

```bash
caddy run
```

Visit <https://localhost>. Edit the file, then apply changes without downtime:

```bash
caddy reload
```

**A real site.** Point a DNS A/AAAA record at your server, open ports 80 and 443, and write:

```caddyfile
example.com {
	reverse_proxy localhost:3000
}
```

That is the whole config. Caddy gets a certificate from a public CA, redirects HTTP to HTTPS, and proxies to your app.

---

## 4. Core concepts

### Forward and reverse proxies

Imagine opening `https://example.com/api/users` from your office. **Both kinds of proxy can handle that same request.** The difference is who chose the intermediary and what decision it makes.

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as Office forward proxy
    participant C as Caddy at example.com
    participant A as API
    B->>F: CONNECT example.com on port 443
    F->>C: Open TCP connection
    F-->>B: Tunnel ready
    B->>C: HTTPS through tunnel, GET /api/users
    C->>A: GET /api/users
    A-->>C: JSON response
    C-->>B: HTTPS response through tunnel
```

- **Forward proxy.** Your office configures the browser to send outbound connections through a gateway. You choose the destination. The gateway can allow or deny the connection. In an ordinary HTTPS tunnel it sees the destination host and port, while the URL path stays encrypted.
- **Reverse proxy.** The site operator points the domain at Caddy. Caddy terminates HTTPS, reads the host and path, and selects a backend. The browser only needs the public URL.

Try the same URL from home without the office proxy. The forward proxy drops out of the picture. Caddy still routes the request to the API. “Reverse” describes which side the proxy serves. Requests and responses travel both ways in either case.

On a VPS, this lets several apps share one public IP and HTTPS port. Caddy can manage certificates, compression, logs and load balancing centrally. Bind host-based backends to loopback or use a private [Docker network](#8-running-caddy-in-docker) without publishing backend ports. Adding a proxy alone leaves any previously exposed ports accessible.

### Two config formats, one truth

Caddy's native config is **JSON**. The **Caddyfile** is a friendlier format that gets *adapted* into JSON at load time. Everything expressible in a Caddyfile is expressible in JSON; the reverse is not always true.

```bash
caddy adapt --config Caddyfile --pretty   # see the JSON your Caddyfile becomes
```

Use the Caddyfile for hand-written configs. Use JSON when config is generated by software or when you need a feature the Caddyfile doesn't expose.

### The admin API

A running Caddy listens on `localhost:2019` for config changes. `caddy reload`, `caddy stop` and friends are thin clients for that API. Reloads are atomic: if the new config is invalid, the old one keeps running.

### Automatic HTTPS

Any site whose address is a hostname gets HTTPS automatically:

- **Public domain names** get certificates from Let's Encrypt via ACME. If you set the global `email` option, ZeroSSL is added as a fallback issuer.
- **`localhost`, IPs and internal names** get certificates from Caddy's own local CA.
- **HTTP on port 80 redirects** to HTTPS.

HTTPS is skipped if the site address starts with `http://` or uses only a port such as `:8080`.

### Modules

Caddy is a small core plus modules: `http.handlers.reverse_proxy`, `tls.issuance.acme`, `dns.providers.cloudflare`, and so on. Standard modules ship in the official binary; others are compiled in (see [section 12](#12-plugins-and-custom-builds)).

```bash
caddy list-modules
```

### Storage

Certificates, private keys and ACME account data live in the **data directory**. Lose it and Caddy re-issues everything, which can hit CA rate limits. In containers this must be a persistent volume. Multiple Caddy instances sharing the same storage (a shared filesystem or a storage plugin such as Redis or Consul) coordinate certificate management as a cluster automatically.

---

## 5. The Caddyfile in depth

### Structure

```caddyfile
# 1. Global options block (optional, must be first)
{
	email admin@example.com
}

# 2. Snippets (optional, reusable fragments)
(common) {
	encode zstd gzip
}

# 3. Site blocks
example.com {
	import common
	reverse_proxy localhost:3000
}

www.example.com {
	redir https://example.com{uri} permanent
}
```

Rules worth knowing:

- Indent with tabs; `caddy fmt --overwrite` normalizes formatting.
- An opening `{` must end its line; a closing `}` sits on its own line. Where this guide's text and tables show something like `request_body { max_size 25MB }` on one line, that is shorthand: Caddy rejects it, so spread it over several lines in the file.
- Comments start with `#`.
- If the file contains exactly one site, the braces around the site block are optional.
- Quote values containing spaces with `"double quotes"` or `` `backticks` ``.

### Site addresses

| Address | Meaning |
|---|---|
| `example.com` | HTTPS on 443, public certificate, HTTP redirect |
| `example.com, www.example.com` | Several names, same config |
| `*.example.com` | Wildcard (needs the DNS challenge) |
| `localhost` | HTTPS with a locally trusted certificate |
| `:8080` | Any hostname on port 8080, plain HTTP |
| `http://example.com` | Plain HTTP only |
| `example.com:8443` | HTTPS on a custom port |
| `192.168.1.10` | HTTPS with an internal-CA certificate |

### Directives

Directives are the keywords that do things. The most used:

| Directive | Purpose |
|---|---|
| `reverse_proxy` | Proxy to backends, with load balancing and health checks |
| `file_server` | Serve static files |
| `root` | Set the site root directory |
| `php_fastcgi` | Proxy to PHP-FPM with sane defaults |
| `encode` | Compress responses (zstd, gzip) |
| `redir` | Send an HTTP redirect |
| `rewrite` | Internally rewrite the request URI |
| `uri` | Manipulate the URI (strip prefix, replace) |
| `try_files` | Rewrite to the first file that exists |
| `handle` | Mutually exclusive group of directives |
| `handle_path` | Like `handle`, but strips the matched path prefix |
| `route` | Group of directives evaluated in literal order |
| `respond` | Return a hard-coded response |
| `header` | Set or remove response headers |
| `request_header` | Set or remove request headers |
| `basic_auth` | HTTP Basic authentication |
| `forward_auth` | Delegate auth to an external service |
| `tls` | Customize TLS for the site |
| `log` | Enable and configure access logging |
| `handle_errors` | Custom error handling |
| `import` | Include a snippet or file |
| `templates` | Server-side templating of responses |
| `request_body` | Limit request body size |
| `bind` | Bind the site to specific interfaces |
| `abort` / `error` | Drop the connection / trigger an error |

### Directive order (the #1 source of confusion)

Directives in a site block are **not** executed in the order you write them. Caddy sorts them into a fixed, built-in order. Abbreviated, it runs roughly:

```text
map → vars → root → header → request_body → redir → rewrite → uri → try_files
→ basic_auth → forward_auth → request_header → encode → templates
→ handle → handle_path → route → respond → reverse_proxy → php_fastcgi → file_server
```

So in this config the redirect wins even though it is written last:

```caddyfile
example.com {
	file_server
	redir /old /new
}
```

When you need explicit control:

- **`handle` blocks** are mutually exclusive; the first one that matches (most specific path first) runs and the rest are skipped. This is the cleanest way to express "this path goes here, everything else goes there".
- **`route` blocks** run their contents in exactly the written order.
- The global **`order`** option repositions a directive. Plugin directives have no built-in position, so they usually need it (for example `order rate_limit before basic_auth`). It works on standard directives too:

```caddyfile
{
	# Ask for credentials before redirecting, instead of the default order
	order basic_auth before redir
}
```

### Request matchers

Matchers decide which requests a directive applies to. When present, the matcher comes immediately after the directive name. The wildcard `*` matches every request in the current block. In `root * /var/www/example`, the asterisk applies to requests, not filenames. See the [static site recipe](#static-site) for an example with two roots.

```caddyfile
@posts method POST

reverse_proxy localhost:3000 # no matcher: all requests
reverse_proxy /api/* localhost:3001 # path matcher
reverse_proxy @posts localhost:3002 # named matcher, defined above
```

**Path matching is exact unless you use `*`.** This catches people constantly:

| Matcher | Matches | Does not match |
|---|---|---|
| `/api` | `/api` only | `/api/`, `/api/users` |
| `/api/*` | `/api/`, `/api/users` | `/api` |
| `/api*` | `/api`, `/api/users`, **and `/apiary`** | |

**Named matchers** combine conditions. Conditions inside one matcher are ANDed; multiple values on one line are ORed.

```caddyfile
@api {
	path /api/* /graphql
	method GET POST
}

@websockets {
	header Connection *Upgrade*
	header Upgrade websocket
}

@internal remote_ip 10.0.0.0/8 192.168.0.0/16 172.16.0.0/12
@notInternal not remote_ip 10.0.0.0/8 192.168.0.0/16

@images path_regexp img \.(png|jpe?g|gif|webp|avif)$
@hasToken query token=*
@isFile file
@complex expression `{method} == "POST" && path("/hooks/*")`
```

Available matcher types include `path`, `path_regexp`, `host`, `method`, `header`, `header_regexp`, `query`, `remote_ip`, `client_ip`, `protocol`, `file`, `vars`, `not`, and `expression` (CEL).

`remote_ip` is the immediate peer. `client_ip` is the real client as determined through `trusted_proxies`; use it when Caddy sits behind a CDN or load balancer.

### Placeholders

Placeholders are variables evaluated per request.

| Placeholder | Value |
|---|---|
| `{host}` | Request host |
| `{path}` | URI path |
| `{uri}` | Full URI (path + query) |
| `{query}` | Query string |
| `{method}` | HTTP method |
| `{scheme}` | `http` or `https` |
| `{remote_host}` | Peer IP |
| `{client_ip}` | Client IP (honours trusted proxies) |
| `{header.X-Name}` | A request header |
| `{query.name}` | A query parameter |
| `{cookie.name}` | A cookie value |
| `{re.name.1}` | Capture group from a named regexp matcher |
| `{env.NAME}` | Environment variable, read at **runtime** |
| `{$NAME}` | Environment variable, substituted at **parse time** |
| `{$NAME:default}` | Same, with a default |
| `{upstream_hostport}` | The chosen upstream (inside `reverse_proxy`) |
| `{err.status_code}` | Error status (inside `handle_errors`) |

`{$VAR}` works anywhere in the file because it is plain text substitution before parsing. `{env.VAR}` is resolved later by modules that support placeholders, which keeps secrets out of the adapted JSON.

### Snippets and imports

```caddyfile
(security_headers) {
	header {
		Strict-Transport-Security "max-age=31536000; includeSubDomains"
		X-Content-Type-Options nosniff
		X-Frame-Options DENY
		Referrer-Policy strict-origin-when-cross-origin
		-Server
	}
}

# Snippet with arguments
(proxy) {
	{args[0]} {
		import security_headers
		reverse_proxy {args[1]}
	}
}

import proxy app.example.com localhost:3000
import proxy api.example.com localhost:4000

# Split config across files
import sites/*.caddy
```

### Global options

The global options block configures the server as a whole.

```caddyfile
{
	# Contact for the ACME account; also enables ZeroSSL as a fallback issuer.
	# Let's Encrypt no longer emails expiry warnings, so monitor expiry yourself.
	email admin@example.com

	# Use the Let's Encrypt staging CA while testing
	# acme_ca https://acme-staging-v02.api.letsencrypt.org/directory

	# Verbose logs
	# debug

	# Admin API: change address, or disable entirely
	# admin off
	# admin unix//run/caddy/admin.sock

	# Automatic HTTPS switches
	# auto_https off                 # no certs, no redirects
	# auto_https disable_redirects   # certs, but no HTTP->HTTPS redirect

	# Use the internal CA for every site
	# local_certs

	# Change default ports (e.g. running unprivileged)
	# http_port 8080
	# https_port 8443

	servers {
		# Trust X-Forwarded-* from these upstream proxies
		trusted_proxies static private_ranges
		# protocols h1 h2 h3
		timeouts {
			read_header 10s
			idle 2m
		}
	}

	# Reposition a directive in the sort order
	# order rate_limit before basic_auth
}
```

---

## 6. Recipes

### Static site

```caddyfile
example.com {
	root * /var/www/example
	encode zstd gzip
	file_server
}
```

The [`root` directive](https://caddyserver.com/docs/caddyfile/directives/root) sets the directory Caddy uses for file lookups. The `*` selects every request to `example.com`, and `/var/www/example` is the directory on disk. The `file_server` directive serves the files. The `encode` directive enables Zstandard and gzip compression for eligible responses.

**Caddy 2.8.0 and later** also accept `root /var/www/example`. Earlier versions needed the explicit `*` because the parser could interpret a leading slash as a path matcher. Both forms work on current versions.

Assuming the files exist and Caddy can read them, these requests resolve as follows.

| Request path | File on disk |
|---|---|
| `/` | `/var/www/example/index.html` |
| `/about.html` | `/var/www/example/about.html` |
| `/css/style.css` | `/var/www/example/css/style.css` |
| `/images/logo.png` | `/var/www/example/images/logo.png` |

Add `file_server browse` for directory listings. To hide files, use `hide`, which matches these names in any directory:

```caddyfile
file_server {
	hide .git .env
}
```

#### Serve images from a separate disk

Use a [path matcher](#request-matchers) to select a different root for images. The wildcard supplies the fallback for all other requests.

```caddyfile
example.com {
	root /images/* /mnt/storage
	root * /var/www/example
	encode zstd gzip
	file_server
}
```

The matcher **keeps the URL prefix**. Caddy looks for `/images/logo.png` at `/mnt/storage/images/logo.png`. A request for `/css/style.css` still uses `/var/www/example/css/style.css`. Only one root applies per request. A missing image returns a 404 even if a copy exists under the default root.

### Single-page application

```caddyfile
example.com {
	root * /srv/app
	encode zstd gzip
	try_files {path} /index.html
	file_server
}
```

### SPA plus API backend

```caddyfile
example.com {
	encode zstd gzip

	handle /api/* {
		reverse_proxy localhost:3000
	}

	handle {
		root * /srv/app
		try_files {path} /index.html
		file_server
	}
}
```

### Basic reverse proxy

```caddyfile
app.example.com {
	reverse_proxy localhost:3000
}
```

Caddy passes the original `Host` header through and sets `X-Forwarded-For`, `X-Forwarded-Proto` and `X-Forwarded-Host` for you. WebSockets, gRPC and streaming work without extra config.

### Proxy a sub-path and strip the prefix

Choose the directive by asking what URL works when you call the backend directly. Both rows use the same public request, `GET /api/users?page=2`.

| Caddy matcher | Backend receives | When to use it |
|---|---|---|
| `handle /api/*` | `/api/users?page=2` | The app already defines an `/api` route prefix |
| `handle_path /api/*` | `/users?page=2` | The app defines `/users` at its root |

For example, an ASP.NET Core `UsersController` with `[Route("api/[controller]")]` and a parameterless `[HttpGet]` expects the first form. Stripping the prefix would typically return 404.

### Subfolders and subdomains

A URL subfolder is a routing rule. You do not need a matching directory on disk. This hybrid example serves the website, API and dashboard on one hostname and gives analytics its own hostname.

```caddyfile
example.com {
	encode zstd gzip

	redir /api /api/ 308
	redir /grafana /grafana/ 308

	handle /api/* {
		reverse_proxy 127.0.0.1:5000
	}

	handle_path /grafana/* {
		reverse_proxy 127.0.0.1:3001
	}

	handle {
		reverse_proxy 127.0.0.1:3000
	}
}

analytics.example.com {
	reverse_proxy 127.0.0.1:8080
}
```

| Public request | Destination |
|---|---|
| `example.com/about` | Website on port 3000 receives `/about` |
| `example.com/api/users` | API on port 5000 receives `/api/users` |
| `example.com/grafana` | Browser follows a 308 redirect to `/grafana/` |
| `example.com/grafana/dashboards` | Dashboard on port 3001 receives `/dashboards` |
| `analytics.example.com/reports` | Analytics on port 8080 receives `/reports` |

The redirects cover the bare paths that the trailing `/*` matchers miss. A 308 preserves the request method and body. The unmatched [handle](https://caddyserver.com/docs/caddyfile/directives/handle) block is the website fallback.

**Check the links the app generates.** [handle_path](https://caddyserver.com/docs/caddyfile/directives/handle_path) changes the incoming path. If the dashboard returns `<script src="/js/app.js">`, the browser requests `/js/app.js` from the website. Configure the dashboard’s public base URL as `https://example.com/grafana/` and verify that it accepts stripped paths internally. Check scripts, stylesheets and login redirects in the browser’s Network panel. If the app expects the prefix internally too, switch to `handle`.

| Decision | Subfolder | Subdomain |
|---|---|---|
| DNS and TLS | Existing hostname and certificate cover every path | Hostname needs DNS and certificate coverage, possibly via wildcards |
| Browser origin | Same scheme, host and port allow same-origin API calls | Separate origin. Browser scripts reading cross-origin responses generally need CORS permission |
| Best fit | Your own frontend and API | Independent apps, especially those that assume they own `/` |

For a single-host deployment, omit the analytics site block and put a compatible analytics app under another path. For apps with different trust levels, prefer separate origins. Authenticate private services wherever they are mounted.

### Load balancing with health checks

```caddyfile
app.example.com {
	reverse_proxy app1:8080 app2:8080 app3:8080 {
		lb_policy least_conn
		lb_try_duration 5s

		# Active health checks
		health_uri /healthz
		health_interval 10s
		health_timeout 2s

		# Passive health checks
		fail_duration 30s
		max_fails 3
	}
}
```

Policies include `random` (default), `round_robin`, `least_conn`, `first`, `ip_hash`, `uri_hash`, `header`, and `cookie` (sticky sessions).

### Proxy to an HTTPS backend

```caddyfile
app.example.com {
	reverse_proxy https://backend.internal:8443 {
		transport http {
			tls_server_name backend.internal
			# tls_insecure_skip_verify   # last resort, self-signed backends only
		}
	}
}
```

For an `https://` upstream Caddy already sends the upstream's own address as the `Host` header, so the `header_up Host {upstream_hostport}` line seen in older tutorials is redundant (Caddy logs a warning if you add it). For plain-HTTP upstreams the client's original `Host` is passed through; add that line only if the backend insists on its own hostname.

### Server-sent events / long streaming

```caddyfile
reverse_proxy localhost:3000 {
	flush_interval -1
}
```

### PHP (WordPress, Laravel, and similar)

```caddyfile
example.com {
	root * /var/www/html/public
	encode zstd gzip
	php_fastcgi unix//run/php/php8.3-fpm.sock
	file_server
}
```

`php_fastcgi` handles `index.php` routing and `try_files` logic for you. For a container, use `php_fastcgi php:9000`.

### Redirects

```caddyfile
# www -> apex
www.example.com {
	redir https://example.com{uri} permanent
}

example.com {
	# Single path
	redir /old-page /new-page 301

	# Pattern with regexp capture
	@blog path_regexp blog ^/blog/(\d{4})/(.*)$
	redir @blog /posts/{re.blog.2} permanent

	reverse_proxy localhost:3000
}
```

### Rewrites (internal, invisible to the client)

```caddyfile
rewrite /about /about.html
uri strip_prefix /v1
uri replace /old/ /new/
```

### Basic authentication

```bash
caddy hash-password    # prompts for a password, prints a bcrypt hash
```

```caddyfile
admin.example.com {
	basic_auth {
		alice $2a$14$Zkx19XLiW6VYouLHR5NmfOFU0z2GTNmpkT/5qqR7hx4IjWJPDhjvG
	}
	reverse_proxy localhost:9000
}
```

Protect only part of a site with a matcher: `basic_auth /admin/* { ... }`. bcrypt is the default hash; `caddy hash-password --algorithm argon2id` produces Argon2id hashes, which `basic_auth` also accepts.

### Forward auth (Authelia, Authentik, oauth2-proxy, Tinyauth)

```caddyfile
app.example.com {
	forward_auth authelia:9091 {
		uri /api/authz/forward-auth
		copy_headers Remote-User Remote-Groups Remote-Email Remote-Name
	}
	reverse_proxy app:8080
}
```

### IP allowlist

```caddyfile
internal.example.com {
	@denied not client_ip 10.0.0.0/8 192.168.0.0/16 203.0.113.7
	respond @denied "Forbidden" 403

	reverse_proxy localhost:8080
}
```

### Security and cache headers

```caddyfile
example.com {
	header {
		Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
		X-Content-Type-Options nosniff
		X-Frame-Options SAMEORIGIN
		Referrer-Policy strict-origin-when-cross-origin
		Permissions-Policy "geolocation=(), microphone=(), camera=()"
		-Server
	}

	@static path *.css *.js *.png *.jpg *.svg *.woff2
	header @static Cache-Control "public, max-age=31536000, immutable"

	root * /srv/site
	file_server
}
```

### CORS

```caddyfile
(cors) {
	@preflight method OPTIONS
	header {
		Access-Control-Allow-Origin "{args[0]}"
		Access-Control-Allow-Methods "GET, POST, PUT, PATCH, DELETE, OPTIONS"
		Access-Control-Allow-Headers "Content-Type, Authorization"
		Vary Origin
	}
	respond @preflight 204
}

api.example.com {
	import cors https://app.example.com
	reverse_proxy localhost:4000
}
```

### Custom error pages

```caddyfile
example.com {
	root * /srv/site
	file_server

	handle_errors {
		@404 expression {err.status_code} == 404
		handle @404 {
			rewrite * /404.html
			file_server
		}
		handle {
			respond "{err.status_code} {err.status_text}"
		}
	}
}
```

### Limit upload size

```caddyfile
request_body {
	max_size 25MB
}
```

### Maintenance mode

```caddyfile
example.com {
	@maintenance file {
		root /srv/flags
		try_files /maintenance.on
	}
	handle @maintenance {
		respond "Down for maintenance" 503
	}
	handle {
		reverse_proxy localhost:3000
	}
}
```

`touch /srv/flags/maintenance.on` turns it on; deleting the file turns it off, with no reload. The `file` matcher resolves paths relative to a root, which is why the flag's directory is given as `root`: the one-line form `file /srv/flags/maintenance.on` looks under the site root instead and silently never matches.

### Many services on one host

```caddyfile
{
	email admin@example.com
}

(base) {
	encode zstd gzip
	header -Server
}

git.example.com {
	import base
	reverse_proxy gitea:3000
}

cloud.example.com {
	import base
	reverse_proxy nextcloud:80
}

media.example.com {
	import base
	reverse_proxy jellyfin:8096
}
```

---

## 7. HTTPS and TLS

### What automatic HTTPS needs

1. DNS A/AAAA records for the domain pointing at the server.
2. Ports **80 and 443** reachable from the internet (for the HTTP-01 and TLS-ALPN-01 challenges).
3. A writable, **persistent** data directory.
4. A real hostname as the site address.

If you can't open those ports (home lab behind CGNAT, internal-only services), use the DNS challenge instead.

### DNS challenge and wildcard certificates

Wildcards require the DNS-01 challenge, which requires a DNS provider plugin compiled in (see [section 12](#12-plugins-and-custom-builds)). The two examples below need the Cloudflare DNS plugin, so they could not be validated on the stock binary.

```caddyfile
*.example.com, example.com {
	tls {
		dns cloudflare {env.CLOUDFLARE_API_TOKEN}
	}

	@app host app.example.com
	handle @app {
		reverse_proxy localhost:3000
	}

	@git host git.example.com
	handle @git {
		reverse_proxy localhost:3001
	}

	handle {
		abort
	}
}
```

To apply one DNS provider to every site, set it globally:

```caddyfile
{
	acme_dns cloudflare {env.CLOUDFLARE_API_TOKEN}
}
```

### Local and internal HTTPS

```caddyfile
# A site using Caddy's internal CA explicitly
intranet.lan {
	tls internal
	reverse_proxy localhost:8080
}
```

- `caddy trust` installs Caddy's root CA into the local trust store; `caddy untrust` removes it.
- Other devices must import the root certificate, found at `<data dir>/pki/authorities/local/root.crt`.
- Global option `local_certs` makes every site use the internal CA.

### Bring your own certificate

```caddyfile
example.com {
	tls /etc/ssl/certs/example.com.pem /etc/ssl/private/example.com.key
	reverse_proxy localhost:3000
}
```

### On-demand TLS

On-demand TLS issues a certificate during the first TLS handshake for a name, which suits SaaS products where customers bring their own domains. **Always** set an `ask` endpoint so strangers can't make your server request certificates for arbitrary names.

```caddyfile
{
	on_demand_tls {
		ask http://localhost:5555/allowed-domain
	}
}

https:// {
	tls {
		on_demand
	}
	reverse_proxy localhost:3000
}
```

Caddy calls `ask?domain=<name>`; return `200` to allow issuance and anything else to refuse.

### Mutual TLS (client certificates)

```caddyfile
secure.example.com {
	tls {
		client_auth {
			mode require_and_verify
			trust_pool file /etc/caddy/client-ca.pem
		}
	}
	reverse_proxy localhost:8080
}
```

### Tuning TLS

Defaults are modern and safe (TLS 1.2 and 1.3). Override only with a reason:

```caddyfile
tls {
	protocols tls1.3
}
```

### Behind Cloudflare or another CDN

- With Cloudflare's proxy on, set SSL mode to **Full (strict)**. "Flexible" causes redirect loops.
- HTTP-01 generally still works through the proxy; the DNS challenge is the more robust choice.
- Configure `trusted_proxies` so `{client_ip}` and the forwarded headers reflect the real visitor:

```caddyfile
{
	servers {
		trusted_proxies static 173.245.48.0/20 103.21.244.0/22 103.22.200.0/22
		# ...list the CDN's full published ranges, or use a plugin that fetches them
	}
}
```

### Testing without burning rate limits

[Let’s Encrypt staging](https://letsencrypt.org/docs/staging-environment/) exercises domain validation and issuance with separate, more generous rate limits. Its certificates are deliberately untrusted. Use a fresh test hostname so an existing certificate cannot mask the test.

**1. Isolate the test.** Replace `test.example.com` throughout with a hostname you control. Check its A and any AAAA records and the [HTTPS prerequisites](#what-automatic-https-needs). Add this site alongside your existing sites. The fixed response lets you test HTTPS before deploying a backend.

```caddyfile
test.example.com {
	tls {
		ca https://acme-staging-v02.api.letsencrypt.org/directory
	}
	respond "Caddy staging test" 200
}
```

On a dedicated test server you can instead put `acme_ca https://acme-staging-v02.api.letsencrypt.org/directory` in the global options block at the top and omit the site's `tls` block. That setting affects other sites using the global ACME defaults too.

**2. Validate and reload.** For the packaged systemd service, run the following commands. Validation checks configuration. Issuance happens after the reload.

```bash
sudo -H -u caddy caddy validate --config /etc/caddy/Caddyfile &&
    sudo systemctl reload caddy
sudo journalctl -u caddy -n 50 -f
```

Look for the test hostname, staging endpoint and successful issuance. Press Ctrl+C to leave the log viewer. If validation by the CA fails, check DNS, cloud firewall rules and port forwarding before retrying.

**3. Inspect the certificate served to clients.** Run this from outside the server network. If a CDN terminates TLS, target the origin IP in `-connect` and keep the hostname in `-servername`.

```bash
host=test.example.com
openssl s_client -connect "$host:443" -servername "$host" </dev/null 2>/dev/null |
    openssl x509 -noout -subject -issuer -dates
curl -k "https://$host/"
```

Look for `(STAGING)` in the issuer and `Caddy staging test` in the response. The temporary `-k` bypasses certificate verification for this one probe. A successful response alone cannot establish trust.

**4. Deploy and verify production.** Remove the test site when finished. Remove any global staging override. Use the real hostname with Caddy’s automatic HTTPS defaults, or explicitly select Let’s Encrypt production as shown here.

```caddyfile
app.example.com {
	tls {
		ca https://acme-v02.api.letsencrypt.org/directory
	}
	reverse_proxy 127.0.0.1:3000
}
```

Repeat validation and reload, then check the production hostname without bypassing trust checks.

```bash
curl -v https://app.example.com/ -o /dev/null
```

If reusing the test hostname, inspect the issuer again after reloading. A cached certificate can complicate the switch. Check the active configuration, issuance logs and any CDN before changing storage. Keep the shared certificate data directory intact.

---

## 8. Running Caddy in Docker

### Compose file

```yaml
services:
  caddy:
    image: caddy:2
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"   # HTTP/3
    volumes:
      - ./conf:/etc/caddy:ro   # Caddy only reads these two
      - ./site:/srv:ro
      - caddy_data:/data
      - caddy_config:/config
    environment:
      - CLOUDFLARE_API_TOKEN=${CLOUDFLARE_API_TOKEN}

  app:
    image: ghcr.io/example/app:latest
    restart: unless-stopped
    # no published ports: only Caddy reaches it over the Compose network

volumes:
  caddy_data:
  caddy_config:
```

`conf/Caddyfile`:

```caddyfile
app.example.com {
	reverse_proxy app:8080
}
```

Points to get right:

- **`/data` must be a persistent volume.** It holds certificates and keys. Never mount `/data` or `/config` with `:ro`; Caddy writes to both.
- **Mount the config directory, not the single file.** Many editors save by replacing the file, which leaves a bind-mounted single file pointing at the stale inode.
- **Refer to other containers by service name** (`app:8080`), never `localhost`. Inside the Caddy container, `localhost` is Caddy itself.
- To reach a service on the Docker host, use `host.docker.internal` (add `extra_hosts: ["host.docker.internal:host-gateway"]` on Linux).
- Publish `443/udp` or HTTP/3 won't work.

### Reloading inside a container

```bash
docker compose exec -w /etc/caddy caddy caddy reload
```

### Custom image with plugins

```dockerfile
FROM caddy:2-builder AS builder
RUN xcaddy build \
    --with github.com/caddy-dns/cloudflare

FROM caddy:2
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
```

```yaml
services:
  caddy:
    build: .
    # ...rest as above
```

### Label-driven config

The community project `lucaslorentz/caddy-docker-proxy` generates Caddy config from container labels, Traefik-style:

```yaml
services:
  whoami:
    image: traefik/whoami
    labels:
      caddy: whoami.example.com
      caddy.reverse_proxy: "{{upstreams 80}}"
```

---

## 9. Running Caddy under systemd

The official packages install a `caddy.service` unit. Everyday commands:

```bash
sudo systemctl status caddy
sudo systemctl reload caddy      # graceful, zero-downtime config reload
sudo systemctl restart caddy     # full restart (rarely needed)
sudo systemctl enable --now caddy
journalctl -u caddy -f           # follow logs
journalctl -u caddy --since "1 hour ago" --no-pager
```

**Validate before reloading:**

```bash
sudo -H -u caddy caddy validate --config /etc/caddy/Caddyfile && sudo systemctl reload caddy
```

Run it as the `caddy` user, not as root. `validate` opens the configured log files and creates missing ones with mode `600`; if root creates them, the service then fails with `permission denied` on its own log. If that has happened, run `sudo chown -R caddy:caddy /var/log/caddy`.

`validate` also does not see variables set only in the systemd unit, so `{$NAME}` placeholders come out empty. A reload with a bad config is safe either way: Caddy rejects it and keeps the old one.

### Environment variables and overrides

Never edit the packaged unit file directly; use a drop-in:

```bash
sudo systemctl edit caddy
```

```ini
[Service]
Environment=CLOUDFLARE_API_TOKEN=xxxxxxxx
# or keep secrets in a root-only file:
EnvironmentFile=/etc/caddy/caddy.env
```

```bash
sudo chmod 600 /etc/caddy/caddy.env
sudo systemctl restart caddy
```

### File permissions

Caddy runs as user `caddy`. It needs read access to your web roots and to every parent directory on the path:

```bash
sudo chown -R caddy:caddy /var/www/example
# or keep your own ownership and grant read/traverse:
sudo chmod -R o+rX /var/www/example
```

Serving from inside `/home/<user>` often fails because home directories are often `700` or `750`, so the `caddy` user cannot enter them. (The stock unit does not set `ProtectHome`, but your distribution or a drop-in might.) Put sites under `/var/www` or `/srv`.

### Replacing the packaged binary with a custom build

On Debian/Ubuntu, use `dpkg-divert` so package upgrades don't overwrite your plugin build:

```bash
sudo dpkg-divert --divert /usr/bin/caddy.default --rename /usr/bin/caddy
sudo mv ./caddy /usr/bin/caddy.custom
sudo update-alternatives --install /usr/bin/caddy caddy /usr/bin/caddy.default 10
sudo update-alternatives --install /usr/bin/caddy caddy /usr/bin/caddy.custom 50
sudo systemctl restart caddy
```

---

## 10. The admin API and JSON config

### API basics

```bash
# Current running config
curl -s localhost:2019/config/ | jq

# Load a new config (JSON)
curl -X POST localhost:2019/load \
  -H "Content-Type: application/json" \
  -d @caddy.json

# Load a Caddyfile through the API
curl -X POST localhost:2019/load \
  -H "Content-Type: text/caddyfile" \
  --data-binary @Caddyfile

# Read or change one part of the config by path
curl localhost:2019/config/apps/http/servers/srv0/listen
curl -X PATCH localhost:2019/config/apps/http/servers/srv0/listen \
  -H "Content-Type: application/json" -d '[":8443"]'

# Reverse proxy upstream status
curl -s localhost:2019/reverse_proxy/upstreams | jq

# Graceful stop
curl -X POST localhost:2019/stop
```

### A minimal JSON config

```json
{
  "apps": {
    "http": {
      "servers": {
        "main": {
          "listen": [":443"],
          "routes": [
            {
              "match": [{ "host": ["app.example.com"] }],
              "handle": [
                {
                  "handler": "reverse_proxy",
                  "upstreams": [{ "dial": "localhost:3000" }]
                }
              ],
              "terminal": true
            }
          ]
        }
      }
    }
  }
}
```

```bash
caddy run --config caddy.json
```

### Things to know

- **API changes don't touch your Caddyfile.** If you mix the two, the next `caddy reload` from the file overwrites API changes. Pick one source of truth.
- The last applied config is autosaved; `caddy run --resume` starts from it.
- The admin endpoint has **no authentication** by default. Keep it on localhost or a Unix socket, or disable it with `admin off` (you then lose `caddy reload` and must restart to apply config).

---

## 11. Logging and metrics

### Two kinds of logs

- **Runtime logs** (startup, certificates, errors) are always on and go to stderr.
- **Access logs** are off until you add `log` to a site.

```caddyfile
example.com {
	log {
		output file /var/log/caddy/example.access.log {
			roll_size 50MiB
			roll_keep 10
			roll_keep_for 720h
		}
		format json
	}
	reverse_proxy localhost:3000
}
```

Logs are structured JSON by default, which works well with `jq`, Loki, Vector, or GoAccess:

```bash
tail -f /var/log/caddy/example.access.log | jq '{t: .ts, ip: .request.client_ip, m: .request.method, uri: .request.uri, s: .status}'
```

Human-readable output:

```caddyfile
log {
	output stdout
	format console
}
```

### Redacting sensitive fields

```caddyfile
log {
	format filter {
		wrap json
		fields {
			request>headers>Authorization delete
			request>headers>Cookie delete
			request>remote_ip ip_mask {
				ipv4 24
				ipv6 48
			}
			request>client_ip ip_mask {
				ipv4 24
				ipv6 48
			}
		}
	}
}
```

Access logs carry the address twice, as `remote_ip` and `client_ip`. Mask both; masking only `remote_ip` leaves the full address in the log.

### Skipping noisy requests

```caddyfile
@health path /healthz
log_skip @health
```

### Debugging

Turn on `debug` in the global options to see matcher decisions, proxy upstream choices and the ACME conversation:

```caddyfile
{
	debug
}
```

### Prometheus metrics

Caddy exposes Prometheus metrics on the admin endpoint at `localhost:2019/metrics`. Enable per-request HTTP metrics with the global option:

```caddyfile
{
	metrics
}
```

To expose them on a dedicated, access-controlled listener:

```caddyfile
:9180 {
	@internal client_ip 10.0.0.0/8
	handle @internal {
		metrics
	}
	handle {
		abort
	}
}
```

---

## 12. Plugins and custom builds

Caddy plugins are Go modules compiled into the binary. There is no dynamic loading.

### Three ways to get a custom build

**1. Download page.** Tick plugins at <https://caddyserver.com/download> and download.

**2. `xcaddy`** (needs Go installed; recent Caddy releases require a recent Go toolchain, so check the release notes):

```bash
go install github.com/caddyserver/xcaddy/cmd/xcaddy@latest
xcaddy build \
  --with github.com/caddy-dns/cloudflare \
  --with github.com/mholt/caddy-ratelimit
./caddy list-modules | grep -E 'cloudflare|rate_limit'
```

**3. `caddy add-package`** swaps the running binary for one built by the download server:

```bash
sudo caddy add-package github.com/caddy-dns/cloudflare
sudo systemctl restart caddy
```

### Widely used plugins

| Plugin | What it adds |
|---|---|
| `github.com/caddy-dns/*` | DNS providers for the DNS challenge (Cloudflare, Route 53, DigitalOcean, Hetzner, deSEC, and many more) |
| `github.com/mholt/caddy-ratelimit` | Request rate limiting |
| `github.com/mholt/caddy-l4` | Layer-4 (TCP/UDP) proxying and multiplexing |
| `github.com/greenpau/caddy-security` | Auth portal: OAuth2/OIDC, SAML, MFA, authorization policies |
| `github.com/corazawaf/coraza-caddy` | Web application firewall (OWASP Core Rule Set) |
| `github.com/caddyserver/cache-handler` | HTTP response caching |
| `github.com/hslatman/caddy-crowdsec-bouncer` | CrowdSec integration |
| `github.com/lucaslorentz/caddy-docker-proxy` | Config from Docker labels |
| `github.com/caddyserver/transform-encoder` | Custom/Apache-style log formats |

**FrankenPHP** is a PHP application server built on top of Caddy; if you run PHP, it replaces the Caddy + PHP-FPM pair with one binary.

### Rate limiting example

This needs the `caddy-ratelimit` plugin, so it could not be validated on the stock binary; check the plugin's README for current syntax.

```caddyfile
{
	order rate_limit before basic_auth
}

api.example.com {
	rate_limit {
		zone per_ip {
			key {client_ip}
			events 100
			window 1m
		}
	}
	reverse_proxy localhost:4000
}
```

---

## 13. Security hardening

1. **Stay current.** Caddy patch releases regularly include security fixes. Subscribe to GitHub release notifications and patch promptly.
2. **Protect the admin API.** Keep it on `localhost`, move it to a Unix socket, or set `admin off`. Never expose port 2019 to a network. In Docker, don't publish it.
3. **Run unprivileged.** The packages do this already. For manual installs, use a dedicated user plus `setcap` rather than root.
4. **Set `trusted_proxies` precisely.** Trusting `X-Forwarded-For` from everyone lets clients spoof their IP and walk past IP allowlists. Trust only your CDN or load balancer ranges.
5. **Guard on-demand TLS with `ask`.** Without it, anyone can point domains at you and exhaust your CA rate limits.
6. **Send security headers.** HSTS, `X-Content-Type-Options`, a frame policy, and a Content-Security-Policy suited to your app (see the header recipe above).
7. **Hide what shouldn't be served.**

   ```caddyfile
   @forbidden path */.git/* */.env* *.bak *.sql
   respond @forbidden 404
   ```

   The leading `*` matters: `/.git/*` protects only the top level and still serves `/sub/.git/config`.

8. **Limit request sizes and timeouts** with `request_body` and the `servers { timeouts { ... } }` global option.
9. **Keep secrets out of the Caddyfile.** Use `{env.NAME}` with a root-only environment file.
10. **Back up and protect the data directory.** It contains private keys; permissions should stay `700` and owned by the Caddy user.
11. **Put auth in front of admin UIs.** `basic_auth` at minimum, `forward_auth` to an identity provider for anything important, or mTLS for machine-to-machine traffic.
12. **Prefer `client_ip` over `remote_ip`** in access rules whenever a trusted proxy sits in front.
13. **Mind path-matching semantics on access rules.** `/admin` does not cover `/admin/`; use `/admin*` or both forms. Test the rules with `curl` after every change.

---

## 14. Performance tuning

Caddy's defaults are fine for most sites. When you need more:

- **Compression:** `encode zstd gzip`. Zstandard is faster than gzip at similar ratios; browsers that lack it fall back to gzip.
- **Precompressed assets:** build `.br`/`.zst`/`.gz` files ahead of time and serve them with no CPU cost:

  ```caddyfile
  file_server {
  	precompressed zstd br gzip
  }
  ```

- **Cache headers:** long-lived `Cache-Control` on fingerprinted assets removes requests entirely.
- **HTTP/3:** on by default; make sure UDP 443 is open in firewalls and published in Docker.
- **Upstream keep-alive:** enabled by default. Tune inside `transport http { keepalive 2m; keepalive_idle_conns 100 }` for very busy proxies.
- **File descriptors:** the packaged unit sets a high `LimitNOFILE`. For manual setups, raise `ulimit -n`.
- **UDP buffers for QUIC:** if logs warn about receive buffer size:

  ```bash
  sudo sysctl -w net.core.rmem_max=7500000
  sudo sysctl -w net.core.wmem_max=7500000
  ```

- **Logging cost:** access logging to a fast local disk is cheap; `debug` is not. Turn `debug` off in production.
- **Scale out:** run several Caddy instances behind a TCP load balancer with shared certificate storage.

---

## 15. Troubleshooting

### A method that works

```bash
caddy validate --config /etc/caddy/Caddyfile   # 1. is the config valid?
caddy adapt --config /etc/caddy/Caddyfile --pretty   # 2. what did Caddy understand?
journalctl -u caddy -n 100 --no-pager          # 3. what do the logs say?
curl -vL https://example.com                   # 4. what does a client see?
curl -v http://localhost:3000                  # 5. is the backend itself up?
```

Add `debug` to the global options for more detail.

### Common problems

| Symptom | Likely cause | Fix |
|---|---|---|
| Certificate not issued; ACME errors in logs | DNS not pointing at server, ports 80/443 blocked, or CDN intercepting | Check `dig +short example.com`, firewall and router forwarding; use the DNS challenge if ports can't be opened |
| `too many certificates` / rate limited | Data dir not persistent, so certs re-issued on each start | Persist `/data`; test with the staging CA |
| `502 Bad Gateway` | Backend down, wrong port, or `localhost` used inside Docker | `curl` the backend from the Caddy host/container; use the service name in Compose |
| `permission denied` binding `:80`/`:443` | Running unprivileged without the capability | `setcap cap_net_bind_service=+ep` or use the package/systemd unit |
| `address already in use` | nginx/Apache or another Caddy holds the port | `sudo ss -tlnp \| grep -E ':80\|:443'` and stop the other process |
| `403` or `404` on static files | `caddy` user can't read the files, wrong `root`, or missing `file_server` | Fix ownership/permissions on the full path; confirm `root * /path` |
| Redirect loop behind Cloudflare | SSL mode set to Flexible | Switch to Full (strict) |
| Directive seems ignored | Directive order, or a matcher that doesn't match | Wrap in `handle`/`route`; check `/path` vs `/path/*`; inspect `caddy adapt` output |
| Config edits don't take effect | Reload not run, wrong file, or stale bind mount in Docker | `caddy reload --config <file>`; mount the directory, not the file |
| Browser warns about the certificate on `localhost` | Local CA not trusted | Run `caddy trust`, restart the browser |
| Backend sees the wrong client IP | `trusted_proxies` not set behind a CDN/LB | Configure `trusted_proxies`; read `X-Forwarded-For` in the app |
| `431 Request Header Fields Too Large` after upgrading | Since 2.11.6 request headers are capped at 16 KiB by default (previously about 1 MB) | Shrink cookies/headers, or raise the cap with `servers { max_header_size 64KB }` in the global options |
| Stalled uploads or downloads cut off after about a minute | Since 2.11.6 there are default 1-minute idle read/write timeouts. They hit transfers that make no progress, not slow ones. 2.11.6 itself also cut off some healthy streams (fixed in 2.11.7 and 2.11.8) | Upgrade first; then raise `read_body_idle` / `write_idle` under `servers { timeouts { ... } }`, or use the per-route `timeouts` directive ([section 23](#23-operating-at-scale)) |
| A custom request header with a dot in its name never reaches the backend | Since 2.11.6 header names containing `.` are dropped | List the ones you need in `servers { expected_dot_headers ... }` |
| WebSocket drops through a CDN | CDN idle timeout or WebSockets disabled at the CDN | Enable WebSockets there; add app-level pings |
| App behind a sub-path loads without CSS/JS | App emits absolute URLs for `/` | Configure the app's base URL, or give it a subdomain |
| HTTP/3 not used | UDP 443 blocked or not published | Open UDP 443; add `443:443/udp` in Docker |

### Inspecting certificates

```bash
# What certificate is being served?
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -issuer -subject -dates

# What does Caddy have on disk?
sudo ls /var/lib/caddy/.local/share/caddy/certificates/
```

### Forcing a fresh certificate

Stop Caddy, remove the specific domain's folder under `certificates/<issuer>/`, and start Caddy again. Don't wipe the whole data dir unless you mean to.

---

## 16. Upgrading

1. **Read the release notes** for every version between yours and the target. Minor releases (2.x) and, more recently, some security-hardening patch releases include breaking changes.
2. **Back up** the Caddyfile and the data directory.
3. **Upgrade the binary:**

   ```bash
   sudo apt update && sudo apt upgrade caddy      # Debian/Ubuntu package
   sudo dnf upgrade caddy                         # Fedora/RHEL
   brew upgrade caddy                             # macOS
   sudo caddy upgrade                             # self-upgrade, keeps installed plugins
   docker compose pull && docker compose up -d    # Docker (rebuild if using a custom image)
   ```

4. **Validate** the config against the new binary: `caddy validate --config /etc/caddy/Caddyfile`.
5. **Restart** and watch the logs: `sudo systemctl restart caddy && journalctl -u caddy -f`.

Tips:

- Pin Docker images to a minor version (`caddy:2.11`) rather than `latest` so upgrades are deliberate.
- Custom builds must be rebuilt for each upgrade; plugins need to be compatible with the new Caddy version.
- Directive renames you may meet in old configs: `basicauth` became `basic_auth`, and `skip_log` became `log_skip`.

### Behaviour changes in the 2.11 patch series

Patch releases normally only fix bugs, but several in the 2.11 series tightened defaults for security. If you are coming from 2.11.5 or earlier, check these against your setup (the release notes have the full lists):

| Change | Since | What to do if it bites |
|---|---|---|
| Request headers with `_` in the name are dropped | 2.11.4 | `servers { expected_underscore_headers <names> }` (needs 2.11.6 or later) |
| Request headers capped at 16 KiB; larger requests get `431` | 2.11.6 | `servers { max_header_size <size> }` |
| Default 1-minute idle read/write timeouts | 2.11.6 | `read_body_idle` / `write_idle` in `servers { timeouts }`, or per-route `timeouts` |
| Request headers with `.` in the name are dropped | 2.11.6 | `servers { expected_dot_headers <names> }` |
| A wildcard site's `client_auth` no longer covers hostnames that have their own site block | 2.11.6 | Repeat `client_auth` in the specific site |
| Admin API `/load` answers `400` for an invalid config | 2.11.6 | Update scripts that only checked for `200` |
| Go 1.26 is the minimum for building Caddy and plugins | 2.11.6 | Upgrade the Go toolchain used by `xcaddy` |
| `request_body max_size` rejects with `413` as soon as `Content-Length` is over the limit | 2.11.8 | Nothing; clients just fail earlier |
| `php_fastcgi` sends paths that don't exist to `index.php` even when no `index.php` file is found, instead of answering `404` | 2.11.8 | Review front-controller assumptions |
| `try_files` / `file` candidates ending in `/` match directories only | 2.11.8 | Drop the trailing slash to match files |
| `encode` ignores a request-side `Cache-Control: no-transform` | 2.11.8 | `@t not header Cache-Control *no-transform*` + `encode @t` |
| More than one `expression` line in a single matcher is an error | 2.11.8 | Combine them with `&&` |
| `handle_errors <codes>` blocks and matcher-scoped `vars` evaluate in Caddyfile order | 2.11.8 | Put the most specific block first |
| Two site blocks that set different `client_auth` for the same hostname are an error | 2.11.9 | Use the same `client_auth` in both |
| FastCGI `env` values win over request headers of the same name | 2.11.9 | Nothing; this closes a spoofing hole |
| FastCGI requests with an ambiguous script path get `400` | 2.11.9 | Nothing for normal URLs |

If you serve PHP, skip 2.11.8: it broke directory URLs such as `/wp-admin/`, fixed in 2.11.9.

### Migrating from nginx (rough mapping)

| nginx | Caddy |
|---|---|
| `server_name example.com;` | Site address `example.com { }` |
| `listen 443 ssl; ssl_certificate ...;` | Nothing; automatic |
| `return 301 https://$host$request_uri;` | Nothing; automatic |
| `proxy_pass http://127.0.0.1:3000;` | `reverse_proxy 127.0.0.1:3000` |
| `proxy_set_header X-Forwarded-For ...;` | Nothing; set by default |
| `root /var/www; index index.html;` | `root * /var/www` + `file_server` |
| `try_files $uri $uri/ /index.html;` | `try_files {path} /index.html` |
| `location /api/ { ... }` | `handle /api/* { ... }` |
| `gzip on;` | `encode zstd gzip` |
| `client_max_body_size 25m;` | `request_body { max_size 25MB }` |
| `auth_basic` + `.htpasswd` | `basic_auth { user <hash> }` |
| `add_header X-Foo bar;` | `header X-Foo bar` |
| `upstream { server a; server b; }` | `reverse_proxy a b { lb_policy ... }` |
| `nginx -t && nginx -s reload` | `caddy validate && caddy reload` |

---

# Part II: Advanced

The sections below assume you are comfortable with everything above.

**Test status for this part.** All configs passed `caddy adapt` and `caddy validate` on 2.11.9 unless marked as needing a plugin. These were additionally run against a live server and behaved as described: retries and failover, `handle_response` (including the `X-Accel-Redirect` pattern), `intercept`, `header_up`/`header_down`, `map`, `vars`, named routes, snippet block passthrough, heredocs, CEL expressions, `url_pattern`, `templates`, `error` + `handle_errors`, the internal ACME server (one Caddy issuing to another), optional client certificates, the `@id` and `If-Match` API calls, named loggers with `log_append`, the metrics names, header-size limits, and health-check draining on shutdown. Everything else in this part (dynamic upstreams, buffering and transport options, PROXY protocol, sticky sessions, issuer and cipher tuning, ECH, socket activation, tracing) is syntax-checked only.

---

## 17. Reverse proxy internals

### What happens to a proxied request

1. **Select** an upstream using `lb_policy`, skipping upstreams currently marked unhealthy.
2. **Dial** it and send the request.
3. **On failure, retry** if retries are enabled and the budget (`lb_retries`, `lb_try_duration`) allows, picking again.
4. **Record** the outcome for passive health checking.
5. **Optionally intercept** the response (`handle_response`) before it reaches the client.

Out of the box there are **no retries** and **no health checks**: one attempt, one upstream, and a `502` if it fails.

### Retries and failover

```caddyfile
app.example.com {
	reverse_proxy app1:8080 app2:8080 app3:8080 {
		lb_policy round_robin

		# Retry budget: up to 2 more attempts, within 5s, pausing 250ms between tries
		lb_retries 2
		lb_try_duration 5s
		lb_try_interval 250ms

		# Passive health: one failure takes an upstream out for 30s
		fail_duration 30s
		max_fails 1
		unhealthy_status 5xx
		unhealthy_latency 10s
	}
}
```

With one dead upstream in the pool, this config answered every request with `200` in testing; the dead one is tried, fails at dial, and the request moves on.

What gets retried matters for safety:

- A **failed connection** (nothing was sent) is always safe to retry, and is.
- A failure **after** the request was sent is retried only for requests matching `lb_retry_match`, which defaults to `GET` only. Widen it deliberately, and only for idempotent endpoints:

```caddyfile
reverse_proxy app1:8080 app2:8080 {
	lb_retries 2
	lb_retry_match {
		method POST
		path /idempotent/*
	}
}
```

### Active versus passive health checks

| | Active | Passive |
|---|---|---|
| How | Caddy polls an endpoint on a timer | Caddy watches real traffic |
| Options | `health_uri`, `health_interval`, `health_timeout`, `health_status`, `health_body`, `health_passes`, `health_fails` | `fail_duration`, `max_fails`, `unhealthy_status`, `unhealthy_latency`, `unhealthy_request_count` |
| Detects failure | Before users hit it | Only after a user request fails |
| Cost | Constant background requests | None |

Use both: active checks to take a node out early, passive checks to react between polls. Current upstream state is visible at `GET /reverse_proxy/upstreams` on the admin API.

### Intercepting upstream responses

`handle_response` lets Caddy replace what the backend sent. Two common uses, both in one block:

```caddyfile
app.example.com {
	reverse_proxy localhost:3000 {
		# 1. Never leak backend error pages
		@error status 5xx
		handle_response @error {
			respond "Sorry, something went wrong." 502
		}

		# 2. X-Accel-Redirect / X-Sendfile: the app authorizes, Caddy serves the file
		@accel header X-Accel-Redirect *
		handle_response @accel {
			root * /srv/protected
			rewrite * {rp.header.X-Accel-Redirect}
			file_server
		}
	}
}
```

In the second pattern the application checks permissions and replies with an empty body plus `X-Accel-Redirect: /report.pdf`; Caddy then streams `/srv/protected/report.pdf` itself. The files are never reachable directly, and the app never holds a large download open.

`intercept` does the same for responses written by other handlers, not just the proxy:

```caddyfile
example.com {
	intercept {
		@notfound status 404
		handle_response @notfound {
			respond "custom not found" 404
		}
	}
	respond /here "found"
	respond 404
}
```

A limit found while testing this: `intercept` only sees responses a handler actually **writes**. `file_server`'s 404 is not a written response but an *error*, so `intercept` in front of `file_server` never fires for missing files. Use `handle_errors` for those ([section 18](#18-advanced-caddyfile-techniques)).

### Rewriting headers in both directions

```caddyfile
app.example.com {
	reverse_proxy localhost:3000 {
		header_up X-Real-IP {client_ip}
		header_up X-Request-ID {http.request.uuid}
		header_up -Authorization
		header_down -Server
		header_down X-Served-By caddy
	}
}
```

`header_up` edits the request going to the backend; `header_down` edits the response going to the client. A leading `-` deletes.

### Getting the real client IP right

`{client_ip}` and the `X-Forwarded-*` headers are only as trustworthy as your `trusted_proxies` setting. Without it, Caddy ignores incoming `X-Forwarded-For` (correct when Caddy is the edge). Behind a load balancer or CDN:

```caddyfile
{
	servers {
		trusted_proxies static 10.0.0.0/8
		trusted_proxies_strict
		client_ip_headers CF-Connecting-IP X-Forwarded-For
	}
}
```

- `trusted_proxies_strict` parses `X-Forwarded-For` right-to-left and stops at the first untrusted hop, which resists spoofed left-hand entries. Use it when every proxy in the chain appends rather than replaces.
- `client_ip_headers` lists which headers to consult, in order.

### Dynamic upstreams

Upstreams can be resolved from DNS per request (with caching) instead of being listed statically, which suits autoscaling groups and service discovery:

```caddyfile
app.example.com {
	reverse_proxy {
		dynamic a {
			name app.internal
			port 8080
			refresh 30s
		}
	}
}
```

```caddyfile
app.example.com {
	reverse_proxy {
		dynamic srv {
			service http
			proto tcp
			name app.internal
			refresh 1m
		}
	}
}
```

Active health checks don't apply to dynamic upstreams; rely on passive checks and retries.

### Streaming, buffering and long-lived connections

```caddyfile
reverse_proxy localhost:3000 {
	request_buffers 4MiB
	response_buffers 1MiB
	flush_interval -1
	stream_timeout 24h
	stream_close_delay 5m
}
```

| Option | Effect | Use when |
|---|---|---|
| `request_buffers` | Read up to this much of the request body before contacting the backend | The backend can't handle slow clients or chunked uploads |
| `response_buffers` | Buffer the response before sending | Rarely; it hurts time-to-first-byte |
| `flush_interval -1` | Flush every write immediately | SSE and chunked streaming that arrives in bursts |
| `stream_timeout` | Hard cap on WebSocket and other upgraded connections | You want to force periodic reconnects |
| `stream_close_delay` | Keep upgraded connections alive this long after a config reload | Avoiding a reconnect storm on every reload |

`stream_close_delay` is the one most people are missing: without it, every `caddy reload` drops all WebSockets at once.

### Transport tuning

```caddyfile
reverse_proxy localhost:3000 {
	transport http {
		dial_timeout 3s
		response_header_timeout 30s
		read_timeout 1m
		write_timeout 1m
		keepalive 2m
		keepalive_idle_conns 200
		keepalive_idle_conns_per_host 32
		max_conns_per_host 500
	}
}
```

Set `dial_timeout` low (a healthy backend connects in milliseconds) and `response_header_timeout` to your slowest legitimate endpoint. `max_conns_per_host` is a simple way to protect a fragile backend from a traffic spike.

For gRPC or other cleartext HTTP/2 backends, use the `h2c://` scheme:

```caddyfile
grpc.example.com {
	reverse_proxy h2c://localhost:50051
}
```

Unix sockets avoid the TCP stack entirely for same-host backends:

```caddyfile
reverse_proxy unix//run/app/app.sock
```

### PROXY protocol

When a layer-4 load balancer (AWS NLB, HAProxy in TCP mode) sits in front of Caddy, the client address arrives via PROXY protocol rather than a header. Accept it with a listener wrapper; order matters, and `tls` must come after `proxy_protocol`:

```caddyfile
{
	servers {
		listener_wrappers {
			proxy_protocol {
				timeout 5s
				allow 10.0.0.0/8
			}
			tls
		}
	}
}
```

Always set `allow`; otherwise anyone who can reach the port can claim any source address. To *send* PROXY protocol to a backend:

```caddyfile
reverse_proxy localhost:3000 {
	transport http {
		proxy_protocol v2
	}
}
```

### Sticky sessions

```caddyfile
reverse_proxy app1:8080 app2:8080 {
	lb_policy cookie lb_session {$LB_SECRET:change-me}
}
```

Caddy sets an HMAC-signed cookie naming the chosen upstream and honours it on later requests, falling back to another upstream if that one is down. Prefer making the app stateless; use this when you can't.

---

## 18. Advanced Caddyfile techniques

### `map`: lookup tables

`map` computes one or more variables from an input, once per request. It replaces long chains of matchers.

```caddyfile
*.example.com {
	map {host} {backend} {
		a.example.com localhost:9001
		b.example.com localhost:9002
		~^(.+)\.dev\.example\.com$ localhost:9002
		default localhost:9001
	}
	reverse_proxy {backend}
}
```

```caddyfile
example.com {
	map {path} {tier} {
		~^/vip/ gold
		~^/user/(\d+)$ "user-${1}"
		default standard
	}
	header X-Tier {tier}
	respond "tier={tier}"
}
```

Rules that trip people up:

- Inputs are **exact strings** or, with a `~` prefix, **regular expressions**. They are not path globs: `/vip/*` matches only the literal text `/vip/*`. Use `~^/vip/`.
- Capture groups are available in outputs as `${1}`, `${2}`.
- Always give a `default`, or the variable is empty when nothing matches.
- A wildcard site like the first example needs the DNS challenge (or `tls internal`) to get its certificate.

### `vars`: per-request variables

```caddyfile
example.com {
	vars plan free

	@beta header X-Beta 1
	vars @beta plan beta

	@isbeta vars {vars.plan} beta
	respond @isbeta "beta features"

	respond "plan={vars.plan}"
}
```

Set with `vars`, read with `{vars.name}`, match with the `vars` matcher. They are a clean way to make one decision early and act on it in several places.

### Named routes: define once, run many times

Snippets are copied into every place they are imported, so a snippet used by 500 sites produces 500 copies of the config in memory. A **named route** is compiled once and invoked by reference:

```caddyfile
&(app-proxy) {
	reverse_proxy localhost:9001
}

a.example.com {
	invoke app-proxy
}

b.example.com {
	invoke app-proxy
}
```

Use snippets for small textual reuse and named routes for heavy shared handlers (large proxy pools, auth chains) across many sites.

### Snippets that wrap a block

`{block}` inserts whatever block the caller passes, which lets a snippet act as a wrapper. Combined with a heredoc for multi-line strings:

```caddyfile
(site) {
	encode zstd gzip
	{block}
}

example.com {
	import site {
		respond <<HTML
			<h1>Hello</h1>
			<p>from a heredoc</p>
			HTML 200
	}
}
```

A heredoc starts with `<<MARKER` and ends at the line containing the marker; leading indentation is stripped, and anything after the closing marker (`200` here) is treated as further arguments.

### CEL expressions

When combinations of matchers aren't enough, `expression` evaluates a [CEL](https://cel.dev/) expression. Every matcher is available as a function, and placeholders work as values:

```caddyfile
api.example.com {
	@write `method('POST', 'PUT', 'DELETE') && path('/api/*') && !header({'X-Api-Key': '*'})`
	respond @write "missing api key" 401

	@old expression `{http.request.uri.query}.contains('v=1') || {header.User-Agent}.startsWith('legacy')`
	respond @old "old client" 410

	reverse_proxy localhost:4000
}
```

- The first form (backticks directly after the matcher name) is shorthand for `expression`.
- OR and NOT logic, which plain matchers express awkwardly, are natural here.
- Since 2.11.8 a matcher may contain only **one** `expression` line; join conditions with `&&`.

### `url_pattern` (2.11.6 and later)

A matcher using the web-standard URLPattern syntax, with named groups exposed as placeholders:

```caddyfile
example.com {
	@item url_pattern /items/:id
	respond @item "item {http.url_pattern.pathname.id}"
	respond "other"
}
```

It reads more easily than `path_regexp` for REST-style routes.

### Templates

`templates` runs responses through Go's template engine, giving static sites includes, request data and simple logic without an app server:

```caddyfile
example.com {
	root * /srv/site
	templates
	file_server
}
```

```html
<p>You asked for {{placeholder "http.request.uri.path"}} from {{.RemoteIP}}.</p>
<p>Hello, {{.Req.URL.Query.Get "name"}}.</p>
{{include "/footer.html"}}
```

Never run templates over content users can upload: a template can read files and make sub-requests.

### Structured error handling

`error` raises an error deliberately; `handle_errors` catches errors from anywhere in the site, optionally filtered by status:

```caddyfile
example.com {
	error /private/* "Nope" 403
	error /gone 410

	reverse_proxy localhost:3000

	handle_errors 403 {
		respond "custom forbidden" 403
	}
	handle_errors 4xx {
		respond "client error {err.status_code}"
	}
}
```

Put the most specific `handle_errors` block first; since 2.11.8 they are evaluated in the order written.

### Choosing between `handle`, `route` and `order`

| Tool | Guarantees | Reach for it when |
|---|---|---|
| `handle` | Exactly one sibling block runs | Splitting traffic by path or host |
| `handle_path` | Same, plus prefix stripping | Mounting an app under a sub-path |
| `route` | Directives run in written order | A specific sequence matters inside one branch |
| `order` (global) | Moves a directive for the whole config | A plugin directive, or a rule you want everywhere |

If a config surprises you, `caddy adapt --pretty` shows the order Caddy actually chose.

---

## 19. PKI and advanced TLS

### Customizing the internal CA

```caddyfile
{
	pki {
		ca local {
			name "Example Corp Internal CA"
			root_cn "Example Corp Root"
			intermediate_cn "Example Corp Intermediate"
			intermediate_lifetime 30d
		}
	}
}
```

The root key signs only the intermediate; leaf certificates are signed by the intermediate and are short-lived (12 hours by default) with automatic renewal. Fetch the CA's certificates from the admin API at `GET /pki/ca/local`, or copy `pki/authorities/local/root.crt` from the data directory to distribute to clients.

### Running your own ACME CA

Caddy can act as an ACME server, so every other machine on your network (other Caddy instances, certbot, Traefik, anything speaking ACME) gets automatic certificates from your private CA.

**The CA:**

```caddyfile
ca.internal.example.com {
	tls internal
	acme_server {
		lifetime 24h
	}
}
```

**A client Caddy:**

```caddyfile
{
	acme_ca https://ca.internal.example.com/acme/local/directory
	acme_ca_root /etc/caddy/internal-root.crt
}

app.internal.example.com {
	reverse_proxy localhost:8080
}
```

`acme_ca_root` is the CA's `root.crt`, copied over once. The CA must be able to reach each client on port 80 or 443 to validate the challenge, and both sides must resolve each other's names. This exact pair was tested end to end: the client obtained a 24-hour certificate for its hostname from the other instance and served HTTPS with it.

This gives you mutual trust inside a network without touching a public CA, and with short lifetimes, revocation stops mattering much.

### Multiple issuers, ACME profiles and key types

```caddyfile
example.com {
	tls {
		issuer acme {
			dir https://acme-v02.api.letsencrypt.org/directory
			email admin@example.com
			profile shortlived
		}
		issuer zerossl {env.ZEROSSL_API_KEY}
		key_type p384
	}
	reverse_proxy localhost:3000
}
```

- Issuers are tried in order; if the first fails, Caddy moves to the next. The default setup does the same with Let's Encrypt and then ZeroSSL, but only if the global `email` option is set.
- `profile` selects an ACME profile where the CA offers them. Profile names are CA-specific (`shortlived` is one of Let's Encrypt's), so check what your CA advertises.
- `key_type` accepts `ed25519`, `p256` (default), `p384`, `rsa2048`, `rsa4096`. Stay on `p256` unless a client forces otherwise.

### Tightening protocol parameters

```caddyfile
example.com {
	tls {
		protocols tls1.2 tls1.3
		curves x25519mlkem768 x25519 secp256r1
		ciphers TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384 TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256
		alpn h2 http/1.1
	}
	reverse_proxy localhost:3000
}
```

Caddy's defaults already exclude weak options and include a post-quantum hybrid key exchange, and they improve as you upgrade. Pinning lists by hand freezes you at today's best practice, so do it only for a compliance requirement. `ciphers` applies to TLS 1.2 only; TLS 1.3 suites are not configurable. Names are case-sensitive (`tls1.3`, not `TLS1.3`), and since 2.11.8 unknown names are a config error rather than being ignored.

### Optional client certificates

Request a certificate without requiring one, then route on whether it was presented:

```caddyfile
secure.example.com {
	tls {
		client_auth {
			mode verify_if_given
			trust_pool file /etc/caddy/client-ca.pem
		}
	}

	@hascert expression {http.request.tls.client.subject} != ""
	handle @hascert {
		reverse_proxy localhost:8080 {
			header_up X-Client-Subject {http.request.tls.client.subject}
		}
	}
	handle {
		respond "client certificate required" 403
	}
}
```

In testing, a client with no certificate got the `403`, a client with a certificate signed by the trusted CA reached the backend with `X-Client-Subject: CN=alice`, and a client presenting a certificate from an unknown CA failed the TLS handshake outright.

Modes are `request`, `require`, `verify_if_given` and `require_and_verify`. Only the two `verify` modes check the certificate against your CA; never make an authorization decision on `request` or `require` alone. If the backend trusts `X-Client-Subject`, make sure nothing else can reach it and strip any client-supplied copy of that header.

### Encrypted ClientHello (ECH)

ECH hides the requested hostname from network observers by encrypting it under a key published in DNS.

```caddyfile
{
	ech ech.example.com
}

example.com {
	reverse_proxy localhost:3000
}
```

The argument is the public "outer" name observers see instead. Caddy generates and rotates the keys, but clients learn them from HTTPS DNS records, so for ECH to take effect Caddy must be able to publish those records, which requires a DNS provider plugin for your zone. The config above was syntax-checked only; publication was not tested.

### Certificates Caddy doesn't issue

Load certificates at handshake time from an external service instead of ACME:

```caddyfile
example.com {
	tls {
		get_certificate http http://localhost:9000/certs
	}
	reverse_proxy localhost:3000
}
```

And manage certificates for names that have no site block (for example, to hand to another service via shared storage):

```caddyfile
{
	tls_automate_names extra.example.com
}
```

### Storage and clustering

Every Caddy instance configured with the **same storage** acts as one cluster for certificate purposes: they share certificates, coordinate issuance with locks so only one instance orders each certificate, and any instance can answer an ACME challenge started by another.

```caddyfile
{
	storage file_system /mnt/shared/caddy
}
```

`file_system` on a shared mount (NFS, EFS) is built in. Redis, Consul, S3, DynamoDB and PostgreSQL backends exist as plugins, for example (needs the plugin; not validated here):

```text
{
	storage redis {
		host redis.internal
		port 6379
	}
}
```

Requirements for the storage backend: strong consistency and working locks. Eventually consistent stores cause duplicate orders.

### On-demand TLS at scale

For thousands of customer domains:

- The `ask` endpoint ([section 7](#7-https-and-tls)) must be fast and backed by your own database of verified domains; it is called on the handshake path for unknown names.
- Use shared storage so a certificate obtained by one node is available to all.
- Expect the first request for a new domain to take a few seconds while the certificate is issued.
- Watch your CA's rate limits; issuing through more than one issuer spreads the load.

---

## 20. JSON config and API automation

### When to go JSON-native

- Config is generated by a control plane (per-tenant routes, deploy tooling).
- You change small parts of the config frequently without rewriting the whole thing.
- You need a module option the Caddyfile doesn't expose.

A practical path: write a Caddyfile, run `caddy adapt --pretty`, and use the output as the template your tooling fills in. The API can also adapt for you: `POST /adapt` with `Content-Type: text/caddyfile` returns the JSON without loading it.

### Addressing config with `@id`

Paths like `/config/apps/http/servers/srv0/routes/3/handle/0` break whenever an index shifts. Tag any JSON object with `@id` and address it directly:

```json
{
  "apps": {
    "http": {
      "servers": {
        "main": {
          "listen": [":443"],
          "routes": [
            {
              "match": [{ "host": ["app.example.com"] }],
              "handle": [
                {
                  "@id": "app_proxy",
                  "handler": "reverse_proxy",
                  "upstreams": [{ "dial": "10.0.0.11:8080" }]
                }
              ]
            }
          ]
        }
      }
    }
  }
}
```

```bash
# Read
curl -s localhost:2019/id/app_proxy/upstreams

# Replace the upstream list (zero-downtime)
curl -X PATCH localhost:2019/id/app_proxy/upstreams \
  -H "Content-Type: application/json" \
  -d '[{"dial": "10.0.0.12:8080"}]'

# Append one upstream
curl -X POST localhost:2019/id/app_proxy/upstreams \
  -H "Content-Type: application/json" \
  -d '{"dial": "10.0.0.13:8080"}'
```

HTTP verbs map to operations: `GET` reads, `POST` appends to arrays or creates, `PUT` inserts, `PATCH` replaces, `DELETE` removes.

### Safe concurrent changes

Two automation jobs editing config at once can overwrite each other. Every `GET` returns an `Etag`; send it back in `If-Match` and Caddy rejects the write with `412 Precondition Failed` if the config changed in between:

```bash
ETAG=$(curl -s -D- -o /dev/null localhost:2019/id/app_proxy/upstreams \
  | grep -i '^etag:' | cut -d' ' -f2- | tr -d '\r')

curl -X PATCH localhost:2019/id/app_proxy/upstreams \
  -H "If-Match: $ETAG" \
  -H "Content-Type: application/json" \
  -d '[{"dial": "10.0.0.14:8080"}]'
```

### Useful endpoints beyond `/config`

| Endpoint | Purpose |
|---|---|
| `POST /load` | Replace the whole config (`400` on an invalid one; the old config keeps running) |
| `POST /adapt` | Convert a config to JSON without applying it |
| `GET /id/<id>/...` | Address tagged objects |
| `GET /reverse_proxy/upstreams` | Upstream health and in-flight request counts |
| `GET /pki/ca/<id>` | Internal CA certificates |
| `GET /metrics` | Prometheus metrics |
| `GET /debug/pprof/` | Go profiling data |
| `POST /stop` | Graceful shutdown |

### Locking the admin endpoint down

```caddyfile
{
	admin unix//run/caddy/admin.sock {
		origins localhost
		enforce_origin
	}
	persist_config off
}
```

- A Unix socket puts access under filesystem permissions. Use it with `curl --unix-socket /run/caddy/admin.sock http://localhost/config/`.
- `enforce_origin` rejects requests whose `Origin`/`Host` isn't listed, which blocks DNS-rebinding attacks from a browser on the same machine.
- `persist_config off` stops Caddy writing the applied config to disk, for when the config contains secrets or your tooling is the source of truth.

### Pulling config from a control plane

Instead of pushing config to each node, a node can fetch it on start and on a timer:

```json
{
  "admin": {
    "listen": "localhost:2019",
    "config": {
      "load": {
        "module": "http",
        "url": "https://config.internal.example.com/caddy.json",
        "timeout": "10s"
      },
      "load_delay": "5m"
    }
  }
}
```

The loaded config must itself contain the same `admin.config` section, or the node stops polling after the first load. Serve the config over HTTPS with client authentication; whoever controls that URL controls the server.

---

## 21. Observability in depth

### Logger topology

Caddy has one logging pipeline with named loggers, each with its own sink, level and filter. Split by concern:

```caddyfile
{
	log default {
		output stderr
		format json
		level INFO
		exclude http.log.access
	}
	log access {
		output file /var/log/caddy/access.log {
			roll_size 100MiB
			roll_keep 14
		}
		include http.log.access
		sampling {
			interval 1s
			first 100
			thereafter 100
		}
	}
	log acme_debug {
		output file /var/log/caddy/tls.log
		include tls
		level DEBUG
	}
}
```

- `include`/`exclude` filter by logger name. Access logs are `http.log.access`; TLS and certificate activity is under `tls`.
- `sampling` caps volume under load: per `interval`, log the `first` N entries, then every `thereafter`-th.
- The third logger gives DEBUG detail for certificates only, without turning on global `debug`.

Route one site's access log to its own file by naming its logger:

```caddyfile
{
	log api_access {
		output file /var/log/caddy/api.log
		include http.log.access.api
	}
}

api.example.com {
	log api
	reverse_proxy localhost:4000
}
```

### Enriching access logs and correlating requests

```caddyfile
example.com {
	log
	log_append request_id {http.request.uuid}
	log_append upstream {http.reverse_proxy.upstream.hostport}

	@health path /healthz
	log_level @health DEBUG

	header X-Request-ID {http.request.uuid}
	reverse_proxy localhost:3000 {
		header_up X-Request-ID {http.request.uuid}
	}
}
```

- `{http.request.uuid}` is generated once per request. Here the same ID goes to the backend, back to the client, and into the access log, so one value ties all three together.
- `log_append` adds fields to the access log entry.
- `log_level` (2.11.8 and later) lowers health checks to DEBUG, so they vanish from an INFO-level log without being dropped entirely the way `log_skip` drops them.

### Metrics reference

Enable HTTP metrics with the global `metrics` option. Add `per_host` only if you have a bounded number of hosts, since it multiplies series:

```caddyfile
{
	metrics {
		per_host
	}
}
```

Series exposed at `/metrics` on the admin endpoint:

| Metric | Type | Meaning |
|---|---|---|
| `caddy_http_requests_total` | counter | Requests handled, by `server` and `handler` |
| `caddy_http_requests_in_flight` | gauge | Requests currently being served |
| `caddy_http_request_duration_seconds` | histogram | Total time to handle a request |
| `caddy_http_response_duration_seconds` | histogram | Time to first byte of the response |
| `caddy_http_request_size_bytes` | histogram | Request sizes |
| `caddy_http_response_size_bytes` | histogram | Response sizes |
| `caddy_reverse_proxy_upstreams_healthy` | gauge | 1 or 0 per upstream |
| `caddy_config_last_reload_successful` | gauge | 1 if the last reload worked |
| `caddy_config_last_reload_success_timestamp_seconds` | gauge | When it last worked |

The `caddy_http_*` series appear only once `metrics` is enabled and a request has been served; the last three are always present.

Queries worth having on a dashboard:

```promql
# Requests per second, per server
sum by (server) (rate(caddy_http_requests_total[5m]))

# 95th percentile latency
histogram_quantile(0.95,
  sum by (le, server) (rate(caddy_http_request_duration_seconds_bucket[5m])))

# Share of responses that are 5xx
sum(rate(caddy_http_request_duration_seconds_count{code=~"5.."}[5m]))
  / sum(rate(caddy_http_request_duration_seconds_count[5m]))
```

Alert rules:

```yaml
groups:
  - name: caddy
    rules:
      - alert: CaddyUpstreamDown
        expr: caddy_reverse_proxy_upstreams_healthy == 0
        for: 2m
        labels: { severity: page }
        annotations:
          summary: "Upstream {{ $labels.upstream }} is unhealthy"

      - alert: CaddyReloadFailed
        expr: caddy_config_last_reload_successful == 0
        for: 1m
        labels: { severity: warn }
        annotations:
          summary: "The last Caddy config reload failed; the old config is still running"

      - alert: CaddyHighErrorRate
        expr: |
          sum(rate(caddy_http_request_duration_seconds_count{code=~"5.."}[5m]))
            / sum(rate(caddy_http_request_duration_seconds_count[5m])) > 0.05
        for: 5m
        labels: { severity: page }
        annotations:
          summary: "More than 5% of responses are 5xx"
```

Certificate expiry is not exported as a metric. Monitor it from outside with a blackbox probe (`probe_ssl_earliest_cert_expiry`), which also catches the case where Caddy is down.

### Distributed tracing

```caddyfile
api.example.com {
	tracing {
		span api-gateway
	}
	reverse_proxy localhost:4000
}
```

`tracing` creates an OpenTelemetry span per request, continues an incoming `traceparent`, and propagates the context to the backend. The exporter is configured through the standard OpenTelemetry environment variables, not the Caddyfile:

```bash
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://otel-collector:4317
OTEL_SERVICE_NAME=caddy-edge
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1
```

Access log entries for traced requests gain `traceID` and `spanID` fields, which lets you jump from a log line to its trace. An incoming `traceparent` header is honoured, so the ID matches the caller's.

### Profiling

The admin endpoint serves Go's profiler, which is how you find out where CPU or memory is going under real load:

```bash
go tool pprof http://localhost:2019/debug/pprof/profile?seconds=30   # CPU
go tool pprof http://localhost:2019/debug/pprof/heap                 # memory
curl -s 'http://localhost:2019/debug/pprof/goroutine?debug=1' | head -40   # stuck goroutines
```

A goroutine count that only grows usually means connections that never close: look at timeouts and at upstreams that hang.

---

## 22. Extending Caddy

### How a module works

A module is a Go type that registers itself under an ID such as `http.handlers.stamp`. Caddy's lifecycle for each module instance is: **decode** its JSON config into the struct, **provision** it (set up state), **validate** it, **use** it, and **clean up** on reload. The Caddyfile is optional sugar: you write a small parser that fills in the same struct.

### A complete HTTP handler

This handler sets a response header from a value that may contain placeholders. The source below follows the documented module API but **was not compiled** for this guide (the build needs network access that wasn't available), so treat it as a starting point and expect to fix small errors.

```go
package stamp

import (
	"fmt"
	"net/http"

	"github.com/caddyserver/caddy/v2"
	"github.com/caddyserver/caddy/v2/caddyconfig/caddyfile"
	"github.com/caddyserver/caddy/v2/caddyconfig/httpcaddyfile"
	"github.com/caddyserver/caddy/v2/modules/caddyhttp"
	"go.uber.org/zap"
)

func init() {
	caddy.RegisterModule(Stamp{})
	httpcaddyfile.RegisterHandlerDirective("stamp", parseCaddyfile)
	// Give the directive a default position so users don't need a global `order`.
	httpcaddyfile.RegisterDirectiveOrder("stamp", httpcaddyfile.Before, "respond")
}

// Stamp adds an X-Stamp header to every response.
type Stamp struct {
	// Value is the header value; placeholders are expanded per request.
	Value string `json:"value,omitempty"`

	logger *zap.Logger
}

// CaddyModule returns the module's ID and constructor.
func (Stamp) CaddyModule() caddy.ModuleInfo {
	return caddy.ModuleInfo{
		ID:  "http.handlers.stamp",
		New: func() caddy.Module { return new(Stamp) },
	}
}

// Provision sets up the module after its config is loaded.
func (s *Stamp) Provision(ctx caddy.Context) error {
	s.logger = ctx.Logger()
	return nil
}

// Validate rejects unusable configs at load time, not at request time.
func (s *Stamp) Validate() error {
	if s.Value == "" {
		return fmt.Errorf("stamp: a value is required")
	}
	return nil
}

// ServeHTTP is the middleware itself.
func (s Stamp) ServeHTTP(w http.ResponseWriter, r *http.Request, next caddyhttp.Handler) error {
	repl := r.Context().Value(caddy.ReplacerCtxKey).(*caddy.Replacer)
	w.Header().Set("X-Stamp", repl.ReplaceAll(s.Value, ""))
	return next.ServeHTTP(w, r)
}

// UnmarshalCaddyfile parses:  stamp <value>
func (s *Stamp) UnmarshalCaddyfile(d *caddyfile.Dispenser) error {
	d.Next() // consume the directive name
	if !d.NextArg() {
		return d.ArgErr()
	}
	s.Value = d.Val()
	if d.NextArg() {
		return d.ArgErr()
	}
	return nil
}

func parseCaddyfile(h httpcaddyfile.Helper) (caddyhttp.MiddlewareHandler, error) {
	var s Stamp
	err := s.UnmarshalCaddyfile(h.Dispenser)
	return &s, err
}

// Compile-time checks that the type implements what we claim.
var (
	_ caddy.Provisioner           = (*Stamp)(nil)
	_ caddy.Validator             = (*Stamp)(nil)
	_ caddyhttp.MiddlewareHandler = (*Stamp)(nil)
	_ caddyfile.Unmarshaler       = (*Stamp)(nil)
)
```

Build and try it:

```bash
go mod init example.com/stamp && go mod tidy
xcaddy build --with example.com/stamp=.
./caddy list-modules | grep stamp
```

```text
:8080 {
	stamp "served-by {system.hostname}"
	respond "hi"
}
```

Habits that keep modules healthy:

- Do expensive setup in `Provision`, never in `ServeHTTP`.
- Fail in `Validate` so a bad config is rejected on reload and the old config keeps serving.
- Implement `caddy.CleanerUpper` if you start goroutines or open connections; otherwise every reload leaks them.
- Return errors from `ServeHTTP` with `caddyhttp.Error(status, err)` so `handle_errors` can catch them.
- Other namespaces work the same way: `http.matchers.*`, `tls.issuance.*`, `caddy.storage.*`, `dns.providers.*`, `caddy.logging.encoders.*`.

### Beyond HTTP: layer 4

The `caddy-l4` plugin adds raw TCP/UDP proxying and protocol multiplexing, so one Caddy can front databases, SSH or mail alongside HTTP. A sketch (needs the plugin; not validated here, so check the plugin's README for current syntax):

```text
{
	layer4 {
		:5432 {
			route {
				proxy db1:5432 db2:5432
			}
		}
	}
}
```

---

## 23. Operating at scale

### High-availability topologies

| Topology | How | Notes |
|---|---|---|
| Active/active behind an L4 load balancer | Two or more Caddy nodes, a TCP load balancer in front, shared certificate storage | The standard choice. Use PROXY protocol to keep client IPs. |
| Floating IP (keepalived/VRRP) | Two nodes, one virtual IP that moves on failure | No load balancer needed; only one node serves at a time. |
| DNS round-robin / anycast | Each node has its own public address | Failover is only as fast as DNS TTLs or BGP convergence. |

In every case, **share the certificate storage** ([section 19](#19-pki-and-advanced-tls)). Without it each node orders its own certificates, multiplying CA requests, and HTTP-01 challenges fail whenever the CA's validation request lands on a node that didn't start the order.

Keep config identical across nodes by deploying the same file from version control, or have nodes pull it ([section 20](#20-json-config-and-api-automation)).

### Graceful reloads and shutdowns

Reloads are free: new config takes over new connections while old requests finish. Shutdowns (deploys, node replacement) need two settings to be clean behind a load balancer:

```caddyfile
{
	grace_period 10s
	shutdown_delay 5s
}

example.com {
	handle /healthz {
		@draining vars {http.shutting_down} true
		respond @draining "draining" 503
		respond "ok"
	}
	handle {
		reverse_proxy localhost:3000
	}
}
```

- On a stop signal, Caddy waits `shutdown_delay` **while still serving normally**. During that window `{http.shutting_down}` is true, so the health check above starts returning `503` and the load balancer takes the node out of rotation before any connection is refused.
- Then listeners close and in-flight requests get up to `grace_period` to finish.

**Give the supervisor enough time.** The stock systemd unit has `TimeoutStopSec=5s` and Docker waits 10 seconds, after which Caddy is killed. Both are shorter than the 15 seconds this config can take, so raise them:

```ini
# sudo systemctl edit caddy
[Service]
TimeoutStopSec=20s
```

In Compose, set `stop_grace_period: 20s` on the service.

Set `shutdown_delay` a little longer than the load balancer's health-check interval times its failure threshold. In testing, the health endpoint flipped to `503` during the delay while regular requests were still answered.

### Limits and timeouts

Since 2.11.6 Caddy ships with protective defaults (16 KiB request headers, 1-minute idle read/write timeouts). Tune them per server:

```caddyfile
{
	servers {
		max_header_size 32KB
		timeouts {
			read_header 10s
			read_body 30s
			read_body_idle 2m
			write_idle 2m
			idle 3m
		}
		keepalive_interval 30s
		expected_dot_headers X.Custom.Header
	}
}
```

| Option | Protects against |
|---|---|
| `max_header_size` | Memory exhaustion from huge headers. Over the limit gets `431`. |
| `read_header` | Slowloris: clients that trickle headers |
| `read_body` | Hard cap on reading a whole body. Leave unset if you accept large uploads. |
| `read_body_idle` / `write_idle` | Stalled transfers; the timer resets whenever bytes move |
| `idle` | Keep-alive connections held open doing nothing |

Raise limits for specific routes rather than globally. The per-route `timeouts` directive overrides the server-wide values for matching requests:

```caddyfile
example.com {
	handle /upload/* {
		timeouts {
			read_timeout 30m
			write_timeout 30m
		}
		request_body {
			max_size 5GB
		}
		reverse_proxy localhost:3000
	}
	handle {
		reverse_proxy localhost:3000
	}
}
```

### Resource limits in containers

Recent Caddy builds read the container's CPU and memory limits (cgroups) at startup and size the Go runtime to match, so a container limited to 2 CPUs and 512 MB behaves sensibly without tuning. Override with the standard Go variables if needed:

```bash
GOMAXPROCS=2
GOMEMLIMIT=400MiB
```

Set a memory limit on the container either way; an unlimited proxy under a traffic spike will take whatever the host has.

### Socket activation

systemd can own the listening sockets and hand them to Caddy, which allows binding privileged ports with no capabilities at all and restarting Caddy without closing the listening socket:

```caddyfile
example.com {
	bind fd/3 {
		protocols h1 h2
	}
	bind fdgram/4 {
		protocols h3
	}
	reverse_proxy localhost:3000
}
```

`fd/3` is the first socket systemd passes (TCP 443), `fdgram/4` the second (UDP 443 for HTTP/3). The matching `.socket` unit defines `ListenStream=443` and `ListenDatagram=443` in that order.

### Testing config in CI

Treat the Caddyfile like code. `caddy fmt --diff` exits non-zero when the file isn't formatted, and `caddy validate` exits non-zero on any config error:

```yaml
name: caddy-config
on: [pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Formatting
        run: docker run --rm -v "$PWD:/work" -w /work caddy:2.11 caddy fmt --diff Caddyfile
      - name: Validate
        run: docker run --rm -v "$PWD:/work" -w /work caddy:2.11 caddy validate --config Caddyfile
```

Things learned the hard way:

- `validate` **provisions** modules, so it fails if a referenced certificate file, CA bundle or log directory doesn't exist on the CI machine. Either create placeholders or fall back to `caddy adapt`, which checks syntax only.
- Use the image (or binary) with the **same plugins** as production, or every plugin directive fails as unknown.
- Pin the version in CI to what production runs.

For a behavioural smoke test, start the real config with `local_certs` added and hit it by hostname without touching DNS:

```bash
curl -sk --resolve app.example.com:443:127.0.0.1 https://app.example.com/healthz
```

Assert on status codes, redirects and a few headers for each site. This catches matcher mistakes (`/api` versus `/api/*`), which syntax validation never will.

### Benchmarking without fooling yourself

- Use a load generator that speaks the protocol you care about: `oha` or `wrk` for HTTP/1.1, `h2load` for HTTP/2 and HTTP/3, `k6` for scripted scenarios.
- Run the generator on a **different machine**; on the same host you are measuring the fight for CPU.
- Test with TLS and compression on, with realistic response sizes, through the real backend. A `respond "hi"` benchmark measures nothing you will deploy.
- Watch latency percentiles (p95, p99) at a fixed request rate rather than chasing maximum requests per second.
- Turn off `debug`, and compare against the backend hit directly so you know what the proxy layer actually costs.
- Change one thing at a time, and capture a CPU profile ([section 21](#21-observability-in-depth)) before guessing.

### Backup and disaster recovery

What to back up, in priority order:

1. **The config** (it should be in version control already).
2. **The data directory** or shared storage: ACME account keys, certificates, and the internal CA's root key. Losing the internal root means re-distributing trust to every client.

```bash
caddy storage export --config /etc/caddy/Caddyfile --output caddy-storage.tar
caddy storage import --config /etc/caddy/Caddyfile --input caddy-storage.tar
```

These commands work with whatever storage backend the config names, which also makes them the way to migrate from local disk to shared storage. The archive contains private keys: encrypt it and restrict access.

If a public-CA certificate store is lost entirely, Caddy simply re-issues on start. The risk is rate limits when many certificates are requested at once, which is the main reason to keep the backup.

---

## 24. Cheat sheet

### CLI

```bash
caddy run                         # run in foreground (uses ./Caddyfile)
caddy run --config /path/Caddyfile --watch   # auto-reload on file change (dev)
caddy start                       # run in background
caddy stop                        # stop background instance
caddy reload                      # apply config with zero downtime
caddy validate --config Caddyfile # check config
caddy fmt --overwrite Caddyfile   # format config
caddy adapt --config Caddyfile --pretty      # Caddyfile -> JSON
caddy file-server --browse --listen :8080    # quick static server
caddy reverse-proxy --from example.com --to :3000   # quick proxy
caddy respond "hi" --listen :8080 # quick stub server
caddy hash-password               # bcrypt hash for basic_auth
caddy trust / caddy untrust       # install/remove local root CA
caddy list-modules                # modules in this binary
caddy add-package <module>        # add a plugin
caddy upgrade                     # upgrade binary in place
caddy version                     # print version
caddy environ                     # print environment as Caddy sees it
```

### Caddyfile skeleton

```caddyfile
{
	email you@example.com
	servers {
		trusted_proxies static private_ranges
	}
}

(defaults) {
	encode zstd gzip
	header {
		Strict-Transport-Security "max-age=31536000; includeSubDomains"
		X-Content-Type-Options nosniff
		-Server
	}
	log {
		output file /var/log/caddy/access.log
	}
}

example.com {
	import defaults

	handle /api/* {
		reverse_proxy localhost:4000
	}

	handle {
		root * /srv/site
		try_files {path} /index.html
		file_server
	}
}

www.example.com {
	redir https://example.com{uri} permanent
}
```

### Quick reference

| I want to… | Use |
|---|---|
| Serve files | `root /path` + `file_server` (2.8+). Use `root * /path` for compatibility with earlier versions. |
| Proxy to an app | `reverse_proxy host:port` |
| Route by path | `handle /path/* { }` |
| Route by path and strip it | `handle_path /path/* { }` |
| Route by host inside a wildcard site | `@name host sub.example.com` + `handle @name { }` |
| Redirect | `redir <to> permanent` |
| Rewrite internally | `rewrite`, `uri`, `try_files` |
| Password-protect | `basic_auth` |
| Restrict by IP | `@x not client_ip …` + `respond @x 403` |
| Use a self-signed/internal cert | `tls internal` |
| Get a wildcard cert | `tls { dns <provider> <token> }` |
| Disable HTTPS for a site | Prefix the address with `http://` |
| Reuse config | `(snippet) { }` + `import snippet` |
| Share one heavy handler across many sites | `&(name) { }` + `invoke name` |
| Pick a backend or value from a table | `map {host} {backend} { ... }` |
| Retry on a failed upstream | `lb_retries` + `lb_try_duration` |
| Hide backend error pages | `handle_response @error { }` inside `reverse_proxy` |
| Keep WebSockets alive across reloads | `stream_close_delay 5m` |
| Raise the header size limit | `servers { max_header_size 64KB }` |
| Allow a long upload on one route | `timeouts { read_timeout 30m }` inside a `handle` |
| Drain before shutdown | `shutdown_delay` + a health check on `{http.shutting_down}` |
| Issue certificates to internal machines | `acme_server` on one Caddy, `acme_ca` on the others |
| Change one upstream without a reload | `@id` in JSON + `PATCH /id/<id>/upstreams` |
| See what's wrong | `debug` global option, `journalctl -u caddy` |

---

## 25. Further reading

- Official documentation: <https://caddyserver.com/docs/>
- Caddyfile directive reference: <https://caddyserver.com/docs/caddyfile/directives>
- Caddyfile concepts and matchers: <https://caddyserver.com/docs/caddyfile/concepts>
- JSON config structure: <https://caddyserver.com/docs/json/>
- Automatic HTTPS explained: <https://caddyserver.com/docs/automatic-https>
- Module and plugin registry: <https://caddyserver.com/docs/modules/>
- Releases and changelogs: <https://github.com/caddyserver/caddy/releases>
- Community forum: <https://caddy.community/>
- Docker image: <https://hub.docker.com/_/caddy>
- xcaddy: <https://github.com/caddyserver/xcaddy>
