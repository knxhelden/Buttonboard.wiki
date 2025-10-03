# Welcome to the Buttonboard Wiki 🎛️

Buttonboard is a modular show-control system designed for interactive setups, Halloween shows, or custom automation projects.  
It allows you to orchestrate **audio, video, lights (GPIO/LEDs), and MQTT devices** using simple **JSON-defined scenes**.

---

## 📖 What you will find here

- **[Configuration](Configuration.md)** – explanation of `appsettings.json` and runtime options.  
- **[Scenarios](Scenarios.md)** – how to define and structure scenarios.  
- **[Actions](Actions.md)** – detailed documentation of all available commands (`audio`, `video`, `gpio`, `mqtt`).  
- **[Logging Events](LogEvents.md)** – structured logging with predefined `EventId`s for consistent and filterable logs.

---

## 🚀 Quick Links

- **Source Code**: [GitHub Repository](https://github.com/knxhelden/Buttonboard)  
- **Issue Tracker**: [Report a Bug](https://github.com/knxhelden/Buttonboard/issues)  
- **Releases**: [Download latest release](https://github.com/knxhelden/Buttonboard/releases)  

---

## 🛠️ Project Goals

- Provide a **lightweight runtime** for time-based and event-driven actions.  
- Keep scene definitions **simple, human-readable, and versionable (JSON)**.  
- Enable **hot reload** of scenes without restarting the runtime.  
- Support **multiple integrations** (OpenHAB, VLC, GPIO, MQTT, …).  

---

Happy hacking & have fun building your own interactive shows! 🎃✨