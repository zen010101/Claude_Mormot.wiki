# Chapter 3: Creating Instances

## Overview

mORMot 2 provides multiple factory functions for creating JSON interface instances. Understanding when to use each function is crucial for writing efficient and correct code.

### Factory Function Categories

| Category | Functions | Purpose |
|----------|-----------|---------|
| **Auto-Detect** | `DocAny()` | Automatically detect array vs object |
| **IDocList Creation** | `DocList()`, `DocListFrom()`, `DocListCopy()`, `DocListFromResults()` | Create list instances |
| **IDocDict Creation** | `DocDict()`, `DocDictFrom()`, `DocDictCopy()`, `DocDictFromKeys()` | Create dict instances |
| **IDocDicts Creation** | `DocDictDynArray()`, `list.ObjectsDicts` | Create dict arrays |
| **Conversion** | `DocListFrom(dicts)` | Convert between types |

## Creating IDocList Instances

### DocList() - Standard Creation

The primary function for creating IDocList instances.

```pascal
function DocList(const json: RawUtf8 = '';
  model: TDocVariantModel = mFastFloat): IDocList;

function DocList(const values: array of const;
  model: TDocVariantModel = mFastFloat): IDocList;
```

**Signatures:**

1. **From JSON string:**
```pascal
var
  list: IDocList;
begin
  // Parse JSON array
  list := DocList('[1, 2, 3, "four"]');

  // Empty list
  list := DocList;  // or DocList('')

  // With specific model
  list := DocList('[99.99]', mDefault);  // Use currency for numbers
end;
```

2. **From values array:**
```pascal
var
  list: IDocList;
begin
  // Create from values
  list := DocList([1, 2, 3, 'four', 1.0594631]);

  // Mixed types
  list := DocList([
    'text',
    42,
    true,
    3.14,
    DocDict(['key', 'value']).AsVariant  // Nested object (requires .AsVariant)
  ]);
end;
```

**Error Handling:**
- Invalid JSON returns empty list (`Len = 0`), **not** `nil`
- Type mismatch (object passed) returns empty list
- No exceptions thrown

```pascal
// Invalid JSON - returns empty list
list := DocList('not valid json');
WriteLn(list.Len);  // 0
WriteLn(list.Json); // '[]'

// Check if parsing succeeded
list := DocList(jsonString);
if list.Len = 0 then
  WriteLn('Parse failed or empty array');
```

### DocListFromResults() - ORM Optimized

**Optimized parser for mORMot ORM query results** (2-3x faster than `DocList()`).

```pascal
function DocListFromResults(const json: RawUtf8;
  model: TDocVariantModel = mFastFloat): IDocList;
```

**When to Use:**
- ✅ Parsing ORM query results from `RetrieveListJson()`
- ✅ Processing TOrmTableJson format
- ✅ Need 2-3x performance improvement
- ✅ Memory optimization (shared field names)

**Example:**
```pascal
uses
  mormot.core.variants,
  mormot.orm.core;

var
  users: IDocList;
  user: IDocDict;
  orm: TRestOrm;
begin
  // Standard ORM query
  users := DocListFromResults(
    orm.RetrieveListJson(TUser, 'active=?', [true])
  );

  // Filter and process
  users := users.Filter('age>', 18);

  for user in users.Objects do
    WriteLn(user.U['name']);
end;
```

**Performance Comparison:**
```pascal
// ❌ SLOW (standard parsing)
list := DocList(orm.RetrieveListJson(TUser, '', []));

// ✅ FAST (optimized for ORM)
list := DocListFromResults(orm.RetrieveListJson(TUser, '', []));

// Speed: DocListFromResults is 2-3x faster
// Memory: 30-50% less (field names shared)
```

**See Chapter 7 for detailed ORM integration guide.**

### DocListFrom() - Weak Reference

Creates an IDocList that **shares data** with a variant (no copy).

```pascal
function DocListFrom(const value: variant): IDocList;
function DocListFrom(const dicts: IDocDicts): IDocList;
```

