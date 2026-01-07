# Chapter 9: Error Handling

## Overview

mORMot 2 JSON interfaces use **silent failure** patterns instead of exceptions for most error conditions. Understanding these behaviors is critical for writing robust code.

### Key Principles

- **No Exceptions on Parse Failure**: Invalid JSON returns empty instances
- **Graceful Degradation**: Missing keys return default values
- **Explicit Checks Required**: Always verify results
- **Type Safety**: Typed accessors prevent common errors
- **Predictable Behavior**: Consistent error patterns across interfaces

### Exception Behavior and dvoReturnNullForUnknownProperty

The exception behavior of typed accessors depends on the `dvoReturnNullForUnknownProperty` option:

| TDocVariantModel | dvoReturnNullForUnknownProperty | Missing Key Behavior |
|------------------|--------------------------------|----------------------|
| `mVoid`          | ✗ Not set                       | Raises exception     |
| `mDefault`       | ✓ Set                           | Returns null/default |
| `mFast`          | ✓ Set                           | Returns null/default |
| `mFastFloat`     | ✓ Set                           | Returns null/default |
| All other models | ✓ Set                           | Returns null/default |

**Default behavior** (mDefault, mFast, mFastFloat, etc.):
```pascal
dict := DocDict('{"name":"John"}');  // Uses mFastFloat by default
s := dict.U['missing'];              // Returns 'null' (converted from varNull)
n := dict.I['missing'];              // Returns 0
f := dict.F['missing'];              // Returns 0.0
b := dict.B['missing'];              // ⚠️ Raises EDocDict (null is not boolean)
```

**mVoid behavior** (strict mode):
```pascal
dict := DocDict('{"name":"John"}', mVoid);
s := dict.U['missing'];              // ⚠️ Raises EDocVariant
n := dict.I['missing'];              // ⚠️ Raises EDocVariant
f := dict.F['missing'];              // ⚠️ Raises EDocVariant
b := dict.B['missing'];              // ⚠️ Raises EDocVariant
v := dict['missing'];                // ⚠️ Raises EDocVariant (even variant access!)
```

> **Note**: Use `mVoid` when you need strict JSON structure validation. Missing keys will immediately raise exceptions instead of silently returning defaults.

## Parse Failure Behaviors

### DocList() Parse Failures

**Invalid JSON:**
```pascal
var
  list: IDocList;
begin
  // Invalid JSON - returns empty list
  list := DocList('not valid json');

  WriteLn('Length: ', list.Len);  // 0
  WriteLn('JSON: ', list.Json);   // []
  WriteLn('Is nil: ', list = nil); // False - valid interface, empty content
end;
```

**Type Mismatch (Object Instead of Array):**
```pascal
var
  list: IDocList;
begin
  // Passing object JSON to DocList
  list := DocList('{"name":"test"}');

  WriteLn('Length: ', list.Len);  // 0
  WriteLn('JSON: ', list.Json);   // []
end;
```

**Empty String:**
```pascal
var
  list: IDocList;
begin
  // Empty string - returns empty list
  list := DocList('');

  WriteLn('Length: ', list.Len);  // 0
  WriteLn('JSON: ', list.Json);   // []
end;
```

**Key Takeaway:**
- ✅ DocList() **always returns a valid interface** (never `nil`)
- ✅ Parse failure results in **empty list** (Len = 0)
- ⚠️ **No error indication** - must check Len

### DocDict() Parse Failures

**Invalid JSON:**
```pascal
var
  dict: IDocDict;
begin
  // Invalid JSON - returns empty dict
  dict := DocDict('invalid');

  WriteLn('Length: ', dict.Len);  // 0
  WriteLn('JSON: ', dict.Json);   // {}
  WriteLn('Is nil: ', dict = nil); // False - valid interface, empty content
end;
```

**Type Mismatch (Array Instead of Object):**
```pascal
var
  dict: IDocDict;
begin
  // Passing array JSON to DocDict
  dict := DocDict('[1, 2, 3]');

  WriteLn('Length: ', dict.Len);  // 0
  WriteLn('JSON: ', dict.Json);   // {}
end;
```

