# CSI Data Contracts

This document defines the data contracts exchanged across the CSI-based activity and fall detection pipeline.

The system follows four main data stages:

```text
ESP32
  │
  │ CSI Packet
  ▼
Gateway
  │
  │ Window
  ▼
Preprocessing / Models
  │
  │ Model Output
  ▼
Gateway / Backend
  │
  │ Event
  ▼
Dashboard / Alert System
```

---

---

## Document Status

**Version:** 1.1 (draft for team review)  
**Base:** version 1.0, unchanged in substance  
**Purpose:** make each of the four stages concrete enough to implement, without changing what version 1.0 already defines

Version 1.0 defines the data shapes. It leaves the values, the transport, the API and the storage to implementation. This version adds them in the same order as the four stages, and marks every value it chose with **[proposal]**.

### Who Reads What

| Track | Read | Implement | Decide |
| ------------------- | ------------------------ | ------------------------------------------------------ | ------------------------------- |
| A — Hardware & Signal | sections 1, 2 | packet framing, UDP transport, window layout, artefacts | items 1-7 in *Needs team decision* |
| B — Machine Learning | sections 2, 3 | window input, predictor interface, model card | items 7-11 |
| C — Backend & Dashboard | sections 4, 10, 11, 12 | REST endpoints, real-time messages, storage | items 12-19 |
| D — Data & Evaluation | sections 2, 7 | window artefacts, versioned fixtures | items 6-8 |
| Project lead | section 13 | the change procedure | item 20 |

### What Changed

| What was missing | Where it is now |
| --------------------------------------------------- | --------------------------------------- |
| Acquisition rate, CSI encoding, packet size, transport | section 1, after *Purpose* |
| Layout, shape, dtype, normalisation, artefacts | section 2, after *Purpose* |
| Callable interface for the model | section 3, after *Example Interpretation* |
| Rules for generating an Event | section 4, after *Example Event Types* |
| Version scope per contract | section 7, after *Versioning* |
| REST API, real-time channel, storage, change procedure | sections 10 to 13 |

All proposals are collected at the end, under *Needs team decision*, one line each, with a recommended default.

## 1. CSI Packet

### ESP32 → Gateway

The CSI Packet contains raw Wi-Fi Channel State Information (CSI) and metadata collected by the ESP32 receiver.

### Example

```json
{
  "schema_version": 1,
  "node_id": "rx1",
  "seq": 10234,
  "ts_us": 123456789,
  "rssi": -48,
  "noise_floor": -92,
  "channel": 6,
  "bw": 20,
  "len": 128,
  "csi": [0, 0, 12, -5]
}
```

### Fields

| Field            | Type    | Description                               |
| ---------------- | ------- | ----------------------------------------- |
| `schema_version` | integer | Version of the packet schema              |
| `node_id`        | string  | Unique ID of the ESP32 receiver           |
| `seq`            | integer | Sequential packet number                  |
| `ts_us`          | integer | Timestamp in microseconds                 |
| `rssi`           | integer | Received Signal Strength Indicator in dBm |
| `noise_floor`    | integer | Estimated noise floor in dBm              |
| `channel`        | integer | Wi-Fi channel used for CSI acquisition    |
| `bw`             | integer | Channel bandwidth in MHz                  |
| `len`            | integer | Length of the CSI payload                 |
| `csi`            | array   | Raw CSI values                            |

### Purpose

The CSI packet is the lowest-level data unit in the system.

It is used to:

* Collect CSI measurements.
* Track packet sequence numbers.
* Monitor packet loss.
* Monitor RSSI and noise floor.
* Preserve timing information.
* Provide raw CSI data for preprocessing.

---

### Acquisition Rate and Timing

Version 1.0 does not state the acquisition rate. The values it already uses fix it:

```text
Target sample rate:  100 Hz      (one CSI sample every 10 ms)
Window duration:     5.0 s       (500 samples at 100 Hz)
Samples per window:  500
```

`fs_hz = 100` and `shape = [52, 500]` in section 2 give 500 samples, and the window example spans `123400000` to `128400000` µs, which is exactly 5.0 s.

Rules:

* One CSI sample is one CSI Packet, and one received Wi-Fi frame at the receiver node.
* CSI is produced only for frames that are actually received, so the rate is driven by traffic, not by a timer inside the node. Each node is targeted by a traffic source that sends one small UDP datagram (100-byte payload) every 10 ms. **[proposal]**
* The nominal period is never assumed. Timing comes from `ts_us`, and the measured rate over a window is:

```text
fs_meas = (n_samples - 1) * 1e6 / (ts_last_us - ts_first_us)
```

* `fs_meas` is published per node in the node status (section 12) and is expected to stay within 10% of `fs_hz`. **[proposal]**
* A window is emitted only when it holds 500 samples inside its 5.0 s span. A short window is not padded. The gap is logged as `sampling_rate_low` and shows in the node status. **[proposal]**
* If the hardware settles at a rate other than 100 Hz, the window keeps its 5.0 s duration, the measured `fs_hz` is written into the Window, and the models are retrained at that rate. Resampling is not applied silently.

### CSI Array Encoding

`csi` is a flat array of `int8` values, two per subcarrier, in ascending subcarrier order. The pair order in this draft is **[imag, real]**, the layout of the ESP-IDF CSI buffer. **[proposal]** It must be confirmed against the IDF version the firmware builds with, before the gateway decodes it.

| Property | Value | Source |
| ------------------------------- | ---------------------- | --------------------------------- |
| Element type | `int8` (-128 to 127) | section 1 example |
| Values per subcarrier | 2 (imaginary, real) | **[proposal]** |
| Subcarriers per sample, HT20 | 64 | 20 MHz, 64-point FFT |
| Values per sample, HT20 | 128 | `len = 128` in section 1 |
| Usable subcarriers after preprocessing | 52 | `shape = [52, 500]` in section 2 |
| Values per sample, HT40 | 256 | **[proposal]**, only if 40 MHz is used |

