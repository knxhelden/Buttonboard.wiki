# 📑 Logging Events

Buttonboard uses **strongly typed `EventId`s** for structured logging.  
All central IDs are defined in the static class [`LogEvents`](../BSolutions.Buttonboard.Services/Logging/LogEvents.cs).  

This approach provides:
- **Consistency**: the same IDs and names across all services  
- **Filterability**: logs can be searched and aggregated by `EventId`  
- **Reusability**: developers don’t need to invent their own IDs  

---

## 🔢 Event ID Structure
- IDs are **grouped by domain** (1000-blocks)  
- Names always match the constant (e.g., `LoaderStarted`)  
- Each `EventId` follows the pattern:  

```csharp
public static readonly EventId LoaderStarted = new(1000, nameof(LoaderStarted));
```

---

## 📂 Event Groups

| Domain / Category         | ID Range   | Description |
|---------------------------|------------|-------------|
| **App/Service Lifecycle** | 1000–1999  | Loader and service startup/shutdown events |
| **Assets**                | 2000–2999  | Loading, removing, and validating JSON assets |
| **Asset Errors**          | 3000–3999  | Errors during asset loading |
| **Runtime**               | 4000–4999  | Scene runtime events (start, finish, steps) |
| **Executor**              | 5000–5999  | Action execution (audio, video, GPIO, MQTT) |
| **GPIO**                  | 6000–6999  | Low-level GPIO operations |
| **MQTT**                  | 7000–7999  | Connection, publishing, errors |
| **OpenHAB**               | 8100–8199  | Commands and state queries |
| **VLC**                   | 8200–8299  | Commands and errors of the VLC client |

---

## 🖊 Example Usage

```csharp
_logger.LogInformation(LogEvents.AssetLoaded,
    "Loading scenario asset '{Key}' from '{Path}'…", key, path);
```

Sample output:

```
info: BSolutions.Buttonboard.Services.Runtimes.ScenarioAssetsLoader[2000]
      Loading scenario asset 'scene1' from '/opt/buttonboard/assets/scene1.json'…
```

👉 Advantage: the `2000` (AssetLoaded) ID is clearly visible and easy to filter.

---

## ✅ Best Practices
- **Always use `LogEvents`** instead of ad-hoc `EventId`s  
- **Add contextual messages** with parameters (avoid static strings only)  
- **Respect severity levels** (`LogInformation`, `LogWarning`, `LogError`, `LogCritical`)  
- **Add new IDs in dedicated 100-blocks** for new functional domains  
- **Keep this documentation updated** when new IDs are introduced  

---