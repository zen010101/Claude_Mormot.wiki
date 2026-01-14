# Chapter 13: Frequently Asked Questions (FAQ)

## Overview

This chapter answers common questions about mORMot 2 JSON interfaces, covering design decisions, troubleshooting, and best practices.

### Question Categories

- **Interface Selection**: Which interface to use when
- **ORM Integration**: Parser choices and optimization
- **Performance**: Speed and memory concerns
- **Memory Management**: Reference counting and leaks
- **Error Handling**: Parse failures and debugging
- **Migration**: From TDocVariant and other approaches

## Interface Selection

### Q1: IDocList vs TDocVariant - Which should I use?

**Answer**: Use **IDocList/IDocDict** for new code. Use **TDocVariant** only for legacy compatibility.

**Why IDocList/IDocDict are better:**

| Feature | IDocList/IDocDict | TDocVariant |
|---------|------------------|-------------|
| Memory management | Automatic (interface) | Manual (try/finally) |
| Syntax | Python-like, clean | Variant-based, verbose |
| Type safety | Typed accessors (.I, .U) | Variant only |
| Methods | Rich API (Filter, Sort) | Limited operations |
| Learning curve | Easier | Steeper |

**Example Comparison:**

```pascal
// ❌ TDocVariant (old way)
var
  doc: TDocVariantData;
  list: variant;
  i: integer;
begin
  doc.InitJSON(jsonString);
  list := doc.A['items'];

  for i := 0 to TDocVariantData(list).Count - 1 do
    WriteLn(TDocVariantData(list).Values[i]);
end;

// ✅ IDocList (new way)
var
  doc: IDocDict;
  list: IDocList;
  item: variant;
begin
  doc := DocDict(jsonString);
  list := doc.L['items'];

  for item in list do
    WriteLn(item);
end;
```

**Migration Path:**

```pascal
// Convert TDocVariant to IDocDict
var
  oldDoc: TDocVariantData;
  newDoc: IDocDict;
begin
  oldDoc.InitJSON(jsonString);

  // Convert to interface
  newDoc := DocDictFrom(variant(oldDoc));

  // Now use interface API
  WriteLn(newDoc.U['name']);
end;
```

**When to use TDocVariant:**
- ✅ Legacy code maintenance
- ✅ Need direct variant manipulation
- ❌ **Not recommended for new projects**

### Q2: When should I use IDocDicts instead of IDocList?

**Answer**: Use **IDocDicts** when you need a **native Pascal array** of objects, not a JSON list.

**IDocList use cases:**
- JSON array parsing/building
- Iteration with IDocList methods
- Serialization back to JSON
- Python-like list operations

**IDocDicts use cases:**
- Building array of objects in memory
- Integration with non-JSON APIs
- Type-safe array manipulation
- When you need `High()`, `Length()`

**Example - When IDocDicts is appropriate:**

```pascal
function LoadConfigSections: IDocDicts;
var
  sections: IDocDicts;
  i: integer;
begin
  // Building array of config sections
  SetLength(sections, 3);

  sections[0] := DocDict(['name', 'server', 'enabled', true]);
  sections[1] := DocDict(['name', 'database', 'enabled', true]);
  sections[2] := DocDict(['name', 'cache', 'enabled', false]);

  result := sections;
end;

// Process with array operations
var
  sections: IDocDicts;
  i: integer;
begin
  sections := LoadConfigSections;

  // Can use array operations
  for i := 0 to High(sections) do
    WriteLn(sections[i].U['name']);

  // Can access by index
  WriteLn('Total sections: ', Length(sections));
end;
```

**Example - When IDocList is appropriate:**

```pascal
// Parse JSON array from API
var
  users: IDocList;
  user: IDocDict;
begin
  users := DocList(apiResponse);

  // Use IDocList operations
  users.SortByKeyValue('name');

  for user in users.Objects do
    WriteLn(user.U['name']);

  // Serialize back
  SendResponse(users.Json);
end;
```

