# Development 👩‍💻👨‍💻

This page is for contributors who want to extend or modify **Buttonboard**.

---

## 📂 Project Structure

The main solution contains the following projects:

- **BSolutions.Buttonboard.App**  
  Entry point and runtime host.

- **BSolutions.Buttonboard.Services**  
  Core services such as `SceneLoader`, `ScenarioRuntime`, and integrations.

- **BSolutions.Buttonboard.Scenario**  
  Example scenarios (e.g., Horrorhouse).

- **BSolutions.Buttonboard.Tests**  
  Unit tests for services and components.

---

## 🛠️ Build & Run

```bash
git clone https://github.com/knxhelden/Buttonboard.git
cd Buttonboard
dotnet build
dotnet test
dotnet run --project BSolutions.Buttonboard.App
```

---

## ➕ Adding a New Action

1. Create a new class implementing the required interface (e.g. `IActionExecutor`).  
2. Register it in the dependency injection container.  
3. Define its **action name** (e.g., `"my.custom.action"`).  
4. Add argument validation and logging.  
5. Write a unit test.  

Example (pseudo code):
```csharp
public class MyCustomAction : IActionHandler
{
    public string Name => "my.custom.action";

    public Task ExecuteAsync(ActionContext context)
    {
        var arg = context.Args.GetString("myArg", required: true);
        // Do something useful
        return Task.CompletedTask;
    }
}
```

---

## 📖 Coding Guidelines

- **Use async/await** consistently.  
- **Log at appropriate levels** (`info`, `warn`, `error`).  
- **Validate input** arguments – scenes may contain mistakes.  
- **Keep actions idempotent** where possible.  

---

## 🧪 Testing

- Use **xUnit** for unit tests.  
- Place tests in `BSolutions.Buttonboard.Tests`.  
- Run tests locally with:
```bash
dotnet test
```

---

## 🚀 Roadmap for Developers

- Expand supported integrations (DMX, OSC, REST APIs).  
- Improve configuration schema validation.  
- Add a web-based editor for scenes.  
