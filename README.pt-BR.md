<div align="center">

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · Português (Brasil) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

</div>

<div align="center">
  <img src="docs/readme-assets/icon.png" width="96" height="96" alt="Ícone do Palotch: uma TV azul pequena com um triângulo de reprodução branco">

  <h1>Palotch</h1>

  <p><strong>Assista a vídeos juntos. A reprodução permanece sincronizada.</strong><br>
  Ponto a ponto, sem conta. O vídeo em si nunca é transmitido — só play, pausa, salto e velocidade.</p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-0071EE" alt="Versão 1.0.0">
    <a href="https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp"><img src="https://img.shields.io/badge/Chrome%20Web%20Store-Instalar-4285F4?logo=googlechrome&logoColor=white" alt="Instalar na Chrome Web Store"></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab"><img src="https://img.shields.io/badge/Complementos%20do%20Edge-Instalar-0078D7?logo=microsoftedge&logoColor=white" alt="Instalar nos Complementos do Edge"></a>
  </p>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/banner-en-dark.png">
    <img src="docs/readme-assets/banner-en-light.png" alt="Popup do Palotch: criar uma sala, código do anfitrião e status de sincronia dos membros" width="800">
  </picture>
</div>

## Destaques

<table align="center">
  <tr>
    <td width="33%">🎬 <strong>Sincronização da reprodução</strong><br>Todos seguem o play, a pausa, o salto e a velocidade do anfitrião.</td>
    <td width="33%">🔗 <strong>Ponto a ponto</strong><br>Conexão direta por WebRTC. O servidor só apresenta os pares. Vídeo, áudio ou tela nunca são enviados.</td>
    <td width="33%">😌 <strong>Sincronização tranquila</strong><br>Anúncios, paywalls ou buffering nunca são forçados. Ao voltar ao vídeo principal, você alcança o anfitrião automaticamente. Também pode pausar só para si.</td>
  </tr>
  <tr>
    <td>🚶 <strong>Seguir o anfitrião</strong><br>Opcional: esta aba abre a mesma página quando o anfitrião muda. Desliga se você sair da página. Desativado por padrão.</td>
    <td>🌐 <strong>Quase qualquer site</strong><br>Funciona com players HTML5 padrão, inclusive a maioria dos incorporados.</td>
    <td>🌙 <strong>Claro / escuro</strong><br>Segue a aparência do sistema. A interface está em 16 idiomas, conforme o idioma do navegador.</td>
  </tr>
</table>

## Como usar

Todos instalam a extensão na [Chrome Web Store](https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp) ou nos [Complementos do Edge](https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab) e clicam uma vez em **Ativar em todos os sites** no popup. Atualize qualquer página de vídeo que já estivesse aberta.

<div align="center">

<table align="center">
  <tr>
    <td align="center" width="33%">
      <strong>1. Criar uma sala</strong><br>
      Uma pessoa é o anfitrião e toca em Criar sala.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-create-en-dark.png">
        <img src="docs/readme-assets/step-create-en-light.png" alt="Popup inativo: criar uma sala ou inserir um código para entrar" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>2. Envie o código aos amigos</strong><br>
      Eles entram com o código de 6 caracteres.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-share-en-dark.png">
        <img src="docs/readme-assets/step-share-en-light.png" alt="Popup do anfitrião com o código da sala e um botão de copiar" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>3. Assistam juntos, em sincronia</strong><br>
      Ou pule para a página do anfitrião com um clique.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-sync-en-dark.png">
        <img src="docs/readme-assets/step-sync-en-light.png" alt="Popup do membro: sincronizado, com a opção Seguir o anfitrião" width="260">
      </picture>
    </td>
  </tr>
</table>

</div>

## Grátis e Pro

Uma sala grátis comporta até **6 pessoas** (incluindo o anfitrião). Uma sala Pro comporta até **30** e, se a conexão direta falhar, os comandos passam por um relay no servidor para continuar sincronizados. Os benefícios seguem o anfitrião: todos numa sala criada por um usuário Pro os recebem.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/compare-rooms-en-dark.png">
    <img src="docs/readme-assets/compare-rooms-en-light.png" alt="À esquerda uma sala grátis 3 / 6 pessoas; à direita uma sala Pro 12 / 30" width="720">
  </picture>
</div>

| | Grátis | Pro (em teste) |
| --- | --- | --- |
| Tamanho da sala (incl. anfitrião) | 6 pessoas | 30 pessoas |
| Quando a conexão direta falha | Sem sincro | Relay automático e segue sincronizado |
| Seguir o anfitrião | Sim | Sim |

> [!TIP]
> **O Pro está em teste — venha experimentar.** Envie dois ou mais comentários ou sugestões para [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com) e eu envio um código de ativação manualmente; ative em Configurações. Os **30 primeiros** ganham **Pro vitalício**.

## Permissões

A instalação da extensão não mostra um aviso de acesso a todos os sites. Cada permissão serve para uma única tarefa:

| Permissão | Por que é necessária |
| --- | --- |
| `storage` | Salva o estado da sala e as preferências no dispositivo. Nada é enviado. |
| `offscreen` | Mantém a conexão ponto a ponto ativa em segundo plano, e somente enquanto você está numa sala. |
| `scripting`, `activeTab` | Injeta o script de sincronização nas páginas que você autorizou e lê o endereço da página atual para que os membros possam pular até ela. |
| Acesso opcional a sites (`*://*/*`) | Solicitado somente depois que você clica em **Ativar em todos os sites**. Serve para encontrar o player de vídeo — inclusive os incorporados — e controlar a reprodução. A extensão não lê nem coleta o conteúdo da página. Você pode revogar o acesso a qualquer momento no popup ou nas configurações de extensões do navegador. |

## Privacidade

Sem conta, sem rastreamento, sem analytics. Os membros da sala trocam apenas comandos de reprodução e o título e a URL da página atual do anfitrião. Vídeo, áudio ou tela nunca são transmitidos. O servidor de sinalização só apresenta os pares. Veja a [política de privacidade](https://github.com/ChuaKhunngan/Palotch/blob/main/PRIVACY.md).

## Bom saber

- Funciona com players HTML5 padrão, inclusive a maioria dos incorporados. Janelas pop-up e alguns players protegidos podem não ser suportados.
- Conexões ponto a ponto podem falhar atrás de algumas VPNs ou redes corporativas ou de operadora rígidas. Salas grátis não encaminham o tráfego por servidores; salas Pro podem usar um relay temporário quando não houver conexão direta.
- Cada um precisa do próprio acesso legítimo ao vídeo.
- Seguir o anfitrião move apenas a aba da sala, e somente para páginas http(s) autorizadas.

## Feedback

Dúvidas ou sugestões? Escreva para [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com).
