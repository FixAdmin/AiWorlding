# Troubleshooting

Start by checking the specific chat, active model, and error message. Change one condition per step.

<a name="section-how-to-read-problems"></a>

## How to separate root causes

A single symptom often has several possible causes. Did a character forget a fact? That detail might never have reached the prompt, clashed with another instruction, or simply been skipped by the model. Did an illustration fail to appear? The issue could be the connection, an incompatible adapter, or a failed job.

Start with the exact error message and inspect the assembled request. Change settings one at a time so you know which fix worked and avoid extra paid requests.

<a name="section-problem-examples"></a>

## Common scenarios

| Observation | Possible cause | What to check |
| --- | --- | --- |
| Connect succeeded, but no image generates | Chat connections and image sources are tested separately. | Check the image source profile, model, adapter, and test generation. |
| The model misses a Lorebook fact | The entry exists in the library but did not make it into the request. | Check card links, activation mode, token budget, and Prompt Preview. |
| An older chat still uses the previous player name | The chosen persona sticks to each chat even after you change the default persona. | Check the persona selector in that chat's header. |
| The judge ended with an error | A candidate reply may have generated cleanly while failure happened during evaluation. | Check the failure stage and pair details in Benchmark Lab. |
| A background job is still running after closing the window | Closing a panel or settings window does not cancel an active job. | Check the job card and click Cancel. |

Before changing settings, note three things: what action you triggered, what you expected to happen, and what happened instead.

<a name="section-no-response"></a>

## The model is not responding

- Check which API profile and model are currently selected.
- Verify the connection with Connect, check your key, and inspect the provider response.
- Make sure the model is available and supports this request type.
- Save the error code and send status.

A long pause before text appears can happen while the model runs internal reasoning. Timeouts cap wait time without speeding up responses, and retrying may bill another request.

<a name="section-forgot"></a>

## The model forgot a fact

1. Open **Prompt Preview** and confirm whether the fact is in the assembled request.
2. Verify the active character and persona in the chat header.
3. Check Lorebook links on the character and the entry's activation mode.
4. Inspect Smart Context status and token budgets.
5. For semantic search, verify the embeddings model and index.

Do not raise every limit at once before seeing where the fact dropped out.

<a name="section-wrong-persona"></a>

## The wrong persona is active

Open the persona selector in that chat's header. Every selection (including no persona) sticks to that conversation, and changing the default persona does not alter it.

<a name="section-media"></a>

## The model cannot see an image

Attach the image in the message composer and make sure the selected model supports vision. Images merely displayed in earlier messages are not included in new model requests.

<a name="section-next"></a>

## Save diagnostic details

If the issue keeps happening, gather [diagnostic materials](diagnostics.md) and make sure no secret keys are inside.

## See also

- [Diagnostics](diagnostics.md)
- [Prompt Preview](prompt-preview.md)
- [Connecting a Model](api.md)
