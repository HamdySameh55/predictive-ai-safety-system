# CSI Data Contracts — Predictive AI Safety System

**Document version:** 2.0 — proposed for team review  
**Wire schema:** 2; **REST API:** `/api/v2`  
**Status:** design specification, not a validated deployment or safety certification.

## 1. Architecture and operating modes

Physical acquisition: ESP32-S3 → UDP → edge gateway → preprocessing → predictor → event engine → REST backend → SignalR dashboard. An optional MQTT alarm node receives decisions.

Replay: recorded WiFall CSI → gateway preprocessing or existing recording-level features → predictor → simulated alarm node. Replay must be identified as `replay`; it must never generate real emergency notifications. Wokwi does not measure physical CSI. The existing demo publishes activity labels from Python directly to Wokwi; it does not yet implement the complete gateway/backend contract.

## 2. CSI Packet (ESP32 → gateway)

One compact JSON object per UDP datagram, port 5005 (proposed). Example below is a four-byte parser fixture, not a valid production capture.

```json
{"schema_version":2,"node_id":"rx1","session_id":"550e8400-e29b-41d4-a716-446655440000","seq":10234,"ts_us":123456789,"clock_domain":"node_monotonic","rssi":-48,"noise_floor":-92,"channel":6,"bw":20,"csi_config_id":"fixture-v1","first_word_invalid":false,"len":4,"csi":[0,0,12,-5],"mode":"live"}
```

| Field | Type / rule |
|---|---|
| schema_version | integer, 2 |
| node_id | configured nonempty string |
| session_id | UUID, new on reboot or acquisition restart |
| seq | nonnegative integer, incremented for each captured sample before transmission |
| ts_us | nonnegative integer, acquisition timestamp in microseconds |
| clock_domain | `node_monotonic` or `recording_relative` |
| rssi, noise_floor | integer dBm or null if unavailable |
| channel, bw | integer channel and MHz, validated against configuration |
| csi_config_id | identifier of registered capture configuration |
| first_word_invalid | boolean, driver validity flag |
| len | byte count, equal to number of int8 elements in csi |
| csi | signed integers -128..127; even length |
| mode | `live` or `replay` |

Capture configuration records firmware and ESP-IDF versions, PHY mode, bandwidth, enabled LTFs, buffer layout, signed subcarrier indices, selected LTF, pair order and invalid-word handling. Do not assume a fixed 128-byte payload or universal 52-bin mapping. A 64-point FFT is not 64 active tones: legacy 20 MHz OFDM uses 52 occupied tones, HT20 uses 56. The driver may report multiple LTF segments. Select a verified mapping of 52 tones for the MVP only if compatible with training; otherwise create a new preprocessing/model version. Never silently truncate or reorder.

Decode ESP-IDF pairs as imaginary then real, subject to a firmware fixture test. Amplitude = sqrt(real² + imag²). Phase is optional and requires calibration. Preserve raw invalid-word flags; exclude affected values or reject the packet according to the versioned mapping. Unknown layouts are rejected.

Target traffic rate: 100 packets/s, not a guaranteed measured CSI rate. Measure rate from unique ordered timestamps: `(n-1)*1e6/(last-first)`. Sequence gaps measure missing captured packets, not all RF losses. Deduplicate by `(node_id, session_id, seq)`; use a bounded reorder buffer (proposed 100 ms), discard late packets with counters. Do not compare monotonic clocks across nodes without synchronization. Gateway records UTC receipt time separately. Restrict UDP to a trusted isolated network; validate sender and payload. Enforce path MTU; if JSON exceeds configured datagram limit (proposed 1200 bytes), use a separately versioned binary format, not silent truncation. Binary framing is deferred.

## 3. Window and preprocessing (gateway → model)

Two explicit input profiles prevent incompatible models being mixed.

| Profile | Input | Status |
|---|---|---|
| `csi-window-v2` | float32 [52,500], subcarrier × time | proposed deployment profile; requires verified mapping and retraining |
| `wifall-recording-v1` | 260 statistical features | existing research/replay profile; not live window inference |

Deployment defaults for evaluation: 5-second half-open interval [start,end), 100 Hz output grid, 500 samples, 1-second hop. These are proposals, not measured optimal parameters. The WiFall experiment measured median 84.1 Hz. Resampling is explicit, timestamp-based and versioned; do not relabel the measured rate as 100 Hz. Interpolate only within observed valid samples, with a proposed maximum gap of 50 ms and at least 80% occupied 10-ms bins before interpolation. No extrapolation or crossing sessions; reject windows failing quality checks and emit degraded status. Validate these thresholds experimentally. Use anti-alias filtering when downsampling. Never treat missing CSI as an empty room.

