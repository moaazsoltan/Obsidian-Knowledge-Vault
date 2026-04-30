---
tags:
aliases: 2bf12d67-73f1-45c8-ad52-24a488cf6c90
created: 2025-08-12 01:35:38
modified: 2025-08-12 01:35:38
visit-later: true
parent:
---
## Goal

Build a tiny but realistic system for a phone‑refurb company that shows: C#/.NET 9 (or 8), Hexagonal (Ports & Adapters), clean code & DDD-lite, async events with Kafka (or Redpanda), relational persistence with EF Core + PostgreSQL, search with Elasticsearch, containerization, and (optionally) a minimal Kubernetes deploy.

You’ll implement a **vertical slice**: device intake → automated grading → inventory indexed for search. Keep scope tight to finish in 1–2 days.

---
## Domain & MVP Scope

**Business slice**

- Register a used phone (IMEI, model, storage, battery health, cosmetic score)
- Grade the device (A/B/C) with simple rules
- Publish `DeviceGraded` event
- Project to a read model and **index into Elasticsearch** for fast inventory search
- Query inventory: filter by model, grade, storage

**Out of scope (nice-to-have):** orders, pricing, diagnostics integration, outbox/transactional messaging, full user auth.

---

## Architecture (Hexagonal)


```
                        ┌──────────────────────────────────┐
                        │          Web API (REST)          │  ← Adapter (Inbound)
                        └───────────────┬──────────────────┘
                                        │ Calls Use Cases
       ┌─────────────────────────────────┼─────────────────────────────────┐
       │                                 │                                 │
       ▼                                 ▼                                 ▼
┌───────────────┐                ┌────────────────┐               ┌──────────────────┐
│   Domain      │                │ Application    │               │  Ports (Interfaces)
│ Entities/VOs  │  ← pure C#     │  Services      │               │  IDeviceRepo,     │
│ (Device, IMEI)│                │ (use cases)    │               │  IGradePolicy,    │
└───────────────┘                └────────────────┘               │  IEventBus,       │
                                                                  │  IInventoryIndex  │
                                                                  └──────────────────┘
       ▲                                 ▲                                 ▲
       │                                 │                                 │
       │                Implemented by Adapters (Outbound)                │
       └───────────────┬─────────────────────────────┬────────────────────┘
                       │                             │
             ┌─────────▼─────────┐          ┌────────▼─────────┐         ┌────────▼─────────┐
             │ Persistence (EF)  │          │ Kafka Producer   │         │ Elasticsearch     │
             │  PostgreSQL       │          │ + Consumer       │         │  Indexer/Query    │
             └───────────────────┘          └───────────────────┘         └───────────────────┘
```

**Services (2 processes to show microservices/eventing):**

1. **DeviceIntake.Api** (write side): REST endpoints, domain + use cases, EF Core repo, Kafka **producer**.
    
2. **InventoryProjector** (worker): Kafka **consumer**, builds read model + indexes to Elasticsearch; optional tiny **Inventory.Api** for GET /inventory using Elastic.
    

---

## Solution Layout

```
RefurbFlow.sln
/src
  /Core                      # Domain + Application + Ports (pure C#)
    Domain/
      Device.cs
      IMEI.cs
      Grade.cs
      Rules/GradePolicy.cs
    Application/
      Commands/RegisterDevice.cs
      Commands/GradeDevice.cs
      Events/DeviceGraded.cs
      Services/DeviceIntakeService.cs
    Ports/
      IDeviceRepository.cs
      IGradePolicy.cs
      IEventBus.cs
      IInventoryIndexer.cs    # optional (used by projector)
  /Adapters
    Persistence.EF/
      RefurbDbContext.cs
      EfDeviceRepository.cs
      Migrations/
    Messaging.Kafka/
      KafkaEventBus.cs        # producer
      KafkaConsumer.cs        # used by projector
    Search.Elastic/
      ElasticInventoryIndexer.cs
      ElasticInventoryQueries.cs
  /DeviceIntake.Api           # ASP.NET Minimal API
    Program.cs
    Endpoints/DevicesEndpoints.cs
    appsettings.json
  /InventoryProjector         # .NET worker service / console
    Program.cs
  /Inventory.Api (optional)   # Query API backed by Elastic
    Program.cs
/infra
  docker-compose.yml          # Postgres, Redpanda(Kafka), Elasticsearch
  k8s/
    device-intake-api.yaml
    inventory-projector.yaml
```

