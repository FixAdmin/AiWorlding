# Image Generation

The image source profile, Prompt Writer, and model guidance are configured independently of one another.

<a name="section-what-is-image-generation"></a>

## What image generation is

Image generation turns a scene or character description into an image using a separate source profile. That connection can be anything from a local ComfyUI runner to a remote image API while the text model writes dialogue.

Images add atmosphere to the story and do not change world state: a drawn key will not add itself to your inventory.

<a name="section-image-pipeline"></a>

## How an image is created

1. You provide a short intent describing what to draw, such as "an old lighthouse on a rainy night".
2. When Prompt Writer is enabled, a separate model expands the intent and adds style notes from your preset.
3. The source profile sends the finished prompt to your chosen cloud service or local generator.
4. The job card under the reply shows status, the finished illustration, or an error with retry buttons.

Keep in mind that a remote image source and Prompt Writer running through your Tools profile can make separate billed model calls.

<a name="section-image-components"></a>

## Image source, Prompt Writer, and Image Guidance

| Component | What it handles | When off or unconfigured |
| --- | --- | --- |
| Image source | The model and connection that draw the image. | Generation cannot finish without a working source. |
| Prompt Writer | Expands a short intent and adds style from your preset. | In direct mode, the intent is sent as the positive prompt; the preset's prefix, style notes, and negative prompt are not inserted. |
| Image Guidance | Adds hints to the chat request so the model suggests illustrations on its own. | The /imagen command and retries keep working whenever a source is configured. |

These three settings are independent. By default, Prompt Writer is on and Image Guidance is off, though your installation may have different saved values.

<a name="section-image-style-example"></a>

## How style settings shape the prompt

Your intent describes what happens in the frame, while style notes, positive prefix, and negative prompt set a consistent look. You can put "watercolor art, soft light, no text" in a preset once instead of retyping it for every scene. The preset name is only for finding it in the list and is not inserted into the image description.

With Prompt Writer enabled, these fields participate in preparing the prompt. In direct mode they are skipped, so toggling the writer visibly changes the output even on the same source.

How negative prompt is applied depends on the adapter and model. The most reliable way to verify a style is a test generation in your source settings.

<a name="section-image-result-limits"></a>

## What to expect from the result

The generator interprets a prompt differently each time, so running the same text again produces a different pose, lighting, or composition.

If no image builds at all, check the source, endpoint, key, and adapter compatibility. If the drawing itself misses the mark, refine the prompt description or style notes.

Finished images live in chat and in [Prompt Vault](vault.md). To discuss an image with a text model, send it as a [message attachment](attachments.md).

<a name="section-image-launch"></a>

## Request an illustration in chat

