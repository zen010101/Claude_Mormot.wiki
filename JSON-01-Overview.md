# Chapter 1: Overview

## What are IDocList and IDocDict?

`IDocList` and `IDocDict` are high-level interfaces in mORMot 2 that provide a Python-like API for working with JSON data. They are defined in the `mormot.core.variants` unit and offer an intuitive, type-safe way to parse, create, and manipulate JSON structures.

### Core Concepts

- **IDocList**: Represents JSON arrays (`[1, 2, 3]`)
  - Provides list operations: append, insert, filter, sort
  - Supports Python-style slicing and iteration
  - Type-safe element access with typed accessors

- **IDocDict**: Represents JSON objects (`{"key": "value"}`)
  - Provides dictionary operations: get, set, update, merge
  - Supports path-based nested access
  - Type-safe value access with typed accessors

- **IDocDicts**: Dynamic array type (`array of IDocDict`)
  - Used for collections of JSON objects
  - Common in ORM query results and REST API responses
  - Enables batch processing of structured data

### Interface Hierarchy

```
ISerializable (JSON serialization)
    ↓
IDocAny (base interface)
    ├─ IDocList (JSON arrays)
    └─ IDocDict (JSON objects)

IDocDicts = array of IDocDict (object collections)
```

## Design Philosophy: Python-like API

The IDocList/IDocDict interfaces are designed to feel familiar to Python developers while maintaining Pascal's type safety and performance.

### Python-Inspired Features

| Python Pattern | mORMot 2 Equivalent | Example |
|----------------|---------------------|---------|
| List indexing  | `list[0]`, `list[-1]` | Access first/last elements |
| List slicing   | `list.Range(1, 3)` | Python's `list[1:3]` |
| Dict access    | `dict['key']` | Direct bracket notation |
| List append    | `list.Append(value)` | Python's `list.append()` |
| Dict get       | `dict.Get('key', default)` | Python's `dict.get()` |
| List filter    | `list.Filter('price<', 100)` | Functional filtering |
| List iteration | `for v in list do` | Python's `for v in list:` |

### Type Safety Advantages

Unlike Python's dynamic typing, mORMot 2 provides **typed accessors** for safer, faster access:

```pascal
// Typed access (recommended)
id := list.I[0];      // As Int64
name := list.U[0];    // As RawUtf8
price := list.F[0];   // As Double
active := list.B[0];  // As Boolean

// Variant access (flexible but slower)
v := list[0];         // Returns variant
```

### Method Chaining

Like modern APIs, IDocList/IDocDict support fluent operations:

```pascal
result := list
  .Filter('active=', true)
  .Reduce(['id', 'name'])
  .Copy;
```

## Relationship with TDocVariant

mORMot 2 provides two approaches for JSON handling:

### High-Level: IDocList/IDocDict (Recommended)

**Advantages:**
- ✅ Clean, intuitive API
- ✅ Interface-based with automatic memory management
- ✅ Type-safe accessors
- ✅ Rich method set (Filter, Sort, Reduce, etc.)
- ✅ Better IDE code completion

**Use when:**
- Building new code
- Need filtering, sorting, or transformation
- Want cleaner, more maintainable code
- Working with ORM results

**Example:**
```pascal
var
  list: IDocList;
  dict: IDocDict;
begin
  list := DocList('[{"id":1,"name":"Alice"},{"id":2,"name":"Bob"}]');
  for dict in list.Objects do
    WriteLn(dict.U['name']);
end;
```

### Low-Level: TDocVariant

**Advantages:**
- ✅ Variant-based, works with existing code
- ✅ Late binding (v.user.name syntax)
- ✅ Faster parsing with `_JsonFast`
- ✅ Direct access to TDocVariantData structure

**Use when:**
- Integrating with legacy code using variants
- Need late binding features
- Performance-critical parsing scenarios
- Working at framework level

**Example:**
```pascal
var
  v: variant;
begin
  v := _JsonFast('[{"id":1,"name":"Alice"}]');
  WriteLn(v._(0).name);  // Late binding
end;
```

### Conversion Between Approaches

You can freely convert between the two:

```pascal
// IDocList → variant
v := list.AsVariant;

// variant → IDocList (weak reference)
list := DocListFrom(v);

// variant → IDocList (deep copy)
list := DocListCopy(v);
```

### Quick Comparison Table

| Feature | IDocList/IDocDict | TDocVariant |
|---------|-------------------|-------------|
| API Style | Explicit methods | Late binding |
| Memory Management | Interface (automatic) | Variant (automatic) |
| Type Safety | Typed accessors | Variant-based |
| Code Completion | Excellent | Limited |
| Performance | Very fast | Fast (parsing faster with _JsonFast) |
| Learning Curve | Easy (Python-like) | Moderate |
| ORM Integration | Optimized (DocListFromResults) | Standard |
| Recommended For | New code, ORM work | Legacy integration |

## Use Cases

### 1. Parsing JSON from APIs

```pascal
var
  list: IDocList;
  dict: IDocDict;
  response: RawUtf8;
begin
  // Fetch JSON from API
  response := HttpGet('https://api.example.com/users');

  // Parse as array
  list := DocList(response);

  // Process each user
  for dict in list.Objects do
  begin
    WriteLn(Format('User: %s (ID: %d)', [
      dict.U['name'],
      dict.I['id']
    ]));
  end;
end;
```

### 2. Processing ORM Query Results

```pascal
uses
  mormot.core.variants,
  mormot.orm.core;

var
  users: IDocList;
  user: IDocDict;
  orm: TRestOrm;
begin
  // Optimized ORM result parsing
  users := DocListFromResults(
    orm.RetrieveListJson(TUser, 'active=?', [true])
  );

  // Filter and sort
  users := users.Filter('age>', 18);
  users.SortByKeyValue('name');

  // Export
  FileFromString(users.Json, 'active_users.json');
end;
```