**Conversion between them:**

```pascal
// IDocDicts → IDocList
var
  dicts: IDocDicts;
  list: IDocList;
begin
  list := DocListFrom(dicts);
  WriteLn(list.Json);  // Can serialize now
end;

// IDocList → IDocDicts
var
  list: IDocList;
  dicts: IDocDicts;
begin
  list := DocList('[{"id":1},{"id":2}]');
  dicts := list.ObjectsDicts;

  // Now have native array
  WriteLn('Count: ', Length(dicts));
end;
```

### Q3: Should I use DocList() or DocListFrom()?

**Answer**: Depends on source:
- **DocList(json)**: Parse JSON string
- **DocListFrom(variant)**: Wrap existing variant (weak reference)
- **DocListCopy(variant)**: Deep copy from variant

**Decision Matrix:**

| Source | Function | Creates Copy? |
|--------|----------|---------------|
| JSON string | `DocList(json)` | N/A (parsing) |
| Existing variant (read-only) | `DocListFrom(variant)` | No (shared) |
| Existing variant (modify) | `DocListCopy(variant)` | Yes (independent) |
| ORM results | `DocListFromResults(json)` | N/A (optimized parse) |

**Examples:**

```pascal
// Parse JSON string
list := DocList('[1,2,3]');

// Wrap existing variant (shared data)
var
  v: variant;
  list: IDocList;
begin
  v := _JsonFast('[1,2,3]');
  list := DocListFrom(v);

  list.Append(4);
  WriteLn(v);  // [1,2,3,4] - MODIFIED!
end;

// Deep copy from variant
var
  v: variant;
  list: IDocList;
begin
  v := _JsonFast('[1,2,3]');
  list := DocListCopy(v);

  list.Append(4);
  WriteLn(v);  // [1,2,3] - unchanged
end;
```

## ORM Integration

### Q4: When should I use DocListFromResults vs DocList for ORM?

**Answer**: **Always use DocListFromResults** for ORM query results. It's 2-3x faster and uses 30-40% less memory.

**Performance Comparison:**

| Parser | Speed | Memory | Use Case |
|--------|-------|--------|----------|
| `DocList(ormJson)` | Slower | More | ❌ Don't use for ORM |
| `DocListFromResults(ormJson)` | 2-3x faster | 30% less | ✅ ORM results |
| `DocList(standardJson)` | Standard | Standard | ✅ Non-ORM JSON |

**Why DocListFromResults is faster:**

```
Standard format (inefficient):
[
  {"id":1,"name":"Alice","age":25},
  {"id":2,"name":"Bob","age":30}
]
→ Field names repeated 2 times

ORM format (optimized):
{
  "fieldCount": 3,
  "values": ["id","name","age", 1,"Alice",25, 2,"Bob",30]
}
→ Field names stored once, shared by all records
```

**Correct Usage:**

```pascal
// ✅ CORRECT: Use DocListFromResults for ORM
users := DocListFromResults(
  orm.RetrieveListJson(TUser, 'active=?', [true])
);

// ❌ WRONG: Using DocList for ORM (2-3x slower!)
users := DocList(
  orm.RetrieveListJson(TUser, 'active=?', [true])
);

// ✅ CORRECT: Use DocList for non-ORM JSON
apiData := DocList(httpResponse);
```

**How to detect ORM format:**

```pascal
// ORM format has "fieldCount" and "values" keys
function IsOrmFormat(const json: RawUtf8): boolean;
var
  test: IDocDict;
begin
  test := DocDict(json);
  result := test.Exists('fieldCount') and test.Exists('values');
end;
```

### Q5: Should I use DocListFromResults or DocDictDynArray?

**Answer**: Choose based on whether you need IDocList operations or native array.

**DocListFromResults:**
- Returns **IDocList**
- Full list API (Sort, Filter, etc.)
- Easy serialization
- Python-like iteration

