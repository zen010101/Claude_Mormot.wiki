# Chapter 2: Type System

## Interface Hierarchy

The mORMot 2 JSON type system is built on a clean interface hierarchy that provides both flexibility and type safety.

### Complete Hierarchy

```
ISerializable (mormot.core.json)
    ↓
IDocAny (mormot.core.variants)
    ├─ IDocList
    └─ IDocDict

IDocDicts = array of IDocDict
```

### ISerializable Interface

Defined in `mormot.core.json.pas`, this is the root interface providing JSON serialization capabilities.

```pascal
ISerializable = interface
  /// Serialize to JSON with specified format
  function ToJson(format: TTextWriterJsonFormat = jsonCompact): RawUtf8;

  /// Serialize to string with specified format
  function ToString(format: TTextWriterJsonFormat = jsonCompact): string;

  /// Get/Set JSON representation
  property Json: RawUtf8 read GetJson write SetJson;
end;
```

**Key Features:**
- `Json` property for quick JSON access
- `ToJson()` method with format options
- `ToString()` for string conversion
- Inherited by all JSON types

### IDocAny Interface

The base interface for JSON data structures, providing type detection and conversion.

```pascal
IDocAny = interface(ISerializable)
  /// Get the variant kind (dvArray or dvObject)
  function Kind: TDocVariantKind;

  /// Get element count
  function Len: integer;

  /// Convert to IDocList (returns self if array, nil if object)
  function AsList: IDocList;

  /// Convert to IDocDict (returns self if object, nil if array)
  function AsDict: IDocDict;

  /// Get as variant
  function AsVariant: variant;

  /// Create deep copy
  function Copy: IDocAny;

  /// Compare with another instance
  function Compare(const Another: IDocAny): integer;
end;
```

**TDocVariantKind Values:**
```pascal
type
  TDocVariantKind = (
    dvUndefined,  // Not a valid document
    dvObject,     // JSON object: {"key":"value"}
    dvArray       // JSON array: [1,2,3]
  );
```

**Usage Pattern:**
```pascal
var
  any: IDocAny;
  list: IDocList;
  dict: IDocDict;
begin
  any := DocAny(jsonString);  // Auto-detect type

  case any.Kind of
    dvArray:
    begin
      list := any.AsList;
      WriteLn('Array with ', list.Len, ' elements');
    end;
    dvObject:
    begin
      dict := any.AsDict;
      WriteLn('Object with ', dict.Len, ' keys');
    end;
  end;
end;
```

### IDocList Interface

Represents JSON arrays with list-like operations.

```pascal
IDocList = interface(IDocAny)
  // Element Access
  property Value[index: integer]: variant;
  property I[index: integer]: Int64;
  property U[index: integer]: RawUtf8;
  property F[index: integer]: double;
  property B[index: integer]: boolean;
  property C[index: integer]: currency;
  property L[index: integer]: IDocList;  // alias: A[]
  property D[index: integer]: IDocDict;  // alias: O[]

  // Modification
  function Append(const value: variant): integer;
  procedure AppendDoc(const value: IDocAny);
  procedure Insert(position: integer; const value: variant);
  procedure Extend(const value: IDocList);
  procedure Del(position: integer);
  procedure Remove(const value: variant);
  function Pop: variant;
  procedure Clear;

  // Search & Filter
  function Exists(const value: variant): boolean;
  function Index(const value: variant): integer;
  function Count(const value: variant): integer;
  function Filter(const expression: RawUtf8): IDocList;
  function Reduce(const keys: array of RawUtf8): IDocList;

  // Iteration
  function Range(start: integer = 0; stop: integer = 0): IDocListEnumerator;
  function Objects(const expression: RawUtf8 = ''): IDocObjectEnumerator;
  function ObjectsDicts: IDocDicts;

  // Sorting
  procedure Sort(reverse: boolean = false);
  procedure SortByKeyValue(const key: RawUtf8; reverse: boolean = false);

  // ... (see Chapter 4 for complete reference)
end;
```

