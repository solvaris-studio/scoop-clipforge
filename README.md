# scoop-clipforge

A [Scoop](https://scoop.sh) bucket for [ClipForge](https://github.com/solvaris-studio/clipforge-app), a local video studio for Windows.

## Install

```powershell
scoop bucket add clipforge https://github.com/solvaris-studio/scoop-clipforge
scoop install clipforge
```

Then start **ClipForge** from the Start menu; it opens in your browser.

## Update and uninstall

```powershell
scoop update clipforge
scoop uninstall clipforge
```

Your settings and videos (`data` and `workspace`) live in Scoop's persist folder (`~\scoop\persist\clipforge`), so they survive updates. `scoop uninstall clipforge --purge` removes them too.

New versions come from the [ClipForge releases](https://github.com/solvaris-studio/clipforge-app/releases): a scheduled workflow opens a pull request with the version and its SHA-256, checked against the downloaded zip and `SHA256SUMS.txt`.

This bucket and the ClipForge app were built with the help of AI and reviewed by the developer.

<!-- solvaris-links:start -->

---

<p align="center">
  <b>Made by Solvaris</b><br>
  <a href="https://solvaris-website.pages.dev/projects/clipforge/">Project page</a> · <a href="https://solvaris-website.pages.dev/">More apps, games and extensions</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/@solvaris-studio"><img src="https://img.shields.io/badge/YouTube-FF0000?logo=youtube&amp;logoColor=white" alt="YouTube"></a>
  <a href="https://www.instagram.com/sol.varis/"><img src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&amp;logoColor=white" alt="Instagram"></a>
  <a href="https://www.tiktok.com/@solvaris1"><img src="https://img.shields.io/badge/TikTok-000000?logo=tiktok&amp;logoColor=white" alt="TikTok"></a>
</p>

<p align="center">
  This project is free. If it helps you, you can support its development:
</p>

<p align="center">
  <a href="https://ko-fi.com/solvaris1"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://buymeacoffee.com/solvaris"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&amp;logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://www.patreon.com/c/Solvaris"><img src="https://img.shields.io/badge/Patreon-FF424D?logo=patreon&amp;logoColor=white" alt="Patreon"></a>
</p>

<!-- solvaris-links:end -->
