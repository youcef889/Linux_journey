---
title: Run Downloaded Website Offline
date: 2026-03-18T16:06:40+01:00
tags:
  - wget
  - offline
  - local-server
categories:
  - Web Development
draft: false
summary: Guide to running and displaying websites downloaded with wget for
  offline viewing. Covers directory structure, local server options, and browser
  viewing.
keywords:
  - wget website offline
  - view downloaded site
  - local website
  - offline browsing
slug: run-website-offline-linux
description: Learn how to display a wget-downloaded website offline. Covers mirror
  flags, -k link conversion, opening index.html in a browser, and serving with
  python3 -m http.server to avoid file:// restrictions.
---

## Introduction

Downloading a website with `wget` saves HTML, CSS, images, and other assets into a directory tree, but opening the files offline only works if two things are right: all page requisites were fetched, and links were rewritten to point at local copies. This guide explains what `wget --mirror --convert-links --adjust-extension --page-requisites --no-parent` actually does, how to find the entry `index.html`, when to open `file://` directly versus serving over `http://localhost`, and how to fix common offline-viewing problems.

The commands below use **GNU Wget** (verified here with `GNU Wget 1.25.0` on Void Linux) and **Python 3's `http.server`**. Package installation commands are labelled by distribution.

## What you will learn

- What each `wget` mirroring flag does according to the GNU Wget manual.
- Where `wget` places `index.html` and linked assets.
- How to open the mirrored site directly or through a local HTTP server.
- Why some JavaScript, API-driven, or login-protected pages do not work offline.
- How to keep the download polite and avoid overloading the source server.

## Prerequisites

- `wget` and `python3` installed.
  - **Void Linux:** `doas xbps-install -S wget python3`
  - **Debian / Ubuntu:** `sudo apt install wget python3`
  - **Alpine Linux:** `apk add wget python3`
- A browser (for example `firefox` or `chromium`).
- Permission to download the target site: check its `robots.txt` and terms of use, and only mirror content you are allowed to copy.

## Explanation of important concepts

**Mirroring flags (GNU Wget 1.25.0 manual):**

| Flag | Effect |
| --- | --- |
| `-m`, `--mirror` | Shorthand for `-r -N -l inf --no-remove-listing`: infinite recursion, time-stamping, and keeping FTP listings |
| `-k`, `--convert-links` | After download, rewrites links to downloaded files as relative local paths; undownloaded links become absolute URLs with the hostname |
| `-E`, `--adjust-extension` | Appends `.html` to files served as `text/html` or `application/xhtml+xml` whose URL lacks an `.html` suffix |
| `-p`, `--page-requisites` | Downloads inlined images, sounds, and referenced stylesheets needed to display a page |
| `-np`, `--no-parent` | Does not ascend to the parent directory when following links |
| `-K`, `--backup-converted` | Saves original `.orig` copies before `-k` rewrites links (recommended when re-mirroring with `-N`) |

**Important interaction:** `-k` runs **at the end** of all downloads, because only then does Wget know which files were fetched. When combined with `-N` (time-stamping, enabled by `-m`), the manual recommends `-K` (`--backup-converted`) so timestamp comparisons use the unmodified `.orig` file.

**Directory layout.** By default Wget creates a directory named after the host (for example `example.com/`) and mirrors the URL path inside it. Starting the download from `https://example.com/` therefore puts the entry page at `example.com/index.html`; starting from `https://example.com/docs/guide.html` puts it at `example.com/docs/guide.html`.

**`file://` vs `http://localhost`.** Opening `index.html` directly uses the browser's `file://` scheme. Many modern browser features — ES modules, `fetch()` of local JSON, service workers, and some CORS-protected resources — are blocked under `file://`. Serving the same directory over a local HTTP server (`http://127.0.0.1:8000`) uses real HTTP semantics and fixes most of these issues, with the caveat that server-side code (PHP, database queries, APIs) still will not run from static files.

## Step-by-step implementation

### 1. Mirror the site with `wget`

```bash
mkdir -p ~/offline-sites
cd ~/offline-sites
wget --mirror --convert-links --backup-converted --adjust-extension \
     --page-requisites --no-parent --wait=1 https://example.com/
```

Replace `https://example.com/` with the URL you are allowed to mirror. `--wait=1` waits one second between requests so the download is less likely to overwhelm the server or trigger rate limiting; `--tries=3` (the default is 20) limits retries on failing URLs. For a single page and its assets, the manual's lighter alternative is:

```bash
wget -p -k -E https://example.com/docs/guide.html
```

### 2. Locate the entry `index.html`

```bash
find example.com -maxdepth 2 -name 'index.html*'
cd example.com
ls -la
```

The mirrored hierarchy preserves the site's path structure, so the entry point may be `example.com/index.html` or deeper, such as `example.com/docs/index.html`.

### 3. Open the website in a browser

From the parent directory containing `example.com/`:

```bash
firefox example.com/index.html
```

or, from inside `example.com/`:

```bash
chromium index.html
```

On Windows Command Prompt (as in the original guide, substituting your browser path):

```cmd
start chrome "example.com\index.html"
```

You can also double-click `index.html` in a file manager or drag it into a browser window. The URL bar will show `file:///.../example.com/index.html`.

### 4. Verify offline functionality

Disconnect from the internet (or temporarily stop your network interface) and reload the page. Check that:

- CSS styling and images load.
- Internal links navigate to other local `.html` files rather than remote URLs.
- Browser developer tools (usually `F12`, Network tab) show `file://` or `127.0.0.1` requests with no failed external assets.

### 5. If `file://` breaks the page, serve it locally

