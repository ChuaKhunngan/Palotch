<div align="center">

[English](README.en.md) · 简体中文 · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

</div>

<div align="center">
  <img src="docs/readme-assets/icon.png" width="96" height="96" alt="Palotch 图标：蓝色小电视和白色播放三角">

  <h1>Palotch</h1>

  <p><strong>和朋友一起看视频，进度自动同步。</strong><br>
  点对点直连，无需注册。不传画面，只同步播放、暂停、进度和倍速。</p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-0071EE" alt="版本 1.0.0">
    <a href="https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp"><img src="https://img.shields.io/badge/Chrome%20网上应用店-安装-4285F4?logo=googlechrome&logoColor=white" alt="在 Chrome 网上应用店安装"></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab"><img src="https://img.shields.io/badge/Edge%20加载项-安装-0078D7?logo=microsoftedge&logoColor=white" alt="在 Edge 加载项安装"></a>
  </p>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/banner-dark.png">
    <img src="docs/readme-assets/banner-light.png" alt="Palotch 弹窗：创建房间、房主房间码、成员同步状态" width="800">
  </picture>
</div>

## 亮点

<table align="center">
  <tr>
    <td width="33%">🎬 <strong>同步播放</strong><br>房主播放、暂停、拖动、调倍速，所有人一起跟上。</td>
    <td width="33%">🔗 <strong>点对点直连</strong><br>WebRTC 直连，服务器只负责牵线。不传画面、声音或屏幕。</td>
    <td width="33%">😌 <strong>宽松同步</strong><br>遇到广告、会员弹窗或缓冲，不会强迫你。回到正片会自动跟上，也可以自己暂停。</td>
  </tr>
  <tr>
    <td>🚶 <strong>完全跟随</strong><br>可勾选：房主换页时自动跟过去；你自己走开就会关掉。默认关闭。</td>
    <td>🌐 <strong>几乎任何网站</strong><br>支持标准 HTML5 播放器，包括大多数嵌入式播放器。</td>
    <td>🌙 <strong>浅色 / 深色</strong><br>外观跟随系统。界面支持 16 种语言，跟随浏览器语言。</td>
  </tr>
</table>

## 怎么用

每个人先从 [Chrome 网上应用店](https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp) 或 [Edge 加载项](https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab) 装好扩展，在弹窗里点一次「在所有网站启用」（只需一次）。已经打开的视频页刷新一下再用。

<div align="center">

<table align="center">
  <tr>
    <td align="center" width="33%">
      <strong>1. 创建房间</strong><br>
      一人当房主，点「创建房间」。
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-create-zh-dark.png">
        <img src="docs/readme-assets/step-create-zh-light.png" alt="未进房时的弹窗：创建房间，或输入房间码加入" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>2. 把房间码发给朋友</strong><br>
      朋友输入 6 位码即可加入。
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-share-zh-dark.png">
        <img src="docs/readme-assets/step-share-zh-light.png" alt="房主弹窗显示房间码，可一键复制" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>3. 一起看，自动同步</strong><br>
      也可一键跳到房主的页面。
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-sync-zh-dark.png">
        <img src="docs/readme-assets/step-sync-zh-light.png" alt="成员弹窗：已同步，可勾选完全跟随房主" width="260">
      </picture>
    </td>
  </tr>
</table>

</div>

## 免费和 Pro

免费房间最多 **6 人**（含房主）。Pro 房间最多 **30 人**；直连失败时，会自动经服务器中继，保持同步。Pro 权益跟着房主走：房主是 Pro，房间里所有人都能享受。

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/compare-rooms-zh-dark.png">
    <img src="docs/readme-assets/compare-rooms-zh-light.png" alt="左侧免费房间 3 / 6 人，右侧 Pro 房间 12 / 30 人" width="720">
  </picture>
</div>

| | 免费 | Pro（测试中） |
| --- | --- | --- |
| 房间人数（含房主） | 6 人 | 30 人 |
| 直连失败时 | 无法同步 | 自动经服务器中继，保持同步 |
| 完全跟随 | 有 | 有 |

> [!TIP]
> **Pro 正在测试，欢迎来体验。** 把两条以上使用反馈或建议发到 [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com)，我会手动把激活码发给你，在设置页激活即可。**前 30 位** 可获得 **永久 Pro**。

## 权限

装扩展时不会弹出全站访问警告。下面这些权限各自只做一件事：

| 权限 | 用途 |
| --- | --- |
| `storage` | 在本地保存房间状态和偏好设置，不上传。 |
| `offscreen` | 在后台维持点对点连接，只在房间内时创建。 |
| `scripting`、`activeTab` | 在你授权的网页里注入同步脚本，并读取当前页面地址以便跳转。 |
| 可选的网站访问（`*://*/*`） | 需要你点一次「在所有网站启用」才会申请。用来在视频网站及其嵌入的播放器中找到视频并控制播放。不读取、不收集网页内容。可随时在弹窗或浏览器扩展设置里撤销。 |

## 隐私

无需注册，不追踪，不做统计。房间成员之间只传播放指令，以及房主当前页的标题和网址；不传任何画面、声音或屏幕。信令服务器只负责牵线。详见 [隐私政策](https://github.com/ChuaKhunngan/Palotch/blob/main/PRIVACY.md)。

## 须知

- 支持标准 HTML5 播放器，包括大多数嵌入式播放器；弹出式窗口和部分受保护的播放器可能无法同步。
- 使用部分 VPN、公司内网或运营商大内网时，点对点可能连不上。免费房间不经服务器中转；Pro 房间在无法直连时可以使用临时中继。
- 每个人需自行拥有观看该视频的合法权限。
- 「完全跟随」只移动房间所在的那个标签，并且只跳到已授权的 http(s) 页面。

## 反馈

遇到问题或有建议，欢迎发邮件到 [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com)。
