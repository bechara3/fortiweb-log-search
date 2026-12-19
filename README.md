# FortiWeb Log Search

A fast, single-file log viewer for **FortiWeb** traffic and attack logs. Open it in any browser, drop your log files in, and search them like a SIEM.

**Your logs never leave your machine.** There is no server and no upload. The page also carries a Content-Security-Policy that blocks *all* network requests, so you can verify this yourself.

![FortiWeb Log Search screenshot](screenshot.png)

## Try it

- **Online:** open the GitHub Pages link for this repo and click **Try it with demo data**.
- **Offline:** download `index.html` and open it in Chrome, Edge, Firefox or Safari. No install needed.

## Features

- Load logs by drag-and-drop, file picker (multiple files) or paste
- SIEM-style search: field filters, numeric comparisons, wildcards, regex, negation
- URL-encoded values are also matched decoded (`%2e%2e` finds `..`)
- Click any value in the sidebar or detail view to filter on it, Shift-click to exclude it
- Top values per field, requests-over-time histogram, time range filter
- Sort by any column, choose visible columns
- Export the filtered results as CSV or as raw log lines

## Search syntax

| What | Example |
|---|---|
| Words (ANDed, match anywhere) | `login admin` |
| Phrase | `"wp-login.php"` |
| Regex on the whole line | `/\.(php\|env)/i` |
| Field contains | `http_method:post` |
| Field equals / not equals | `src=203.0.113.25`  `http_retcode!=200` |
| Numbers | `http_retcode>=400`  `http_response_bytes>1000000` |
| Wildcards | `http_url:/api/*login*` |
| Regex on a field | `http_agent:/python\|curl/` |
| Exclude | `-http_url:.js`  `-srccountry:France` |

Shortcuts: `ip:` (src, dst or original_src), `url:`, `code:`, `method:`, `host:`, `ua:`, `country:`, `referer:`. Press `/` to jump to the search box.

## Queries worth running during a web incident

```
http_retcode>=400 src=<ip>            what is this IP probing?
method:post url:*login*               login floods and credential stuffing
ua:/python|curl|okhttp|go-http/       scripted clients
http_response_bytes>1000000           unusually large responses
code=200 url:*admin*                  admin pages that answered
```

## Log format

The tool reads FortiWeb `key=value` log lines, as exported from the GUI or received over syslog:

```
date=2026-12-01 time=08:00:01 type=traffic src=203.0.113.25 srccountry="Netherlands" http_method=get http_url="/.env" http_retcode=404 ...
```

The syslog header glued to the first field (`v015xxxxdate=...`) and `cat -n` style line numbers are handled. Any other `key=value` log will load too; the default columns are tuned for FortiWeb.

## Sample data

Click **Try it with demo data** to load about 3,000 **fully synthetic** log lines: documentation IP ranges (RFC 5737), `example.com` hosts, and a made-up day with normal browsing, a path scanner, a credential-stuffing run and a large export. The same data is also in [`fortiweb-sample.log`](fortiweb-sample.log) if you want to test **Open log file** or another tool.

## Privacy

- Everything runs in the browser tab. Nothing is sent anywhere, and the CSP (`default-src 'none'`) blocks any network request.
- No cookies, no local storage, no analytics, no external fonts or scripts.
- Large files are held in memory; a few hundred MB of logs works fine on a normal laptop.

## Disclaimer

Not affiliated with or endorsed by Fortinet. FortiWeb is a trademark of Fortinet, Inc. Provided as is, under the MIT License.
