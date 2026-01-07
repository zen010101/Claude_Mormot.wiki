# Chapter 8: JSON Serialization

## Overview

mORMot 2 provides flexible JSON serialization with multiple output formats, performance optimizations, and support for complex types. This chapter covers all serialization methods and options.

### Key Concepts

- **Simple Serialization**: `.Json` property for compact output
- **Formatted Serialization**: `.ToJson()` method with format options
- **IDocDicts Handling**: Convert to IDocList for serialization
- **Format Options**: Compact, human-readable, unquoted keys, etc.
- **Record Serialization**: RTTI registration for custom types
- **Performance**: Choose format based on use case

## IDocList Serialization

### Json Property - Compact Output

The `.Json` property returns **compact JSON** (no extra whitespace).

```pascal
property Json: RawUtf8;
```

**Example:**
```pascal
var
  list: IDocList;
  json: RawUtf8;
begin
  list := DocList([1, 2, 3, 'four', true, 3.14]);

  // Compact JSON
  json := list.Json;
  WriteLn(json);
  // [1,2,3,"four",true,3.14]
end;
```

**Characteristics:**
- ✅ Fastest serialization
- ✅ Smallest output size
- ✅ Best for network transmission
- ✅ Best for storage
- ❌ Not human-readable

### ToJson Method - Formatted Output

The `.ToJson()` method provides **formatted JSON** with customizable options.

```pascal
function ToJson(format: TTextWriterJsonFormat = jsonCompact): RawUtf8;
```

**Format Options:**

| Format | Description | Use Case |
|--------|-------------|----------|
| `jsonCompact` | No whitespace (same as `.Json`) | Network, storage |
| `jsonHumanReadable` | Indented, line breaks | Debugging, display |
| `jsonUnquotedPropName` | Unquoted property names | MongoDB, non-strict JSON |
| `jsonUnquotedPropNameCompact` | Unquoted names, single line | Log files (grep-friendly) |
| `jsonHumanReadableWriteOnlyObject` | Indented objects only | Mixed formatting |

**Example - Human Readable:**
```pascal
var
  list: IDocList;
  json: RawUtf8;
begin
  list := DocList([
    DocDict(['id', 1, 'name', 'Alice']).AsVariant,
    DocDict(['id', 2, 'name', 'Bob']).AsVariant
  ]);

  // Human-readable format
  json := list.ToJson(jsonHumanReadable);
  WriteLn(json);
end;
```

**Output:**
```json
[
  {
    "id": 1,
    "name": "Alice"
  },
  {
    "id": 2,
    "name": "Bob"
  }
]
```

**Example - Unquoted Keys:**
```pascal
var
  list: IDocList;
begin
  list := DocList([DocDict(['name', 'test', 'value', 123]).AsVariant]);

  WriteLn(list.ToJson(jsonUnquotedPropName));
  // [{name:"test",value:123}]
end;
```

### Nested Structures

Both `.Json` and `.ToJson()` handle nested structures correctly. Use `.AsVariant` when nesting IDocDict/IDocList:

```pascal
var
  list: IDocList;
  user: IDocDict;
begin
  // Nested structures with .AsVariant (required)
  user := DocDict([
    'id', 1,
    'name', 'Alice',
    'tags', DocList(['admin', 'active']).AsVariant,
    'settings', DocDict([
      'theme', 'dark',
      'notifications', true
    ]).AsVariant
  ]);

  list := DocList([user.AsVariant]);

  WriteLn(list.ToJson(jsonHumanReadable));
end;
```

**Output:**
```json
[
  {
    "id": 1,
    "name": "Alice",
    "tags": [
      "admin",
      "active"
    ],
    "settings": {
      "theme": "dark",
      "notifications": true
    }
  }
]
```

## IDocDict Serialization

### Json Property

Same as IDocList - returns compact JSON:

```pascal
var
  dict: IDocDict;
  json: RawUtf8;
begin
  dict := DocDict([
    'name', 'Product A',
    'price', 99.99,
    'inStock', true
  ]);

  json := dict.Json;
  WriteLn(json);
  // {"name":"Product A","price":99.99,"inStock":true}
end;
```

### ToJson Method

