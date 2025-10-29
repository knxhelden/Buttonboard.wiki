# Actions ⚡

Actions define what Buttonboard should **do** at a given time during a scene.  
They are referenced in each scene step with the **`action`** property.  

---

## 🎵 Audio Actions

### `audio.play`
Starts audio playback from a squeezebox player controlled via OpenHAB.
```json
{
  "name": "[ACTION DESCRIPTION]",
  "atMs": 0,
  "action": "audio.play",
  "args": {
    "player": "Player1",
    "url": "http://example.local/media/intro.mp3"
  }
}
```
**Arguments:**
- `url` *(string, required)* – URL to an MP3 file  
- `player` *(string, required)* – target audio player. The player names are defined in **`appsettings.json`** in the `OpenHAB → Audio → Players` section.

---

### `audio.pause`
Pauses playback on a squeezebox player.
```json
{
  "name": "[ACTION DESCRIPTION]",
  "atMs": 0,
  "action": "audio.pause",
  "args": {
    "player": "Player1"
  }
}
```
**Arguments:**
- `player` *(string, required)* – target audio player. The player names are defined in **`appsettings.json`** in the `OpenHAB → Audio → Players` section.
- `paused` *(bool, optional, default=true)* – true pauses, false resumes.

---

### `audio.volume`
Sets the playback volume on a squeezebox player.
```json
{
  "name": "[ACTION DESCRIPTION]",
  "atMs": 0,
  "action": "audio.volume",
  "args": {
    "player": "Player1",
    "level": 35
  }
}
```
**Arguments:**
- `player` *(string, required)* – target audio player. The player names are defined in **`appsettings.json`** in the `OpenHAB → Audio → Players` section.
- `level` *(int, required)* - volume level in percent (0–100)

---

## 🎬 Video Actions

### `video.next`
Skips to the next item in a VLC playlist.
```json
{
  "name": "[ACTION DESCRIPTION]",
  "atMs": 0,
  "action": "video.next",
  "args": {
    "player": "Mediaplayer1"
  }
}
```
**Arguments:**
- `player` *(string, required)* – target VLC player. The player names are defined in **`appsettings.json`** in the `VLC` section.

---

### `video.pause`
Pauses playback on a VLC player.
```json
{
  "name": "[ACTION DESCRIPTION]",
  "atMs": 0,
  "action": "video.pause",
  "args": {
    "player": "Mediaplayer1"
  }
}
```
**Arguments:**
- `player` *(string, required)* – target VLC player

---

### `video.playItem`
Plays a specific playlist entry by its 1-based position (1 = first item).
```json
{
  "name": "[ACTION DESCRIPTION]",
  "atMs": 0,
  "action": "video.playItem",
  "args": {
    "player": "Mediaplayer1",
    "position": 1
  }
}
```
**Arguments:**

- `player` *(string, required)* – target VLC player
-  `position` *(int, required)* – playlist position (starts with 1)

---

## 💡 GPIO Actions

### 💡 Available LED ID's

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
```json
{
  "name": "[ACTION DESCRIPTION]",
  "atMs": 0,
  "action": "gpio.on",
  "args": {
    "led": "ButtonTopCenter"
  }
}
```
**Arguments:**
- `led` *(string, required)* – logical LED name (e.g., `ButtonTopCenter`, `ButtonBottomLeft`)  

---

### `gpio.off`
Turns an LED **off**.
```json
{
  "name": "[ACTION DESCRIPTION]",
  "atMs": 0,
  "action": "gpio.off",
  "args": {
    "led": "ButtonBottomLeft"
  }
}
```
**Arguments:**
- `led` *(string, required)* – logical LED name (e.g., `ButtonTopCenter`, `ButtonBottomLeft`)  

---

### `gpio.blink`
Makes an LED blink multiple times.
```json
{
  "name": "[ACTION DESCRIPTION]",
  "atMs": 0,
  "action": "gpio.blink",
  "args": {
    "count": 10,
    "intervalMs": 150
  }
}
```
**Arguments:**
- `count` *(int, optional, default=5)* – number of repetitions  
- `intervalMs` *(int, optional, default=100)* – interval between on/off in ms  

---

## 📡 MQTT Actions

### `mqtt.pub`
Publishes a message to an MQTT broker.
```json
{
  "name": "[ACTION DESCRIPTION]",
  "atMs": 0,
  "action": "mqtt.pub",
  "args": {
    "topic": "buttonboard/test",
    "payload": "ON"
  }
}
```
**Arguments:**
- `topic` *(string, required)* – MQTT topic  
- `payload` *(string, optional, default=`ON`)* – message content  