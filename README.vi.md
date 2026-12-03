<div align="center">

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · Tiếng Việt · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

</div>

<div align="center">
  <img src="docs/readme-assets/icon.png" width="96" height="96" alt="Biểu tượng Palotch: một chiếc TV nhỏ màu xanh với tam giác phát màu trắng">

  <h1>Palotch</h1>

  <p><strong>Xem video cùng nhau. Phát lại được đồng bộ tự động.</strong><br>
  Peer-to-peer, không cần tài khoản. Bản thân video không bao giờ được truyền — chỉ đồng bộ phát, tạm dừng, tua và tốc độ.</p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-0071EE" alt="Phiên bản 1.0.0">
    <a href="https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp"><img src="https://img.shields.io/badge/Cửa%20hàng%20Chrome-Cài%20đặt-4285F4?logo=googlechrome&logoColor=white" alt="Cài từ Cửa hàng Chrome"></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab"><img src="https://img.shields.io/badge/Tiện%20ích%20Edge-Cài%20đặt-0078D7?logo=microsoftedge&logoColor=white" alt="Cài từ Tiện ích Edge"></a>
  </p>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/banner-en-dark.png">
    <img src="docs/readme-assets/banner-en-light.png" alt="Cửa sổ Palotch: tạo phòng, mã phòng của host và trạng thái đồng bộ thành viên" width="800">
  </picture>
</div>

## Điểm nổi bật

<table align="center">
  <tr>
    <td width="33%">🎬 <strong>Đồng bộ phát</strong><br>Mọi người theo phát, tạm dừng, tua và tốc độ của host.</td>
    <td width="33%">🔗 <strong>Peer-to-peer</strong><br>Kết nối trực tiếp WebRTC. Máy chủ chỉ giới thiệu các bên. Không gửi video, âm thanh hay màn hình.</td>
    <td width="33%">😌 <strong>Đồng bộ thoải mái</strong><br>Quảng cáo, tường trả phí hay buffering không bị ép. Khi quay lại video chính, bạn sẽ tự bắt kịp host. Bạn cũng có thể tạm dừng riêng.</td>
  </tr>
  <tr>
    <td>🚶 <strong>Theo host</strong><br>Tùy chọn: tab này mở cùng trang khi host chuyển trang. Tắt nếu bạn tự rời trang. Mặc định tắt.</td>
    <td>🌐 <strong>Hầu hết mọi trang</strong><br>Hoạt động với trình phát HTML5 chuẩn, gồm hầu hết trình phát nhúng.</td>
    <td>🌙 <strong>Sáng / tối</strong><br>Giao diện theo hệ thống. Hỗ trợ 16 ngôn ngữ, theo ngôn ngữ trình duyệt.</td>
  </tr>
</table>

## Cách dùng

Mọi người cài tiện ích từ [Cửa hàng Chrome](https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp) hoặc [Tiện ích Edge](https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab), rồi bấm một lần **Bật trên mọi trang** trong cửa sổ bật lên. Làm mới các trang video đã mở rồi hãy dùng.

<div align="center">

<table align="center">
  <tr>
    <td align="center" width="33%">
      <strong>1. Tạo phòng</strong><br>
      Một người làm host và bấm Tạo phòng.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-create-en-dark.png">
        <img src="docs/readme-assets/step-create-en-light.png" alt="Cửa sổ khi chưa vào phòng: tạo phòng hoặc nhập mã để tham gia" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>2. Gửi mã phòng cho bạn bè</strong><br>
      Họ vào bằng mã 6 ký tự.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-share-en-dark.png">
        <img src="docs/readme-assets/step-share-en-light.png" alt="Cửa sổ host hiện mã phòng, có nút sao chép" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>3. Xem cùng nhau, tự đồng bộ</strong><br>
      Hoặc nhảy tới trang của host bằng một cú bấm.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-sync-en-dark.png">
        <img src="docs/readme-assets/step-sync-en-light.png" alt="Cửa sổ thành viên: đã đồng bộ, có thể bật Theo host" width="260">
      </picture>
    </td>
  </tr>
</table>

</div>

## Miễn phí và Pro

Phòng miễn phí chứa tối đa **6 người** (gồm host). Phòng Pro chứa tối đa **30 người**; nếu kết nối trực tiếp thất bại, lệnh sẽ được chuyển qua máy chủ để vẫn đồng bộ. Quyền lợi theo host: mọi người trong phòng do người dùng Pro tạo đều được hưởng.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/compare-rooms-en-dark.png">
    <img src="docs/readme-assets/compare-rooms-en-light.png" alt="Bên trái phòng miễn phí 3 / 6 người, bên phải phòng Pro 12 / 30 người" width="720">
  </picture>
</div>

| | Miễn phí | Pro (đang thử nghiệm) |
| --- | --- | --- |
| Sĩ số phòng (gồm host) | 6 người | 30 người |
| Khi kết nối trực tiếp thất bại | Không đồng bộ | Tự relay, vẫn đồng bộ |
| Theo host | Có | Có |

> [!TIP]
> **Pro đang thử nghiệm — mời bạn trải nghiệm.** Gửi từ hai góp ý hoặc đề xuất trở lên tới [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com), tôi sẽ gửi mã kích hoạt bằng tay; kích hoạt trong Cài đặt. **30 người đầu** được **Pro trọn đời**.

## Quyền

Khi cài tiện ích sẽ không hiện cảnh báo truy cập mọi trang. Mỗi quyền chỉ dùng cho một việc:

| Quyền | Dùng để làm gì |
| --- | --- |
| `storage` | Lưu trạng thái phòng và tùy chọn trên máy. Không tải gì lên. |
| `offscreen` | Duy trì kết nối peer-to-peer ở nền, và chỉ khi bạn đang trong phòng. |
| `scripting`, `activeTab` | Chèn script đồng bộ vào các trang bạn đã cấp quyền, và đọc địa chỉ trang hiện tại để thành viên có thể nhảy tới. |
| Quyền truy cập trang tùy chọn (`*://*/*`) | Chỉ được xin sau khi bạn bấm **Bật trên mọi trang**. Dùng để tìm trình phát video — gồm cả trình phát nhúng — và điều khiển phát. Tiện ích không đọc hay thu thập nội dung trang. Bạn có thể thu hồi bất cứ lúc nào từ cửa sổ bật lên hoặc phần cài đặt tiện ích của trình duyệt. |

## Quyền riêng tư

Không tài khoản, không theo dõi, không phân tích. Thành viên trong phòng chỉ trao lệnh phát cùng tiêu đề và URL trang hiện tại của host. Không truyền video, âm thanh hay màn hình. Máy chủ signaling chỉ giới thiệu các bên. Xem [chính sách quyền riêng tư](https://github.com/ChuaKhunngan/Palotch/blob/main/PRIVACY.md).

## Nên biết

- Hoạt động với trình phát HTML5 chuẩn, gồm hầu hết trình phát nhúng. Cửa sổ pop-up và một số trình phát được bảo vệ có thể không hỗ trợ.
- Kết nối peer-to-peer có thể thất bại sau một số VPN hoặc mạng công ty/nhà mạng nghiêm ngặt. Phòng miễn phí không chuyển lưu lượng qua máy chủ; phòng Pro có thể dùng relay tạm khi không kết nối trực tiếp được.
- Mỗi người cần có quyền xem hợp pháp đối với video đó.
- Theo host chỉ di chuyển tab của phòng, và chỉ tới các trang http(s) đã được cấp quyền.

## Góp ý

Gặp vấn đề hoặc có đề xuất? Gửi email tới [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com).