For subcarrier `k`:

```text
imag = csi[2k]
real = csi[2k + 1]

H_k         = real + j * imag
amplitude_k = sqrt(real^2 + imag^2)
phase_k     = atan2(imag, real)
```

Decoding the four values in the section 1 example:

```text
csi = [0, 0, 12, -5]

subcarrier 0:  imag = 0,   real = 0   ->  H = 0 + 0j      amplitude 0.0
subcarrier 1:  imag = 12,  real = -5  ->  H = -5 + 12j    amplitude 13.0, phase 112.6 degrees (1.97 rad)
```

Two points about that example:

* `len = 128` is authoritative. The four values shown are abbreviated for readability.
* The 52 of 64 subcarriers are selected in preprocessing, not in the packet. The packet always carries every subcarrier the driver reports, so the raw sample stays complete and the selection can change without a firmware change.

Of the 64 HT20 subcarriers, 52 carry data and pilots (48 data + 4 pilot). The guard band and the DC subcarrier are what get dropped. **[proposal]** The exact indices must be taken from the driver's own ordering, because the ESP32 reports FFT order including guard and DC bins.

### Packet Size and Framing

Version 1.0 shows the packet as JSON. This section keeps that and adds a binary frame. The JSON form is the MVP default.

**JSON datagram.** One datagram per packet. A full HT20 packet with 128 CSI values is about 600 bytes compact (607 bytes measured for a representative packet). Pretty-printed JSON is about 1 KB and is not used on the wire.

**Binary frame** **[proposal]**. A fixed 24-byte header followed by the raw `int8` payload:

```text
offset  size  field
------  ----  --------------------------------------------------
0       2     magic = 0x4353 ("CS"), little endian
2       1     schema_version
3       1     flags (bit 0 = batched, bits 1-7 reserved and zero)
4       2     node_index (index into the gateway's node table)
6       4     seq
10      8     ts_us
18      1     rssi (int8, dBm)
19      1     noise_floor (int8, dBm)
20      1     channel
21      1     bw (MHz)
22      2     len (bytes of CSI payload)
24      len   csi payload, int8, [imag, real] pairs
```

One HT20 sample is therefore 152 bytes of UDP payload, and 180 bytes on the wire with IPv4 and UDP headers.

| Framing | Payload per sample | Wire per sample | 3 nodes at 100 Hz |
| ------- | ------------------ | --------------- | -------------------- |
| JSON | ~607 B | ~635 B | ~190 KB/s (1.5 Mbit/s) |
| Binary | 152 B | 180 B | 54 KB/s (0.43 Mbit/s) |

Both fit a dedicated Wi-Fi link comfortably. JSON is recommended for the MVP because it matches the existing example and is readable in Wireshark. The binary frame is the option if parsing 300 packets per second puts pressure on the gateway CPU. **[proposal]**

### Transport

| Item | Value |
| ------------------ | --------------------------------------- |
| Protocol | UDP |
| Direction | node to gateway, unicast |
| Gateway port | 5005 **[proposal]** |
| Batching | off for the MVP, one datagram per packet **[proposal]** |
| Acknowledgement | none |
| Loss detection | `seq` gaps, per node |
| Receive buffer | 4 MB socket buffer on the gateway **[proposal]** |

* `features_dependencies_tracks.md` already names UDP for F1. This section only fixes the port and the framing.
* UDP is used because a lost CSI sample is cheaper than a late one. Retransmission would deliver samples out of order and break the even time grid the window depends on.
* Packet loss over a window is measured, not assumed:

```text
loss_pct = (1 - n_received / (seq_last - seq_first + 1)) * 100
```

* `node_id` is a string such as `rx1` in JSON. In the binary frame it is a 16-bit `node_index`, mapped to that string by the gateway's node table (`config/nodes.json`). **[proposal]**
* Nodes and the gateway use static addresses or DHCP reservations on a fixed channel, with the access point set to HT20. The example uses channel 6 at 20 MHz. **[proposal]**
* MTU is not a concern: the largest frame here is about 650 bytes, well below the 1472-byte limit, so no IP fragmentation occurs.

### One Sample to One Window

```text
ESP32 rx1
  seq 10234, ts_us 123456789, 128 CSI values
        │
        ▼
gateway, UDP port 5005
  seq gap check, ts_us kept
        │
        ▼
buffer 500 consecutive samples for rx1
  ts 123400000 .. 128400000 (5.0 s), fs_meas 100.0 Hz
        │
        ▼
preprocessing (section 2)
  window 4021, shape [52, 500], float32
```


# 2. Window

### Preprocessing → Models

A Window represents a fixed-size segment of processed CSI data prepared for machine learning inference.

### Example

```json
{
  "schema_version": 1,
  "window_id": 4021,
  "node_id": "rx1",
  "ts_start_us": 123400000,
  "ts_end_us": 128400000,
  "fs_hz": 100,
  "shape": [52, 500],
  "dtype": "float32",
  "preprocess_version": "v1",
  "data_path": "windows/4021.npy"
}
```

### Fields

| Field                | Type    | Description                                |
| -------------------- | ------- | ------------------------------------------ |
| `schema_version`     | integer | Version of the window schema               |
| `window_id`          | integer | Unique identifier for the processed window |
| `node_id`            | string  | Source ESP32 receiver ID                   |
| `ts_start_us`        | integer | Window start timestamp                     |
| `ts_end_us`          | integer | Window end timestamp                       |
| `fs_hz`              | integer | Sampling frequency in Hz                   |
| `shape`              | array   | Shape of the processed data                |
| `dtype`              | string  | Data type of the stored values             |
| `preprocess_version` | string  | Version of preprocessing pipeline          |
| `data_path`          | string  | Path to the `.npy` data file               |

### Data Shape

```text
[52, 500]
```

This indicates that the processed window contains:

* `52` CSI-related features/subcarriers/channels
* `500` time samples

