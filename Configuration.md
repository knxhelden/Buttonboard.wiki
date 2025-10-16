# Configuration ⚙️

Buttonboard uses a single configuration file named **`appsettings.json`**.  
This file controls runtime behavior, service connections, and device mappings.  

---

## 📄 File Location
By default, `appsettings.json` is located in the Buttonboard root directory (e.g. `/opt/buttonboard/appsettings.json`).  
You can edit this file to adjust your environment.

---

## 🚦 Runtime Modes (Real vs. Simulated)

Buttonboard can run against **real hardware/services** or in a **fully simulated** mode.

### Switch:

```json
"Application": {
  "OperationMode": "Simulated"
}
```
- `Real` → real implementations (OpenHAB/VLC/MQTT/GPIO)
- `Simulated` → mock/simulated implementations (e.g., `VlcPlayerClientMock`) so scenario run without devices

### DI example (from Program.cs):

```csharp
services.AddByMode<IVlcPlayerClient, VlcPlayerClient, VlcPlayerClientMock>(sp =>
{
    var app = sp.GetRequiredService<ISettingsProvider>().Application;
    return app.OperationMode == OperationMode.Simulated;
});
```

---

## 🔑 Main Sections

### `Application`
General runtime options.
```json
"Application": {
  "OperationMode": "Real",
  "DisableSceneOrder": false,
  "ScenarioAssetsFolder": "assets"
}
```
- **`OperationMode`** *(Real | Simulated)* – choose real devices or mocks.
- **`DisableSceneOrder`** *(bool)* – if `true`, disables stage progression inside `ScenarioRuntime`.
  - Normal mode: Buttons 1→4 must be pressed in the exact order; each scene unlocks the next.
  - DisableSceneOrder=true: Order is ignored. Any button press immediately triggers its scene (as long as no other scene is running).
  - Useful for: **testing hardware**, **debugging scenes**, or **demo setups** without being forced through the sequence.

- **`ScenarioAssetsFolder`** *(string)* – path to the folder containing your scenario asset JSON files.  

---

### `OpenHAB`
Connection settings for **OpenHAB** (used to control audio players, etc.).
```json
"OpenHAB": {
  "BaseUri": "http://localhost:8080",
  "Audio": {
    "Players": [
      {
        "Name": "Player1",
        "Volume": 50,
        "StreamItem": "OU_Garage_Audio_H1_Stream",
        "VolumeItem": "OU_Garage_Audio_H1_Volume",
        "ControlItem": "OU_Garage_Audio_H1_Control"
      }
    ]
  }
}
```
- **`BaseUri`** *(string, required)* – OpenHAB REST API base URL.  
- **`Audio.Players`** *(list)* – configured audio devices.  
  - **`Name`** *(string, required)* – logical name used in scenes.  
  - **`Volume`** *(int, optional)* – default volume.  
  - **`StreamItem`** *(string, required)* – OpenHAB item for streaming.  
  - **`VolumeItem`** *(string, required)* – OpenHAB item for volume control.  
  - **`ControlItem`** *(string, required)* – OpenHAB item for playback control.  

---

### `VLC`
Configuration of VLC video players.
```json
"VLC": {
  "Players": [
    {
      "Name": "VLC1",
      "Host": "127.0.0.1",
      "Port": 8089,
      "Password": "vlcpass"
    }
  ]
}
```
- **`Players`** *(list)* – VLC instances accessible via remote control API.  
  - **`Name`** *(string, required)* – logical name used in scenes.  
  - **`Host`** *(string, required)* – IP/hostname of the VLC server.  
  - **`Port`** *(int, optional, default=8089)* – telnet/RC port.  
  - **`Password`** *(string, optional)* – authentication password (if configured).  

---

### `MQTT`

Configuration for MQTT messaging.
```json
"MQTT": {
  "Host": "localhost",
  "Port": 1883,
  "Username": "user",
  "Password": "secret"
}
```
- **`Host`** *(string, required)* – MQTT broker host.
- **`Port`** *(int, optional, default=1883)* – MQTT broker port.
- **`Username`** *(string, optional)* – authentication username.
- **`Password`** *(string, optional)* – authentication password.

#### Device Reset

Each MQTT device can define a reset payload that is automatically sent when the application starts or when a scenario finishes running.

```json
"Devices": [
  {
    "Name": "Fog Machine 1",
    "Topic": "cmnd/bremus/entertainment/fogmachine1/POWER",
    "Reset": "OFF"
  }
]
```

- **`Topic`** – MQTT command topic (e.g. Tasmota **`cmnd/.../POWER`**).
- **`Reset`** – payload sent during startup or reset (e.g. **`OFF`** to ensure all devices start in a safe state).

This ensures all MQTT-controlled devices return to a defined state before any scene execution begins or a scenario was aborted.