---

## Domain Model (Core)

```csharp
// Domain/IMEI.cs
public readonly record struct IMEI(string Value)
{
    public override string ToString() => Value;
}

// Domain/Grade.cs
public enum Grade { A, B, C }

// Domain/Device.cs
public class Device
{
    public Guid Id { get; private set; } = Guid.NewGuid();
    public IMEI Imei { get; private set; }
    public string Model { get; private set; }
    public int StorageGb { get; private set; }
    public int BatteryHealth { get; private set; } // 0-100
    public int CosmeticScore { get; private set; } // 0-10
    public Grade? Grade { get; private set; }

    public Device(IMEI imei, string model, int storageGb, int batteryHealth, int cosmeticScore)
    {
        Imei = imei; Model = model; StorageGb = storageGb;
        BatteryHealth = batteryHealth; CosmeticScore = cosmeticScore;
    }

    public void ApplyGrade(Grade grade) => Grade = grade;
}

// Rules/GradePolicy.cs
public interface IGradePolicy { Grade Calculate(Device d); }

public sealed class SimpleGradePolicy : IGradePolicy
{
    public Grade Calculate(Device d)
    {
        // very rough rule-of-thumb grading
        if (d.BatteryHealth >= 90 && d.CosmeticScore >= 8) return Grade.A;
        if (d.BatteryHealth >= 80 && d.CosmeticScore >= 6) return Grade.B;
        return Grade.C;
    }
}

// Application/Events/DeviceGraded.cs
public sealed record DeviceGraded(
    Guid DeviceId,
    string Model,
    int StorageGb,
    int BatteryHealth,
    string Grade,
    DateTimeOffset OccurredAt
);

// Ports
public interface IDeviceRepository
{
    Task AddAsync(Device d, CancellationToken ct = default);
    Task<Device?> GetAsync(Guid id, CancellationToken ct = default);
    Task UpdateAsync(Device d, CancellationToken ct = default);
}

public interface IEventBus
{
    Task PublishAsync<T>(string topic, T @event, CancellationToken ct = default);
}

public interface IInventoryIndexer
{
    Task IndexAsync(object view, CancellationToken ct = default);
}

// Application/Services/DeviceIntakeService.cs
public sealed class DeviceIntakeService
{
    private readonly IDeviceRepository _repo;
    private readonly IGradePolicy _policy;
    private readonly IEventBus _bus;

    public DeviceIntakeService(IDeviceRepository repo, IGradePolicy policy, IEventBus bus)
    { _repo = repo; _policy = policy; _bus = bus; }

    public async Task<Guid> RegisterDeviceAsync(IMEI imei, string model, int storageGb, int battery, int cosmetic, CancellationToken ct = default)
    {
        var device = new Device(imei, model, storageGb, battery, cosmetic);
        await _repo.AddAsync(device, ct);
        return device.Id;
    }

    public async Task<Grade> GradeDeviceAsync(Guid id, CancellationToken ct = default)
    {
        var device = await _repo.GetAsync(id, ct) ?? throw new KeyNotFoundException("Device not found");
        var grade = _policy.Calculate(device);
        device.ApplyGrade(grade);
        await _repo.UpdateAsync(device, ct);
        await _bus.PublishAsync("device.graded", new DeviceGraded(device.Id, device.Model, device.StorageGb, device.BatteryHealth, grade.ToString(), DateTimeOffset.UtcNow), ct);
        return grade;
    }
}
```

---

## EF Core Adapter (Persistence)

