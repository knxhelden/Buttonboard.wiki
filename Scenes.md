# Szenen-Dokumentation

Dieses Dokument beschreibt, wie Szenen für das Buttonboard definiert werden.  
Szenen werden als **JSON-Dateien** im Verzeichnis `/opt/buttonboard/scenes/` abgelegt.  
Jede Datei entspricht **genau einer Szene**.

---

## 📄 Aufbau einer Szene

Beispiel:

```json
{
  "name": "Basis Szene 1",
  "version": 1,
  "steps": [
    {
      "name": "Audio Start",
      "atMs": 0,
      "action": "audio.play",
      "args": {
        "url": "http://192.168.20.28:9000/music/35402/download/Szene1.MP3",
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

### Felder
- **name** – frei wählbarer Anzeigename der Szene  
- **version** – interne Versionsnummer (optional, nur Info)  
- **steps** – Liste von Schritten, die nacheinander ausgeführt werden  

### Step-Felder
- **name** – frei wählbarer Anzeigename für den Schritt  
- **atMs / startAtMs** – Zeitpunkt in Millisekunden nach Start der Szene  
- **action** – auszuführender Befehl (siehe unten)  
- **args** – Parameter für die Aktion (abhängig von `action`)  
- **onError** – Verhalten bei Fehlern (`continue` = weitermachen, `abort` = Szene beenden)

---

## ⚡️ Verfügbare Actions

### Audio
- **`audio.play`**
  - Startet eine Audio-Wiedergabe über OpenHAB
  - **args**:
    - `url` *(string, required)*: URL zur MP3-Datei
    - `player` *(string, optional, default=`Player1`)*: Ziel-Player  

### Video
- **`video.next`**
  - Springt zum nächsten Element im VLC-Player
  - **args**:  
    - `player` *(string, required)*  

- **`video.pause`**
  - Pausiert die Wiedergabe im VLC-Player
  - **args**:  
    - `player` *(string, required)*  

### GPIO
- **`gpio.on`**
  - Schaltet eine LED ein
  - **args**:  
    - `pin` *(string, required)*: Name eines LED-Pins (z. B. `ButtonTopCenter`, `ButtonBottomLeft`)  

- **`gpio.off`**
  - Schaltet eine LED aus
  - **args**:  
    - `pin` *(string, required)*  

- **`gpio.blink`**
  - Lässt LEDs mehrfach blinken
  - **args**:  
    - `count` *(int, optional, default=5)*: Anzahl der Wiederholungen  
    - `intervalMs` *(int, optional, default=100)*: Zeit zwischen An/Aus  

### MQTT
- **`mqtt.pub`**
  - Sendet eine MQTT-Nachricht
  - **args**:  
    - `topic` *(string, required)*: MQTT-Topic  
    - `payload` *(string, optional, default=`ON`)*: Nachricht  

---

## ✅ Best Practices
- Pro Szene eine Datei (`scene1.json`, `scene2.json` …).  
- Zeitangaben (`atMs`) immer **ab Szenenstart**.  
- Nutze **sprechende Namen** für Steps und Szenen.  
- Teste Szenen einzeln – Fehler in einer Datei blockieren nicht das ganze System, werden aber im Log angezeigt.  
- Nutze `onError: continue`, wenn die Szene auch bei Fehlern weiterlaufen soll.  

---

## 📌 Beispiel: Lichteffekt mit Musik
```json
{
  "name": "Lichtshow",
  "version": 1,
  "steps": [
    {
      "name": "Start Musik",
      "atMs": 0,
      "action": "audio.play",
      "args": {
        "url": "http://.../musik.mp3"
      }
    },
    {
      "name": "Blinken",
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