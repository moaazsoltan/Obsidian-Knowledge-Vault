---
tags:
aliases: 924f3685-1f72-4cb3-b18c-ae6ff20070a3
created: 2025-08-12 01:45:57
modified: 2025-08-12 01:45:57
visit-later: true
parent:
---
Awesome—let’s scaffold a tiny, interview-ready hexagonal app you can build in 1–2 days: **RefurbFlow**. It models a refurbisher’s intake + auto-grading flow and cleanly shows ports/adapters, events, and a tiny read model.

I’ll give you:

1. exact `dotnet` commands,
    
2. file/folder layout,
    
3. minimal code to paste (runs with in-memory adapters),
    
4. optional infra (Kafka/Elastic/Postgres via Docker) you can add if you have time.
    

---

# 1) Create the solution & projects

```bash
# create solution
mkdir RefurbFlow && cd RefurbFlow
dotnet new sln -n RefurbFlow

# projects (all .NET 8 LTS)
dotnet new classlib -n RefurbFlow.Domain -f net8.0
dotnet new classlib -n RefurbFlow.Application -f net8.0
dotnet new classlib -n RefurbFlow.Adapters.InMemory -f net8.0
dotnet new web      -n RefurbFlow.Api -f net8.0
dotnet new console  -n RefurbFlow.Worker -f net8.0
dotnet new xunit    -n RefurbFlow.Tests -f net8.0

# references (hexagonal: Api/Worker depend on Application; Application depends on Domain; Adapters implement Application ports)
dotnet add RefurbFlow.Application/RefurbFlow.Application.csproj reference RefurbFlow.Domain/RefurbFlow.Domain.csproj
dotnet add RefurbFlow.Adapters.InMemory/RefurbFlow.Adapters.InMemory.csproj reference RefurbFlow.Application/RefurbFlow.Application.csproj RefurbFlow.Domain/RefurbFlow.Domain.csproj
dotnet add RefurbFlow.Api/RefurbFlow.Api.csproj reference RefurbFlow.Application/RefurbFlow.Application.csproj RefurbFlow.Adapters.InMemory/RefurbFlow.Adapters.InMemory.csproj
dotnet add RefurbFlow.Worker/RefurbFlow.Worker.csproj reference RefurbFlow.Application/RefurbFlow.Application.csproj RefurbFlow.Adapters.InMemory/RefurbFlow.Adapters.InMemory.csproj
dotnet add RefurbFlow.Tests/RefurbFlow.Tests.csproj reference RefurbFlow.Application/RefurbFlow.Application.csproj RefurbFlow.Domain/RefurbFlow.Domain.csproj

# quality knobs
dotnet new editorconfig
```

Folder shape (after pasting code below):

```css
RefurbFlow/
  src/
    RefurbFlow.Domain/
    RefurbFlow.Application/
    RefurbFlow.Adapters.InMemory/
    RefurbFlow.Api/
    RefurbFlow.Worker/
  tests/
    RefurbFlow.Tests/
  docker/
    docker-compose.yml   (optional infra, if you have time)
```

(You can move projects into `src/` and `tests/` after creation if you like; just update paths in the solution.)

---

# 2) Domain (entities & value objects)

**RefurbFlow.Domain/Device.cs**

```csharp
namespace RefurbFlow.Domain;

public enum DeviceGrade { A, B, C, Reject }

public sealed class Device
{
    public Guid Id { get; }
    public string Imei { get; }
    public string Model { get; }
    public int StorageGb { get; }
    public int BatteryHealthPercent { get; private set; }
    public int ScratchCount { get; private set; }
    public DeviceGrade? Grade { get; private set; }
    public DateTimeOffset CreatedAt { get; }
    public DateTimeOffset? GradedAt { get; private set; }

    public Device(Guid id, string imei, string model, int storageGb, int batteryHealthPercent, int scratchCount, DateTimeOffset createdAt)
    {
        if (string.IsNullOrWhiteSpace(imei)) throw new ArgumentException("IMEI required");
        if (batteryHealthPercent is < 0 or > 100) throw new ArgumentOutOfRangeException(nameof(batteryHealthPercent));
        if (storageGb <= 0) throw new ArgumentOutOfRangeException(nameof(storageGb));

        Id = id;
        Imei = imei.Trim();
        Model = model.Trim();
        StorageGb = storageGb;
        BatteryHealthPercent = batteryHealthPercent;
        ScratchCount = scratchCount;
        CreatedAt = createdAt;
    }

    public void ApplyGrade(DeviceGrade grade, DateTimeOffset gradedAt)
    {
        Grade = grade;
        GradedAt = gradedAt;
    }
}
```