```csharp
// Adapters/Persistence.EF/RefurbDbContext.cs
using Microsoft.EntityFrameworkCore;

public sealed class RefurbDbContext : DbContext
{
    public DbSet<Device> Devices => Set<Device>();
    public RefurbDbContext(DbContextOptions<RefurbDbContext> options) : base(options) { }

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.Entity<Device>(e =>
        {
            e.HasKey(x => x.Id);
            e.OwnsOne(x => x.Imei).Property(p => p.Value).HasColumnName("IMEI");
            e.Property(x => x.Model).IsRequired();
            e.Property(x => x.StorageGb);
            e.Property(x => x.BatteryHealth);
            e.Property(x => x.CosmeticScore);
            e.Property(x => x.Grade).HasConversion<string>().IsNullable();
        });
    }
}

// EfDeviceRepository.cs
public sealed class EfDeviceRepository : IDeviceRepository
{
    private readonly RefurbDbContext _db;
    public EfDeviceRepository(RefurbDbContext db) => _db = db;

    public async Task AddAsync(Device d, CancellationToken ct = default)
    { _db.Devices.Add(d); await _db.SaveChangesAsync(ct); }

    public Task<Device?> GetAsync(Guid id, CancellationToken ct = default)
    { return _db.Devices.FirstOrDefaultAsync(x => x.Id == id, ct); }

    public async Task UpdateAsync(Device d, CancellationToken ct = default)
    { _db.Devices.Update(d); await _db.SaveChangesAsync(ct); }
}
```

---

## Kafka Adapter (Producer & Consumer)

```csharp
// Adapters/Messaging.Kafka/KafkaEventBus.cs
using Confluent.Kafka;
using System.Text.Json;

public sealed class KafkaEventBus : IEventBus, IAsyncDisposable
{
    private readonly IProducer<string, string> _producer;
    public KafkaEventBus(string bootstrap) {
        var config = new ProducerConfig { BootstrapServers = bootstrap };
        _producer = new ProducerBuilder<string, string>(config).Build();
    }
    public async Task PublishAsync<T>(string topic, T @event, CancellationToken ct = default)
    {
        var payload = JsonSerializer.Serialize(@event);
        await _producer.ProduceAsync(topic, new Message<string, string>{ Key = typeof(T).Name, Value = payload }, ct);
    }
    public ValueTask DisposeAsync() { _producer.Flush(); _producer.Dispose(); return ValueTask.CompletedTask; }
}

// Adapters/Messaging.Kafka/KafkaConsumer.cs (used by projector)
public sealed class KafkaConsumer<T>
{
    private readonly IConsumer<string, string> _consumer;
    public KafkaConsumer(string bootstrap, string groupId, string topic) {
        var cfg = new ConsumerConfig{ BootstrapServers = bootstrap, GroupId = groupId, AutoOffsetReset = AutoOffsetReset.Earliest };
        _consumer = new ConsumerBuilder<string, string>(cfg).Build();
        _consumer.Subscribe(topic);
    }
    public void Run(Func<T, Task> handle, CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            var cr = _consumer.Consume(ct);
            var evt = JsonSerializer.Deserialize<T>(cr.Message.Value)!;
            handle(evt).GetAwaiter().GetResult();
        }
    }
}
```

---

## Elasticsearch Adapter (Indexer & Query)

```csharp
// Adapters/Search.Elastic/ElasticInventoryIndexer.cs
using Elastic.Clients.Elasticsearch;

public sealed class ElasticInventoryIndexer : IInventoryIndexer
{
    private readonly ElasticsearchClient _client;
    private const string IndexName = "inventory";
    public ElasticInventoryIndexer(string endpoint) {
        var settings = new ElasticsearchClientSettings(new Uri(endpoint));
        _client = new ElasticsearchClient(settings);
    }
    public async Task IndexAsync(object view, CancellationToken ct = default)
    { await _client.IndexAsync(view, i => i.Index(IndexName), ct); }
}

// A tiny view projected from DeviceGraded
public sealed record InventoryItemView(Guid Id, string Model, int StorageGb, string Grade, int BatteryHealth);
```

---

## DeviceIntake.Api (Minimal API)