```json
{"schema_version":2,"window_id":"550e8400-e29b-41d4-a716-446655440001","node_id":"rx1","session_id":"550e8400-e29b-41d4-a716-446655440000","mode":"live","ts_start_us":1000000,"ts_end_us":6000000,"clock_domain":"node_monotonic","fs_hz":100,"fs_meas_hz":84.1,"shape":[52,500],"dtype":"float32","profile":"csi-window-v2","preprocess_version":"window-2.0","csi_config_id":"rx-config-1","quality":{"valid":true,"coverage":0.84,"max_gap_ms":30,"packet_loss_pct":null},"data_path":"windows/550e8400-e29b-41d4-a716-446655440001.npy"}
```

Example values are illustrative. Window UUID is unique across restarts. Store source packet sequence ranges and session ID in the local index. `data_path` is optional for in-memory inference; when present it is relative to the session data root. Use NumPy `.npy`, no pickle, C order. Reject nonfinite values, wrong shape/dtype or unknown profile. Record filter parameters, subcarrier mapping, resampling policy, hop, normalization statistics and artifact hashes. Fit normalization/PCA on training data only; freeze for inference. PCA off by default. Use identical causal preprocessing during training and live inference, or explicitly account for look-ahead latency.

Existing recording profile: mean, standard deviation (population), median, peak-to-peak and mean absolute first difference, each across time for 52 amplitudes, concatenated in that order. Apply the saved source-fitted StandardScaler once. Existing files `processed_csi.npz` and `domain_split.npz` contain recording-level features; the latter already contains scaled features. Do not scale twice. For replay use a unique recording ID, participant/session metadata and original duration rather than inventing a five-second window. Store input shape [260] and profile in the inference metadata. This profile requires its own model card.

## 4. Model Output (predictor → event engine)

The predictor accepts data AND metadata. Suggested interface:

```python
predictor = Predictor.from_artifacts(model_dir)
output = predictor.predict(x, metadata)
outputs = predictor.predict_batch(xs, metadata_list)
```

Load weights once. Validate profile, shape, dtype, finite values, preprocessing version and quality before inference. Return typed validation errors; do not issue a prediction for rejected input. Deployment input is float32 [52,500]; recording adapter accepts [260]. The model card declares whether normalization is performed by the adapter or upstream. Measure inference and end-to-end latency; proposed budget is below the one-second hop for the deployment profile.

```json
{"schema_version":2,"prediction_id":"550e8400-e29b-41d4-a716-446655440002","window_id":"550e8400-e29b-41d4-a716-446655440001","recording_id":null,"node_id":"rx1","session_id":"550e8400-e29b-41d4-a716-446655440000","mode":"live","predicted_at":"2026-12-24T12:00:06Z","model_version":"example-model-1","preprocess_version":"window-2.0","profile":"csi-window-v2","activity":"walk","activity_probs":{"fall":0.04,"jump":0.01,"sit":0.02,"stand":0.01,"walk":0.92},"fall_prob":0.04,"fall_score_source":"activity_class","confidence":0.92,"calibrated":false,"fall_calibrated":false}
```

Exactly one of window_id or recording_id identifies the input. IDs are UUIDs except configured node ID. All scores finite in [0,1]; activity probabilities sum to 1 within 1e-5. Activity is argmax with deterministic tie breaking; confidence is its score, not guaranteed correctness. Supported WiFall labels: fall, jump, sit, stand, walk. Empty and lie are future labels requiring data and validation. `unknown` is a system status, not a trained class. For multiclass models fall_prob equals activity_probs.fall; for a separate binary fall head use `fall_score_source: binary_head` and independent calibration metadata. If no fall head or class exists, fall_prob is null and fall detection is unavailable. Calibration flags are true only after held-out calibration.

Model card: model_version, preprocess_version, profile, input_shape, dtype, ordered classes, normalization ownership, fall_score_source, calibration artifacts, dataset version, participant/session split, training configuration, adaptation configuration, metrics, artifact hashes, limitations. KNN-MMD is the research method; Random Forest and KNN are baselines. A CNN may be a feature extractor, not a replacement for domain adaptation. KNN help-set selection and global/class-wise MMD use source training and labeled target support only; never fit or tune on target test data. Version adapted weights separately and record support provenance. The existing simplified KNN-MMD is not a verified reproduction of the paper.

