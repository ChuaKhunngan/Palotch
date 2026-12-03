<div align="center">

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · 日本語 · [한국어](README.ko.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

</div>

<div align="center">
  <img src="docs/readme-assets/icon.png" width="96" height="96" alt="Palotch のアイコン：青い小さなテレビと白い再生三角">

  <h1>Palotch</h1>

  <p><strong>友達と一緒に動画を見る。再生は自動で同期されます。</strong><br>
  ピアツーピア、登録不要。映像そのものは送信せず、再生・一時停止・シーク・速度だけを同期します。</p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-0071EE" alt="バージョン 1.0.0">
    <a href="https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp"><img src="https://img.shields.io/badge/Chrome%20ウェブストア-インストール-4285F4?logo=googlechrome&logoColor=white" alt="Chrome ウェブストアからインストール"></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab"><img src="https://img.shields.io/badge/Edge%20アドオン-インストール-0078D7?logo=microsoftedge&logoColor=white" alt="Edge アドオンからインストール"></a>
  </p>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/banner-en-dark.png">
    <img src="docs/readme-assets/banner-en-light.png" alt="Palotch のポップアップ：部屋の作成、ホストの部屋コード、メンバーの同期状態" width="800">
  </picture>
</div>

## ハイライト

<table align="center">
  <tr>
    <td width="33%">🎬 <strong>再生の同期</strong><br>ホストの再生、一時停止、シーク、速度に全員が従います。</td>
    <td width="33%">🔗 <strong>ピアツーピア</strong><br>WebRTC で直接接続します。サーバーは紹介だけを行います。映像・音声・画面は送りません。</td>
    <td width="33%">😌 <strong>ゆるやかな同期</strong><br>広告、会員制限、バッファがあっても強制しません。本編に戻れば自動で追いつきます。自分だけ一時停止することもできます。</td>
  </tr>
  <tr>
    <td>🚶 <strong>ホストに追随</strong><br>任意：ホストがページを移すと、このタブも同じページを開きます。自分で別ページに行くとオフになります。デフォルトはオフです。</td>
    <td>🌐 <strong>ほぼどのサイトでも</strong><br>標準の HTML5 プレーヤーと、ほとんどの埋め込みプレーヤーに対応します。</td>
    <td>🌙 <strong>ライト / ダーク</strong><br>外観はシステムに従います。UI は 16 言語に対応し、ブラウザの言語に従います。</td>
  </tr>
</table>

## 使い方

全員が [Chrome ウェブストア](https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp) または [Edge アドオン](https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab) から拡張機能を入れ、ポップアップで「すべてのサイトで有効にする」を一度だけ押します。すでに開いている動画ページは再読み込みしてから使ってください。

<div align="center">

<table align="center">
  <tr>
    <td align="center" width="33%">
      <strong>1. 部屋を作成</strong><br>
      一人がホストになり、「部屋を作成」を押します。
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-create-en-dark.png">
        <img src="docs/readme-assets/step-create-en-light.png" alt="未参加時のポップアップ：部屋を作成するか、コードを入力して参加" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>2. 部屋コードを友達に送る</strong><br>
      6 文字のコードを入力すると参加できます。
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-share-en-dark.png">
        <img src="docs/readme-assets/step-share-en-light.png" alt="ホストのポップアップに部屋コードとコピーボタン" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>3. 一緒に見て、自動で同期</strong><br>
      ワンクリックでホストのページへ移動することもできます。
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-sync-en-dark.png">
        <img src="docs/readme-assets/step-sync-en-light.png" alt="メンバーのポップアップ：同期中。「ホストに追随」をオンにできます" width="260">
      </picture>
    </td>
  </tr>
</table>

</div>

## 無料と Pro

無料の部屋は最大 **6 人**（ホストを含む）。Pro の部屋は最大 **30 人**で、直接接続に失敗すると自動でサーバーリレーを使い、同期を続けます。特典はホストに従います。Pro ユーザーが作った部屋では、全員が利用できます。

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/compare-rooms-en-dark.png">
    <img src="docs/readme-assets/compare-rooms-en-light.png" alt="左が無料の部屋 3 / 6 人、右が Pro の部屋 12 / 30 人" width="720">
  </picture>
</div>

| | 無料 | Pro（テスト中） |
| --- | --- | --- |
| 部屋の人数（ホスト含む） | 6 人 | 30 人 |
| 直接接続に失敗したとき | 同期不可 | 自動でサーバー中継し、同期を維持 |
| ホストに追随 | あり | あり |

> [!TIP]
> **Pro はテスト中です。ぜひお試しください。** フィードバックや提案を 2 件以上 [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com) に送ると、アクティベーションコードを手動でお送りします。設定で有効化してください。**先着 30 名** は **永久 Pro** です。

## 権限

拡張機能のインストール時に、全サイトへのアクセス警告は表示されません。各権限は次の用途だけに使います：

| 権限 | 用途 |
| --- | --- |
| `storage` | 部屋の状態と設定を端末に保存します。アップロードはしません。 |
| `offscreen` | バックグラウンドでピアツーピア接続を維持します。部屋にいるときだけ作成されます。 |
| `scripting`、`activeTab` | 許可したページに同期スクリプトを注入し、メンバーが移動できるよう現在のページのアドレスを読み取ります。 |
| 任意のサイトアクセス（`*://*/*`） | 「すべてのサイトで有効にする」を一度押したあとでのみ要求します。動画サイトや埋め込みプレーヤーを見つけて再生を制御するために使います。ページの内容は読み取らず、収集しません。ポップアップまたはブラウザの拡張機能の設定からいつでも取り消せます。 |

## プライバシー

アカウント不要、追跡なし、分析なし。部屋のメンバーがやり取りするのは再生操作と、ホストの現在のページのタイトルと URL だけです。映像・音声・画面は送りません。シグナリングサーバーは紹介だけを行います。詳しくは [プライバシーポリシー](https://github.com/ChuaKhunngan/Palotch/blob/main/PRIVACY.md) をご覧ください。

## 注意

- 標準の HTML5 プレーヤーと、ほとんどの埋め込みプレーヤーに対応します。ポップアップや一部の保護されたプレーヤーは非対応のことがあります。
- 一部の VPN や厳しい社内／通信回線ではピアツーピアが失敗することがあります。無料の部屋はサーバーを中継しません。Pro の部屋は、直接接続できないときに一時的なリレーを使えます。
- 各自が合法的にその動画を視聴できる必要があります。
- 「ホストに追随」が動かすのは部屋のあるタブだけで、許可済みの http(s) ページにのみ移動します。

## フィードバック

不具合やご提案は [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com) までメールください。