**From variant:**
```pascal
var
  v: variant;
  list: IDocList;
begin
  v := _JsonFast('[1, 2, 3]');

  // Weak reference - shares data
  list := DocListFrom(v);

  // Changes affect both
  list.Append(4);
  WriteLn(v._JSON);   // [1,2,3,4]
  WriteLn(list.Json); // [1,2,3,4]
end;
```

**From IDocDicts:**
```pascal
var
  dicts: IDocDicts;
  list: IDocList;
begin
  dicts := DocDictDynArray('[{"id":1},{"id":2}]');

  // Convert array to list
  list := DocListFrom(dicts);

  WriteLn(list.Len);  // 2
  WriteLn(list.Json); // [{"id":1},{"id":2}]
end;
```

**When to Use:**
- Memory-constrained scenarios
- Short-lived objects
- Read-only access
- Integrating with variant-based code

**Warning:**
```pascal
var
  v: variant;
  list: IDocList;
begin
  v := _JsonFast('[1]');
  list := DocListFrom(v);  // Weak reference

  // ⚠️ Modifying list affects v!
  list.Append(2);
  WriteLn(v._JSON);  // [1,2] - unexpected!
end;
```

### DocListCopy() - Deep Copy

Creates an IDocList with **independent data** (deep copy).

```pascal
function DocListCopy(const value: variant): IDocList;
```

**Example:**
```pascal
var
  v: variant;
  list: IDocList;
begin
  v := _JsonFast('[1, 2, 3]');

  // Deep copy - independent data
  list := DocListCopy(v);

  // Changes do NOT affect v
  list.Append(4);
  WriteLn(v._JSON);   // [1,2,3]
  WriteLn(list.Json); // [1,2,3,4]
end;
```

**When to Use:**
- Need to modify data without affecting source
- Long-lived objects
- Storing data for later use
- Safety over performance

**Performance Note:**
- Slower than `DocListFrom()` due to deep copy
- Uses more memory
- Trade-off for data independence

## Creating IDocDict Instances

### DocDict() - Standard Creation

The primary function for creating IDocDict instances.

```pascal
function DocDict(const json: RawUtf8 = '';
  model: TDocVariantModel = mFastFloat): IDocDict;

function DocDict(const keyValuePairs: array of const;
  model: TDocVariantModel = mFastFloat): IDocDict;
```

**Signatures:**

1. **From JSON string:**
```pascal
var
  dict: IDocDict;
begin
  // Parse JSON object
  dict := DocDict('{"name":"John","age":30}');

  // Empty dict
  dict := DocDict;  // or DocDict('')

  // With specific model
  dict := DocDict('{"price":99.99}', mDefault);
end;
```

2. **From key-value pairs:**
```pascal
var
  dict: IDocDict;
begin
  // Create from pairs
  dict := DocDict(['name', 'John', 'age', 30]);

  // Mixed types
  dict := DocDict([
    'id', 1,
    'name', 'Alice',
    'active', true,
    'price', 99.99,
    'tags', DocList(['tag1', 'tag2']).AsVariant  // Nested array (requires .AsVariant)
  ]);
end;
```

3. **Nesting Nested Structures (Multiple Approaches):**

mORMot 2.4+ provides three ways to create nested structures in DocDict/DocList:

```pascal
var
  dict: IDocDict;
  innerDict: IDocDict;
  innerList: IDocList;
begin
  // ✅ Approach 1: Delimiter syntax (NEW in mORMot 2.4!)
  dict := DocDict([
    'user', '{',
      'name', 'Alice',
      'roles', '[', 'admin', 'user', ']',
    '}',
    'id', 123
  ]);
  // Result: {"user":{"name":"Alice","roles":["admin","user"]},"id":123}

  // ✅ Approach 2: Using .AsVariant (works in all versions)
  dict := DocDict([
    'name', 'John',
    'address', DocDict([
      'city', 'Paris',
      'zip', '75001'
    ]).AsVariant,
    'tags', DocList(['developer', 'pascal']).AsVariant
  ]);
  // Result: {"name":"John","address":{"city":"Paris","zip":"75001"},"tags":["developer","pascal"]}

  // ✅ Approach 3: Direct IDocDict/IDocList parameters (NEW in mORMot 2.4!)
  innerDict := DocDict(['name', 'Alice']);
  innerList := DocList(['admin', 'user']);
  dict := DocDict([
    'user', innerDict,   // No need for .AsVariant!
    'roles', innerList,  // IDocList also works directly!
    'id', 123
  ]);
  // Result: {"user":{"name":"Alice"},"roles":["admin","user"],"id":123}
end;
```