---

# 3) Application (ports + use cases)

**Ports** (hexagonal boundaries):

**RefurbFlow.Application/Ports.cs**

```csharp
using RefurbFlow.Domain;

namespace RefurbFlow.Application;

public interface IClock
{
    DateTimeOffset UtcNow { get; }
}

public interface IDeviceRepository
{
    Task AddAsync(Device device, CancellationToken ct = default);
    Task<Device?> GetAsync(Guid id, CancellationToken ct = default);
}

public interface IGradingPolicy
{
    DeviceGrade Compute(int batteryHealthPercent, int scratchCount);
}

public record DeviceGraded(Guid DeviceId, DeviceGrade Grade, DateTimeOffset OccurredAt);

public interface IEventBus
{
    Task PublishAsync<T>(T @event, CancellationToken ct = default);
}

public interface IInventoryReadModel // e.g., for search listing
{
    Task IndexAsync(Device device, CancellationToken ct = default);
}
```

**Use cases** (application services):

**RefurbFlow.Application/UseCases.cs**

```csharp
using RefurbFlow.Domain;

namespace RefurbFlow.Application;

public sealed class RegisterDevice
{
    private readonly IDeviceRepository _repo;
    private readonly IGradingPolicy _grading;
    private readonly IEventBus _bus;
    private readonly IClock _clock;
    private readonly IInventoryReadModel _readModel;

    public RegisterDevice(IDeviceRepository repo, IGradingPolicy grading, IEventBus bus, IClock clock, IInventoryReadModel readModel)
    {
        _repo = repo; _grading = grading; _bus = bus; _clock = clock; _readModel = readModel;
    }

    public async Task<Guid> HandleAsync(Command cmd, CancellationToken ct = default)
    {
        var id = Guid.NewGuid();
        var now = _clock.UtcNow;

        var device = new Device(
            id, cmd.Imei, cmd.Model, cmd.StorageGb,
            cmd.BatteryHealthPercent, cmd.ScratchCount, now);

        // Immediate grading for the demo (simple, deterministic)
        var grade = _grading.Compute(cmd.BatteryHealthPercent, cmd.ScratchCount);
        device.ApplyGrade(grade, now);

        await _repo.AddAsync(device, ct);
        await _readModel.IndexAsync(device, ct);
        await _bus.PublishAsync(new DeviceGraded(device.Id, grade, now), ct);

        return id;
    }

    public sealed record Command(
        string Imei,
        string Model,
        int StorageGb,
        int BatteryHealthPercent,
        int ScratchCount);
}

public sealed class GetDevice
{
    private readonly IDeviceRepository _repo;
    public GetDevice(IDeviceRepository repo) => _repo = repo;

    public Task<Device?> HandleAsync(Guid id, CancellationToken ct = default)
        => _repo.GetAsync(id, ct);
}
```

---

# 4) In-memory adapters (runnable immediately)

**RefurbFlow.Adapters.InMemory/InMemory.cs**

```csharp
using System.Collections.Concurrent;
using RefurbFlow.Application;
using RefurbFlow.Domain;

namespace RefurbFlow.Adapters.InMemory;

public sealed class SystemClock : IClock
{
    public DateTimeOffset UtcNow => DateTimeOffset.UtcNow;
}

public sealed class InMemoryDeviceRepository : IDeviceRepository
{
    private readonly ConcurrentDictionary<Guid, Device> _store = new();

    public Task AddAsync(Device device, CancellationToken ct = default)
    {
        _store[device.Id] = device;
        return Task.CompletedTask;
    }

    public Task<Device?> GetAsync(Guid id, CancellationToken ct = default)
        => Task.FromResult(_store.TryGetValue(id, out var d) ? d : null);
}

public sealed class SimpleGradingPolicy : IGradingPolicy
{
    public DeviceGrade Compute(int battery, int scratches)
    {
        if (battery >= 90 && scratches <= 1) return DeviceGrade.A;
        if (battery >= 80 && scratches <= 3) return DeviceGrade.B;
        if (battery >= 70 && scratches <= 6) return DeviceGrade.C;
        return DeviceGrade.Reject;
    }
}

public sealed class InMemoryEventBus : IEventBus
{
    public Task PublishAsync<T>(T @event, CancellationToken ct = default)
    {
        // For the demo, just log. (You’ll swap to Kafka later.)
        Console.WriteLine($"[EVENT] {@event}");
        return Task.CompletedTask;
    }
}

public sealed class InMemoryInventoryReadModel : IInventoryReadModel
{
    // Pretend this is Elasticsearch; for demo, we do nothing.
    public Task IndexAsync(Device device, CancellationToken ct = default) => Task.CompletedTask;
}
```

