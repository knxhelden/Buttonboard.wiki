# Actions ⚡

Actions define what Buttonboard should **do** at a given time during a scene.  
They are referenced in each scene step with the **`action`** property.  

---

## 🎵 Audio Actions

### `audio.play`
Starts audio playback via OpenHAB.
```json
{
  "action": "audio.play",
  "args": {
    "url": "http://.../file.mp3",
    "player": "Player1"
  }
}
```
**Arguments:**
- `url` *(string, required)* – URL to an MP3 file  
- `player` *(string, optional, default=`Player1`)* – target audio player  

---

## 🎬 Video Actions

### `video.next`
Skips to the next item in a VLC playlist.
```json
{
  "action": "video.next",
  "args": { "player": "VLC1" }
}
```
**Arguments:**
- `player` *(string, required)* – target VLC player  

---

### `video.pause`
Pauses playback on a VLC player.
```json
{
  "action": "video.pause",
  "args": { "player": "VLC1" }
}
```
**Arguments:**
- `player` *(string, required)* – target VLC player  

---

## 💡 GPIO Actions

### `gpio.on`
Turns an LED **on**.
```json
{
  "action": "gpio.on",
  "args": { "pin": "ButtonTopCenter" }
}
```
**Arguments:**
- `pin` *(string, required)* – logical LED pin name (e.g., `ButtonTopCenter`, `ButtonBottomLeft`)  

---

### `gpio.off`
Turns an LED **off**.
```json
{
  "action": "gpio.off",
  "args": { "pin": "ButtonBottomLeft" }
}
```
**Arguments:**
- `pin` *(string, required)*  

---

### `gpio.blink`
Makes an LED blink multiple times.
```json
{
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

---

## ✅ Notes
- Actions are case-insensitive (`gpio.on` = `GPIO.ON`).  
- Each action may log errors if required fields are missing.  
- Combine actions with **timing** (`atMs`) to synchronize effects.  