### IDocDict Interface

Represents JSON objects with dictionary-like operations.

```pascal
IDocDict = interface(IDocAny)
  // Value Access
  property Value[const key: RawUtf8]: variant; default;
  property U[const key: RawUtf8]: RawUtf8;
  property I[const key: RawUtf8]: Int64;
  property F[const key: RawUtf8]: double;
  property B[const key: RawUtf8]: boolean;
  property C[const key: RawUtf8]: currency;
  property L[const key: RawUtf8]: IDocList;  // alias: A[]
  property D[const key: RawUtf8]: IDocDict;  // alias: O[]

  // Modification
  procedure Del(const key: RawUtf8);
  procedure Update(const doc: IDocDict);
  procedure Merge(const doc: IDocDict);
  function SetDefault(const key: RawUtf8; const default: variant): variant;

  // Path-based Access
  property PathDelim: AnsiChar;  // Use with typed accessors: dict.U['path.to.key']

  // Iteration
  function Keys: IDocKeyEnumerator;
  function Values: IDocValueEnumerator;

  // ... (see Chapter 5 for complete reference)
end;
```

## Array Types

### IDocDicts Type

A dynamic array of IDocDict interface instances, commonly used for collections of JSON objects.

```pascal
type
  /// Dynamic array of IDocDict interface instances
  IDocDicts = array of IDocDict;
```

**Common Sources:**
- ORM query results (multiple database records)
- REST API responses returning arrays of entities
- Batch data processing scenarios
- JSON arrays where each element is an object

**Example:**
```pascal
var
  dicts: IDocDicts;
  dict: IDocDict;
begin
  // From JSON array of objects
  dicts := DocDictDynArray('[{"id":1},{"id":2}]');

  // From IDocList
  dicts := list.ObjectsDicts;

  // Iterate
  for dict in dicts do
    ProcessRecord(dict);

  // Convert back to IDocList
  list := DocListFrom(dicts);
end;
```

### Type Conversion Matrix

| From           | To IDocList           | To IDocDict           | To IDocDicts          | To variant           |
|----------------|----------------------|----------------------|----------------------|----------------------|
| **JSON string** | `DocList(json)`      | `DocDict(json)`      | `DocDictDynArray(json)` | `_Json(json)`        |
| **IDocList**   | (self)               | `.D[i]`              | `.ObjectsDicts`      | `.AsVariant`         |
| **IDocDict**   | -                    | (self)               | -                    | `.AsVariant`         |
| **IDocDicts**  | `DocListFrom(dicts)` | `dicts[i]`           | (self)               | Convert to IDocList first |
| **variant**    | `DocListFrom(v)`     | `DocDictFrom(v)`     | -                    | (self)               |

**Notes:**
- Empty cells (-) indicate no direct conversion
- Conversions may create weak references or deep copies depending on the function
- See Chapter 3 for detailed factory function documentation

## TDocVariantModel Options

The `TDocVariantModel` type controls how JSON is parsed and stored.

### Model Constants

```pascal
const
  /// Strict parsing, currency-only numbers
  mDefault = TDocVariantModel(
    JSON_FAST);

  /// Fast parsing, reference-counted strings
  mFast = TDocVariantModel(
    JSON_FAST + [dvoReturnNullForUnknownProperty]);

  /// Fast parsing with double support (recommended)
  mFastFloat = TDocVariantModel(
    JSON_FAST_FLOAT);

  /// Extended with case-insensitive name lookup
  mFastExtended = TDocVariantModel(
    JSON_FAST_EXTENDED);
```

### Option Flags

```pascal
type
  TDocVariantOption = (
    dvoIsArray,                     // Document is an array
    dvoIsObject,                    // Document is an object
    dvoNameCaseSensitive,           // Names are case-sensitive
    dvoCheckForDuplicatedNames,     // Check for duplicate keys
    dvoReturnNullForUnknownProperty,// Return null for missing keys
    dvoValueCopiedByReference,      // Copy values by reference
    dvoInternNames,                 // Intern field names
    dvoInternValues                 // Intern string values
  );
  TDocVariantOptions = set of TDocVariantOption;
```

