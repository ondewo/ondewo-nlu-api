# Release History

*****************

## Release ONDEWO NLU API 7.9.0

### New Features

* [[OND211-2522]](https://ondewo.atlassian.net/browse/OND211-2522) `session.proto`: Runs of LLM agent teams (AI Teams), so a client can list the earlier turns a team answered and replay each one on the team configuration it ran with. The `Sessions` service gains `ListLlmAgentTeamRuns` (`GET /v2/{parent=projects/*/agent}/llmagentteamruns`), which lists the runs of an agent newest first, and `GetLlmAgentTeamConfigSnapshot` (`GET /v2/{parent=projects/*/agent}/llmagentteamconfigsnapshots/{config_hash}`), which returns the configuration of a run by its hash. A run is the new read-only `LlmAgentTeamRun` resource (`projects/<project_uuid>/agent/sessions/<session_uuid>/llmagentteamruns/<run_uuid>`), written by the server when the turn's session step is stored, or on its own for a turn that raised an error before its step was stored, and deleted with its step or its session. It carries `llm_agent_team_run_session_id`, `llm_agent_team_run_session_step_id` (where a replay starts; empty for such a failed turn), `llm_agent_team_run_ccai_service_name`, `llm_agent_team_run_ccai_service_display_name`, `llm_agent_team_run_language_code`, `llm_agent_team_run_start_time`, `llm_agent_team_run_duration_in_s`, `llm_agent_team_run_status`, `llm_agent_team_run_node_run_count`, `llm_agent_team_run_user_query_text` (redacted, preview length), `llm_agent_team_run_config_hash` (SHA-256 of the canonical configuration JSON), `created_at` and `created_by`; the events of the run stay on the session step. `ListLlmAgentTeamRunsRequest` takes `parent`, an `LlmAgentTeamRunFilter` (`ccai_service_names`, `session_ids` (at most 100), `statuses`, `earliest`, `latest`, `language_codes`), `page_token` and `field_mask`; `ListLlmAgentTeamRunsResponse` returns `llm_agent_team_runs` and `next_page_token`, and no total. `GetLlmAgentTeamConfigSnapshotRequest` takes `parent` and `config_hash`; `LlmAgentTeamConfigSnapshot` carries `llm_agent_team_config_snapshot_config_hash`, `llm_agent_team_config_snapshot_ccai_service_name`, `llm_agent_team_config_snapshot_ccai_service_config` (a `google.protobuf.Struct` in the shape of `CcaiService.ccai_service_config`) and `created_at`. Adds the `LlmAgentTeamRunStatus` enum (`LLM_AGENT_TEAM_RUN_STATUS_COMPLETED`, `LLM_AGENT_TEAM_RUN_STATUS_FAILED`, `LLM_AGENT_TEAM_RUN_STATUS_STOPPED`). The change is additive.
* [[OND211-2522]](https://ondewo.atlassian.net/browse/OND211-2522) `session.proto`: `LlmTelemetryReport` gains `llm_agent_node_events` (field 22, `repeated LlmAgentNodeEvent`): the AI Team node events of the turn, as the streaming DetectIntent reported them live. A stored session step keeps them with its report, so a client replays an earlier AI Team turn on the graph node by node after the stream has ended. Empty for a turn no AI Team answered. The change is additive.

### Improvements

* None in this release.

### Bug Fixes

* None in this release.

*****************

## Release ONDEWO NLU API 7.8.0

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `agent.proto`: `CreateAgentRequest` gains `skip_system_entities` (field 3, `bool`): `true` creates the system entity types (`sys.*`) without their predefined entities (e.g. the airports of `sys.airport`), which makes the creation considerably faster; types recognized without entities (e.g. `sys.date`, `sys.number`) work as before. Unset (`false`) keeps the current behaviour. The change is additive.

### Improvements

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) The published documentation renders every file, service, message and enum description as whole paragraphs. protoc-gen-doc starts a new paragraph at every line break of these descriptions, so each description wrapped across source lines was published broken mid-sentence; each paragraph is now one source line. `make doc_rendering_check` guards it in the documentation workflow and in `make release`, and `make doc_rendering_fix` reflows a description. Comments only: the descriptors are unchanged, so every client stays wire-identical and only its doc comments change.

*****************

## Release ONDEWO NLU API 7.7.0

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `session.proto`: `HeardTextPrecision` gains `HEARD_TEXT_PRECISION_SENTENCE_ALIGNED` (5, the played share was mapped onto the text through the synthesizer's per-segment text spans) and `HEARD_TEXT_PRECISION_WORD_TIMED` (6, through its word timings). A server advertises that it accepts both with the response metadata `x-ondewo-cai-heard-precision: 1`; a client must not send them to a server that does not.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `session.proto`: New read-only `SessionStep.interruption` (12, `SessionStepInterruption`), set only on the step of an interrupted turn. New `SessionStepInterruption` message: `interrupted` (1, `bool`), `cancelled` (2, `bool`), `phase` (3, `SessionStepInterruptionPhase`), `turn_interruption_reason` (4, `TurnInterruptionReason`), `heard_report_revision` (5, `int32`), `heard_text_precision` (6, `HeardTextPrecision`), `heard_char_count` (7, `int32`), `total_char_count` (8, `int32`), `generated_text` (9, `string`), `tools_in_flight` (10, `repeated string`), `skipped_sip_trigger_count` (11, `int32`) and `caller_overlap_duration_in_s` (12, `float`). New enum `SessionStepInterruptionPhase` (`UNSPECIFIED`, `GENERATING`, `FINISHED`). All changes are additive.

*****************

## Release ONDEWO NLU API 7.6.0

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `session.proto`: Turn control on `StreamingDetectIntent`. `StreamingDetectIntentRequest` gains `turn_control` (field 7), a `TurnControl` sent alone on a call-length stream, and `client_turn_id` (field 8), a client-minted id of the turn a request starts. `TurnControl` carries exactly one of `cancel_turn` (`CancelTurn`: stop generating a turn's answer, with a `turn_interruption_reason`, `decided_at` and `background_work_policy`), `heard_report` (`HeardReport`: what the user actually heard of a turn's answer, one `HeardMessage` per spoken, queued or skipped message with its `heard_text`, durations and `filler_id`, a `heard_text_precision` and a `revision` where the highest wins) or `discard_draft` (`DiscardDraft`: delete the session step of an unused preemptive draft; answered `TURN_CONTROL_ACK_STATUS_DRAFT_DISCARDED`, or `TURN_CONTROL_ACK_STATUS_UNKNOWN_TURN` with the step kept when no step of this session with that `response_id` is draft-marked). `QueryParameters` gains `preemptive_draft` (field 15): a client sets it on a `DetectIntent` / `StreamingDetectIntent` request it may later discard, the server records it on the session step, and `DiscardDraft` deletes only a step whose request carried it. A server that does not know the field ignores it and keeps the step. `StreamingDetectIntentResponse` gains `turn_control_ack` (field 12, outside the `telemetry_event` oneof), sent for a `CancelTurn` after every other response of that turn and for a `DiscardDraft` once its discard is decided, and `client_turn_id` (field 13), the echo of the request's id. Adds the `TurnInterruptionReason`, `BackgroundWorkPolicy`, `HeardTextPrecision` and `TurnControlAckStatus` enums. A client sends `turn_control` only to a server that advertised the initial metadata `x-ondewo-cai-turn-control: 1`.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `session.proto`: New `Sessions.InterruptTurn` RPC (`POST /v2/{session=projects/*/agent/sessions/*}:interruptTurn`) applies a `TurnControl` to a turn outside a stream, e.g. for a stop button or a heard report sent after the stream closed, and answers an `InterruptTurnResponse` carrying the `TurnControlAck`.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `logs.proto`: New `Logs` service to read, follow, export and delete the logs ONDEWO CAI captures from its own server processes, from remote-operation containers and from their helper containers (hardware check, GPU pre-allocation): `StreamLogs` (server stream with replay, per-stream `resume_token`, end-reason envelope and `field_mask`), `ListLogs` (bounded page with cursors in both directions, `field_mask` and optional per-severity counts), `GetLogStream`, `ListLogStreams`, `ExportLogs` (TEXT / NDJSON / CSV in ≤1 MiB chunks) and `DeleteLogs` (`validate_only`). Adds `CaiLogEntry`, `CaiLogFilter`, `CaiLogStream`, their request / response messages and the `CaiLogSource`, `CaiLogStreamChannel`, `CaiLogCaptureState`, `CaiLogFilterField`, `CaiLogStreamEndReason` and `CaiLogExportFormat` enums. A database outage is reported as `UNAVAILABLE` and a read past the server's query budget as `RESOURCE_EXHAUSTED` (an export then ends `truncated`); counts and the "more" flags of a `ListLogs` with `text` are computed without it and flagged in `scope_limited_filters`; `max_available_seq` is `0` for a stream that holds no entry.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `operations.proto`: `StreamRemoteOperationContainerLogsRequest` gains `regex` (field 5) and `resume_token` (field 6); `GetRemoteOperationContainerLogsRequest` gains `field_mask` (field 10) and `resume_token` (field 11); `GetRemoteOperationContainerLogsResponse` gains `next_resume_token` (field 6) and `has_more_newer` (field 7); `RemoteOperationContainerLogLine` gains `log_stream` (field 7). `RemoteOperationContainerLogLine.seq` is a database cursor that is no longer contiguous: never compute `seq + 1`.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `session.proto`: Warm transfer intros. New `Sessions.PrepareWarmTransferIntro` RPC (`POST /v2/{intro_session=projects/*/agent/sessions/*}:prepareWarmTransferIntro`) prepares the intro session of a warm transfer: it reads the caller's session, renders the intro text (LLM within a budget, TEMPLATE on failure), strips every `<SIP:…>` markup, writes no step into the caller's session and stores text, configuration and stage in the new intro session; idempotent per (`intro_session`, `transfer_request_id`). New `Sessions.GetWarmTransferIntroOutcome` RPC (`GET /v2/{intro_session=projects/*/agent/sessions/*}/warmTransferIntroOutcome`) returns the target's decision, never the reason text. Both answer `UNIMPLEMENTED` while the server's warm transfer feature is off, and both require the permission to run a warm transfer intro of the project. The context `c-warm-transfer`, the capability metadata `x-ondewo-cai-warm-intro: 1`, the token turns `[TRANSFER:DECLINED]` / `[TRANSFER:UNREACHABLE]` and the intent tag `ondewo-voice:warm-transfer-outcome` are documented in `docs/warm_transfer.md`.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `session.proto`: New `WarmTransferIntroConfig` message: `intro_prompt` (1, `string`), `text_source` (2, `WarmTransferIntroTextSource`), `ready_question` (3, `string`), `confirm_human_before_intro` (4, `optional bool`, unset = true), `accept_question` (5, `string`), `decline_reason_question` (6, `optional string`, set to "" = the reason is not asked for), `caller_declined_message` (7, `string`), `caller_unreachable_message` (8, `string`), `accept_dtmf` (9, `string`), `decline_dtmf` (10, `string`), `callee_display_name` (11, `string`), `callee_description` (12, `string`), `llm_ccai_service_name` (13, `string`), `max_history_steps` (14, `int32`), `decision_timeout_s` (15, `int32`) and `project_display_name` (16, `string`). A text left empty (or unset) falls back to the agent's text for the language, then to the built-in default.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `session.proto`: New `PrepareWarmTransferIntroRequest` message: `intro_session` (1, `string`), `source_session` (2, `string`), `config` (3, `WarmTransferIntroConfig`), `language_code` (4, `string`) and `transfer_request_id` (5, `string`). New `PrepareWarmTransferIntroResponse` message, which never carries the intro text: `text_source_used` (1, `WarmTransferIntroTextSource`), `text_fell_back` (2, `bool`), `intro_text_chars` (3, `int32`) and `prompt_digest` (4, `string`).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `session.proto`: New `GetWarmTransferIntroOutcomeRequest` message: `intro_session` (1, `string`). New `WarmTransferIntroOutcome` message, which holds no intro text and no reason text: `decision` (1, `WarmTransferIntroDecision`), `decided_by` (2, `WarmTransferIntroDecidedBy`), `decline_reason_present` (3, `bool`), `stage` (4, `WarmTransferIntroStage`) and `cause` (5, `string`).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `session.proto`: New enums `WarmTransferIntroTextSource` (`WARM_TRANSFER_INTRO_TEXT_SOURCE_UNSPECIFIED`, `WARM_TRANSFER_INTRO_TEXT_SOURCE_TEMPLATE`, `WARM_TRANSFER_INTRO_TEXT_SOURCE_LLM_SUMMARY`), `WarmTransferIntroDecision` (`WARM_TRANSFER_INTRO_DECISION_UNSPECIFIED`, `WARM_TRANSFER_INTRO_DECISION_PENDING`, `WARM_TRANSFER_INTRO_DECISION_ACCEPTED`, `WARM_TRANSFER_INTRO_DECISION_DECLINED`, `WARM_TRANSFER_INTRO_DECISION_NO_DECISION`), `WarmTransferIntroDecidedBy` (`WARM_TRANSFER_INTRO_DECIDED_BY_UNSPECIFIED`, `WARM_TRANSFER_INTRO_DECIDED_BY_DTMF`, `WARM_TRANSFER_INTRO_DECIDED_BY_SPEECH`, `WARM_TRANSFER_INTRO_DECIDED_BY_TIMEOUT`) and `WarmTransferIntroStage` (`WARM_TRANSFER_INTRO_STAGE_UNSPECIFIED`, `WARM_TRANSFER_INTRO_STAGE_PREPARED`, `WARM_TRANSFER_INTRO_STAGE_READY_ASKED`, `WARM_TRANSFER_INTRO_STAGE_INTRO_SPOKEN`, `WARM_TRANSFER_INTRO_STAGE_REASON_ASKED`, `WARM_TRANSFER_INTRO_STAGE_CLOSED`).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `agent.proto`: `Agent` gains `warm_transfer_settings` (15, `WarmTransferAgentSettings`); unset keeps the server's behaviour (intros enabled while its warm transfer feature is on, built-in texts). New `WarmTransferAgentSettings` message: `enabled` (1, `optional bool`; false = `PrepareWarmTransferIntro` answers `FAILED_PRECONDITION` `reason=warm-intro-disabled-for-agent`), `llm_ccai_service_name` (2, `string`), `default_texts` (3, `map<string, WarmTransferAgentTexts>`, keyed by language code) and `extra_lexicon` (4, `map<string, WarmTransferAgentLexicon>`, keyed by language code). New `WarmTransferAgentTexts` message: `ready_question` (1, `string`), `accept_question` (2, `string`), `decline_reason_question` (3, `optional string`), `caller_declined_message` (4, `string`) and `caller_unreachable_message` (5, `string`). New `WarmTransferAgentLexicon` message, at most 50 entries per language: `accept_phrases` (1, `repeated string`) and `decline_phrases` (2, `repeated string`).

### Improvements

* The clients of this release are generated with [ondewo-proto-compiler 5.17.0](https://github.com/ondewo/ondewo-proto-compiler/releases/tag/5.17.0), now pinned in `ONDEWO_PROTO_COMPILER_VERSION` instead of taking the newest compiler tag. Every client except cpp is generated with protoc 35.1 and requires at least these runtimes (newer is fine, older is not):
  * Python: Python >= 3.10, `protobuf>=7.35.1,<8` and `grpcio>=1.85.1`. Every `_pb2.py` carries `# Protobuf Python Version: 7.35.1` and every `_pb2_grpc.py` `GRPC_GENERATED_VERSION = '1.85.1'`, and both refuse an older runtime at import. The `.pyi` files come from mypy-protobuf 5.1.0.
  * Java: protobuf-java 4.35.1, grpc-java 1.85.1, proto-google-common-protos 2.82.0.
  * C#: Google.Protobuf 3.35.1, Grpc.Core.Api / Grpc.Net.Client 2.85.0, Google.Api.CommonProtos 2.17.0.
  * PHP: `google/protobuf` 5.35.1 (a major step from 4.x; requires php >= 8.2.0) and `grpc/grpc` 1.85.0.
  * Go: `google.golang.org/grpc` v1.85.0, `google.golang.org/protobuf` v1.36.12, genproto v0.0.0-20261116203732-fd2c7689a808, `go 1.26.0`.
  * Rust: prost / prost-types 0.14.6, tonic / tonic-prost 0.14.9.
  * js, typescript: `grpc-web` 2.1.1 and `google-protobuf` ^4.0.3. grpc-web 2.1.1 limits a response to 4 MB by default: a client that receives more must set `maxReceiveMessageSize`.
  * Angular: `grpc-web` 2.1.1 as an EXACT direct dependency plus `"overrides": { "grpc-web": "$grpc-web" }` (`@ngx-grpc/grpc-web-client` still declares the peer `grpc-web ^1.2.1`; every app installing the client needs the same), `@ngx-grpc/*` ~3.1.2, `google-protobuf` ~3.21.4.
  * Nodejs: `@grpc/grpc-js` 1.14.7 and `google-protobuf` 3.21.4.
  * C++: unchanged, protobuf 3.21.12 / grpc 1.51.1.

### Bug Fixes

* None in this release.

*****************

## Release ONDEWO NLU API 7.5.0

### New Features

* [[OAMXXX-13]](https://ondewo.atlassian.net/browse/OAMXXX-13) `session.proto`: `ReferencedChunk` gains `document_title` (field 10), the title of the crawled source page, so a client can label a reference with the page title instead of the document name. It is empty for any other document and for a page that has no title.

### Improvements

* None in this release.

### Bug Fixes

* None in this release.

*****************

## Release ONDEWO NLU API 7.4.0

### New Features

* [[OND211-2445]](https://ondewo.atlassian.net/browse/OND211-2445) `session.proto`: Real-time lifecycle events for AI Team graph nodes on `StreamingDetectIntent`. The new `LlmAgentNodeEvent` message is streamed as `llm_agent_node_event` (field 11) of the `StreamingDetectIntentResponse.telemetry_event` oneof whenever a node of an AI Team graph starts, completes or fails; nodes of nested graphs (subgraphs, and member agents of a supervisor or swarm) are reported too. Each event carries `llm_agent_node_event_node_run_id` (shared by the start and the end event of one node run), `llm_agent_node_event_parent_node_run_id` (the enclosing node run, empty for the outermost graph), `llm_agent_node_event_node_display_name`, `llm_agent_node_event_node_path` (node names from the outermost graph down to this node), the `llm_agent_node_phase`, a `timestamp`, `llm_agent_node_event_duration_in_s` (set on completion and failure) and `llm_agent_node_event_error_message` (set on failure). Adds the `LlmAgentNodePhase` enum (`LLM_AGENT_NODE_PHASE_STARTED`, `LLM_AGENT_NODE_PHASE_COMPLETED`, `LLM_AGENT_NODE_PHASE_FAILED`).
* [[OND211-2451]](https://ondewo.atlassian.net/browse/OND211-2451) `agent.proto`: Filter LLM statistics by base URL. `GetAgentStatisticsRequest` (field 11), `GetSessionsStatisticsRequest` (field 16) and `GetSessionsStatisticsTimeSeriesRequest` (field 12) gain `llm_base_url_filter`, restricting LLM-typed reports to calls made through specific base URLs (the `LlmTelemetry.base_url` values). An empty string selects calls whose model configuration states no base URL; an empty list selects all calls.
* [[OND211-2451]](https://ondewo.atlassian.net/browse/OND211-2451) `session.proto`: Per-base-URL usage breakdown. `LlmTelemetryReport` gains `base_urls_used` (field 21), populated for the `*_LLM_TOTAL_STATISTICS` reports, with one new `LlmBaseUrlUsage` entry per distinct base URL in scope carrying its `call_count`, summed `llm_token_usage` and the distinct `model_names` called through it. Embedded credentials in a base URL are redacted.

### Improvements

* [[OND211-2443]](https://ondewo.atlassian.net/browse/OND211-2443) Release tooling: the GitHub token used by `make ondewo_release` / `make ondewo_unrelease` is now handed to the sub-make and to the utils container through the environment instead of the command line, so it no longer shows up in a process listing on the release host. A new `Release credential hygiene` GitHub workflow (`scripts/check_release_credentials_hygiene.py`) fails any change to the `Makefile` or the workflows that would put a release credential on a command line again. No change to the API.

### Bug Fixes

* None in this release.

*****************

## Release ONDEWO NLU API 7.3.0

### Changes

* [[OND211-2444]](https://ondewo.atlassian.net/browse/OND211-2444) move `max_pages` from `RagCrawlerDeepCrawlerConfig` to `RagCrawlerConfig` because it does not just apply to deep crawls.

*****************

## Release ONDEWO NLU API 7.2.0

### Changes

* [[OND211-2381]](https://ondewo.atlassian.net/browse/OND211-2381) `operation_metadata.proto`: add new `REPARSE_DATASET` operation type

*****************

## Release ONDEWO NLU API 7.1.0

### Changes

* [[OND211-2381]](https://ondewo.atlassian.net/browse/OND211-2381) `rag.proto`: deprecate never used `allow_internal_links` and `allow_social_media_links` fields of `RagCrawlerFilters`
* [[OND211-2381]](https://ondewo.atlassian.net/browse/OND211-2381) `rag.proto`: deprecate redundant `allowed_paths` and `disallowed_paths` fields of `RagCrawlerFilters`
* [[OND211-2381]](https://ondewo.atlassian.net/browse/OND211-2381) `rag.proto`: add `discovery_only_url_regex` field to `RagCrawlerResultsConfig`
* [[OND211-2381]](https://ondewo.atlassian.net/browse/OND211-2381) `rag.proto`: add `retry_backoff_seconds` and `max_stall_seconds` fields to `RagCrawlerRetryConfig`
* [[OND211-2381]](https://ondewo.atlassian.net/browse/OND211-2381) `rag.proto`: add `rerank_candidates`, `dedup_threshold` and `dedup_before_rerank` fields to `RagRetrievalRequest`
* [[OND211-2381]](https://ondewo.atlassian.net/browse/OND211-2381) `rag.proto`: add `RagCrawlerIncrementalConfig` message and the `incremental_config` field of `RagCrawlerConfig`, enabling a crawler run to reuse pages a sitemap `<lastmod>` reports as unchanged instead of re-fetching them
* [[OND211-2381]](https://ondewo.atlassian.net/browse/OND211-2381) `rag.proto`: document that `RagCrawlerResult.operation_name` reports the crawler run the result was requested under, because a reused page is part of every run that contains it

*****************

## Release ONDEWO NLU API 7.0.0

### Breaking Changes

* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) `user.proto`: The `Login` RPC and its `LoginRequest` / `LoginResponse` messages are removed. Authentication is Keycloak-only: obtain an access token from Keycloak and send it as the `Authorization: Bearer <token>` header on every call. The RPC had already stopped authenticating anyone — the server rejected every call with `UNIMPLEMENTED` and a message pointing at Keycloak — so it returned an `auth_token` that no request path would accept. `POST /v2/login` is gone with it.

### Migration Guide

* Replace `Users.Login` with a Keycloak token request. The ONDEWO clients do this for you: construct the client with `keycloak_url`, `realm`, `client_id`, `user_name` and `password` in the `ClientConfig` and it mints and refreshes the token itself.
* The identity used must be exempt from 2FA, because the token is obtained with a non-interactive password grant. Create one with `CreateProjectTechnicalUser` and pass its `username` (not an e-mail).
* `CheckLogin` is **not** affected and remains the way to probe whether a token is still valid.

### Improvements

* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) `operations.proto`: add remote-operation container-logs endpoints — `StreamRemoteOperationContainerLogs` (server-stream), `GetRemoteOperationContainerLogs` (time-window / level / regex / max-lines query) and `GetRemoteOperationContainerStatus` (lifecycle + health).
* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) `session.proto`: add an enterprise user-feedback system on the `Sessions` service. New `SessionFeedback` message (thumbs `FeedbackRating` + optional `score` / `categorical_value` / `comment`, `FeedbackAuthorType` for authenticated reviewers vs anonymous end-users, and forensic context ids pinning the exact session step), full CRUD RPCs (`AddSessionFeedback`, `AddSessionStepFeedback`, `GetSessionFeedback`, `UpdateSessionFeedback`, `DeleteSessionFeedback`, `ListSessionFeedback`, `ListSessionFeedbackOfAllSessions`) and analytics RPCs (`GetFeedbackStatistics`, `GetFeedbackStatisticsTimeSeries`). Feedback can be given for a whole session and for each single session step.
* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) `user.proto` / `common.proto`: complete the notification management API on the `Users` service. The pre-existing `ListNotifications` (with `field_mask`), `SetNotificationsFlaggedStatus` and `SetNotificationsReadStatus` are joined by full CRUD RPCs: `AddNotifications` (message already existed), `GetNotification` (with `field_mask`), `UpdateNotification` (with `update_mask` for partial updates plus a response `field_mask`) and `DeleteNotifications`. A read `field_mask` was added to `AddNotificationsRequest`, `SetNotificationsFlaggedStatusRequest` and `SetNotificationsReadStatusRequest` so every notification-returning RPC can shape its response, and the new `GetNotificationRequest`, `UpdateNotificationRequest` and `DeleteNotificationsRequest` messages were added. The `Notification` message gains a `link` field (a deep-link / route target the UI navigates to when the notification is clicked), the `NotificationOrigin` enum gains `NOTIFICATION_ORIGIN_ONDEWO_SURVEY`, and `NotificationFilter` gains a `notification_types` filter so notifications can be filtered by type.
* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) `session.proto`: extend the feedback analytics surface for a full-fledged feedback dashboard. New `FeedbackFilter` message (filter feedback by `ratings` / `author_types` / `has_comment` / `criteria` / `language_codes` / `annotator_user_ids` / `origin_ids` / `score_min` / `score_max` / feedback-native `earliest`-`latest` window / `scope`) plus `FeedbackScope` and `FeedbackTimeGranularity` enums. `GetFeedbackStatisticsRequest`, `GetFeedbackStatisticsTimeSeriesRequest` and `ListSessionFeedbackOfAllSessionsRequest` gain a `feedback_filter`; the time-series request gains calendar `granularity` / `time_zone` / explicit `start`-`end` window (zero-filled buckets), and `FeedbackTimeSeriesBucket` gains `bucket_end`. `FeedbackStatistics` gains `unspecified_rating_count`, `scored_count`, `average_score`, and `by_origin` / `by_criterion` breakdowns; `ListSessionFeedbackOfAllSessionsRequest` gains `order_by` and the list response gains `total_count`.

*****************

## Release ONDEWO NLU API 6.15.0

### New Features

* [[OND211-2381]](https://ondewo.atlassian.net/browse/OND211-2381) `rag.proto`: CSS-selector content scoping for the crawler. New `RagCrawlerContentScope` (`include_selectors`, `exclude_selectors`) on `RagCrawlerResultsConfig.content_scope` (field 3) scopes markdown extraction to chosen page elements and drops navigation/footer/sidebar/internal blocks (bare tag names like `nav`/`footer` are valid selectors). Independent of density pruning; unset means the whole page is used.
* [[OND211-2381]](https://ondewo.atlassian.net/browse/OND211-2381) `rag.proto`: Configurable density pruning. New `RagCrawlerDensityPruning` (`is_active`, `threshold`, `threshold_type`, `min_word_threshold`) on `RagCrawlerResultsConfig.density_pruning` (field 4) exposes the previously-hardcoded Crawl4AI `PruningContentFilter` parameters (defaults `true` / `0.5` / `FIXED` / `10`) and adds the `RagCrawlerPruningThresholdType` enum. Scoping and pruning are independent — either, both, or neither may be used.
* [[OND211-2381]](https://ondewo.atlassian.net/browse/OND211-2381) `rag.proto`: HTTP status gate. New `RagCrawlerStatusFilter` (`is_active`, `accepted_status_codes`) on `RagCrawlerConfig.status_filter` (field 4) keeps only pages whose HTTP status is accepted (empty while active = 2xx only), preventing ingestion of soft-error (404/500) navigation-shell pages. Default inactive.
* [[OND211-2381]](https://ondewo.atlassian.net/browse/OND211-2381) `rag.proto`: URL-case normalization. New `RagCrawlerDeepCrawlerConfig.normalize_url_case` (field 6) optionally lowercases the URL path during link discovery/deduplication to collapse case-variant duplicates (e.g. `/tag/reifen` vs `/tag/Reifen`). Default `false`, since URLs are case-sensitive in general.

*****************

## Release ONDEWO NLU API 6.14.0

### Improvements

* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) `ondewo/nlu`: Complete the inline field documentation across the protos. Documented the remaining batch-CRUD status oneofs and sorting requests in `intent.proto` and `entity_type.proto`, the streaming `telemetry_event` LLM events in `session.proto`, the crawler path filters in `rag.proto`, and `ValidateEmbeddedRegexRequest` in `utility.proto`, so every message field and enum value now carries a `//` doc comment.

*****************

## Release ONDEWO NLU API 6.13.0

### New Features

* [[OND211-2417]](https://ondewo.atlassian.net/browse/OND211-2417) `session.proto`: Add list of new `ReferencedChunk` message to `QueryResults` to return chunk information of referenced chunks with `StreamingDetectIntentResponse`s.

*****************

## Release ONDEWO NLU API 6.12.0

### New Features

* [[OND221-2774]](https://ondewo.atlassian.net/browse/OND221-2774) `llm_evaluation.proto`: Release gates as first-class entities. Adds full CRUD for `LlmEvaluationReleaseGate` (configurable thresholds, safety rules and criteria weights), a long-running `LlmEvaluationRunReleaseGate` RPC, and a persisted verdict history made up of `LlmEvaluationReleaseGateRun`, `LlmEvaluationReleaseGateVerdict` and per-check `LlmEvaluationReleaseGateCheck` records.
* [[OND221-2774]](https://ondewo.atlassian.net/browse/OND221-2774) `llm_evaluation.proto`: Scorecards and project settings. Adds CRUD for `LlmEvaluationScorecard` (weighted, multi-criteria score roll-ups) and a per-(project, language_code) `LlmEvaluationProjectSettings` singleton that holds `LlmEvaluationJudgeConfig` (which judge CcaiService to use, a verbose-reasoning toggle and per-evaluator overrides).
* [[OND221-2774]](https://ondewo.atlassian.net/browse/OND221-2774) `llm_evaluation.proto`: Evaluator registry. The new `LlmEvaluationListEvaluators` RPC returns the available evaluators as `LlmEvaluationEvaluatorSpec` entries, each describing its category, required example fields, multi-turn support, default threshold, whether it needs a judge, and its parameter specs.
* [[OND221-2774]](https://ondewo.atlassian.net/browse/OND221-2774) `llm_evaluation.proto`: Multi-turn, conversation-flow evaluation. A run can now cover a whole conversation: the new `LlmEvaluationTurnResult` captures expected vs. actual output per turn plus a per-turn telemetry join key, and is attached to `LlmEvaluationEvaluatorRun` (which also gains `repetition_index` and `actual_output`). `RunLlmEvaluationExperimentRequest` gains `repetitions`, `llm_evaluation_experiment_kind` and `evaluator_configs`, datasets gain a `LlmEvaluationDatasetType`, and a new `LlmEvaluationExperimentKind` enum is added.
* [[OND221-2774]](https://ondewo.atlassian.net/browse/OND221-2774) `llm_evaluation.proto`: Build datasets from real traffic and simulate new traffic. `LlmEvaluationCreateExamplesFromSession` turns recorded sessions into golden transcripts, and the long-running `LlmEvaluationSimulateConversations` generates persona-driven user simulations and adversarial red-teaming conversations.
* [[OND221-2774]](https://ondewo.atlassian.net/browse/OND221-2774) `llm_evaluation.proto`: Scheduling and reports. Adds CRUD for `LlmEvaluationSchedule` (recurring experiment or release-gate runs, by cron or interval) and for immutable `LlmEvaluationReport` artifacts (Create / Get / List / Delete, with the report stored as payload bytes).
* [[OND221-2774]](https://ondewo.atlassian.net/browse/OND221-2774) `agent.proto`: New `GetSessionsStatisticsTimeSeries` RPC for time-bucketed LLM telemetry. Each `LlmTelemetryTimeSeriesBucket` carries a full `LlmTelemetryReport`, bucketing is performed server-side, and the request accepts the same llm_* filters as the other statistics RPCs.
* [[OND221-2774]](https://ondewo.atlassian.net/browse/OND221-2774) `llm_evaluation.proto`: A/B experiments on the `LlmEvaluations` service. `LlmEvaluationAbExperiment` (its variants, traffic config and lifecycle status) and each `LlmEvaluationAbVariant` (per-variant CcaiService / model / prompt overrides, traffic weight and a control flag) get full CRUD (Create / Get / List with `LlmEvaluationAbExperimentFilter`, Update via update_mask, and Delete). `Start` validates that the variant traffic weights sum correctly and sets the experiment to RUNNING; `Stop` ends it. The stateless `GetAbExperimentResults` returns per-variant `LlmEvaluationAbVariantResult` roll-ups. Adds the `LlmEvaluationAbExperimentStatus` enum.
* [[OND221-2774]](https://ondewo.atlassian.net/browse/OND221-2774) `session.proto`: Native (regex-based, no-LLM) safety monitoring on live traffic. `LlmTelemetry` gains an `LlmSafetyAssessment` (field 61) with flagged categories, PII / prompt-injection / jailbreak flags, an overall safety score and individual `LlmSafetyFinding` records. `LlmTelemetryReport` gains `LlmSafetyStats` (field 20) with per-category counts and rates (`LlmSafetyCategoryStat`) and a mean score. `agent.proto` adds the report types `AGENT_LLM_SAFETY` (25) and `SESSION_LLM_SAFETY` (41).
* [[OND221-2774]](https://ondewo.atlassian.net/browse/OND221-2774) `llm_evaluation.proto`: A/B testing for RAGFlow variants plus manual rollout. A new `RagVariantConfig` (chat-assistant LLM CcaiService, `top_k`, `similarity_threshold`, `vector_similarity_weight` and an optional rerank CcaiService) is added as `rag_variant_config` (field 9) on `LlmEvaluationAbVariant`, so RAG-project variants can override the chat-assistant LLM and retrieval parameters instead of using `ccai_service_names`. Rollout stays manual (there is no auto-rollout): the read-only, computed `LlmEvaluationAbRolloutRecommendation` compares the winning variant against the control on an `LlmEvaluationAbOptimizeMetric` (one of PASS_RATE, ERROR_RATE, MEAN_LATENCY, CRITERION_SCORE or SAFETY_SCORE) and reports `p_value`, `effect_size`, `is_significant`, `sessions_per_variant`, `needs_more_data` and a `reason`; it is fetched via the stateless `LlmEvaluationGetAbRolloutRecommendation`. `LlmEvaluationApplyAbRollout` then promotes the operator-chosen variant as the project's default classifier, stops the experiment, and writes an idempotent `LlmEvaluationAbRolloutDecision` audit record that can be read back via `LlmEvaluationGetAbRolloutDecision` and `LlmEvaluationListAbRolloutDecisions` (with `LlmEvaluationAbRolloutDecisionFilter`). `LlmEvaluationAbExperiment` gains `llm_evaluation_ab_rollout_decision_name` (field 15) linking the applied decision. Adds the `LlmEvaluationAbOptimizeMetric` enum.
* [[OND221-2774]](https://ondewo.atlassian.net/browse/OND221-2774) `llm_evaluation.proto`: Continuous (online, in-production) evaluation with a human annotation queue. `LlmEvaluationOnlineConfig` (a reference-free evaluator set, `sample_rate`, `fail_threshold`, `settle_seconds`, `require_telemetry`, an optional `LlmEvaluationOnlineSessionFilter` and observability counters) gets full CRUD (Create / Get / List with `LlmEvaluationOnlineConfigFilter`, Update via update_mask, and Delete). Workers write read-only `LlmEvaluationOnlineResult` records (one per scored session step, each with an embedded `LlmEvaluationFeedback` list, a `passed` flag and an `aggregate_score`), available via Get / List (with `LlmEvaluationOnlineResultFilter`). Every failing step becomes an `LlmEvaluationAnnotationQueueItem` (Get / List with `LlmEvaluationAnnotationQueueItemFilter`, and Update via update_mask for status, assignee and reason transitions); `LlmEvaluationPromoteAnnotationQueueItem` reuses `CreateExamplesFromSession` to turn an item into dataset examples, flipping its status to PROMOTED and returning the created examples. Adds the `LlmEvaluationAnnotationStatus` enum.

### Improvements

* [[OND221-2774]](https://ondewo.atlassian.net/browse/OND221-2774) `llm_evaluation.proto`: New `LlmEvaluationUpdateFeedback` RPC for correcting existing feedback records via an update_mask.
* [[OND221-2774]](https://ondewo.atlassian.net/browse/OND221-2774) `session.proto`: Typed retrieval metadata on `LlmTelemetry` (field 62). The new `LlmRetrievalMetadata` and `LlmRetrievedChunk` (`document_id`, `chunk_id`, `score`, `text`, `source_uri`, `rank`) are populated alongside the existing unstructured `outputs.retrieved_chunks` Struct, which is kept for backward compatibility.

### Bug Fixes

* None in this release.

*****************

## Release ONDEWO NLU API 6.11.0

### Improvements

* [[OND211-2396]](https://ondewo.atlassian.net/browse/OND211-2396) Add LLM telemetry to `session.proto`: `TokenUsage`, `ToolCallMetadata`, `ThinkingMetadata`, `LlmTelemetry`, `LlmTelemetryReport` + six streaming `telemetry_event` messages on `StreamingDetectIntentResponse`. `llm_telemetry_report` field on `QueryResult`, `SessionStep`, `DetectIntentResponse`.
* [[OND211-2396]](https://ondewo.atlassian.net/browse/OND211-2396) New `llm_evaluation.proto` with `LlmEvaluations` service (datasets / examples / experiments / evaluator runs / feedback / pairwise CRUD + RunExperiment / CompareExperiments).
* [[OND211-2396]](https://ondewo.atlassian.net/browse/OND211-2396) `agent.proto` gains LLM-aware `SessionsReportType` values and `LlmTelemetryReport` on stats responses.
* [[OND211-2396]](https://ondewo.atlassian.net/browse/OND211-2396) Snake-case-of-message-name field naming + full per-property documentation pass on `session.proto`.
* [[OND211-2396]](https://ondewo.atlassian.net/browse/OND211-2396) Added `CcaiServiceProvider` value `CCAI_SERVICE_PROVIDER_MICROSOFT_AGENT_FRAMEWORK` (= 34) to `ccai_project.proto`.
* [[OND211-2396]](https://ondewo.atlassian.net/browse/OND211-2396) Extended LLM statistics reporting in `agent.proto`: new agent-domain `ReportType` values `AGENT_LLM_*` (5-24) and session-scoped `SessionsReportType` values `SESSION_LLM_*` (24-40) covering token usage (input/output/thinking/tool-call), models / providers / CCAI services / agents used, errors, cache efficiency, reasoning effort, latency, finish reasons, top-X breakdowns, and total-statistics rollups. Added `llm_ccai_service_provider_filter` to `GetAgentStatisticsRequest` (= 10) and `GetSessionsStatisticsRequest` (= 15).
* [[OND211-2396]](https://ondewo.atlassian.net/browse/OND211-2396) Extended `LlmTelemetryReport` in `session.proto` with structured aggregate breakdowns (fields 6-19) and added aggregate messages `LlmLatencyStats`, `LlmCacheStats`, `LlmModelUsage`, `LlmProviderUsage`, `LlmCcaiServiceUsage`, `LlmAgentUsage`, `LlmToolUsage`, `LlmErrorStat`, `LlmErrorStats`, `LlmFinishReasonStat`, `LlmReasoningEffortStat`.

*****************

## Release ONDEWO NLU API 6.10.0

### Improvements

* [[OND211-2380]](https://ondewo.atlassian.net/browse/OND211-2380) Add new Operation type and return embedding model with datasets.

*****************

## Release ONDEWO NLU API 6.9.0

### Improvements

* [[OND211-2380]](https://ondewo.atlassian.net/browse/OND211-2380) Added additional fields to `RagCreateDataset`, `RagUpdateDataset`, and `RagRetrieval` to allow the user to configure the embedding/rerank models

*****************

## Release ONDEWO NLU API 6.8.0

### Improvements

* [[OND211-2359]](https://ondewo.atlassian.net/browse/OND211-2359) Added `slow_crawl` boolean field to `RagCrawlerConcurrencyConfig` for enabling fixed delays between requests to avoid rate limits.
* [[OND211-2359]](https://ondewo.atlassian.net/browse/OND211-2359) Added `total_log_entries` field to `RagGetCrawlerRunLogsResponse` for total count of matching log entries.
* [[OND211-2359]](https://ondewo.atlassian.net/browse/OND211-2359) Added `orderby`, `sorting_mode` and `field_mask` fields to `RagGetCrawlerRunLogsRequest` for sorting and selective field retrieval of log results.
* [[OND211-2359]](https://ondewo.atlassian.net/browse/OND211-2359) Added `update_mask` and `field_mask` fields to `RagUpdateDatasetRequest` and `RagUpdateDocumentRequest` for selective field updates and selective field retrieval.
* [[OND211-2359]](https://ondewo.atlassian.net/browse/OND211-2359) Added `sorting_mode` and `field_mask` fields to `RagListDatasetsRequest` and `RagListDocumentsRequest` for ONDEWO-style sorting and selective field retrieval. Deprecated the `desc` field on both requests in favor of `sorting_mode`.
* [[OND211-2359]](https://ondewo.atlassian.net/browse/OND211-2359) Added `field_mask` to `RagRetrievalRequest`, `RagListCrawlersRequest`, `RagGetCrawlerResultRequest` and `RagGetCrawlerResultsRequest` for selective field retrieval.
* [[OND211-2359]](https://ondewo.atlassian.net/browse/OND211-2359) Added `orderby` and `sorting_mode` fields to `RagGetCrawlerResultsRequest` and `RagGetCrawlerAttachedDatasetsRequest` for sorting result lists.
* [[OND211-2359]](https://ondewo.atlassian.net/browse/OND211-2359) Marked numerous existing scalar and message fields across the `Rags` service as `optional` (proto3 optional presence) on crawler, dataset, document and request/response messages to allow distinguishing unset values from defaults.

*****************

## Release ONDEWO NLU API 6.7.0

### Improvements

* [[OND211-2352]](https://ondewo.atlassian.net/browse/OND211-2352) Added `LogSeverity` enum and `LogEntry` message to `common.proto` as shared logging types. Added `RagGetCrawlerRunLogs` RPC to the `Rags` service for retrieving paginated and filterable crawler run logs. Extended `RagCrawlerFilters` with `allowed_regex`, `disallowed_regex`, `allowed_paths`, and `disallowed_paths` fields for fine-grained URL pattern filtering during crawls.

*****************

## Release ONDEWO NLU API 6.6.0

### Improvements

* [[OND211-2352]](https://ondewo.atlassian.net/browse/OND211-2352) Remove unused google.logging.v2 dependency.

*****************

## Release ONDEWO NLU API 6.5.0

### Improvements

* [[OND211-2330]](https://ondewo.atlassian.net/browse/OND211-2330) Cleaned up `rags` service by removing unsupported endpoints and their request/response messages. Added the field `parsing_status` of the new message type `RagDatasetParsingStatus` to `RagDataset` which provides parsing status statistics for all documents in the dataset. Remove the redundant `available` field from `RagChunk`.

*****************

## Release ONDEWO NLU API 6.4.0

### Improvements

* [[OND211-2330]](https://ondewo.atlassian.net/browse/OND211-2330) Added new `Rags` service with endpoints for accessing the new RAG functionality. This includes
  dataset and document management and document retrieval. The endpoints largely mirror RAGFlow's HTTP API.
* [[OND211-2359]](https://ondewo.atlassian.net/browse/OND211-2359) Added Crawler endpoints and messages for `Rags`
  service with endpoints.

*****************

## Release ONDEWO NLU API 6.3.0

### Improvements

* [[OND221-2657]](https://ondewo.atlassian.net/browse/OND221-2657) Added `CcaiServiceType`
  `CCAI_SERVICE_TYPE_ONDEWO_VTSI_OUTBOUND_CAMPAIGN` for outbound campaign management in the Virtual Telephony Service
  Integration (VTSI) context. This service type enables functionalities related to managing and executing outbound
  campaigns, such as scheduling calls, managing contact lists, and tracking campaign performance within the VTSI
  framework.
* [[OND221-2657]](https://ondewo.atlassian.net/browse/OND221-2657) Added `CcaiServiceType`
  `CCAI_SERVICE_TYPE_ONDEWO_VTSI_INBOUND_CAMPAIGN` for inbound campaign management in the Virtual Telephony Service
  Integration (VTSI) context. This service type focuses on handling inbound campaigns, which may include managing
  incoming calls, routing them to appropriate agents or services, and tracking the performance of inbound campaigns
  within the VTSI framework.

*****************

## Release ONDEWO NLU API 6.2.0

### Improvements

* [[OND211-2294]](https://ondewo.atlassian.net/browse/OND211-2294) Added field_mask to `GetAgentRequest` and others to
  enable selective field retrieval based on the specified field mask.

*****************

## Release ONDEWO NLU API 6.1.0

### New Features

* [[OND211-1645]](https://ondewo.atlassian.net/browse/OND211-1645) Add `MigrateAgent` with `MigrateAgentRequest` to
  migrate an NLU agent from a version to the latest version of the ondewo-nlu-cai server.
* [[OND211-2264]](https://ondewo.atlassian.net/browse/OND211-2264) Added new `CcaiServiceProviders`:
  `CcaiServiceProvider.CCAI_SERVICE_PROVIDER_GOOGLE`, `CcaiServiceProvider.CCAI_SERVICE_PROVIDER_MICROSOFT`,
  `CcaiServiceProvider.CCAI_SERVICE_PROVIDER_DEEPGRAM`, `CcaiServiceProvider.CCAI_SERVICE_PROVIDER_ELEVENLABS`,
  `CcaiServiceProvider.CCAI_SERVICE_PROVIDER_HUGGINGFACE_TGI`,
  `CcaiServiceProvider.CCAI_SERVICE_PROVIDER_GOOGLE_AGENT_DEVELOPMENT_KIT`, and
  `CcaiServiceProvider.CCAI_SERVICE_PROVIDER_MODEL_CONTEXT_PROTOCOL`.

### Improvements

* [[OND211-2261]](https://ondewo.atlassian.net/browse/OND211-2261) Added response_field_mask to `GetUserRequest` to
  enable selective field retrieval based on the specified field mask.
* [[OND211-2419]](https://ondewo.atlassian.net/browse/OND211-2419) Added response_field_mask to `GetUserRequest` to
  enable selective field retrieval based on the specified field mask.

*****************

## Release ONDEWO NLU API 6.0.0

### New Features

* [[OND211-2199]](https://ondewo.atlassian.net/browse/OND211-2199) Add `GetSessionStep`, `UpdateSessionStep` and
  `DeleteSessionStep` as `Session` endpoints. Rename `TrackSessionStep` to `CreateSessionStep`.
* [[OND211-2199]](https://ondewo.atlassian.net/browse/OND211-2199) Add `service_hierarchy` to CcaiService for enabling a
  tree-like execution structure of services. Add `headers` to CcaiService for adding headers to the request message when
  calling a service.
* [[OND211-2199]](https://ondewo.atlassian.net/browse/OND211-2199) Add `GetCcaiService` to CcaiProjects endpoint to
  retrieve information about a specific CCAI service
* [[OND211-2199]](https://ondewo.atlassian.net/browse/OND211-2199) AiServices: Add large language models (LLM) support
  by adding `LlmGenerate`, `StreamingLlmGenerate` and `ListLlmModels` endpoints. New messages added to support these
  endpoints are  `ListLlmModelsRequest`, `ListLlmModelsResponse`, `LlmModel`, `LlmGenerateRequest`,
  `LlmGenerateResponse`, and `StreamingLlmGenerateResponse`.
* [[OND211-2199]](https://ondewo.atlassian.net/browse/OND211-2199) Add `FileResource` types such as
  `DocumentFileResource`, `AudioFileResource`, `ImageFileResource`, and `VideoFileResource`.
* [[OND211-2199]](https://ondewo.atlassian.net/browse/OND211-2199) SessionServices: Add `FileResource` as part of
  `QueryInput` in `DetectIntent` and in `StreamingDetectIntent`, and as part of `QueryResult` in `DetectIntentResponse`
  and in `StreamingDetectIntentResponse`.
* [[OND211-2199]](https://ondewo.atlassian.net/browse/OND211-2199) Added further `CcaiServiceTypes`:
  `CCAI_SERVICE_TYPE_ONDEWO_AIM_WEBSEARCH`, `CCAI_SERVICE_TYPE_ONDEWO_AIM_WEBCHAT`,
  `CCAI_SERVICE_TYPE_ONDEWO_AIM_WEBPHONE`, and `CCAI_SERVICE_TYPE_ONDEWO_NLU_VECTORSTORE`

*****************

## Release ONDEWO NLU API 5.0.0

### Bug Fixes

* [[OND211-2162]](https://ondewo.atlassian.net/browse/OND211-2162) Renamed `Transcription` to `S2tTranscription`

*****************

## Release ONDEWO NLU API 4.9.0

### Improvements

* [[OND211-2053]](https://ondewo.atlassian.net/browse/OND211-2053) - `BatchUpdateIntents` now returns a
  BatchUpdateIntentsResponse
* [[OND211-2053]](https://ondewo.atlassian.net/browse/OND211-2053) - Added audit information on `CustomPlatformInfo`

*****************

## Release ONDEWO NLU API 4.8.0

### New Features

* [[OND211-2146]](https://ondewo.atlassian.net/browse/OND211-2146) - Added `Notifications` for users and projects
* [[OND211-2147]](https://ondewo.atlassian.net/browse/OND211-2147) - Added `CcaiProject` and `CcaiServices` objects and
  handling methods
* [[OND211-2148]](https://ondewo.atlassian.net/browse/OND211-2148) - Added User Preferences
* [[OND211-2149]](https://ondewo.atlassian.net/browse/OND211-2149) - Added Comment functionality for `SessionInfo`
* [[OND211-2150]](https://ondewo.atlassian.net/browse/OND211-2150) - Added audit information to all major objects:
  `Entity`, `EntityType`, `Intent`, `Operation`, `ProjectRole`, `Session`, `User` etc.

### Improvements

* [[OND211-2143]](https://ondewo.atlassian.net/browse/OND211-2143) - Added documentation to webhook

*****************

## Release ONDEWO NLU API 4.7.0

### Improvements

* [[OND211-2105]](https://ondewo.atlassian.net/browse/OND211-2105) - Added timestamp session step and session review and
  session review step

*****************

## Release ONDEWO NLU API 4.6.0

### Improvements

* Added `GetEntity`, `CreateEntity`, `UpdateEntity` and `DeleteEntity` request and responses
* [[OND211-2053]](https://ondewo.atlassian.net/browse/OND211-2053) - Added created at, created by, modified at and
  modified by properties to most important objects

### Breaking changes

* Restructuring of messages
  * From `BatchEntitiesResponse.EntityStatus` to `EntityStatus`
  * From `BatchCreateEntitiesRequest.CreateEntityRequest` to `CreateEntityRequest`
  * From `BatchDeleteEntitiesResponse.DeleteEntityStatus` to `DeleteEntityStatus`

*****************

## Release ONDEWO NLU API 4.5.0

### Bug fixes

* `SessionFilter`: Use double instead of float for earliest and latest since float is too small to hold the datetime
  timestamp as python float
* `SessionInfo`: Use double instead of float for earliest and latest since float is too small to hold the datetime
  timestamp as python float

*****************

## Release ONDEWO NLU API 4.4.0

### Improvements

* Added duration_interval_60s_rounded_min, duration_interval_60s_rounded_max and duration_interval_60s_rounded for
  Session filtering

*****************

## Release ONDEWO NLU API 4.3.0

### Improvements

* [[OND211-2089]](https://ondewo.atlassian.net/browse/OND211-2089) - Added further `SessionsReportType`:
  `SESSION_LEAST_X_INTENTS`, `SESSION_LEAST_X_ENTITY_TYPES`, `SESSION_LEAST_X_ENTITY_VALUES`, `SESSION_LEAST_X_USERS`,
  `SESSION_LEAST_X_LABELS`, `SESSION_LEAST_X_TAGS` and `TOTAL_STATISTICS`
* [[OND211-2089]](https://ondewo.atlassian.net/browse/OND211-2089) - Improved documentation for resource names

*****************

## Release ONDEWO NLU API 4.2.0

### Improvements

* [[OND211-2084]](https://ondewo.atlassian.net/browse/OND211-2084) - Added account_id, account, property_id,
  datastream_id, origin_id and identified_user_id to improve reporting and filtering capabilities. Also added
  Intent.Message.Platform platforms to SessionReviewStep.

* [[OND211-2084]](https://ondewo.atlassian.net/browse/OND211-2084) - Added various listing endpoints to filter sessions

### Bug fixes

* [[OND211-2084]](https://ondewo.atlassian.net/browse/OND211-2084) - Fixed protobuf sequence numbering in session proto
  definition

*****************

## Release ONDEWO NLU API 4.1.0

### Improvements

* [[OND211-2084]](https://ondewo.atlassian.net/browse/OND211-2084) - Added query_text_original to QueryResult and
  `SessionReviewStep` for post analysis of user input without
  any preprocessing

*****************

## Release ONDEWO NLU API 4.0.0

### New Features

* [[OND211-1979]](https://ondewo.atlassian.net/browse/OND211-1979) - Session API optimization and refactoring
  * Added labels to `QueryParameters` for `DetectIntentRequest`
  * Added name in message `SessionStep`
  * Added name in message `SessionReviewStep`
* [[OND211-2054]](https://ondewo.atlassian.net/browse/OND211-2054) - Added reporting capabilities for sessions and
  session steps incl.
  `ContextFilter` and `ComparisonOperator` for detailed sessions filtering.
  * Dedicated reports available for
    * Top X intents
    * Top X entity values
    * Top X entity types
    * Top X tags
  * Query functionality for database tables session and session_steps for even more detailed reporting options

### Improvements

* [[OND211-2062]](https://ondewo.atlassian.net/browse/OND211-2062) - Improved documentation of ONDEWO NLU API

### Breaking changes

* [[OND211-1979]](https://ondewo.atlassian.net/browse/OND211-1979) - Consistency improvement or Session and
  SessionReview messages incl.
  * Renamed message `Session.session_id` to Session.name
  * Renamed `SessionReview.session_review_id` to `SessionReview.name`
  * Renamed `RemoveSessionLabels` to `DeleteSessionLabels`

*****************

## Release ONDEWO NLU API 3.5.2

### Bug fixes

* Testing release process

*****************

## Release ONDEWO NLU API 3.5.1

### Bug fixes

* Not releasing JS client anymore

*****************

## Release ONDEWO NLU API 3.5.0

### Improvements

* [[OND211-2072]](https://ondewo.atlassian.net/browse/OND211-2072) - Added CRUD operations for labeling sessions

*****************

## Release ONDEWO NLU API 3.4.0

### Improvements

* [[OND211-2060]](https://ondewo.atlassian.net/browse/OND211-2060) - Added all intent tags to every fulltext search
  response

*****************

## Release ONDEWO NLU API 3.3.0

### Improvements

* [[OND211-2060]](https://ondewo.atlassian.net/browse/OND211-2060) - Added all tags to tag-fulltext search response

*****************

## Release ONDEWO NLU API 3.2.0

### Improvements

* [[OND211-2057]](https://ondewo.atlassian.net/browse/OND211-2057) - Added intent/entity type display name in full text
  search responses

*****************

## Release ONDEWO NLU API 3.1.0

### Improvements

* [[OND211-2056]](https://ondewo.atlassian.net/browse/OND211-2056) - Added `AgentView.AGENT_VIEW_MINIMUM`,
  `EntityTypeView.ENTITY_TYPE_VIEW_MINIMUM`, and `IntentView.INTENT_VIEW_MINIMUM` to only return the UUID of the object
  and
  the display name

*****************

## Release ONDEWO NLU API 3.0.0

### Improvements

* [[OND211-2044]](https://ondewo.atlassian.net/browse/OND211-2044) - Added Reindex Agent Endpoint
* Synchronize API Client Versions

*****************

## Release ONDEWO NLU API 2.15.0

### Improvements

* [[OND211-2044]](https://ondewo.atlassian.net/browse/OND211-2044) - Full-Text-Search Response field type changed (from
  Int to String)

*****************

## Release ONDEWO NLU API 2.14.0

### Improvements

* [[OND211-2044]](https://ondewo.atlassian.net/browse/OND211-2044) - Update to Proto Files due to changes in
  Full-Text-Search

*****************

## Release ONDEWO NLU API 2.13.0

### Improvements

* [[OND211-2044]](https://ondewo.atlassian.net/browse/OND211-2044) - Adjustment to Proto Files for Full Text Search

*****************

## Release ONDEWO NLU API 2.12.0

### Improvements

* [[OND211-2044]](https://ondewo.atlassian.net/browse/OND211-2044) - Implemented new endpoints for searching intents and
  entities by keyword/term

*****************

## Release ONDEWO NLU API 2.11.0

### Improvements

* [[OND211-2050]](https://ondewo.atlassian.net/browse/OND211-2050) - Changed metadata from Any to `OperationMetadata`
  type

*****************

## Release ONDEWO NLU API 2.10.0

### Improvements

* [[OND211-2039]](https://ondewo.atlassian.net/browse/OND211-2039) - Added pre-commit hooks and adjusted files to them

*****************

## Release ONDEWO NLU API 2.9.0

### Improvements

* [[OND211-2038]](https://ondewo.atlassian.net/browse/OND211-2038) - Add `SessionReview` Filter for "Context in", "
  Context
  out" and "Session id"
* [[OND211-2039]](https://ondewo.atlassian.net/browse/OND211-2039) - Implemented Automatic Release Process

*****************

## Release ONDEWO NLU API 2.8.0

### Improvements

* [[OND211-2011]](https://ondewo.atlassian.net/browse/OND211-2011) - Intent. List all user says from cache incl.
  enrichment based on agent parent instead of project_id

*****************

## Release ONDEWO NLU API 2.7.0

### New features

* [[OND211-1987]](https://ondewo.atlassian.net/browse/OND211-1987) - Operations. Added filters to `ListOperations`.
* [[OND211-2011]](https://ondewo.atlassian.net/browse/OND211-2011) - Intent. List all user says from cache incl.
  enrichment

### Improvements

* [[OND211-1987]](https://ondewo.atlassian.net/browse/OND211-1987) - Operations. Fixed timestamp field of operation

*****************

## Release ONDEWO NLU API 2.6.0

### New features

* [[OND211-1959]](https://ondewo.atlassian.net/browse/OND211-1959) - Intents. `GetAllTags` and `GetAllIntentTags`
  endpoints.

*

### Improvements

* [[OND211-1927]](https://ondewo.atlassian.net/browse/OND211-1927) - Intents. Remove old Intent classification
  algorithms
* [[OND211-1928]](https://ondewo.atlassian.net/browse/OND211-1928) - Entities. Remove old Entity Recognition algorithms

*****************

## Release ONDEWO NLU API 2.5.0

### New Features

* [OND211-1793] AI Services. Added endpoint to classify an intent given an agent

### Improvements

* [OND211-1940] Session Review. Allow the filtering of sessions by intent tags
* [OND211-1942] Intents. Allow the addition/deletion of multiple tags at a time
* [OND211-1942] Intents. Rename of the `IntentTagMessage` to `IntentTagRequest`

*****************

## Release ONDEWO NLU API 2.4.0

### Improvements

* [OND211-1836] Support intent tags with filtering
* [OND211-1850] Allow sorting and searching of entity values on listing
* [OND211-1850] Add `EntityTypeView` to the `EntityType` CRUD

*****************

## Release ONDEWO NLU API 2.3.1

### Improvements

* [OND211-1877] Extend the Intent Messages to include information about it being a prompt or not

*****************

## Release ONDEWO NLU API 2.3.0

### Improvements

* [OND211-1843] Output contexts added to `SessionReviewStep`

## Release ONDEWO NLU API 2.2.0

### New Features

* [OND211-1841] Add custom placeholder platforms to the Message.Platform Enum
* [OND211-1841] Add a simple CRUD to handle the custom name mapping for Placeholder platforms (per Agent)

## Release ONDEWO NLU API 2.1.0

### Improvements

* [OND211-1832] Extend Intent message definition to include the optional fields "`start_date`" and "`end_date`"
* [OND211-1785] Add `CreateSession` endpoint to the Session Servicer
* [OND211-1799] Add `ExtractEntitiesFuzzy` endpoint to the AIServices Servicer
* [OND211-1734] Add `ExportBenchmarkAgent` endpoint to the Agent Servicer
* [XXX002-38] Add endpoint to list project ids to qa.proto.
* [XXX002-35] Add endpoint to update retriever database to qa.proto.
* [XXX002-35] Add endpoint to get project config to qa.proto.
* [XXX002-35] Add endpoint to get server state to qa.proto.

*****************

## Release ONDEWO NLU API 2.0.1

### Improvements

* [OND211-380] Add GitHub action to auto-deploy documentation on Git Pages from the protobuf files

*****************

## Release ONDEWO NLU API 2.0.0

### New Features

* [OND211-1774] Implement endpoints to directly create/update/get/delete and list parameters.
* [OND211-1773] Implement endpoints to directly create/update/get/delete and list responses (=intent messages).
* [OND211-354] Establish a clear hierarchy for the merging of entities within the generalized waterfall strategy.
  Include intent parameters to entity selection criteria.
* [OND211-1767] Change the training phrase message to include a language_code field
* [OND211-1766] Make training phrases endpoints work with batches.
* [OND211-1760] Implement endpoint to directly list training phrases.
* [OND211-1744] Add initiation protocol into train agent endpoint
* [OND211-1732] Implement endpoints directly create/update/get/delete training phrases.
* [OND211-1731] Implement endpoints to directly create/update/get/delete and list entity values.
* [OND211-1724] Add compression_level field to ExportAgentRequest message.

*****************

## Release ONDEWO NLU API 1.1.0

### New Features

Created a new file ondewo/nlu/utility.proto that contains the following endpoints:

* [OND211-1693] Implement regex validation endpoints.
* [OND211-1714] Implement intent cleaning endpoints.
* [OND211-1714] Implement entity_type cleaning endpoints.
* [OND211-1714] Implement endpoints to add new training phrases to intents.

*****************

## Release ONDEWO NLU API 1.0.0

### New Features

* First public version

### Improvements

* Type definition for `Parameters` improved (`context.proto`)
* `IntentView` variants clarification
* Renaming of Q&A's score field
* Polish `README.md`

### Breaking Changes

* Type definition for `Parameters` improved (`context.proto`)

### Migration Guide

* Usages of the `ContextParameters` must be adapted to the new typed structure

*****************

*****************

## Release ONDEWO NLU API 0.2.3

### Bug fixes

* Updated licenses.

## Release ONDEWO NLU API 0.2.2

### Improvements

* Updated README.

*****************

## Release ONDEWO NLU API 0.2.1

### Bug fixes

* Updated licenses.

*****************

## Release ONDEWO NLU API 0.2.0

### New Features

* Move to GitHub!

### Improvements

* No longer closed source.

### Migration Guide

* [Replace submodule](https://stackoverflow.com/a/1260982/7756727) in the client.

*****************

## Release ONDEWO NLU API 0.1.0

### New Features

* Refactored individual project APIs into separate repos.

### Improvements

* Easier to develop independently.

### Known issues not covered in this release

* Harder to install apis under one heading-- this will be addressed at a later date.

### Migration Guide

* [Replace submodule](https://stackoverflow.com/a/1260982/7756727) in the client.

*****************

## Release ONDEWO NLU API Template

### New Features

### Improvements

### Bug fixes

### Breaking Changes

### Known issues not covered in this release

### Migration Guide
