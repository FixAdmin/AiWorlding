# Phone and Web Access

The web client connects to the desktop app's server, which is managed on your computer.

<a name="section-what-is-web-client"></a>

## How phone access works

The web client lets you open supported parts of AIWORLDING in a browser on your phone or another device on your network. Chat data, API keys, and server controls always stay on your desktop computer.

Start the server in the desktop app and open the displayed URL or QR code on your phone. Pairing and the whitelist control device access; after some security changes, the server asks for a restart.

*Settings → Server tab in Server Online state: QR code, local URL and one-time pairing PIN, LAN Secure mode selected, and Connected Devices list.*

<a name="section-server"></a>

## Start the server

### Server and device access

1. Open **Settings → Server** in the desktop app.
2. Enter a port from 1024 to 65535 and verify the access mode.
3. Turn on Autostart only if you want the server to start automatically with the app.
4. Click Start and open the displayed LAN URL or QR code on a device on the same network.
5. In secure mode, complete pairing and approve the device.

Values below 1024 show a warning, and numbers above 65535 are rejected. Unless overridden by an installer, defaults are port 5100, LAN paired secure mode, Autostart off, and an empty whitelist.

#### Choose an access mode

| Mode | What changes |
| --- | --- |
| LAN paired secure | Requires device pairing and approval; displays a PIN while the server runs with a whitelist. |
| LAN open | Allows devices on the local network into the web client without secure pairing. |

Whitelist stores allowed IP addresses and devices; it starts empty, so add only devices you recognize. Changing the access mode or whitelist normally requires clicking Restart unless the list notes that the rule applied right away.

#### Manage devices and the log

| Item | How to use it |
| --- | --- |
| First seen / user agent | First connection time and browser info help you recognize the right device. |
| Allowed | Confirms the device already has access. |
| Blocked / token required | Connection is blocked or awaiting secure approval; click the allow button shown. |
| Allow / Add IP or device | Adds a device or address to the Whitelist and grants access to the server. |
| Runtime log | Server event log; clearing the log removes only log entries while leaving chats and files intact. |

If the server fails to start, check the status line and nearby error: usually the issue is an occupied port, access mode, or whitelist rule.

#### If a device cannot connect

- Make sure the server is running and you are opening the exact LAN URL displayed on your phone.
- Verify that both devices are on the same reachable network.
- Check the access mode, PIN, pairing status, and Whitelist entries.
- Replace an invalid port and restart the server so new rules apply.

On Windows, enabling local network access for the first time requests administrator rights. Until confirmed, the server runs locally on the computer; after approval and a restart, network access opens up. If Windows treats your home Wi-Fi as Public, switch its network profile to Private and restart the server.

<a name="section-security"></a>

## Allowed devices

In secure mode, device pairing and the whitelist govern access. Some security changes take effect after restarting the server—watch the notice next to the start button.

<a name="section-reading-space"></a>

## Hiding the top bar on a phone

To keep the top bar from taking up screen space while reading on a phone, you can hide it. In an open [chat](chat.md#section-header-strip), swipe up directly on the header to tuck it away so the conversation fills the freed space; tap the very top edge of the screen or pull down from it to bring the header back.

In [Gallery](gallery.md#section-browse) and [Prompt Vault](vault.md), the top bar hides on its own as you scroll down and reappears as soon as you scroll slightly up or return to the top of the page.

<a name="section-limits"></a>

## What stays desktop-only

Server administration, saved API keys, storage cleanup, and Benchmark Lab stay on your desktop computer. The web client opens only features that run in a browser.

<a name="section-connection"></a>

## If the page will not connect

- Check that the server in the desktop app is running.
- Open the exact LAN IP URL shown by the app.
- Verify the access mode, pairing status, and whitelist.
- Make sure your browser is not clearing authorization data.
- If a specific screen fails to open, check whether it is supported in the web client.

## See also

- [Quick Start](start.md)
- [Chat and messages](chat.md)
- [Feature Availability](availability.md)
- [Diagnostics](diagnostics.md)
- [Connecting a Model](api.md)
