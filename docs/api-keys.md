# API keys

OneTap works with no keys at all. Recording, screenshots, the library, vocals, compress
and downloads never ask for one. Keys are only for transcripts, summaries and dictation.

Paste a key in **Settings**. It is stored in Windows Credential Manager. OneTap never
shows it again. **Remove** deletes it. Nothing in this guide asks you to put a key in a
file or in the command line.

Provider limits change. The numbers below are what each provider's own page said when
this guide was written. If a key is rejected or a job says the quota is used up, open
that page again before assuming OneTap is wrong.

## Which key does what

| You want | Provider | Paid? |
|---|---|---|
| A meeting transcript, with speakers | ElevenLabs (default) or Deepgram | Free credit, then paid |
| A summary, title and tags | Claude, or a free account below | Claude is paid. The others are the free or trial plans they publish |
| Dictation into any app | Gemini or Groq | Their free plans |

A Gemini key does not transcribe a meeting. Meeting audio goes to ElevenLabs or
Deepgram. Gemini and Groq hear dictation, and any of the free accounts can write the
summary once a transcript exists.

You can save more than one free account. **Settings → Summary AI → Writes summaries**
picks the one to try first. If that account is out of quota or has no key, OneTap tries
the next and stays on the one that worked.

## Add a free account

1. Create the key on the provider's site (the sections below). Copy it once. Most sites
   show the full key only at that moment.
2. In OneTap, open **Settings → Summary AI → Add a free AI account**.
3. Choose the provider. The model box is filled with the id OneTap expects. Change it
   only if that provider has renamed the model.
4. Paste the key and save.
5. Click **Check**. A failure here is the key, the model id, or the provider's quota,
   not a recording problem.
6. Choose the account under **Writes summaries**.
7. For dictation, open **Voice dictation**, turn it on, and leave **Transcribes with**
   on **Automatic (Gemini first, then Groq)** or pick the account.

## Gemini (summaries and dictation)

Best of the free options for Bangla and for a sentence that mixes Bangla and English.