**DocDictDynArray:**
- Returns **IDocDicts** (native array)
- Array operations (Length, High)
- Index-based access
- No built-in serialization

**Recommendation:**

```pascal
// ✅ Use DocListFromResults (most common)
users := DocListFromResults(
  orm.RetrieveListJson(TUser, '', [])
);

// Rich operations
users.SortByKeyValue('name');
filtered := users.Filter('age>', 25);
WriteLn(users.Json);  // Easy serialization

// ✅ Use DocDictDynArray only if you need array operations
var
  userArray: IDocDicts;
  i: integer;
begin
  userArray := DocDictDynArray(
    orm.RetrieveListJson(TUser, '', []),
    mDefault,
    true  // jsonfromresults = true
  );

  // Array operations
  for i := 0 to High(userArray) do
    Process(userArray[i]);
end;
```

**Key Parameter:**

```pascal
// CRITICAL: Set jsonfromresults=true for ORM format
dicts := DocDictDynArray(
  ormJson,
  mDefault,
  true  // ← MUST be true for ORM results!
);

// For standard JSON, use false
dicts := DocDictDynArray(
  standardJson,
  mDefault,
  false  // Standard JSON format
);
```

## Performance

### Q6: How do I optimize JSON parsing performance?

**Answer**: Follow these optimization strategies:

**1. Use Correct Parser:**

```pascal
// ✅ Fastest: Use DocListFromResults for ORM
users := DocListFromResults(ormJson);  // 2-3x faster

// ✅ Good: Use mFastFloat for non-financial
data := DocList(json, mFastFloat);  // Fastest model

// ❌ Slow: Wrong parser for ORM
users := DocList(ormJson);  // 2-3x slower!
```

**2. Choose Right Model:**

```pascal
// Financial data (precise decimals)
prices := DocList(json, mDefault);  // currency type

// Scientific data (speed priority)
measurements := DocList(json, mFastFloat);  // double type

// General purpose
data := DocList(json, mFast);  // balanced
```

**3. Use Typed Accessors:**

```pascal
// ✅ Fast: Typed accessors (2.5x faster)
id := dict.I['id'];
name := dict.U['name'];
price := dict.F['price'];

// ❌ Slow: Variant access
id := dict['id'];
name := dict['name'];
price := dict['price'];
```

**4. Sort Large Dicts:**

```pascal
// Large dict with many lookups
config := DocDict(configJson);

if config.Len > 100 then
  config.Sort;  // O(log n) lookup instead of O(n)

// Now lookups are 30-40x faster
for i := 1 to 1000 do
  value := config.U['key' + IntToStr(i)];
```

**5. Minimize Copies:**

```pascal
// ✅ Good: Copy only when modifying
for dict in list.Objects do
begin
  if NeedsModification(dict) then
  begin
    modified := dict.Copy;
    Modify(modified);
  end;
end;

// ❌ Bad: Always copying
for dict in list.Objects do
begin
  modified := dict.Copy;  // Wasteful if not modified
  if NeedsModification(modified) then
    Modify(modified);
end;
```

**Performance Summary:**

| Optimization | Speedup | When to Apply |
|-------------|---------|---------------|
| DocListFromResults | 2-3x | ORM queries |
| mFastFloat vs mDefault | 1.4x | Non-financial data |
| Typed accessors | 2.5x | All code |
| Sorted dict lookup | 30-40x | Large dicts, many lookups |
| Avoid unnecessary copies | 5-10x | Large datasets |

### Q7: How much memory do IDocList/IDocDict use?

**Answer**: Memory usage depends on data size and structure. Here are typical patterns:

**Memory Overhead:**

```pascal
// Empty instances (minimal overhead)
list := DocList;  // ~100 bytes overhead
dict := DocDict;  // ~100 bytes overhead

// Data memory = JSON size × 1.5-2x (approximate)
// 1MB JSON → 1.5-2MB memory (includes parsed structure)
```

