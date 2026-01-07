# Chapter 5: IDocDict Guide

## Overview

`IDocDict` is a high-level interface for working with JSON objects. It provides Python-like dictionary operations with Pascal's type safety and performance.

### Key Features

- **Typed Accessors**: `.I[]`, `.U[]`, `.F[]`, `.B[]`, `.C[]`, `.L[]`, `.D[]`
- **Get with Defaults**: `Get()`, `GetDef()`
- **Modification**: Direct assignment, Update, Merge, SetDefault
- **Path-Based Access**: Nested object manipulation via path strings
- **Iteration**: Keys, Values, Pairs
- **Utilities**: Sort, Clear, Copy, Compare

## Accessing Values

### Key-Based Access

Direct access using string keys:

```pascal
var
  dict: IDocDict;
begin
  dict := DocDict('{"name":"John","age":30,"active":true}');

  // Variant access
  WriteLn(dict['name']);    // "John"
  WriteLn(dict['age']);     // 30
  WriteLn(dict['active']);  // true

  // Non-existent key returns null
  WriteLn(VarIsNull(dict['missing']));  // true
end;
```

### Typed Accessors (Recommended)

Typed accessors provide **compile-time type safety** and **better performance**:

```pascal
property I[const key: RawUtf8]: Int64;      // Integer
property U[const key: RawUtf8]: RawUtf8;    // UTF-8 string
property F[const key: RawUtf8]: double;     // Float
property B[const key: RawUtf8]: boolean;    // Boolean
property C[const key: RawUtf8]: currency;   // Currency
property L[const key: RawUtf8]: IDocList;   // Nested list (alias: A[])
property D[const key: RawUtf8]: IDocDict;   // Nested dict (alias: O[])
```

**Example:**
```pascal
var
  user: IDocDict;
  id: Int64;
  name: RawUtf8;
  balance: currency;
  active: boolean;
  tags: IDocList;
  address: IDocDict;
begin
  user := DocDict('{' +
    '"id":1,' +
    '"name":"Alice",' +
    '"balance":1250.50,' +
    '"active":true,' +
    '"tags":["premium","verified"],' +
    '"address":{"city":"NYC","zip":"10001"}' +
  '}');

  // Type-safe access
  id := user.I['id'];              // 1
  name := user.U['name'];          // "Alice"
  balance := user.C['balance'];    // 1250.50
  active := user.B['active'];      // true
  tags := user.L['tags'];          // IDocList
  address := user.D['address'];    // IDocDict

  WriteLn('User: ', name, ' (#', id, ')');
  WriteLn('Balance: $', CurrToStr(balance));
  WriteLn('City: ', address.U['city']);
end;
```

**Output:**
```
User: Alice (#1)
Balance: $1250.50
City: NYC
```

### Type Accessor Comparison

| Accessor | Type | Example | Use Case |
|----------|------|---------|----------|
| `Value[]` or `[]` | variant | `dict['key']` | Dynamic typing |
| `.I[]` | Int64 | `dict.I['id']` | IDs, counts, integers |
| `.U[]` | RawUtf8 | `dict.U['name']` | Strings, text |
| `.F[]` | double | `dict.F['price']` | Floating-point numbers |
| `.B[]` | boolean | `dict.B['active']` | Flags, states |
| `.C[]` | currency | `dict.C['amount']` | Money, precise decimals |
| `.L[]` or `.A[]` | IDocList | `dict.L['items']` | Nested arrays |
| `.D[]` or `.O[]` | IDocDict | `dict.D['meta']` | Nested objects |

**Performance Note:**
- Typed accessors are **faster** than variant `[]`
- Compiler catches type errors at compile time
- Always prefer typed accessors when you know the data type

### Get Methods - Safe Value Retrieval

The `Get()` methods provide **safe access** by returning a **boolean** indicating success. This is the recommended pattern when you need to check existence and retrieve value in one operation:

