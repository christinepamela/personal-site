# app-pwa v07

New folder so `v06/` is untouched. One file of plain JavaScript (`index.html`) with a
manifest, service worker and brand icons.

## What is new from v06

1. **TIGA brand.** Dark is the default (`#0A0A0A` background, `#151515` surface,
   `#F5F5F0` text, `#888` muted, `#4ADE80` accent, `#FB923C` warning, `#EF4444`
   danger), light palette from `docs/brand.md`; 16 px base; 20 px large mode; 44 px
   targets; 10-12 px radii; hairlines instead of shadows; no emoji.
2. **Session review tab.** Load a watch CSV and see: a verdict card with the pass
   lines, key numbers (duration, coverage, HR, SpO2, steps, cadence, floors, falls,
   reboots, heap, battery, runtime estimate, IR worn/off, piezo peak), a timeline
   (HR, steps, altitude) with flagged moments marked, and a list of flagged moments:
   data gaps, reboots, HR spikes/out-of-range, SpO2 dips, GPS fix lost/acquired,
   floor events, fall candidates.
3. **Firmware v9 support.** Parses the 29-column 1 Hz log and its `#` marker lines
   (v8 logs still load). Reads the second BLE characteristic (seq, heap, reboots,
   session, cadence) and shows packet loss live in System, Connection.
4. **Loading a walk.** WiFi export: open the address shown on the watch, download
   the CSV, then Review -> Open a saved log. Or paste the watch address into Fetch.
   USB stays for desktop Chrome / Edge (Firefox has no Web Serial).

Everything from v06 is kept: live BLE, USB serial, CSV import, the 36 checks, SOS
hold + Telegram, reports (CSV, share, email, print), themes, profile, notes, demo mode.

## Type update (21 Dec 2026)

Typography reset to the earlier (v01-v04) system stack and a 400/500/600 weight scale:
no 650/700 anywhere (on Windows Segoe UI, 650 rendered as full bold). Page titles are
1.6 rem at 600; labels, tabs, chips and list titles are medium (500); only headings,
primary buttons and at-a-glance numbers are 600. See `docs/brand.md` Type. Service
worker cache bumped to `tiga-v3-1`.

## Hosting

Needs HTTPS (service worker, Web Bluetooth, Web Serial). A copy is published at
https://christinepamela.com/tiga/v07/ from the personal-site repo (`tiga/v07/`).

## Notes

- The browser blocks an HTTPS page from fetching a plain `http://` address on the
  local network. That is why the watch address opens as a link/tab first; the CSV
  then loads through Open a saved log.
- Data contract in `tiga_schema.json` (v9 fields added; v8 fields unchanged).
