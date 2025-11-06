# Configuration ⚙️

Buttonboard uses a single configuration file named **`appsettings.json`**.  
This file defines all runtime options, service connections, device mappings, and logging configuration.

---

## 🔧 Configuration Sections

### `Application`
Controls overall runtime behavior.

| Key | Type | Description |
|-----|------|--------------|
| `OperationMode` | `"Real"` \| `"Simulated"` | Chooses between real device drivers and mock implementations. |
| `DisableSceneOrder` | `bool` | If true, allows any scene to be triggered at any time (ignores stage order). Useful for testing or demos. |
| `ScenarioAssetsFolder` | `string` | Path to the folder containing your `.scene` DSL files. Default: `assets`. |

---

### `Serilog`
Defines logging output and verbosity.

- **Multiple sinks**: console + structured `.clef` logs + live `.log` tail file.  
- Logs are stored under `/opt/buttonboard/logs/`.  
- The file `live.log` is consumed by Frontail for real-time monitoring.

---

### `Scenario`
Describes scene and setup mapping for button triggers.

| Key | Description |
|-----|--------------|
| `Setup.Key` | The DSL file key used for system setup (`setup.scene`). |
| `Scenes` | List of scenes mapped to physical buttons and stages. |

Example:
```json
"Scenes": [
  { "Key": "scene1", "TriggerButton": "TopCenter", "RequiredStage": 0 },
  { "Key": "scene2", "TriggerButton": "BottomLeft", "RequiredStage": 1 }
]
```

---

### `OpenHAB`
Connection settings for the OpenHAB REST API, used primarily for audio player control.

| Key | Type | Description |
|-----|------|--------------|
| `BaseUri` | `string` | OpenHAB REST base URL (e.g., `http://192.168.20.20:8080/rest/`). |

---

### `Lyrion`
Controls **Lyrion / Squeezebox** players for audio playback.

| Key | Type | Description |
|-----|------|--------------|
| `BaseUri` | `string` | Base address of the Lyrion server (e.g. `tcp://192.168.20.28:9090`). |
| `Username` / `Password` | `string` | Optional credentials for secured servers. |
| `Players` | `object` | Dictionary of player names and MAC addresses. |

Example:
```json
"Lyrion": {
  "BaseUri": "tcp://192.168.20.28:9090",
  "Players": { "Halloween1": "b8:27:eb:75:e2:fa" }
}
```

---

### `VLC`
Configuration of VLC players (used for video output).

| Key | Type | Description |
|-----|------|--------------|
| `Devices` | `object` | Dictionary of VLC devices accessible via HTTP API. |

Example:
```json
"Videoplayer1": {
  "BaseUri": "http://videoplayer1:8080/",
  "Password": "videoplayer"
}
```

---

### `Mqtt`
Defines the connection and registered MQTT devices.

| Key | Description |
|-----|--------------|
| `Server` | MQTT broker host |
| `Port` | Broker port (default 1883) |
| `Username` / `Password` | Broker authentication credentials |
| `WillTopic` | Topic used for LWT (Last Will & Testament) messages |
| `OnlineTopic` | Topic to announce Buttonboard's status |
| `Devices` | Array of known devices with startup reset commands |

Example Device:
```json
{
  "Name": "Beacon 1",
  "Topic": "cmnd/bremus/entertainment/beaconcontroller1/POWER1",
  "Reset": "OFF"
}
```

Each listed device receives its **`Reset`** payload automatically when the app starts or a scene finishes —  
ensuring all hardware returns to a defined, safe state.