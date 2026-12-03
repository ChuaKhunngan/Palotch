<div align="center">

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Italiano](README.it.md) · Polski

</div>

<div align="center">
  <img src="docs/readme-assets/icon.png" width="96" height="96" alt="Ikona Palotch: niebieski mały telewizor z białym trójkątem odtwarzania">

  <h1>Palotch</h1>

  <p><strong>Oglądajcie wideo razem. Odtwarzanie pozostaje zsynchronizowane.</strong><br>
  Peer-to-peer, bez konta. Samo wideo nigdy nie jest przesyłane — tylko odtwarzanie, pauza, przewijanie i tempo.</p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-0071EE" alt="Wersja 1.0.0">
    <a href="https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp"><img src="https://img.shields.io/badge/Chrome%20Web%20Store-Zainstaluj-4285F4?logo=googlechrome&logoColor=white" alt="Zainstaluj z Chrome Web Store"></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab"><img src="https://img.shields.io/badge/Dodatki%20Edge-Zainstaluj-0078D7?logo=microsoftedge&logoColor=white" alt="Zainstaluj z Dodatków Edge"></a>
  </p>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/banner-en-dark.png">
    <img src="docs/readme-assets/banner-en-light.png" alt="Okno Palotch: tworzenie pokoju, kod pokoju hosta i stan synchronizacji członków" width="800">
  </picture>
</div>

## Najważniejsze

<table align="center">
  <tr>
    <td width="33%">🎬 <strong>Synchronizacja odtwarzania</strong><br>Wszyscy podążają za odtwarzaniem, pauzą, skokiem i tempem hosta.</td>
    <td width="33%">🔗 <strong>Peer-to-peer</strong><br>Bezpośrednie połączenie WebRTC. Serwer jedynie przedstawia pary. Wideo, dźwięk ani ekran nigdy nie są wysyłane.</td>
    <td width="33%">😌 <strong>Luźna synchronizacja</strong><br>Reklamy, paywall albo buforowanie nigdy nie są narzucane. Gdy wrócisz do głównego wideo, automatycznie dogonisz hosta. Możesz też wstrzymać tylko u siebie.</td>
  </tr>
  <tr>
    <td>🚶 <strong>Podążaj za hostem</strong><br>Opcjonalnie: ta karta otwiera tę samą stronę, gdy host się przenosi. Wyłącza się, jeśli sam opuścisz stronę. Domyślnie wyłączone.</td>
    <td>🌐 <strong>Niemal każda strona</strong><br>Działa ze standardowymi odtwarzaczami HTML5, w tym z większością osadzonych.</td>
    <td>🌙 <strong>Jasny / ciemny</strong><br>Dopasowuje się do wyglądu systemu. Interfejs jest dostępny w 16 językach, zgodnie z językiem przeglądarki.</td>
  </tr>
</table>

## Jak używać

Wszyscy instalują rozszerzenie z [Chrome Web Store](https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp) lub [Dodatków Edge](https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab), a następnie raz klikają **Włącz na wszystkich witrynach** w oknie. Odśwież już otwarte strony z wideo, zanim zaczniesz korzystać.

<div align="center">

<table align="center">
  <tr>
    <td align="center" width="33%">
      <strong>1. Utwórz pokój</strong><br>
      Jedna osoba jest hostem i klika Utwórz pokój.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-create-en-dark.png">
        <img src="docs/readme-assets/step-create-en-light.png" alt="Okno przed dołączeniem: utwórz pokój albo wpisz kod, aby dołączyć" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>2. Wyślij kod pokoju znajomym</strong><br>
      Dołączają, wpisując 6-znakowy kod.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-share-en-dark.png">
        <img src="docs/readme-assets/step-share-en-light.png" alt="Okno hosta z kodem pokoju i przyciskiem kopiowania" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>3. Oglądajcie razem, w synchronizacji</strong><br>
      Albo jednym kliknięciem skocz do strony hosta.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-sync-en-dark.png">
        <img src="docs/readme-assets/step-sync-en-light.png" alt="Okno członka: zsynchronizowano, z opcją Podążaj za hostem" width="260">
      </picture>
    </td>
  </tr>