The exact interpretation of the first dimension depends on the CSI preprocessing configuration.

### Purpose

The Window provides a standardized input format for machine learning models.

The preprocessing stage can include operations such as:

```text
Raw CSI
   ↓
Cleaning
   ↓
Filtering
   ↓
Normalization
   ↓
Windowing
   ↓
Feature Tensor
   ↓
Model
```

---

### Window Layout

**In memory.** One window is a NumPy array:

| Property | Value |
| -------- | ---------------------------------------- |
| Type | `numpy.ndarray` |
| dtype | `float32` |
| shape | `(52, 500)` |
| order | C |
| axis 0 | subcarrier index, ascending, 52 usable HT20 subcarriers |
| axis 1 | time, 500 consecutive samples at 100 Hz = 5.0 s |

A batch adds a leading axis, `(B, 52, 500)`. Inference on a single window accepts either `(52, 500)` or `(1, 52, 500)`; the interface in section 3 takes both.

The first axis holds subcarriers rather than an opaque feature vector because the 1D-CNN convolves along time and treats subcarriers as channels. If PCA is enabled in preprocessing, the first axis becomes the number of principal components `k`, and the Window's `shape` records `[k, 500]`. This settles the sentence in version 1.0 that says the first dimension depends on the preprocessing configuration: the meaning is whatever `preprocess_version` says, and `shape` is the authority.

### On-Disk Layout

```text
data/<session_id>/
  windows/
    rx1/
      4021.npy
      4022.npy
    rx2/
      4021.npy
  windows/index.jsonl
```

| Item | Rule |
| -------------------- | ------------------------------------------------------ |
| File format | `.npy`, written with `numpy.save`, `allow_pickle=False` |
| dtype on disk | `float32`, C order |
| Path in the Window | relative to the data root, never absolute |
| Index | `windows/index.jsonl`, one Window object per line, append-only |

A directory per recording session keeps the leakage-safe splits that F2 requires possible: a split can be made by `session_id` without touching individual windows.

`window_id` is a monotonically increasing integer per gateway run, and `(node_id, ts_start_us)` is the natural key used for lookup and de-duplication. **[proposal]**

### Normalisation

The pipeline order follows `docs/methodology.md`:

```text
raw CSI
  -> amplitude / phase
  -> Hampel filter
  -> low-pass filter
  -> PCA (optional)
  -> windowing (52 x 500)
  -> normalisation
  -> float32 array
```

Normalisation is a per-subcarrier z-score with statistics computed on the training split only **[proposal]**:

```text
x_norm[k, t] = (x[k, t] - mean[k]) / std[k]
```

* `mean` and `std` are stored once, in `norm_stats.npz`, and loaded unchanged at inference. The same numbers must be used in training and in deployment, which is the mismatch F3 warns about.
* Normalisation is not recomputed per window at inference. A per-window z-score would remove the absolute amplitude difference between an empty room and an occupied one, which is the signal the activity model needs.
* A `std` of zero, or below `1e-6`, is replaced by `1.0`, so a dead subcarrier does not divide by zero. **[proposal]**

### Preprocessing Artefacts

```text
artifacts/preprocess/v1/
  config.json      preprocess_version, fs_hz, window_len, hop, filter settings, pca on/off
  norm_stats.npz   mean[52], std[52], float32
  pca.npz          components, mean (only when PCA is enabled)
```

* `config.json` is the single source of truth for `shape`. A Window whose `shape` disagrees with the config is rejected at the model boundary.
* `preprocess_version` is bumped whenever any of these artefacts changes in a way that changes the numbers a model sees: filter settings, window length, hop, normalisation statistics, PCA.
* Window stride is 250 samples (50% overlap, one window every 2.5 s) for training, and 500 samples (no overlap, one window every 5.0 s) for inference. **[proposal]** Overlap buys more training examples; at inference it only multiplies compute.


# 3. Model Output

### Models → Gateway / Backend

The Model Output contains the prediction generated by the machine learning model for a specific CSI window.

### Example

```json
{
  "schema_version": 1,
  "window_id": 4021,
  "ts_us": 128400000,
  "model_version": "cnn-0.1",
  "activity": "walk",
  "activity_probs": {
    "empty": 0.02,
    "walk": 0.92,
    "stand": 0.02,
    "sit": 0.02,
    "lie": 0.02
  },
  "fall_prob": 0.04,
  "confidence": 0.92,
  "calibrated": false
}
```

### Fields

| Field            | Type    | Description                                              |
| ---------------- | ------- | -------------------------------------------------------- |
| `schema_version` | integer | Version of the model-output schema                       |
| `window_id`      | integer | ID of the input CSI window                               |
| `ts_us`          | integer | Prediction timestamp                                     |
| `model_version`  | string  | Version of the ML model                                  |
| `activity`       | string  | Predicted activity                                       |
| `activity_probs` | object  | Probability for each supported activity                  |
| `fall_prob`      | float   | Estimated probability of a fall                          |
| `confidence`     | float   | Confidence associated with the prediction                |
| `calibrated`     | boolean | Indicates whether the probabilities have been calibrated |

### Supported Activities

The current example supports:

```text
empty
walk
stand
sit
lie
```

### Example Interpretation

The model output:

```json
"activity": "walk",
"confidence": 0.92
```

means that the model predicts the person is walking with a confidence value of `0.92`.

The fall probability is:

```json
"fall_prob": 0.04
```

which represents the model's estimated fall probability for this window.

---

### Callable Interface

```python
from ml.inference.predictor import Predictor

predictor = Predictor.from_artifacts("artifacts/model/cnn-0.1")
out = predictor.predict(window)     # dict
out = predictor.predict(batch)      # list of dict
```

