<div align="center">

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · Deutsch · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

</div>

<div align="center">
  <img src="docs/readme-assets/icon.png" width="96" height="96" alt="Palotch-Symbol: ein blauer kleiner Fernseher mit weißem Play-Dreieck">

  <h1>Palotch</h1>

  <p><strong>Gemeinsam Videos schauen. Die Wiedergabe bleibt synchron.</strong><br>
  Peer-to-Peer, ohne Konto. Das Video selbst wird nie übertragen — nur Play, Pause, Sprung und Tempo.</p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-0071EE" alt="Version 1.0.0">
    <a href="https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp"><img src="https://img.shields.io/badge/Chrome%20Web%20Store-Installieren-4285F4?logo=googlechrome&logoColor=white" alt="Im Chrome Web Store installieren"></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab"><img src="https://img.shields.io/badge/Edge--Add--Ons-Installieren-0078D7?logo=microsoftedge&logoColor=white" alt="Bei den Edge-Add-Ons installieren"></a>
  </p>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/banner-en-dark.png">
    <img src="docs/readme-assets/banner-en-light.png" alt="Palotch-Popup: Raum erstellen, Host-Raumcode und Sync-Status der Mitglieder" width="800">
  </picture>
</div>

## Highlights

<table align="center">
  <tr>
    <td width="33%">🎬 <strong>Wiedergabe synchron</strong><br>Play, Pause, Sprung und Tempo des Hosts werden von allen gefolgt.</td>
    <td width="33%">🔗 <strong>Peer-to-Peer</strong><br>Direkte WebRTC-Verbindung. Der Server stellt die Peers nur vor. Video, Audio oder Bildschirm werden nie gesendet.</td>
    <td width="33%">😌 <strong>Lockere Synchronisierung</strong><br>Werbung, Bezahlschranken oder Pufferung werden nie erzwungen. Zurück beim Hauptvideo holst du den Host automatisch auf. Du kannst auch für dich pausieren.</td>
  </tr>
  <tr>
    <td>🚶 <strong>Dem Host folgen</strong><br>Optional: Dieser Tab öffnet dieselbe Seite, wenn der Host wechselt. Schaltet sich aus, wenn du selbst weitergehst. Standardmäßig aus.</td>
    <td>🌐 <strong>Fast jede Website</strong><br>Funktioniert mit standardmäßigen HTML5-Playern, einschließlich der meisten eingebetteten Player.</td>
    <td>🌙 <strong>Hell / dunkel</strong><br>Folgt dem Systemerscheinungsbild. Die Oberfläche gibt es in 16 Sprachen, passend zur Browsersprache.</td>
  </tr>
</table>

## So geht’s

Alle installieren die Erweiterung im [Chrome Web Store](https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp) oder bei den [Edge-Add-Ons](https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab) und klicken einmal im Popup auf **Auf allen Websites aktivieren**. Aktualisiere bereits geöffnete Videoseiten, bevor du sie nutzt.

<div align="center">

<table align="center">
  <tr>
    <td align="center" width="33%">
      <strong>1. Raum erstellen</strong><br>
      Eine Person ist Host und tippt auf Raum erstellen.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-create-en-dark.png">
        <img src="docs/readme-assets/step-create-en-light.png" alt="Popup ohne Raum: Raum erstellen oder mit einem Code beitreten" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>2. Raumcode an Freunde schicken</strong><br>
      Sie treten mit dem 6-stelligen Code bei.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-share-en-dark.png">
        <img src="docs/readme-assets/step-share-en-light.png" alt="Host-Popup mit Raumcode und Kopieren-Schaltfläche" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>3. Gemeinsam schauen, automatisch synchron</strong><br>
      Oder mit einem Klick zur Seite des Hosts springen.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-sync-en-dark.png">
        <img src="docs/readme-assets/step-sync-en-light.png" alt="Mitglieder-Popup: synchron, mit der Option Dem Host folgen" width="260">
      </picture>
    </td>
  </tr>
</table>

</div>

## Gratis und Pro

Ein Gratisraum fasst bis zu **6 Personen** (inkl. Host). Ein Pro-Raum fasst bis zu **30**; schlägt die Direktverbindung fehl, werden Befehle über den Server weitergeleitet, damit ihr synchron bleibt. Vorteile folgen dem Host: alle in einem Raum eines Pro-Nutzers erhalten sie.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/compare-rooms-en-dark.png">
    <img src="docs/readme-assets/compare-rooms-en-light.png" alt="Links ein Gratisraum 3 / 6 Personen, rechts ein Pro-Raum 12 / 30" width="720">
  </picture>
</div>

| | Gratis | Pro (im Test) |
| --- | --- | --- |
| Raumgröße (inkl. Host) | 6 Personen | 30 Personen |
| Wenn Direktverbindung scheitert | Kein Sync | Auto-Relay, bleibt synchron |
| Dem Host folgen | Ja | Ja |

> [!TIP]
> **Pro ist im Test — probier es aus.** Schicke zwei oder mehr Rückmeldungen oder Vorschläge an [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com), dann sende ich dir einen Aktivierungscode von Hand; löse ihn in den Einstellungen ein. Die **ersten 30** bekommen **Pro auf Lebenszeit**.

## Berechtigungen

Bei der Installation erscheint keine Warnung für den Zugriff auf alle Websites. Jede Berechtigung dient nur einem Zweck:

| Berechtigung | Wozu sie nötig ist |
| --- | --- |
| `storage` | Speichert Raumzustand und Einstellungen lokal. Es wird nichts hochgeladen. |
| `offscreen` | Hält die Peer-to-Peer-Verbindung im Hintergrund am Leben, und nur solange du in einem Raum bist. |
| `scripting`, `activeTab` | Injiziert das Sync-Skript auf Seiten, die du autorisiert hast, und liest die aktuelle Seitenadresse, damit Mitglieder dorthin springen können. |
| Optionaler Website-Zugriff (`*://*/*`) | Wird erst angefordert, nachdem du **Auf allen Websites aktivieren** angeklickt hast. Dient dazu, den Videoplayer — einschließlich eingebetteter Player — zu finden und die Wiedergabe zu steuern. Die Erweiterung liest oder sammelt keine Seiteninhalte. Du kannst den Zugriff jederzeit im Popup oder in den Erweiterungseinstellungen des Browsers widerrufen. |

## Datenschutz

Kein Konto, kein Tracking, keine Analysen. Raummitglieder tauschen nur Wiedergabebefehle sowie Titel und URL der aktuellen Seite des Hosts aus. Video, Audio oder Bildschirm werden nie übertragen. Der Signalisierungsserver stellt die Peers nur vor. Siehe die [Datenschutzerklärung](https://github.com/ChuaKhunngan/Palotch/blob/main/PRIVACY.md).

## Gut zu wissen

- Funktioniert mit standardmäßigen HTML5-Videoplayern, einschließlich der meisten eingebetteten Player. Pop-up-Fenster und einige geschützte Player werden möglicherweise nicht unterstützt.
- Peer-to-Peer kann hinter manchen VPNs oder strengen Firmen- oder Anbieternetzen scheitern. Gratisräume leiten keinen Verkehr über Server; Pro-Räume können ein temporäres Relay nutzen, wenn keine Direktverbindung möglich ist.
- Jeder braucht eigenen, rechtmäßigen Zugang zum Video.
- Dem Host folgen bewegt nur den Tab des Raums, und nur zu autorisierten http(s)-Seiten.

## Feedback

Fragen oder Vorschläge? Schreib an [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com).