**Key Takeaway:**
- ✅ DocDict() **always returns a valid interface** (never `nil`)
- ✅ Parse failure results in **empty dict** (Len = 0)
- ⚠️ **No error indication** - must check Len

### DocDictDynArray() Parse Failures

**Invalid JSON:**
```pascal
var
  dicts: IDocDicts;
begin
  // Invalid JSON - returns empty array
  dicts := DocDictDynArray('invalid');

  WriteLn('Length: ', Length(dicts));  // 0
end;
```

**Mixed Array (Filters Non-Objects):**
```pascal
var
  dicts: IDocDicts;
begin
  // Mixed array - only objects extracted
  dicts := DocDictDynArray('[1, "text", {"id":1}, true, {"id":2}]');

  WriteLn('Length: ', Length(dicts));  // 2 (only objects)
  WriteLn('First: ', dicts[0].Json);   // {"id":1}
  WriteLn('Second: ', dicts[1].Json);  // {"id":2}
end;
```

**Key Takeaway:**
- ✅ Returns **empty array** on parse failure (not `nil`)
- ✅ **Filters out non-object elements** silently
- ⚠️ No indication of filtered elements

## Detection Methods

### Checking Parse Success

**Method 1: Check Length**
```pascal
var
  list: IDocList;
begin
  list := DocList(jsonString);

  if list.Len = 0 then
  begin
    WriteLn('Warning: Parse failed or empty array');
    Exit;
  end;

  // Safe to process
  for v in list do
    Process(v);
end;
```

**Method 2: Check Expected Structure**
```pascal
var
  dict: IDocDict;
begin
  dict := DocDict(jsonString);

  // Check for required keys
  if not dict.Exists('id') then
  begin
    WriteLn('Error: Missing required field "id"');
    Exit;
  end;

  if not dict.Exists('name') then
  begin
    WriteLn('Error: Missing required field "name"');
    Exit;
  end;

  // Safe to process
  ProcessUser(dict);
end;
```

**Method 3: Validate Expected Type**
```pascal
var
  list: IDocList;
  dict: IDocDict;
begin
  list := DocList(jsonString);

  if list.Len = 0 then
  begin
    WriteLn('Empty or invalid array');
    Exit;
  end;

  // ⚠️ D[] raises exception if element is not an object!
  // Use Get() method for safe access
  if not list.Get(0, dict) then
  begin
    WriteLn('Error: First element is not an object');
    Exit;
  end;

  ProcessData(dict);
end;
```

> **Important**: The `D[]` accessor raises `EDocVariant` exception if:
> - The element/value is not an object
> - The element/value is null
> - The key doesn't exist (for IDocDict)
>
> Always use `Get(key/index, var dict: IDocDict): boolean` for safe access.

### Validation Helper Functions

**Example - Validate Required Fields:**
```pascal
function ValidateRequired(const dict: IDocDict;
  const fields: array of RawUtf8): boolean;
var
  field: RawUtf8;
begin
  result := true;
  for field in fields do
  begin
    if not dict.Exists(field) then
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
  user := DocDict(jsonString);

  if not ValidateRequired(user, ['id', 'name', 'email']) then
  begin
    WriteLn('Validation failed');
    Exit;
  end;

  ProcessUser(user);
end;
```

**Example - Validate Types:**
```pascal
function ValidateTypes(const dict: IDocDict): boolean;
begin
  result := false;

  // Check integer field
  if not VarIsNumeric(dict['id']) then
  begin
    WriteLn('Field "id" must be numeric');
    Exit;
  end;

  // Check string field
  if not VarIsStr(dict['name']) then
  begin
    WriteLn('Field "name" must be string');
    Exit;
  end;

  // Check boolean field
  if not VarIsType(dict['active'], varBoolean) then
  begin
    WriteLn('Field "active" must be boolean');
    Exit;
  end;

  result := true;
end;
```

