# Chapter 11: Memory Management

## Overview

mORMot 2 JSON interfaces use **automatic memory management** through interface reference counting. Understanding memory patterns prevents leaks, excessive copying, and unexpected modifications.

### Key Concepts

- **Interface Reference Counting**: Automatic memory management
- **Weak References**: Shared data structures
- **Deep Copies**: Independent data structures
- **Iterator Behavior**: Objects enumerator reuses instances
- **IDocDicts Memory**: Array reference semantics
- **Lifetime Management**: When objects are freed
- **Common Pitfalls**: Accidental shared state

## Interface Reference Counting

### How It Works

All JSON interfaces (`IDocList`, `IDocDict`) use **interface reference counting**:

```pascal
var
  list1, list2: IDocList;
begin
  list1 := DocList([1, 2, 3]);  // RefCount = 1

  list2 := list1;  // RefCount = 2 (same object)

  // list2 points to SAME data as list1
  list2.Append(4);

  WriteLn(list1.Json);  // [1,2,3,4]
  WriteLn(list2.Json);  // [1,2,3,4]

  list1 := nil;  // RefCount = 1
  list2 := nil;  // RefCount = 0 → Freed
end;
```

**Visual Representation:**
```
┌───────┐
│ list1 │ ────┐
└───────┘     │
              ├──→ [TDocVariantData: RefCount=2]
┌───────┐     │     Values: [1,2,3,4]
│ list2 │ ────┘
└───────┘
```

### Automatic Cleanup

Objects are **automatically freed** when reference count reaches zero:

```pascal
procedure ProcessData;
var
  list: IDocList;
begin
  list := DocList([1, 2, 3]);

  // Use list...

  // No manual cleanup needed!
  // list is automatically freed when out of scope
end;
```

**Comparison with TObject:**
```pascal
// ❌ Manual memory management (TObject)
var
  list: TStringList;
begin
  list := TStringList.Create;
  try
    list.Add('item');
  finally
    list.Free;  // MUST free manually
  end;
end;

// ✅ Automatic memory management (interface)
var
  list: IDocList;
begin
  list := DocList;
  list.Append('item');
  // Automatically freed at end of scope
end;
```

### Reference Lifetime

**Example - Shared Lifetime:**
```pascal
var
  global: IDocList;

procedure LoadData;
var
  local: IDocList;
begin
  local := DocList([1, 2, 3]);

  global := local;  // global now shares same data

  // local goes out of scope, but data NOT freed
  // because global still references it
end;

procedure Main;
begin
  LoadData;

  // Data still alive
  WriteLn(global.Json);  // [1,2,3]

  global := nil;  // NOW data is freed
end;
```

## Weak References vs Deep Copies

### Weak References (Shared Data)

**Created by:**
- Direct assignment: `list2 := list1`
- `DocListFrom(variant)` / `DocDictFrom(variant)`
- `list.Objects` iterator (see below)

**Characteristics:**
```pascal
var
  original, reference: IDocList;
begin
  original := DocList([1, 2, 3]);

  // Weak reference - shares data
  reference := original;

  // Modification affects BOTH
  reference.Append(4);

  WriteLn(original.Json);   // [1,2,3,4] - MODIFIED!
  WriteLn(reference.Json);  // [1,2,3,4]
end;
```

**Visual Representation:**
```
┌──────────┐
│ original │ ────┐
└──────────┘     │
                 ├──→ [Same TDocVariantData]
┌───────────┐    │     Values: [1,2,3,4]
│ reference │ ───┘
└───────────┘
```

**Use Cases for Weak References:**
- ✅ Read-only access
- ✅ Short lifespan
- ✅ Memory-constrained scenarios
- ✅ Performance-critical code (avoid copy overhead)

### Deep Copies (Independent Data)

**Created by:**
- `.Copy` method: `copy := list.Copy`
- `DocListCopy(variant)` / `DocDictCopy(variant)`
- `.Copy` with range: `copy := list.Copy(start, stop)`

