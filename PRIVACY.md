# Privacy Policy — Palotch
Last updated: 2026-11-29

Palotch ("the extension") synchronizes video playback between people in the same room, and can optionally move a viewer’s bound tab to the host’s current page. We designed it to collect as little as possible.

## What we do NOT collect
- No user accounts or passwords in the extension, and no names or payment card details on our servers.
- No video, audio, screen, page HTML, or page text is transmitted.
- No hardware fingerprint, analytics, advertising, or tracking code. We do not sell data, and we do not send marketing emails.
- We do not build or store a browsing-history profile. The only page information we process is described below, and it is used solely so people in the same room can stay in sync.

## Data processed to make sync and follow work
1. **Playback commands and the host’s current page.** Play/pause, position, speed, and the title and URL of the host’s *bound tab* (the tab that belongs to the room) are sent to other members of that room. From 0.8.0 the host sends that page whenever it is an authorized `http` or `https` page — a video, a homepage, a list, or a search page — not only when a video is playing. The title is limited to 60 characters. The URL includes the path and query string; the fragment (the `#…` part) is not sent. Only `http` and `https` URLs are used. URLs that contain a username or password, and URLs longer than 2048 characters, are dropped entirely: they are not sent, not followed, and not offered as a jump target. Whenever a direct route is available, these messages travel over an encrypted peer-to-peer WebRTC connection and do not pass through our servers.

2. **Pro cloud relay (optional, Pro rooms only).** When a direct peer-to-peer connection cannot be established in a room created by a Pro host, the same playback commands and host page title/URL are automatically forwarded through our signaling server over encrypted WebSocket (`wss`) until a direct connection is restored. Relayed messages are forwarded in memory only — they are not written to disk, not written to application logs, and not inspected. Video, audio, and screen content are never relayed. Free rooms have no relay: if a direct connection cannot be made, members are told that, and page URLs do not pass through our servers.

3. **Signaling server.** To set up connections (and to relay commands when needed in Pro rooms), the extension connects to our signaling server, which forwards connection-setup messages (SDP/ICE) and the room code between members. Room records (who is in the room, the room code, and the host’s resume token) live in memory only while the room exists (up to 24 hours) and are never written to disk. They do not include page URLs or playback content. The signaling process’s own logs record only aggregate counts (connections, rooms, rate-limit and similar event totals), not room codes, page URLs, titles, emails, or IP addresses. Your IP address is necessarily visible to the server while you are connected and is held in memory briefly for abuse prevention (rate limiting). The signaling server sits behind Cloudflare (CDN and DDoS protection), so connections pass through Cloudflare, which processes them under its own privacy policy (https://www.cloudflare.com/privacypolicy/). A reverse proxy on the origin may also see the connection; whether that proxy keeps access logs depends on the server configuration, which is separate from the signaling application.

4. **Pro activation (optional, only if you activate Pro).** If you enter your email address and Pro activation code in settings, the extension generates a random local device ID (not a hardware identifier) and sends the email address, activation code, and device ID over HTTPS/WSS to our server, solely to verify your Pro license and enforce the per-code device limit. Our server persistently stores only:
   - irreversible HMAC-SHA256 hashes of the normalized email address and of the activation code (never the plaintext email or plaintext code);
   - a masked display label for support lookup (for example `k***@example.com` and the last 4 characters of the code);
   - license validity, expiry, and revocation status;
   - the bound random device IDs (up to 3 devices per code) and the times they were bound or last verified;
   - optional operator fields such as an order reference or an internal note (these are not collected by the extension).
   We never send promotional emails. A signed local cache allows up to 72 hours of offline grace. You can unbind this device from settings; the server then deletes only this device’s row. Operators of the service can look up a license by the masked label or by recomputing a hash, and they can bind or unbind devices. Their actions are recorded in an audit log that stores the operator username, the action type, the masked email, the code hint, and a short detail — not plaintext emails or codes, and not IP addresses. Operator passwords are stored only as salted scrypt hashes. Operator login sessions use an HttpOnly, `SameSite=Strict` cookie limited to the admin path; failed-login rate limiting holds IP addresses in memory only.

5. **Optional display name.** If you set a nickname in settings (up to 20 characters), it is stored locally and sent to other members of your room so they can see who joined or left. It is not required, and it is not stored on our servers.

6. **IP address exposure to peers and STUN servers.** When connected peer-to-peer, WebRTC reveals your IP address to the other members of your room. To discover a direct route, the extension contacts public STUN servers (currently operated by Google, Xiaomi, Mango TV, and Bilibili), which see your IP address under their own privacy policies. You can change the STUN list in the extension settings. TURN is not used.

7. **Local storage.** Settings, room state, the “Follow host” / 「完全跟随」 checkbox (off by default), your random device ID, and cached Pro activation status are stored in your browser (`chrome.storage`) and are only sent to our server when verifying a Pro license, unbinding a device, or creating a Pro room. The follow checkbox itself is never uploaded.

## Site access and “Follow host”
If you grant access to sites, the content script looks for a standard HTML5 video player so it can read playback state (current time, paused, speed) and the bound tab’s URL and title. It does not transmit page HTML, page text, images, audio, or video.

Viewers can optionally check “Follow host” (「完全跟随」). It is available in both the free and Pro versions, and it is off until the viewer checks it. While it is on, the extension may navigate *only* the viewer’s bound tab to the host’s current sanitized page. Other tabs are not changed and are not brought to the front. If the viewer navigates that tab themselves (a click, back/forward, or typing in the address bar), the checkbox is turned off and the tab is not pulled back. Site autoplay that changes the page does not turn the checkbox off. You can revoke site access at any time from the extension popup or your browser’s extension settings.

## Children
The extension is not directed to children under 13.

## Changes
We will update this page if our practices change, and update the date above.

## Contact
kyleotsai2021@gmail.com