Same formatting options as IDocList:

```pascal
var
  dict: IDocDict;
begin
  dict := DocDict([
    'server', DocDict([
      'host', 'localhost',
      'port', 8080
    ]).AsVariant,
    'database', DocDict([
      'name', 'mydb',
      'poolSize', 20
    ]).AsVariant
  ]);

  WriteLn(dict.ToJson(jsonHumanReadable));
end;
```

**Output:**
```json
{
  "server": {
    "host": "localhost",
    "port": 8080
  },
  "database": {
    "name": "mydb",
    "poolSize": 20
  }
}
```

## IDocDicts Serialization

### Problem: No Direct Json Property

`IDocDicts` is a **dynamic array type** (`array of IDocDict`) and doesn't have a `.Json` property:

```pascal
var
  dicts: IDocDicts;
  json: RawUtf8;
begin
  dicts := DocDictDynArray('[{"id":1},{"id":2}]');

  // ❌ ERROR: IDocDicts has no Json property
  // json := dicts.Json;  // Won't compile!
end;
```

### Solution: Convert to IDocList

Use `DocListFrom()` to convert to IDocList, then serialize:

```pascal
var
  dicts: IDocDicts;
  list: IDocList;
  json: RawUtf8;
begin
  dicts := DocDictDynArray('[{"id":1},{"id":2},{"id":3}]');

  // Convert to IDocList
  list := DocListFrom(dicts);

  // Now can serialize
  json := list.Json;
  WriteLn(json);  // [{"id":1},{"id":2},{"id":3}]

  // Or with formatting
  WriteLn(list.ToJson(jsonHumanReadable));
end;
```

### Pattern - Serialize IDocDicts

Standard pattern for IDocDicts serialization:

```pascal
function SerializeDicts(const dicts: IDocDicts): RawUtf8;
begin
  result := DocListFrom(dicts).Json;
end;

// Or with formatting
function SerializeDictsFormatted(const dicts: IDocDicts): RawUtf8;
begin
  result := DocListFrom(dicts).ToJson(jsonHumanReadable);
end;
```

## Format Options Reference

### TTextWriterJsonFormat Options

Complete list of available format options:

```pascal
type
  TTextWriterJsonFormat = (
    jsonCompact,                          // No whitespace
    jsonHumanReadable,                    // Indented with line breaks
    jsonUnquotedPropName,                 // Unquoted property names
    jsonHumanReadableWriteOnlyObject,     // Indent objects only
    jsonEscapeUnicode,                    // Escape unicode characters
    jsonNoEscapeUnicode,                  // Keep unicode as-is
    jsonExtendedSyntax                    // Extended JSON syntax
  );
```

### Format Comparison

**Example Data:**
```pascal
var
  dict: IDocDict;
begin
  dict := DocDict([
    'name', 'Test',
    'value', 123,
    'nested', DocDict(['key', 'value']).AsVariant
  ]);
```

**1. jsonCompact (Default):**
```json
{"name":"Test","value":123,"nested":{"key":"value"}}
```

**2. jsonHumanReadable:**
```json
{
  "name": "Test",
  "value": 123,
  "nested": {
    "key": "value"
  }
}
```

**3. jsonUnquotedPropName:**
```json
{name:"Test",value:123,nested:{key:"value"}}
```

### Format Selection Guide

| Use Case | Format | Why |
|----------|--------|-----|
| **API Response** | `jsonCompact` | Minimize bandwidth |
| **File Storage** | `jsonCompact` | Minimize disk space |
| **Log Files** | `jsonUnquotedPropNameCompact` | One line per entry, grep-friendly |
| **Config Files** | `jsonHumanReadable` | Human editing |
| **MongoDB** | `jsonUnquotedPropName` | MongoDB compatibility |
| **Debug Output** | `jsonHumanReadable` | Readability |
| **Network Protocol** | `jsonCompact` | Performance |

## Record Type JSON Serialization

### The Problem

When serializing custom Pascal records, mORMot needs **RTTI (Runtime Type Information)** to know the record structure. Without RTTI registration, records serialize as **Base64-encoded binary data**.

