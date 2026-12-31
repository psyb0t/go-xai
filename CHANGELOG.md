# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.3.2, 2026-12-31

- The doc comments on `ChatRequest.MinP` and `ModelRequest.MinP` now say that when a model has a default `min_p`, requests that omit it or send a lower value are sampled at that default. Without a model default, min-p sampling stays disabled when unset.
- No field, method or type changed.

## v0.3.1, 2026-12-29

- Added `ChatRequest.MinP` (`*float32`, JSON `min_p`). Min-p sampling excludes tokens whose probability is below `min_p` times the probability of the most likely token. It is disabled when unset.
- The upstream spec version is unknown for this regeneration.

## v0.3.0, 2026-12-22

- `ModelInputContentItem2.ImageUrl`: changed from `string` to `*string` and now serializes as `image_url,omitempty`. Callers that assign or read it as a string must change their code.
- `ModelInputContentItem2` and its `FileId` and `ImageUrl` doc comments now say an image input sets either `image_url` or `file_id`. `ImageUrl` accepts a public URL or a base64 data URL, and `FileId` is the ID of an image uploaded through the Files API.
- The upstream spec version is unknown for this regeneration.

## v0.2.6, 2026-12-17

- Regenerated the generated code (1 file changed, 60 insertions(+), 1 deletion(-)).
- `CompactionOutputItem.Type`: changed from string to CompactionOutputItem_Type.
- `CompactionOutputItem`: old is comparable, new is not.
- `CompactionOutputItemType0`: added.
- `CompactionOutputItemType0Compaction`: added.
- `CompactionOutputItem_Type`: added.

## v0.2.5, 2026-12-11

- The `go` line in `go.mod` moves from 1.26.11 to 1.26.12, so building the module needs Go 1.26.12 or newer. Go 1.26.11 ships standard library vulnerabilities, including GO-2026-7049 in `net/http`, that govulncheck reported.
- `Dockerfile.dev` now uses `golang:1.26.12-trixie` at its new digest, and the agent skill setup reference names Go 1.26.12.
- No field, method or type changed.

## v0.2.4, 2026-11-20

- The `go` line in `go.mod` moves from 1.26.10 to 1.26.11, so building the module needs Go 1.26.11 or newer. Go 1.26.10 ships a `net/http` vulnerability (GO-2026-6859) that govulncheck reported.
- `Dockerfile.dev` now uses `golang:1.26.11-trixie` at its new digest, and the agent skill setup reference names Go 1.26.11.
- No field, method or type changed.

## v0.2.3, 2026-10-28

- Added `IncompleteDetails3` with a `Reason` field of the new type `IncompleteDetails3Reason`. `IncompleteDetails3ReasonContentFilter` ("content_filter") is its only value, and `IncompleteDetails3Reason.Valid` returns true for it.
- Added the `IncompleteDetails` union accessors `AsIncompleteDetails3`, `FromIncompleteDetails3` and `MergeIncompleteDetails3`.
- The upstream spec version is unknown for this regeneration.

## v0.2.2, 2026-10-27

- Added `GuidelineBehaviorAllow` ("allow"). `GuidelineBehavior` now has `allow` and `decline`, and `GuidelineBehavior.Valid` returns true for "allow".
- Added `GuidelineCategoryCyber` ("cyber"). `GuidelineCategory.Valid` returns true for "cyber".
- `Guideline` doc comment now says `nsfw`, `violence` and `profanity` accept `decline`, and `cyber` accepts `allow`.
- The upstream spec version is unknown for this regeneration.

## v0.2.1, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.2.0, 2026-10-23

- Removed the `GuidelineBehaviorOfferSupport` constant. `GuidelineBehavior` now has only `GuidelineBehaviorDecline`, and `GuidelineBehavior.Valid` returns false for "offer_support".
- Removed the `GuidelineCategoryIllicit`, `GuidelineCategorySelfHarm` and `GuidelineCategorySexual` constants. `GuidelineCategory.Valid` returns false for "illicit", "self_harm" and "sexual".
- Added `GuidelineCategoryNsfw` ("nsfw"). `GuidelineCategory` is now `nsfw`, `profanity` and `violence`.
- `Guideline` doc comment now says every category accepts `decline`.
- The upstream spec version is unknown for this regeneration.

## v0.1.5, 2026-10-22

- `ImageOutput.UploadUrls` doc comment now says Azure Blob SAS URLs also get an `x-ms-blob-type: BlockBlob` header on the PUT.
- `VideoOutput.UploadUrl` doc comment now says the URL can be an S3, GCS or Azure Blob SAS URL, and that the PUT sends `Content-Type: video/mp4` plus `x-ms-blob-type: BlockBlob` for Azure Blob Storage hosts.
- `ModelResponse.Temperature` doc comment now says the value is echoed from the request or is the model's default, and that a sent value above 1 is echoed but sampled as 1.
- `ModelResponse.TopP` doc comment now says the value is echoed from the request or is the model's default, and that a higher sent value is sampled as that default.
- No field, method or type changed. The generated client changes are comment-only.

## v0.1.4, 2026-10-21

- `ChatRequest.Guidelines` and `ModelRequest.Guidelines` doc comments now say a request whose guidelines cannot be applied, for example on a multi-agent model or with `stop`, fails with 400.
- `ChatRequest.Temperature`, `MessageRequest.Temperature` and `ModelRequest.Temperature` doc comments now say values above 1 are sampled at 1.
- `ChatRequest.TopP`, `MessageRequest.TopP` and `ModelRequest.TopP` doc comments now say values above the model's default top_p, 0.95 for Grok models, are sampled at that default.
- The `go` line in `go.mod` moves from 1.26.9 to 1.26.10, so building the module needs Go 1.26.10 or newer. Go 1.26.9 ships a `crypto/x509` vulnerability (GO-2026-6809) that govulncheck reported.
- `Dockerfile.dev` and the agent skill setup reference now name Go 1.26.10.
- No field, method or type changed. The generated client changes are comment-only.

## v0.1.3, 2026-10-17

- `ChatRequest.Tools` and `MessageRequest.Tools` doc comments now say the API accepts up to 1000 functions, up from 350.
- `ModelRequest.Tools` and `ModelResponse.Tools` doc comments now say the API accepts up to 1000 tools, up from 350.
- No field, method or type changed. This is a comment-only update to the generated client.

## v0.1.2, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.1, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.0, 2026-10-16

- Added `xai`, a REST client generated with oapi-codegen from xAI's OpenAPI document (xAI's REST API, spec version 1.0.0, OpenAPI 3.1.0, from docs.x.ai). It covers all 39 paths: chat completions, the Responses API, messages, legacy completions, embeddings, tokenization, image and video generation, files, skills, document search, models and API key info.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- `make generate` downloads the current spec from docs.x.ai and regenerates the client. The spec is not committed.
- Added the `go-xai` agent skill: `claude plugin install go-xai@psyb0t` (Claude Code), `codex plugin add go-xai@psyb0t` (Codex), `openclaw skills install @psyb0t/go-xai` (ClawHub).
