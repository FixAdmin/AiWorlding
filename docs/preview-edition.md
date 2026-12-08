# Demo vs Full Edition

Both editions read the same library on disk. Demo limits the number of cards and presets and blocks execution for some features.

<a name="section-what-is-preview-edition"></a>

## Demo and Full Edition

Demo and Full Edition read the exact same library on disk. Which cards appear and which actions can run depends on the build you launch; there is no edition switcher in settings.

Demo hides cards and presets beyond its limits without deleting them. When you open Full Edition, all saved items and normal settings come right back into use.

<a name="section-how-to-tell"></a>

## How to tell which edition is running

In Gallery, Demo shows a **DEMO** mark beneath the AIW logo. In **Settings → About**, the label Preview version appears next to the version number. Full Edition shows neither mark.

*In Demo, the Gallery corner displays DEMO beneath the AIW mark.*

Cards and settings lists carry no permanent warning banners. A short notice appears only when you trigger a locked action or hit a limit.

<a name="section-counts"></a>

## Library limits

Full Edition opens your entire library with no limits. Demo keeps up to 10 cards active; the rest remain in storage and reappear in Full Edition. For regular presets, Demo blocks only creating new ones beyond the cap, while existing presets stay visible in the list.

| Item | Demo | Full Edition |
| --- | --- | --- |
| Cards | Up to 10 active cards. You cannot create, import, or duplicate beyond the limit, and hidden cards cannot be opened. Visible cards remain editable. | All library cards are open. |
| Experimental presets | You can add up to five custom presets (Context Pyramid is counted separately). Any presets already saved past five stay listed and can be selected, edited, and deleted. | No five-preset cap. |
| Global Instructions | You can add up to six custom blocks. Any blocks already saved past six stay in the list for selection, editing, and deletion. | No six-block cap. |
| Context Pyramid | Uses the system layout only, without editing. Custom presets cannot be created or applied, even if saved in Full Edition. | Both system and custom layouts are available. |

<a name="section-image-limit"></a>

## Generate images in Demo

Demo saves up to 10 generated images per day. Chat illustrations and preset tests share this limit, and Prompt Writer is available for both. Failed or cancelled jobs don’t count. The limit resets at local midnight. Full Edition has no daily image limit in AIWORLDING.

<a name="section-what-runs"></a>

## Editing without running

Screens for these areas open normally in Demo: you can inspect, edit, and save presets. Context Pyramid is the exception and cannot be edited in Demo. Selecting a preset does not run the feature by itself.

| Section | Demo | Full Edition |
| --- | --- | --- |
| Prompt Router | Routes are never injected into the prompt, whether automatically, via $ in chat, or by model command. | Selected routes are injected into the prompt. |
| Narrative Director | The planner does not build a story arc. Normal chat turns show no extra warning about this. | The planner runs an arc using the active preset. |
| Benchmark Lab | Past datasets and reports open read-only; new runs will not start. | You can launch new comparisons. |
| Continue in new volume | The menu item stays visible, but no new volume is created. Existing volumes open as usual. | Creates a new volume with summary and state. |
| Dynamic Chat Lorebook | Summarization runs, while the Dynamic Lorebook write cycle is skipped even on manual runs. Regular Lorebooks work as usual. | Updates conversation entries after summarization. |
| Neural Skills | The section opens read-only. You cannot create, edit, or use skills. | Skills can be created, edited, and used. |

<a name="section-editors-and-chat"></a>

## Editors, reasoning, and prompts

These panels stay visible on screen, with execution turned off. Demo never deletes data you saved in Full Edition.

| Panel | Demo | Full Edition |
| --- | --- | --- |
| AI editors | The editor chat works, while tools that write to the card or persona are blocked. | Character AI Editor and Persona AI Editor apply changes directly; Reject rolls them back. |
| Reasoning Continuity | The slider is locked to Off; model thoughts are not carried into the next turn. | Off, Last N, and All modes work. |
| Turn Corrections | The toggle is off and locked. Saved modules and entries stay intact, though new corrections do not apply. | Modules run according to their toggles. |
| Prompt Preview | The prompt text stays empty even after Refresh and cache loading, while token counters remain visible. The model still receives the full assembled request and sends work normally. | The full assembled request is visible. |

## See also

- [Feature Availability](availability.md)
- [Character Card](characters.md)
- [Benchmark Lab](benchmarks.md)
- [Prompt Preview](prompt-preview.md)