**Comparison:**

| Scenario | Memory | Notes |
|----------|--------|-------|
| Raw JSON string | 1.0x | Baseline |
| TDocVariant | 1.8x | Parsed structure |
| IDocList/IDocDict | 1.5x | More efficient than TDocVariant |
| DocListFromResults | 1.2x | Most efficient (shared field names) |

**Memory-Efficient Patterns:**

```pascal
// ✅ Good: Process in place (no copies)
total := 0;
for dict in list.Objects do
  total := total + dict.C['amount'];

// ✅ Good: Filter without copying
filtered := list.Filter('age>', 25);  // Weak references

// ❌ Bad: Unnecessary copying
for dict in list.Objects do
begin
  copy := dict.Copy;  // Wasteful for read-only
  total := total + copy.C['amount'];
end;
```

**Large Dataset Handling:**

```pascal
// For very large datasets, process in batches
procedure ProcessLargeDataset(const filename: string);
const
  BATCH_SIZE = 1000;
var
  allData: IDocList;
  batch: IDocList;
  i, batchCount: integer;
begin
  allData := DocListFromResults(LoadFile(filename));

  batchCount := (allData.Len + BATCH_SIZE - 1) div BATCH_SIZE;

  for i := 0 to batchCount - 1 do
  begin
    // Process batch
    batch := allData.Copy(
      i * BATCH_SIZE,
      Min((i + 1) * BATCH_SIZE, allData.Len)
    );

    ProcessBatch(batch);

    // batch freed automatically here
  end;
end;
```

## Memory Management

### Q8: Do I need to free IDocList/IDocDict?

**Answer**: **No!** They use automatic interface reference counting. Never call `.Free()`.

**Automatic Memory Management:**

```pascal
// ✅ CORRECT: No manual cleanup
procedure ProcessData;
var
  list: IDocList;
  dict: IDocDict;
begin
  list := DocList('[1,2,3]');
  dict := DocDict('{"name":"test"}');

  // Use them...

  // Automatically freed when out of scope
end;

// ❌ WRONG: Never do this
var
  list: IDocList;
begin
  list := DocList('[1,2,3]');
  // list.Free;  // ERROR: Interfaces don't have Free!
end;
```

**Reference Counting:**

```pascal
var
  list1, list2: IDocList;
begin
  list1 := DocList([1, 2, 3]);  // RefCount = 1

  list2 := list1;  // RefCount = 2 (same data)

  list1 := nil;  // RefCount = 1

  list2 := nil;  // RefCount = 0 → Freed automatically
end;
```

**Explicit Clearing (optional):**

```pascal
// You can explicitly set to nil, but it's optional
var
  largeData: IDocList;
begin
  largeData := LoadHugeDataset;

  ProcessData(largeData);

  largeData := nil;  // Clear early (optional)

  // Do other work...
end;
```

### Q9: Why is my code modifying the original data unexpectedly?

**Answer**: You're using **weak references** instead of **deep copies**. Always copy when modifying.

**Problem - Weak Reference:**

```pascal
// ❌ PROBLEM: Weak reference modifies original
var
  original, modified: IDocList;
begin
  original := DocList([1, 2, 3]);

  modified := original;  // Weak reference!
  modified.Append(4);

  WriteLn(original.Json);  // [1,2,3,4] - MODIFIED!
end;
```

**Solution - Deep Copy:**

```pascal
// ✅ SOLUTION: Deep copy
var
  original, modified: IDocList;
begin
  original := DocList([1, 2, 3]);

  modified := original.Copy;  // Deep copy
  modified.Append(4);

  WriteLn(original.Json);  // [1,2,3] - unchanged
  WriteLn(modified.Json);  // [1,2,3,4]
end;
```

**Common Mistake - Iterator:**

