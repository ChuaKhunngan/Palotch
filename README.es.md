<div align="center">

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · Español · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

</div>

<div align="center">
  <img src="docs/readme-assets/icon.png" width="96" height="96" alt="Icono de Palotch: un televisor azul pequeño con un triángulo de reproducción blanco">

  <h1>Palotch</h1>

  <p><strong>Mira videos juntos. La reproducción se mantiene en sincronía.</strong><br>
  Peer a peer, sin cuenta. El video en sí nunca se transmite: solo play, pausa, salto y velocidad.</p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-0071EE" alt="Versión 1.0.0">
    <a href="https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp"><img src="https://img.shields.io/badge/Chrome%20Web%20Store-Instalar-4285F4?logo=googlechrome&logoColor=white" alt="Instalar desde Chrome Web Store"></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab"><img src="https://img.shields.io/badge/Complementos%20de%20Edge-Instalar-0078D7?logo=microsoftedge&logoColor=white" alt="Instalar desde Complementos de Edge"></a>
  </p>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/banner-en-dark.png">
    <img src="docs/readme-assets/banner-en-light.png" alt="Ventana de Palotch: crear una sala, código del anfitrión y estado de sincronía de los miembros" width="800">
  </picture>
</div>

## Destacados

<table align="center">
  <tr>
    <td width="33%">🎬 <strong>Sincronización de reproducción</strong><br>Todos siguen el play, la pausa, el salto y la velocidad del anfitrión.</td>
    <td width="33%">🔗 <strong>Peer a peer</strong><br>Conexión directa por WebRTC. El servidor solo presenta a los pares. Nunca se transmite video, audio ni pantalla.</td>
    <td width="33%">😌 <strong>Sincronización relajada</strong><br>Los anuncios, muros de pago o el buffering nunca se imponen. Al volver al video principal, alcanzas al anfitrión automáticamente. También puedes pausar por tu cuenta.</td>
  </tr>
  <tr>
    <td>🚶 <strong>Seguir al anfitrión</strong><br>Opcional: esta pestaña abre la misma página cuando el anfitrión se mueve. Se apaga si navegas por tu cuenta. Desactivado por defecto.</td>
    <td>🌐 <strong>Casi cualquier sitio</strong><br>Funciona con reproductores HTML5 estándar, incluidos la mayoría de los incrustados.</td>
    <td>🌙 <strong>Claro / oscuro</strong><br>Sigue la apariencia del sistema. La interfaz está en 16 idiomas, según el idioma del navegador.</td>
  </tr>
</table>

## Cómo se usa

Todos instalan la extensión desde [Chrome Web Store](https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp) o [Complementos de Edge](https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab) y pulsan una vez **Activar en todos los sitios** en la ventana emergente. Actualiza cualquier página de video que ya estuviera abierta.

<div align="center">

<table align="center">
  <tr>
    <td align="center" width="33%">
      <strong>1. Crear una sala</strong><br>
      Una persona es el anfitrión y pulsa Crear sala.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-create-en-dark.png">
        <img src="docs/readme-assets/step-create-en-light.png" alt="Ventana inactiva: crear una sala o introducir un código para unirse" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>2. Envía el código a tus amigos</strong><br>
      Se unen con el código de 6 caracteres.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-share-en-dark.png">
        <img src="docs/readme-assets/step-share-en-light.png" alt="Ventana del anfitrión con el código de sala y un botón para copiar" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>3. Mirad juntos, en sincronía</strong><br>
      O salta a la página del anfitrión con un clic.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-sync-en-dark.png">
        <img src="docs/readme-assets/step-sync-en-light.png" alt="Ventana del miembro: en sincro, con la opción Seguir al anfitrión" width="260">
      </picture>
    </td>
  </tr>
</table>

</div>

## Gratis y Pro

Una sala gratuita admite hasta **6 personas** (incluido el anfitrión). Una sala Pro admite hasta **30** y, si falla la conexión directa, los comandos se reenvían por el servidor para seguir en sincro. Las ventajas siguen al anfitrión: todos en una sala de un usuario Pro las reciben.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/compare-rooms-en-dark.png">
    <img src="docs/readme-assets/compare-rooms-en-light.png" alt="A la izquierda una sala gratuita 3 / 6 personas; a la derecha una sala Pro 12 / 30" width="720">
  </picture>
</div>

| | Gratis | Pro (en pruebas) |
| --- | --- | --- |
| Tamaño de sala (con anfitrión) | 6 personas | 30 personas |
| Si falla la conexión directa | Sin sincro | Relé automático y sigue en sincro |
| Seguir al anfitrión | Sí | Sí |

> [!TIP]
> **Pro está en pruebas: te invitamos a probarlo.** Envía dos o más comentarios o sugerencias a [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com) y te enviaré un código de activación a mano; actívalo en Ajustes. Los **primeros 30** obtienen **Pro de por vida**.

## Permisos

Al instalar la extensión no aparece un aviso de acceso a todos los sitios. Cada permiso se usa para una sola tarea:

| Permiso | Para qué se necesita |
| --- | --- |
| `storage` | Guarda el estado de la sala y las preferencias en el dispositivo. No se sube nada. |
| `offscreen` | Mantiene viva la conexión peer a peer en segundo plano, y solo mientras estás en una sala. |
| `scripting`, `activeTab` | Inyecta el script de sincronización en las páginas que hayas autorizado y lee la dirección de la página actual para que los miembros puedan saltar a ella. |
| Acceso opcional a sitios (`*://*/*`) | Se solicita solo después de pulsar **Activar en todos los sitios**. Sirve para encontrar el reproductor de video —incluidos los incrustados— y controlar la reproducción. La extensión no lee ni recopila el contenido de la página. Puedes revocar el acceso en cualquier momento desde la ventana emergente o desde la configuración de extensiones del navegador. |

## Privacidad

Sin cuenta, sin rastreo, sin analítica. Los miembros de la sala solo intercambian órdenes de reproducción y el título y la URL de la página actual del anfitrión. Nunca se transmite video, audio ni pantalla. El servidor de señalización solo presenta a los pares. Consulta la [política de privacidad](https://github.com/ChuaKhunngan/Palotch/blob/main/PRIVACY.md).

## Conviene saber

- Funciona con reproductores HTML5 estándar, incluidos la mayoría de los incrustados. Las ventanas emergentes y algunos reproductores protegidos pueden no ser compatibles.
- Las conexiones de peer a peer pueden fallar detrás de algunas VPN o redes empresariales o de operador estrictas. Las salas gratuitas no reenvían tráfico por servidores; las salas Pro pueden usar un relé temporal cuando no hay conexión directa.
- Cada uno necesita su propio acceso legítimo al video.
- Seguir al anfitrión solo mueve la pestaña de la sala, y solo a páginas http(s) autorizadas.

## Comentarios

¿Problemas o sugerencias? Escribe a [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com).