## 5. Event (gateway → backend)

The event engine, not the predictor, decides whether to alert. Proposed event schema:

```json
{"schema_version":2,"event_id":"550e8400-e29b-41d4-a716-446655440003","ts":"2026-12-24T12:00:07Z","gateway_id":"gw1","zone":"living_room","mode":"live","type":"possible_fall","status":"Possible fall detected","confidence":0.82,"level":"warning","post_event_state":null,"action":"review","prediction_ids":["550e8400-e29b-41d4-a716-446655440002"],"window_ids":["550e8400-e29b-41d4-a716-446655440001"],"recording_ids":[],"model_version":"example-model-1","preprocess_version":"window-2.0","rules_version":"rules-2.0"}
```

UUID event ID generated once and persisted before sending; retries reuse it. UTC decision timestamp; acquisition time remains in input metadata. Zone comes from configured node mapping. Types: possible_fall, activity_change, inactivity, presence_detected, presence_lost, sensor_degraded, sensor_offline; only enable types supported by validated models/rules. Levels info/warning/critical; actions none/review/alert. Post-event state nullable or movement_detected/limited_movement/no_significant_movement; do not infer these from missing packets. Confidence nullable for non-ML health events; otherwise finite [0,1], explicitly a decision score. Prediction and input references may be empty for health events. Model/preprocessing versions nullable for health events.

Thresholds, persistence, cooldown and post-event monitoring are versioned configuration requiring validation. Overlapping windows are not independent evidence. Deduplicate repeated detections into an incident; keep incident state separate from acknowledgement. Stale or rejected data produces degraded/unknown status, not safe status. Replay events must be isolated and labeled; never dispatch real notifications. No clinical or emergency reliance until validated.

## 6. Traceability and versioning

Packet key → window/recording UUID → prediction UUID → event UUID. Keep local prediction index with input references, scores, artifact versions and quality. Preserve references even when raw data expires. Wire schema 2 changes required fields and meanings; do not accept v1 as v2 without explicit migration. Preprocessing/model/rules versions change independently. Keep a compatibility matrix and fixtures per profile. UTC timestamps use ISO 8601 Z; monotonic microseconds are never interpreted as Unix time.

## 7. Backend REST API

Base `/api/v2`, JSON, HTTPS and bearer authentication; local isolated development HTTP only. Authorize gateway identity and dashboard zone access server-side. Error envelope: `{"error":{"code":"invalid_payload","message":"..."}}`.

| Method/path | Contract |
|---|---|
| POST /events | Event from section 5; 201 new, 200 identical retry, 409 same ID different payload |
| POST /events:batch | up to 100 events; per-item status, event_id, duplicate/error |
| GET /events | filters from/to UTC, type, zone, level, mode; limit default 50 max 200; opaque cursor |
| GET /events/{event_id} | event plus backend receipt and acknowledgement metadata |
| POST /events/{event_id}/acknowledge | optional note; actor derived from authenticated identity; repeat returns existing acknowledgement |
| POST /status | authenticated gateway zone status update |
| POST /nodes/status | authenticated node health update from gateway |
| GET /status | current authorized zone states |
| GET /nodes | authorized node health |
| GET /health | 200 healthy or 503 degraded |

Event ingest response: event_id, received_at (UTC), duplicate boolean. List response: items, next_cursor (nullable); stable ordering by timestamp and event ID. Status codes: 400 malformed request, 401 unauthenticated, 403 unauthorized, 404 missing resource, 409 conflicting ID, 422 schema validation, 429 rate limit, 503 unavailable. Retry transient failures with bounded exponential backoff and durable outbox; honor Retry-After. Do not retry permanent validation failures blindly.

Zone status fields: zone, mode, activity (trained label or unknown), confidence nullable, fall_state (none/possible_fall/alert_raised/unknown), post_event_state nullable, updated_at UTC, last_event_id nullable, nodes array, quality_status (ok/degraded/offline). Node health: node_id, gateway_id, session_id, mode, online, last_seen UTC, rssi, noise_floor, channel, bw, fs_meas_hz, packet_loss_pct, firmware_version, quality_status; unavailable measurements null. Proposed heartbeat 5 s and offline after 15 s; validate against deployment. Backend determines staleness even when gateway stops reporting.

## 8. Real-time dashboard