| Item | Contract |
| -------------- | ----------------------------------------------------------------- |
| Module | `ml/inference/predictor.py` **[proposal]** |
| Entry point | `Predictor.from_artifacts(model_dir)`, then `.predict(x)` **[proposal]** |
| Input | `numpy.ndarray`, `float32`, `(52, 500)` or `(B, 52, 500)`, already normalised |
| Output | `dict` for one window, `list[dict]` for a batch, each matching section 3 |
| State | artefacts loaded once at construction, never per call |
| Errors | `ValueError` on wrong shape, wrong dtype, or a `preprocess_version` mismatch |
| Budget | returns within the hop interval: 5.0 s without overlap, 2.5 s at 50% overlap |

* The predictor does not read files, download anything, or reload weights inside `predict`. The gateway calls it in-process, on the same machine.
* A wrong shape raises instead of being reshaped or padded. A silent reshape would break the traceability in section 8, because the output would point at a window that was never classified as sent.
* The edge build may run the same signature through ONNX Runtime, as F8 proposes. Input, output and errors stay identical, so the gateway code does not change.

### Model Card

Each model directory carries the facts the gateway needs, so no version is hardcoded in code:

```json
{
  "model_version": "cnn-0.1",
  "preprocess_version": "v1",
  "input_shape": [52, 500],
  "classes": ["empty", "walk", "stand", "sit", "lie"],
  "calibrated": false,
  "trained_at": "2026-12-01T00:00:00Z",
  "artifacts": ["model.onnx", "norm_stats.npz"]
}
```

The values above are illustrative. Only the field names are part of this contract.

### Version and Calibration Rules

* `model_version` comes from the model card and is copied into every Model Output. The caller never sets it.
* `preprocess_version` in the card must equal the `preprocess_version` of the artefacts the gateway loaded. A mismatch is a startup error, not a warning.
* `calibrated` is `true` only when a calibration step, for example temperature scaling, was fitted on held-out validation data and stored with the model. It is `false` otherwise, including for a model whose probabilities happen to look reasonable.
* `confidence` is the probability of the predicted class, that is `activity_probs[activity]`. The section 3 example is consistent with this: `walk` at `0.92` with `confidence: 0.92`. **[proposal]**
* `fall_prob` is separate from `activity_probs` and is not the sum of any of them. F6 owns the thresholds; `calibrated` tells F6 whether probabilities from two models can be compared at the same threshold.


# 4. Event

### Gateway → Backend / Dashboard

An Event represents a higher-level system decision generated from model outputs and system rules.

Unlike the Model Output, which represents an ML prediction, an Event represents something that should be communicated to the backend or dashboard.

### Example

```json
{
  "schema_version": 1,
  "event_id": "b3f1c2e0-0000-0000-0000-000000000000",
  "ts": "2026-09-19T10:15:00Z",
  "gateway_id": "gw1",
  "zone": "living_room",
  "type": "possible_fall",
  "status": "Possible Fall Detected",
  "confidence": 0.94,
  "level": "critical",
  "post_event_state": "limited_movement",
  "action": "alert"
}
```

### Fields

| Field              | Type               | Description                            |
| ------------------ | ------------------ | -------------------------------------- |
| `schema_version`   | integer            | Version of the event schema            |
| `event_id`         | UUID/string        | Unique event identifier                |
| `ts`               | ISO 8601 timestamp | Event timestamp                        |
| `gateway_id`       | string             | Gateway that generated the event       |
| `zone`             | string             | Physical zone where the event occurred |
| `type`             | string             | Event type                             |
| `status`           | string             | Human-readable event status            |
| `confidence`       | float              | Confidence associated with the event   |
| `level`            | string             | Event severity level                   |
| `post_event_state` | string             | Detected state after the event         |
| `action`           | string             | Action triggered by the event          |

### Example Event Types

```text
possible_fall
activity_change
inactivity
presence_detected
presence_lost
```

The supported event types should be defined by the system requirements.

---

### Event Generation Rules

* The Event is produced by the Event Engine on the gateway, from model outputs plus the rules in F6. The model never emits an Event directly, so a model change alone cannot change what reaches the dashboard.
* `event_id` is a UUIDv4 generated once, when the decision is made, and reused on every retry. It is the idempotency key for the ingest endpoint in section 10.
* `confidence` on an Event is the decision confidence from F6, which may differ from the model's `confidence`. Both are kept: the Event keeps the decision value, the Model Output keeps the model value.
* `ts` is the time of the decision, in UTC, ISO 8601 with a `Z` suffix.
* `zone` uses lowercase snake_case from a fixed list: `living_room`, `bedroom`, `kitchen`, `bathroom`, `hallway`. **[proposal]**
* `post_event_state` uses the three states from `docs/architecture.md`: `movement_detected`, `limited_movement`, `no_significant_movement`, and `null` when no post-event monitoring is active. **[proposal]** on the exact spelling, because the documents write them as "Movement Detected" and so on.
* `level` is `info`, `warning` or `critical`. Only `critical` raises an alert. **[proposal]**
* The backend stores the Event plus its own fields (`received_at`, `acknowledged_at`, `acknowledged_by`). Those three are not part of the wire contract and never travel from the gateway.


# 5. End-to-End Data Flow

The complete pipeline can be represented as:

```text
┌──────────────┐
│    ESP32     │
│ CSI Receiver │
└──────┬───────┘
       │
       │ CSI Packet
       ▼
┌──────────────┐
│   Gateway    │
│              │
│ Acquisition  │
│ Monitoring   │
└──────┬───────┘
       │
       │ Raw CSI
       ▼
┌──────────────┐
│ Preprocessing │
│              │
│ Filtering    │
│ Normalization│
│ Windowing    │
└──────┬───────┘
       │
       │ Window
       ▼
┌──────────────┐
│ ML Model     │
│              │
│ CNN / Model  │
└──────┬───────┘
       │
       │ Model Output
       ▼
┌──────────────┐
│ Event Engine │
│              │
│ Rules + ML   │
└──────┬───────┘
       │
       │ Event
       ▼
┌──────────────┐
│ Backend      │
│ / Dashboard  │
└──────────────┘
```

---

# 6. Relationship Between Messages