**Comparison of Approaches:**

| Approach | mORMot Version | Pros | Cons |
|----------|----------------|------|------|
| Delimiter syntax `'{' '}'` | 2.4+ | Concise, similar to JsonEncode | Only works in 2.4+ |
| `.AsVariant` | All versions | Compatible with older versions | More verbose |
| Direct interface | 2.4+ | Clean, type-safe | Only works in 2.4+ |

**Note:** JsonEncode() also supports delimiter syntax and is recommended for SOA services due to its direct string building (no intermediate object allocation).

### SOA Service Considerations

**Important:** While `DocDict` and `DocList` are excellent for general JSON manipulation,
**for SOA (Service-Oriented Architecture) interface-based services**, the recommended
pattern is to return `RawJson` and use `JsonEncode()`:

```pascal
type
  IOrderService = interface(IInvokable)
    function GetOrder(id: Int64): RawJson;
  end;

// ✅ RECOMMENDED for SOA services
function TOrderService.GetOrder(id: Int64): RawJson;
begin
  result := JsonEncode([
    'id', id,
    'status', 'completed',
    'items', '[',
      '{', 'sku', 'ABC123', 'qty', 2, '}',
      '{', 'sku', 'XYZ789', 'qty', 1, '}',
    ']'
  ]);
end;

// ❌ NOT RECOMMENDED for SOA services
function TOrderService.GetOrderAlt(id: Int64): RawJson;
var
  dict: IDocDict;
begin
  dict := DocDict(['id', id, 'status', 'completed']);
  result := dict.Json;
end;
```

**Why JsonEncode() for SOA:**
- Direct string building is faster (no intermediate object allocation)
- Native support for nested structure delimiters (`{`, `}`, `[`, `]`)
- Better suited for high-throughput service methods
- Avoids interface reference counting overhead in hot paths

**Use IDocDict/IDocList when:**
- Parsing incoming JSON
- Complex data manipulation before serialization
- Non-SOA contexts (configuration, logging, local processing)

**Error Handling:**
```pascal
// Invalid JSON - returns empty dict
dict := DocDict('invalid');
WriteLn(dict.Len);  // 0
WriteLn(dict.Json); // '{}'

// Check if parsing succeeded
dict := DocDict(jsonString);
if dict.Len = 0 then
  WriteLn('Parse failed or empty object');
```

### DocDictFromKeys() - Initialize Keys

Creates a dict with predefined keys initialized to a value (default: `null`).

```pascal
function DocDictFromKeys(const keys: array of RawUtf8;
  const value: variant = null;
  model: TDocVariantModel = mFastFloat): IDocDict;
```

**Example:**
```pascal
var
  dict: IDocDict;
begin
  // Keys initialized to null
  dict := DocDictFromKeys(['a', 'b', 'c']);
  WriteLn(dict.Json);  // {"a":null,"b":null,"c":null}

  // Keys initialized to specific value
  dict := DocDictFromKeys(['count', 'total', 'sum'], 0);
  WriteLn(dict.Json);  // {"count":0,"total":0,"sum":0}

  // Initialize counters
  dict := DocDictFromKeys(['errors', 'warnings', 'info'], 0);
  dict.I['errors'] := dict.I['errors'] + 1;
  WriteLn(dict.Json);  // {"errors":1,"warnings":0,"info":0}
end;
```

**Use Cases:**
- Initializing counters
- Creating templates
- Setting up default configurations
- Preparing data structures

### DocDictFrom() - Weak Reference

Creates an IDocDict that **shares data** with a variant.

```pascal
function DocDictFrom(const value: variant): IDocDict;
```