**Characteristics:**
```pascal
var
  original, copy: IDocList;
begin
  original := DocList([1, 2, 3]);

  // Deep copy - independent data
  copy := original.Copy;

  // Modification does NOT affect original
  copy.Append(4);

  WriteLn(original.Json);  // [1,2,3] - unchanged
  WriteLn(copy.Json);      // [1,2,3,4]
end;
```

**Visual Representation:**
```
┌──────────┐
│ original │ ───→ [TDocVariantData #1]
└──────────┘      Values: [1,2,3]

┌──────┐
│ copy │ ───→ [TDocVariantData #2]
└──────┘      Values: [1,2,3,4]
```

**Use Cases for Deep Copies:**
- ✅ Modifying data without affecting source
- ✅ Long-lived objects
- ✅ Storing snapshots
- ✅ Parallel processing

### Common Pitfall: Unintended Sharing

**Problem:**
```pascal
var
  original, modified: IDocList;
begin
  original := DocList([1, 2, 3]);

  // ⚠️ WRONG: This is a weak reference!
  modified := original;

  // Modifies original too!
  modified.Append(4);

  WriteLn(original.Json);  // [1,2,3,4] - UNEXPECTED!
end;
```

**Solution:**
```pascal
var
  original, modified: IDocList;
begin
  original := DocList([1, 2, 3]);

  // ✅ CORRECT: Deep copy
  modified := original.Copy;

  // Only modified changes
  modified.Append(4);

  WriteLn(original.Json);  // [1,2,3] - unchanged
  WriteLn(modified.Json);  // [1,2,3,4]
end;
```

## Objects Iterator Memory Behavior

### Weak Reference Reuse

The `.Objects` iterator **reuses a single IDocDict instance** for all iterations:

```pascal
var
  list: IDocList;
  dict: IDocDict;
  saved: array[0..2] of IDocDict;
  i: integer;
begin
  list := DocList('[' +
    '{"id":1,"name":"Alice"},' +
    '{"id":2,"name":"Bob"},' +
    '{"id":3,"name":"Carol"}' +
  ']');

  // ⚠️ WRONG: Saving references
  i := 0;
  for dict in list.Objects do
  begin
    saved[i] := dict;  // Weak reference!
    Inc(i);
  end;

  // All saved references point to LAST object!
  WriteLn(saved[0].Json);  // {"id":3,"name":"Carol"}
  WriteLn(saved[1].Json);  // {"id":3,"name":"Carol"}
  WriteLn(saved[2].Json);  // {"id":3,"name":"Carol"}
end;
```

**Why This Happens:**
```
Iteration 1: dict → [Object 0]
Iteration 2: dict → [Object 1] (SAME dict reference)
Iteration 3: dict → [Object 2] (SAME dict reference)

saved[0], saved[1], saved[2] all point to SAME dict
which now contains data from Object 2
```

**Solution - Use Copy:**
```pascal
var
  list: IDocList;
  dict: IDocDict;
  saved: array[0..2] of IDocDict;
  i: integer;
begin
  list := DocList('[' +
    '{"id":1,"name":"Alice"},' +
    '{"id":2,"name":"Bob"},' +
    '{"id":3,"name":"Carol"}' +
  ']');

  // ✅ CORRECT: Save copies
  i := 0;
  for dict in list.Objects do
  begin
    saved[i] := dict.Copy;  // Independent copy
    Inc(i);
  end;

  // Each saved reference has correct data
  WriteLn(saved[0].Json);  // {"id":1,"name":"Alice"}
  WriteLn(saved[1].Json);  // {"id":2,"name":"Bob"}
  WriteLn(saved[2].Json);  // {"id":3,"name":"Carol"}
end;
```

### Read-Only Iteration

For **read-only access**, `.Objects` is perfect (no copy needed):

```pascal
var
  list: IDocList;
  dict: IDocDict;
  total: currency;
begin
  list := DocList('[' +
    '{"price":10},' +
    '{"price":20},' +
    '{"price":30}' +
  ']');

  // ✅ GOOD: Read-only (no copy needed)
  total := 0;
  for dict in list.Objects do
    total := total + dict.C['price'];

  WriteLn('Total: ', CurrToStr(total));  // 60
end;
```

