---
tags:
aliases: 40275870-f101-4fa0-b41b-bd904050851a
created: 2025-08-12 17:43:22
modified: 2025-08-12 17:43:22
visit-later: true
parent:
---
awesome—let’s tighten the project into a super-clear, interview-ready hexagonal app you can finish in 1–2 days. I’ll walk you through **exactly what to do** and **why** at every step. You can skim the “Do” blocks and read the “Why” lines when you want the reasoning.

---

# 1) Create the clean solution layout

**Do (from any folder you like):**

```bash
mkdir RefurbFlow && cd RefurbFlow
dotnet new sln -n RefurbFlow

# keep things tidy
mkdir -p src tests
cd src
dotnet new classlib -n RefurbFlow.Domain -f net8.0
dotnet new classlib -n RefurbFlow.Application -f net8.0
dotnet new classlib -n RefurbFlow.Adapters.InMemory -f net8.0
dotnet new web      -n RefurbFlow.Api -f net8.0
cd ../tests
dotnet new xunit    -n RefurbFlow.Tests -f net8.0
cd ..

# add to solution
dotnet sln RefurbFlow.sln add src/*/*.csproj tests/*/*.csproj
```

**Why:**

- `Domain` = business rules/entities.
    
- `Application` = **ports** (interfaces) + **use cases**.
    
- `Adapters.InMemory` = concrete **adapters** that implement ports (fast to run, easy to swap later).
    
- `Api` = composition root + HTTP endpoints (inbound adapter).
    
- `Tests` = unit tests against policies/use cases.
    

---

# 2) Wire project references (enforce clean dependencies)

**Do (from repo root):**

```bash
dotnet add src/RefurbFlow.Application/RefurbFlow.Application.csproj reference src/RefurbFlow.Domain/RefurbFlow.Domain.csproj
dotnet add src/RefurbFlow.Adapters.InMemory/RefurbFlow.Adapters.InMemory.csproj reference src/RefurbFlow.Application/RefurbFlow.Application.csproj src/RefurbFlow.Domain/RefurbFlow.Domain.csproj
dotnet add src/RefurbFlow.Api/RefurbFlow.Api.csproj reference src/RefurbFlow.Application/RefurbFlow.Application.csproj src/RefurbFlow.Adapters.InMemory/RefurbFlow.Adapters.InMemory.csproj
dotnet add tests/RefurbFlow.Tests/RefurbFlow.Tests.csproj reference src/RefurbFlow.Application/RefurbFlow.Application.csproj src/RefurbFlow.Domain/RefurbFlow.Domain.csproj
```

**Why:**

- **Application → Domain:** use cases need domain types.
    
- **Adapters → Application & Domain:** adapters implement ports and often store domain entities.
    
- **Api → Application & Adapters:** Api chooses _which_ adapters to use and calls use cases.
    
- **Tests → Application & Domain:** test policies + use cases without infrastructure.
    

> In hexagonal, dependencies point **inward**: Infrastructure depends on Application/Domain, never the other way.

---

# 3) Set strict compiler settings (catch mistakes early)

**Do:** open each `.csproj` and ensure this `<PropertyGroup>` is present:

```xml
<PropertyGroup>
  <TargetFramework>net8.0</TargetFramework>
  <Nullable>enable</Nullable>
  <ImplicitUsings>enable</ImplicitUsings>
  <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
</PropertyGroup>
```

**Why:**

- Nullability + warnings-as-errors = fewer production footguns and better interview impression.
    

---

# 4) Implement the Domain (pure business state)

**Do:** create `src/RefurbFlow.Domain/Device.cs`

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
        if (storageGb <= 0) throw new ArgumentOutOfRangeException(nameof(storageGb));
        if (batteryHealthPercent is < 0 or > 100) throw new ArgumentOutOfRangeException(nameof(batteryHealthPercent));
        if (scratchCount < 0) throw new ArgumentOutOfRangeException(nameof(scratchCount));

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

**Why:**

- Domain holds rules + invariants (ranges, required fields) and zero infrastructure knowledge.
    

---

# 5) Define Application **ports** and **DTOs** (stable boundaries)

**Do:** create `src/RefurbFlow.Application/Ports.cs`

```csharp
using RefurbFlow.Domain;

namespace RefurbFlow.Application;

public interface IClock { DateTimeOffset UtcNow { get; } }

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

public interface IInventoryReadModel
{
    Task IndexAsync(Device device, CancellationToken ct = default);
}

// Output DTO to avoid leaking Domain types to API callers
public sealed record DeviceDto(
    Guid Id, string Imei, string Model, int StorageGb,
    int BatteryHealthPercent, int ScratchCount,
    DeviceGrade? Grade, DateTimeOffset CreatedAt, DateTimeOffset? GradedAt);
```