For manual generation, enter the `/imagen` command with a brief scene description. Connect an [image source](images.md#section-source) beforehand and wait for the character's current reply to finish.

1. Open the conversation and verify that the variant you want to illustrate is selected on the latest assistant reply.
2. Start typing `/` and choose imagen, or type the command directly.
3. After the command, describe the scene in one or two sentences, for example: `/imagen Stone bridge in rain, warm lantern light, view from the riverbank.`
4. Send the command and watch the job card below the reply.

Keep the description focused on visual details: subjects, lighting, camera angle, and mood. Keys and profiles belong in settings. A command with no text will not start generation; the aliases `/image` and `/img` work as well.

The illustration attaches to the open variant of the latest reply without adding an extra user message to the feed.

When Image Guidance is enabled, the model can also offer an illustration at a fitting point in the scene. The manual `/imagen` command does not need this setting.

<a name="section-source"></a>

## Connect a source

### Image sources

1. Open **Settings → Image generation**, select an existing profile, or click New source.
2. Choose a provider and connection adapter.
3. Select a model from the refreshed catalog or enter its Model ID manually; enter an endpoint if required.
4. Link a saved key if the chosen adapter requires authorization.
5. Set Image format and Test prompt to check generation.

| Field on screen | What it sets |
| --- | --- |
| Provider name | Profile name for telling sources apart in the list. |
| Connection type | Connection adapter: ComfyUI local, Chat image output, OpenAI-compatible images, or A1111 / Forge compatible (when available). |
| Endpoint | Service URL; local adapters can run without entering an address manually. |
| Model | Model from the catalog or a manually entered model ID. |
| API key | Reference to a key in secure storage when the adapter requires credentials and your platform supports key storage. |
| Image format | Fixed aspect ratio; in Auto mode, Prompt Writer picks the dimensions. |
| Test prompt | Sample description for testing the chosen source and format. |

Image profiles and keys are configured separately from chat API profiles, and several local adapters work without a key. If the model and adapter are incompatible, a warning appears beside them: for example, a Gemini image model cannot run through Chat image output, and gpt-image models need a compatible Responses route.

#### Test the profile

Click Connect to verify the connection, then click Send test prompt to run a test generation with the current Model and Image format. The resulting image and its details appear on screen; this test confirms that generation works.

If Connect fails, check Endpoint and API key. If the connection succeeds but no image is created, check the compatibility warning for your model, adapter, and format.

#### Save and delete profiles

The active source selection saves independently, making it easy to maintain separate profiles for different services and models. Where key management is supported, saved keys can be renamed, replaced, or deleted from secure storage.

After confirmation, Delete removes only the app's profile settings, keeping your provider account intact. Switch to another profile before deleting the active source.

#### Configure a ComfyUI workflow

| Field on screen | What it sets |
| --- | --- |
| API workflow JSON | The ComfyUI API workflow graph run by the local server. |
| Slot bindings JSON | Maps app parameters to graph inputs. For example, `{"slot":"positive_prompt","node_id":"3","path":["inputs","text"]}` puts the prompt in `inputs.text` on node `3`. Take the node ID and path from your Workflow JSON. |

These fields appear only for ComfyUI local; other adapters have no shared manual request fields. Verify the JSON syntax and graph node bindings, then run a test generation.

<a name="section-writer"></a>

## Prompt Writer and style presets

### Image Prompt Writer

When Prompt Writer is enabled, your validated intent is first processed through your Tools profile (a separate model profile for tools and summaries) using your style presets. Turning off Prompt Writer sends the description straight to the generator as a positive prompt without calling the Tools profile and without adding the preset's positive prefix, style notes, or negative prompt.

#### Check independent toggles

Prompt Writer works separately from image-generation guidance (off by default) and from the source profile itself. Producing an image always requires a working image generation profile; when Prompt Writer is on, a connected Tools profile is also required.

#### Save the selected mode

Your chosen mode is saved in app settings and applies to subsequent generation runs. If refinement through the Tools profile fails, check that profile or temporarily turn off Prompt Writer to send descriptions directly through a working source profile.

### Prompt Writer Presets

| Field | Role in settings |
| --- | --- |
| Name | Label used to find and select the preset easily. |
| Positive prefix | Style addition placed at the start of the image description. |
| Negative prompt | Details and elements to avoid during generation. |
| Style notes | Additional creator notes on visual style for Prompt Writer. |

1. Create a custom preset from scratch or duplicate an existing one with Clone.
2. Fill in Positive prefix, Negative prompt, and Style notes, then select the preset to make it active.
3. Run a test generation on the active source profile to check the resulting image.

#### Check preset scope

A preset sets only your style preferences and does not override the core Prompt Writer system rules. Selecting a preset does not turn on Prompt Writer, Image Guidance, or a source profile; check those settings separately, and run a test generation in the source settings to verify output.

#### Create, select, and delete presets

A new preset starts with blank fields, Clone duplicates the selected preset, and official presets are read-only. You can select, rename, or delete a custom preset after confirmation; before deleting the active preset, make sure you have copied any edits you still need.

<a name="section-safety-retry"></a>

## Safety retry

In the chat’s technical panel, click the pencil next to **Image generation**. The **Safety retry** switch is next to **Command in history** and is off by default.

If the image generator rejects a request on safety grounds, Prompt Writer can revise its description and try once more. This applies when Prompt Writer wrote the original description. If the second attempt fails, the job card shows the error.

<a name="section-guidance"></a>

## Model guidance and cooldown

### Image-generation guidance

Open **Settings → Image generation** and enable image-generation guidance if you want to pass illustration rules to the model automatically (this setting is off by default).

When guidance is off, the image generator, the manual /imagen command, retries, and regenerate continue working whenever a working source profile is configured.

#### Set the cooldown

Cooldown limits how often guidance appears again after an autonomous image command triggers (default 0; editable even when guidance is off). A positive number sets a pause in turns; manual runs through /imagen ignore this pause.

If the model suggests new illustrations too often, raise the cooldown in small steps. Set it back to 0 to include guidance on every eligible turn.

#### Check the outcome

When no image is generated, inspect your selected source, model-to-adapter compatibility, and the background job status; turning on guidance does not fix connection errors. Use retry on the result card to run a failed generation again.

<a name="section-jobs"></a>

## Jobs, retries, and image versions

Illustrations are generated by a background job directly under the assistant reply. The card displays job status, the final prompt, the finished image, or an error.

*Image generation blocks inside an assistant reply: Generating image state with active preset and cancel above, and the finished image with prompt tooltip, version carousel (2 / 2), and regenerate below.*

| Action | When it appears | What it does |
| --- | --- | --- |
| Cancel | While a job is still running and can be stopped. | Stops the job; the block disappears once cancellation completes. |
| Retry | On an error card. | Retries generation with a newly built prompt. |
| Retry with saved prompt | On an error card when the previous prompt was saved. | Retries generation using the already prepared prompt text. |
| Regenerate | Under a finished image. | Creates a new version for the same reply while keeping past images as versions. |
| Dismiss | On dismissible error cards. | Hides the error banner from the screen without fixing the underlying cause. |

After several successful generations, switch image versions right inside the card independently of text variants. When switching, check which image version and which reply variant are currently open.

Stopping with Cancel does not refund provider charges already spent and does not delete previously finished versions. If you delete a message that still has an active job attached, generation stops.

## See also

- [Prompt Vault](vault.md)
- [Attachments and media](attachments.md)
- [Connecting a Model](api.md)
