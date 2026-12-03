<div align="center">

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · 한국어 · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

</div>

<div align="center">
  <img src="docs/readme-assets/icon.png" width="96" height="96" alt="Palotch 아이콘: 파란색 작은 TV와 흰색 재생 삼각형">

  <h1>Palotch</h1>

  <p><strong>친구와 함께 동영상을 보세요. 재생이 자동으로 동기화됩니다.</strong><br>
  P2P, 가입 불필요. 영상 자체는 전송하지 않고 재생, 일시정지, 탐색, 배속만 동기화합니다.</p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-0071EE" alt="버전 1.0.0">
    <a href="https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp"><img src="https://img.shields.io/badge/Chrome%20웹%20스토어-설치-4285F4?logo=googlechrome&logoColor=white" alt="Chrome 웹 스토어에서 설치"></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab"><img src="https://img.shields.io/badge/Edge%20추가%20기능-설치-0078D7?logo=microsoftedge&logoColor=white" alt="Edge 추가 기능에서 설치"></a>
  </p>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/banner-en-dark.png">
    <img src="docs/readme-assets/banner-en-light.png" alt="Palotch 팝업: 방 만들기, 호스트 방 코드, 멤버 동기화 상태" width="800">
  </picture>
</div>

## 주요 기능

<table align="center">
  <tr>
    <td width="33%">🎬 <strong>재생 동기화</strong><br>호스트의 재생, 일시정지, 탐색, 배속을 모두 따라갑니다.</td>
    <td width="33%">🔗 <strong>P2P 연결</strong><br>WebRTC로 직접 연결합니다. 서버는 서로를 소개할 뿐입니다. 영상, 소리, 화면은 전송되지 않습니다.</td>
    <td width="33%">😌 <strong>느슨한 동기화</strong><br>광고, 멤버십 창, 버퍼링이 있어도 강제하지 않습니다. 본편으로 돌아오면 자동으로 따라잡습니다. 혼자 일시정지할 수도 있습니다.</td>
  </tr>
  <tr>
    <td>🚶 <strong>호스트 따라가기</strong><br>선택: 호스트가 페이지를 바꾸면 이 탭도 같은 페이지를 엽니다. 직접 다른 페이지로 가면 꺼집니다. 기본값은 꺼짐입니다.</td>
    <td>🌐 <strong>거의 모든 사이트</strong><br>표준 HTML5 플레이어와 대부분의 삽입 플레이어를 지원합니다.</td>
    <td>🌙 <strong>라이트 / 다크</strong><br>외관은 시스템을 따릅니다. 인터페이스는 16개 언어를 지원하며, 브라우저 언어를 따릅니다.</td>
  </tr>
</table>

## 사용 방법

모두 [Chrome 웹 스토어](https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp) 또는 [Edge 추가 기능](https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab)에서 확장 프로그램을 설치한 뒤, 팝업에서 **모든 사이트에서 사용**을 한 번만 켭니다. 이미 열려 있는 동영상 페이지는 새로고침한 뒤 사용하세요.

<div align="center">

<table align="center">
  <tr>
    <td align="center" width="33%">
      <strong>1. 방 만들기</strong><br>
      한 사람이 호스트가 되어 “방 만들기”를 누릅니다.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-create-en-dark.png">
        <img src="docs/readme-assets/step-create-en-light.png" alt="입장 전 팝업: 방을 만들거나 코드를 입력해 참여" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>2. 방 코드를 친구에게 보내기</strong><br>
      6자 코드를 입력하면 참여합니다.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-share-en-dark.png">
        <img src="docs/readme-assets/step-share-en-light.png" alt="호스트 팝업에 방 코드와 복사 버튼" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>3. 함께 보고, 자동 동기화</strong><br>
      한 번에 호스트의 페이지로 이동할 수도 있습니다.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-sync-en-dark.png">
        <img src="docs/readme-assets/step-sync-en-light.png" alt="멤버 팝업: 동기화됨. “호스트 따라가기”를 켤 수 있습니다" width="260">
      </picture>
    </td>
  </tr>
</table>

</div>

## 무료와 Pro

무료 방은 최대 **6명**(호스트 포함)입니다. Pro 방은 최대 **30명**이며, 직접 연결이 실패하면 자동으로 서버 릴레이를 사용해 동기화를 유지합니다.혜택은 호스트를 따릅니다. Pro 사용자가 만든 방에서는 모두가 이용합니다.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/compare-rooms-en-dark.png">
    <img src="docs/readme-assets/compare-rooms-en-light.png" alt="왼쪽은 무료 방 3 / 6명, 오른쪽은 Pro 방 12 / 30명" width="720">
  </picture>
</div>

| | 무료 | Pro(테스트 중) |
| --- | --- | --- |
| 방 인원(호스트 포함) | 6명 | 30명 |
| 직접 연결이 실패할 때 | 동기화 불가 | 서버 중계로 자동 전환, 동기화 유지 |
| 호스트 따라가기 | 있음 | 있음 |

> [!TIP]
> **Pro는 테스트 중입니다. 사용해 보세요.** 사용 후기나 제안을 2건 이상 [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com)으로 보내면 활성화 코드를 수동으로 보내 드립니다. 설정에서 활성화하세요. **선착순 30명**은 **평생 Pro**입니다.

## 권한

확장 프로그램을 설치할 때 모든 사이트 접근 경고는 표시되지 않습니다. 각 권한은 한 가지 용도로만 쓰입니다:

| 권한 | 용도 |
| --- | --- |
| `storage` | 방 상태와 환경설정을 기기에 저장합니다. 업로드하지 않습니다. |
| `offscreen` | 백그라운드에서 P2P 연결을 유지합니다. 방에 있을 때만 만들어집니다. |
| `scripting`, `activeTab` | 승인한 페이지에 동기화 스크립트를 주입하고, 멤버가 이동할 수 있도록 현재 페이지 주소를 읽습니다. |
| 선택적 사이트 접근(`*://*/*`) | **모든 사이트에서 사용**을 한 번 누른 뒤에만 요청합니다. 동영상 사이트와 삽입 플레이어를 찾아 재생을 제어하는 데 사용합니다. 페이지 내용을 읽거나 수집하지 않습니다. 팝업이나 브라우저의 확장 프로그램 설정에서 언제든지 철회할 수 있습니다. |

## 개인정보

계정 없음, 추적 없음, 분석 없음. 방 멤버 사이에서는 재생 명령과 호스트의 현재 페이지 제목·URL만 오갑니다. 영상, 소리, 화면은 전송되지 않습니다. 시그널링 서버는 서로를 소개할 뿐입니다. [개인정보 처리방침](https://github.com/ChuaKhunngan/Palotch/blob/main/PRIVACY.md)을 참고하세요.

## 알아둘 점

- 표준 HTML5 플레이어와 대부분의 삽입 플레이어를 지원합니다. 팝업 및 일부 보호된 플레이어는 지원되지 않을 수 있습니다.
- 일부 VPN이나 엄격한 회사/통신망에서는 P2P가 실패할 수 있습니다. 무료 방은 서버를 경유하지 않습니다. Pro 방은 직접 연결이 안 될 때 임시 릴레이를 쓸 수 있습니다.
- 각자가 해당 동영상을 볼 정당한 권한이 있어야 합니다.
- “호스트 따라가기”는 방이 있는 그 탭만 움직이며, 승인된 http(s) 페이지로만 이동합니다.

## 피드백

문제나 제안이 있으면 [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com)으로 메일을 보내 주세요.
