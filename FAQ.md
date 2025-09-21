# FAQ ❓

Frequently Asked Questions about **Buttonboard**.

---

## ⚡ General

### What is a scene?
A scene is a **JSON file** that defines timed steps such as playing audio, blinking LEDs, or sending MQTT messages.

### Where are scenes stored?
By default, in `/opt/buttonboard/scenes/`.  
Each JSON file = one scene.

### Can I reload scenes without restarting?
Yes. Buttonboard supports **hot reload** – changes in the scenes folder are detected automatically.

---

## ⚙️ Configuration

### Where is the configuration file?
`appsettings.json` in the Buttonboard root directory.

### How do I enable test mode?
Set:
```json
"Application": {
  "TestOperation": true
}
```
This runs without triggering real hardware.

### Can I use multiple audio or video players?
Yes. Define multiple players in `OpenHAB.Audio.Players` or `VLC.Players`.  
Each must have a unique **Name** that matches the `player` field in a scene.

---

## 🐞 Troubleshooting

### Scene does not start
- Check JSON validity (trailing commas often cause errors).  
- Verify the file is in the correct folder (`/opt/buttonboard/scenes/`).  
- See logs for error messages.

### Step fails with "Unknown LED"
- Ensure the `pin` name matches a configured GPIO alias.  
- Check spelling and case sensitivity.

### OpenHAB connection errors
- Verify `OpenHAB.BaseUri` in `appsettings.json`.  
- Test by opening `<BaseUri>/rest/items` in your browser.  

### VLC is not responding
- Ensure VLC is started with the RC/telnet interface enabled.  
- Verify host, port, and password in the config.  

### MQTT publish not working
- Check broker host and port.  
- Confirm username/password if authentication is required.  
- Try subscribing with `mosquitto_sub` to see if messages arrive.  

---

## 📌 Tips

- Always test new scenes individually.  
- Use `onError: continue` to keep a scene running despite step failures.  
- Run with verbose logging (`dotnet run --verbosity detailed`) for debugging.  
