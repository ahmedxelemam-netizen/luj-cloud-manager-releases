<div align="center">

<img src="assets/favicon.png" alt="LUJ Cloud Manager" width="80" height="80" />

# LUJ Cloud Manager

A calm, fast Windows (x64) download manager for videos, audio, full-resolution images, and direct files — with a built-in Chrome, Edge & Brave extension and native English / Arabic (LTR & RTL) support.

<br />

<a href="https://github.com/ahmedxelemam-netizen/luj-cloud-manager-releases/releases/latest">
  <img src="https://img.shields.io/badge/Download_for_Windows-x64_Installer-487ad4?style=for-the-badge&logo=windows&logoColor=white" alt="Download LUJ Cloud Manager for Windows x64" height="44" />
</a>
&nbsp;
<a href="https://github.com/ahmedxelemam-netizen/luj-cloud-manager-releases/releases/latest">
  <img src="https://img.shields.io/github/v/release/ahmedxelemam-netizen/luj-cloud-manager-releases?label=Latest%20Version&style=for-the-badge&color=429c6b" alt="Latest Version" height="44" />
</a>

<br />

<sub><b>Quick tip:</b> On the Release page, download only the <code>LUJ.Cloud.Manager_…_x64-setup.exe</code> file under <b>Assets</b> — ignore <code>latest.json</code> and <code>Source code</code>.</sub>

<br /><br />

<img src="assets/overview-en.png" alt="LUJ Cloud Manager — Main Queue & Cartoon Cloud" width="800" />

</div>

---

## Core Capabilities

- **Videos & Audio (`yt-dlp` + `ffmpeg`):** Instant link detection on paste (single or multi-link batches), automatic highest quality with live file-size preview, `MP4` / `MKV` video, `M4A` / `MP3` / `OPUS` audio, subtitle tracks, duplicate detection, and automatic resume.
- **Full-Resolution Images:** Resolves highest-resolution originals (local offline `Image Max URL`, Google Images, Reddit, etc.), preserves native format and dimensions, and captures login-gated or `blob:` images via the browser.
- **Accelerated Direct Downloads:** Up to 8 parallel `HTTP Range` connections (`≥ 4 MB`) with `ETag` / `Last-Modified` verification, clear resume support indicators, and automatic file categorization.
- **Built-in Browser Extension (Chrome / Edge / Brave):** Rigid floating cloud over videos and images across sites, `HLS` / `DASH` / `MP4` stream detection (including `iframe`), silent background queueing with live counter sync, automatic browser download capture, and automatic extension self-updates.
- **Smart Organization & History:** Live disk-space Save Folders panel, global and per-file speed limits, configurable concurrency (default `4`, up to unlimited), 10,000-item searchable history with drag-out file tracking, proxy / `cookies.txt` support, and cryptographically signed automatic updates with crash-safe rollback.

---

## Design & Interface Highlights

- **Dark, Calm & Clutter-Free:** Deep `#16181d` canvas with thin hairlines, generous breathing room, no ads, no nested boxes, and zero browser clutter.
- **One Unified Cartoon Cloud:** A single expressive cloud tracks the combined byte-weighted progress of all active downloads along its outline, glows green when online, marks failed segments in coral, and pauses or resumes everything with one click.
- **The Living Line:** Thin gliding controls replace bulky menus for choosing video/audio quality, filtering the list, tuning speed limits, and adjusting simultaneous downloads.
- **21 Custom File Shapes & Smooth 8-Item Strip:** Every file stands as the clean outline of its own type (`MP4`, `M4A`, `JPG`, `ZIP`, etc.) with edge progress, hover previews, and a proportional 8-item horizontal strip sliding smoothly in front of the cloud.
- **Native Arabic (RTL) & English (LTR):** Typeset in **IBM Plex Sans Arabic** with full mirrored layouts, matching dark no-Admin installer, and automatic language sync with the browser extension.

<br />

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/video-en.png" alt="Quality selector on the Living Line" />
      <br /><sub><b>Quality & Living Line</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/folders-en.png" alt="Save folders and live disk space" />
      <br /><sub><b>Save Folders & Live Disk Space</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/all-en.png" alt="All Downloads timeline" />
      <br /><sub><b>All Downloads Timeline</b></sub>
    </td>
  </tr>
</table>

---

## Installation

1. Open the **[Latest Release](https://github.com/ahmedxelemam-netizen/luj-cloud-manager-releases/releases/latest)** and download **`LUJ.Cloud.Manager_…_x64-setup.exe`** (Windows 10 / 11 64-bit, no Admin privileges required).
2. Run the setup. *(If Windows SmartScreen warns on a new independent build, click **More info → Run anyway**).*
3. Inside LUJ, open **Settings → Add to Browser** to connect Chrome, Edge, or Brave in three quick steps.

---

<div align="center">
<sub>Includes standalone tools: <a href="https://ffmpeg.org">FFmpeg</a> (GNU GPL v3), <a href="https://github.com/yt-dlp/yt-dlp">yt-dlp</a> (Unlicense), <a href="https://deno.com">Deno</a> (MIT), and <a href="https://github.com/qsniyg/maxurl">Image Max URL</a> (Apache-2.0).</sub>
</div>