### Modification Requires Copy

When **modifying** during iteration, **always copy**:

```pascal
var
  list, processed: IDocList;
  order, modified: IDocDict;
begin
  list := DocList('[' +
    '{"id":1,"status":"pending"},' +
    '{"id":2,"status":"pending"}' +
  ']');

  processed := DocList;

  for order in list.Objects do
  begin
    // ✅ CORRECT: Copy before modifying
    modified := order.Copy;
    modified.U['status'] := 'processed';
    modified.F['processedAt'] := NowUtc;

    processed.AppendDoc(modified);
  end;

  WriteLn('Original: ', list.Json);      // Status still "pending"
  WriteLn('Processed: ', processed.Json); // Status "processed"
end;
```

## IDocDicts Memory Behavior

### Array Reference Semantics

`IDocDicts` is a **dynamic array** (`array of IDocDict`):

```pascal
type
  IDocDicts = array of IDocDict;
```

**Each element is an interface** with its own reference count:

```pascal
var
  dicts: IDocDicts;
  dict: IDocDict;
begin
  dicts := DocDictDynArray('[{"id":1},{"id":2}]');

  // Each element is independently reference-counted
  dict := dicts[0];  // RefCount for first object increases

  dict.I['id'] := 999;

  WriteLn(dicts[0].Json);  // {"id":999} - MODIFIED!
end;
```

**Visual Representation:**
```
IDocDicts array:
┌─────┐
│ [0] │ ──→ [TDocVariantData #1] RefCount=1
├─────┤
│ [1] │ ──→ [TDocVariantData #2] RefCount=1
└─────┘

After: dict := dicts[0]

┌─────┐
│ [0] │ ──→ [TDocVariantData #1] RefCount=2
├─────┤                              ↑
│ [1] │ ──→ [TDocVariantData #2]    │
└─────┘                              │
                                     │
                  ┌──────┐           │
                  │ dict │ ──────────┘
                  └──────┘
```

### IDocDicts Iteration

**For-in loop creates weak references:**

```pascal
var
  dicts: IDocDicts;
  dict, modified: IDocDict;
  results: IDocList;
begin
  dicts := DocDictDynArray('[{"price":100},{"price":200}]');

  results := DocList;

  for dict in dicts do
  begin
    // ⚠️ WRONG: Modifies original array!
    dict.I['price'] := dict.I['price'] * 2;

    results.AppendDoc(dict);
  end;

  WriteLn(dicts[0].Json);  // {"price":200} - MODIFIED!
end;
```

**Solution - Copy before modifying:**

```pascal
var
  dicts: IDocDicts;
  dict, modified: IDocDict;
  results: IDocList;
begin
  dicts := DocDictDynArray('[{"price":100},{"price":200}]');

  results := DocList;

  for dict in dicts do
  begin
    // ✅ CORRECT: Copy first
    modified := dict.Copy;
    modified.I['price'] := modified.I['price'] * 2;

    results.AppendDoc(modified);
  end;

  WriteLn(dicts[0].Json);  // {"price":100} - unchanged
  WriteLn(results.D[0].Json);  // {"price":200}
end;
```

## When to Use Copy

### Decision Matrix

| Scenario | Use Copy? | Reason |
|----------|-----------|--------|
| Read-only iteration | ❌ No | No modification, waste of resources |
| Modifying during iteration | ✅ Yes | Avoid affecting source |
| Saving `.Objects` iteration results | ✅ Yes | Iterator reuses reference |
| Building result from IDocDicts | ✅ Yes (if modifying) | Avoid modifying source |
| Passing to function (read-only) | ❌ No | Function won't modify |
| Passing to function (modifies) | ✅ Yes | Protect source data |
| Long-lived storage | ✅ Yes | Independent lifetime |
| Temporary processing | ❌ No | Short-lived, no risk |
| Template pattern | ✅ Yes | Each instance independent |

### Pattern Examples

