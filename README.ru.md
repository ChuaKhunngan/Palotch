<div align="center">

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · Русский · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

</div>

<div align="center">
  <img src="docs/readme-assets/icon.png" width="96" height="96" alt="Значок Palotch: синий маленький телевизор с белым треугольником воспроизведения">

  <h1>Palotch</h1>

  <p><strong>Смотрите видео вместе. Воспроизведение остаётся синхронным.</strong><br>
  Peer-to-peer, без аккаунта. Само видео никогда не передаётся — только воспроизведение, пауза, перемотка и скорость.</p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-0071EE" alt="Версия 1.0.0">
    <a href="https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp"><img src="https://img.shields.io/badge/Интернет--магазин%20Chrome-Установить-4285F4?logo=googlechrome&logoColor=white" alt="Установить из Интернет-магазина Chrome"></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab"><img src="https://img.shields.io/badge/Надстройки%20Edge-Установить-0078D7?logo=microsoftedge&logoColor=white" alt="Установить из надстроек Edge"></a>
  </p>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/banner-en-dark.png">
    <img src="docs/readme-assets/banner-en-light.png" alt="Всплывающее окно Palotch: создание комнаты, код комнаты хоста и статус синхронизации участников" width="800">
  </picture>
</div>

## Возможности

<table align="center">
  <tr>
    <td width="33%">🎬 <strong>Синхронизация воспроизведения</strong><br>Все следуют за воспроизведением, паузой, перемоткой и скоростью хоста.</td>
    <td width="33%">🔗 <strong>Peer-to-peer</strong><br>Прямое соединение WebRTC. Сервер только знакомит участников. Видео, звук и экран никогда не передаются.</td>
    <td width="33%">😌 <strong>Свободная синхронизация</strong><br>Реклама, платный доступ или буферизация никогда не навязываются. Вернувшись к основному видео, вы автоматически догоните хоста. Можно поставить на паузу только у себя.</td>
  </tr>
  <tr>
    <td>🚶 <strong>Следовать за хостом</strong><br>По желанию: эта вкладка открывает ту же страницу, когда хост переходит. Выключается, если вы сами уйдёте. По умолчанию выключено.</td>
    <td>🌐 <strong>Почти любой сайт</strong><br>Работает со стандартными HTML5-плеерами, включая большинство встроенных.</td>
    <td>🌙 <strong>Светлая / тёмная</strong><br>Следует оформлению системы. Интерфейс доступен на 16 языках и следует языку браузера.</td>
  </tr>
</table>

## Как пользоваться

Все устанавливают расширение из [Интернет-магазина Chrome](https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp) или [надстроек Edge](https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab), затем один раз нажимают **Включить на всех сайтах** во всплывающем окне. Обновите уже открытые страницы с видео, прежде чем пользоваться.

<div align="center">

<table align="center">
  <tr>
    <td align="center" width="33%">
      <strong>1. Создать комнату</strong><br>
      Один человек становится хостом и нажимает «Создать комнату».
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-create-en-dark.png">
        <img src="docs/readme-assets/step-create-en-light.png" alt="Окно до входа: создать комнату или ввести код, чтобы присоединиться" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>2. Отправьте код друзьям</strong><br>
      Они входят, вводя код из 6 символов.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-share-en-dark.png">
        <img src="docs/readme-assets/step-share-en-light.png" alt="Окно хоста с кодом комнаты и кнопкой копирования" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>3. Смотрите вместе, всё синхронно</strong><br>
      Или одним нажатием перейдите на страницу хоста.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-sync-en-dark.png">
        <img src="docs/readme-assets/step-sync-en-light.png" alt="Окно участника: синхронизировано, можно включить «Следовать за хостом»" width="260">
      </picture>
    </td>
  </tr>
</table>

</div>

## Бесплатно и Pro

Бесплатная комната вмещает до **6 человек** (включая хоста). Комната Pro — до **30**; если прямое соединение не удаётся, команды идут через серверное реле, чтобы синхронизация сохранялась. Преимущества идут за хостом: все в комнате пользователя Pro их получают.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/compare-rooms-en-dark.png">
    <img src="docs/readme-assets/compare-rooms-en-light.png" alt="Слева бесплатная комната 3 / 6 человек, справа комната Pro 12 / 30" width="720">
  </picture>
</div>

| | Бесплатно | Pro (на этапе теста) |
| --- | --- | --- |
| Размер комнаты (с хостом) | 6 человек | 30 человек |
| Если прямое соединение не удалось | Нет синхро | Автореле, синхро сохраняется |
| Следовать за хостом | Есть | Есть |

> [!TIP]
> **Pro сейчас тестируется — попробуйте.** Отправьте два или более отзыва или предложения на [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com), и я вручную вышлю код активации; активируйте его в Настройках. **Первые 30** получают **Pro навсегда**.

## Разрешения

При установке расширения не появляется предупреждение о доступе ко всем сайтам. Каждое разрешение нужно только для одной задачи:

| Разрешение | Зачем оно нужно |
| --- | --- |
| `storage` | Сохраняет состояние комнаты и настройки локально. Ничего не загружается на сервер. |
| `offscreen` | Поддерживает peer-to-peer соединение в фоне и только пока вы в комнате. |
| `scripting`, `activeTab` | Внедряет скрипт синхронизации на разрешённых вами страницах и читает адрес текущей страницы, чтобы участники могли на неё перейти. |
| Необязательный доступ к сайтам (`*://*/*`) | Запрашивается только после нажатия **Включить на всех сайтах**. Нужен, чтобы найти видеоплеер — включая встроенные — и управлять воспроизведением. Расширение не читает и не собирает содержимое страниц. Доступ можно отозвать в любой момент во всплывающем окне или в настройках расширений браузера. |

## Конфиденциальность

Без аккаунта, без слежки, без аналитики. Участники комнаты обмениваются только командами воспроизведения и заголовком и URL текущей страницы хоста. Видео, звук и экран никогда не передаются. Сервер сигнализации только знакомит участников. См. [политику конфиденциальности](https://github.com/ChuaKhunngan/Palotch/blob/main/PRIVACY.md).

## Важно знать

- Работает со стандартными HTML5-плеерами, включая большинство встроенных. Всплывающие окна и некоторые защищённые плееры могут не поддерживаться.
- Peer-to-peer может не получиться за некоторыми VPN или строгими корпоративными или операторскими сетями. Бесплатные комнаты не передают трафик через серверы; комнаты Pro могут использовать временное реле, если прямое соединение недоступно.
- У каждого должен быть собственный законный доступ к видео.
- «Следовать за хостом» перемещает только вкладку комнаты и только на разрешённые страницы http(s).

## Обратная связь

Вопросы или предложения? Напишите на [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com).