**Available Get() Overloads (all return boolean):**
```pascal
function Get(const key: RawUtf8; var value: variant): boolean;
function Get(const key: RawUtf8; var value: RawUtf8): boolean;
function Get(const key: RawUtf8; var value: string): boolean;
function Get(const key: RawUtf8; var value: boolean): boolean;
function Get(const key: RawUtf8; var value: integer): boolean;
function Get(const key: RawUtf8; var value: Int64): boolean;
function Get(const key: RawUtf8; var value: double): boolean;
function Get(const key: RawUtf8; var value: currency): boolean;
function Get(const key: RawUtf8; var value: IDocList): boolean;
function Get(const key: RawUtf8; var value: IDocDict): boolean;
function Get(const key: RawUtf8; var value: PDocVariantData): boolean;
```

**Return Value:**
- `true`: Key exists AND value was successfully retrieved
- `false`: Key not found OR value is null

**Example - Safe Access Pattern:**
```pascal
var
  dict: IDocDict;
  name: RawUtf8;
  age: Int64;
  nested: IDocDict;
begin
  dict := DocDict('{"name":"John","nested":{"id":1}}');

  // ✅ RECOMMENDED: Get() returns boolean for safe check
  if dict.Get('name', name) then
    WriteLn('Name: ', name)   // Name: John
  else
    WriteLn('Name not found');

  if dict.Get('age', age) then
    WriteLn('Age: ', age)
  else
    WriteLn('Age not provided');  // This branch executes

  // ✅ Safe nested object access
  if dict.Get('nested', nested) then
    WriteLn('Nested ID: ', nested.I['id']);  // Nested ID: 1
end;
```

### GetDef - Get with Default Value

For simpler cases where you just want a fallback value:

```pascal
function GetDef(const key: RawUtf8; const default: variant): variant;
```

**Example:**
```pascal
var
  config: IDocDict;
  host: RawUtf8;
  port: integer;
  timeout: double;
begin
  config := DocDict('{"host":"localhost"}');

  // GetDef returns default if key missing
  host := config.Get('host', 'default-host');     // localhost
  port := config.GetDef('port', 8080);            // 8080 (default)
  timeout := config.GetDef('timeout', 30.0);      // 30.0 (default)
end;
```

**When to Use Which:**
| Pattern | Use When |
|---------|----------|
| `Get(key, var)` | Need to know if key exists AND get typed value |
| `GetDef(key, default)` | Just need value with fallback |
| `Exists(key)` | Only checking existence |
| `.I[]`, `.U[]`, etc. | Know key exists, want direct typed access |

### Exists - Check Key Presence

```pascal
function Exists(const key: RawUtf8): boolean;
```

Checks if a key exists in the dict:

```pascal
var
  dict: IDocDict;
begin
  dict := DocDict('{"name":"John","age":30}');

  if dict.Exists('name') then
    WriteLn('Name: ', dict.U['name']);

  if not dict.Exists('email') then
    WriteLn('Email not provided');
end;
```

## Modifying Operations

### Direct Assignment

Set values using typed accessors:

```pascal
var
  dict: IDocDict;
begin
  dict := DocDict;

  // Direct assignment
  dict['name'] := 'John';      // variant
  dict.I['age'] := 30;         // Int64
  dict.U['city'] := 'NYC';     // RawUtf8
  dict.F['price'] := 99.99;    // double
  dict.B['active'] := true;    // boolean

  WriteLn(dict.Json);
  // {"name":"John","age":30,"city":"NYC","price":99.99,"active":true}
end;
```

### Del - Delete Key

```pascal
procedure Del(const key: RawUtf8);
```

Removes a key-value pair:

```pascal
var
  dict: IDocDict;
begin
  dict := DocDict('{"name":"John","age":30,"city":"NYC"}');

  dict.Del('age');
  WriteLn(dict.Json);  // {"name":"John","city":"NYC"}

  dict.Del('city');
  WriteLn(dict.Json);  // {"name":"John"}
end;
```

**Note:** Deleting a non-existent key is silently ignored (no error).

### Update - Merge from Another Dict

```pascal
procedure Update(const doc: IDocDict); overload;
procedure Update(const keyValuePairs: array of const); overload;
```

Merges keys from another dict (shallow merge - overwrites existing keys):