```pascal
// ❌ PROBLEM: Saving weak references
var
  list: IDocList;
  dict: IDocDict;
  saved: array[0..2] of IDocDict;
  i: integer;
begin
  list := DocList('[{"id":1},{"id":2},{"id":3}]');

  i := 0;
  for dict in list.Objects do
  begin
    saved[i] := dict;  // Weak reference!
    Inc(i);
  end;

  // All saved references point to LAST object!
  WriteLn(saved[0].Json);  // {"id":3}
  WriteLn(saved[1].Json);  // {"id":3}
  WriteLn(saved[2].Json);  // {"id":3}
end;

// ✅ SOLUTION: Save copies
i := 0;
for dict in list.Objects do
begin
  saved[i] := dict.Copy;  // Independent copy
  Inc(i);
end;
```

**Rule of Thumb:**

- **Read-only**: No copy needed
- **Modifying**: Always copy first
- **Saving for later**: Always copy

### Q10: How do I avoid memory leaks?

**Answer**: Interface reference counting prevents most leaks automatically. Follow these practices:

**✅ Good Practices:**

```pascal
// 1. Use local variables (automatic cleanup)
procedure ProcessData;
var
  list: IDocList;
begin
  list := DocList(jsonData);
  // Automatically freed
end;

// 2. Clear global references when done
var
  GlobalCache: IDocDict;

procedure ClearCache;
begin
  GlobalCache := nil;  // Free memory
end;

// 3. Avoid circular references
// Rare issue, but be aware
var
  dict1, dict2: IDocDict;
begin
  dict1 := DocDict;
  dict2 := DocDict;

  // Avoid this pattern if possible
  dict1.Value['other'] := dict2.AsVariant;
  dict2.Value['other'] := dict1.AsVariant;
end;
```

**❌ Potential Leak Scenarios:**

```pascal
// 1. Long-lived global references
var
  GlobalData: IDocList;  // Held forever if never cleared

// 2. Storing in TObject without cleanup
type
  TMyClass = class
    FData: IDocDict;  // OK - freed with object
  end;

// 3. Accumulating references in loop
var
  allData: array of IDocList;
begin
  SetLength(allData, 1000);
  for i := 0 to 999 do
    allData[i] := LoadData(i);  // 1000 lists in memory!

  // Process in batches instead
end;
```

## Error Handling

### Q11: Why does DocList() return empty instead of raising an exception?

**Answer**: mORMot uses **silent failure** pattern. Always check `Len` after parsing.

**Design Philosophy:**

```pascal
// Parse failures return empty, not nil or exception
list := DocList('invalid json');
WriteLn('Is nil: ', list = nil);  // False
WriteLn('Length: ', list.Len);    // 0
WriteLn('JSON: ', list.Json);     // []
```

**Why Silent Failure:**

1. **Performance**: No exception overhead
2. **Predictability**: Consistent behavior
3. **Flow Control**: Explicit checking
4. **Logging**: You control error handling

**Correct Pattern:**

```pascal
// ✅ GOOD: Always check length
function ParseData(const json: RawUtf8): IDocList;
begin
  result := DocList(json);

  if result.Len = 0 then
  begin
    LogError('Parse failed: ' + Copy(json, 1, 100));
    // Handle error appropriately
  end;
end;

// ❌ BAD: Assuming parse success
function ParseData(const json: RawUtf8): IDocList;
begin
  result := DocList(json);
  // No error checking!
end;
```

**Validation Helper:**

```pascal
function ParseAndValidate(const json: RawUtf8;
  out data: IDocDict; out error: RawUtf8): boolean;
begin
  result := false;
  data := DocDict(json);

  if data.Len = 0 then
  begin
    error := 'Invalid JSON format';
    Exit;
  end;

  // Additional validation...
  if not data.Exists('requiredField') then
  begin
    error := 'Missing required field';
    Exit;
  end;

  result := true;
end;
```

### Q12: How do I debug JSON parsing issues?

**Answer**: Use these debugging strategies:

**1. Check Parse Result:**