**Why:**

- Ports = **interfaces** Application depends on. Adapters implement them.
    
- `DeviceDto` = clean API boundary (you control outward contract, not your internal domain class).
    

---

# 6) Write the **use cases** (thin orchestration)

**Do:** create `src/RefurbFlow.Application/UseCases.cs`

```csharp
using RefurbFlow.Domain;

namespace RefurbFlow.Application;

public static class Mappers
{
    public static DeviceDto ToDto(this Device d) =>
        new(d.Id, d.Imei, d.Model, d.StorageGb, d.BatteryHealthPercent, d.ScratchCount, d.Grade, d.CreatedAt, d.GradedAt);
}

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

    public sealed record Command(
        string Imei,
        string Model,
        int StorageGb,
        int BatteryHealthPercent,
        int ScratchCount);

    public async Task<Guid> HandleAsync(Command cmd, CancellationToken ct = default)
    {
        var id = Guid.NewGuid();
        var now = _clock.UtcNow;

        var device = new Device(
            id, cmd.Imei, cmd.Model, cmd.StorageGb,
            cmd.BatteryHealthPercent, cmd.ScratchCount, now);

        // grade immediately (keeps demo tight)
        var grade = _grading.Compute(cmd.BatteryHealthPercent, cmd.ScratchCount);
        device.ApplyGrade(grade, now);

        await _repo.AddAsync(device, ct);
        await _readModel.IndexAsync(device, ct);
        await _bus.PublishAsync(new DeviceGraded(device.Id, grade, now), ct);

        return id;
    }
}

public sealed class GetDevice
{
    private readonly IDeviceRepository _repo;
    public GetDevice(IDeviceRepository repo) => _repo = repo;

    public async Task<DeviceDto?> HandleAsync(Guid id, CancellationToken ct = default)
    {
        var d = await _repo.GetAsync(id, ct);
        return d?.ToDto();
    }
}
```

**Why:**

- Use cases are **application services** that coordinate domain + ports (no HTTP, no DB code here).
    
- Mapping to `DeviceDto` keeps API independent from Domain’s internal shape.
    

---

# 7) Add **in-memory adapters** (so you can run immediately)

**Do:** create `src/RefurbFlow.Adapters.InMemory/InMemory.cs`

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
        Console.WriteLine($"[EVENT] {@event}");
        return Task.CompletedTask;
    }
}

public sealed class InMemoryInventoryReadModel : IInventoryReadModel
{
    public Task IndexAsync(Device device, CancellationToken ct = default) => Task.CompletedTask;
}
```

**Why:**

- You’ll demo the whole flow **without** Postgres/Kafka/Elastic.
    
- Later, you can swap these for EF/Kafka/Elastic adapters with zero changes to use cases.
    

---

# 8) Expose minimal HTTP endpoints (inbound adapter)

**Do:** replace `src/RefurbFlow.Api/Program.cs` with:

```csharp
using RefurbFlow.Application;
using RefurbFlow.Adapters.InMemory;

var builder = WebApplication.CreateBuilder(args);

// DI: wire ports -> adapters
builder.Services.AddSingleton<IClock, SystemClock>();
builder.Services.AddSingleton<IDeviceRepository, InMemoryDeviceRepository>();
builder.Services.AddSingleton<IGradingPolicy, SimpleGradingPolicy>();
builder.Services.AddSingleton<IEventBus, InMemoryEventBus>();
builder.Services.AddSingleton<IInventoryReadModel, InMemoryInventoryReadModel>();

// use cases
builder.Services.AddScoped<RegisterDevice>();
builder.Services.AddScoped<GetDevice>();

// optional: Swagger for clicky demo
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

app.MapGet("/health", () => Results.Ok(new { status = "ok" }));

app.MapPost("/api/devices/intake", async (RegisterDevice useCase, RegisterDevice.Command cmd, CancellationToken ct) =>
{
    var id = await useCase.HandleAsync(cmd, ct);
    return Results.Created($"/api/devices/{id}", new { id });
});