```pascal
var
  dict1, dict2: IDocDict;
begin
  dict1 := DocDict('{"name":"John","age":30}');
  dict2 := DocDict('{"age":31,"city":"NYC"}');

  // Merge dict2 into dict1
  dict1.Update(dict2);
  WriteLn(dict1.Json);  // {"name":"John","age":31,"city":"NYC"}

  // Update from key-value pairs
  dict1.Update(['status', 'active', 'verified', true]);
  WriteLn(dict1.Json);
  // {"name":"John","age":31,"city":"NYC","status":"active","verified":true}
end;
```

**Behavior:**
- Existing keys are **overwritten**
- New keys are **added**
- Nested objects are **replaced** (not deep merged)

### Merge - Deep Merge

```pascal
procedure Merge(const doc: IDocDict);
```

Performs a **deep merge** of nested objects:

```pascal
var
  dict1, dict2: IDocDict;
begin
  dict1 := DocDict('{"user":{"name":"John","age":30},"status":"active"}');
  dict2 := DocDict('{"user":{"age":31,"city":"NYC"},"verified":true}');

  // Deep merge
  dict1.Merge(dict2);

  WriteLn(dict1.ToJson(jsonHumanReadable));
end;
```

**Output:**
```json
{
  "user": {
    "name": "John",
    "age": 31,
    "city": "NYC"
  },
  "status": "active",
  "verified": true
}
```

**Comparison: Update vs Merge**

| Operation | Shallow (Update) | Deep (Merge) |
|-----------|------------------|--------------|
| **Behavior** | Replace entire nested objects | Recursively merge nested objects |
| **Performance** | Faster | Slower |
| **Use Case** | Simple key-value updates | Complex nested structures |

**Example showing the difference:**
```pascal
var
  base, update: IDocDict;
begin
  base := DocDict('{"settings":{"color":"blue","size":10}}');
  update := DocDict('{"settings":{"color":"red"}}');

  // Shallow update - replaces entire "settings"
  base.Update(update);
  WriteLn(base.Json);  // {"settings":{"color":"red"}}
  // ⚠️ "size" is lost!

  // Deep merge - merges nested keys
  base := DocDict('{"settings":{"color":"blue","size":10}}');
  base.Merge(update);
  WriteLn(base.Json);  // {"settings":{"color":"red","size":10}}
  // ✓ "size" is preserved!
end;
```

### SetDefault - Set if Missing

```pascal
function SetDefault(const key: RawUtf8; const default: variant): variant;
```

Sets a value only if the key doesn't exist, then returns the value (existing or new):

```pascal
var
  dict: IDocDict;
  v: variant;
begin
  dict := DocDict('{"name":"John"}');

  // Key exists - returns existing value
  v := dict.SetDefault('name', 'Unknown');
  WriteLn(v);  // "John"

  // Key doesn't exist - sets and returns default
  v := dict.SetDefault('age', 30);
  WriteLn(v);  // 30
  WriteLn(dict.Json);  // {"name":"John","age":30}
end;
```

**Use Cases:**
- Initialize missing configuration keys
- Provide defaults for optional fields
- Lazy initialization of counters

**Example - Counter Initialization:**
```pascal
var
  counters: IDocDict;
begin
  counters := DocDict;

  // Increment counters with automatic initialization
  counters.I['errors'] := counters.SetDefault('errors', 0) + 1;
  counters.I['warnings'] := counters.SetDefault('warnings', 0) + 1;
  counters.I['errors'] := counters.I['errors'] + 1;

  WriteLn(counters.Json);  // {"errors":2,"warnings":1}
end;
```

### Clear - Remove All Keys

```pascal
procedure Clear;
```

Removes all key-value pairs:

```pascal
var
  dict: IDocDict;
begin
  dict := DocDict('{"name":"John","age":30,"city":"NYC"}');

  WriteLn('Before: ', dict.Len);  // 3
  dict.Clear;
  WriteLn('After: ', dict.Len);   // 0
  WriteLn(dict.Json);             // {}
end;
```

## Path-Based Access

### PathDelim Property

Enables nested object access using path strings:

```pascal
property PathDelim: AnsiChar;
```

When set (typically to `'.'`), allows dot-notation access to nested structures:

```pascal
var
  config: IDocDict;
begin
  config := DocDict;
  config.PathDelim := '.';

  // Create nested structure
  config.U['app.name'] := 'MyApp';
  config.I['app.version'] := 2;
  config.U['database.host'] := 'localhost';
  config.I['database.port'] := 5432;
  config.U['database.name'] := 'mydb';

  WriteLn(config.ToJson(jsonHumanReadable));
end;
```

**Output:**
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

### Reading Nested Values with PathDelim

When PathDelim is set, you can read nested values using the same path notation with typed accessors:

```pascal
var
  config: IDocDict;
  dbHost: RawUtf8;
  dbPort: integer;
begin
  config := DocDict('{' +
    '"app":{"name":"MyApp","version":2},' +
    '"database":{"host":"localhost","port":5432}' +
  '}');

  config.PathDelim := '.';

  // Access nested values using typed accessors
  dbHost := config.U['database.host'];
  dbPort := config.I['database.port'];

  WriteLn('Connecting to ', dbHost, ':', dbPort);
  // Connecting to localhost:5432
end;
```

### Path Manipulation Examples

**Reading Complex Nested Structures:**
```pascal
var
  data: IDocDict;
begin
  data := DocDict('{' +
    '"user":{' +
      '"profile":{' +
        '"personal":{"name":"Alice","age":25},' +
        '"contact":{"email":"alice@example.com"}' +
      '}' +
    '}' +
  '}');

  data.PathDelim := '.';

  WriteLn(data.U['user.profile.personal.name']);
  // Alice

  WriteLn(data.U['user.profile.contact.email']);
  // alice@example.com
end;
```

**Building Nested Structures:**
```pascal
var
  settings: IDocDict;
begin
  settings := DocDict;
  settings.PathDelim := '.';

  // Create deep nesting with single assignments
  settings.U['server.http.host'] := '0.0.0.0';
  settings.I['server.http.port'] := 8080;
  settings.B['server.http.ssl'] := false;
  settings.U['server.log.level'] := 'info';
  settings.U['server.log.file'] := '/var/log/app.log';

  WriteLn(settings.ToJson(jsonHumanReadable));
end;
```

**Output:**
```json
{
  "server": {
    "http": {
      "host": "0.0.0.0",
      "port": 8080,
      "ssl": false
    },
    "log": {
      "level": "info",
      "file": "/var/log/app.log"
    }
  }
}
```

## Iteration

### Keys - Iterate Over Keys

```pascal
function Keys: IDocKeyEnumerator;
```

Returns an enumerator for all keys:

```pascal
var
  dict: IDocDict;
  key: RawUtf8;
begin
  dict := DocDict('{"name":"John","age":30,"city":"NYC"}');

  WriteLn('Keys:');
  for key in dict.Keys do
    WriteLn('  - ', key);
end;
```

**Output:**
```
Keys:
  - name
  - age
  - city
```

### Values - Iterate Over Values

```pascal
function Values: IDocValueEnumerator;
```

Returns an enumerator for all values:

```pascal
var
  dict: IDocDict;
  v: variant;
begin
  dict := DocDict('{"name":"John","age":30,"city":"NYC"}');

  WriteLn('Values:');
  for v in dict.Values do
    WriteLn('  - ', v);
end;
```

**Output:**
```
Values:
  - John
  - 30
  - NYC
```

### Pairs - Iterate Over Key-Value Pairs

Direct enumeration over the dict yields key-value pairs:

```pascal
type
  TDocDictEnumerator = record
    Key: RawUtf8;
    Value: variant;
  end;

var
  dict: IDocDict;
  pair: TDocDictEnumerator;
begin
  dict := DocDict('{"name":"John","age":30,"city":"NYC"}');

  WriteLn('Key-Value Pairs:');
  for pair in dict do
    WriteLn('  ', pair.Key, ' = ', pair.Value);
end;
```

**Output:**
```
Key-Value Pairs:
  name = John
  age = 30
  city = NYC
```

### Practical Iteration Examples

**Example 1: Build HTML Table**
```pascal
function DictToHtmlTable(dict: IDocDict): string;
var
  pair: TDocDictEnumerator;
begin
  result := '<table>';
  for pair in dict do
    result := result + Format('<tr><td>%s</td><td>%s</td></tr>',
      [pair.Key, VarToStr(pair.Value)]);
  result := result + '</table>';
end;
```