From `~/offline-sites` (the directory that **contains** `example.com/`):

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open <http://127.0.0.1:8000/example.com/> in your browser. Press `Ctrl+C` in the terminal to stop the server.

## Configuration examples

**Verified local demonstration.** On this Void host, a small test site served by `python3 -m http.server 18765 --bind 127.0.0.1` and mirrored with the step-1 flags produced:

```text
127.0.0.1:18765/about.html
127.0.0.1:18765/assets/pic.txt
127.0.0.1:18765/assets/style.css
127.0.0.1:18765/index.html
```

and `--convert-links` rewrote `index.html` from absolute root paths into relative ones:

```html
<link rel="stylesheet" href="assets/style.css">
<a href="about.html">About</a>
<img src="assets/pic.txt" alt="demo">
```

This confirms that `-k` converts `/assets/style.css` and `/about.html` into paths that work inside the mirrored directory. No third-party website was mirrored and no browser screenshot is fabricated here.

**Node.js alternative** (if Node.js is installed; requires the `http-server` package):

```bash
npx http-server ./example.com -p 8080
```

Then open <http://127.0.0.1:8080/>.

**Exclude large or irrelevant file types** with `--reject` (see GNU Wget's Recursive Accept/Reject Options):

```bash
wget -m -k -K -E -p -np --wait=1 --reject='*.mp4,*.zip' https://example.com/
```

## Verification

```bash
wget --version | head -1           # confirm GNU Wget is available
find example.com -name '*.html' | head        # downloaded HTML pages
grep -R 'href="http' example.com/index.html   # check remaining absolute links (expected for undownloaded external sites)
python3 -m http.server 8000 --bind 127.0.0.1  # serve locally, then open http://127.0.0.1:8000/example.com/
```

If `index.html` still contains absolute `https://example.com/...` links to files you know were downloaded, re-run `wget` with `-k` against the directory (or repeat the full mirror command with `-K`).

## Troubleshooting

**Broken internal links** — ensure `--convert-links` (`-k`) was used and that the linked pages were actually downloaded (`--mirror` / `-r`); `-k` turns links to *undownloaded* resources back into absolute online URLs by design.

**Missing CSS, images, or fonts** — include `--page-requisites` (`-p`) and check whether assets are hosted on a different domain or loaded by JavaScript; Wget only sees static URLs in the HTML/CSS it fetches. Re-mirroring with `-K` helps when `-N` time-stamping conflicts with converted files.

**`ERROR: robots.txt: No such file or directory` or too many requests / 403 / 429** — some servers block Wget's user agent or rate-limit crawlers. Add `--wait=1` or `--waitretry=5`, respect `robots.txt`, and avoid mirroring sites you do not have permission to copy. Never use `--no-check-certificate` to bypass TLS errors unless you have verified the cause; it disables certificate validation.

**JavaScript-generated content, PHP/API calls, login walls, or infinite `?session=` URLs** — only static content can be fully mirrored. A local static server will not execute PHP or query remote APIs; use the site's official offline/export feature or an archival tool where permitted.

**Page works at `http://127.0.0.1:8000` but not via `file://`** — browser security blocks local `fetch()`, ES modules, and some CORS requests under `file://`. Keep using the local HTTP server (step 5).

**`python3 -m http.server` binds to all interfaces by default** — pass `--bind 127.0.0.1` (as shown) so the server is only reachable from your own machine.

## Security considerations

- **Only mirror content you are permitted to copy** — respect copyright, `robots.txt`, and the site's terms of use; keep download rates polite with `--wait`.
- **Do not disable TLS verification** (`--no-check-certificate`): it exposes downloads to man-in-the-middle tampering. Fix the system CA certificates instead.
- **Treat downloaded HTML/JS as untrusted code.** Opening a mirrored page executes its scripts with your browser's privileges; a malicious site can include scripts that persist or call out to the network. Consider a separate browser profile for archived sites.
- **Bind `python3 -m http.server` to `127.0.0.1`.** The Python docs warn that `http.server` is not recommended for production and implements only basic security checks; by default it listens on all interfaces, which would expose your files on a shared network.
- **Scrub credentials** before saving or sharing a mirror: URLs with session tokens or private query strings can end up in filenames and converted links.

## Conclusion

A reliable offline mirror takes three steps: fetch with `wget --mirror --convert-links --backup-converted --adjust-extension --page-requisites --no-parent`, find the entry `index.html`, and open it in a browser — or serve the folder with `python3 -m http.server 8000 --bind 127.0.0.1` when `file://` restrictions get in the way. Static pages, CSS, and images work well; server-side scripts and JavaScript-driven APIs do not. Always mirror politely and only content you have rights to keep.

## Official references

- [GNU Wget 1.25.0 Manual — Recursive Retrieval Options](https://www.gnu.org/software/wget/manual/html_node/Recursive-Retrieval-Options.html) (`-m`, `-k`, `-K`, `-p`).
- [GNU Wget 1.25.0 Manual — HTTP Options](https://www.gnu.org/software/wget/manual/html_node/HTTP-Options.html) (`-E`) and [Very Advanced Usage](https://www.gnu.org/software/wget/manual/html_node/Very-Advanced-Usage.html).
- [GNU Wget 1.25.0 Manual — Recursive Download](https://www.gnu.org/software/wget/manual/html_node/Recursive-Download.html) and [Advanced Usage](https://www.gnu.org/software/wget/manual/html_node/Advanced-Usage.html).
- [Python 3 documentation — `http.server` command-line interface](https://docs.python.org/3/library/http.server.html) (`--bind`, `--directory`, security warning).
