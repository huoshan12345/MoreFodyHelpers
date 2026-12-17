# MoreFodyHelpers

[![Build](https://github.com/huoshan12345/MoreFodyHelpers/actions/workflows/build.yml/badge.svg)](https://github.com/huoshan12345/MoreFodyHelpers/actions/workflows/build.yml)
[![NuGet package](https://img.shields.io/nuget/v/MoreFodyHelpers.svg?logo=NuGet)](https://www.nuget.org/packages/MoreFodyHelpers)
[![.net](https://img.shields.io/badge/.net%20standard-2.0-ff69b4.svg?)](https://www.microsoft.com/net/download)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/huoshan12345/MoreFodyHelpers/blob/main/LICENSE)  
![Icon](https://raw.githubusercontent.com/huoshan12345/MoreFodyHelpers/main/icon.png)

---
 - [Installation](#installation)
 - [Configuration](#configuration)
 - [Usage](#usage)
 - [Examples](#examples)
---

## Installation

Add `MoreFodyHelpers` to your Fody weaver project as a source-only development dependency. No extra targets or edits in the NuGet packaging project are required.

```xml
<PackageReference Include="MoreFodyHelpers" Version="..." />
```

## Configuration

### Type visibility (`internal` / `public`)

By default, all `MoreFodyHelpers` types are compiled as `internal` when consumed as a source-only package. Set `MoreFodyHelpersPublic` to `true` (or define `MORE_FODY_HELPERS_PUBLIC`) to expose them as `public`:

```xml
<PropertyGroup>
  <MoreFodyHelpersPublic>true</MoreFodyHelpersPublic>
</PropertyGroup>
```

### Package mode (`Source-Only` / `DLL`)

`MoreFodyHelpers` packs as a source-only package by default (`MoreFodyHelpersSourceOnly=true`, defining `MORE_FODY_HELPERS_SOURCE_ONLY`). To build and pack a standard assembly package instead:

```powershell
dotnet pack -c Release -p:MoreFodyHelpersSourceOnly=false
```

## Usage

## Examples