## Missing Key Behaviors

### IDocDict Missing Keys

**Variant Access (Default Accessor):**
```pascal
var
  dict: IDocDict;
  v: variant;
begin
  dict := DocDict('{"name":"John"}');

  // Missing key returns null
  v := dict['age'];
  WriteLn('Is null: ', VarIsNull(v));  // True

  // Check before use
  if not VarIsNull(dict['email']) then
    WriteLn('Email: ', dict['email']);
end;
```

**Typed Accessors:**
```pascal
var
  dict: IDocDict;
begin
  dict := DocDict('{"name":"John","count":5,"active":true}');

  // I[] on missing key returns 0
  WriteLn('Age: ', dict.I['age']);        // 0 (default Int64)

  // ⚠️ WARNING: I[]/F[] on string value raises EDocDict exception!
  // dict.I['name'] would raise: "I[name] on a varString"

  // U[] on missing key returns 'null' string
  WriteLn('City: ', dict.U['city']);      // 'null' (converted from varNull)

  // U[] converts other types to string
  WriteLn('Count: ', dict.U['count']);    // '5' (converted from integer)

  // ⚠️ WARNING: B[] on missing key or null raises EDocDict exception!
  // dict.B['missing'] would raise: "B[missing] on a varNull"

  // B[] on string uses truthy/falsy logic
  WriteLn('HasName: ', dict.B['name']);   // true (non-empty string is truthy)
  WriteLn('Active: ', dict.B['active']);  // true (boolean value)
end;
```

**Safe Access with Get Methods:**
```pascal
var
  dict: IDocDict;
  age: Int64;
  city: RawUtf8;
begin
  dict := DocDict('{"name":"John"}');

  // Get with defaults
  age := dict.GetDef('age', 30);          // 30 (provided default)
  city := dict.Get('city', 'Unknown');    // 'Unknown' (provided default)

  WriteLn('Age: ', age);
  WriteLn('City: ', city);
end;
```

**Best Practice - Use Exists():**
```pascal
var
  dict: IDocDict;
begin
  dict := DocDict('{"name":"John"}');

  // Check before accessing
  if dict.Exists('age') then
    WriteLn('Age: ', dict.I['age'])
  else
    WriteLn('Age not provided');

  // Or use Get with default
  WriteLn('City: ', dict.Get('city', 'Not specified'));
end;
```

### IDocList Out of Bounds

**Positive Index:**
```pascal
var
  list: IDocList;
begin
  list := DocList([1, 2, 3]);

  // ⚠️ WARNING: Out of bounds raises EDocList exception!
  // list[10] raises "Index 10 out of range (len=3)"

  // Always check bounds first:
  if idx < list.Len then
    WriteLn('Value: ', list[idx])
  else
    WriteLn('Index out of bounds');
end;
```

**Negative Index:**
```pascal
var
  list: IDocList;
begin
  list := DocList([1, 2, 3]);

  // Valid negative index (Python-style)
  WriteLn('Last: ', list[-1]);    // 3
  WriteLn('Second: ', list[-2]);  // 2

  // ⚠️ Negative out of bounds also raises exception
  // list[-10] raises "Index -10 out of range (len=3)"
end;
```

**Safe Access:**
```pascal
var
  list: IDocList;
  idx: integer;
begin
  list := DocList([1, 2, 3]);
  idx := 5;

  // Check bounds
  if (idx >= 0) and (idx < list.Len) then
    WriteLn('Value: ', list[idx])
  else
    WriteLn('Index out of bounds');
end;
```

## Exception Scenarios

### When Exceptions ARE Thrown

**1. Type Conversion Errors:**
```pascal
dict := DocDict('{"value":"not a number"}');

// ⚠️ I[]/F[] on string value raises EDocDict
try
  num := dict.I['value'];  // Raises: I[value] on a varString
except
  on E: EDocDict do
    WriteLn('Type error: ', E.Message);
end;
```