### Model Comparison

| Model           | Number Type | Speed      | Memory     | Use Case |
|-----------------|-------------|------------|------------|----------|
| `mDefault`      | Currency    | Standard   | Standard   | Financial data |
| `mFast`         | Currency    | Fast       | Lower      | General purpose |
| `mFastFloat`    | Double      | Fast       | Lower      | **Recommended** |
| `mFastExtended` | Double      | Fast       | Lower      | Case-insensitive keys |

### Choosing a Model

**Use `mFastFloat` (default) when:**
- ✅ General JSON processing
- ✅ Working with floating-point numbers
- ✅ Parsing API responses
- ✅ Most common scenarios

**Use `mDefault` when:**
- Financial calculations requiring exact decimal precision
- Legacy code compatibility
- Strict parsing requirements

**Use `mFast` when:**
- Maximum performance needed
- No floating-point numbers in data
- Memory optimization critical

**Use `mFastExtended` when:**
- Case-insensitive key lookup required
- Integrating with case-insensitive systems
- User input processing

### Usage Examples

```pascal
var
  list: IDocList;
  dict: IDocDict;
begin
  // Using default model (mFastFloat)
  list := DocList(jsonString);

  // Explicit model selection
  list := DocList(jsonString, mDefault);
  dict := DocDict(jsonString, mFastExtended);

  // With DocDictDynArray
  dicts := DocDictDynArray(jsonString, mFastFloat, false);

  // ORM results (always use mDefault or mFastFloat)
  list := DocListFromResults(ormJson, mDefault);
end;
```

## Type Relationship Diagrams

### Creation Flow

```
JSON String
    ↓
┌───────────────────────────────────┐
│  Factory Functions                │
├───────────────────────────────────┤
│  DocAny(json)      → IDocAny      │
│  DocList(json)     → IDocList     │
│  DocDict(json)     → IDocDict     │
│  DocDictDynArray() → IDocDicts    │
└───────────────────────────────────┘
    ↓
Interface Instances
```

### Inheritance Hierarchy

```
┌──────────────────┐
│  ISerializable   │  ← JSON serialization
└────────┬─────────┘
         │
    ┌────▼────┐
    │ IDocAny │  ← Type detection, conversion
    └────┬────┘
         │
    ┌────┴────────┐
    │             │
┌───▼────┐   ┌───▼────┐
│IDocList│   │IDocDict│
└───┬────┘   └────────┘
    │
    │ .ObjectsDicts
    ▼
IDocDicts (array of IDocDict)
```

### Data Flow Pattern

```
┌─────────────┐
│ REST API    │
│ Response    │
└──────┬──────┘
       │ JSON string
       ▼
┌──────────────┐
│ DocList()    │
│ DocDict()    │
└──────┬───────┘
       │ IDocList/IDocDict
       ▼
┌──────────────┐
│ Filter()     │
│ Sort()       │
│ Reduce()     │
└──────┬───────┘
       │ IDocList
       ▼
┌──────────────┐
│ .Json        │
│ .ToJson()    │
└──────┬───────┘
       │ JSON string
       ▼
┌──────────────┐
│ Client       │
│ Response     │
└──────────────┘
```

### ORM Integration Flow

```
┌──────────────────┐
│ TRestOrm         │
│ .RetrieveListJson│
└────────┬─────────┘
         │ JSON (ORM format)
         ▼
┌────────────────────────┐
│ DocListFromResults()   │
│ (optimized parser)     │
└────────┬───────────────┘
         │ IDocList
         ▼
┌────────────────────────┐
│ Business Logic         │
│ - Filter, Sort         │
│ - Transform, Export    │
└────────┬───────────────┘
         │ IDocList
         ▼
┌────────────────────────┐
│ .Json or .ToJson()     │
└────────┬───────────────┘
         │ JSON string
         ▼
┌────────────────────────┐
│ Client / File Export   │
└────────────────────────┘
```

