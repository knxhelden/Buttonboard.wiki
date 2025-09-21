# Scenes 🎬

Scenes define **what happens when** inside Buttonboard.  
They are stored as **JSON files** inside the directory `/opt/buttonboard/scenes/`.  
Each file represents **exactly one scene**.

---

## 📄 Scene Structure

Example:

```json
{
  "name": "Basic Scene 1",
  "version": 1,
  "steps": [
    {
      "name": "Audio Start",
      "atMs": 0,
      "action": "audio.play",
      "args": {
        "url": "http://192.168.20.28:9000/music/35402/download/scene1.mp3",
        "player": "Player1"
      }
    },
    {
      "name": "LED On",
      "atMs": 500,
      "action": "gpio.on",
      "args": {
        "pin": "ButtonTopCenter"
      }
    }
  ]
}
```

---

## 🧩 Fields

### Scene Fields
- **`name`** *(string, required)* – display name of the scene  
- **`version`** *(int, optional)* – internal version number (informational only)  
- **`steps`** *(array, required)* – list of steps executed sequentially  

### Step Fields
- **`name`** *(string, required)* – display name of the step  
- **`atMs`** *(int, required)* – timestamp in milliseconds after the scene starts  
- **`action`** *(string, required)* – the command to execute (see [Actions](Actions.md))  
- **`args`** *(object, optional)* – parameters for the action  
- **`onError`** *(string, optional, default=`abort`)* – behavior if the step fails  
  - `continue` → continue with next step  
  - `abort` → stop the scene immediately  

---

## ⚡ Examples

### Example 1: Audio + Light
```json
{
  "name": "Lightshow",
  "version": 1,
  "steps": [
    {
      "name": "Play Music",
      "atMs": 0,
      "action": "audio.play",
      "args": {
        "url": "http://.../music.mp3"
      }
    },
    {
      "name": "Blink Effect",
      "atMs": 2000,
      "action": "gpio.blink",
      "args": {
        "count": 10,
        "intervalMs": 150
      }
    }
  ]
}
```

---

## ✅ Best Practices
- **One file per scene** (`scene1.json`, `scene2.json`, …).  
- **Time (`atMs`) is always relative** to the start of the scene.  
- Use **meaningful names** for both scenes and steps.  
- Test each scene individually – errors in one file will not block others but will be logged.  
- Use `onError: continue` if a scene should keep running even when a step fails.  

---

## 📌 Next Steps
- Learn about available commands → [Actions Reference](Actions.md)  
- Configure environment → [Configuration](Configuration.md)  