**Example (No RTTI):**
```pascal
type
  TDevice = record
    id: RawUtf8;
    name: RawUtf8;
  end;

var
  device: TDevice;
  json: RawUtf8;
begin
  device.id := 'dev-001';
  device.name := 'Sensor A';

  // Without RTTI registration - binary output!
  RecordSaveJson(device, TypeInfo(TDevice), json);
  WriteLn(json);
  // "\u001E\u0000\u0000\u0000dev-001\u0000\u0000\u0000..." (Base64)
end;
```

### Critical Requirement: packed record

**All records for JSON serialization MUST be declared as `packed record`:**

```pascal
// ✅ CORRECT - use packed record
type
  TDevice = packed record
    id: RawUtf8;
    name: RawUtf8;
  end;

// ❌ WRONG - regular record may have alignment padding
type
  TDevice = record  // DO NOT USE!
    id: RawUtf8;
    name: RawUtf8;
  end;
```

**Why `packed`?**
- Regular records may have **alignment padding** between fields
- Padding causes incorrect JSON field mapping
- `packed` ensures fields are stored contiguously
- mORMot's RTTI system expects packed layout

### RTTI Registration

> **Note**: Delphi 2010+ has **enhanced RTTI** that enables basic JSON serialization without explicit registration. For FPC, enhanced RTTI is only available in Trunk versions with `FPC_EXTRECORDRTTI` defined.
>
> **CRITICAL - Platform Requirements:**
>
> | Platform | Registration Method |
> |----------|---------------------|
> | Delphi 2010+ | `Rtti.RegisterType()` works |
> | FPC Trunk (with `FPC_EXTRECORDRTTI`) | `Rtti.RegisterType()` works (requires `{$rtti explicit}`) |
> | **FPC Stable** | `Rtti.RegisterType()` is **NOT enough** - use `Rtti.RegisterFromText()` |
> | **Delphi pre-2010** | `Rtti.RegisterType()` is **NOT enough** - use `Rtti.RegisterFromText()` |

#### Simple Registration (Delphi 2010+ / FPC Trunk)

For modern compilers with enhanced RTTI:

```pascal
uses
  mormot.core.rtti,
  mormot.core.json;

type
  TDevice = packed record
    id: RawUtf8;
    name: RawUtf8;
    active: boolean;
  end;

initialization
  Rtti.RegisterType(TypeInfo(TDevice));
```

#### FPC Stable / Older Delphi (REQUIRED)

> **CRITICAL**: `Rtti.RegisterType()` is **NOT enough** for FPC stable or older Delphi!
> You **MUST** use `Rtti.RegisterFromText()` with a manual field description text.

```pascal
{$IFNDEF FPC_EXTRECORDRTTI}
const
  // Manual field description: 'fieldname fieldtype fieldname fieldtype ...'
  __TDevice = 'id RawUTF8 name RawUTF8 active boolean';
{$ENDIF}

initialization
  {$IFDEF FPC_EXTRECORDRTTI}
  Rtti.RegisterType(TypeInfo(TDevice));
  {$ELSE}
  Rtti.RegisterFromText(TypeInfo(TDevice), __TDevice);
  {$ENDIF}
```

#### Nested Records in Text Description

For nested records, use `{fieldname type}` syntax in the text description:

```pascal
type
  TGitHubRepo = packed record
    name: RawUtf8;
    id: cardinal;
    description: RawUtf8;
    fork: boolean;
    owner: record          // Nested record
      login: RawUtf8;
      id: cardinal;
    end;
  end;

{$IFNDEF FPC_EXTRECORDRTTI}
const
  // Nested record uses {fieldname type} syntax
  __TGitHubRepo = 'name RawUTF8 id cardinal description RawUTF8 ' +
    'fork boolean owner{login RawUTF8 id cardinal}';
{$ENDIF}

initialization
  {$IFNDEF FPC_EXTRECORDRTTI}
  Rtti.RegisterFromText(TypeInfo(TGitHubRepo), __TGitHubRepo)
    .Flags := [rcfReadIgnoreUnknownFields];  // Optional: ignore unknown fields
  {$ENDIF}
```

#### Complete Cross-Platform Pattern

