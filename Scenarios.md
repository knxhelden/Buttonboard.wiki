# Scenarios 🎬

Scenarios define **what happens when** inside Buttonboard.  
They are stored as **JSON files** inside the directory `/opt/buttonboard/assets/`.  
There are two types of files:
- **Scene files** (`scene1.json`, `scene2.json`, `scene3.json`, `scene4.json`) → define a single sequence of timed steps  
- **Setup file** (`setup.json`) → define multiple steps to setup a scenario

***File names can be customized in the `appsettings.json`.***

---

## 📄 Assets Structure

Example `scene1.json`:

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

### Asset Fields
- **`name`** *(string, required)* – display name of the scenario asset  
- **`version`** *(int, optional)* – internal version number (informational only)  
- **`steps`** *(array, required)* – list of steps executed sequentially  

### Step Fields
- **`name`** *(string, required)* – display name of the step  
- **`atMs`** *(int, required)* – timestamp in milliseconds after the scene or setup starts
- **`action`** *(string, required)* – the command to execute (see [Actions](Actions.md))  
- **`args`** *(object, optional)* – parameters for the action  
- **`onError`** *(string, optional, default=`abort`)* – behavior if the step fails  
  - `continue` → continue with next step  
  - `abort` → stop the scene immediately  