## Memory Management

All interfaces use **automatic reference counting**:

```pascal
procedure Example;
var
  list: IDocList;
  dict: IDocDict;
begin
  // Interfaces created
  list := DocList('[1,2,3]');
  dict := DocDict('{"key":"value"}');

  // Use them
  WriteLn(list.Len);
  WriteLn(dict.U['key']);

  // Automatically freed when going out of scope
end;  // ← list and dict freed here
```

**No manual cleanup required!**

### Weak References vs Deep Copies

Some factory functions create **weak references** (share data):

```pascal
var
  v: variant;
  list: IDocList;
begin
  v := _JsonFast('[1,2,3]');

  // Weak reference - shares data with v
  list := DocListFrom(v);

  // Modifying list affects v
  list.Append(4);
  WriteLn(v._JSON);  // [1,2,3,4]
end;
```

Others create **deep copies** (independent data):

```pascal
var
  v: variant;
  list: IDocList;
begin
  v := _JsonFast('[1,2,3]');

  // Deep copy - independent data
  list := DocListCopy(v);

  // Modifying list does NOT affect v
  list.Append(4);
  WriteLn(v._JSON);      // [1,2,3]
  WriteLn(list.Json);    // [1,2,3,4]
end;
```

**See Chapter 11 for complete memory management guide.**

## Type Safety Features

### Compile-Time Type Checking

```pascal
var
  list: IDocList;
  dict: IDocDict;
  id: Int64;
  name: RawUtf8;
begin
  // Type-safe access - compiler enforces types
  id := list.I[0];      // Int64
  name := dict.U['name']; // RawUtf8

  // Compilation error if wrong type
  // id := list.U[0];   // ✗ ERROR: Incompatible types
end;
```

### Runtime Type Validation

```pascal
var
  any: IDocAny;
begin
  any := DocAny(userInput);

  // Runtime check before use
  if any <> nil then
  begin
    case any.Kind of
      dvArray:  ProcessArray(any.AsList);
      dvObject: ProcessObject(any.AsDict);
    end;
  end
  else
    WriteLn('Invalid JSON');
end;
```

### Default Values for Missing Keys

```pascal
var
  dict: IDocDict;
  port: integer;
  host: RawUtf8;
begin
  dict := DocDict('{"host":"localhost"}');

  // Safe access with defaults
  host := dict.Get('host', 'default-host');  // 'localhost'
  port := dict.GetDef('port', 8080);         // 8080 (not in JSON)
end;
```

## Performance Characteristics

| Operation | IDocList | IDocDict (unsorted) | IDocDict (sorted) |
|-----------|----------|---------------------|-------------------|
| Element access by index | O(1) | - | - |
| Key lookup | - | O(n) | O(log n) |
| Append/Add | O(1) amortized | O(1) | O(log n) |
| Insert | O(n) | O(1) | O(log n) |
| Delete | O(n) | O(n) | O(log n) |
| Iteration | O(n) | O(n) | O(n) |
| Filter | O(n) | - | - |
| Sort | O(n log n) | - | O(n log n) |

**Optimization Tips:**
- Call `dict.Sort` once before multiple lookups to enable O(log n) access
- Use typed accessors (`.I[]`, `.U[]`) instead of variant `[]`
- Prefer `DocListFrom()` over `DocListCopy()` when possible

## Navigation

- **Previous**: [Chapter 1: Overview](JSON-01-Overview)
- **Next**: [Chapter 3: Creating Instances](JSON-03-Creating-Instances)
- **Contents**: [Table of Contents](JSON-Processing-Guide)

---

**Document Information**
- **Chapter**: 2 of 14
- **Last Updated**: 2025-12-24
- **Applies to**: mORMot 2.3+ (version 2.3.13284)
- **Related Units**: `mormot.core.variants`, `mormot.core.json`