```csharp
// Program.cs (simplified)
var builder = WebApplication.CreateBuilder(args);
var cfg = builder.Configuration;

builder.Services.AddDbContext<RefurbDbContext>(o => o.UseNpgsql(cfg.GetConnectionString("pg")));
builder.Services.AddScoped<IDeviceRepository, EfDeviceRepository>();
builder.Services.AddSingleton<IGradePolicy, SimpleGradePolicy>();
builder.Services.AddSingleton<IEventBus>(_ => new KafkaEventBus(cfg["kafka:bootstrap"])) ;
builder.Services.AddScoped<DeviceIntakeService>();

var app = builder.Build();

app.MapPost("/devices", async (DeviceDto dto, DeviceIntakeService svc) =>
{
    var id = await svc.RegisterDeviceAsync(new IMEI(dto.Imei), dto.Model, dto.StorageGb, dto.BatteryHealth, dto.CosmeticScore);
    return Results.Created($"/devices/{id}", new { id });
});

app.MapPost("/devices/{id:guid}/grade", async (Guid id, DeviceIntakeService svc) =>
{
    var grade = await svc.GradeDeviceAsync(id);
    return Results.Ok(new { id, grade });
});

app.Run();

public sealed record DeviceDto(string Imei, string Model, int StorageGb, int BatteryHealth, int CosmeticScore);
```

---

## InventoryProjector (Worker)

```csharp
// Program.cs (simplified)
var cfg = new ConfigurationBuilder().AddJsonFile("appsettings.json", optional:true).AddEnvironmentVariables().Build();
var bootstrap = cfg["kafka:bootstrap"]!;
var elastic = cfg["elastic:url"]!;

var indexer = new ElasticInventoryIndexer(elastic);
var consumer = new KafkaConsumer<DeviceGraded>(bootstrap, groupId: "inventory-projector", topic: "device.graded");

var cts = new CancellationTokenSource();
Console.CancelKeyPress += (_, e) => { e.Cancel = true; cts.Cancel(); };

consumer.Run(async evt => {
    var view = new InventoryItemView(evt.DeviceId, evt.Model, evt.StorageGb, evt.Grade, evt.BatteryHealth);
    await indexer.IndexAsync(view);
    Console.WriteLine($"Indexed {evt.DeviceId} as {evt.Grade}");
}, cts.Token);
```

---

## Infra — Docker Compose (fast local start)

```yaml
# infra/docker-compose.yml (simplified)
version: "3.9"
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_USER: postgres
      POSTGRES_DB: refurb
    ports: ["5432:5432"]
  redpanda:
    image: redpandadata/redpanda:latest
    command: ["redpanda","start","--overprovisioned","--smp","1","--memory","1G","--reserve-memory","0M","--node-id","0","--check=false"]
    ports: ["9092:9092"]
  elastic:
    image: elasticsearch:8.13.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports: ["9200:9200"]
```

**App settings (example):**

```json
// DeviceIntake.Api/appsettings.json
{
  "ConnectionStrings": { "pg": "Host=localhost;Port=5432;Username=postgres;Password=postgres;Database=refurb" },
  "kafka": { "bootstrap": "localhost:9092" }
}

// InventoryProjector/appsettings.json
{
  "kafka": { "bootstrap": "localhost:9092" },
  "elastic": { "url": "http://localhost:9200" }
}
```

---

## CLI Quickstart

```bash
# 1) Create solution & projects (names per layout above)
dotnet new sln -n RefurbFlow
# (create classlibs and web apps, then)
dotnet sln add src/Core src/Adapters/Persistence.EF src/Adapters/Messaging.Kafka src/Adapters/Search.Elastic src/DeviceIntake.Api src/InventoryProjector

# 2) Run infra
cd infra && docker compose up -d && cd -

# 3) Apply EF migrations (once you add them)
# dotnet ef migrations add init -p src/Adapters/Persistence.EF -s src/DeviceIntake.Api
# dotnet ef database update -p src/Adapters/Persistence.EF -s src/DeviceIntake.Api

# 4) Run services
dotnet run --project src/DeviceIntake.Api
# new terminal
dotnet run --project src/InventoryProjector
```

**Smoke test:**

