<div align="center">

English · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

</div>

<div align="center">
  <img src="docs/readme-assets/icon.png" width="96" height="96" alt="Palotch icon: a blue TV with a white play triangle">

  <h1>Palotch</h1>

  <p><strong>Watch videos together. Playback stays in sync.</strong><br>
  Peer-to-peer, no account. The video itself is never transmitted — only play, pause, seek and speed.</p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-0071EE" alt="Version 1.0.0">
    <a href="https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp"><img src="https://img.shields.io/badge/Chrome%20Web%20Store-Install-4285F4?logo=googlechrome&logoColor=white" alt="Install from the Chrome Web Store"></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab"><img src="https://img.shields.io/badge/Edge%20Add--ons-Install-0078D7?logo=microsoftedge&logoColor=white" alt="Install from Edge Add-ons"></a>
  </p>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/banner-en-dark.png">
    <img src="docs/readme-assets/banner-en-light.png" alt="Palotch popup: create a room, host room code, and member sync status" width="800">
  </picture>
</div>

## Highlights

<table align="center">
  <tr>
    <td width="33%">🎬 <strong>Playback sync</strong><br>The host’s play, pause, seek and speed are followed by everyone.</td>
    <td width="33%">🔗 <strong>Peer-to-peer</strong><br>A direct WebRTC connection. The server only introduces peers. No video, audio or screen is ever sent.</td>
    <td width="33%">😌 <strong>Relaxed sync</strong><br>Ads, paywalls or buffering are never forced. When you’re back on the main video, you catch up automatically. You can also pause for yourself.</td>
  </tr>
  <tr>
    <td>🚶 <strong>Follow the host</strong><br>Optional: the room’s tab follows the host’s current page. It turns off if you browse away yourself. Off by default.</td>
    <td>🌐 <strong>Almost any site</strong><br>Works with standard HTML5 players, including most embedded players.</td>
    <td>🌙 <strong>Light / dark</strong><br>Follows your system appearance. The UI is available in 16 languages, following the browser language.</td>
  </tr>
</table>

## How to use

Everyone installs the extension from the [Chrome Web Store](https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp) or [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab), then clicks **Enable on all sites** in the popup once. Refresh any video page that was already open.

<div align="center">

<table align="center">
  <tr>
    <td align="center" width="33%">
      <strong>1. Create a room</strong><br>
      One person hosts and taps Create room.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-create-en-dark.png">
        <img src="docs/readme-assets/step-create-en-light.png" alt="Idle popup: create a room, or enter a code to join" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>2. Share the room code</strong><br>
      They join with the 6-character code.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-share-en-dark.png">
        <img src="docs/readme-assets/step-share-en-light.png" alt="Host popup showing the room code, with a copy button" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>3. Watch in sync</strong><br>
      Or jump to the host’s page in one click.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-sync-en-dark.png">
        <img src="docs/readme-assets/step-sync-en-light.png" alt="Member popup: in sync, with an optional Follow the host switch" width="260">
      </picture>
    </td>
  </tr>
</table>

</div>

## Free and Pro

A free room holds up to **6 people** (including the host). A Pro room holds up to **30**, and if a direct connection cannot be made, commands are relayed through the server so sync can continue. Benefits follow the host: everyone in a room created by a Pro user gets them.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/compare-rooms-en-dark.png">
    <img src="docs/readme-assets/compare-rooms-en-light.png" alt="A free room showing 3 / 6 people next to a Pro room showing 12 / 30" width="720">
  </picture>
</div>

| | Free | Pro (in testing) |
| --- | --- | --- |
| Room size (incl. host) | 6 people | 30 people |
| When a direct connection fails | Cannot sync | Relays through the server automatically and stays in sync |
| Follow the host | Yes | Yes |

> [!TIP]
> **Pro is in testing — come try it.** Email two or more pieces of feedback or suggestions to [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com) and I'll send you an activation code by hand; redeem it in Settings. The **first 30** people get **lifetime Pro**.

## Permissions

Installing the extension does not show a warning for access to all sites. Each permission is used for one job:

| Permission | Why it’s needed |
| --- | --- |
| `storage` | Saves room state and preferences locally. Nothing is uploaded. |
| `offscreen` | Keeps the peer-to-peer connection alive in the background, and only while you are in a room. |
| `scripting`, `activeTab` | Injects the sync script on pages you have authorized, and reads the current page address so members can jump to it. |
| Optional site access (`*://*/*`) | Requested only after you click **Enable on all sites**. Used to find the video player — including embedded players — and control playback. The extension does not read or collect page content. You can revoke access at any time from the popup or from the browser’s extension settings. |

## Privacy

No account, no tracking, no analytics. Room members exchange only playback commands and the host’s current page title and URL. No video, audio or screen is ever transmitted. The signaling server only introduces peers. See the [privacy policy](https://github.com/ChuaKhunngan/Palotch/blob/main/PRIVACY.md).

## Good to know

- Works with standard HTML5 video players, including most embedded players. Pop-up windows and some protected players may not be supported.
- Peer-to-peer connections can fail behind some VPNs or strict corporate or carrier networks. Free rooms do not relay traffic through servers; Pro rooms can use a temporary relay when a direct connection is unavailable.
- Everyone needs their own legitimate access to the video.
- Follow the host only moves the room’s tab, and only to authorized http(s) pages.

## Feedback

Questions or suggestions? Email [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com).