**Example:**
```pascal
var
  v: variant;
  dict: IDocDict;
begin
  v := _JsonFast('{"name":"John"}');

  // Weak reference
  dict := DocDictFrom(v);

  // Changes affect both
  dict.U['age'] := 30;
  WriteLn(v._JSON);    // {"name":"John","age":30}
  WriteLn(dict.Json);  // {"name":"John","age":30}
end;
```

**When to Use:** Same criteria as `DocListFrom()`

### DocDictCopy() - Deep Copy

Creates an IDocDict with **independent data**.

```pascal
function DocDictCopy(const value: variant): IDocDict;
```

**Example:**
```pascal
var
  v: variant;
  dict: IDocDict;
begin
  v := _JsonFast('{"name":"John"}');

  // Deep copy
  dict := DocDictCopy(v);

  // Changes do NOT affect v
  dict.U['age'] := 30;
  WriteLn(v._JSON);    // {"name":"John"}
  WriteLn(dict.Json);  // {"name":"John","age":30}
end;
```

## Creating IDocDicts Instances

### DocDictDynArray() - Array of Objects

Creates an array of IDocDict from a JSON array of objects.

```pascal
function DocDictDynArray(const json: RawUtf8;
  model: TDocVariantModel = mFastFloat;
  jsonfromresults: boolean = false): IDocDicts;
```

**Parameters:**
- `json`: JSON array string `[{...}, {...}]`
- `model`: TDocVariantModel (default: `mFastFloat`)
- `jsonfromresults`: Set `true` for ORM/TOrmTableJson format

**Example:**
```pascal
var
  dicts: IDocDicts;
  dict: IDocDict;
begin
  // Standard JSON array
  dicts := DocDictDynArray('[{"id":1,"name":"Alice"},{"id":2,"name":"Bob"}]');

  WriteLn('Count: ', Length(dicts));  // 2

  // Iterate
  for dict in dicts do
    WriteLn(dict.U['name']);

  // From ORM results
  dicts := DocDictDynArray(
    orm.RetrieveListJson(TUser, '', []),
    mDefault,
    true  // jsonfromresults=true for ORM format
  );
end;
```

**Error Handling:**
```pascal
// Invalid JSON - returns empty array
dicts := DocDictDynArray('invalid');
WriteLn(Length(dicts));  // 0

// Non-object elements filtered out
dicts := DocDictDynArray('[1, "text", {"id":1}]');
WriteLn(Length(dicts));  // 1 (only the object)

// Check if parsing succeeded
dicts := DocDictDynArray(jsonString);
if Length(dicts) = 0 then
  WriteLn('No objects parsed or invalid JSON');
```

**When to Use:**
- Processing ORM query results
- REST API responses (array of entities)
- Batch data processing
- Need array operations (index access, sorting)

**See Chapter 6 for complete IDocDicts guide.**

### list.ObjectsDicts - Extract Objects

Extracts all IDocDict objects from an IDocList.

```pascal
var
  list: IDocList;
  dicts: IDocDicts;
begin
  list := DocList('[{"id":1}, "text", 123, {"id":2}]');

  // Extract only objects
  dicts := list.ObjectsDicts;

  WriteLn(Length(dicts));  // 2 (non-objects filtered)
end;
```

## Weak References vs Deep Copies

### Understanding the Difference

**Weak Reference** (shares data):
```pascal
┌─────────┐
│ variant │ ────┐
└─────────┘     │
                ├──→ [Shared TDocVariantData]
┌─────────┐     │
│IDocList │ ────┘
└─────────┘
```

**Deep Copy** (independent data):
```pascal
┌─────────┐
│ variant │ ──→ [TDocVariantData #1]
└─────────┘

┌─────────┐
│IDocList │ ──→ [TDocVariantData #2] (copy)
└─────────┘
```

### Comparison Table

| Aspect | Weak Reference | Deep Copy |
|--------|---------------|-----------|
| **Creation** | `DocListFrom(v)`, `DocDictFrom(v)` | `DocListCopy(v)`, `DocDictCopy(v)` |
| **Memory** | Shared (lower) | Independent (higher) |
| **Performance** | Faster creation | Slower (copy overhead) |
| **Modification** | Affects source | Independent |
| **Use Case** | Read-only, short-lived | Modification, long-lived |
| **Safety** | Risky (shared state) | Safe (isolated) |

