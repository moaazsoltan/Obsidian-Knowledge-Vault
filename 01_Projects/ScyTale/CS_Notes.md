---
tags:
aliases:
created: 2026-01-14 02:08:41
modified: 2026-01-14 02:08:41
visit-later: true
parent:
uid:
---
## Initialisation
```cs
# 1. Create a folder for the solution
mkdir Scytale
cd Scytale

# 2. Create the empty Solution file
dotnet new sln

# 3. Create the "Core" library (The Brains)
dotnet new classlib -n Scytale.Core

# 4. Create the "Console" app (The Interface)
dotnet new console -n Scytale.App

# 5. Add both projects to the solution
dotnet sln add Scytale.Core/Scytale.Core.csproj
dotnet sln add Scytale.App/Scytale.App.csproj

# 6. The most important part: Link App to Core
cd Scytale.App
dotnet add reference ../Scytale.Core/Scytale.Core.csproj
```