---

# 5) API (Minimal API)

**RefurbFlow.Api/Program.cs**

```csharp
using RefurbFlow.Application;
using RefurbFlow.Adapters.InMemory;

var builder = WebApplication.CreateBuilder(args);

// Wire up ports -> adapters
builder.Services.AddSingleton<IClock, SystemClock>();
builder.Services.AddSingleton<IDeviceRepository, InMemoryDeviceRepository>();
builder.Services.AddSingleton<IGradingPolicy, SimpleGradingPolicy>();
builder.Services.AddSingleton<IEventBus, InMemoryEventBus>();
builder.Services.AddSingleton<IInventoryReadModel, InMemoryInventoryReadModel>();

builder.Services.AddScoped<RegisterDevice>();
builder.Services.AddScoped<GetDevice>();

var app = builder.Build();

app.MapGet("/health", () => Results.Ok(new { status = "ok" }));

app.MapPost("/api/devices/intake", async (RegisterDevice useCase, RegisterDevice.Command cmd, CancellationToken ct) =>
{
    var id = await useCase.HandleAsync(cmd, ct);
    return Results.Created($"/api/devices/{id}", new { id });
});

app.MapGet("/api/devices/{id:guid}", async (Guid id, GetDevice useCase, CancellationToken ct) =>
{
    var device = await useCase.HandleAsync(id, ct);
    return device is null ? Results.NotFound() : Results.Ok(new {
        device.Id, device.Imei, device.Model, device.StorageGb,
        device.BatteryHealthPercent, device.ScratchCount,
        device.Grade, device.CreatedAt, device.GradedAt
    });
});

app.Run();
```

**RefurbFlow.Api/RefurbFlow.Api.csproj** – ensure nullable & warnings:

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>
</Project>
```

(You can add the same `Nullable/TreatWarningsAsErrors` props to the other `.csproj` files.)

---

# 6) Background worker (optional demo)

For the in-memory bus, there’s nothing to consume. But you can still show a **K8s/worker story** by starting a console app that would consume Kafka later. For now it just runs and prints—it proves your boundaries.

**RefurbFlow.Worker/Program.cs**

```csharp
using RefurbFlow.Application;
using RefurbFlow.Adapters.InMemory;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

await Host.CreateDefaultBuilder(args)
    .ConfigureServices(s =>
    {
        s.AddSingleton<IClock, SystemClock>();
        s.AddSingleton<IDeviceRepository, InMemoryDeviceRepository>();
        s.AddSingleton<IGradingPolicy, SimpleGradingPolicy>();
        s.AddSingleton<IEventBus, InMemoryEventBus>();
        s.AddSingleton<IInventoryReadModel, InMemoryInventoryReadModel>();
        s.AddHostedService<NoopConsumer>();
    })
    .RunConsoleAsync();

public sealed class NoopConsumer : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        Console.WriteLine("InventoryProjector started (swap to Kafka later).");
        while (!stoppingToken.IsCancellationRequested) await Task.Delay(1000, stoppingToken);
    }
}
```

---

# 7) Tests (show you can test policies/use cases)

**RefurbFlow.Tests/GradingPolicyTests.cs**

```csharp
using RefurbFlow.Adapters.InMemory;
using RefurbFlow.Domain;

namespace RefurbFlow.Tests;