```bash
# Register a device
curl -sX POST http://localhost:5000/devices -H 'Content-Type: application/json' \
  -d '{"imei":"356938035643809","model":"iPhone 12","storageGb":128,"batteryHealth":91,"cosmeticScore":8}'
# => { "id": "..." }

# Grade it
curl -sX POST http://localhost:5000/devices/{id}/grade

# Query Elastic directly (or via Inventory.Api if you add it)
curl -s http://localhost:9200/inventory/_search?q=model:iPhone%2012
```

---

## Optional Kubernetes (local, minikube)

- Build images: `docker build -t refurbflow/device-intake:dev src/DeviceIntake.Api` etc.
    
- Point Docker to minikube: `eval $(minikube docker-env)` then build.
    
- Apply **very** simple manifests (edit connection strings to point to host or in-cluster services).
    

```yaml
# infra/k8s/device-intake-api.yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: device-intake-api }
spec:
  replicas: 1
  selector: { matchLabels: { app: device-intake-api } }
  template:
    metadata: { labels: { app: device-intake-api } }
    spec:
      containers:
      - name: api
        image: refurbflow/device-intake:dev
        ports: [{ containerPort: 8080 }]
        env:
        - name: ConnectionStrings__pg
          value: Host=postgres.default.svc.cluster.local;Username=postgres;Password=postgres;Database=refurb
        - name: kafka__bootstrap
          value: redpanda.default.svc.cluster.local:9092
---
apiVersion: v1
kind: Service
metadata: { name: device-intake-api }
spec:
  type: ClusterIP
  selector: { app: device-intake-api }
  ports: [{ port: 80, targetPort: 8080 }]
```

_(Create a similar manifest for `inventory-projector`.)_ For brevity, you can still run Postgres/Redpanda/Elastic via docker-compose on your host and port-forward into the cluster for the demo.

---

## Testing (xUnit — keep it tiny)

```csharp
public class GradePolicyTests
{
    [Fact]
    public void HighBatteryAndCosmetic_IsA()
    {
        var d = new Device(new IMEI("356938035643809"), "iPhone 12", 128, 95, 9);
        var policy = new SimpleGradePolicy();
        Assert.Equal(Grade.A, policy.Calculate(d));
    }
}
```

---

## Demo Script (5 minutes)

1. `POST /devices` (show DB row added via psql)
    
2. `POST /devices/{id}/grade` → show log "Produced DeviceGraded"
    
3. Show projector console consuming → "Indexed … as A"
    
4. Show Elastic query results for the inventory
    
5. Call out hexagonal boundaries (ports/interfaces) and adapters swaps (e.g., in-memory repo → EF Core) and **event-driven projection**.
    

**Talking points:**

- Why hexagonal? Keeps domain independent; adapters are swappable. Ports make testing easier.
    
- Async eventing → eventually consistent read model, scalable search via Elasticsearch.
    
- Clean code choices: small, testable use cases; pure domain (no EF/HTTP in core).
    
- Next steps: Outbox pattern, retries & DLQ for projector, auth, pricing engine, reservations.
    

---

## Day‑by‑Day Checklist

**Day 1**

-  Core domain + ports + simple grade policy
    
-  DeviceIntakeService + minimal API endpoints
    
-  EF Core repo + migration + Postgres running
    
-  Kafka producer wired; manual JSON check with console consumer
    

**Day 2**

-  Inventory projector (Kafka consumer) + Elastic indexer
    
-  Optionally Inventory.Api GET /inventory
    
-  Dockerfiles + docker-compose for infra
    
-  One xUnit test + a README + demo script
    
-  (Optional) k8s manifests
    

---

## Interview Read‑Out (how to frame it)

- _“I built a small vertical slice mirroring your domain: intake → grade → searchable inventory.”_
    
- _“Core is hexagonal: domain + ports; adapters for EF Core, Kafka, Elastic. I can swap adapters without touching the core.”_
    
- _“I used events (`DeviceGraded`) to project to a read model for Elasticsearch, showing event‑driven thinking and CQRS‑lite.”_
    
- _“I containerized services and can run them locally; I also prepared minimal k8s manifests.”_
    
- _“With more time I’d add an outbox, retries/DLQ, auth, and richer grading rules.”_