```pascal
unit MyRecordUnit;

interface

{$I mormot.defines.inc}

uses
  mormot.core.base,
  mormot.core.rtti;

{$ifdef FPC_EXTRECORDRTTI}
  {$rtti explicit fields([vcPublic])}  // MANDATORY for FPC trunk extended RTTI
{$endif FPC_EXTRECORDRTTI}

type
  TDevice = packed record
    id: RawUtf8;
    name: RawUtf8;
    active: boolean;
  end;

implementation

{$IFNDEF FPC_EXTRECORDRTTI}
const
  __TDevice = 'id RawUTF8 name RawUTF8 active boolean';
{$ENDIF}

initialization
  {$IFDEF FPC_EXTRECORDRTTI}
  Rtti.RegisterType(TypeInfo(TDevice));
  {$ELSE}
  Rtti.RegisterFromText(TypeInfo(TDevice), __TDevice);
  {$ENDIF}

end.
```

### Complete Example

```pascal
uses
  mormot.core.rtti,
  mormot.core.json,
  mormot.core.base;

type
  TDevice = packed record
    id: RawUtf8;
    name: RawUtf8;
    active: boolean;
  end;

var
  device: TDevice;
  json: RawUtf8;
begin
  // Create record
  device.id := 'dev-001';
  device.name := 'Sensor A';
  device.active := true;

  // Serialize to JSON (RTTI registered)
  RecordSaveJson(device, TypeInfo(TDevice), json);
  WriteLn(json);
  // {"id":"dev-001","name":"Sensor A","active":true}

  // Deserialize from JSON
  RecordLoadJson(device, json, TypeInfo(TDevice));
  WriteLn('Loaded: ', device.name);  // "Sensor A"
end;

initialization
  // CRITICAL: Register at startup
  Rtti.RegisterType(TypeInfo(TDevice));
```

### Record Arrays

For arrays of records, use `DynArraySaveJson`:

```pascal
type
  TDeviceArray = array of TDevice;

var
  devices: TDeviceArray;
  json: RawUtf8;
begin
  SetLength(devices, 2);
  devices[0].id := 'dev-001';
  devices[0].name := 'Sensor A';
  devices[1].id := 'dev-002';
  devices[1].name := 'Sensor B';

  // Serialize array
  DynArraySaveJson(devices, TypeInfo(TDeviceArray), json);
  WriteLn(json);
  // [{"id":"dev-001","name":"Sensor A"},{"id":"dev-002","name":"Sensor B"}]
end;

initialization
  Rtti.RegisterType(TypeInfo(TDevice));
```

### Integration with IDocList/IDocDict

Convert records to interfaces for full API access:

```pascal
var
  device: TDevice;
  dict: IDocDict;
  list: IDocList;
  json: RawUtf8;
begin
  device.id := 'dev-001';
  device.name := 'Sensor A';

  // Convert record to JSON string
  RecordSaveJson(device, TypeInfo(TDevice), json);

  // Parse into IDocDict
  dict := DocDict(json);

  // Now can use IDocDict operations
  dict.U['location'] := 'Room 101';
  dict.B['active'] := true;

  WriteLn(dict.ToJson(jsonHumanReadable));
end;
```

## Serialization Performance

### Performance Comparison

| Method | Speed | Size | Use Case |
|--------|-------|------|----------|
| `.Json` | Fastest | Smallest | Production APIs |
| `.ToJson(jsonCompact)` | Fast | Smallest | Same as `.Json` |
| `.ToJson(jsonHumanReadable)` | Slower | Larger | Debug, logs |
| `.ToJson(jsonUnquotedPropName)` | Fast | Small | MongoDB |

### Benchmark Example

**Test Data:** 10,000 records with 5 fields each

```pascal
var
  list: IDocList;
  json: RawUtf8;
  start: TDateTime;
  i: integer;
begin
  // Create large dataset
  list := DocList;
  for i := 1 to 10000 do
    list.AppendDoc(DocDict([
      'id', i,
      'name', 'User' + IntToStr(i),
      'active', true
    ]));

  // Test 1: Compact serialization
  start := Now;
  json := list.Json;
  WriteLn('Compact: ', MilliSecondsBetween(Now, start), 'ms');
  WriteLn('Size: ', Length(json), ' bytes');

  // Test 2: Human-readable serialization
  start := Now;
  json := list.ToJson(jsonHumanReadable);
  WriteLn('Formatted: ', MilliSecondsBetween(Now, start), 'ms');
  WriteLn('Size: ', Length(json), ' bytes');
end;
```