### 3. Building JSON Responses

```pascal
var
  response: IDocDict;
  items: IDocList;
begin
  items := DocList;
  items.Append(DocDict(['id', 1, 'name', 'Product A', 'price', 99.99]));
  items.Append(DocDict(['id', 2, 'name', 'Product B', 'price', 149.99]));

  response := DocDict([
    'success', true,
    'count', items.Len,
    'data', items.AsVariant
  ]);

  WriteLn(response.ToJson(jsonHumanReadable));
end;
```

**Output:**
```json
{
  "success": true,
  "count": 2,
  "data": [
    {"id":1,"name":"Product A","price":99.99},
    {"id":2,"name":"Product B","price":149.99}
  ]
}
```

### 4. Data Transformation and Filtering

```pascal
var
  products: IDocList;
  onSale: IDocList;
  summary: IDocList;
begin
  // Load product data
  products := DocList(productJson);

  // Filter discounted products
  onSale := products.Filter('discount>', 0);

  // Extract only needed fields
  summary := onSale.Reduce(['id', 'name', 'price', 'discount']);

  // Sort by discount descending
  summary.SortByKeyValue('discount', true);

  WriteLn('Top deals:', summary.Json);
end;
```

### 5. Working with Nested Structures

```pascal
var
  config: IDocDict;
  database: IDocDict;
begin
  config := DocDict;

  // Create nested structure using path delimiter
  config.PathDelim := '.';
  config.U['app.name'] := 'MyApp';
  config.I['app.version'] := 2;
  config.U['database.host'] := 'localhost';
  config.I['database.port'] := 5432;
  config.U['database.name'] := 'mydb';

  // Access nested values
  database := config.D['database'];
  WriteLn('Connecting to: ', database.U['host'], ':', database.I['port']);
end;
```

**Result:**
```json
{
  "app": {
    "name": "MyApp",
    "version": 2
  },
  "database": {
    "host": "localhost",
    "port": 5432,
    "name": "mydb"
  }
}
```

### 6. Batch Data Processing with IDocDicts

```pascal
var
  records: IDocDicts;
  record: IDocDict;
  processed: IDocList;
begin
  // Parse array of objects from ORM
  records := DocDictDynArray(ormResults, mDefault, true);

  // Process each record
  processed := DocList;
  for record in records do
  begin
    if record.B['needsUpdate'] then
    begin
      record := record.Copy;  // Independent copy
      record.U['status'] := 'processed';
      record.F['processedAt'] := NowUtc;
      processed.AppendDoc(record);
    end;
  end;

  WriteLn('Processed: ', processed.Len, ' records');
end;
```

## Quick Start Example

Here's a complete example demonstrating the most common operations:

```pascal
program JsonQuickStart;

{$I mormot.defines.inc}

uses
  SysUtils,
  mormot.core.base,
  mormot.core.variants,
  mormot.core.json;

var
  list: IDocList;
  dict: IDocDict;
  filtered: IDocList;

const
  SampleJson = '[' +
    '{"id":1,"name":"Alice","age":25,"active":true},' +
    '{"id":2,"name":"Bob","age":30,"active":false},' +
    '{"id":3,"name":"Carol","age":22,"active":true}' +
  ']';

begin
  // 1. Parse JSON array
  list := DocList(SampleJson);
  WriteLn('Total users: ', list.Len);
  WriteLn;

  // 2. Filter active users
  filtered := list.Filter('active=', true);
  WriteLn('Active users: ', filtered.Len);
  WriteLn;

  // 3. Sort by age
  filtered.SortByKeyValue('age');

  // 4. Iterate and display
  WriteLn('Active users (sorted by age):');
  for dict in filtered.Objects do
  begin
    WriteLn(Format('  - %s, age %d', [
      dict.U['name'],
      dict.I['age']
    ]));
  end;
  WriteLn;

  // 5. Extract specific fields
  filtered := filtered.Reduce(['name', 'age']);

  // 6. Export to JSON
  WriteLn('Exported JSON:');
  WriteLn(filtered.ToJson(jsonHumanReadable));

  ReadLn;
end.
```

**Output:**
```
Total users: 3

Active users: 2

Active users (sorted by age):
  - Carol, age 22
  - Alice, age 25

Exported JSON:
[
  {"name":"Carol","age":22},
  {"name":"Alice","age":25}
]
```

## When to Use What

### Use IDocList when:
- Working with JSON arrays
- Need filtering, sorting, or transformation
- Processing collections of data
- Want Python-like list operations

### Use IDocDict when:
- Working with JSON objects
- Need key-value access
- Building configuration or response objects
- Want dictionary-style operations

### Use IDocDicts when:
- Processing ORM query results (multiple records)
- Handling arrays of objects from REST APIs
- Need to store collection for later processing
- Want array-based iteration and access

### Use DocListFromResults when:
- Processing ORM query results
- Want optimized performance (2-3x faster)
- Need filtering/sorting on results
- Plan to export to JSON

### Use DocDictDynArray when:
- Need array-based access patterns
- Integrating with existing array code
- Want to store the collection
- Need frequent random access by index

## Navigation

- **Next**: [Chapter 2: Type System](JSON-02-Type-System) →
- **Contents**: [Table of Contents](JSON-Processing-Guide)

---

**Document Information**
- **Chapter**: 1 of 15
- **Last Updated**: 2025-12-24
- **Applies to**: mORMot 2.3+ (version 2.3.13284)
- **Related Units**: `mormot.core.variants`