```pascal
var
  list: IDocList;
  json: RawUtf8;
begin
  json := GetJsonData;
  list := DocList(json);

  // Debug: Check if parse succeeded
  WriteLn('Input length: ', Length(json));
  WriteLn('Parsed length: ', list.Len);

  if list.Len = 0 then
  begin
    WriteLn('Parse failed!');
    WriteLn('First 200 chars: ', Copy(json, 1, 200));
  end;
end;
```

**2. Validate JSON Format:**

```pascal
uses
  mormot.core.json;

function IsValidJson(const json: RawUtf8): boolean;
var
  P: PUtf8Char;
begin
  P := pointer(json);
  result := (P <> nil) and (GetJsonField(P, P, nil, nil) <> nil);
end;

// Usage
if not IsValidJson(jsonString) then
  WriteLn('Invalid JSON syntax');
```

**3. Pretty-Print for Inspection:**

```pascal
// Format for human inspection
var
  list: IDocList;
begin
  list := DocList(jsonString);

  if list.Len > 0 then
    WriteLn(list.ToJson(jsonHumanReadable))
  else
    WriteLn('Parse failed or empty');
end;
```

**4. Log Parse Failures:**

```pascal
function ParseWithLogging(const json: RawUtf8;
  const source: RawUtf8): IDocDict;
begin
  result := DocDict(json);

  if result.Len = 0 then
  begin
    LogError(Format(
      'JSON parse failed - Source: %s, Length: %d, Preview: %s',
      [source, Length(json), Copy(json, 1, 100)]
    ));
  end;
end;
```

**5. Check Type Mismatches:**

```pascal
var
  list: IDocList;
  dict: IDocDict;
begin
  // Passing object JSON to DocList
  list := DocList('{"key":"value"}');
  WriteLn('List length: ', list.Len);  // 0 (wrong type)

  // Correct: Use DocDict for objects
  dict := DocDict('{"key":"value"}');
  WriteLn('Dict length: ', dict.Len);  // 1
end;
```

## Migration

### Q13: How do I migrate from TDocVariant to IDocList/IDocDict?

**Answer**: Use conversion functions and update syntax patterns.

**Quick Conversion:**

```pascal
// OLD: TDocVariant
var
  doc: TDocVariantData;
begin
  doc.InitJSON(jsonString);
  WriteLn(doc.U['name']);
end;

// NEW: IDocDict
var
  doc: IDocDict;
begin
  doc := DocDict(jsonString);
  WriteLn(doc.U['name']);
end;
```

**Runtime Conversion:**

```pascal
// Convert existing TDocVariant to interface
var
  oldDoc: TDocVariantData;
  newDoc: IDocDict;
begin
  oldDoc.InitJSON(jsonString);

  // Wrap as interface (weak reference)
  newDoc := DocDictFrom(variant(oldDoc));

  // Or deep copy
  newDoc := DocDictCopy(variant(oldDoc));
end;
```

**Common Pattern Migrations:**

```pascal
// Pattern 1: Array iteration
// OLD
var
  doc: TDocVariantData;
  arr: variant;
  i: integer;
begin
  doc.InitJSON(jsonString);
  arr := doc.A['items'];
  for i := 0 to TDocVariantData(arr).Count - 1 do
    WriteLn(TDocVariantData(arr).Values[i]);
end;

// NEW
var
  doc: IDocDict;
  items: IDocList;
  item: variant;
begin
  doc := DocDict(jsonString);
  items := doc.L['items'];
  for item in items do
    WriteLn(item);
end;

// Pattern 2: Building JSON
// OLD
var
  doc: TDocVariantData;
begin
  doc.Init;
  doc.AddValue('name', 'test');
  doc.AddValue('value', 123);
  WriteLn(doc.ToJson);
end;

// NEW
var
  doc: IDocDict;
begin
  doc := DocDict([
    'name', 'test',
    'value', 123
  ]);
  WriteLn(doc.Json);
end;
```