**Typical Results:**
```
Compact: 45ms
Size: 380000 bytes

Formatted: 120ms
Size: 520000 bytes
```

**Analysis:**
- Human-readable format is **2-3x slower**
- Output size increases by **30-40%**
- Use compact format for production

### Optimization Tips

**1. Use `.Json` for Production:**
```pascal
// ✅ GOOD: Fast and compact
response := list.Json;

// ❌ BAD: Unnecessary overhead
response := list.ToJson(jsonHumanReadable);
```

**2. Serialize Once, Use Multiple Times:**
```pascal
// ✅ GOOD: Cache serialized result
json := list.Json;
SendToClient1(json);
SendToClient2(json);

// ❌ BAD: Serialize multiple times
SendToClient1(list.Json);
SendToClient2(list.Json);
```

**3. Stream Large Results:**
```pascal
// For very large datasets, consider streaming
procedure StreamLargeList(list: IDocList; stream: TStream);
var
  dict: IDocDict;
  first: boolean;
begin
  stream.WriteBuffer('[', 1);
  first := true;

  for dict in list.Objects do
  begin
    if not first then
      stream.WriteBuffer(',', 1)
    else
      first := false;

    WriteStringToStream(stream, dict.Json);
  end;

  stream.WriteBuffer(']', 1);
end;
```

## Practical Examples

### Example 1: REST API Response

```pascal
function BuildApiResponse(success: boolean;
  const data: IDocList; const error: RawUtf8 = ''): RawUtf8;
var
  response: IDocDict;
begin
  response := DocDict;
  response.B['success'] := success;

  if success then
    response.Value['data'] := data.AsVariant
  else
    response.U['error'] := error;

  response.F['timestamp'] := NowUtc;

  // Compact output for API
  result := response.Json;
end;

// Usage
var
  users: IDocList;
  apiResponse: RawUtf8;
begin
  users := DocListFromResults(orm.RetrieveListJson(TUser, '', []));
  apiResponse := BuildApiResponse(true, users);

  // Send to client
  SendHttpResponse(apiResponse);
end;
```