### Decision Guide

**Use Weak Reference when:**
- ✅ Read-only access
- ✅ Short lifespan
- ✅ Memory constrained
- ✅ Performance critical
- ✅ Integrating with variant code

**Use Deep Copy when:**
- ✅ Modifying data
- ✅ Long-lived objects
- ✅ Storing for later
- ✅ Safety over performance
- ✅ Avoiding shared state bugs

### Common Pitfall Example

```pascal
var
  original: variant;
  modified: IDocList;
begin
  original := _JsonFast('[1, 2, 3]');

  // ⚠️ WEAK REFERENCE - modifies original!
  modified := DocListFrom(original);
  modified.Append(4);

  WriteLn(original._JSON);  // [1,2,3,4] - UNEXPECTED!
end;
```

**Fix with Deep Copy:**
```pascal
var
  original: variant;
  modified: IDocList;
begin
  original := _JsonFast('[1, 2, 3]');

  // ✅ DEEP COPY - independent
  modified := DocListCopy(original);
  modified.Append(4);

  WriteLn(original._JSON);  // [1,2,3] - unchanged
  WriteLn(modified.Json);   // [1,2,3,4]
end;
```

## Complete Factory Function Reference

### IDocList Factory Functions

| Function | Signature | Purpose |
|----------|-----------|---------|
| `DocList` | `(json: RawUtf8)` | Parse JSON array |
| `DocList` | `(values: array of const)` | Create from values |
| `DocListFromResults` | `(json: RawUtf8)` | **ORM optimized parser** |
| `DocListFrom` | `(value: variant)` | Weak reference from variant |
| `DocListFrom` | `(dicts: IDocDicts)` | Convert IDocDicts to list |
| `DocListCopy` | `(value: variant)` | Deep copy from variant |

### IDocDict Factory Functions

| Function | Signature | Purpose |
|----------|-----------|---------|
| `DocDict` | `(json: RawUtf8)` | Parse JSON object |
| `DocDict` | `(pairs: array of const)` | Create from key-value pairs |
| `DocDictFromKeys` | `(keys: array of RawUtf8; value: variant)` | Initialize keys with value |
| `DocDictFrom` | `(value: variant)` | Weak reference from variant |
| `DocDictCopy` | `(value: variant)` | Deep copy from variant |

### IDocDicts Factory Functions

| Function | Signature | Purpose |
|----------|-----------|---------|
| `DocDictDynArray` | `(json: RawUtf8; model; jsonfromresults)` | Parse array of objects |
| `list.ObjectsDicts` | Property | Extract objects from IDocList |

### Auto-Detect Function

| Function | Signature | Purpose |
|----------|-----------|---------|
| `DocAny` | `(json: RawUtf8)` | Auto-detect array vs object |

## Practical Examples

### Example 1: Building a REST Response

```pascal
function BuildUserResponse(userId: Int64; orm: TRestOrm): RawUtf8;
var
  response: IDocDict;
  user: IDocDict;
  orders: IDocList;
begin
  // Get user data
  user := DocDict(orm.RetrieveJson(TUser, userId));

  if user.Len = 0 then
  begin
    result := DocDict(['success', false, 'error', 'User not found']).Json;
    Exit;
  end;

  // Get user's orders
  orders := DocListFromResults(
    orm.RetrieveListJson(TOrder, 'userId=?', [userId])
  );

  // Build response
  response := DocDict([
    'success', true,
    'user', user.AsVariant,
    'orders', orders.AsVariant,
    'orderCount', orders.Len
  ]);

  result := response.ToJson(jsonHumanReadable);
end;
```

### Example 2: Batch Processing with IDocDicts

