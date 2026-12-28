# unraid-templates

Self-maintained [Unraid](https://unraid.net/) Community Applications Docker templates.

| Template | Image | Notes |
|---|---|---|
| **[MediaWiki](./mediawiki.xml)** | official [`mediawiki`](https://hub.docker.com/_/mediawiki) | Stock MediaWiki, nothing added. `stable` = 1.46, `lts` = 1.43. Bring your own database. |
| **[mediawiki-plus](./mediawiki-plus/)** | [`ghcr.io/jbowensii/mediawiki-plus`](https://github.com/jbowensii/unraid-templates/pkgs/container/mediawiki-plus) | MediaWiki 1.43 LTS **plus** the Variables, PluggableAuth and OpenID Connect extensions. Self-contained on SQLite — no database container. |
| **[librechat-jarvis](./librechat-jarvis/)** | [`ghcr.io/jbowensii/librechat-jarvis`](https://github.com/jbowensii/librechat-jarvis/pkgs/container/librechat-jarvis) | **LibreChat with the JARVIS face.** A pinned LibreChat release plus a thin overlay: boot screen + startup sound, blue HUD theme, JARVIS bar and gear, reactor / ring HUD panel, hands-free listening, kokoro voice packs in the image. Drop-in replacement for the LibreChat `api` container; your LibreChat config is used unchanged. Successor to aios-face. |
| **[aios-face](./aios-face/)** | [`ghcr.io/jbowensii/aios-face`](https://github.com/jbowensii/aios-face/pkgs/container/aios-face) | JARVIS-style voice + chat + image/3D front end for a self-hosted AI stack (LibreChat, ComfyUI bridge, kokoro, speaches). Desktop-chat layout with saved chats and a task panel, selectable voices and visuals. Thin client, LAN-only, HTTPS needed for the mic. |
| **[character-perspectives](./character-perspectives/)** | [`ghcr.io/jbowensii/character-perspectives`](https://github.com/jbowensii/character-perspectives/pkgs/container/character-perspectives) | Character turnaround views (front, back, side, top-down and more) and a 3D model from one reference image, via a self-hosted ComfyUI or Gemini. Models and LoRAs are configured in the app. |
| **[vtt-map-creator](./vtt-map-creator/)** | [`ghcr.io/jbowensii/vtt-map-creator`](https://github.com/jbowensii/vtt-map-creator/pkgs/container/vtt-map-creator) | Browser editor for tabletop battle maps: sketch rooms, walls, doors and light, paint the map with Gemini or a self-hosted ComfyUI, export for Foundry VTT, Universal VTT and Dungeondraft. Accounts with private, shareable maps; LAN mode or behind a login proxy. Dungeondraft packs mounted read-only. |
| **[chummer-anarchy2](./chummer-anarchy2/)** | [`ghcr.io/jbowensii/chummer-anarchy2`](https://github.com/jbowensii/chummer-anarchy2/pkgs/container/chummer-anarchy2) | Character generator and career tracker for Shadowrun: Anarchy 2.0. Ships the rules engine only — bring your own book PDFs, imported on the Books page. |
| **[image-autotagger](./image-autotagger/)** | [`ghcr.io/jbowensii/image-autotagger`](https://github.com/jbowensii/image-autotagger/pkgs/container/image-autotagger) | Offline tagging, renaming and organizing for large art collections. A local ONNX tagger and an Ollama vision model write tags, caption and title **into the files** (XMP/IPTC/EXIF). A web organizer files images into folders by tag. Originals are never modified. |
| **[Forgejo](./my-Forgejo.xml)** | official [`codeberg.org/forgejo/forgejo:16`](https://codeberg.org/forgejo/-/packages/container/forgejo/versions) | Self-hosted Git forge (GitHub alternative) with Git LFS, issues, PRs and Forgejo Actions. Web on host port 3100, SSH on 2222 (defaults 3000/222 moved to dodge a busy-host port clash). One `/data` volume. No rolling `latest` tag by design — pinned to major v16. |
| **[ForgejoRunner](./my-ForgejoRunner.xml)** | official [`data.forgejo.org/forgejo/runner:12`](https://code.forgejo.org/forgejo/runner) | Forgejo Actions CI/CD runner. Runs as root so the daemon can reach the host Docker socket; container command is `forgejo-runner daemon`. Register once against a Forgejo instance (steps in the template Overview). Pairs with the `ghcr.io/catthehacker/ubuntu` images for GitHub-Actions parity. See also [`UE-gitattributes.txt`](./UE-gitattributes.txt) for Unreal Engine Git LFS rules. |
| **ming-tts-05b** | local build (`ming-tts-05b:latest`) | [inclusionAI Ming-3.0-tts-0.5B](https://github.com/inclusionAI/Ming-3.0-tts) wrapped in a FastAPI server with an OpenAI-compatible `/v1/audio/speech` endpoint. ~3 GB VRAM. Local Dockerfile build — not published to a registry. |
| **[watermarks-remover](./my-watermarks-remover.xml)** | upstream [`ghcr.io/guillaumemeyer/watermarks-remover`](https://github.com/guillaumemeyer/watermarks-remover/pkgs/container/watermarks-remover) | HTTP backend for the `remove-ai-marks` Claude skill — strips invisible Unicode and C2PA/EXIF/XMP metadata from images, PDF, DOCX, EPUB, SVG, HTML/MD. Stateless, read-only, non-root, port 8765, no API key by default. Heavy pixel-domain backends not included (upstream licensing). |
| **[reddit-mcp-server](./my-reddit-mcp-server.xml)** | upstream [`ghcr.io/jordanburke/reddit-mcp-server`](https://github.com/jordanburke/reddit-mcp-server/pkgs/container/reddit-mcp-server) | Reddit MCP server in **keyless read-only mode** — no Reddit API client ID/secret, no username/password. Streamable HTTP on port 3000, endpoint `/mcp`, bearer-token protected (`OAUTH_ENABLED`/`OAUTH_TOKEN`, token in Vaultwarden), for MCPJungle on Tower03. Keyless reads come from Reddit RSS (retired 2026-11-13) + the free Arctic Shift archive, so most per-subreddit/post/user reads work; ranked `top`/`hot` return newest-first and the home feed/multireddits have no keyless source. Write tools need OAuth + user creds and are not configured. |
| **[gluetun-webui](./my-gluetun-webui.xml)** | upstream [`scuzza/gluetun-webui`](https://hub.docker.com/r/scuzza/gluetun-webui) | Status page and stop/start control for a Gluetun VPN container. Runs inside Gluetun's network, read-only with all capabilities dropped. No login of its own, so put it behind an auth proxy. Needs an API key in Gluetun's `/gluetun/auth/config.toml`. |

## Which one do I want?

Start with **mediawiki-plus** unless you have a reason not to. It is the same official
MediaWiki, built on top of, with the three most commonly-missed extensions already
inside the image and a working SQLite database out of the box. Its full setup guide
lives in [`mediawiki-plus/README.md`](./mediawiki-plus/README.md).

Use the plain **MediaWiki** template if you want the untouched upstream image and
intend to point it at your own MySQL/MariaDB server.

## Why these and not the old Community Applications template

The existing CA MediaWiki template (`d8sychain`) ships MediaWiki **1.33 (2019, end of
life)**. These templates use the **official, actively-maintained** `mediawiki` image
instead — current stable **1.46**, LTS **1.43**.

## Install a template on Unraid

Unraid 7.x removed Community Applications' private-template-repository feature, so
drop the XML straight into the user-templates folder. Run in the Unraid web terminal
(**Docker** tab → `>_`) or over SSH:

```bash
# mediawiki-plus (recommended)
wget -O /boot/config/plugins/dockerMan/templates-user/my-mediawiki-plus.xml \
  https://raw.githubusercontent.com/jbowensii/unraid-templates/main/mediawiki-plus/mediawiki-plus.xml

# stock MediaWiki
wget -O /boot/config/plugins/dockerMan/templates-user/my-mediawiki.xml \
  https://raw.githubusercontent.com/jbowensii/unraid-templates/main/mediawiki.xml

# watermarks-remover
wget -O /boot/config/plugins/dockerMan/templates-user/my-watermarks-remover.xml \
  https://raw.githubusercontent.com/jbowensii/unraid-templates/main/my-watermarks-remover.xml
```

They then appear under **Docker → Add Container → Template → User Templates**.

## First run (important, both templates)

The official image has **no environment-based database configuration**, so a new wiki
must be initialised once. Bind-mounting `LocalSettings.php` *before that file exists*
makes Docker create a **directory** by that name, which breaks the wiki. So in both
cases: **leave the LocalSettings.php field blank on the first start.**

- **mediawiki-plus** — run `maintenance/install.php` once from the container console,
  then mount the supplied config. Step-by-step in
  [`mediawiki-plus/README.md`](./mediawiki-plus/README.md).
- **MediaWiki** — open the WebUI, complete the web setup wizard, download the
  generated `LocalSettings.php` to appdata, then set the path and restart.

## Extensions

Most of what makes MediaWiki pleasant is **already bundled in the official image** —
you just enable it with `wfLoadExtension()`:

| Extension | What it does |
|---|---|
| **VisualEditor** | WYSIWYG, Word-like editing. Uses the built-in Parsoid. |
| **WikiEditor** | Enhanced wikitext toolbar. |
| **CodeEditor** | Syntax highlighting in the wikitext editor. |
| **Cite** | Footnotes / `<ref>` references and reference lists. |
| **ParserFunctions** | Conditional logic and string functions in templates. |
| **Scribunto** | Lua modules for advanced templates. |
| **TemplateData** | Structured template docs (drives VisualEditor's template dialog). |
| **SyntaxHighlight** | Colour-coded code blocks. |
| **ImageMap / InputBox / Poem / PdfHandler** | Clickable image regions, search/create boxes, poems, PDF thumbnails. |
| **ConfirmEdit** | CAPTCHA. |

Three commonly-wanted extensions are **not** bundled upstream. `mediawiki-plus` bakes
them into its image so they survive image updates instead of living in a mapped volume:

| Extension | What it does |
|---|---|
| **Variables** | `{{#var}}` / `{{#vardefine}}` dynamic variables. Template-heavy wikis do not render correctly without it. |
| **PluggableAuth** + **OpenID Connect** | Optional SSO against any OIDC provider. Off by default. |

Other extensions worth knowing about, none of which are included here: **Mermaid**
(diagrams), **Charts** (Wikimedia's 2025 replacement for the deprecated Graph),
**Math** (LaTeX), **Maps** (Leaflet), **Page Forms** + **Semantic MediaWiki**
(form-based editing and structured data). Tables need nothing extra — VisualEditor
edits native wikitables directly.

## Single sign-on (OIDC)

`mediawiki-plus` ships PluggableAuth and OpenIDConnect, disabled. Enable them by
uncommenting the OIDC block in
[`mediawiki-plus/LocalSettings.example.php`](./mediawiki-plus/LocalSettings.example.php)
and filling in your provider's issuer URL, client ID and secret. Register a
confidential client in your identity provider with redirect URI
`<your site URL>/index.php/Special:PluggableAuthLogin` and scopes
`openid email profile groups`.

A common permission model — public read, no self-registration, editing restricted to
one group:

```php
$wgGroupPermissions['*']['read']              = true;   // public read
$wgGroupPermissions['*']['edit']              = false;
$wgGroupPermissions['*']['createaccount']     = false;  // no self-registration
$wgGroupPermissions['*']['autocreateaccount'] = true;   // OIDC provisions accounts
$wgGroupPermissions['user']['edit']           = false;  // logged in != editor
$wgGroupPermissions['editor']['edit']         = true;   // only this group edits
$wgGroupPermissions['editor']['upload']       = true;
```

Map your provider's group to the MediaWiki group via the `groups` claim, or promote
each editor once after their first login:
`php maintenance/createAndPromote.php --group=editor "Their Username"`.

> If read is public, do **not** put forward-auth in front of the whole site at your
> reverse proxy — that blocks anonymous readers. Access control belongs in the
> permission rules above.

## MariaDB (shared server, one database per wiki)

Several low-traffic wikis can share one MariaDB. Create one database and user per wiki:

```sql
CREATE DATABASE mywiki CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'mywiki'@'%' IDENTIFIED BY 'a-strong-password';
GRANT ALL PRIVILEGES ON mywiki.* TO 'mywiki'@'%';
FLUSH PRIVILEGES;
```

Point the setup wizard (or `LocalSettings.php`) at that host, database, user and
password. See [`LocalSettings.example.php`](./LocalSettings.example.php) for a full
MySQL/MariaDB reference config.

`mediawiki-plus` does not need this — it uses an integrated SQLite database by default.

## Running several wikis

One container per wiki: its own appdata folder, its own host port, its own database
(or its own SQLite file), and its own reverse-proxy URL.

## Reverse proxy note

Both templates default to bridge networking on host port 8080. If your reverse proxy
runs as an **ipvlan** container on a custom Docker network, it cannot reach published
bridge ports on its own host — that is inherent to ipvlan. In that case put the wiki on
the same custom network with its own static IP and proxy to that IP on port 80.

## Building the mediawiki-plus image yourself

You should not need to — [`.github/workflows/mediawiki-plus.yml`](./.github/workflows/mediawiki-plus.yml)
builds and publishes it to GHCR whenever
[`mediawiki-plus/Dockerfile`](./mediawiki-plus/Dockerfile) changes, and the template
pulls the published image. If you want your own copy:

```bash
docker build -t ghcr.io/<you>/mediawiki-plus:1.43 ./mediawiki-plus
docker push  ghcr.io/<you>/mediawiki-plus:1.43
```

Then point the template's `Repository` at your image. Note that a **bare local tag**
with no registry path cannot work: Unraid's Docker cleanup prunes an unused local
image, and the next Apply fails with `pull access denied`.

## Listing in Community Applications (later)

CA no longer supports private template repos, but a public repo can be indexed by CA.
Their rules: a real GitHub account with history, a quality template, an icon, a support
link, and templates that are not machine-generated boilerplate.

## License

MIT — see [LICENSE](./LICENSE).
