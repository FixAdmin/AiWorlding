# Settings Window

Settings brings together connections, appearance, memory, image generation, experimental presets, and app info. Visible tabs depend on your platform and build capabilities.

<a name="section-settings-overview-concept"></a>

## Scope of settings

The Settings window sets global app options: API profiles, local server, appearance, data directory, Embeddings, memory, image generation, experimental presets, and build info. Shared chat defaults in Chat Settings apply to all conversations, whereas API profiles and diagnostics can be picked per conversation.

Some sections save automatically after a short delay, while others require clicking Connect, Use, or Save, and available tabs depend on your platform and installation capabilities.

<a name="section-settings-overview-open"></a>

## Open the tab you need

Core Settings tabs are API, Server, Appearance, Storage, Embeddings, Smart Context, Image generation, Experimental, and About; in Gallery, catalog tabs may also appear. The Update tab appears only when a new version is detected (opening from an update notification to check or install if your platform supports it), so when no updates are available there may be no permanent Update tab.

Server and Storage always stay in the list, though without desktop capabilities they appear disabled with an explanation nearby. Secret key management is also desktop-only; if a tab is disabled, read the notice beside it, since other sections cannot turn that capability on.

<a name="section-settings-overview-save"></a>

## Saving and switching tabs

Some settings save automatically after a short pause, while others require clicking Connect, Use, or Save. Before closing the window or switching tabs, the app finishes registered pending saves; if a field or action shows an error, fix it first and wait for saving to complete. Background tasks continue running when you close Settings.

<a name="section-settings-overview-mobile"></a>

## Use settings on narrow screens

On phones and narrow screens, the tab list turns into a horizontal bar, while features requiring local files, the network server, or the key vault remain desktop-only.

The built-in Settings assistant button may sit separate from the tab bar; pressing Escape closes the assistant first, then closes the Settings window.

<a name="section-settings-overview-assistant"></a>

## Built-in assistant in Settings

### Settings assistant

Open Settings and click the assistant button at the bottom of the window (on narrow screens it may sit separate from the tab bar). Describe your goal and attach context if needed: the assistant streams replies and reasoning, keeps conversation history, and supports Markdown.

It requires an active, configured model profile. The assistant points you to the right section and does not change settings automatically.

#### Jump to a setting

When a reply includes a button to jump to a global tab, click it: before switching, the app finishes all registered pending Settings saves. Once there, review the fields and confirm changes using that tab's normal action (Save or delayed autosave).

Pressing Escape closes the assistant drawer first if open; pressing Escape again closes the Settings window.

#### Stop or retry a reply

Click Stop during generation to interrupt a reply. If an error occurs, check your active API profile connection and ask again.

## See also

- [Connecting a Model](api.md)
- [Phone and Web Access](mobile.md)
- [Data Storage](settings-storage.md)
- [Updates and About](settings-updates.md)