public class GradingPolicyTests
{
    [Theory]
    [InlineData(95, 0, DeviceGrade.A)]
    [InlineData(85, 3, DeviceGrade.B)]
    [InlineData(72, 6, DeviceGrade.C)]
    [InlineData(60, 10, DeviceGrade.Reject)]
    public void Simple_policy_maps_inputs_to_grades(int battery, int scratches, DeviceGrade expected)
    {
        var policy = new SimpleGradingPolicy();
        Assert.Equal(expected, policy.Compute(battery, scratches));
    }
}
```

Add xUnit packages if not already present (the template includes them).

---

# 8) Run it

```bash
dotnet build
dotnet run --project RefurbFlow.Api
```

Test with curl:

```bash
# health
curl http://localhost:5000/health

# register (intake + grade)
curl -X POST http://localhost:5000/api/devices/intake \
  -H "Content-Type: application/json" \
  -d '{"imei":"356789012345678","model":"iPhone 12","storageGb":128,"batteryHealthPercent":88,"scratchCount":2}'

# fetch by id (use the id from the previous response)
curl http://localhost:5000/api/devices/<GUID>
```

If you prefer Kestrel’s default port 5000/5001, you’re good; otherwise set `ASPNETCORE_URLS=http://localhost:5080`.

---

# 9) “If there’s time” – real adapters via Docker (talking point ready)

Drop this `docker/docker-compose.yml` for infra you can mention in the interview. You don’t need to wire it now, but it shows you know the stack they listed.

```yaml
version: "3.9"
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: refurb
      POSTGRES_USER: refurb
      POSTGRES_DB: refurbdb
    ports: ["5432:5432"]
  redpanda:
    image: redpandadata/redpanda:v24.1.8
    command:
      - redpanda start --overprovisioned --smp 1 --memory 512M --mode dev-container --set redpanda.auto_create_topics_enabled=true
    ports: ["9092:9092","9644:9644"]
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.13.4
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports: ["9200:9200"]
  kibana:
    image: docker.elastic.co/kibana/kibana:8.13.4
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    ports: ["5601:5601"]
```

Then:

```bash
docker compose -f docker/docker-compose.yml up -d
```

**How to extend (talking points + TODOs):**

- **Persistence adapter (EF Core + Postgres):** implement `IDeviceRepository` with DbContext, tables `devices` (id, imei, model, storage_gb, battery, scratches, grade, created_at, graded_at).
    
- **Event bus adapter (Kafka/Redpanda):** implement `IEventBus` using `Confluent.Kafka` producer; create topic `device-graded`. Worker subscribes and updates a read model.
    
- **Search adapter (Elasticsearch):** implement `IInventoryReadModel` using `Elastic.Clients.Elasticsearch` to index `{id, model, grade, storageGb, battery, scratches}` for quick B2B filters.
    

This lets you demo: **write model (Postgres)**, **events (Kafka)**, **read model (Elastic)** → classic hexagonal + CQRS vibes.

---

# 10) 2-day plan (so you don’t overbuild)

**Day 1 (core + in-memory)**

- Finish the code above, run API, add 1–2 more endpoints (e.g., GET `/api/devices/search?grade=A&model=iphone` that filters via the in-memory repo).
    
- Write 3–5 unit tests (grading, register use case happy path, invalid input throws).
    

**Day 2 (polish + interview wins)**

- Add validation (battery 0–100, IMEI length).
    
- Add OpenAPI/Swagger (`Swashbuckle.AspNetCore`) so you can click-demo endpoints.
    
- Add a readme with architecture diagram (ASCII is fine).
    
- If time remains, spin up Docker infra and add a **second** repository adapter (`EfDeviceRepository`) but keep the app defaulting to in-memory via DI profiles.
    

---

# 11) Interview talking points (short & punchy)

- **Hexagonal boundaries:** “Ports live in `Application`; Domain has no infrastructure references. API/Worker depend only on ports; adapters implement them.”
    
- **Policy encapsulation:** “Grading is a pluggable policy; we can A/B or change business rules without touching controllers.”
    
- **Event-driven read model:** “`DeviceGraded` publishes immediately; a worker can project to Elastic for fast B2B search.”
    
- **Swap adapters:** “In-memory for fast tests; EF/Kafka/Elastic for prod—no changes to use cases.”
    
- **Testability:** “Time via `IClock`; pure policy tests are trivial; use cases are thin orchestrators.”
    

---

If you want, I can also add:

- a Swagger setup,
    
- a simple ASCII architecture diagram,
    
- EF Core entity + migration for Postgres,
    
- and a basic Kafka producer/consumer stub.
    

Say the word and I’ll drop those snippets too.