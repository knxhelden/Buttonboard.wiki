# Getting Started 🚀

This guide will help you install, configure, and run **Buttonboard** for the first time.

---

## 📦 Installation

### Prerequisites
- **.NET 8.0 Runtime** (or later)  
- Linux (recommended) or Windows  
- Access to external services depending on your setup:
  - [OpenHAB](https://www.openhab.org/) for audio device control  
  - [VLC](https://www.videolan.org/) for video playback  
  - GPIO access (on Raspberry Pi or similar hardware)  
  - MQTT broker (optional, for IoT integration)  

### Clone the Repository
```bash
git clone https://github.com/knxhelden/Buttonboard.git
cd Buttonboard
```

### Build & Run
```bash
dotnet build
dotnet run --project BSolutions.Buttonboard.App
```

---

## 📂 Directory Structure

When running, Buttonboard expects the following directories:

- **`/opt/buttonboard/scenes/`** → JSON scene definitions  
- **`/opt/buttonboard/logs/`** → runtime logs  
- **`appsettings.json`** → configuration file  

Example:
```
/opt/buttonboard/
 ├── scenes/
 │    ├── scene1.json
 │    └── scene2.json
 ├── logs/
 ├── appsettings.json
 └── BSolutions.Buttonboard.App
```

---

## ⚙️ Configuration

Buttonboard is configured via **`appsettings.json`**.

Minimal example:
```json
{
  "Application": {
    "TestOperation": false,
    "ScenesFolder": "/opt/buttonboard/scenes"
  },
  "OpenHAB": {
    "BaseUri": "http://localhost:8080"
  },
  "VLC": {
    "Players": []
  }
}
```

➡️ See [Configuration](Configuration.md) for details on all options.  

---

## ▶️ Running the Runtime

Start the runtime:
```bash
./BSolutions.Buttonboard.App
```

You should see log messages like:
```
info: BSolutions.Buttonboard.App.ConsoleHostedService[0]
      Starting runtime…
info: BSolutions.Buttonboard.Services.Runtimes.SceneLoader[0]
      SceneLoader started. Watching directory: /opt/buttonboard/scenes
```

At this point, Buttonboard is ready to run scenes. 🎬  

---

## ✅ Next Steps
- Define your first scene → [Scenes Documentation](Scenes.md)  
- Learn about available commands → [Actions Reference](Actions.md)  
- Troubleshoot if needed → [FAQ](FAQ.md)  
