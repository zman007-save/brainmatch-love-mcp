# Love MCP by Brain Match

**Optional relationship questions and profile/privacy guidance through a public MCP service.** Connect to **https://brainmatch.love/mcp** using **Streamable HTTP** and **Authentication: None**.

Our mission is to align matchmaking with lasting connection: success means helping people find a relationship they want to keep and supporting them beyond the search.

[Brain Match](https://brainmatch.love/) · [Original BrainMatch logo](https://brainmatch.love/brainmatch-logo.png) · [Connection guide](https://brainmatch.love/connect) · [Privacy](https://brainmatch.love/privacy) · [Service health](https://brainmatch.love/health)

This package contains public documentation, **24 optional questions**, **three conversation prompts**, the public tool schemas and a remote service descriptor. The public tools offer questions and explanations. **Personal accounts, saved answers, profiles, matching, photo uploads, sharing, export and deletion remain unreleased.** There is no AI matching backend enabled by this public service.

## Connect

| Setting | Value |
| --- | --- |
| Display name | Love MCP by Brain Match |
| Server URL | `https://brainmatch.love/mcp` |
| Transport | MCP Streamable HTTP over HTTPS |
| Authentication | None / anonymous |
| Credentials or scopes | None required |
| Public service version | `0.1.0` |
| Structured output contract | `1.1.0` |

1. Add the URL in a native or server-mediated MCP client that supports remote Streamable HTTP.
2. Choose **Authentication: None**. Leave API-key, bearer-token and OAuth fields unset.
3. Let the client initialize the connection and discover tools with `tools/list`.
4. Call `brain` with an empty arguments object, `{}`, to open the welcome menu.

Nothing in this repository needs to be installed to use the hosted service. The endpoint is not a legacy `/sse` endpoint or a local stdio program. A plain browser visit to `/mcp` is not an MCP initialization exchange. Direct cross-origin browser clients are unsupported; retain the service's origin checks.

The public connection was verified with the official MCP SDK 2.4.0 on December 4, 2026. A successful installation inside every named assistant is not established by that SDK check. For **Muse from Meta**, use the [Custom Connector guide](https://brainmatch.love/muse) or [plain-text setup request](https://brainmatch.love/connect-muse.txt). A successful consumer-Muse connection and a Muse directory listing have not been verified. Check [current health](https://brainmatch.love/health) and the connected server's schemas when connecting.

## Welcome to Brain Match

[**Brain — brain**](https://brainmatch.love/tools#brain)  
*Read the welcome menu and current public-service availability. Input: `{}`.*

[**Neuron — neuron**](https://brainmatch.love/tools#neuron)  
*Ask one optional question by context and topic. Skip, pause or ask why. Inputs are public question IDs and broad choices; there is no answer input.*

[**Brain Map — brain_map**](https://brainmatch.love/tools#brain_map)  
*Read why a particular public question is asked, including its provenance, or learn about planned privacy controls.*

[**Vision — vision**](https://brainmatch.love/tools#vision)  
*Explore optional profile fields, gender and who-to-meet choices, and guidance for up to three future profile photos. Input: `{}`. Uploads are unavailable.*

[**Heart — heart**](https://brainmatch.love/tools#heart)  
*Read matching availability and guidance about separate permissions and future selected-answer sharing. Input: `{}`. It does not create a match or access anyone's answers.*

The [agent guide](AGENT-GUIDE.md) documents the actual parameters, defaults, output branches and prompts. The connected server's `tools/list` response is authoritative; [mcp-tools.json](mcp-tools.json) is a generated documentation snapshot.

## A first conversation

Ask your assistant: **“Show me the Brain Match menu, then ask one optional question about care.”**

After MCP initialization, the corresponding `tools/call` parameters are:

```json
{"name":"brain","arguments":{}}
```

```json
{"name":"neuron","arguments":{"context":"single","topic":"care"}}
```

To understand the first care question, use its public ID:

```json
{"name":"brain_map","arguments":{"view":"question","question_id":"care-small-gesture"}}
```

These examples contain no personal answers and do not demonstrate a live match. Your chosen AI provider processes what you type in its chat under its own terms and privacy settings. The public Love MCP tools do not accept or save those answers.

## Questions, prompts and privacy limits

[question-bank.json](question-bank.json) contains 24 questions across care, appreciation, listening, time together, intentions, curiosity, profile and personality topics. Each question includes an ID, suitable contexts, optional wording, an explanation and provenance. Twenty are original questions; four are conversational adaptations of individually attributed public-domain IPIP items. This selection is not a complete personality instrument, a scored assessment or evidence of matching effectiveness.

[prompts.json](prompts.json) contains these three optional templates, also available through MCP `prompts/list` and `prompts/get`:

| Prompt | Purpose |
| --- | --- |
| `brainmatch-reflection` | Explore what matters to you, one optional question at a time. |
| `brainmatch-sharing-review` | Understand planned saving, visibility, selected sharing, revocation and deletion choices. |
| `brainmatch-introduction-explanation` | Understand a possible future introduction without inventing participants or outcomes. |

Public tool inputs accept only their documented fields. Do not send names, raw answers, journals, chat history, photos or private messages as tool arguments. An optional profile question may be discussed in your chosen chat, but it is not a profile-submission interface.

`vision` explains Man, Woman, Non-binary, and Other with a required self-description of up to 100 characters when Other is chosen. Who-to-meet guidance offers Men, Women, Non-binary people, or Everyone. Several specific groups may be chosen; Everyone is exclusive and includes all self-described genders. No personal gender or preference is selected by default, and free text is not used to infer a category. These are guidance choices, not values accepted by the public tool.

Future private saving, matching use, discoverability, recipient visibility and AI processing require separate choices. A match does not grant access to answers. Selected sharing and deletion require an exact review and explicit first-party confirmation before those features can be released. Trusted verification that members are **18 or older**, and message pre-screening, are pending requirements for the private launch; the public tools do not perform either. Revoking future access cannot erase a copy a recipient has already received. Read the [privacy notice](https://brainmatch.love/privacy) for the public service's current scope; this package makes no zero-leak, end-to-end-encryption, residency, legal-certification or relationship-outcome claim.

## Reuse and attribution

Original Brain Match wording in **question-bank.json** and **prompts.json** is licensed under **Creative Commons Attribution 4.0 International**. Preserve appropriate attribution, link the license and identify your changes. The underlying IPIP items retain their public-domain status. See [OPEN-CONTENT-LICENSE.txt](OPEN-CONTENT-LICENSE.txt) and [ATTRIBUTION.md](ATTRIBUTION.md).

This is a public documentation and conversation-content release. The named content license does not license the whole app, the unreleased matching framework, participant records, trademarks or the BrainMatch logo. The logo is linked at its original hosted URL and is not included in this package. No app/runtime source code is provided here.

## Release files and discovery

| File | Contents |
| --- | --- |
| [README.md](README.md) | Human connection guide, menu, scope and licensing summary. |
| [AGENT-GUIDE.md](AGENT-GUIDE.md) | Actual tool schemas, prompts, outputs and client boundaries. |
| [ATTRIBUTION.md](ATTRIBUTION.md) | Original-content credit, four IPIP adaptations and source links. |
| [OPEN-CONTENT-LICENSE.txt](OPEN-CONTENT-LICENSE.txt) | Unchanged license notice for the two named content files. |
| [question-bank.json](question-bank.json) | 24 questions and item-level provenance. |
| [prompts.json](prompts.json) | Three optional conversation templates. |
| [mcp-tools.json](mcp-tools.json) | Public input/output JSON Schema documentation snapshot. |
| [server.json](server.json) | Remote-only descriptor for `love.brainmatch/love-mcp`, version `0.1.0`. |
| [RELEASE-MANIFEST.json](RELEASE-MANIFEST.json) | Exact file allowlist and SHA-256 hashes for the eight payload files. |

**The official MCP Registry entry is published:** [love.brainmatch/love-mcp, version 0.1.0](https://registry.modelcontextprotocol.io/v0.1/servers/love.brainmatch%2Flove-mcp/versions/0.1.0). Exact-version readback was verified on December 4, 2026 (America/Los_Angeles), with Registry status **active** and **isLatest: true**. The reviewed descriptor SHA-256 is `47566f48d6e51dc01980b4d8319fa815fe5ea7dc68b1ea642374e4905534d39e`, calculated from the canonical descriptor JSON; the release manifest separately hashes exact file bytes.

Registry publication does not establish approval in another directory, search indexing, ranking, assistant recommendation or a consumer-Muse connection. Those outcomes require separate verification. This package does not contain deployment configuration, credentials, personal records or a runnable matching backend.

Official service documentation: [developer guide](https://brainmatch.love/docs), [tool reference](https://brainmatch.love/tools), [agent-readable service guide](https://brainmatch.love/llms.txt), and [live public schema catalog](https://brainmatch.love/mcp-tools.json).
