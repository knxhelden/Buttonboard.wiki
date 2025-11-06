# 📑 Logging Events

Buttonboard uses **strongly typed `EventId`s** for structured, filterable logging.  

This provides:
- **Consistency** – uniform IDs across all services  
- **Filterability** – easy log aggregation by `EventId`  
- **Traceability** – predictable names and numeric ranges  

---

## 🔢 Event ID Structure

Each event has a unique numeric ID and name:
```csharp
public static readonly EventId LoaderStarted = new(1000, nameof(LoaderStarted));
```

- IDs are grouped by **domain** (1000-blocks)
- Names always match the constant (`LoaderStarted`, `RuntimeStarted`, etc.)
- Log messages show the ID and name in structured form

---

## 📂 Event Groups

| Domain / Category         | ID Range   | Description |
|---------------------------|------------|-------------|
| **App / Service Lifecycle** | 1000–1999 | Loader and service startup / shutdown events |
| **Assets** | 2000–2999 | Loading, removing, and validating scene assets |
| **Asset Errors** | 3000–3999 | Parsing and file access errors during asset load |
| **Runtime** | 4000–4999 | Scene runtime execution (start, stop, step events) |
| **Executor Core** | 5000–5099 | Generic action validation and dispatch issues |
| **Audio Actions** | 5100–5199 | Audio-related commands (play, pause, volume) |
| **Video Actions** | 5200–5299 | Video-related commands (playItem, pause, next) |
| **GPIO Actions** | 5300–5399 | LED and GPIO-based commands (on, off, blink) |
| **MQTT Actions** | 5400–5499 | MQTT command execution |
| **GPIO Core** | 6000–6999 | Low-level GPIO operations, errors, state reads |
| **MQTT Core** | 7000–7999 | MQTT connection, publish, and reset behavior |
| **OpenHAB** | 8100–8199 | REST calls and responses to OpenHAB |
| **VLC** | 8200–8299 | HTTP command handling for VLC players |
| **Lyrion / Squeezebox** | 8300–8399 | Audio control and reset via Lyrion server |

---

## 🧭 Detailed Domains

### 🧩 App / Service Lifecycle (1000–1999)
| Event | ID | Description |
|--------|----|-------------|
| `LoaderStarted` | 1000 | Scenario asset loader initialized |
| `LoaderStopped` | 1001 | Scenario asset loader stopped |

---

### 📦 Assets (2000–2999)
| Event | ID | Description |
|--------|----|-------------|
| `AssetLoaded` | 2000 | Scene or setup asset loaded successfully |
| `AssetRemoved` | 2001 | Scene asset removed from cache |
| `AssetJsonInvalid` | 2002 | JSON or DSL parse failed (syntax error) |

---

### ❌ Asset Load Errors (3000–3999)
| Event | ID | Description |
|--------|----|-------------|
| `AssetLoadError` | 3000 | Unexpected error while loading an asset |

---

### 🎬 Runtime (4000–4999)
| Event | ID | Description |
|--------|----|-------------|
| `RuntimeStartIgnored` | 4000 | Scene start ignored due to state or conflict |
| `RuntimeSceneMissing` | 4001 | Scene not found in loaded assets |
| `RuntimeStarted` | 4010 | Scene started execution |
| `RuntimeFinished` | 4011 | Scene completed successfully |
| `RuntimeCanceled` | 4012 | Scene aborted or canceled |
| `StepExecuting` | 4020 | Step is about to execute |
| `StepExecuted` | 4021 | Step executed successfully |
| `StepFailed` | 4022 | Step execution failed |

---

### ⚙️ Executor Core (5000–5099)
| Event | ID | Description |
|--------|----|-------------|
| `ExecUnknownAction` | 5000 | Action type not recognized |
| `ExecArgMissing` | 5001 | Required argument missing |
| `ExecArgInvalid` | 5002 | Argument has invalid type or value |
| `ExecResourceMissing` | 5003 | Required external resource not found |
| `ExecActionArgInvalid` | 5004 | Action argument failed validation |
| `ExecActionFailed` | 5005 | Action handler threw an exception |

---

### 🎵 Audio Actions (5100–5199)
| Event | ID | Description |
|--------|----|-------------|
| `ExecAudioPlay` | 5100 | Audio playback started |
| `ExecAudioPause` | 5101 | Audio paused or resumed |
| `ExecAudioVolume` | 5102 | Audio volume changed |

---