Each stage is connected through identifiers and timestamps.

```text
CSI Packet
    │
    │ node_id + timestamp
    ▼
Window
    │
    │ window_id
    ▼
Model Output
    │
    │ prediction + confidence
    ▼
Event
```

For example:

```text
node_id = rx1
       │
       ▼
window_id = 4021
       │
       ▼
model_version = cnn-0.1
       │
       ▼
activity = walk
       │
       ▼
fall_prob = 0.04
       │
       ▼
Event Engine
       │
       ▼
possible_fall / alert
```

---

# 7. Versioning

All contracts contain:

```json
"schema_version": 1
```

This allows the format to evolve without breaking older components.

For example:

```text
schema_version: 1
```

can later become:

```text
schema_version: 2
```

when fields or structures change.

The model output also contains:

```json
"model_version": "cnn-0.1"
```

while preprocessing uses:

```json
"preprocess_version": "v1"
```

This makes it possible to identify exactly which preprocessing pipeline and model produced a prediction.

---

### Version Scope

Each contract carries its own version, and they move independently:

| Contract | Version field | Bumped when |
| --------------------- | --------------------- | ---------------------------------------------------- |
| CSI Packet | `schema_version` | the packet fields or the CSI encoding change |
| Window | `schema_version` | the Window fields change; `preprocess_version` covers the numbers |
| Model Output | `schema_version` | the output fields change; `model_version` covers the model |
| Event | `schema_version` | the Event fields or the event-type vocabulary change |
| REST API | path prefix `/api/v1` | a request or response shape changes |
| Storage | migration number | the table columns change |

`schema_version` describes the shape, not the contents. A new model, a new filter setting or a new threshold changes no `schema_version`.


# 8. Data Traceability

The system should maintain traceability from the raw CSI data to the final event.

```text
ESP32 Packet
     │
     ├── node_id
     ├── seq
     └── ts_us
          │
          ▼
      Window
          │
          ├── window_id
          ├── node_id
          ├── ts_start_us
          └── ts_end_us
                │
                ▼
          Model Output
                │
                ├── window_id
                ├── model_version
                ├── activity
                └── fall_prob
                      │
                      ▼
                    Event
                      │
                      ├── event_id
                      ├── gateway_id
                      ├── zone
                      └── action
```

This traceability is important for:

* Debugging.
* Model evaluation.
* Reproducing predictions.
* Investigating false positives and false negatives.
* Monitoring system performance.
* Auditing generated events.

---

# 9. Summary

The system uses four primary data contracts:

| Stage | Message      | Direction                   | Main Purpose                 |
| ----- | ------------ | --------------------------- | ---------------------------- |
| 1     | CSI Packet   | ESP32 → Gateway             | Raw CSI acquisition          |
| 2     | Window       | Preprocessing → Models      | ML-ready CSI data            |
| 3     | Model Output | Models → Gateway/Backend    | Activity and fall prediction |
| 4     | Event        | Gateway → Backend/Dashboard | System-level event and alert |

The contracts provide a structured interface between hardware acquisition, preprocessing, machine learning, event processing, and the backend/dashboard.

---

# 10. Backend REST API

Sections 1 to 4 describe what travels between the components. Sections 10 to 13 describe how it travels between the gateway, the backend and the dashboard, and how the result is stored.

```text
gateway  ── HTTP POST ──▶  backend  ── REST + real-time ──▶  dashboard
```

### Base URL and Conventions

| Item | Value |
| ------------------ | ------------------------------------------------------ |
| Base URL | `http://<backend-host>:8000/api/v1` **[proposal]** |
| Content type | `application/json; charset=utf-8` |
| Auth, gateway | `Authorization: Bearer <ingest-token>` **[proposal]** |
| Auth, dashboard | `Authorization: Bearer <session-token>` **[proposal]** |
| Time | all timestamps UTC, ISO 8601 with `Z` |
| IDs | UUID strings, lowercase, hyphenated |

The prototype runs inside one home network. If the backend is ever reachable from outside it, the base URL becomes HTTPS and the token stays mandatory. **[proposal]**

### Error Envelope

Every non-2xx response has the same shape:

```json
{
  "error": {
    "code": "invalid_event_type",
    "message": "Unknown event type: trip"
  }
}
```

| Status | Meaning |
| ------ | ------------------------------------------------------------------------ |
| 400 | malformed JSON, or an invalid query parameter |
| 401 | missing or invalid token |
| 404 | unknown `event_id` or `node_id` |
| 409 | conflict with the current state, for example an event already acknowledged |
| 422 | well-formed JSON that breaks the contract: unknown type, missing field, out-of-range value |
| 429 | rate limit exceeded |
| 503 | backend not ready, the gateway should retry |

### 10.1 Ingest: Gateway to Backend

**POST /events**

The body is one Event, exactly as defined in section 4.

```json
{
  "schema_version": 1,
  "event_id": "b3f1c2e0-7f4a-4c1e-9a2b-1d3c5e7f9a01",
  "ts": "2026-09-19T10:15:00Z",
  "gateway_id": "gw1",
  "zone": "living_room",
  "type": "possible_fall",
  "status": "Possible Fall Detected",
  "confidence": 0.94,
  "level": "critical",
  "post_event_state": "limited_movement",
  "action": "alert"
}
```

Response, 201:

```json
{
  "event_id": "b3f1c2e0-7f4a-4c1e-9a2b-1d3c5e7f9a01",
  "received_at": "2026-09-19T10:15:00.412Z",
  "duplicate": false
}
```

| Status | When | Body |
| ------ | ---------------------------------------------- | ------------------------------------------ |
| 201 | new event stored | `event_id`, `received_at`, `duplicate: false` |
| 200 | this `event_id` is already stored | the same body with `duplicate: true` |
| 400 | body is not valid JSON | error envelope |
| 401 | bad token | error envelope |
| 422 | unknown `type`, missing required field, `confidence` outside 0..1 | error envelope |
| 429 | more than 60 requests per minute from one gateway | error envelope |
| 503 | database unavailable | error envelope |

