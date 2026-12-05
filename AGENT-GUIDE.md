# Love MCP by Brain Match: agent guide

This document describes **public guidance only**. Service version: **0.1.0**. Structured output contract: **1.1.0**. Catalog format version: **1.0.0**. Question-bank version: **2026-12-04.3**. Prompt-package version: **2026-12-04.1**. These version numbers describe different artifacts and are not interchangeable.

## Connect and discover

Use **https://brainmatch.love/mcp** with MCP **Streamable HTTP over HTTPS**. Authentication is **None**. The public connection requires no account, API key, bearer token, OAuth client ID, client secret or scopes.

Use the host application's native or server-mediated remote MCP support. Let a compatible client SDK perform initialization and protocol negotiation, then call `tools/list` and `prompts/list`. Follow the returned schemas. The service uses JSON response mode; it does not offer a stdio executable or legacy `/sse` connection through this package. A direct HTTP GET is not a substitute for MCP initialization.

The server's runtime `tools/list` response is authoritative. The bundled [mcp-tools.json](mcp-tools.json) and [live public catalog](https://brainmatch.love/mcp-tools.json) document inputs, output branches and annotations. They are site-specific documentation snapshots, not a new MCP discovery standard or proof of Registry publication. [server.json](server.json) is the remote registration descriptor; it is not a client configuration format.