> **SOA Service Note:** The example above uses `IDocDict` for building responses,
> which is suitable for general applications. However, for **interface-based SOA services**
> (methods in `IInvokable` implementations), prefer returning `RawJson` with `JsonEncode()`
> for better performance. See [Chapter 3: Creating Instances - SOA Service Considerations](JSON-03-Creating-Instances#soa-service-considerations)
> for details.

### Example 2: Configuration File

```pascal
procedure SaveConfig(const config: IDocDict; const filename: string);
var
  json: RawUtf8;
begin
  // Human-readable for config files
  json := config.ToJson(jsonHumanReadable);
  FileFromString(json, filename);
end;

function LoadConfig(const filename: string): IDocDict;
var
  json: RawUtf8;
begin
  json := StringFromFile(filename);
  result := DocDict(json);
end;

// Usage
var
  config: IDocDict;
begin
  config := DocDict([
    'server', DocDict([
      'host', 'localhost',
      'port', 8080
    ]).AsVariant,
    'database', DocDict([
      'name', 'myapp',
      'poolSize', 20
    ]).AsVariant
  ]);

  SaveConfig(config, 'config.json');

  // Later...
  config := LoadConfig('config.json');
  config.PathDelim := '.';
  WriteLn('Host: ', config.U['server.host']);
end;
```

### Example 3: Logging with Structured Data

```pascal
procedure LogEvent(const eventType: RawUtf8;
  const data: IDocDict);
var
  logEntry: IDocDict;
  json: RawUtf8;
begin
  logEntry := DocDict([
    'timestamp', DateTimeToIso8601(NowUtc, true),
    'type', eventType,
    'data', data.AsVariant
  ]);

  // Single-line compact format for log files (grep-friendly)
  json := logEntry.ToJson(jsonUnquotedPropNameCompact);

  // Append to log file
  FileFromString(json + #13#10, 'events.log', true);
end;

// Usage
var
  userData: IDocDict;
begin
  userData := DocDict([
    'userId', 123,
    'action', 'login',
    'ip', '192.168.1.100'
  ]);

  LogEvent('user_action', userData);
end;
```

### Example 4: Data Export

```pascal
procedure ExportToJson(const data: IDocList; const filename: string;
  format: TTextWriterJsonFormat = jsonCompact);
var
  json: RawUtf8;
begin
  json := data.ToJson(format);
  FileFromString(json, filename);

  WriteLn(Format('Exported %d records to %s', [data.Len, filename]));
end;

// Usage - Export user report
var
  users: IDocList;
begin
  users := DocListFromResults(
    orm.RetrieveListJson(TUser, 'active=?', [true])
  );

  // Compact for data transfer
  ExportToJson(users, 'users.json', jsonCompact);

  // Human-readable for review
  ExportToJson(users, 'users-readable.json', jsonHumanReadable);
end;
```

### Example 5: Record Batch Processing

```pascal
type
  TProduct = packed record
    id: Int64;
    name: RawUtf8;
    price: currency;
    inStock: boolean;
  end;

procedure ProcessProductBatch(const products: array of TProduct);
var
  list: IDocList;
  dict: IDocDict;
  json: RawUtf8;
  i: integer;
begin
  list := DocList;

  // Convert records to IDocDict
  for i := 0 to High(products) do
  begin
    RecordSaveJson(products[i], TypeInfo(TProduct), json);
    dict := DocDict(json);

    // Enrich with additional data
    dict.F['discount'] := CalculateDiscount(products[i].price);
    dict.U['category'] := LookupCategory(products[i].id);

    list.AppendDoc(dict);
  end;

  // Export enhanced data
  FileFromString(list.ToJson(jsonHumanReadable), 'products-enhanced.json');
end;

initialization
  Rtti.RegisterType(TypeInfo(TProduct));
```

## Best Practices

### 1. Choose Appropriate Format

```pascal
// ✅ GOOD: Use compact for APIs
apiResponse := data.Json;

// ✅ GOOD: Use formatted for config/logs
configFile := config.ToJson(jsonHumanReadable);

// ❌ BAD: Using formatted in production API
apiResponse := data.ToJson(jsonHumanReadable);  // Slow + large
```

### 2. Convert IDocDicts for Serialization

```pascal
// ✅ GOOD: Convert to IDocList
json := DocListFrom(dicts).Json;

// ❌ BAD: Can't serialize IDocDicts directly
// json := dicts.Json;  // Won't compile!
```

### 3. Register Record RTTI

```pascal
// ✅ GOOD: Register in initialization section
initialization
  Rtti.RegisterType(TypeInfo(TMyRecord));

// ❌ BAD: Forgetting registration
// Result: Base64 binary output instead of JSON
```

### 4. Use packed record

```pascal
// ✅ GOOD: Packed record
type
  TData = packed record
    field1: integer;
    field2: RawUtf8;
  end;

// ❌ BAD: Regular record
type
  TData = record  // May have padding!
    field1: integer;
    field2: RawUtf8;
  end;
```

### 5. Cache Serialized Results

```pascal
// ✅ GOOD: Serialize once
json := list.Json;
SendToMultipleClients(json);

// ❌ BAD: Serialize repeatedly
SendToClient1(list.Json);
SendToClient2(list.Json);
SendToClient3(list.Json);
```

## Navigation

- **Previous**: [Chapter 7: ORM Integration](JSON-07-ORM-Integration)
- **Next**: [Chapter 9: Error Handling](JSON-09-Error-Handling)
- **Contents**: [Table of Contents](JSON-Processing-Guide)

---

**Document Information**
- **Chapter**: 8 of 14
- **Last Updated**: 2025-12-24
- **Applies to**: mORMot 2.3+ (version 2.3.13284)
- **Related Units**: `mormot.core.variants`, `mormot.core.rtti`, `mormot.core.json`
- **Performance**: Compact format 2-3x faster than formatted