**2. B[] on Null/Missing:**
```pascal
dict := DocDict('{"name":"John"}');

// ⚠️ B[] on null/missing raises EDocDict
try
  b := dict.B['missing'];  // Raises: B[missing] on a varNull
except
  on E: EDocDict do
    WriteLn('Null error: ', E.Message);
end;
```

**3. D[]/L[] Access:**
```pascal
list := DocList('[1, "text", {"id":1}]');

// ⚠️ D[] on non-object raises EDocVariant
try
  dict := list.D[0];  // Element is integer, not object
except
  on E: EDocVariant do
    WriteLn('Type error: ', E.Message);
end;

// ✅ Safe pattern: use Get() method
if list.Get(0, dict) then
  ProcessDict(dict);
```

**4. Out of Bounds:**
```pascal
list := DocList([1, 2, 3]);

// ⚠️ EXCEPTION - raises EDocList
// v := list[100];  // Index 100 out of range (len=3)

// ✅ Safe pattern - check bounds first
if idx < list.Len then
  v := list[idx];
```

**5. mVoid Mode (Strict):**
```pascal
dict := DocDict('{"name":"John"}', mVoid);

// ⚠️ ALL accessors raise exception on missing key in mVoid mode
try
  n := dict.I['missing'];  // Raises EDocVariant
except
  on E: EDocVariant do
    WriteLn('Missing key in strict mode');
end;
```

### When Exceptions Are NOT Thrown

**Parse Failures:**
```pascal
// ✅ No exception - returns empty
list := DocList('invalid json');
dict := DocDict('{"broken');
```

**Missing Keys (Default Model):**
```pascal
dict := DocDict('{"name":"John"}');

// ✅ No exception - returns defaults
v := dict['missing'];     // Returns null variant
n := dict.I['missing'];   // Returns 0
s := dict.U['missing'];   // Returns 'null'
f := dict.F['missing'];   // Returns 0.0
```

**Type Mismatches:**
```pascal
// ⚠️ EXCEPTION - I[]/F[] on string raises EDocDict
// num := dict.I['stringfield'];  // Raises: I[stringfield] on a varString

// ✅ B[] uses truthy/falsy logic (no exception)
b := dict.B['stringfield'];  // Non-empty string → true, empty → false

// ✅ U[] converts most types to string (no exception)
s := dict.U['intfield'];  // Converts integer to string
```

## Complete Behavior Reference

### Parse Operations

| Operation | Invalid JSON | Type Mismatch | Empty String | Returns |
|-----------|-------------|---------------|--------------|---------|
| `DocList(json)` | Empty list (Len=0) | Empty list | Empty list | Never `nil` |
| `DocDict(json)` | Empty dict (Len=0) | Empty dict | Empty dict | Never `nil` |
| `DocDictDynArray(json)` | Empty array | Empty array | Empty array | Length=0 |
| `DocListFromResults(json)` | Empty list (Len=0) | Empty list | Empty list | Never `nil` |

### Key Access Operations

| Operation              | Missing Key (mDefault) | Missing Key (mVoid) | Wrong Type     | Out of Bounds  |
|------------------------|------------------------|---------------------|----------------|----------------|
| `dict['key']`          | Returns `null`         | ⚠️ Exception        | Returns value  | N/A            |
| `dict.I['key']`        | Returns `0`            | ⚠️ Exception        | ⚠️ Exception   | N/A            |
| `dict.U['key']`        | Returns `'null'`       | ⚠️ Exception        | Converts       | N/A            |
| `dict.B['key']`        | ⚠️ Exception           | ⚠️ Exception        | Truthy/Falsy   | N/A            |
| `dict.F['key']`        | Returns `0.0`          | ⚠️ Exception        | ⚠️ Exception   | N/A            |
| `dict.C['key']`        | Returns `0`            | ⚠️ Exception        | ⚠️ Exception   | N/A            |
| `dict.L['key']`        | ⚠️ Exception           | ⚠️ Exception        | ⚠️ Exception   | N/A            |
| `dict.D['key']`        | ⚠️ Exception           | ⚠️ Exception        | ⚠️ Exception   | N/A            |
| `list[idx]`            | N/A                    | N/A                 | N/A            | ⚠️ Exception   |
| `list.I[idx]`          | N/A                    | N/A                 | ⚠️ Exception   | ⚠️ Exception   |
| `dict.Exists('key')`   | Returns `false`        | Returns `false`     | Returns `true` | N/A            |
| `dict.GetDef('key', d)`| Returns `d`            | Returns `d`         | Returns value  | N/A            |