```pascal
procedure ProcessPendingOrders(orm: TRestOrm);
var
  orders: IDocDicts;
  order, updated: IDocDict;
  results: IDocList;
  total: currency;
begin
  // Get pending orders as array
  orders := DocDictDynArray(
    orm.RetrieveListJson(TOrder, 'status=?', ['pending']),
    mDefault,
    true  // ORM format
  );

  WriteLn('Processing ', Length(orders), ' orders...');

  results := DocList;
  total := 0;

  // Process each order
  for order in orders do
  begin
    // Calculate total
    total := total + order.C['amount'];

    // Create updated order (independent copy)
    updated := order.Copy;
    updated.U['status'] := 'processed';
    updated.F['processedAt'] := NowUtc;

    results.AppendDoc(updated);
  end;

  WriteLn('Total amount: ', CurrToStr(total));
  WriteLn('Processed: ', results.Len, ' orders');

  // Save results
  FileFromString(results.Json, 'processed_orders.json');
end;
```

### Example 3: Configuration Template

```pascal
function CreateDefaultConfig: IDocDict;
var
  config: IDocDict;
  database: IDocDict;
  logging: IDocDict;
begin
  // Create main config
  config := DocDict;

  // Database settings
  database := DocDict([
    'host', 'localhost',
    'port', 5432,
    'name', 'myapp',
    'poolSize', 20
  ]);

  // Logging settings with initialized counters
  logging := DocDictFromKeys(['errors', 'warnings', 'info'], 0);
  logging.U['level'] := 'info';
  logging.U['file'] := 'app.log';

  // Assemble config
  config.U['appName'] := 'MyApp';
  config.I['version'] := 1;
  config.Value['database'] := database.AsVariant;
  config.Value['logging'] := logging.AsVariant;

  result := config;
end;
```

### Example 4: Data Transformation Pipeline

```pascal
function GetActiveUserReport(orm: TRestOrm): RawUtf8;
var
  users: IDocList;
  activeUsers: IDocList;
  summary: IDocList;
begin
  // Step 1: Get all users (optimized)
  users := DocListFromResults(
    orm.RetrieveListJson(TUser, '', [])
  );

  // Step 2: Filter active users
  activeUsers := users.Filter('active=', true);

  // Step 3: Extract needed fields
  summary := activeUsers.Reduce(['id', 'name', 'email', 'loginCount']);

  // Step 4: Sort by activity
  summary.SortByKeyValue('loginCount', true);  // Descending

  // Step 5: Export
  result := summary.ToJson(jsonHumanReadable);
end;
```

## Best Practices

### 1. Choose the Right Factory Function

```pascal
// ✅ GOOD: Use DocListFromResults for ORM
users := DocListFromResults(orm.RetrieveListJson(TUser, '', []));

// ❌ BAD: Using DocList for ORM (2-3x slower)
users := DocList(orm.RetrieveListJson(TUser, '', []));
```

### 2. Prefer Deep Copy for Modifications

```pascal
// ✅ GOOD: Deep copy before modifying
modified := original.Copy;
modified.Append(newValue);

// ❌ BAD: Weak reference (unexpected side effects)
modified := DocListFrom(originalVariant);
modified.Append(newValue);  // Affects original!
```

### 3. Check Parse Results

```pascal
// ✅ GOOD: Check if parsing succeeded
list := DocList(jsonString);
if list.Len = 0 then
begin
  WriteLn('Warning: Empty result or parse failure');
  Exit;
end;

// ❌ BAD: Assume parsing always succeeds
list := DocList(jsonString);
for v in list do  // May not execute if parse failed
  Process(v);
```

### 4. Use Appropriate Model

```pascal
// ✅ GOOD: Use mDefault for financial data
prices := DocList(priceJson, mDefault);  // Currency precision

// ❌ BAD: Using mFastFloat for money (rounding errors)
prices := DocList(priceJson, mFastFloat);
```

## Navigation

- **Previous**: [Chapter 2: Type System](JSON-02-Type-System)
- **Next**: [Chapter 4: IDocList Guide](JSON-04-IDocList-Guide)
- **Contents**: [Table of Contents](JSON-Processing-Guide)

---

**Document Information**
- **Chapter**: 3 of 14
- **Last Updated**: 2025-01-14
- **Applies to**: mORMot 2.4+ (version 2.4.13376)
- **Related Units**: `mormot.core.variants`
- **Source Location**: `src/core/mormot.core.variants.pas`
