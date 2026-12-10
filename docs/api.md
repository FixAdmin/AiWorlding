# Connecting a Model

An API profile saves your access settings and selected model. Create separate profiles for different tasks and services.

<a name="section-what-is-api-profile"></a>

## Model, provider, and connection profile

The model writes the reply, the provider gives access to it through a cloud service or a server on your computer, and an API profile stores the provider, endpoint, key, and model together.

Creating separate profiles for different tasks keeps setups tidy. Your main dialogue can use one model while background summaries and utility tasks run on a faster, cheaper one. Switching profiles affects future requests only; existing chat messages stay unchanged.

Support for images, tool calling, and reasoning depends on the chosen model and provider. External services bill requests under their own pricing rules.

<a name="section-create-profile"></a>

## Create a connection profile

### API profiles

Open **Settings → API**. Search filters profiles by name, provider, model, and server URL. Click a card to make it active, or select **New Profile** to set up a separate connection for another model or task.

Unless the installer created a different starter profile, OpenRouter is already listed with the app's managed endpoint and no model or key selected. Pick a model and test the connection before chatting.

*Example Main profile: OpenRouter provider, openai/gpt-4.1 model, and the Connect button.*

#### Fill in the connection fields

| Field | What it sets |
| --- | --- |
| Name | Display name of the card in the profile list so it is easy to find. |
| Provider | The service or compatible server handling requests; determines the model catalog and visible fields. |
| Model | A model from the refreshable catalog, or an exact manual Model ID if your model is missing from the list. |
| Endpoint | API URL for most providers; for OpenRouter, the app manages the endpoint automatically. |
| API Key | A link to a saved key in secure storage when the provider requires authentication. |
| Show / Hide | Reveals or masks the key text on screen without changing the saved record. |

Clicking Connect tests the provider, endpoint, model, and key, then reports Connected, Degraded, or Failed along with latency or a key hint. A successful Connect check verifies access to the model itself; check image, tool, or reasoning support with your provider separately.

#### Scope and what gets saved

Profiles apply app-wide: the active profile handles general actions and any chat without its own assignment. In Chat Settings, you can assign one profile to chat replies and another to tools and summaries, so changing the global active profile switches only tasks without a dedicated selection.

Delete Profile removes the profile configuration from the app after confirmation while leaving your provider account untouched. Before deleting, make sure the profile is not assigned in chat or tools settings.

#### If the connection fails

- Verify the server endpoint, selected model, and API key if required.
- Confirm the saved key is linked to this specific profile.
- For a local server, check that it is running and reachable at that URL.
- Read the error message under Connect, fix the highlighted field, and test again.

<a name="section-credentials"></a>

## API keys

Paste your secret into the API Key field. You can rename, replace, or delete a saved key; keys live in your OS secure storage when your platform provides it. In the browser version, manage keys on the host computer.

> **Protect your key**
>
> Never paste an API key into chat messages, character card fields, screenshots, or diagnostic reports.

<a name="section-model-choice"></a>

## Pick the right model

### Providers and models

In **Settings → API**, you can pick OpenRouter, OpenAI, xAI, Google, Anthropic, Ollama, or Custom. Ollama fits a compatible local server, while Custom lets you point to any compatible endpoint not listed directly.

Key requirements and available models vary by provider. If the model you want is missing, refresh the catalog after setting the provider and credentials, or enter the ID manually.

#### Refresh or enter a model

1. Pick a provider and fill in the required profile fields.
2. Open the Model dropdown, search for your model, and select it.
3. If the model is not in the catalog, switch to manual Model ID entry and paste the exact identifier from your provider's docs.
4. Click Connect to confirm the request goes through.

Manual entry accepts any string, though the provider will reject requests if the ID is wrong, unavailable on your account, or incompatible with that endpoint format.

#### Keys and endpoints

For OpenRouter, the app manages the endpoint automatically so you do not enter one. For other providers and local servers, match the endpoint and API path to the service documentation and never put a secret key into the URL field or plain text fields.

#### Fix catalog loading errors

If the model list fails to load, check the endpoint, key, and service availability, then refresh the catalog. If you already know the exact Model ID, enter it manually and verify the profile with Connect.

### OpenRouter routing

1. Set the profile provider to OpenRouter and enter a model ID formatted as author/model.
2. Open the OpenRouter provider routing list and refresh it if routes have not loaded yet.
3. Leave Automatic routing selected to let OpenRouter choose, or search and pick a specific endpoint.

Route search filters entries by name, tag, and endpoint details; loading the list requires a valid model ID.

#### What the choice changes

Automatic mode leaves provider selection to OpenRouter, whereas choosing a tag pins the profile to that serving endpoint. Pinning locks the route, though it does not guarantee lower cost, higher speed, or prompt caching.

> **A route may not fit a new model**
>
> Available endpoints depend on the model ID. If a saved route stops working after you switch models, pick Automatic routing or another matching endpoint.

#### Save and verify the route

The chosen route is saved with the profile. Whenever you change models, refresh the route list and run Connect again because the previous tag may not exist for the new model.

If the route list fails to load, check the model ID, key, and connection to OpenRouter; while the catalog is unavailable, keep Automatic selected or retry later.

<a name="section-advanced"></a>

## Endpoint and extra fields

### Advanced API fields

| Setting | When to use |
| --- | --- |
| Custom request fields | A top-level JSON object containing extra parameters not shown in the standard profile form. |

For **Custom**, enter the base URL of an OpenAI-compatible server, for example `http://127.0.0.1:8045/v1`. Use your server’s address and port. If it requires a key, enter it under **API key**. AIWORLDING sends it in the `Authorization: Bearer …` header. **Custom request fields** accepts extra JSON parameters supported by your server. Custom request fields validates syntax and type: anything other than a JSON object will not save. Parameter support depends on the server, so unknown fields may be ignored or rejected.

#### When to adjust advanced fields

1. Add only the JSON object fields documented by your endpoint in Custom request fields.
2. Save the profile and verify it with Connect and a test request.
3. If the provider returns an error, remove the extra key or fix its value and test again.

Context Pyramid sets block order and message roles for character chat.

<a name="section-connection-errors"></a>

## If the connection fails

Verify the server endpoint, API key, exact model name, and the error text returned by the provider.

Save the error code for [diagnostics](diagnostics.md) and change one setting at a time so you can pinpoint the cause.

## See also

- [Quick Start](start.md)
- [Embeddings](embeddings.md)
- [Image Generation](images.md)
