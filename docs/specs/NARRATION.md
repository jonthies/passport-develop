# Spec (draft): Article narration with ElevenLabs

> **Status:** Draft v0.1 for discussion. Nothing here is built yet.
> **Repos touched:** `atomic` (one new native action plus two small ones),
> `passport-actions` (a package, blueprints and a recipe), `atomic-application` and
> `atomic-member` (later phases).
> **Read first:** `atomic/docs/WORKFLOW.md` (the distribution trigger, native actions,
> secrets) and `atomic/docs/DISTRO.md` (workflow-defined channels, the
> `publish`/`republish`/`delete` lifecycle).
> When this spec is accepted it should move into `atomic/docs/` (or be folded into WORKFLOW.md and DISTRO.md).

---

## 1. Goal

Turn a Passport article into a spoken-audio file with an ElevenLabs voice. That
voice can be a premade voice or a clone of the publication's own writer or host.
The audio is then made available in three places:

1. **On the article.** A player in the member app, gated by the same entitlements as the article.
2. **In a private podcast feed.** The existing `podcast` channel, so a paid
   subscriber gets a "listen to every article" feed.
3. **On outside platforms.** The existing Spotify channel (`spotify/create-episode`) and anything else that takes an MP3.

This is what BeyondWords sells. Its voice tech is ElevenLabs as well, and the parts it adds
(text cleanup, publish automation, player, feeds, gating) are things Passport already has or can build here.

### Non-goals (v1)

- **Creating voice clones inside Passport.** Cloning, including ElevenLabs' consent
  checks for its higher-quality "professional" clones (the speaker reads a
  verification prompt), happens in the **ElevenLabs dashboard**. Passport only
  ever refers to a `voice_id`. That leaves consent and verification with
  ElevenLabs, where it is already built, and keeps us from running a voice-cloning
  upload service. Revisit only if customers ask for it.
- **Multi-voice dialogue, music beds, or ads inserted into the audio.**
- **Live streaming audio to the member app.** Audio is generated once per article version, not per listen.
- **Any provider other than ElevenLabs.** The action is designed so a second provider (e.g. OpenAI) can be added later; see §5.1.

---

## 2. How it maps onto what already exists

The workflow engine already has nearly every piece, and the Spotify package already does something very similar:

| Need | Existing mechanism | Gap |
|---|---|---|
| "Narrate this article" as something an editor can do | **Workflow-defined distribution channel** (`on: distribution:`) adds `narration` to the article's **Add Distribution** menu. Publishing to it runs the workflow on the work queue (`distributionPublishHandler` → `DistributionPublish`), so multi-minute generation does not hold up an HTTP request. | none |
| Regenerate on edit / clean up on delete | `trigger.action` = `publish` / `republish` / `delete` | none |
| ElevenLabs API key | Instance `secrets` table + `${{ secrets.ELEVENLABS_API_KEY }}` / `ActionContext.Secret` | none |
| Outbound host control | `WorkflowAllowedHosts` (fail-closed); the blueprint installer adds hosts | must cover `api.elevenlabs.io` |
| Load the article / rendered body | `distribution.get`, `distribution.render`, `article.get` | none |
| **Call the API and save the MP3 as an asset** | `http.post` + `asset.create` | **Can't be done safely today — see §3** |
| Attach the audio to the article | `distribution.update` (context) | **No `article.update` action** (needed for the member-app player) |
| Cleanup on delete | — | **No `asset.delete` action** |
| Feed + Spotify | `distribution.create` (channel `podcast` / `spotify`, `asset_id`) | none |
| Admin link / status | `context.channel_link`, status-workflow contract (DISTRO.md "Destination status") | none |
| Install it as one unit | `passport-actions/packages/<name>/package.yml` + guided installer | none |

So this is mostly **one new native action plus a package**, built the same way as Spotify.

---

## 3. Why the audio generation has to be a native action

There are three ways to do it with the workflow engine; only one works:

**(a) A recipe (`includes:`) using `http.post` → `asset.create`.**
- `http.*` reads the whole response into memory (`io.ReadAll`), and `parseHTTPBody`
  turns anything that isn't JSON into a Go `string`. That string becomes
  `steps.<id>.outputs.body`, which is **stored in the run output**, masked, and shown in the admin run detail.
  A 10-minute MP3 is about 9.6 MB of binary sitting in `workflow_runs.output`. Bad.
- `asset.create` takes either `url` (a server-side GET, which can't carry
  ElevenLabs' POST body or `xi-api-key` header) or a `payload` string. A binary string
  could technically get through `cast.ToString`, but it can't survive being stored as JSON, and the size problem remains.
- ElevenLabs' `/with-timestamps` variant returns base64 inside JSON. That avoids the
  binary problem but makes the stored output even bigger (about 13 MB).
- Long articles need splitting into chunks and joining the audio back together (§5.3). A recipe can't do that.

**(b) A JavaScript `uses:` action.** It can call ElevenLabs, but it **has no way to
write a file into Passport**. `PASSPORT_CONTEXT` carries only ids, no API token,
and there is no "this file becomes an asset" output convention. It is also capped at a 5-minute
timeout and 512 MB of memory by default, and its network traffic isn't covered by `WorkflowAllowedHosts`.

**(c) A native Go action. ✅ Recommended.** `ActionContext` already provides
`Secret(name)`, an `HTTPClient`, and `Atomic.AssetCreate`, whose `Payload io.Reader`
can stream straight onto the asset volume or S3 (multipart). The audio never
passes through the expression engine or the run record.

> **Alternative considered:** general-purpose building blocks (`asset.create` gains a
> `request: {method, headers, body}` source, plus a new `asset.concat`) composed in a recipe.
> They're reusable for other vendors, but they move the chunking and stitching logic into YAML, where it's
> fragile, and they still need a text-chunking expression function. Not worth it for v1. The native action below is
> written against a small provider interface, so this decision can be revisited.

---

## 4. Architecture

```mermaid
sequenceDiagram
    autonumber
    participant Ed as Editor (admin)
    participant D as DistributionPublish (work queue)
    participant W as narration workflow
    participant S as speech.synthesize (native)
    participant EL as ElevenLabs API
    participant V as Asset volume (S3/local)
    participant DB as MySQL

    Ed->>D: Add Distribution → "Audio Narration" → Publish
    D->>W: run (trigger.action = publish | republish | delete)
    W->>DB: distribution.get / article.get
    W->>S: text = article HTML, voice_id, model_id
    S->>S: HTML → speakable text, hash, split into chunks
    alt hash matches the existing narration
        S-->>W: reuse existing asset (no API spend)
    else new / changed text
        loop each chunk
            S->>EL: POST /v1/text-to-speech/{voice_id} (stream)
            EL-->>S: MP3 bytes → temp file
        end
        S->>S: join MP3s, compute duration
        S->>V: AssetCreate(Payload = file, audio/mpeg)
    end
    S-->>W: {asset_id, duration, characters, text_hash}
    W->>DB: article.update metadata.narration
    W->>DB: distribution.update context {asset_id, text_hash, channel_link}
    opt podcast / Spotify follow-on
        W->>DB: distribution.create(channel=podcast|spotify, asset_id, article_id)
    end
```

### Ways to start a narration

1. **By hand, per article.** An editor adds an *Audio Narration* distribution in the article editor. This is the v1 default.
2. **Automatically.** A companion event workflow on `distribution.published`, filtered
   to the channel(s) that mean "the article went live" (e.g. `email` or `rss`), runs
   `distribution.create(channel: narration, article_id: …)`. There is **no
   `article.published` event** today, so piggybacking on the first distribution is the only hook.
   (Adding `article.published` to the event catalog and `passport-actions/schemas` is a reasonable extra.)
3. **Manually, from workflows/API.** Run the workflow directly for backfills (a `foreach` over recent articles).

---

## 5. Backend (`atomic`)

### 5.1 New native action: `speech.synthesize`

Lives in `pkg/atomic/workflow_actions_speech.go`, with the provider code in `pkg/speech/elevenlabs`.

```go
// pkg/speech — provider abstraction (ElevenLabs only in v1)
type Provider interface {
    Name() string
    MaxChars(model string) int                                   // per-request limit (provider table, overridable)
    Synthesize(ctx context.Context, req ChunkRequest, w io.Writer) (ChunkResult, error)
}
type ChunkRequest struct {
    VoiceID, ModelID, LanguageCode, OutputFormat string
    Text, PreviousText, NextText                 string   // continuity hints
    PreviousRequestIDs                           []string // ElevenLabs request stitching
    VoiceSettings                                map[string]any
    PronunciationDictionaries                    []DictLocator
}
type ChunkResult struct{ RequestID string; Characters int }
```

**Inputs**

| Input | Type | Default | Notes |
|---|---|---|---|
| `provider` | text | `elevenlabs` | enum; only `elevenlabs` in v1 |
| `api_key` | expression | — | Usually `${{ secrets.ELEVENLABS_API_KEY }}`. Composed in place, never written to output. |
| `voice_id` | text | — | **required** |
| `model_id` | text | `eleven_multilingual_v2` | e.g. `eleven_v3`, `eleven_flash_v2_5` |
| `html` \| `text` | expression | — | exactly one. `html` goes through the normalizer (§5.2). |
| `title` | text | — | optional spoken lead-in ("{title}. By {author}.") |
| `intro` / `outro` | text | — | optional fixed spoken text (e.g. "This article was narrated by AI.") |
| `language_code` | text | article language | |
| `output_format` | text | `mp3_44100_128` | MP3 only in v1 (podcast feeds and Spotify both take MP3) |
| `voice_settings` | json | provider default | `stability`, `similarity_boost`, `style`, `use_speaker_boost`, `speed` |
| `pronunciation_dictionaries` | list | `[]` | `[{id, version_id}]` ElevenLabs dictionary locators |
| `skip_selectors` | list | see §5.2 | CSS selectors left out of narration |
| `max_chars` | number | provider/model limit × 0.9 | chunk size cap |
| `reuse_hash` | text | — | if equal to the computed `text_hash` and `reuse_asset_id` still exists → no API call |
| `reuse_asset_id` | text | — | |
| `filename` | text | `narration-<article_id>-<hash8>.mp3` | |
| `public` | boolean | `false` | Private by default, so it is gated like the article |
| `categories` | list | article's categories | Asset categories, for entitlement gating (open question Q3) |
| `metadata` | json | — | merged into asset metadata |

**Outputs**: `asset` (object), `asset_id`, `duration_seconds`, `characters`,
`chunks`, `text_hash` (sha256 of normalized text + voice_id + model_id + voice_settings),
`request_ids` (list), `reused` (bool). **Never the audio, and never the key.**

**Behavior**

1. Fetch the key: the input, or the fallback `ac.Secret("ELEVENLABS_API_KEY")`.
2. Normalize the text (§5.2), add the title/intro/outro, and compute `text_hash`. If `reuse_hash ==
   text_hash` and the asset still exists, return early with `reused: true`.
3. Split into chunks at paragraph boundaries, then sentence boundaries, keeping each under `max_chars`.
4. For each chunk: `POST https://api.elevenlabs.io/v1/text-to-speech/{voice_id}/stream?output_format=…`
   with the `xi-api-key` header. Pass `previous_request_ids` (up to 3) / `previous_text` /
   `next_text` for smooth transitions between chunks (**check the exact parameter names and whether they're supported for each model before building**).
   Stream the response to a temp file. Read `request-id` from the response headers.
   Retry 429/5xx with backoff, honoring `Retry-After`. Classify errors: 401 or 403 →
   `invalid` ("check ELEVENLABS_API_KEY"), 404 voice → `not_found`, 422 → `invalid`,
   and quota-exceeded (402/429 with a quota body) → `invalid` with a clear message.
5. Join the chunks into one MP3: drop the ID3v2 tag and Xing/Info frame on every chunk after the first, then append
   the frames. Compute the duration by counting frames. `mp3_44100_128` is CBR, so
   `bytes*8/128000` is an acceptable fallback.
6. `AssetCreate{Payload: file, Size, MimeType: "audio/mpeg", Type: audio,
   ContentDuration, Public, Categories, Metadata{narration:{article_id, voice_id,
   model_id, text_hash, characters, request_ids}}, Multipart: size>threshold}`.
7. Enforce `WorkflowAllowedHosts` for `api.elevenlabs.io` using the same check `http.*` uses, so it stays fail-closed.
8. Log one line per chunk (characters, request id, bytes, elapsed). Never log text bodies at info level.

**Limits and guardrails**

- An instance option **`SpeechPolicy`**, protected and read-only like `WorkflowPolicy`:
  `{ "max_chars_per_run": 100000, "max_chars_per_day": 1000000 }`. This caps runaway spend from a
  loop or a backfill. Characters used are tallied per instance per day in Redis.
- Bounded concurrency: reuse the per-instance action semaphore pattern (default 2 concurrent syntheses).
- No default step timeout for native actions today, so the action sets its own: 30 seconds per chunk plus 2× the chunk's expected
  length, and 20 minutes overall. A step's `timeout:` overrides that.
- **To confirm:** the job lease/heartbeat for the `distribution` job type tolerates a
  20-minute publish.

**Per-request character limits** (ElevenLabs docs and help center, Nov 2026; moderate confidence, so the code keeps them in a table that can be overridden):
`eleven_multilingual_v2` 10,000 · `eleven_v3` 5,000 (one older page says 3,000) ·
`eleven_flash_v2_5` 40,000. A 1,500-word article is about 9,000 characters, about 10 minutes of audio,
and about 9.6 MB at 128 kbps. That fits in **one request** on v2, so chunking only matters for long features.

### 5.2 HTML → speakable text

The goal is to say what a listener needs and skip what's only for the eye. Built on `html2text`/`bluemonday`, which are already dependencies:

- **Leave out** (default `skip_selectors`): `figure`, `figcaption`, `aside`, `nav`,
  `script`, `style`, `pre`, `code`, `table`, `iframe`, `.no-audio`,
  `[data-narration="skip"]`, and Passport dynamic blocks/paywall markers. Editors can
  add `data-narration="skip"` to anything.
- **Change**: headings become their own paragraphs followed by a pause; list items become separate sentences;
  `blockquote` gets "Quote: … End quote." (optional); links keep only their visible text; footnote
  markers are dropped; images are dropped (optionally their alt text with `data-narration="alt"`).
- **Cleanup in code**: collapse whitespace, fix smart quotes and dashes, read out URLs by domain only.
- **Not in v1:** an LLM pass that expands acronyms and rewrites numbers and units. BeyondWords
  sells this, so it's a real feature, but it is a separate optional step
  (`uses: actions/ai-inference` already exists as a blueprint, or a Claude recipe). The
  pronunciation dictionaries above handle names and recurring terms without needing a model.

Unit test against real article HTML from the testdata repo (`atomic-testdata`).

### 5.3 Small companion actions

| Action | Purpose | Notes |
|---|---|---|
| `article.update` | **Metadata-only** merge: `article_id`, `metadata` (deep-merge), optional `unset` keys. | Deliberately not a full article editor. Runs under silent mode like every action. |
| `asset.delete` | Delete an asset by id. | Needed for the channel's `delete` action and for replacing audio on republish. Refuse if the asset is referenced by a **live** (`success`) distribution other than the caller's? (Q5) |

Both get `Schema()` entries (so they appear in `GET /workflows/actions` and the admin's visual
editor), docs rows in WORKFLOW.md's native-action table, and swagger updates if any
REST shape changes. None is expected; these are workflow-only.

### 5.4 Where the narration lives

Narration data is kept in three places, and each place has one owner:

| Where | Contents | Who reads it |
|---|---|---|
| `asset.metadata.narration` | article_id, voice/model, text_hash, characters, request_ids | debugging, reuse check |
| `article.metadata.narration` | `{asset_id, duration_seconds, voice_label, text_hash, distribution_id, generated_at}` | **member app player**, admin article page |
| `distribution.context` | `asset_id`, `text_hash`, `channel_link`, follow-on `podcast_distribution_id` / `spotify_distribution_id` | the channel workflow's own lifecycle |

`article.metadata.narration` is the only contract the frontends depend on. Document it in
`atomic/docs/` and in the swagger `Article.metadata` description.

---

## 6. `passport-actions`: the `elevenlabs` package

```
packages/elevenlabs/package.yml
blueprints/elevenlabs/narrate-article/      (blueprint.yml, README.md)   ← the channel
blueprints/elevenlabs/auto-narrate/         (blueprint.yml, README.md)   ← optional event hook
blueprints/elevenlabs/list-voices/          (blueprint.yml, README.md)   ← manual helper
recipes/elevenlabs/voices-list/recipe.yml                                ← http.get /v1/voices
recipes/elevenlabs/usage-get/recipe.yml                                  ← http.get /v1/user/subscription (credits left)
```

### 6.1 `package.yml`

```yaml
name: elevenlabs
label: ElevenLabs Narration
icon: https://cdn.jsdelivr.net/npm/@mdi/svg@7.4.47/svg/account-voice.svg
category: integrations
description: |
  Narrates articles into audio with an ElevenLabs voice: a premade voice, or a
  clone of your own writer/host created (and consent-verified) in the
  ElevenLabs dashboard. Adds an "Audio Narration" distribution channel to the
  article editor; publishing it generates an MP3, attaches it to the article
  for the member-app player, and can optionally publish it to your podcast
  feed and/or Spotify.

  Shared prerequisites: an ELEVENLABS_API_KEY workflow secret and a voice id
  (run "List ElevenLabs voices" after installing to find it).
  api.elevenlabs.io must be on the instance's http allowlist (the installer
  offers it).
blueprints:
  - elevenlabs/narrate-article
  - elevenlabs/auto-narrate
  - elevenlabs/list-voices
```

> **Installer caveat:** hosts are detected from the literal `http.*` URLs in blueprints and recipes.
> `speech.synthesize` is native, so the host has to be *discoverable*. Either
> (a) the `voices-list` recipe's literal `https://api.elevenlabs.io/v1/voices` already
> puts it in the package's detected set (true, because `list-voices` is in the package), or
> (b) implement the "optional `hosts:` manifest field" that `packages/README.md` already
> anticipates. Do (a) now and (b) when we next touch the installer.

### 6.2 `blueprints/elevenlabs/narrate-article/blueprint.yml` (the channel)

```yaml
name: Audio Narration (ElevenLabs)
icon: https://cdn.jsdelivr.net/npm/@mdi/svg@7.4.47/svg/account-voice.svg
category: content
description: |
  Adds an "Audio Narration" distribution channel. Publishing it narrates the
  article with ElevenLabs, stores the MP3 as a private asset gated like the
  article, records it on the article for the member-app player, and
  optionally creates podcast / Spotify distributions from it. Republish
  regenerates only if the narrated text changed; delete removes the audio.
inputs: &inputs
  voice_id:
    label: Voice ID
    description: ElevenLabs voice id (premade or your own clone)
    type: string
    required: true
    default: ""
  model_id:
    label: Model
    type: string
    default: eleven_multilingual_v2
    enum: [eleven_multilingual_v2, eleven_v3, eleven_flash_v2_5]
  intro:
    label: Spoken intro
    hint: e.g. "This article is narrated by an AI version of Jane Doe's voice."
    type: string
    default: ""
  podcast_audience_id:
    label: Also publish to podcast audience
    description: Leave empty to skip creating a podcast distribution.
    type: string
    default: ""
  spotify:
    label: Also publish to Spotify
    description: Requires the Spotify package to be installed.
    type: bool
    default: false
  spotify_audience_id:
    type: string
    default: ""
definition:
  name: Audio Narration (ElevenLabs)
  version: 1
  on:
    - distribution:
        channel: narration
        label: Audio Narration
        mode: broadcast
        content_type: text          # no body editor needed; content comes from the article
        requires_audience: false
  inputs: *inputs
  steps:
    - id: load
      action: distribution.get
      with: { distribution_id: ${{ trigger.distribution_id }} }

    # ---------------- delete ----------------
    - id: teardown
      if: ${{ trigger.action == "delete" }}
      then:
        - id: rm-asset
          if: ${{ !empty(steps.load.outputs.distribution.context?.asset_id) }}
          action: asset.delete
          continue-on-error: true
          with: { asset_id: ${{ steps.load.outputs.distribution.context.asset_id }} }
        - id: clear-article
          action: article.update
          with:
            article_id: ${{ steps.load.outputs.distribution.article_id }}
            unset: [narration]
        - id: done
          action: workflow.exit
          with: { reason: narration removed }

    # ---------------- publish / republish ----------------
    - id: guard
      if: ${{ empty(steps.load.outputs.distribution.article_id) }}
      then:
        - id: no-article
          action: workflow.exit      # TODO(Q1): fail instead, so the admin sees an error?
          with: { reason: narration needs an article }

    - id: article
      action: article.get
      with: { article_id: ${{ steps.load.outputs.distribution.article_id }} }

    - id: speak
      action: speech.synthesize
      timeout: 20m
      with:
        provider: elevenlabs
        api_key: ${{ secrets.ELEVENLABS_API_KEY }}
        voice_id: ${{ inputs.voice_id }}
        model_id: ${{ inputs.model_id }}
        title: ${{ steps.article.outputs.article.title }}
        intro: ${{ inputs.intro }}
        html: ${{ steps.article.outputs.article.body }}
        language_code: ${{ steps.article.outputs.article.language }}
        reuse_hash: ${{ steps.load.outputs.distribution.context?.text_hash ?? "" }}
        reuse_asset_id: ${{ steps.load.outputs.distribution.context?.asset_id ?? "" }}
        categories: ${{ map(steps.article.outputs.article.categories ?? [], .category_id) }}

    - id: link
      action: asset.get
      with: { asset_id: ${{ steps.speak.outputs.asset_id }}, link: true }
      continue-on-error: true        # link is cosmetic (admin "Open" button)

    - id: attach
      action: article.update
      with:
        article_id: ${{ steps.article.outputs.article.id }}
        metadata:
          narration:
            asset_id: ${{ steps.speak.outputs.asset_id }}
            duration_seconds: ${{ steps.speak.outputs.duration_seconds }}
            text_hash: ${{ steps.speak.outputs.text_hash }}
            distribution_id: ${{ trigger.distribution_id }}
            generated_at: ${{ now() }}

    # Replace: remove the previous audio only after the new one is attached.
    - id: drop-old
      if: >-
        ${{ !steps.speak.outputs.reused
        && !empty(steps.load.outputs.distribution.context?.asset_id)
        && steps.load.outputs.distribution.context.asset_id != steps.speak.outputs.asset_id }}
      action: asset.delete
      continue-on-error: true
      with: { asset_id: ${{ steps.load.outputs.distribution.context.asset_id }} }

    - id: podcast
      if: ${{ trigger.action == "publish" && inputs.podcast_audience_id != "" }}
      action: distribution.create
      with:
        channel: podcast
        article_id: ${{ steps.article.outputs.article.id }}
        audience_id: ${{ inputs.podcast_audience_id }}
        asset_id: ${{ steps.speak.outputs.asset_id }}
        status: scheduled
        scheduled_at: ${{ now() }}

    - id: spotify
      if: ${{ trigger.action == "publish" && inputs.spotify }}
      action: distribution.create
      with:
        channel: spotify
        article_id: ${{ steps.article.outputs.article.id }}
        audience_id: ${{ inputs.spotify_audience_id }}
        asset_id: ${{ steps.speak.outputs.asset_id }}
        status: scheduled
        scheduled_at: ${{ now() }}

    - id: record
      action: distribution.update
      with:
        distribution_id: ${{ trigger.distribution_id }}
        context:
          asset_id: ${{ steps.speak.outputs.asset_id }}
          text_hash: ${{ steps.speak.outputs.text_hash }}
          characters: ${{ steps.speak.outputs.characters }}
          duration_seconds: ${{ steps.speak.outputs.duration_seconds }}
          channel_link: ${{ steps.link.outputs.asset?.link ?? "" }}
          podcast_distribution_id: ${{ steps.podcast.outputs?.id ?? steps.load.outputs.distribution.context?.podcast_distribution_id ?? "" }}
          spotify_distribution_id: ${{ steps.spotify.outputs?.id ?? steps.load.outputs.distribution.context?.spotify_distribution_id ?? "" }}
```

Expression details (`?.`, `??`, `map(..., .field)`) follow the patterns already used in
`spotify/create-episode` and WORKFLOW.md. Check them against the real `expr` engine when
building the blueprint.

### 6.3 `auto-narrate` (optional)

```yaml
on:
  - event: distribution.published
    if: body.channel == "email"          # input-driven in the real blueprint
steps:
  - id: src
    action: distribution.get
    with: { distribution_id: ${{ trigger.body.distribution_id }} }
  - id: skip
    if: ${{ empty(steps.src.outputs.distribution.article_id) }}
    then: [{ id: x, action: workflow.exit }]
  # TODO(Q2): need an "already narrated?" check — article.get → metadata.narration
  - id: narrate
    action: distribution.create
    with:
      channel: narration
      article_id: ${{ steps.src.outputs.distribution.article_id }}
      status: scheduled
      scheduled_at: ${{ now() }}
```

### 6.4 `list-voices` (manual helper)

A manual workflow: `includes: recipes/elevenlabs/voices-list` → `set-output voices:
[{voice_id, name, category, labels}]`. The admin copies the id into the channel's
`voice_id` input. In phase 3 the admin gets a voice picker (§7) and this helper becomes optional.

---

## 7. Frontends

### Admin (`atomic-application`). Phase 1 needs no admin code changes.

- Phase 1: the channel shows up in **Add Distribution** automatically, and the context's `channel_link`
  gives an "Open" link. Installation goes through the existing package installer.
- Phase 3:
  - On the article page, a narration card: player, duration, voice, **Regenerate** (= republish) and
    **Remove** (= delete distribution).
  - A voice picker that calls `list-voices` with `POST /workflows/{id}/run`.
  - Usage and credits left, from the `usage-get` recipe.
  - All API calls go through `AtomicAPI.js` hooks, never raw `fetch`.

### Member (`atomic-member`). Phase 2.

- Article view: if `article.metadata.narration.asset_id` is present and the member can
  read the article, show an `<audio>` player. Its URL comes from the asset endpoint with the member's
  token (private asset, entitlements apply). Remember playback position locally.
- Check `swagger:treeshake` keeps the asset route. Run `yarn build` and `yarn lint` to check (per CLAUDE.md, don't run `yarn start`).

---

## 8. Phases

| Phase | Scope | Repos |
|---|---|---|
| **0. Spike (1–2 days)** | Go test harness: real article HTML → normalizer → ElevenLabs → stitched MP3 on local volume. Confirm the per-request limits, the stitching parameter names, MP3 joining, and duration accuracy. Listen to the result. | atomic |
| **1. Backend + package** | `speech.synthesize`, `article.update` (metadata), `asset.delete`, `SpeechPolicy`; docs (WORKFLOW.md action table, DISTRO.md channel example); `elevenlabs` package with `narrate-article` + `list-voices` + recipes. | atomic, passport-actions |
| **2. Member player** | Article audio player from `metadata.narration`. | atomic-member |
| **3. Admin polish + automation** | Narration card, voice picker, usage; `auto-narrate`; optional `article.published` event. | atomic-application, atomic, passport-actions |
| **4. Quality** | Optional LLM text-prep step; pronunciation-dictionary management; word timestamps (`/with-timestamps`) for highlight-as-you-listen. | all |

---

## 9. Risks

| Risk | Mitigation |
|---|---|
| **Using someone's voice without permission.** A cloned voice of a staff member is fine with written consent. A public figure's voice is a legal risk (Tennessee ELVIS Act 2024, state right-of-publicity laws). | Cloning happens in ElevenLabs (its terms and professional-clone verification apply). The package README tells operators to get written consent. The spoken `intro` can say the voice is AI-generated. |
| **Runaway cost** from loops, backfills, or republishing after every typo fix. | `SpeechPolicy` daily/run caps; `text_hash` reuse; republish regenerates only on a real text change. |
| **Audio quality on long pieces** (tone drifting between chunks, odd seams). | Request stitching + `previous_text`/`next_text`; chunk at paragraph boundaries; test in Phase 0. |
| **Mispronounced names and jargon.** | Pronunciation dictionaries (v1 input); the LLM text-prep pass (Phase 4). |
| **Storage growth.** About 1 MB per minute of audio. | Replace (not accumulate) on republish; `asset.delete` on teardown. |
| **Narration leaks past the paywall.** | Private asset + article categories on the asset (Q3); podcast feed links are signed with feed tokens as they are today. |
| **The narration channel shows a pointless body editor.** | `content_type: text`, `requires_audience: false`; if the admin still renders a body box, add a channel-def flag `article_only: true` (Q4). |

---

## 10. Open questions

1. **Q1.** If the narration channel is published without an article, should it fail loudly or allow a free-form body? (The draft exits.)
2. **Q2.** For auto-narrate, how do we avoid duplicates: one narration distribution per article,
   enforced by checking `article.metadata.narration.distribution_id`?
3. **Q3.** Does setting `Categories` on an asset actually gate member access to it the way an article's categories do?
   Check `asset.go` / the asset read path. If not, gate the player on article access and sign the
   URL on demand.
4. **Q4.** Does the admin **Add Distribution** form handle a generic custom channel that
   needs an article but no body? It may need a new `DistributionChannelDef` hint.
5. **Q5.** `asset.delete` safety: should it refuse to delete an asset that is the enclosure of
   a live podcast or Spotify distribution? If not, republishing with new audio has to update downstream
   distributions too (republish podcast → new feed item enclosure; republish Spotify → `update-episode`).
   The draft leaves downstream distributions pointing at the **old** asset. Decide: chain republishes, or
   keep old assets until the downstream ones are republished.
6. **Q6.** Voice per article: allow a distribution-level `voice_id` override (e.g. each
   author's own cloned voice) through distribution `settings`, falling back to the workflow input?
   That probably means a per-author voice map input (`{author_email: voice_id}`).
7. **Q7.** Which ElevenLabs plan and API tier do we expect customers to bring? Each customer uses their own key
   (the draft assumes this), versus a Passport-managed key with usage passed through for billing.
8. **Q8.** Should `speech.synthesize` live in core, or behind a build tag / feature option
   (`WorkflowNativeActions` allowlist), since it's the first vendor-specific native action?

---

## 11. References

- `atomic/docs/WORKFLOW.md`: Distribution trigger, Native actions, Secrets & host allowlist, Blueprints & installer
- `atomic/docs/DISTRO.md`: Workflow-defined channels, Destination status
- `passport-actions/blueprints/spotify/create-episode`: the reference channel implementation
- `passport-actions/packages/README.md`: package manifest format
- `atomic/pkg/atomic/workflow_actions_builtin.go` (`asset.create`), `workflow_actions_http.go` (`parseHTTPBody`, allowlist), `workflow_action.go` (`ActionContext`)
- ElevenLabs: [TTS capabilities](https://elevenlabs.io/docs/overview/capabilities/text-to-speech) ·
  [character limits](https://help.elevenlabs.io/hc/en-us/articles/13298164480913-What-s-the-maximum-amount-of-characters-and-text-I-can-generate) ·
  [streaming/batching integration guide](https://elevenlabs.io/blog/text-to-speech-api-integration) ·
  [Instant voice cloning API](https://elevenlabs.io/docs/api-reference/voices/ivc/create) ·
  [Professional voice cloning](https://elevenlabs.io/docs/eleven-api/guides/how-to/voices/professional-voice-cloning) ·
  [Pronunciation dictionaries](https://elevenlabs.io/docs/eleven-api/guides/how-to/text-to-speech/pronunciation-dictionaries)
- BeyondWords: [voice cloning is ElevenLabs-powered](https://docs.beyondwords.io/docs-and-guides/voices/voice-cloning)