A duplicate returns 200 and not 409 on purpose: the gateway retries after a network failure, and a retry must not look like an error. **[proposal]**

**POST /events:batch** **[proposal]**

The body is `{"events": [ ... ]}`, at most 100 Events.

Response, 200:

```json
{
  "results": [
    {"event_id": "b3f1c2e0-7f4a-4c1e-9a2b-1d3c5e7f9a01", "status": 201, "duplicate": false},
    {"event_id": "c4a2d3f1-8b5c-4d2f-8e3a-2c4d6e8f0a12", "status": 422, "error": {"code": "invalid_event_type", "message": "Unknown event type: trip"}}
  ]
}
```

Each item succeeds or fails on its own, so one bad Event does not discard the rest.

### 10.2 Read: Dashboard to Backend

**GET /events**

| Query parameter | Type | Default | Notes |
| --------------- | ----------------- | ----------- | -------------------------------------- |
| `from` | ISO 8601 | 24 h ago | inclusive |
| `to` | ISO 8601 | now | inclusive |
| `type` | string, repeated | all | one or more event types |
| `zone` | string, repeated | all | |
| `level` | string, repeated | all | |
| `limit` | integer | 50 | max 200 |
| `cursor` | string | none | from the previous response |

Response, 200:

```json
{
  "items": [
    {
      "schema_version": 1,
      "event_id": "b3f1c2e0-7f4a-4c1e-9a2b-1d3c5e7f9a01",
      "ts": "2026-09-19T10:15:00Z",
      "gateway_id": "gw1",
      "zone": "living_room",
      "type": "possible_fall",
      "status": "Possible Fall Detected",
      "confidence": 0.94,
      "level": "critical",
      "post_event_state": "limited_movement",
      "action": "alert",
      "acknowledged_at": null
    }
  ],
  "next_cursor": "eyJ0cyI6IjIwMjYtMDktMTlUMTA6MTU6MDBaIn0"
}
```

| Status | When |
| ------ | ------------------------------------------------------------------ |
| 200 | list returned, possibly empty |
| 400 | `from` later than `to`, bad timestamp, `limit` above 200 |
| 401 | bad token |

**GET /events/{event_id}** returns 200 with one Event, including `acknowledged_at`; 404 if unknown; 401 without a token.

**POST /events/{event_id}/acknowledge**

```json
{"acknowledged_by": "hamdy", "note": "called, she is fine"}
```

| Status | When |
| ------ | --------------------------------------------------------------------- |
| 200 | updated Event returned |
| 404 | unknown `event_id` |
| 409 | already acknowledged; the body carries the existing `acknowledged_at` |
| 422 | missing `acknowledged_by` |

`note` is optional. Only the dashboard acknowledges events; the gateway never acknowledges its own. **[proposal]**

**GET /status** returns the current state per zone:

```json
{
  "updated_at": "2026-09-19T10:15:02Z",
  "zones": [
    {
      "zone": "living_room",
      "activity": "walk",
      "confidence": 0.92,
      "fall_state": "none",
      "post_event_state": null,
      "last_event_id": "b3f1c2e0-7f4a-4c1e-9a2b-1d3c5e7f9a01",
      "last_event_at": "2026-09-19T10:15:00Z",
      "nodes": ["rx1", "rx2"]
    }
  ]
}
```

`fall_state` is `none`, `possible_fall` or `alert_raised`. **[proposal]**

**GET /nodes** returns node health:

```json
{
  "nodes": [
    {
      "node_id": "rx1",
      "online": true,
      "last_seen": "2026-09-19T10:15:01Z",
      "rssi": -48,
      "noise_floor": -92,
      "channel": 6,
      "bw": 20,
      "fs_meas_hz": 99.4,
      "packet_loss_pct": 0.8,
      "firmware_version": "0.1.0"
    }
  ]
}
```

**GET /health**

```json
{"status": "ok", "version": "1.1", "uptime_s": 4210}
```

Returns 503 with `{"status": "degraded"}` when the database or the event stream is down.



# 11. Real-Time Channel

### Choice

F7 names SignalR/WebSocket. This contract fixes SignalR as the primary channel, with a plain WebSocket endpoint for a dashboard that is not .NET. **[proposal]**

| Item | Value |
| --------------- | ------------------------------------------------------------------ |
| SignalR hub | `/hubs/monitoring`, hub class `MonitoringHub` |
| Plain WebSocket | `/ws/monitoring` |
| Heartbeat | server pings every 15 s; the client treats the link as dead after 30 s of silence |
| Reconnect | exponential backoff from 1 s to 30 s, no limit on attempts |
| Replay | none. On reconnect the client re-reads `GET /status` and `GET /events?from=<ts of its last event>` |

### Hub Methods

Server to client:

| Method | Payload | When |
| ---------------------- | ----------------------- | --------------------------------------------- |
| `EventReceived` | Event | every Event stored, any level |
| `StatusUpdated` | zone status object | at most once per zone per 500 ms **[proposal]** |
| `NodeHealthUpdated` | node status object | once per 30 s per node |
| `AlertRaised` | Event plus `alert_channels` | an Event with `level: critical` |
| `AlertAcknowledged` | `event_id`, `acknowledged_at`, `acknowledged_by` | after an acknowledgement |

Client to server:

| Method | Argument | Effect |
| ------------- | -------------------- | ---------------------------------- |
| `Subscribe` | `string[] zoneIds` | receive messages for these zones only |
| `Unsubscribe` | `string[] zoneIds` | stop receiving them |

A client that never calls `Subscribe` receives every zone. **[proposal]**

### Message Shapes

`EventReceived`:

```json
{
  "type": "EventReceived",
  "sent_at": "2026-09-19T10:15:00.415Z",
  "payload": {
    "schema_version": 1,
    "event_id": "b3f1c2e0-7f4a-4c1e-9a2b-1d3c5e7f9a01",
    "ts": "2026-09-19T10:15:00Z",
    "gateway_id": "gw1",
    "zone": "living_room",
    "type": "possible_fall",
    "status": "Possible Fall Detected",
    "confidence": 0.94,
    "level": "critical",
    "post_event_state": "limited_movement",
    "action": "alert"
  }
}
```

`AlertRaised`:

```json
{
  "type": "AlertRaised",
  "sent_at": "2026-09-19T10:15:00.420Z",
  "payload": {
    "event_id": "b3f1c2e0-7f4a-4c1e-9a2b-1d3c5e7f9a01",
    "zone": "living_room",
    "confidence": 0.94,
    "post_event_state": "limited_movement",
    "alert_channels": ["dashboard", "telegram"],
    "event": {
      "schema_version": 1,
      "event_id": "b3f1c2e0-7f4a-4c1e-9a2b-1d3c5e7f9a01",
      "ts": "2026-09-19T10:15:00Z",
      "gateway_id": "gw1",
      "zone": "living_room",
      "type": "possible_fall",
      "status": "Possible Fall Detected",
      "confidence": 0.94,
      "level": "critical",
      "post_event_state": "limited_movement",
      "action": "alert"
    }
  }
}
```

`StatusUpdated`:

```json
{
  "type": "StatusUpdated",
  "sent_at": "2026-09-19T10:15:02.001Z",
  "payload": {
    "zone": "living_room",
    "activity": "walk",
    "confidence": 0.92,
    "fall_state": "none",
    "post_event_state": null,
    "updated_at": "2026-09-19T10:15:02Z"
  }
}
```

`NodeHealthUpdated`:

```json
{
  "type": "NodeHealthUpdated",
  "sent_at": "2026-09-19T10:15:30Z",
  "payload": {
    "node_id": "rx1",
    "online": true,
    "last_seen": "2026-09-19T10:15:30Z",
    "fs_meas_hz": 99.4,
    "packet_loss_pct": 0.8
  }
}
```

On the SignalR hub the hub method name is the envelope and the client handler receives `payload` directly. The plain WebSocket endpoint sends the whole envelope above, one JSON object per text frame. **[proposal]**

### Ordering and Delivery

* Events for one zone arrive in `ts` order. There is no ordering guarantee across zones.
* The channel is best-effort. The REST endpoints are the source of truth, and a client that missed a message reconciles from `GET /status` and `GET /events`.
* A slow client is dropped rather than buffered without limit, and the reconnect path above restores it. **[proposal]**

# 12. Storage and Retention

### Database

PostgreSQL is assumed, because the shapes are relational and the history queries in section 10.2 map to plain SQL. **[proposal]**

```sql
CREATE TABLE events (
  event_id         uuid        PRIMARY KEY,
  schema_version   smallint    NOT NULL,
  ts               timestamptz NOT NULL,
  received_at      timestamptz NOT NULL DEFAULT now(),
  gateway_id       text        NOT NULL,
  zone             text        NOT NULL,
  type             text        NOT NULL,
  status           text        NOT NULL,
  confidence       real        NOT NULL CHECK (confidence >= 0 AND confidence <= 1),
  level            text        NOT NULL,
  post_event_state text,
  action           text        NOT NULL,
  acknowledged_at  timestamptz,
  acknowledged_by  text,
  payload          jsonb       NOT NULL
);

CREATE INDEX events_ts_idx        ON events (ts DESC);
CREATE INDEX events_zone_ts_idx   ON events (zone, ts DESC);
CREATE INDEX events_type_ts_idx   ON events (type, ts DESC);
CREATE INDEX events_open_critical ON events (ts DESC)
  WHERE level = 'critical' AND acknowledged_at IS NULL;

CREATE TABLE node_status (
  node_id          text        NOT NULL,
  ts               timestamptz NOT NULL,
  rssi             smallint,
  noise_floor      smallint,
  channel          smallint,
  bw               smallint,
  fs_meas_hz       real,
  packet_loss_pct  real,
  firmware_version text,
  PRIMARY KEY (node_id, ts)
);
```

Event fields as stored:

| Field | Type | From | Notes |
| ------------------ | ------------------ | ------- | ------------------------------------------------------- |
| `event_id` | uuid | Event | primary key, the idempotency key |
| `schema_version` | smallint | Event | kept, so an old row stays readable after a bump |
| `ts` | timestamptz | Event | time of the decision |
| `received_at` | timestamptz | backend | server clock |
| `gateway_id` | text | Event | |
| `zone` | text | Event | |
| `type` | text | Event | |
| `status` | text | Event | human-readable |
| `confidence` | real | Event | 0..1 |
| `level` | text | Event | `info`, `warning`, `critical` |
| `post_event_state` | text, nullable | Event | null when no post-event monitoring is active |
| `action` | text | Event | |
| `acknowledged_at` | timestamptz, nullable | backend | |
| `acknowledged_by` | text, nullable | backend | |
| `payload` | jsonb | Event | the full original Event |

`payload` is the safety valve. A field added to the Event in a later `schema_version` is stored and returned inside `payload` even before a column exists for it.

### What Is Not Stored

| Data | On the backend | Why |
| ------------------------ | -------------- | --------------------------------------------------------------- |
| Raw CSI packets | no | volume, and privacy: the raw signal is the most revealing data in the system |
| Windows (`[52, 500]`) | no | they exist for training and debugging, not for the dashboard |
| Model Outputs | no | only the values copied into the Event |
| Events | yes | the timeline, and the evaluation in F8 |
| Node status | yes | to show a node that dropped off |

The gateway may keep a 24-hour ring buffer of raw packets on its own disk for debugging. That buffer never leaves the gateway. **[proposal]**

### Retention

| Table | Retention | Then |
| ------------------------ | --------- | ------------------------------------------------ |
| `events` | 90 days | daily counts per zone and type kept for 1 year |
| `node_status` | 7 days | deleted |
| raw CSI on the gateway | 24 h | deleted |