**Pattern 1: Read-Only (No Copy)**
```pascal
// ✅ GOOD: Read-only, no copy needed
function CalculateTotal(const list: IDocList): currency;
var
  dict: IDocDict;
begin
  result := 0;
  for dict in list.Objects do
    result := result + dict.C['amount'];
end;
```

**Pattern 2: Modify (Copy Required)**
```pascal
// ✅ GOOD: Modifying, copy required
function ApplyDiscount(const list: IDocList; discount: double): IDocList;
var
  item, modified: IDocDict;
begin
  result := DocList;
  for item in list.Objects do
  begin
    modified := item.Copy;  // MUST copy
    modified.F['price'] := item.F['price'] * (1 - discount);
    result.AppendDoc(modified);
  end;
end;
```

**Pattern 3: Conditional Copy**
```pascal
// ✅ GOOD: Copy only when modifying
function ProcessOrders(const orders: IDocList): IDocList;
var
  order, modified: IDocDict;
begin
  result := DocList;
  for order in orders.Objects do
  begin
    if order.U['status'] = 'pending' then
    begin
      modified := order.Copy;  // Copy only modified items
      modified.U['status'] := 'processed';
      result.AppendDoc(modified);
    end
    else
      result.AppendDoc(order);  // Reuse unchanged items
  end;
end;
```

**Pattern 4: Template (Copy Required)**
```pascal
// ✅ GOOD: Template pattern
function CreateUsersFromTemplate(const template: IDocDict;
  names: array of RawUtf8): IDocList;
var
  user: IDocDict;
  name: RawUtf8;
begin
  result := DocList;
  for name in names do
  begin
    user := template.Copy;  // Each user independent
    user.U['name'] := name;
    user.I['id'] := GenerateId;
    result.AppendDoc(user);
  end;
end;
```

## Memory Leak Prevention

### Common Leak Scenarios

**1. Circular References (Rare)**

Interfaces prevent most circular reference issues, but be careful with variant storage:

```pascal
// ⚠️ Potential issue (very rare)
var
  dict1, dict2: IDocDict;
begin
  dict1 := DocDict;
  dict2 := DocDict;

  // Creating circular reference via variants
  dict1.Value['other'] := dict2.AsVariant;
  dict2.Value['other'] := dict1.AsVariant;

  // Usually OK - interface refcounting handles this
  // But avoid if possible
end;
```

**2. Global References**

```pascal
var
  GlobalCache: IDocDict;  // Held for entire program lifetime

// ✅ GOOD: Clear when done
procedure ClearCache;
begin
  GlobalCache := nil;  // Frees data
end;

// ❌ BAD: Never clearing
procedure Initialize;
begin
  GlobalCache := DocDict;
  // Never set to nil - data held forever
end;
```

**3. Exception During Construction**

```pascal
// ✅ GOOD: Automatic cleanup even with exception
procedure ProcessData;
var
  list: IDocList;
begin
  list := DocList;

  try
    list.Append(GetValue);  // May raise exception
    ProcessList(list);
  except
    on E: Exception do
      LogError(E.Message);
  end;

  // list automatically freed, even with exception
end;
```

### Best Practices for Leak Prevention

**1. Avoid Long-Lived Global References:**
```pascal
// ❌ BAD: Global persistent
var
  GlobalData: IDocList;

// ✅ GOOD: Function-scoped
function GetData: IDocList;
begin
  result := DocList;  // Created when needed
end;
```

**2. Clear Large Data Structures:**
```pascal
// ✅ GOOD: Clear when done
procedure ProcessLargeDataset;
var
  data: IDocList;
begin
  data := LoadHugeDataset;
  ProcessData(data);

  data := nil;  // Explicit clear (optional but clear intent)
end;
```

**3. Don't Store Weak References Long-Term:**
```pascal
// ❌ BAD: Storing weak reference from iterator
var
  cached: IDocDict;
begin
  for dict in list.Objects do
    cached := dict;  // Weak reference - unsafe!
end;

// ✅ GOOD: Store copy
var
  cached: IDocDict;
begin
  for dict in list.Objects do
    cached := dict.Copy;  // Independent copy - safe
end;
```

