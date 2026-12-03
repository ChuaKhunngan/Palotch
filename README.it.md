<div align="center">

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · Italiano · [Polski](README.pl.md)

</div>

<div align="center">
  <img src="docs/readme-assets/icon.png" width="96" height="96" alt="Icona Palotch: una piccola TV blu con un triangolo di riproduzione bianco">

  <h1>Palotch</h1>

  <p><strong>Guarda i video insieme. La riproduzione resta in sincro.</strong><br>
  Peer-to-peer, senza account. Il video in sé non viene mai trasmesso — solo play, pausa, salto e velocità.</p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-0071EE" alt="Versione 1.0.0">
    <a href="https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp"><img src="https://img.shields.io/badge/Chrome%20Web%20Store-Installa-4285F4?logo=googlechrome&logoColor=white" alt="Installa dal Chrome Web Store"></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab"><img src="https://img.shields.io/badge/Componenti%20aggiuntivi%20di%20Edge-Installa-0078D7?logo=microsoftedge&logoColor=white" alt="Installa dai componenti aggiuntivi di Edge"></a>
  </p>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/banner-en-dark.png">
    <img src="docs/readme-assets/banner-en-light.png" alt="Finestra Palotch: crea una stanza, codice stanza dell’host e stato di sincro dei membri" width="800">
  </picture>
</div>

## In evidenza

<table align="center">
  <tr>
    <td width="33%">🎬 <strong>Sincronia della riproduzione</strong><br>Tutti seguono play, pausa, salto e velocità dell’host.</td>
    <td width="33%">🔗 <strong>Peer-to-peer</strong><br>Connessione diretta WebRTC. Il server presenta solo i peer. Video, audio o schermo non vengono mai inviati.</td>
    <td width="33%">😌 <strong>Sincronia rilassata</strong><br>Pubblicità, paywall o buffering non vengono mai imposti. Quando torni al video principale, raggiungi l’host automaticamente. Puoi anche mettere in pausa solo per te.</td>
  </tr>
  <tr>
    <td>🚶 <strong>Segui l’host</strong><br>Facoltativo: questa scheda apre la stessa pagina quando l’host si sposta. Si disattiva se esci tu dalla pagina. Disattivato per impostazione predefinita.</td>
    <td>🌐 <strong>Quasi qualsiasi sito</strong><br>Funziona con i player HTML5 standard, compresi la maggior parte di quelli incorporati.</td>
    <td>🌙 <strong>Chiaro / scuro</strong><br>Segue l’aspetto del sistema. L’interfaccia è disponibile in 16 lingue, in base alla lingua del browser.</td>
  </tr>
</table>

## Come si usa

Tutti installano l’estensione dal [Chrome Web Store](https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp) o dai [componenti aggiuntivi di Edge](https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab), poi fanno clic una volta su **Attiva su tutti i siti** nella finestra. Aggiorna le pagine video già aperte prima di usarle.

<div align="center">

<table align="center">
  <tr>
    <td align="center" width="33%">
      <strong>1. Crea una stanza</strong><br>
      Una persona è l’host e tocca Crea stanza.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-create-en-dark.png">
        <img src="docs/readme-assets/step-create-en-light.png" alt="Finestra a riposo: crea una stanza oppure inserisci un codice per entrare" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>2. Invia il codice agli amici</strong><br>
      Entreranno con il codice di 6 caratteri.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-share-en-dark.png">
        <img src="docs/readme-assets/step-share-en-light.png" alt="Finestra dell’host con il codice della stanza e un pulsante Copia" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>3. Guardate insieme, in sincro</strong><br>
      Oppure salta alla pagina dell’host con un clic.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-sync-en-dark.png">
        <img src="docs/readme-assets/step-sync-en-light.png" alt="Finestra del membro: in sincro, con l’opzione Segui l’host" width="260">
      </picture>
    </td>
  </tr>
</table>

</div>

## Gratis e Pro

Una stanza gratuita ospita fino a **6 persone** (host incluso). Una stanza Pro ne ospita fino a **30** e, se la connessione diretta fallisce, i comandi passano da un relay del server per restare in sincro. I vantaggi seguono l’host: tutti in una stanza creata da un utente Pro li ricevono.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/compare-rooms-en-dark.png">
    <img src="docs/readme-assets/compare-rooms-en-light.png" alt="A sinistra una stanza gratuita 3 / 6 persone, a destra una stanza Pro 12 / 30" width="720">
  </picture>
</div>

| | Gratis | Pro (in fase di test) |
| --- | --- | --- |
| Dimensione stanza (host incluso) | 6 persone | 30 persone |
| Se la connessione diretta fallisce | Niente sincro | Relay automatico, resta in sincro |
| Segui l’host | Sì | Sì |

> [!TIP]
> **Pro è in fase di test — provalo.** Invia due o più feedback o suggerimenti a [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com) e ti invierò un codice di attivazione a mano; attivalo in Impostazioni. I **primi 30** ottengono **Pro a vita**.

## Autorizzazioni

L’installazione dell’estensione non mostra un avviso di accesso a tutti i siti. Ogni autorizzazione serve a un solo compito:

| Autorizzazione | Perché serve |
| --- | --- |
| `storage` | Salva lo stato della stanza e le preferenze in locale. Non viene caricato nulla. |
| `offscreen` | Mantiene viva la connessione peer-to-peer in background, e solo mentre sei in una stanza. |
| `scripting`, `activeTab` | Inietta lo script di sincronizzazione sulle pagine che hai autorizzato e legge l’indirizzo della pagina attuale così i membri possono saltarci. |
| Accesso opzionale ai siti (`*://*/*`) | Richiesto solo dopo che fai clic su **Attiva su tutti i siti**. Serve a trovare il lettore video — compresi quelli incorporati — e a controllare la riproduzione. L’estensione non legge né raccoglie il contenuto delle pagine. Puoi revocare l’accesso in qualsiasi momento dalla finestra o dalle impostazioni delle estensioni del browser. |

## Privacy

Nessun account, nessun tracciamento, nessuna analitica. I membri della stanza scambiano solo comandi di riproduzione e il titolo e l’URL della pagina attuale dell’host. Video, audio o schermo non vengono mai trasmessi. Il server di segnalazione presenta solo i peer. Vedi l’[informativa sulla privacy](https://github.com/ChuaKhunngan/Palotch/blob/main/PRIVACY.md).

## Buono a sapersi

- Funziona con i player video HTML5 standard, compresi la maggior parte di quelli incorporati. Le finestre pop-up e alcuni player protetti potrebbero non essere supportati.
- Le connessioni peer-to-peer possono fallire dietro alcune VPN o reti aziendali o di operatore rigide. Le stanze gratuite non inoltrano il traffico tramite server; le stanze Pro possono usare un relay temporaneo quando una connessione diretta non è disponibile.
- Ognuno deve avere un proprio accesso legittimo al video.
- Segui l’host sposta solo la scheda della stanza, e soltanto verso pagine http(s) autorizzate.

## Feedback

Domande o suggerimenti? Scrivi a [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com).