**Example 2: Validate Required Fields**
```pascal
function ValidateRequired(data: IDocDict;
  const required: array of RawUtf8): boolean;
var
  field: RawUtf8;
begin
  result := true;
  for field in required do
  begin
    if not data.Exists(field) then
    begin
      WriteLn('Missing required field: ', field);
      result := false;
    end;
  end;
end;

// Usage
var
  user: IDocDict;
begin
  user := DocDict('{"name":"John","email":"john@example.com"}');

  if not ValidateRequired(user, ['name', 'email', 'age']) then
    WriteLn('Validation failed');
  // Output: Missing required field: age
end;
```

**Example 3: Convert Dict to URL Parameters**
```pascal
function DictToQueryString(params: IDocDict): RawUtf8;
var
  pair: TDocDictEnumerator;
  first: boolean;
begin
  result := '';
  first := true;

  for pair in params do
  begin
    if not first then
      result := result + '&'
    else
      first := false;

    result := result + UrlEncode(pair.Key) + '=' +
      UrlEncode(VarToStr(pair.Value));
  end;
end;

// Usage
var
  params: IDocDict;
begin
  params := DocDict(['search', 'mormot', 'page', 1, 'limit', 20]);
  WriteLn(DictToQueryString(params));
  // search=mormot&page=1&limit=20
end;
```

## Sorting

### Sort - Enable Fast Lookup

```pascal
procedure Sort;
```

Sorts the dict keys alphabetically, enabling **O(log n) lookup** instead of O(n):

```pascal
var
  dict: IDocDict;
begin
  dict := DocDict('{"zebra":"Z","apple":"A","mango":"M"}');

  WriteLn('Before sort: ', dict.Json);
  // {"zebra":"Z","apple":"A","mango":"M"}

  dict.Sort;

  WriteLn('After sort: ', dict.Json);
  // {"apple":"A","mango":"M","zebra":"Z"}
end;
```

**When to Use:**
- Before multiple lookups on large dicts
- Performance-critical code
- When dictionary order doesn't matter

**Performance Impact:**
```pascal
var
  dict: IDocDict;
  i: integer;
  start: TDateTime;
begin
  // Create large dict
  dict := DocDict;
  for i := 1 to 10000 do
    dict.I[IntToStr(i)] := i;

  // Lookup before sort (O(n))
  start := Now;
  for i := 1 to 1000 do
    _ := dict.I['5000'];
  WriteLn('Unsorted lookups: ', MilliSecondsBetween(Now, start), 'ms');

  // Sort dict
  dict.Sort;

  // Lookup after sort (O(log n))
  start := Now;
  for i := 1 to 1000 do
    _ := dict.I['5000'];
  WriteLn('Sorted lookups: ', MilliSecondsBetween(Now, start), 'ms');
end;
```

**Trade-offs:**
- ✅ Much faster lookups (O(log n) vs O(n))
- ❌ Sorting takes time (O(n log n))
- ❌ Insertion becomes slower
- ❌ JSON key order changed

## Copy & Compare

### Copy - Deep Copy

```pascal
function Copy: IDocDict;
```

Creates a **deep copy** with independent data:

```pascal
var
  original, copy: IDocDict;
begin
  original := DocDict('{"name":"John","age":30}');

  copy := original.Copy;
  copy.U['name'] := 'Jane';
  copy.I['age'] := 25;

  WriteLn('Original: ', original.Json);  // {"name":"John","age":30}
  WriteLn('Copy: ', copy.Json);          // {"name":"Jane","age":25}
end;
```

**Use Cases:**
- Modifying data without affecting original
- Creating templates
- Snapshot before changes
- Parallel processing

### Compare - Equality Check

```pascal
function Compare(const another: IDocAny): integer;
```

Compares two dicts. Returns:
- `0` if equal
- `<0` if this < another
- `>0` if this > another