### Q14: Can I mix IDocDict with TDocVariant in the same code?

**Answer**: Yes, but convert at boundaries. Don't mix in same function.

**Boundary Conversion:**

```pascal
// Function A uses IDocDict
function BuildData: IDocDict;
begin
  result := DocDict([
    'name', 'test',
    'value', 123
  ]);
end;

// Function B expects TDocVariant
procedure ProcessData(const doc: variant);
var
  dv: TDocVariantData absolute doc;
begin
  WriteLn(dv.U['name']);
end;

// Convert at boundary
var
  data: IDocDict;
begin
  data := BuildData;

  // Convert to variant for legacy function
  ProcessData(data.AsVariant);
end;
```

**Gradual Migration Strategy:**

1. **Phase 1**: New code uses IDocDict/IDocList
2. **Phase 2**: Convert high-traffic functions
3. **Phase 3**: Migrate remaining TDocVariant code
4. **Keep**: Low-touch legacy code

## Best Practices

### Q15: What are the most important best practices?

**Answer**: Follow these critical practices:

**1. Use DocListFromResults for ORM (2-3x faster):**

```pascal
// ✅ Always use for ORM
users := DocListFromResults(orm.RetrieveListJson(TUser, '', []));
```

**2. Use typed accessors (2.5x faster):**

```pascal
// ✅ Fast typed access
id := dict.I['id'];
name := dict.U['name'];
```

**3. Always validate parse results:**

```pascal
// ✅ Check before use
list := DocList(json);
if list.Len = 0 then
  Exit;  // Handle error
```

**4. Copy when modifying:**

```pascal
// ✅ Copy before modifying
for dict in list.Objects do
begin
  modified := dict.Copy;
  modified.U['status'] := 'processed';
  results.AppendDoc(modified);
end;
```

**5. Choose right model:**

```pascal
// ✅ mDefault for money
prices := DocList(json, mDefault);

// ✅ mFastFloat for speed
data := DocList(json, mFastFloat);
```

**6. Sort large dicts:**

```pascal
// ✅ Sort for many lookups
if config.Len > 100 then
  config.Sort;
```

**7. Use compact JSON in production:**

```pascal
// ✅ Compact for APIs
response := data.Json;

// ✅ Formatted for interactive debug display
WriteLn(data.ToJson(jsonHumanReadable));

// ✅ Single-line for log files (grep-friendly)
LogToFile(data.ToJson(jsonUnquotedPropNameCompact));
```

**8. Check for nil nested objects:**

```pascal
// ✅ Check before accessing
nested := dict.D['nested'];
if nested <> nil then
  value := nested.U['key'];
```

**9. Handle errors explicitly:**

```pascal
// ✅ Try/except for safety
try
  result := ProcessData(data);
except
  on E: Exception do
    LogError(E.Message);
end;
```

**10. Profile before optimizing:**

```pascal
// ✅ Measure actual performance
start := GetTickCount64;
ProcessData;
elapsed := GetTickCount64 - start;
WriteLn('Elapsed: ', elapsed, 'ms');
```

---

### Q16: Should I use IDocDict/IDocList in SOA service methods?

**Answer**: **No, prefer RawJson with JsonEncode()** for SOA service interface methods.

**Recommendation from mORMot author:**
> "I would not use IDocDict/IDocList for generating JSON anyway for any SOA service.
> But return a RawJson and use JsonEncode()."

**Comparison:**

| Approach                      | For SOA Services   | For Other Code         |
|-------------------------------|--------------------|------------------------|
| `RawJson` + `JsonEncode()`    | Recommended        | Good for simple JSON   |
| `IDocDict`/`IDocList`         | Not recommended    | Recommended            |

**Example - SOA Service Method:**