### 🎬 Video Actions (5200–5299)
| Event | ID | Description |
|--------|----|-------------|
| `ExecVideoNext` | 5200 | Next video item requested |
| `ExecVideoPause` | 5201 | Video paused |
| `ExecVideoPlayItem` | 5202 | Specific playlist item played |

---

### 💡 GPIO Actions (5300–5399)
| Event | ID | Description |
|--------|----|-------------|
| `ExecGpioOn` | 5300 | LED turned on |
| `ExecGpioOff` | 5301 | LED turned off |
| `ExecGpioBlink` | 5302 | LED blink sequence executed |

---

### 📡 MQTT Actions (5400–5499)
| Event | ID | Description |
|--------|----|-------------|
| `ExecMqttPublish` | 5400 | MQTT message published |

---

### ⚙️ GPIO Core (6000–6999)
| Event | ID | Description |
|--------|----|-------------|
| `GpioInitialized` | 6000 | GPIO controller initialized |
| `GpioReset` | 6001 | GPIO reset to safe state |
| `GpioLedOn` | 6010 | LED set ON |
| `GpioLedOff` | 6011 | LED set OFF |
| `GpioBlinkStart` | 6020 | Blink sequence started |
| `GpioBlinkEnd` | 6021 | Blink sequence ended |
| `GpioButtonRead` | 6030 | Button input read |
| `GpioOperationErr` | 6099 | GPIO operation failed |

---

### 📡 MQTT Core (7000–7999)

#### Connection & Publish
| Event | ID | Description |
|--------|----|-------------|
| `MqttConnecting` | 7000 | Attempting to connect to broker |
| `MqttConnected` | 7001 | Connection established |
| `MqttDisconnected` | 7002 | Disconnected from broker |
| `MqttConnectFailed` | 7003 | Connection attempt failed |
| `MqttOnlineAnnounced` | 7010 | Online message published |
| `MqttPublishEnqueued` | 7020 | Message queued for sending |
| `MqttPublishDropped` | 7021 | Message dropped (queue overflow or error) |
| `MqttInvalidTopic` | 7022 | Invalid topic format |
| `MqttStopping` | 7030 | Broker shutdown initiated |
| `MqttStopped` | 7031 | Broker disconnected cleanly |
| `MqttPendingDrained` | 7032 | Pending messages flushed |
| `MqttError` | 7099 | General MQTT exception |

#### Reset Workflow
| Event | ID | Description |
|--------|----|-------------|
| `MqttResetStart` | 7100 | Reset sequence started |
| `MqttResetNoDevices` | 7101 | No devices found to reset |
| `MqttResetSkippedEmptyTopic` | 7102 | Device skipped (empty topic) |
| `MqttResetSkippedEmptyPayload` | 7103 | Device skipped (empty payload) |
| `MqttResetEnqueued` | 7104 | Reset command enqueued |
| `MqttResetCompleted` | 7105 | All devices reset successfully |
| `MqttResetCanceled` | 7106 | Reset aborted or canceled |
| `MqttResetEnqueueFailed` | 7107 | Failed to enqueue reset command |

---

### 🏠 OpenHAB (8100–8199)
| Event | ID | Description |
|--------|----|-------------|
| `OpenHabCommandSent` | 8100 | REST command sent |
| `OpenHabStateRead` | 8101 | Item state read |
| `OpenHabStateUpdated` | 8102 | State update acknowledged |
| `OpenHabNonSuccess` | 8103 | Non-2xx HTTP response |
| `OpenHabError` | 8104 | Communication error |

---

### 🎥 VLC (8200–8299)
| Event | ID | Description |
|--------|----|-------------|
| `VlcCommandSent` | 8200 | VLC command issued |
| `VlcNonSuccess` | 8201 | VLC returned non-success HTTP code |
| `VlcError` | 8202 | VLC communication error |

---

### 🎵 Lyrion / Squeezebox (8300–8399)
| Event | ID | Description |
|--------|----|-------------|
| `LyrionResetStart` | 8300 | Player reset sequence started |
| `LyrionResetNoPlayers` | 8301 | No players found |
| `LyrionResetSkippedEmptyId` | 8302 | Skipped player with missing ID |
| `LyrionResetCompleted` | 8303 | All players reset successfully |
| `LyrionCommandSent` | 8310 | Command sent to Lyrion server |
| `LyrionNoResponse` | 8311 | No response from Lyrion |
| `LyrionError` | 8399 | Error communicating with Lyrion |