```pascal
var
  dict1, dict2, dict3: IDocDict;
begin
  dict1 := DocDict('{"name":"John","age":30}');
  dict2 := DocDict('{"name":"John","age":30}');
  dict3 := DocDict('{"name":"Jane","age":25}');

  if dict1.Compare(dict2) = 0 then
    WriteLn('dict1 = dict2');  // ✓

  if dict1.Compare(dict3) <> 0 then
    WriteLn('dict1 ≠ dict3');  // ✓
end;
```

## Complete Method Reference

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Len` | integer | Number of keys (read-only) |
| `Value[key]` or `[key]` | variant | Get/set value by key |
| `I[key]` | Int64 | Get value as integer |
| `U[key]` | RawUtf8 | Get value as UTF-8 string |
| `F[key]` | double | Get value as float |
| `B[key]` | boolean | Get value as boolean |
| `C[key]` | currency | Get value as currency |
| `L[key]` or `A[key]` | IDocList | Get value as nested list |
| `D[key]` or `O[key]` | IDocDict | Get value as nested dict |
| `Json` | RawUtf8 | JSON representation |
| `PathDelim` | AnsiChar | Path separator for nested access |

### Access Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `Get(key, default)` | variant | Get with default value |
| `Get(key, out value)` | boolean | Safe get (multiple overloads) |
| `GetDef(key, default)` | variant | Get with default (alias for Get) |
| `Exists(key)` | boolean | Check if key exists |

### Modification Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `Del(key)` | - | Delete key |
| `Update(dict)` | - | Shallow merge |
| `Update(pairs)` | - | Merge from array |
| `Merge(dict)` | - | Deep merge |
| `SetDefault(key, default)` | variant | Set if missing |
| `Sort()` | - | Sort keys (O(log n) lookup) |
| `Clear()` | - | Remove all keys |

### Iteration Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `Keys` | Enumerator | Iterate over keys |
| `Values` | Enumerator | Iterate over values |
| Direct enumeration | Enumerator | Iterate over key-value pairs |

### Utility Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `Copy()` | IDocDict | Deep copy |
| `Compare(another)` | integer | Equality check |
| `ToJson(format)` | RawUtf8 | Format JSON output |
| `AsVariant` | variant | Convert to variant |

## Best Practices

### 1. Use Typed Accessors

```pascal
// ✅ GOOD: Type-safe and fast
id := user.I['id'];
name := user.U['name'];

// ❌ BAD: Slower and error-prone
id := user['id'];
name := user['name'];
```

### 2. Check Key Existence

```pascal
// ✅ GOOD: Safe access
if config.Exists('timeout') then
  timeout := config.F['timeout'];

// ❌ BAD: May fail if key missing
timeout := config.F['timeout'];  // Exception if not found
```

### 3. Use Get Methods with Defaults

```pascal
// ✅ GOOD: Safe with fallback
port := config.GetDef('port', 8080);

// ❌ BAD: Requires separate existence check
if config.Exists('port') then
  port := config.I['port']
else
  port := 8080;
```

### 4. Deep Copy Before Modifications

```pascal
// ✅ GOOD: Independent copy
modified := original.Copy;
modified.U['status'] := 'processed';

// ❌ BAD: Modifies shared data (if weak reference)
modified := original;
modified.U['status'] := 'processed';  // Affects original!
```

### 5. Use PathDelim for Nested Structures

```pascal
// ✅ GOOD: Clean nested access
config.PathDelim := '.';
config.U['server.host'] := 'localhost';

// ❌ BAD: Verbose manual nesting
server := config.D['server'];
if server = nil then
begin
  server := DocDict;
  config.Value['server'] := server.AsVariant;
end;
server.U['host'] := 'localhost';
```

## Navigation

- **Previous**: [Chapter 4: IDocList Guide](JSON-04-IDocList-Guide)
- **Next**: [Chapter 6: IDocDicts Guide](JSON-06-IDocDicts-Guide)
- **Contents**: [Table of Contents](JSON-Processing-Guide)

---

**Document Information**
- **Chapter**: 5 of 14
- **Last Updated**: 2025-12-24
- **Applies to**: mORMot 2.3+ (version 2.3.13284)
- **Related Units**: `mormot.core.variants`
- **Source Location**: `src/core/mormot.core.variants.pas` lines 3463-3648