Ninety days covers the evaluation period and a demonstration. Daily counts keep the long-term view a fall-history screen needs without keeping every event forever. **[proposal]**

### Size

Events are rare, tens per day even with testing. Node status at one row per minute per node is about 4,300 rows per day for three nodes, so 7 days is about 30,000 rows. Neither table needs partitioning at prototype scale.

# 13. Contract Change Procedure

### Ownership

| Contract | Sections | Owner |
| ----------------------------------------- | ---------------- | --------------------------------------- |
| CSI Packet, transport | 1 | Track A (F1) |
| Window, preprocessing artefacts | 2 | Track D (F2, F3) |
| Model Output, model card | 3 | Track B (F4, F5, F6) |
| Event | 4 | Track B produces it, Track C stores it |
| REST API, real-time channel, storage | 10, 11, 12 | Track C (F7) |

### What Needs a Version Bump

| Change | Bump | Why |
| ------------------------------------------------------------- | ---- | ------------------------------------------------------- |
| New optional field that old consumers ignore | no | old code keeps working |
| New required field | yes | old producers cannot fill it |
| Field removed or renamed | yes | old consumers break |
| Type change, for example `confidence` from float to int | yes | parsers break |
| Meaning change with the same type, for example `confidence` becoming a percentage | yes | the worst kind, because nothing breaks loudly |
| New enum value, if consumers ignore values they do not know | no | they must not crash on an unknown value |
| New enum value that a consumer must act on | yes | that consumer's behaviour changes |
| New endpoint, new optional query parameter | no | additive |
| Changed response shape of an existing endpoint | yes | and a new path prefix, `/api/v2` |
| Preprocessing settings change | `preprocess_version` | the shape is unchanged, the numbers are not |
| New model | `model_version` | |

### Who Must Be Told

Every bump, and every additive change, goes to:

* the owner of each contract the change touches, from the table above;
* the other three tracks, because a producer and a consumer sit in different tracks;
* the project lead, who owns the repository.

A change is not agreed until the people who must implement it have seen it. Silence is not agreement.

### Procedure

1. Open a branch and a pull request that changes `contracts/contracts.md` only.
2. State in the PR: which contract, old version, new version, what breaks, which components must change.
3. Update the producers and consumers in the same PR, or in a linked PR merged before it.
4. Bump the version in the contract, in every producer, and in the test fixtures.
5. Keep accepting the previous version during the transition: the backend accepts version N and N-1 until every gateway is updated. **[proposal]**
6. Announce in the team group and tag the owners. Allow 48 hours for objections before merging a bump. **[proposal]**
7. Merge, then add a row to the version history below.

### Version History

| Version | Date | Change |
| ------- | ------- | -------------------------------------------------------------------------------- |
| 1.0 | — | the four data contracts defined |
| 1.1 | pending | transport, window layout, model interface, REST API, real-time channel, storage, change procedure; every new value marked **[proposal]** |


## Schema Version

Current schema version:

```text
1
```

## Status

**Version:** 1.1 (draft for team review)  
**Schema version:** 1 (unchanged; every added field is optional)  
**Purpose:** CSI acquisition, activity recognition, fall-event communication, and the transport, API and storage that carry them

---

# Needs team decision

Every value below was chosen because version 1.0 did not define it. Answer each with **agree** or **your value**. Nothing here is agreed until the team says so.

1. **Sample rate 100 Hz, 10 ms per sample.** Already implied by `fs_hz: 100` and the 500-sample window.
2. **CSI pair order `[imag, real]`.** The ESP-IDF convention; one decode test against a known signal settles it.
3. **64 subcarriers reported, 52 kept.** HT20 has 52 usable bins; take the exact indices from the driver, not from a guess.
4. **UDP port 5005, one packet per datagram.** F1 already chose UDP; unbatched keeps packet-loss counting honest.
5. **JSON on the wire for the MVP, binary frame as the fallback.** JSON is readable in Wireshark; 1.5 Mbit/s for three nodes fits one AP.
6. **5.0 s window, 500 samples, 50% overlap in training, none at inference.** Long enough for a fall and its aftermath, short enough to alert.
7. **Per-subcarrier z-score from training statistics, saved in `norm_stats.npz`.** It is the only scheme that survives the training-to-inference mismatch F3 warns about.
8. **PCA off for the MVP.** PCA turns `[52, 500]` into `[k, 500]`, and a model trained on one shape cannot run on the other.
9. **`window_id` sequential per gateway run, with `(node_id, ts_start_us)` as the natural key.** The ID alone repeats after a restart.
10. **Predictor at `ml/inference/predictor.py` with `from_artifacts()` and `predict()`.** One entry point that both the Pi build and the ONNX build can satisfy.
11. **`confidence` is the probability of the predicted class.** The section 3 example already matches this.
12. **Backend on port 8000, path `/api/v1`, bearer tokens.** Simple and enough for one home network.
13. **SignalR at `/hubs/monitoring`, with a plain WebSocket fallback.** F7 names SignalR; the fallback keeps a non-.NET dashboard possible.
14. **Zone names and post-event states in lowercase snake_case.** The documents use two spellings; the API should use one.
15. **`level` in `info`, `warning`, `critical`, and only `critical` alerts.** Matches the normal/uncertain/critical states in F6.
16. **PostgreSQL, with `payload jsonb` on `events`.** Additive Event fields then survive a version bump without a migration.
17. **No raw CSI or windows on the backend; 24 h ring buffer on the gateway.** Raw CSI is the most privacy-sensitive and largest data in the system.
18. **Retention: events 90 days, node status 7 days.** Long enough for the F8 evaluation, short enough to stay small.
19. **A duplicate `event_id` returns 200, not 409.** A retry after a network failure is not an error.
20. **48 hours to object before a version bump is merged.** Short enough not to stall, long enough for someone not watching the repo.
