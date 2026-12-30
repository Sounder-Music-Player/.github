<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/banner-light.svg">
    <img alt="Sounder - It's Your Music." src="../assets/banner-dark.svg" width="100%">
  </picture>
</p>

<p align="center">Stream online, save tracks for offline listening, and play your local files in one Android player. Free, open source, zero ads.</p>

<p align="center">
  <a href="https://github.com/Sounder-Music-Player/Sounder/releases/latest">
    <img alt="Latest Release" src="https://img.shields.io/github/v/release/Sounder-Music-Player/Sounder?style=flat-square&color=7C3AED&label=release">
  </a>
  <a href="https://www.gnu.org/licenses/gpl-3.0">
    <img alt="License: GPLv3" src="https://img.shields.io/badge/license-GPLv3-E11D48?style=flat-square">
  </a>
  <img alt="Android API 24+" src="https://img.shields.io/badge/Android-API%2024%2B-EA580C?style=flat-square">
  <img alt="61 Languages" src="https://img.shields.io/badge/languages-61-0D9488?style=flat-square">
</p>

<p align="center">
  <a href="https://sounder-music-player.github.io/"><strong>Website</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="https://github.com/Sounder-Music-Player/Sounder/releases/latest"><strong>Download Latest APK</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="https://github.com/Sounder-Music-Player/Sounder"><strong>Source Code</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="https://github.com/Sounder-Music-Player/Sounder/discussions">Discussions</a>
  &nbsp;&bull;&nbsp;
  <a href="https://ko-fi.com/nov0caina">Support Sounder</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/ui-showcase.webp">
    <source media="(prefers-color-scheme: light)" srcset="../assets/ui-showcase-day.webp">
    <img src="../assets/ui-showcase.webp" alt="Sounder UI & System Showcase: Night & Day mobile themes and monochrome media controls" width="920">
  </picture>
</p>

<details>
  <summary><strong>Explore Adaptive Night &amp; Day UI</strong> (follows your GitHub theme)</summary>
  <br>
  <table>
    <tr>
      <th align="center">Home Feed</th>
      <th align="center">Now Playing</th>
      <th align="center">Your Library</th>
      <th align="center">Search</th>
    </tr>
    <tr>
      <td align="center">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="../assets/screens/home-feed-night.webp">
          <source media="(prefers-color-scheme: light)" srcset="../assets/screens/home-feed-day.webp">
          <img src="../assets/screens/home-feed-night.webp" width="190" alt="Sounder Home Feed">
        </picture>
      </td>
      <td align="center">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="../assets/screens/now-playing-night.webp">
          <source media="(prefers-color-scheme: light)" srcset="../assets/screens/now-playing-day.webp">
          <img src="../assets/screens/now-playing-night.webp" width="190" alt="Sounder Now Playing">
        </picture>
      </td>
      <td align="center">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="../assets/screens/library-night.webp">
          <source media="(prefers-color-scheme: light)" srcset="../assets/screens/library-day.webp">
          <img src="../assets/screens/library-night.webp" width="190" alt="Sounder Library">
        </picture>
      </td>
      <td align="center">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="../assets/screens/search-night.webp">
          <source media="(prefers-color-scheme: light)" srcset="../assets/screens/search-day.webp">
          <img src="../assets/screens/search-night.webp" width="190" alt="Sounder Search">
        </picture>
      </td>
    </tr>
  </table>
  <br>
  <table>
    <tr>
      <th align="center">System Media Player (Expanded)</th>
      <th align="center">System Media Player (Compact)</th>
    </tr>
    <tr>
      <td align="center">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="../assets/screens/mini-player-night-expanded.webp">
          <source media="(prefers-color-scheme: light)" srcset="../assets/screens/mini-player-day-expanded.webp">
          <img src="../assets/screens/mini-player-night-expanded.webp" width="380" alt="Sounder Expanded System Media Player">
        </picture>
      </td>
      <td align="center">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="../assets/screens/mini-player-night-compact.webp">
          <source media="(prefers-color-scheme: light)" srcset="../assets/screens/mini-player-day-compact.webp">
          <img src="../assets/screens/mini-player-night-compact.webp" width="380" alt="Sounder Compact System Media Player">
        </picture>
      </td>
    </tr>
  </table>
</details>

---

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>For Listeners</h3>
      <ul>
        <li><strong>Local &amp; Online, One Library</strong>: Stream online, save playlists offline, and play the music already on your phone.</li>
        <li><strong>Ambient Artwork Glow</strong>: Dynamic radial halos sampled from album covers, artist portraits, and brand emblems.</li>
        <li><strong>Frosted Glass Shell</strong>: Hardware backdrop blur across the mini-player and bottom navigation bar.</li>
        <li><strong>Adaptive Night &amp; Day</strong>: Midnight Slate (<code>#0D1117</code> + <code>#2DD4BF</code>) and Crisp Slate (<code>#F1F5F9</code> + <code>#0D9488</code>) that follow your device.</li>
        <li><strong>Live Synced Lyrics &amp; Offline Downloads</strong>: Real-time lyrics with timing nudges and background WorkManager downloads for listening without signal.</li>
        <li><strong>Free, Open, and Ad-Free</strong>: Licensed under GPLv3 with zero ads, zero paywalls, and zero tracking.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>For Developers</h3>
      <ul>
        <li><strong>Kotlin &amp; Material 3 Architecture</strong>: Hilt DI, Coroutines/Flow, Room persistence, and adaptive Material 3 components.</li>
        <li><strong>Patched Media3 ExoPlayer</strong>: Native NDK audio pipeline with gapless playback, ReplayGain, and speed/pitch control.</li>
        <li><strong>Resilient Background Sync</strong>: WorkManager-driven offline downloads and automatic release checks.</li>
        <li><strong>61-Language Localization</strong>: 61 language bundles verified by automated parity tests.</li>
        <li><strong>GPLv3 Lineage</strong>: Independent fork extending <a href="https://github.com/OxygenCobalt/Auxio">Auxio</a> (v4.1.5) with full upstream attribution.</li>
        <li><strong>Open Collaboration</strong>: Clear <a href="https://github.com/Sounder-Music-Player/.github/blob/main/CONTRIBUTING.md">contributing guide</a>, Issue Forms, and GitHub Discussions.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Support Sounder

Sounder is built and maintained independently, free and open source. If it has earned a spot on your phone, a small tip helps keep new releases coming:

<p>
  <a href="https://ko-fi.com/nov0caina">
    <img alt="Support on Ko-fi" src="https://img.shields.io/badge/Support_on-Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white">
  </a>
  &nbsp;
  <a href="https://www.paypal.com/paypalme/nov0caina">
    <img alt="Donate with PayPal" src="https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white">
  </a>
</p>

## Community, Contact & License

- **Discussions & Ideas**: [Sounder Discussions](https://github.com/Sounder-Music-Player/Sounder/discussions)
- **Bug Reports**: [Open an Issue](https://github.com/Sounder-Music-Player/Sounder/issues/new/choose)
- **Security**: [Private Advisory](https://github.com/Sounder-Music-Player/Sounder/security/advisories/new) (fallback: `soundermusicplayer@gmail.com`)
- **General Contact**: `soundermusicplayer@gmail.com`

Licensed under the **GNU General Public License v3.0 (GPLv3)**.  
Originally forked from [Auxio](https://github.com/OxygenCobalt/Auxio) (Copyright &copy; 2021-2024 Alexander Capehart / OxygenCobalt). Sounder enhancements Copyright &copy; 2026 Sounder Project (`nov0caina`).