```pascal
type
  IOrderService = interface(IInvokable)
    function GetOrder(id: Int64): RawJson;
  end;

  TOrderService = class(TInterfacedObject, IOrderService)
    function GetOrder(id: Int64): RawJson;
  end;

function TOrderService.GetOrder(id: Int64): RawJson;
begin
  // CORRECT: Use JsonEncode for SOA
  result := JsonEncode([
    'id', id,
    'status', 'completed',
    'items', '[',
      '{', 'sku', 'ABC123', 'qty', 2, '}',
      '{', 'sku', 'XYZ789', 'qty', 1, '}',
    ']'
  ]);
end;
```

**When IDocDict IS appropriate:**

```pascal
// Parsing incoming service parameters - this is fine
function TOrderService.UpdateOrder(const orderJson: RawJson): boolean;
var
  order: IDocDict;
begin
  order := DocDict(orderJson);  // Parsing is appropriate
  // Process order...
end;
```

**Key Points:**
- SOA methods should return `RawJson`, not build with `IDocDict`
- `JsonEncode()` is faster for direct JSON generation
- Use `IDocDict/IDocList` for parsing, not serialization in services
- `JsonEncode()` supports nested structure delimiters (`{`, `}`, `[`, `]`)

See [Chapter 3: SOA Service Considerations](JSON-03-Creating-Instances#soa-service-considerations) for more details.

---

### Q17: Can I use '{' '}' '[' ']' delimiters in DocDict/DocList?

**Answer**: **Yes, since mORMot 2.4!** The delimiter syntax now works in both `DocDict()` and `DocList()` factory functions, not just `JsonEncode()`.

**What Changed:**

| Version     | JsonEncode()       | DocDict()/DocList() |
|-------------|--------------------|---------------------|
| mORMot 2.3  | Supported          | NOT supported       |
| mORMot 2.4+ | Supported          | Supported           |

**Example - Nested Objects with Delimiters:**

```pascal
// mORMot 2.4+: All three approaches work
var
  dict: IDocDict;
begin
  // Approach 1: Delimiter syntax (NEW in 2.4 for DocDict)
  dict := DocDict([
    'user', '{',
      'name', 'John',
      'age', 30,
    '}',
    'roles', '[',
      'admin',
      'user',
    ']'
  ]);

  // Approach 2: Using .AsVariant
  dict := DocDict([
    'user', DocDict(['name', 'John', 'age', 30]).AsVariant,
    'roles', DocList(['admin', 'user']).AsVariant
  ]);

  // Approach 3: Direct IDocDict/IDocList parameters (also works in 2.4)
  dict := DocDict([
    'user', DocDict(['name', 'John', 'age', 30]),
    'roles', DocList(['admin', 'user'])
  ]);
end;
```

**Result (all approaches):**
```json
{"user":{"name":"John","age":30},"roles":["admin","user"]}
```

**Key Points:**
- Delimiter syntax uses `'{'`, `'}'`, `'['`, `']'` as **separate string elements**
- Works for nested objects and arrays at any depth
- Equivalent functionality to `JsonEncode()` delimiters
- All three approaches produce identical JSON output

**When to Use Each Approach:**

| Approach           | Best For                                      |
|--------------------|-----------------------------------------------|
| Delimiter syntax   | Inline nested structure definition            |
| `.AsVariant`       | Reusing pre-built IDocDict/IDocList instances |
| Direct parameters  | Clean code when you have interface references |

See [Chapter 3: Creating Nested Structures](JSON-03-Creating-Instances#creating-nested-structures) for detailed examples.

## Navigation

- **Previous**: [Chapter 12: Practical Examples](JSON-12-Examples)
- **Next**: [Chapter 14: Appendix](JSON-14-Appendix)
- **Contents**: [Table of Contents](JSON-Processing-Guide)

---

**Document Information**
- **Chapter**: 13 of 14
- **Last Updated**: 2025-01-14
- **Applies to**: mORMot 2.4+ (version 2.4.13376)
- **Questions Answered**: 17 common developer questions
- **Topics**: Interface selection, ORM, performance, memory, errors, migration