> **Note**: Missing key and explicit `null` value behave the same in mDefault (both are varNull). Use `Exists()` to distinguish:
> ```pascal
> dict := DocDict('{"age":null}');
> dict.Exists('age');     // true  - key exists, value is null
> dict.Exists('missing'); // false - key does not exist
> ```

### Modification Operations

| Operation | Empty List/Dict | Invalid Index | Behavior |
|-----------|----------------|---------------|----------|
| `list.Append(v)` | OK | N/A | Always succeeds |
| `list.Del(idx)` | ⚠️ May error | ⚠️ May error | Check bounds |
| `list.Remove(v)` | Silent (no-op) | N/A | No error if not found |
| `list.Pop()` | ⚠️ May error | N/A | Check Len > 0 |
| `dict.Del('key')` | Silent (no-op) | N/A | No error if not exists |
| `dict['key'] := v` | OK | N/A | Creates key |

## Error Handling Patterns

### Pattern 1: Defensive Parsing

```pascal
function SafeParseList(const json: RawUtf8): IDocList;
begin
  result := DocList(json);

  if result.Len = 0 then
  begin
    WriteLn('Warning: Failed to parse JSON or empty array');
    WriteLn('Input: ', Copy(json, 1, 100));  // First 100 chars
  end;
end;
```

### Pattern 2: Required Field Validation

```pascal
function ParseUserSafe(const json: RawUtf8; out user: IDocDict): boolean;
const
  REQUIRED_FIELDS: array[0..2] of RawUtf8 = ('id', 'name', 'email');
var
  field: RawUtf8;
begin
  result := false;
  user := DocDict(json);

  if user.Len = 0 then
  begin
    WriteLn('Error: Invalid JSON');
    Exit;
  end;

  for field in REQUIRED_FIELDS do
  begin
    if not user.Exists(field) then
    begin
      WriteLn('Error: Missing required field: ', field);
      Exit;
    end;
  end;

  result := true;
end;

// Usage
var
  user: IDocDict;
begin
  if ParseUserSafe(jsonString, user) then
    ProcessUser(user)
  else
    WriteLn('Failed to parse user');
end;
```

### Pattern 3: Type Validation

```pascal
function ValidateProductJson(const dict: IDocDict): boolean;
begin
  result := false;

  // Required fields exist
  if not (dict.Exists('id') and dict.Exists('name') and dict.Exists('price')) then
  begin
    WriteLn('Missing required fields');
    Exit;
  end;

  // Type checks
  if dict.I['id'] <= 0 then
  begin
    WriteLn('Invalid id: must be positive integer');
    Exit;
  end;

  if dict.U['name'] = '' then
  begin
    WriteLn('Invalid name: cannot be empty');
    Exit;
  end;

  if dict.F['price'] < 0 then
  begin
    WriteLn('Invalid price: cannot be negative');
    Exit;
  end;

  result := true;
end;
```

### Pattern 4: Safe Iteration

```pascal
procedure ProcessOrdersSafe(const ordersJson: RawUtf8);
var
  orders: IDocList;
  order: IDocDict;
  orderCount: integer;
begin
  orders := DocList(ordersJson);

  if orders.Len = 0 then
  begin
    WriteLn('No orders to process');
    Exit;
  end;

  orderCount := 0;

  for order in orders.Objects do
  begin
    // Validate each order
    if not order.Exists('id') then
    begin
      WriteLn('Warning: Skipping order without id');
      Continue;
    end;

    if not order.Exists('amount') then
    begin
      WriteLn('Warning: Skipping order ', order.I['id'], ' without amount');
      Continue;
    end;

    // Process valid order
    ProcessOrder(order);
    Inc(orderCount);
  end;

  WriteLn('Processed ', orderCount, ' of ', orders.Len, ' orders');
end;
```

