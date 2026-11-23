# Privacy Policy — Palotch
Last updated: 2026-11-19

Palotch ("the extension") synchronizes video playback between people in the same room. We designed it to collect as little as possible.

## What we do NOT collect
- No account, name, email or payment information.
- No browsing history, page content, video content, audio or screen.
- No analytics, advertising or tracking code. We do not sell or share data.

## Data processed to make sync work
1. **Playback commands** (play/pause, position, speed, current page URL of the host) are sent directly between room members over an encrypted peer-to-peer WebRTC connection. They do not pass through our servers.
2. **Signaling server**: to set up the connection, the extension connects to our signaling server, which relays connection setup messages (SDP/ICE) and the room code between members. It keeps room data in memory only while the room exists (up to 24 hours) and does not write it to disk. Its logs contain only aggregate counts (number of connections/rooms), not room codes or IP addresses. Your IP address is necessarily visible to the server while connected and is held in memory briefly for abuse prevention (rate limiting). The signaling server sits behind Cloudflare (CDN and DDoS protection), so connections pass through Cloudflare, which processes them under its own privacy policy (https://www.cloudflare.com/privacypolicy/).
3. **IP address exposure to peers and STUN servers**: like all peer-to-peer apps, WebRTC reveals your IP address to the other members of your room. To discover a direct route, the extension contacts public STUN servers (currently operated by Google, Xiaomi, Mango TV and Bilibili), which see your IP address under their own privacy policies. You can change the STUN list in the extension settings.
4. **Local storage**: settings and room state are stored in your browser (chrome.storage) and never uploaded.

## Site access
If you grant access to all sites, the extension only looks for video players on pages you open to control playback. It does not read or transmit page content. You can revoke access at any time from the extension popup or Chrome's extension settings.

## Children
The extension is not directed to children under 13.

## Changes
We will update this page if our practices change, and update the date above.

## Contact
kyleotsai2021@gmail.com