app.MapGet("/api/devices/{id:guid}", async (Guid id, GetDevice useCase, CancellationToken ct) =>
{
    var dto = await useCase.HandleAsync(id, ct);
    return dto is null ? Results.NotFound() : Results.Ok(dto);
});

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.Run();
```

**Why:**

- API is just an **inbound adapter** calling use cases; it doesn’t know storage or events.
    
- Swagger lets you demo without `curl`.
    

---

# 9) Clean out template files (avoid conflicts)

**Do:**

```bash
rm src/RefurbFlow.Domain/Class1.cs 2>/dev/null || true
rm src/RefurbFlow.Application/Class1.cs 2>/dev/null || true
rm src/RefurbFlow.Adapters.InMemory/Class1.cs 2>/dev/null || true
```

**Why:**

- The `classlib` template drops `Class1.cs`. It’s unused and can confuse the compiler.
    

---

# 10) Build & run (Linux Mint)

**Do:**

```bash
dotnet build
dotnet run --project src/RefurbFlow.Api
```

**Why:**

- Quick smoke test. Kestrel defaults to `http://localhost:5000` in Dev for minimal APIs.
    

**Test it:**

```bash
# health
curl http://localhost:5000/health

# register a device
curl -X POST http://localhost:5000/api/devices/intake \
  -H "Content-Type: application/json" \
  -d '{"imei":"356789012345678","model":"iPhone 12","storageGb":128,"batteryHealthPercent":88,"scratchCount":2}'

# copy the GUID and fetch
curl http://localhost:5000/api/devices/<GUID>
```

Or open `http://localhost:5000/swagger` and click the endpoints.

---

# 11) Minimal tests (prove correctness fast)

**Do:** replace `tests/RefurbFlow.Tests/UnitTest1.cs` with:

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
    public void Policy_maps_inputs_to_grades(int battery, int scratches, DeviceGrade expected)
    {
        var policy = new SimpleGradingPolicy();
        Assert.Equal(expected, policy.Compute(battery, scratches));
    }
}
```

**Do:** run tests

```bash
dotnet test
```

**Why:**

- Shows you can **unit test policies** without infrastructure.
    

---

# 12) What you’ll say in the interview (and why it’s true)

- **Architecture:** “Ports live in Application; Domain has no infra refs; API is just a controller over use cases; Adapters implement ports and are swappable.”
    
- **Testability:** “Time via `IClock`; grading is a pure policy; use cases are thin and easy to test.”
    
- **Extensibility:** “Swap in EF Core/Postgres for `IDeviceRepository`, Kafka for `IEventBus`, Elasticsearch for `IInventoryReadModel`—no use case changes.”
    
- **Real-world fit:** “This mirrors a refurb pipeline: intake → grading → publish → index for search.”
    

---

# 13) Optional “polish if time permits” (nice extras)

**EF Core (persistence adapter)**

- Add project `RefurbFlow.Adapters.Ef` and implement `IDeviceRepository` with DbContext and Postgres.
    
- Why: demonstrates you can add a **real adapter** without touching Application/Domain.
    

**Kafka/Redpanda (event bus)**

- Add `Confluent.Kafka` producer implementing `IEventBus`.
    
- Why: shows event-driven chops.
    

**Elasticsearch (read model)**

- Add `Elastic.Clients.Elasticsearch` indexer implementing `IInventoryReadModel`.
    
- Why: fast inventory filtering/search.
    

**Docker Compose for infra**

- If you want a one-liner spin-up (Postgres/Redpanda/Elastic), I can drop a `docker-compose.yml`.
    
- Why: shows you think about environments, even if the app runs fine in-memory.
    

---

# 14) Tiny ASCII diagram (for your README)

```
            +------------------+
            |      Domain      |  (Device, DeviceGrade; pure rules)
            +--------^---------+
                     |
                     v
          +----------------------+
          |     Application      |  (Ports + Use Cases + DTOs)
          | IDeviceRepository    |
          | IEventBus, IClock    |
          | IGradingPolicy       |
          | IInventoryReadModel  |
          +----^----------^------+
               |          |
         +-----+----+  +--+--------------+
         |  API     |  | Adapters.InMemory|
         | (HTTP)   |  | Repo, EventBus,  |
         |          |  | Clock, ReadModel |
         +----------+  +------------------+
```

---

## TL;DR action list

1. Make projects + references (Sections 1–2).
    
2. Paste the code in 4–8.
    
3. Build, run, hit `/swagger` or `curl` (Section 10).
    
4. Add the test file and run `dotnet test` (Section 11).
    
5. If time, add Docker/EF/Kafka/Elastic adapters (Section 13) as talking points.
    

If you want, say the word and I’ll generate a **copy-paste README.md** with these commands, the diagram, and a 60-second demo script for the interview.