### Pattern 5: Error Result Object

```pascal
type
  TParseResult = record
    Success: boolean;
    ErrorMessage: RawUtf8;
    Data: IDocDict;
  end;

function ParseJsonSafe(const json: RawUtf8): TParseResult;
begin
  result.Success := false;
  result.Data := DocDict(json);

  if result.Data.Len = 0 then
  begin
    result.ErrorMessage := 'Failed to parse JSON or empty object';
    Exit;
  end;

  if not result.Data.Exists('type') then
  begin
    result.ErrorMessage := 'Missing required field: type';
    Exit;
  end;

  result.Success := true;
end;

// Usage
var
  parseResult: TParseResult;
begin
  parseResult := ParseJsonSafe(jsonString);

  if parseResult.Success then
    ProcessData(parseResult.Data)
  else
    WriteLn('Parse error: ', parseResult.ErrorMessage);
end;
```

## Best Practices

### 1. Always Check Parse Results

```pascal
// ✅ GOOD: Check length after parsing
list := DocList(jsonString);
if list.Len = 0 then
begin
  LogError('Parse failed');
  Exit;
end;

// ❌ BAD: Assume parsing always succeeds
list := DocList(jsonString);
for v in list do  // May not execute if parse failed
  Process(v);
```

### 2. Use Exists() Before Accessing

```pascal
// ✅ GOOD: Check key existence
if dict.Exists('optionalField') then
  value := dict.U['optionalField'];

// ❌ BAD: Access without checking
value := dict.U['optionalField'];  // May return ''
```

### 3. Prefer Get() with Defaults

```pascal
// ✅ GOOD: Use Get() with sensible default
timeout := dict.GetDef('timeout', 30);

// ❌ BAD: Manual default handling
if dict.Exists('timeout') then
  timeout := dict.I['timeout']
else
  timeout := 30;
```

### 4. Validate Required Fields

```pascal
// ✅ GOOD: Validate before processing
if not ValidateRequired(dict, ['id', 'name', 'email']) then
begin
  LogError('Validation failed');
  Exit;
end;
Process(dict);

// ❌ BAD: Assume all fields present
id := dict.I['id'];  // May be 0 if missing
```

### 5. Check Bounds for Index Access

```pascal
// ✅ GOOD: Check bounds
if (idx >= 0) and (idx < list.Len) then
  value := list[idx];

// ❌ BAD: Access without bounds check
value := list[idx];  // May return null
```

### 6. Handle nil for Nested Objects

```pascal
// ✅ GOOD: Check for nil
nested := dict.D['nested'];
if nested <> nil then
  value := nested.U['key'];

// ❌ BAD: Assume nested exists
value := dict.D['nested'].U['key'];  // May AV if nested is nil
```

### 7. Log Parse Failures

```pascal
// ✅ GOOD: Log failures for debugging
list := DocList(jsonString);
if list.Len = 0 then
  LogWarning('Parse failed: ' + Copy(jsonString, 1, 100));

// ❌ BAD: Silent failure
list := DocList(jsonString);
// No indication of parse failure
```

## Navigation

- **Previous**: [Chapter 8: JSON Serialization](JSON-08-Serialization)
- **Next**: [Chapter 10: Performance Optimization](JSON-10-Performance)
- **Contents**: [Table of Contents](JSON-Processing-Guide)

---

**Document Information**
- **Chapter**: 9 of 15
- **Last Updated**: 2025-12-24
- **Applies to**: mORMot 2.3+ (version 2.3.13284)
- **Related Units**: `mormot.core.variants`
- **Error Philosophy**: Silent failure, explicit checking required
