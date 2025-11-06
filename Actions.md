# Actions ⚡

Actions define what Buttonboard should **do** at a given time during a scene.  
They are referenced directly in each DSL scene step with the **`<action>`** keyword.

All actions follow the pattern:

```
<time> <action> [target] [key=value ...]
```

Each action type may have specific arguments.  
Values with spaces must be quoted.

---

## 🎵 Audio Actions

### `audio.play`
Starts audio playback from a Squeezelite player controlled via Lyrion Music Server.

```text
00:00 audio.play player=Player1 url="http://example.local/media/intro.mp3"
```

**Arguments:**
- `player` *(string, required)* – target audio player (defined in `appsettings.json` → `Lyrion → Players`)
- `url` *(string, required)* – URL to an MP3 file  

---

### `audio.pause`
Pauses playback on a Squeezelite player.

```text
10:00 audio.pause player=Player1
```

**Arguments:**
- `player` *(string, required)* – target audio player (defined in `appsettings.json` → `Lyrion → Players`)
- `paused` *(bool, optional, default=true)* – true pauses, false resumes

---

### `audio.volume`
Sets the playback volume on a Squeezelite player.

```text
00:05 audio.volume player=Player1 level=35
```

**Arguments:**
- `player` *(string, required)* – target audio player (defined in `appsettings.json` → `Lyrion → Players`) 
- `level` *(int, required)* – volume level in percent (0–100)

---

## 🎬 Video Actions

### `video.next`
Skips to the next item in a VLC playlist.

```text
00:00 video.next player=Mediaplayer1
```

**Arguments:**
- `player` *(string, required)* – target VLC player (defined in `appsettings.json` → `VLC → Devices`)

---

### `video.pause`
Pauses playback on a VLC player.

```text
00:10 video.pause player=Mediaplayer1
```

**Arguments:**
- `player` *(string, required)* – target VLC player (defined in `appsettings.json` → `VLC → Devices`)

---

### `video.playItem`
Plays a specific playlist entry by its 1-based position (1 = first item).

```text
00:00 video.playItem player=Mediaplayer1 position=1
```

**Arguments:**
- `player` *(string, required)* – target VLC player (defined in `appsettings.json` → `VLC → Devices`)
- `position` *(int, required)* – playlist position (starts with 1)

---

## 💡 GPIO Actions

### 💡 Available LED IDs

| Logical Name           | GPIO Pin | Group       | Description                    |
| ---------------------- | -------- | ----------- | ------------------------------ |
| **ProcessRed1**        | 23       | Process     | Left red indicator             |
| **ProcessRed2**        | 22       | Process     | Center red indicator           |
| **ProcessRed3**        | 12       | Process     | Right red indicator            |
| **ProcessYellow1**     | 20       | Process     | Left yellow indicator          |
| **ProcessYellow2**     | 19       | Process     | Center yellow indicator        |
| **ProcessYellow3**     | 24       | Process     | Right yellow indicator         |
| **ProcessGreen1**      | 25       | Process     | Left green indicator           |
| **ProcessGreen2**      | 5        | Process     | Center green indicator         |
| **ProcessGreen3**      | 6        | Process     | Right green indicator          |
| **ButtonTopCenter**    | 16       | Button LEDs | Top button backlight           |
| **ButtonBottomLeft**   | 9        | Button LEDs | Bottom left button backlight   |
| **ButtonBottomCenter** | 26       | Button LEDs | Bottom center button backlight |
| **ButtonBottomRight**  | 10       | Button LEDs | Bottom right button backlight  |
| **SystemYellow**       | 17       | System      | System warning indicator       |
| **SystemGreen**        | 18       | System      | System OK indicator            |

---

### `gpio.on`
Turns an LED **on**.

```text
00:00 gpio.on led=ButtonTopCenter
```

**Arguments:**
- `led` *(string, required)* – logical LED name (e.g., `ButtonTopCenter`, `ButtonBottomLeft`)

---

### `gpio.off`
Turns an LED **off**.

```text
00:00 gpio.off led=ButtonBottomLeft
```

**Arguments:**
- `led` *(string, required)* – logical LED name (e.g., `ButtonTopCenter`, `ButtonBottomLeft`)

---

### `gpio.blink`
***DAS STIMMT NICHT***
Makes an LED blink multiple times.

```text
00:00 gpio.blink led=ButtonBottomCenter count=10 intervalMs=150
```

**Arguments:**
- `led` *(string, required)* – logical LED name  
- `count` *(int, optional, default=5)* – number of repetitions  
- `intervalMs` *(int, optional, default=100)* – interval between on/off in ms  

---

## 📡 MQTT Actions

### `mqtt.pub`
Publishes a message to an MQTT broker. The broker is defined in the `appsettings.json` → `Mqtt`.

```text
00:00 mqtt.pub topic=buttonboard/test payload=ON
```

**Arguments:**
- `topic` *(string, required)* – MQTT topic  
- `payload` *(string, optional, default=ON)* – message content  