1. Open [Google AI Studio → API keys](https://aistudio.google.com/apikey) and sign in
   with a Google account.
2. AI Studio creates a project and a key for a new user. Copy that key, or click
   **Create API key** and follow the dialog.
   [Getting started](https://aistudio.google.com/docs/get-started) describes both.
3. Some extra projects, and projects created outside AI Studio, must pass a phone
   check before the free tier works.
   [Project verification](https://aistudio.google.com/docs/verification) is the page
   for that.
4. In OneTap, add a **Gemini** account. Leave the model as `gemini-flash-latest`
   unless you have a reason to pin a specific id. That alias follows Google's current
   Flash model.
5. The free tier does not need a billing account. Daily quotas reset at midnight
   Pacific time. The exact requests-per-minute and requests-per-day depend on the
   model, and Google changes them. Read them in
   [AI Studio](https://aistudio.google.com/usage) or on the
   [rate limits](https://ai.google.dev/gemini-api/docs/rate-limits) page, for the model
   the alias resolved to. OneTap says the same thing next to a Gemini account: a free
   daily limit, resetting at midnight Pacific.

If Flash's free quota is too small for a day of summaries, add a second Gemini account
(another Google account) or a Groq account behind it.

## Groq (summaries and dictation)

Fast. The free plan does not require a card. Dictation on Groq uses
`whisper-large-v3-turbo` no matter which chat model you pick. OneTap's default chat
model is `openai/gpt-oss-120b`.

1. Sign in at [Groq Console](https://console.groq.com/keys).
2. Create an API key, name it `OneTap`, and copy it.
3. In OneTap, add a **Groq** account and paste the key.
4. Read the current caps on [Groq's rate limits](https://console.groq.com/docs/rate-limits)
   page. They are per organization, and any one of them (requests, tokens, or audio
   seconds) can be the one you hit. OneTap's own note: the tokens-per-minute cap is
   low, so a long meeting's summary may move on to the next account. That is expected,
   not a failed recording.

Whisper on Groq is for dictation only. It is not the meeting transcriber.

## OpenRouter (summaries only)

1. Sign in at [OpenRouter keys](https://openrouter.ai/keys) and create a key.
2. In OneTap, add an **OpenRouter** account. The model id must end in `:free`.
   The default is `meta-llama/llama-3.3-70b-instruct:free`. If that id disappears,
   pick another `:free` model from OpenRouter and paste its id into the model box.
3. [OpenRouter's limits](https://openrouter.ai/docs/api_reference/limits) say free-model
   variants (`:free`) allow 20 requests per minute, and 50 requests per day until the
   account has purchased credits. After that purchase the daily free-model cap rises
   (their table says 1,000 a day once at least 10 credits have been bought). A negative
   balance can reject even a `:free` model. Paid model ids are billed. OneTap does not
   stop you from typing one, so keep the `:free` suffix if you want it to stay free.

OpenRouter cannot dictate.

## Cerebras (summaries only)

OneTap lists Cerebras next to the other accounts and describes a generous daily token
allowance. Cerebras's own docs describe something narrower: a free trial, not a
permanent free tier.

[Cerebras rate limits](https://inference-docs.cerebras.ai/support/rate-limits) say a new
account receives $5 of credits after a payment method is added, the credits expire 30
days later, and there is no charge until you buy more. Skipping the payment method
leaves the API inactive. Their free-trial table lists `gpt-oss-120b` (OneTap's default
id for Cerebras) at 5 requests per minute and 1 million tokens per day. When the trial
ends, the key stops until you buy credits.

Add it in OneTap the same way as the others, from
[Cerebras Cloud](https://cloud.cerebras.ai), only if that trial is what you want.
Cerebras cannot dictate.

## Mistral (summaries only)

1. Sign in at [Mistral API keys](https://console.mistral.ai/api-keys) and create a key
   on the free Experiment plan. OneTap's label for this provider is "Free on the
   Experiment plan."
2. Leave the model as `mistral-small-latest` unless you have picked another id.
3. [Mistral's help center](https://help.mistral.ai/en/articles/698531-why-am-i-hitting-api-rate-limits-and-how-do-i-increase-them)
   says Free mode is the default and has the lowest limits, meant for trying the API.
   The current requests-per-second and token caps are on the Limits page in their
   console, not a fixed number this guide should freeze.

Mistral cannot dictate.

## ElevenLabs (meeting transcripts)

Default transcriber. Best Bangla of the two, and it labels speakers.

1. Create an ElevenLabs account.
2. Open the API keys page in the dashboard and create a key.
3. In OneTap, **Settings → Transcripts and summaries → ElevenLabs API key**, paste, save.
4. Leave **Transcription provider** on **ElevenLabs Scribe v2**.

[ElevenLabs' speech-to-text page](https://join.elevenlabs.io/api/speech-to-text) says a
new account gets 10,000 credits and does not need a card. Their page also lists Scribe
v2 speech-to-text at a per-hour price once those credits are gone. Check the dashboard
for what is left. OneTap shows the failure on the recording if the credit is used up;
**Retry** after you add credit or switch to Deepgram.

## Deepgram (meeting transcripts)

The other transcriber. OneTap uses Nova-3.

1. Create an account at [Deepgram](https://console.deepgram.com/api-keys). Their signup
   offers free credit and says no card is required to start.
2. Create an API key and copy it.
3. In OneTap, paste it as the **Deepgram** key and set **Transcription provider** to
   **Deepgram Nova-3**.

[Deepgram's pricing](https://deepgram.com/pricing) says the free credit is $200, does
not expire, and does not need a card. It also lists Nova-3 pre-recorded prices, so you
can see what that credit covers. When it is gone, requests need a paid balance.

## Anthropic Claude (summaries)

The default summary writer, and the paid one. A Claude.ai chat subscription is not an
API key. The key comes from the Claude Console.

1. Sign in at [platform.claude.com](https://platform.claude.com/settings/keys).
2. Open **API keys**, create a key, and copy it. It starts with `sk-ant-` and is shown
   once. [Get your Claude API key](https://platform.claude.com/docs/en/get-api-key)
   is Anthropic's own version of these steps.
3. Buy prepaid credits under Billing. API calls spend those credits.
   [How billing works](https://support.claude.com/en/articles/8977456-how-do-i-pay-for-my-claude-api-usage)
   is the current description: you pay before use, failed requests are not charged,
   and an empty balance stops the API until you add more.
4. In OneTap, paste it as the **Anthropic** key and set **Writes summaries** to
   **Claude**.

If you would rather not pay, add a free account and choose that instead. Claude can
stay in the list with no key; OneTap will not call it.

## A sensible free setup

For meeting notes without a paid summary key:

1. ElevenLabs or Deepgram, so the meeting can be transcribed.
2. One Gemini account, chosen under **Writes summaries**, so the summary is free.
3. One Groq account under it, so a used-up Gemini day still produces a summary, and so
   dictation has a second voice.

Turn **Send new recordings automatically** on. Turn **AI analysis** off on a day you
want nothing uploaded. Jobs wait, they do not fail.

## When a job fails

Open the recording and read the line under the failed step. The usual causes:

| Message | What to do |
|---|---|
| No API key | Paste the key for that provider and click **Retry**. |
| Rejected key | Create a new key and save it over the old one. |
| Quota, 429, or rate limit | Wait for the reset, or add another account and **Retry**. OneTap moves to the next summary account by itself when it can. |
| Offline | **Retry** when the network is back. This does not burn an attempt. |

**Diagnostics** lists every job. **Copy for bug report** copies that list and the
recent log.
