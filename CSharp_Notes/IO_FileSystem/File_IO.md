---
tags:
  - csharp/io
aliases:
  - File IO
  - File I/O
  - StreamWriter
  - JSON Serialisation
created: 2026-01-27
modified: 2026-04-30 17:38:09
---

# File I/O

[[IO_MOC|← I/O & File System]]

---

## Simple Text File

```cs
const string filename = "testfile.txt";

if (File.Exists(filename))
{
    File.Delete(filename);
}
else
{
    using StreamWriter sw = File.CreateText(filename);
    sw.WriteLine("This is a text file");
}

Console.WriteLine(File.Exists(filename));
```

---

## File Info & Metadata

```cs
Console.WriteLine(File.GetCreationTime(filename));
Console.WriteLine(File.GetLastWriteTime(filename));
Console.WriteLine(File.GetLastAccessTime(filename));

File.SetAttributes(filename, FileAttributes.ReadOnly);

// FileInfo gives richer metadata
FileInfo fi = new FileInfo(filename);
Console.WriteLine($"Size: {fi.Length}");
Console.WriteLine($"Dir:  {fi.Directory}");
Console.WriteLine($"RO:   {fi.IsReadOnly}");

// Modify timestamps
File.SetCreationTime(filename, new DateTime(2020, 7, 1));
```

---

## TextWriter / StreamWriter Hierarchy

```
TextWriter (abstract)
├── StreamWriter   ✅ valid argument to WriteText(TextWriter)
├── StringWriter   ✅
└── Console.Out    ✅

Stream         ❌ not a TextWriter
BinaryWriter   ❌ different writer type
```

---

## Async JSON Serialisation

### Write

```cs
var options = new JsonSerializerOptions { WriteIndented = true };

// File.Create overwrites existing — always use 'await using' or 'using'
await using FileStream createStream = File.Create(_filePath);
await JsonSerializer.SerializeAsync(createStream, dataToSave, options);
```

### Read

```cs
if (!File.Exists(_filePath))
{
    Console.WriteLine("No save file. Starting fresh.");
    return;
}

await using FileStream openStream = File.OpenRead(_filePath);
var loaded = await JsonSerializer.DeserializeAsync<AppData>(openStream);

if (loaded != null)
    _taskManager.LoadState(loaded.Tasks, loaded.NextId);
```

---

## Directory Operations

```cs
const string dirname = "TestDir";

// Create or delete
if (!Directory.Exists(dirname))
    Directory.CreateDirectory(dirname);
else
    Directory.Delete(dirname);

// Current directory
string curPath = Directory.GetCurrentDirectory();

// DirectoryInfo
DirectoryInfo di = new DirectoryInfo(curPath);
Console.WriteLine($"Name: {di.Name}, Parent: {di.Parent}, Created: {di.CreationTime}");

// Enumerate contents
var dirs     = Directory.EnumerateDirectories(curPath);
var files    = Directory.EnumerateFiles(curPath);
var all      = Directory.EnumerateFileSystemEntries(curPath);

foreach (string entry in all)
    Console.WriteLine(entry);
```

---

## FileSystemInfo Inheritance

```
FileSystemInfo (abstract base)
├── FileInfo      ✅
└── DirectoryInfo ✅

DriveInfo  ❌ (separate type, not derived from FileSystemInfo)
File       ❌ (static helper class)
Directory  ❌ (static helper class)
```

---

## Observer Pattern — File Watcher Example

Combines events + file writing in a single pipeline:

```cs
class ListReader
{
    public delegate void NewListItem(string item);
    public event NewListItem ListUpdated;

    public void ReadList()
    {
        while (true)
        {
            var item = Console.ReadLine();
            ListUpdated?.Invoke(item);
        }
    }
}

class FileWriter
{
    public string FileName = DateTime.Now.ToFileTime().ToString();

    public void WriteToFile(string line)
        => File.AppendAllText(FileName, line + Environment.NewLine);
}

// Wiring
var reader = new ListReader();
var writer = new FileWriter();

reader.ListUpdated += line  => Console.WriteLine(line); // echo
reader.ListUpdated += writer.WriteToFile;               // persist

reader.ReadList();
```

---

## Lapsed Listener Problem (File I/O Context)

When observers subscribe to long-lived subjects (e.g., a file watcher), always unsubscribe in `Dispose`:

```cs
public class MyObserver : IDisposable
{
    private readonly TrackedEntity _subject;

    public MyObserver(TrackedEntity subject)
    {
        _subject = subject;
        _subject.PropertyChanged += OnChanged; // subscribe
    }

    public void OnChanged(object sender, PropertyChangedEventArgs e) { ... }

    public void Dispose()
        => _subject.PropertyChanged -= OnChanged; // unsubscribe
}
```

---

## Related Notes

- [[../Design_Patterns/Observer_Pattern|Observer Pattern — Events]]
- [[../Concurrency/Async_Await|Async & Await — async streams]]
- [[../Error_Handling/Exception_Handling|Exception Handling — FileNotFoundException]]
