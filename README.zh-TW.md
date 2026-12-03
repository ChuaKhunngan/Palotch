<div align="center">

[English](README.md) · [简体中文](README.zh-CN.md) · 繁體中文 · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

</div>

<div align="center">
  <img src="docs/readme-assets/icon.png" width="96" height="96" alt="Palotch 圖示：藍色小電視和白色播放三角">

  <h1>Palotch</h1>

  <p><strong>和朋友一起看影片，進度自動同步。</strong><br>
  點對點直連，無需註冊。不傳畫面，只同步播放、暫停、進度和倍速。</p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-0071EE" alt="版本 1.0.0">
    <a href="https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp"><img src="https://img.shields.io/badge/Chrome%20線上應用程式商店-安裝-4285F4?logo=googlechrome&logoColor=white" alt="在 Chrome 線上應用程式商店安裝"></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab"><img src="https://img.shields.io/badge/Edge%20附加元件-安裝-0078D7?logo=microsoftedge&logoColor=white" alt="在 Edge 附加元件安裝"></a>
  </p>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/banner-dark.png">
    <img src="docs/readme-assets/banner-light.png" alt="Palotch 彈窗：建立房間、房主房間碼、成員同步狀態" width="800">
  </picture>
</div>

## 亮點

<table align="center">
  <tr>
    <td width="33%">🎬 <strong>同步播放</strong><br>房主播放、暫停、拖動、調倍速，所有人一起跟上。</td>
    <td width="33%">🔗 <strong>點對點直連</strong><br>WebRTC 直連，伺服器只負責牽線。不傳畫面、聲音或螢幕。</td>
    <td width="33%">😌 <strong>寬鬆同步</strong><br>遇到廣告、會員彈窗或緩衝，不會強迫你。回到正片會自動跟上，也可以自己暫停。</td>
  </tr>
  <tr>
    <td>🚶 <strong>完全跟隨</strong><br>可勾選：房主換頁時自動跟過去；你自己走開就會關掉。預設關閉。</td>
    <td>🌐 <strong>幾乎任何網站</strong><br>支援標準 HTML5 播放器，包括大多數嵌入式播放器。</td>
    <td>🌙 <strong>淺色 / 深色</strong><br>外觀跟隨系統。介面支援 16 種語言，跟隨瀏覽器語言。</td>
  </tr>
</table>

## 怎麼用

每個人先從 [Chrome 線上應用程式商店](https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp) 或 [Edge 附加元件](https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab) 裝好擴充功能，在彈窗裡點一次「在所有網站啟用」（只需一次）。已經開啟的影片頁重新整理一下再用。

<div align="center">

<table align="center">
  <tr>
    <td align="center" width="33%">
      <strong>1. 建立房間</strong><br>
      一人當房主，點「建立房間」。
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-create-zh-dark.png">
        <img src="docs/readme-assets/step-create-zh-light.png" alt="未進房時的彈窗：建立房間，或輸入房間碼加入" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>2. 把房間碼發給朋友</strong><br>
      朋友輸入 6 位碼即可加入。
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-share-zh-dark.png">
        <img src="docs/readme-assets/step-share-zh-light.png" alt="房主彈窗顯示房間碼，可一鍵複製" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>3. 一起看，自動同步</strong><br>
      也可一鍵跳到房主的頁面。
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-sync-zh-dark.png">
        <img src="docs/readme-assets/step-sync-zh-light.png" alt="成員彈窗：已同步，可勾選完全跟隨房主" width="260">
      </picture>
    </td>
  </tr>
</table>

</div>

## 免費和 Pro

免費房間最多 **6 人**（含房主）。Pro 房間最多 **30 人**；直連失敗時，會自動經伺服器中繼，保持同步。Pro 權益跟著房主走：房主是 Pro，房間裡所有人都能享受。

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/compare-rooms-zh-dark.png">
    <img src="docs/readme-assets/compare-rooms-zh-light.png" alt="左側免費房間 3 / 6 人，右側 Pro 房間 12 / 30 人" width="720">
  </picture>
</div>

| | 免費 | Pro（測試中） |
| --- | --- | --- |
| 房間人數（含房主） | 6 人 | 30 人 |
| 直連失敗時 | 無法同步 | 自動經伺服器中繼，保持同步 |
| 完全跟隨 | 有 | 有 |

> [!TIP]
> **Pro 正在測試，歡迎來體驗。** 把兩條以上使用回饋或建議寄到 [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com)，我會手動把啟用碼發給你，在設定頁啟用即可。**前 30 位** 可獲得 **永久 Pro**。

## 權限

安裝擴充功能時不會彈出全站存取警告。下面這些權限各自只做一件事：

| 權限 | 用途 |
| --- | --- |
| `storage` | 在本地儲存房間狀態和偏好設定，不上傳。 |
| `offscreen` | 在背景維持點對點連線，只在房間內時建立。 |
| `scripting`、`activeTab` | 在你授權的網頁裡注入同步指令碼，並讀取目前頁面地址以便跳轉。 |
| 可選的網站存取（`*://*/*`） | 需要你點一次「在所有網站啟用」才會申請。用來在影片網站及其嵌入的播放器中找到影片並控制播放。不讀取、不收集網頁內容。可隨時在彈窗或瀏覽器擴充功能設定裡撤銷。 |

## 隱私

無需註冊，不追蹤，不做統計。房間成員之間只傳播放指令，以及房主目前頁的標題和網址；不傳任何畫面、聲音或螢幕。信令伺服器只負責牽線。詳見 [隱私政策](https://github.com/ChuaKhunngan/Palotch/blob/main/PRIVACY.md)。

## 須知

- 支援標準 HTML5 播放器，包括大多數嵌入式播放器；彈出式視窗和部分受保護的播放器可能無法同步。
- 使用部分 VPN、公司內網或電信商大內網時，點對點可能連不上。免費房間不經伺服器中轉；Pro 房間在無法直連時可以使用臨時中繼。
- 每個人需自行擁有觀看該影片的合法權限。
- 「完全跟隨」只移動房間所在的那個分頁，並且只跳到已授權的 http(s) 頁面。

## 回饋

遇到問題或有建議，歡迎寄信到 [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com)。