## Memory Usage Patterns

### Pattern: Batch Processing

**Efficient memory pattern for batch processing:**

```pascal
procedure ProcessBatch(const inputJson: RawUtf8);
var
  input, output: IDocList;
  item, processed: IDocDict;
begin
  // Parse input
  input := DocListFromResults(inputJson);

  if input.Len = 0 then Exit;

  // Pre-allocate output capacity (optional optimization)
  output := DocList;

  // Process each item
  for item in input.Objects do
  begin
    if ShouldProcess(item) then
    begin
      processed := item.Copy;
      TransformItem(processed);
      output.AppendDoc(processed);
    end;
  end;

  // Save results
  SaveResults(output.Json);

  // Explicit cleanup (optional - happens automatically)
  input := nil;
  output := nil;
end;
```

### Pattern: Streaming Large Datasets

**Memory-efficient streaming:**

```pascal
procedure ProcessLargeDataset(const filename: string);
const
  BATCH_SIZE = 1000;
var
  json: RawUtf8;
  list: IDocList;
  dict: IDocDict;
  processed: integer;
begin
  json := StringFromFile(filename);
  list := DocList(json);

  processed := 0;

  // Process in batches
  for dict in list.Objects do
  begin
    ProcessRecord(dict);  // Read-only, no copy
    Inc(processed);

    if processed mod BATCH_SIZE = 0 then
    begin
      WriteLn('Processed: ', processed);
      // Optionally checkpoint here
    end;
  end;

  WriteLn('Total processed: ', processed);
end;
```

### Pattern: Memory-Conscious Filtering

**Filter without excessive copying:**

```pascal
function FilterLarge(const list: IDocList;
  const expression: RawUtf8): IDocList;
var
  dict: IDocDict;
begin
  result := DocList;

  // Filter without copying (just weak references)
  for dict in list.Objects do
  begin
    if EvaluateExpression(dict, expression) then
      result.AppendDoc(dict);  // Weak reference, not copy
  end;

  // Only copy if result will be modified later
end;
```

## Best Practices Summary

### ✅ Do

1. **Rely on automatic reference counting:**
   ```pascal
   // No manual Free needed
   list := DocList([1, 2, 3]);
   ```

2. **Copy when modifying during iteration:**
   ```pascal
   modified := dict.Copy;
   modified.U['field'] := 'value';
   ```

3. **Use weak references for read-only:**
   ```pascal
   for dict in list.Objects do
     WriteLn(dict.U['name']);
   ```

4. **Clear global references when done:**
   ```pascal
   GlobalCache := nil;
   ```

5. **Copy when saving iterator results:**
   ```pascal
   saved := dict.Copy;
   ```

### ❌ Don't

1. **Don't modify weak references:**
   ```pascal
   // ❌ BAD
   dict.U['field'] := 'value';  // Modifies source!
   ```

2. **Don't save iterator references:**
   ```pascal
   // ❌ BAD
   for dict in list.Objects do
     array[i] := dict;  // Weak reference!
   ```

3. **Don't copy for read-only:**
   ```pascal
   // ❌ BAD
   copy := dict.Copy;
   WriteLn(copy.U['name']);  // Waste!
   ```

4. **Don't hold circular references:**
   ```pascal
   // ❌ BAD (rare issue)
   dict1.Value['ref'] := dict2.AsVariant;
   dict2.Value['ref'] := dict1.AsVariant;
   ```

5. **Don't assume independence:**
   ```pascal
   // ❌ BAD
   copy := original;  // Weak reference, not copy!
   ```

## Navigation

- **Previous**: [Chapter 10: Performance Optimization](JSON-10-Performance)
- **Next**: [Chapter 12: API Reference](JSON-12-API-Reference)
- **Contents**: [Table of Contents](JSON-Processing-Guide)

---

**Document Information**
- **Chapter**: 11 of 15
- **Last Updated**: 2025-12-24
- **Applies to**: mORMot 2.3+ (version 2.3.13284)
- **Related Units**: `mormot.core.variants`
- **Memory Model**: Automatic reference counting
