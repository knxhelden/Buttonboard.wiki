# Scenarios 🎬

Scenarios define **what happens when** inside Buttonboard.  
They are stored as **scene definition files** inside the directory `/opt/buttonboard/assets/`.

There are two types of files:
- **Scene files** (`scene1.scene`, `scene2.scene`, …) → define a timed sequence of steps  
- **Setup file** (`setup.scene`) → defines multiple initialization steps executed before a show  

> ⚙️ **Technical note:**  
> JSON-based scene files (`*.json`) are still supported for backward compatibility,  
> but all new scenarios should be written using the DSL format described below.

---

## 🧩 Scene DSL Format

Buttonboard scenes are defined in a lightweight, human-readable **domain-specific language (DSL)**.  
Each line describes either a **group**, a **metadata field**, or a **timed action**.

### Example: `scene3.scene`

```text
name: Szene 3 – Feuer im Haus

# Groups (collections of related devices)
group V = Videoplayer1, Videoplayer2, Videoplayer3, Videoplayer4, Videoplayer5
group Fog = cmnd/bremus/entertainment/fogmachine2/POWER, cmnd/bremus/entertainment/fogmachine3/POWER, cmnd/bremus/entertainment/fogmachine4/POWER
group RGB_Red = cmnd/bremus/entertainment/rgblight1/POWER, cmnd/bremus/entertainment/rgblight2/POWER, cmnd/bremus/entertainment/rgblight3/POWER
group RGB_Blue = cmnd/bremus/entertainment/rgblight4/POWER, cmnd/bremus/entertainment/rgblight5/POWER
group Beacons = cmnd/bremus/entertainment/beaconcontroller1/POWER1, cmnd/bremus/entertainment/beaconcontroller1/POWER2, cmnd/bremus/entertainment/beaconcontroller1/POWER3, cmnd/bremus/entertainment/beaconcontroller1/POWER4

# Timeline (time, action, optional target + arguments)
00:00 audio.play player=Halloween1 url="file:///mnt/usb/Halloween/03 - Szene 3.MP3"
00:00 video.playItem V[1-4] position=1
00:00 video.playItem Videoplayer5 position=3
00:30 mqtt.pub Fog payload=ON
00:35 mqtt.pub cmnd/bremus/entertainment/rgblight1/POWER payload=ON
00:40 mqtt.pub cmnd/bremus/entertainment/rgblight2/POWER payload=ON
00:40 mqtt.pub cmnd/bremus/entertainment/rgblight3/POWER payload=ON
00:56 mqtt.pub Beacons payload=ON
01:22 mqtt.pub Fog payload=OFF
01:22 mqtt.pub RGB_Blue payload=ON
01:27 mqtt.pub RGB_Red payload=OFF
01:30 mqtt.pub Beacons payload=OFF
01:40 mqtt.pub RGB_Blue payload=OFF
01:50 video.pause V
01:55 gpio.off led=ButtonBottomCenter
01:55 gpio.on  led=ButtonBottomRight
```

---

## 📖 DSL Rules

### General
- Each line represents **one step** or **definition**.
- Empty lines and comments (`//` or `#`) are ignored.
- Multiple actions with the same timestamp run **in parallel**.
- Times can be given as `ss` or `mm:ss` (e.g., `90` = 90 s, `01:30` = 90 s).
- Steps are automatically sorted by time during loading.

### Sections

#### 1. Scene Metadata
```
name: <Display name of the scene>
```

#### 2. Group Definitions
```
group <Name> = <item1>, <item2>, ...
```
Groups allow you to address multiple targets (e.g. lights, players, MQTT topics) with a single identifier.

You can also reference **slices** of groups:
```
V[1-3]  → expands to the first three items in group V
V       → expands to all items
```

#### 3. Timeline Steps
```
<time> <action> [target] [key=value ...]
```
- `<time>` → start time of the step  
- `<action>` → the command to execute (e.g. `gpio.on`, `mqtt.pub`, `video.playItem`)  
- `[target]` → optional player, device, or group  
- `[key=value ...]` → one or more arguments for the action  

Arguments are separated by spaces, and values containing spaces must be quoted.

---

## 💡 Tips

- Lines with the same time (`00:00`, `01:22`, etc.) are **executed concurrently**.  
- You can freely mix group and individual targets.  
- Group definitions can span multiple lines if separated by commas:
  ```
  group Fog =
      cmnd/.../fogmachine2/POWER,
      cmnd/.../fogmachine3/POWER,
      cmnd/.../fogmachine4/POWER
  ```
- Buttonboard logs every parsed step on startup, including resolved targets.