The separate [official Registry record for love.brainmatch/love-mcp version 0.1.0](https://registry.modelcontextprotocol.io/v0.1/servers/love.brainmatch%2Flove-mcp/versions/0.1.0) was verified active, with `isLatest: true`, on December 4, 2026 (America/Los_Angeles). Registry publication identifies the public remote service; it does not prove a named client's successful connection, directory approval elsewhere or any private matching capability.

### Supported-client and origin boundary

The official MCP SDK 2.4.0 public connection was verified on December 4, 2026. That evidence does not establish a successful installation in consumer Muse or every other assistant. The [Muse guide](https://brainmatch.love/muse) describes a proposed Custom Connector setup; client connection, directory submission and directory approval are separate outcomes.

Production requests target the canonical HTTPS origin, `https://brainmatch.love`. If a request carries an `Origin` header, the production service requires that exact origin. Requests without an Origin header are suitable for native/server-mediated clients; direct cross-origin browser clients are unsupported. Use a supported client rather than weakening server checks or forging browser origins. A 403 can indicate the host/origin boundary and does not imply that an anonymous endpoint needs a token.

MCP POST bodies must be JSON with `Content-Type: application/json` and fit within **64 KiB**. Let the SDK manage protocol headers and initialization. Request limits can return 429 with `Retry-After`; honor the supplied delay. A 503 can mean unavailable service controls. Check [health](https://brainmatch.love/health), preserve the sanitized status/error, and avoid repeated automatic probes. Personal-account routes are unavailable; they are not a sign-in alternative.

## Input schemas

All five tools use strict object inputs with **`additionalProperties: false`**. Unknown input fields are rejected. There is no public `answer`, `profile`, `recipient`, photo, journal or chat-history input.

| Tool | Allowed parameters | Defaults and limits |
| --- | --- | --- |
| `brain` | Empty object `{}`. | No parameters. |
| `neuron` | `context`, `topic`, `answered_ids`, `skipped_ids`. | Optional fields; defaults below. Each ID array has at most 24 items, drawn from the exact public question-ID enumeration. |
| `brain_map` | `view`, optional `question_id`. | `view` defaults to `privacy`. `view: "question"` requires a public question ID to return an explanation. |
| `vision` | Empty object `{}`. | No photo or personal-profile input. |
| `heart` | Empty object `{}`. | No account, matching or sharing input. |

### Neuron

| Parameter | Permitted values | Default |
| --- | --- | --- |
| `context` | `single`, `new_connection`, `couple` | `single` |
| `topic` | `all`, `care`, `appreciation`, `listening`, `time_together`, `intentions`, `curiosity`, `profile`, `personality` | `all` |
| `answered_ids` | Array of public IDs from [question-bank.json](question-bank.json); maximum 24. | `[]` |
| `skipped_ids` | Array of public IDs from [question-bank.json](question-bank.json); maximum 24. | `[]` |

The tool selects the first remaining question for the selected context and topic after excluding supplied IDs. It asks one question at a time. Supplying an ID does not transmit an answer, save a profile or establish permission for any private action. Keep question history in the host/client as needed; it is passed explicitly with each call. Do not turn an answer into a question-ID string.

Example `tools/call` parameters after initialization:

```json
{"name":"neuron","arguments":{"context":"single","topic":"all","answered_ids":[],"skipped_ids":["care-small-gesture"]}}
```

If the person wants to pause, stop requesting questions. If they want another question, include the previous public ID in `skipped_ids`. Do not label a skipped question as an inferred trait or an answer.

### Brain Map

For general control guidance:

```json
{"name":"brain_map","arguments":{"view":"privacy"}}
```

For a question explanation:

```json
{"name":"brain_map","arguments":{"view":"question","question_id":"care-small-gesture"}}
```

`view: "question"` without `question_id` returns an application error with code `question_id_required`. An unrecognized ID fails input validation. Explanations describe purpose and provenance, not an assessment of the person.

### Brain, Vision and Heart

```json
{"name":"brain","arguments":{}}
```

```json
{"name":"vision","arguments":{}}
```

```json
{"name":"heart","arguments":{}}
```

`brain` returns **Welcome to Brain Match**, a five-tool menu and service availability. Its human-readable menu uses linked bold tool names with italic explanations.

`vision` returns optional profile guidance and `maximum_profile_photos: 3`, with `uploads_enabled: false`. Guidance includes name, pronouns, gender, who to meet, education/college, height and unit, beliefs, hobbies, languages, work or creative interests, pets, relationship intentions/arrangement and family hopes. These are descriptions of choices; the tool does not collect their values.

Gender guidance uses `man`, `woman`, `non_binary`, or `other`. Only Other requires a typed self-description, at most 100 characters. Who-to-meet guidance uses `men`, `women`, `non_binary`, or the exclusive choice `everyone`. Multiple narrower choices are allowed. Everyone includes all self-described genders, including Other. No identity or preference has a default. Skipping never means Everyone, and custom text never establishes another gender category. Photo guidance does not authorize image analysis, identification or trait inference.

`heart` returns guidance about future matching and permissions. `ai_matching_enabled` and `matching_grants_answer_access` are false. It cannot create an introduction, reveal another person's answers, or confirm a share. Treat the explanation of future controls as requirements for unreleased functionality.

## Output contracts and failures

Use the returned `structuredContent` and its declared `outputSchema`, then present the result accurately. Successful public responses carry these common fields:

```json
{
  "contract_version": "1.1.0",
  "tool": "<the tool actually called>",
  "status": "<the returned status>",
  "action_performed": false,
  "matching_released": false,
  "private_account_access": false
}
```

This is a contract illustration, not a tool response to copy or a live result. The complete per-tool required fields are in [mcp-tools.json](mcp-tools.json).

| Tool | Successful status branches | Meaning |
| --- | --- | --- |
| `brain` | `public_information_only` | Menu and availability. |
| `neuron` | `question_available`, `questions_exhausted` | One question with purpose/provenance, or no remaining question for the selected filters/history. |
| `brain_map` | `public_information_only`, `question_explanation` | Control guidance or explanation of a public question. |
| `vision` | `guidance_only` | Optional profile/photo guidance. |
| `heart` | `guidance_only` | Matching availability and permission guidance. |

`questions_exhausted` is a normal result: `question_id` and `question` are null, and `complete` is true for that selection. It does not mean a profile or assessment is complete. Offer to pause or choose another topic if the person wants to continue.

Application-error responses set `isError: true` and use a structured `status: "error"` branch with a code and message. Malformed requests and input-schema violations can use SDK/protocol error handling instead. Check both the transport/protocol result and the tool result before claiming success. A successful guidance call never confirms saving, sharing, deletion, account creation or matching.

The published annotations are `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, and `openWorldHint: false`. These describe the current tools; they do not grant permission for a different action.

## Prompt interface

Discover with MCP `prompts/list`. The three prompts take **no arguments**. Retrieve by name using `prompts/get`; each returns one user-role text message. Full text is in [prompts.json](prompts.json).

| Name | Title |
| --- | --- |
| `brainmatch-reflection` | Explore what matters to you |
| `brainmatch-sharing-review` | Understand the sharing choices |
| `brainmatch-introduction-explanation` | Understand a thoughtful introduction |

Example `prompts/get` parameters:

```json
{"name":"brainmatch-reflection"}
```

Prompt text is optional conversation guidance, not authorization to send personal data, save a profile, share content or perform deletion. The public service offers no personal-record resource capability.

## Privacy and honest representation

Ask one optional question at a time and make skipping, pausing and asking why easy. Brain-related tool names are metaphors, not neuroscience claims. The questions and four adapted IPIP items are not a validated personality scale, diagnosis, compatibility score or prediction of relationship success.

The person's chosen AI provider processes what they type in its chat under its own terms and settings. The public MCP tools accept only their documented public identifiers and choices; they do not accept personal answers or access chat history. Keep private material out of tool arguments and public repository issues. The [privacy notice](https://brainmatch.love/privacy) describes the service's current boundary.

Private accounts, answer storage, matching, uploads, sharing, revocation, export and deletion are unreleased. Trusted verification that members are 18 or older and message pre-screening are pending requirements for private launch; the current public tools perform neither. Future matching use, discovery, recipient visibility and AI processing are separate permissions. A match never grants answer access. Any future selected-content share or deletion must have an exact first-party review and explicit confirmation; model text, silence or a link visit cannot serve as that confirmation. Explain revocation limits without promising removal of copies already received.

Use illustrations only when clearly identified as illustrations. Do not invent members, matches, profile records, testimonial outcomes, completed private actions or guaranteed relationship benefits. A template, successful SDK call, registration descriptor or search result does not establish a client installation, directory approval or matching outcome.

## Sources and release integrity

Service references: [connection guide](https://brainmatch.love/connect), [developer documentation](https://brainmatch.love/docs), [tool reference](https://brainmatch.love/tools), [live schemas](https://brainmatch.love/mcp-tools.json), [question provenance](https://brainmatch.love/question-bank.json), [prompts](https://brainmatch.love/prompts.json), [privacy](https://brainmatch.love/privacy), and [current health](https://brainmatch.love/health).

Content sources: [IPIP permission statement](https://ipip.ori.org/newPermission.htm), [IPIP Big-Five Factor Markers](https://ipip.ori.org/newBigFive5broadKey.htm), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and [license legal code](https://creativecommons.org/licenses/by/4.0/legalcode). Attribution and the four adapted items are documented in [ATTRIBUTION.md](ATTRIBUTION.md).

[RELEASE-MANIFEST.json](RELEASE-MANIFEST.json) lists the exact nine release files and hashes the eight payload files. The manifest does not hash itself; record its SHA-256 separately when reviewing a release. Hashes identify file bytes, not legal approval, security certification, Registry publication or a live-service result. Refresh the manifest whenever a payload file changes.
