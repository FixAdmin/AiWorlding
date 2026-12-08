# Feature Availability

What each feature needs to run: a toggle, a connected model, or a built index. Also lists hidden sections.

<a name="section-availability-meaning"></a>

## What feature availability means

Every feature has three readiness levels: the section opens, its toggle is on, and all prerequisites are met. That is why the Scenario Presets library opens even when planning is off, while an enabled module still will not run without a model or index. Some features run on desktop only and are unavailable in the web client.

Labels saying "by default" describe a fresh install; your own settings may differ. Check the current state at the right level: global settings, the character card, or the active chat.

For example, image generation still works with a configured source even when Image Guidance is off. Always check dependencies between modules separately.

<a name="section-available"></a>

## Main sections

Gallery, chat, character cards, personas, Lorebooks, Prompt Router, Prompt Vault, and settings all work in the app. Benchmark Lab runs on desktop.

| Feature | Requirements |
| --- | --- |
| Reply generation | A configured API profile and a compatible model. |
| Semantic retrieval | A ready embeddings model and a built index. |
| Image generation | A working image source profile and model. |
| Mobile web access | The desktop server running and incoming connections allowed. |

<a name="section-opt-in"></a>

## Default state

| Setting | Initial state |
| --- | --- |
| Narrative Director | Global setting, Enabled for this chat, and Auto Plan are on. Planning starts once a working API profile is available. |
| Dynamic Chat Lorebook | In Full, the default limit for automatic updates after a chapter summary is 5. Set it to 0 to stop updates. |
| Image Guidance | Off; these are hints for the model in chat, while image generation itself works without them. |
| Benchmark request capture | Off; once enabled, it records new chat requests only. |

<a name="section-platforms"></a>

## Desktop and web client

Server controls, secret keys, and storage paths must be managed in the desktop app. Some operations are restricted in the browser. See [Phone and web access](mobile.md) for details.

<a name="section-preview-build"></a>

## Demo vs Full Edition

Limits in the preview build are covered in [Demo vs Full Edition](preview-edition.md).

<a name="section-not-current"></a>

## Hidden and unavailable sections

Worlds is hidden in Gallery. Studio is archived, and Workspace is not ready yet. Full database-and-chat bundle export to .aiw, cloud sync, and third-party plugin installation are not supported.

## See also

- [Phone and Web Access](mobile.md)
- [Benchmark Lab](benchmarks.md)
- [Image Generation](images.md)
- [Demo vs Full Edition](preview-edition.md)