</table>

</div>

## Darmowe i Pro

Darmowy pokój mieści do **6 osób** (w tym hosta). Pokój Pro mieści do **30**, a gdy połączenie bezpośrednie zawodzi, polecenia idą przez przekaźnik serwera, aby synchronizacja trwała. Korzyści idą za hostem: wszyscy w pokoju utworzonym przez użytkownika Pro je otrzymują.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/compare-rooms-en-dark.png">
    <img src="docs/readme-assets/compare-rooms-en-light.png" alt="Po lewej darmowy pokój 3 / 6 osób, po prawej pokój Pro 12 / 30" width="720">
  </picture>
</div>

| | Darmowe | Pro (w fazie testów) |
| --- | --- | --- |
| Wielkość pokoju (z hostem) | 6 osób | 30 osób |
| Gdy połączenie bezpośrednie zawodzi | Brak synchronizacji | Auto-przekaźnik, synchronizacja trwa |
| Podążaj za hostem | Tak | Tak |

> [!TIP]
> **Pro jest w fazie testów — wypróbuj.** Wyślij dwa lub więcej komentarzy albo sugestii na [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com), a kod aktywacji wyślę ręcznie; aktywuj go w Ustawieniach. **Pierwsze 30 osób** otrzymuje **Pro dożywotnio**.

## Uprawnienia

Instalacja rozszerzenia nie pokazuje ostrzeżenia o dostępie do wszystkich witryn. Każde uprawnienie służy tylko do jednego zadania:

| Uprawnienie | Po co jest potrzebne |
| --- | --- |
| `storage` | Zapisuje stan pokoju i preferencje lokalnie. Nic nie jest przesyłane. |
| `offscreen` | Utrzymuje połączenie peer-to-peer w tle i tylko wtedy, gdy jesteś w pokoju. |
| `scripting`, `activeTab` | Wstrzykuje skrypt synchronizacji na stronach, które autoryzowałeś, i odczytuje adres bieżącej strony, aby członkowie mogli do niej skoczyć. |
| Opcjonalny dostęp do witryn (`*://*/*`) | Żądane dopiero po kliknięciu **Włącz na wszystkich witrynach**. Służy do znalezienia odtwarzacza wideo — w tym osadzonych — i sterowania odtwarzaniem. Rozszerzenie nie czyta ani nie zbiera treści strony. Dostęp możesz cofnąć w dowolnej chwili z okna lub z ustawień rozszerzeń przeglądarki. |

## Prywatność

Bez konta, bez śledzenia, bez analityki. Członkowie pokoju wymieniają tylko polecenia odtwarzania oraz tytuł i URL bieżącej strony hosta. Wideo, dźwięk ani ekran nigdy nie są przesyłane. Serwer sygnalizacji jedynie przedstawia pary. Zobacz [politykę prywatności](https://github.com/ChuaKhunngan/Palotch/blob/main/PRIVACY.md).

## Warto wiedzieć

- Działa ze standardowymi odtwarzaczami wideo HTML5, w tym z większością osadzonych. Wyskakujące okna i niektóre chronione odtwarzacze mogą nie być obsługiwane.
- Połączenia peer-to-peer mogą zawieść za niektórymi VPN-ami lub rygorystycznymi sieciami firmowymi albo operatorskimi. Darmowe pokoje nie przekazują ruchu przez serwery; pokoje Pro mogą użyć tymczasowego przekaźnika, gdy połączenie bezpośrednie jest niedostępne.
- Każdy potrzebuje własnego, legalnego dostępu do wideo.
- Podążaj za hostem przesuwa tylko kartę pokoju i tylko do autoryzowanych stron http(s).

## Opinie

Pytania albo sugestie? Napisz na [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com).