SignalR `/hubs/monitoring` (primary); optional WebSocket `/ws/monitoring`. Server messages: EventReceived (event), StatusUpdated (zone status), NodeHealthUpdated (node health), AlertRaised (event plus channels), AlertAcknowledged (event_id, acknowledged_at, acknowledged_by). WebSocket envelope: type, sent_at UTC, payload. SignalR receives payload via named method. Subscribe/Unsubscribe accepts authorized zone IDs only; default no subscriptions until authorized. Delivery best effort; no global ordering guarantee. Deduplicate event IDs, ignore stale status updates, reconcile via REST on reconnect using inclusive timestamp/cursor and IDs. Proposed heartbeat 15 s, timeout 30 s, reconnect backoff 1–30 s.

## 9. Optional MQTT alarm integration

Current demo uses a plain activity label on a public broker; keep it as a separate legacy replay adapter only. Proposed v2 topic `safety/{deployment_id}/{node_id}/alarm` carries JSON with schema_version, event_id, mode, action, activity, issued_at, expires_at. QoS 1, no retained alarm commands, deduplicate event IDs, reject expired commands; authenticate and use TLS/private broker for real deployment. Device acknowledgement on a separate topic includes event_id, node_id, status and timestamp. Broker acknowledgement alone is not device acknowledgement. On disconnect show unavailable state; do not silently claim safety. Define alarm latching and acknowledgement behavior before physical use. Wokwi demo may use public broker only for non-sensitive replay data.

## 10. Storage and retention

PostgreSQL proposed. Store events with UUID primary key, schema_version, decision/receipt timestamps, gateway, zone, mode, type, level, confidence nullable, full JSONB payload, acknowledgement actor/time/note. Index zone/mode/time and unacknowledged critical events. Node status history keyed by node/session/timestamp; latest zone status keyed by deployment/zone/mode. Persist gateway outbox and local prediction/window indices. Raw CSI and windows stay on edge; no raw CSI in dashboard or public MQTT. Proposed retention: raw debugging data 24 h, node history 7 days, events 90 days, anonymized aggregate counts one year, subject to consent and team approval. Encrypt sensitive storage, restrict access, and document deletion. Research datasets retained separately under their applicable license and consent.

## 11. Evaluation and acceptance

Use participant/session-separated splits before windowing; avoid overlapping train/test windows. Evaluate held-out participants and multiple seeds, report per-participant and aggregate metrics, class distribution, balanced accuracy, macro F1, fall recall, precision, false alarms and missed falls. For continuous recordings report false alarms per hour and event-level latency; recording-level false positive rate is not false alarms/hour. Compare source-only, target-only few-shot and KNN-MMD on identical splits; use separate validation for tuning/calibration. ID2 dominates WiFall; report this imbalance. Existing 2-shot per target participant split is a preliminary experiment, not final evidence. Current replay uses full recordings, not streaming windows. No claim of future-fall prediction is supported by activity classification alone.

Acceptance fixtures: valid/invalid CSI length and pair order; unknown configuration; invalid first word; duplicate/out-of-order packets; reboot; timestamp gaps; resampling shape; invalid quality; model metadata mismatch; probability validation; replay isolation; duplicate event retry; authorization; reconnect reconciliation; expired MQTT command; end-to-end latency. Hardware capture and cross-room evaluation remain pending.

## 12. Ownership and approval

Hardware track owns packet/config/transport; data track owns preprocessing and fixtures; ML track owns predictor, adaptation and metrics; backend/dashboard track owns event ingestion, status, real-time channel and storage. Event rules jointly owned by ML and backend. Changes require a PR, producer/consumer review, migration plan, updated fixtures and explicit approval. Keep v1 available during migration only through explicit compatibility adapters.

Team decisions pending: verified ESP-IDF/LTF mapping; traffic rate and window/hop/quality thresholds; deployment input profile; label expansion; model and adaptation protocol; alert thresholds and incident lifecycle; authentication and retention; MQTT alarm integration. All numerical defaults in this document are proposals unless identified as observed experiment results.

## References

- Original team draft: https://github.com/HamdySameh55/predictive-ai-safety-system/blob/main/contracts/contracts.md
- Espressif CSI guide: https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/wifi.html
- ESP-CSI: https://github.com/espressif/esp-csi
- WiFall: https://huggingface.co/datasets/RS2002/WiFall
- KNN-MMD: https://arxiv.org/abs/2412.04783
- Wokwi networking: https://docs.wokwi.com/guides/esp32-wifi
