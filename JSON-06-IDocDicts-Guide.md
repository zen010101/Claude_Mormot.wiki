# Chapter 6: IDocDicts Guide

## Overview

`IDocDicts` is a dynamic array type for handling collections of JSON objects. It's commonly used for ORM query results, REST API responses, and batch data processing.

```pascal
type
  /// Dynamic array of IDocDict interface instances
  IDocDicts = array of IDocDict;
```

### Key Characteristics

- **Type**: Dynamic array of `IDocDict`
- **Storage**: Holds all objects in memory
- **Access**: Array-based (indexed, for-in)
- **Use Case**: Store and manipulate collections

### Common Sources

- **ORM Query Results**: Multiple database records
- **REST API Responses**: Arrays of entities (`[{...}, {...}]`)
- **Batch Processing**: Collections requiring transformation
- **Data Export**: Filtering and formatting multiple records

## Type Definition & Use Cases

### When to Use IDocDicts

**✅ Use IDocDicts when:**
- Processing ORM query results
- Need to store collection for later processing
- Want array operations (index access, Length)
- Integrating with existing array-based code
- Need to pass collection to functions

**❌ Don't use IDocDicts when:**
- Only need read-only iteration (use `IDocList.Objects` instead)
- Memory constrained (use `IDocList.Objects` for streaming)
- Don't need to store collection

### IDocDicts vs IDocList.Objects

| Aspect | IDocDicts | IDocList.Objects |
|--------|-----------|------------------|
| **Type** | `array of IDocDict` | Iterator (TDocObjectEnumerator) |
| **Storage** | Holds all objects in memory | Reuses single IDocDict instance |
| **Modification** | Can modify array freely | Modifications affect original list |
| **Use Case** | Store/manipulate collection | Read-only iteration |
| **Memory** | Higher (copies all) | Lower (weak references) |
| **Performance** | Fast random access | Fast sequential access |

**Comparison Example:**
```pascal
var
  list: IDocList;
  dicts: IDocDicts;
  dict: IDocDict;
  i: integer;
begin
  list := DocList('[{"id":1},{"id":2},{"id":3}]');

  // Method 1: IDocDicts (stores all)
  dicts := list.ObjectsDicts;
  WriteLn('Array length: ', Length(dicts));
  WriteLn('First: ', dicts[0].Json);
  WriteLn('Last: ', dicts[High(dicts)].Json);

  // Method 2: IDocList.Objects (streaming)
  for dict in list.Objects do
    WriteLn(dict.Json);
end;
```

## Creating IDocDicts

### Method 1: DocDictDynArray Function

The primary way to create IDocDicts from JSON:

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
begin
  // Standard JSON array
  dicts := DocDictDynArray('[' +
    '{"id":1,"name":"Alice","age":25},' +
    '{"id":2,"name":"Bob","age":30}' +
  ']');

  WriteLn('Count: ', Length(dicts));  // 2

  // From ORM results (optimized format)
  dicts := DocDictDynArray(
    orm.RetrieveListJson(TUser, '', []),
    mDefault,
    true  // jsonfromresults=true for ORM format
  );
end;
```

**Return Behavior:**
- **Invalid JSON**: Returns `nil` or empty array
- **Non-object elements**: Silently filtered out
- **Empty array**: `Length(result) = 0`
- **Success check**: `if Length(dicts) > 0 then`

**Error Handling Example:**
```pascal
var
  dicts: IDocDicts;
begin
  // Invalid JSON
  dicts := DocDictDynArray('invalid json');
  WriteLn('Length: ', Length(dicts));  // 0

  // Mixed array (non-objects filtered)
  dicts := DocDictDynArray('[1, "text", {"id":1}, true, {"id":2}]');
  WriteLn('Length: ', Length(dicts));  // 2 (only objects)

  // Check parsing success
  dicts := DocDictDynArray(jsonString);
  if Length(dicts) = 0 then
  begin
    WriteLn('No objects found or parse failed');
    Exit;
  end;
end;
```

### Method 2: list.ObjectsDicts Property

Extract IDocDict objects from an IDocList:

```pascal
property ObjectsDicts: IDocDicts;
```

**Example:**
```pascal
var
  list: IDocList;
  dicts: IDocDicts;
begin
  // Parse mixed array
  list := DocList('[{"id":1}, "text", 123, {"id":2}, true]');

  // Extract only objects
  dicts := list.ObjectsDicts;

  WriteLn('Extracted: ', Length(dicts));  // 2
  WriteLn(dicts[0].Json);  // {"id":1}
  WriteLn(dicts[1].Json);  // {"id":2}
end;
```

**Note:** Non-object elements are automatically filtered out.

## Iteration Patterns

### For-In Loop (Recommended)

The most readable and efficient way to iterate:

```pascal
var
  dicts: IDocDicts;
  dict: IDocDict;
begin
  dicts := DocDictDynArray('[' +
    '{"id":1,"name":"Alice"},' +
    '{"id":2,"name":"Bob"},' +
    '{"id":3,"name":"Carol"}' +
  ']');

  for dict in dicts do
  begin
    WriteLn('ID: ', dict.I['id']);
    WriteLn('Name: ', dict.U['name']);
    WriteLn('---');
  end;
end;
```

**Output:**
```
ID: 1
Name: Alice
---
ID: 2
Name: Bob
---
ID: 3
Name: Carol
---
```

### Index-Based Loop

Use when you need the index position:

```pascal
var
  dicts: IDocDicts;
  i: integer;
begin
  dicts := DocDictDynArray('[{"id":1},{"id":2},{"id":3}]');

  for i := 0 to High(dicts) do
  begin
    WriteLn(Format('Item %d: ID=%d', [i, dicts[i].I['id']]));
  end;

  // Access first and last
  if Length(dicts) > 0 then
  begin
    WriteLn('First: ', dicts[0].Json);
    WriteLn('Last: ', dicts[High(dicts)].Json);
  end;
end;
```

**Output:**
```
Item 0: ID=1
Item 1: ID=2
Item 2: ID=3
First: {"id":1}
Last: {"id":3}
```

### Reverse Iteration

```pascal
var
  dicts: IDocDicts;
  i: integer;
begin
  dicts := DocDictDynArray('[{"id":1},{"id":2},{"id":3}]');

  // Iterate in reverse
  for i := High(dicts) downto 0 do
    WriteLn('ID: ', dicts[i].I['id']);
end;
```

**Output:**
```
ID: 3
ID: 2
ID: 1
```

## Conversion Operations

### IDocDicts → IDocList

#### Method 1: DocListFrom (Recommended)

```pascal
function DocListFrom(const dicts: IDocDicts): IDocList;
```

Creates an IDocList from IDocDicts array:

```pascal
var
  dicts: IDocDicts;
  list: IDocList;
begin
  dicts := DocDictDynArray('[{"id":1},{"id":2}]');

  // Convert to IDocList
  list := DocListFrom(dicts);

  WriteLn(list.Len);  // 2
  WriteLn(list.Json);  // [{"id":1},{"id":2}]

  // Now can use list operations
  list.SortByKeyValue('id');
  WriteLn(list.Filter('id>', 1).Json);  // [{"id":2}]
end;
```

**Why Convert:**
- Access to Filter, Sort, Reduce operations
- JSON serialization (`list.Json`)
- Integration with IDocList-based APIs
- Method chaining

#### Method 2: Manual Building

```pascal
var
  dicts: IDocDicts;
  dict: IDocDict;
  list: IDocList;
begin
  dicts := DocDictDynArray('[{"id":1},{"id":2}]');

  // Manually build list
  list := DocList;
  for dict in dicts do
    list.AppendDoc(dict);

  WriteLn(list.Len);  // 2
end;
```

### IDocList → IDocDicts

Use `list.ObjectsDicts` property:

```pascal
var
  list: IDocList;
  dicts: IDocDicts;
begin
  list := DocList('[{"id":1},{"id":2},{"id":3}]');

  // Extract to array
  dicts := list.ObjectsDicts;

  WriteLn('Array length: ', Length(dicts));  // 3
end;
```

## Memory Management Considerations

### Interface Reference Counting

All IDocDict elements are **interfaces** with automatic memory management:

```pascal
var
  dicts: IDocDicts;
  dict: IDocDict;
begin
  dicts := DocDictDynArray('[{"id":1}]');

  dict := dicts[0];  // Reference counted
  // dict and dicts[0] point to same object

  // Automatically freed when out of scope
end;
```

### Weak References

Elements in IDocDicts are **weak references** unless explicitly copied:

```pascal
var
  dicts: IDocDicts;
  dict: IDocDict;
begin
  dicts := DocDictDynArray('[{"id":1,"name":"Original"}]');

  // ⚠️ WRONG: Modifies original!
  for dict in dicts do
    dict.U['name'] := 'Modified';

  WriteLn(dicts[0].U['name']);  // "Modified"
end;
```

**Problem:** Changes to `dict` affect the original object in the array.

### Solution: Use Copy

Always use `.Copy` when you need independent modifications:

```pascal
var
  dicts: IDocDicts;
  dict, modified: IDocDict;
  results: IDocList;
begin
  dicts := DocDictDynArray('[{"id":1,"price":100}]');

  // ✅ CORRECT: Create independent copies
  results := DocList;
  for dict in dicts do
  begin
    modified := dict.Copy;  // Deep copy
    modified.I['price'] := modified.I['price'] * 2;
    results.AppendDoc(modified);
  end;

  WriteLn('Results: ', results.Json);  // [{"id":1,"price":200}]
  WriteLn('Original: ', dicts[0].Json);  // {"id":1,"price":100}
end;
```

### Memory Best Practices

**1. Copy When Modifying:**
```pascal
// ✅ GOOD: Deep copy before modifications
for dict in dicts do
begin
  modified := dict.Copy;
  ProcessAndModify(modified);
  SaveResult(modified);
end;

// ❌ BAD: Modifies original data
for dict in dicts do
begin
  ProcessAndModify(dict);  // Affects original!
end;
```

**2. Use For-In for Read-Only:**
```pascal
// ✅ GOOD: Read-only iteration (no copy needed)
for dict in dicts do
begin
  WriteLn(dict.U['name']);
  // No modifications, no copy needed
end;
```

**3. Clear When Done:**
```pascal
// Not strictly necessary (automatic), but can help
dicts := nil;  // Release references early
```

## Common Application Patterns

### Pattern 1: Process ORM Query Results

```pascal
uses
  mormot.core.variants,
  mormot.orm.core;

procedure ProcessUsers(orm: TRestOrm);
var
  users: IDocDicts;
  user: IDocDict;
begin
  // Get users from ORM
  users := DocDictDynArray(
    orm.RetrieveListJson(TUser, '', []),
    mDefault,
    true  // jsonfromresults=true
  );

  if Length(users) = 0 then
  begin
    WriteLn('No users found');
    Exit;
  end;

  WriteLn('Found ', Length(users), ' users');

  // Process each user
  for user in users do
  begin
    WriteLn(Format('User #%d: %s (%s)', [
      user.I['id'],
      user.U['name'],
      user.U['email']
    ]));
  end;
end;
```

### Pattern 2: Filter Active Records

```pascal
function FilterActiveRecords(const jsonData: RawUtf8): IDocList;
var
  allRecords: IDocDicts;
  record: IDocDict;
  activeRecords: IDocList;
begin
  // Load all records
  allRecords := DocDictDynArray(jsonData);

  // Filter active records with price < 100
  activeRecords := DocList;
  for record in allRecords do
  begin
    if record.B['active'] and (record.I['price'] < 100) then
      activeRecords.AppendDoc(record.Copy);  // Copy!
  end;

  WriteLn('Active records: ', activeRecords.Len);
  result := activeRecords;
end;
```

### Pattern 3: Extract Specific Fields

```pascal
procedure ExtractFields(const jsonData: RawUtf8);
var
  dicts: IDocDicts;
  dict: IDocDict;
  idList, nameList: IDocList;
  summary: IDocDict;
begin
  dicts := DocDictDynArray('[' +
    '{"id":1,"name":"Alice","age":25,"city":"NYC"},' +
    '{"id":2,"name":"Bob","age":30,"city":"LA"}' +
  ']');

  // Extract just IDs
  idList := DocList;
  for dict in dicts do
    idList.Append(dict.I['id']);
  WriteLn('IDs: ', idList.Json);  // [1,2]

  // Extract names
  nameList := DocList;
  for dict in dicts do
    nameList.Append(dict.U['name']);
  WriteLn('Names: ', nameList.Json);  // ["Alice","Bob"]

  // Create summary
  summary := DocDict([
    'count', Length(dicts),
    'ids', idList.AsVariant,
    'names', nameList.AsVariant
  ]);
  WriteLn(summary.ToJson(jsonHumanReadable));
end;
```

**Output:**
```json
{
  "count": 2,
  "ids": [1,2],
  "names": ["Alice","Bob"]
}
```

### Pattern 4: Batch Update with Transformation

```pascal
function ApplyTaxToOrders(const ordersJson: RawUtf8): IDocList;
var
  orders: IDocDicts;
  order, updated: IDocDict;
  results: IDocList;
  taxRate: double;
begin
  orders := DocDictDynArray(ordersJson);
  results := DocList;
  taxRate := 0.10;  // 10% tax

  for order in orders do
  begin
    // Create independent copy
    updated := order.Copy;

    // Calculate and add tax
    updated.I['price'] := order.I['price'];
    updated.F['tax'] := order.I['price'] * taxRate;
    updated.F['total'] := order.I['price'] * (1 + taxRate);
    updated.B['processed'] := true;

    results.AppendDoc(updated);
  end;

  WriteLn('Processed ', results.Len, ' orders');
  result := results;
end;

// Usage
var
  processed: IDocList;
begin
  processed := ApplyTaxToOrders('[' +
    '{"id":1,"price":100},' +
    '{"id":2,"price":200}' +
  ']');

  WriteLn(processed.ToJson(jsonHumanReadable));
end;
```

**Output:**
```json
[
  {"id":1,"price":100,"tax":10.0,"total":110.0,"processed":true},
  {"id":2,"price":200,"tax":20.0,"total":220.0,"processed":true}
]
```

### Pattern 5: Merge with Lookup Data

```pascal
procedure EnrichUserData;
var
  users: IDocDicts;
  departments: IDocDict;
  user, enriched: IDocDict;
  results: IDocList;
  deptId: Int64;
begin
  // Load users
  users := DocDictDynArray('[' +
    '{"id":1,"name":"Alice","deptId":10},' +
    '{"id":2,"name":"Bob","deptId":20},' +
    '{"id":3,"name":"Carol","deptId":10}' +
  ']');

  // Lookup table
  departments := DocDict([
    '10', 'Sales',
    '20', 'Engineering',
    '30', 'Marketing'
  ]);

  // Enrich with department names
  results := DocList;
  for user in users do
  begin
    enriched := user.Copy;
    deptId := user.I['deptId'];
    enriched.U['department'] := departments.U[IntToStr(deptId)];
    results.AppendDoc(enriched);
  end;

  WriteLn(results.ToJson(jsonHumanReadable));
end;
```

**Output:**
```json
[
  {"id":1,"name":"Alice","deptId":10,"department":"Sales"},
  {"id":2,"name":"Bob","deptId":20,"department":"Engineering"},
  {"id":3,"name":"Carol","deptId":10,"department":"Sales"}
]
```

### Pattern 6: Group By Operation

```pascal
function GroupByDepartment(const usersJson: RawUtf8): IDocDict;
var
  users: IDocDicts;
  user: IDocDict;
  result: IDocDict;
  dept: RawUtf8;
  deptList: IDocList;
begin
  users := DocDictDynArray(usersJson);
  result := DocDict;

  for user in users do
  begin
    dept := user.U['department'];

    // Get or create department list
    if result.Exists(dept) then
      deptList := result.L[dept]
    else
    begin
      deptList := DocList;
      result.Value[dept] := deptList.AsVariant;
    end;

    // Add user to department
    deptList.AppendDoc(user.Copy);
  end;

  WriteLn(result.ToJson(jsonHumanReadable));
end;

// Usage
GroupByDepartment('[' +
  '{"name":"Alice","department":"Sales"},' +
  '{"name":"Bob","department":"IT"},' +
  '{"name":"Carol","department":"Sales"}' +
']');
```

**Output:**
```json
{
  "Sales": [
    {"name":"Alice","department":"Sales"},
    {"name":"Carol","department":"Sales"}
  ],
  "IT": [
    {"name":"Bob","department":"IT"}
  ]
}
```

## Serializing to JSON

IDocDicts itself doesn't have a `.Json` property. Convert to IDocList first:

```pascal
var
  dicts: IDocDicts;
  list: IDocList;
  json: RawUtf8;
begin
  dicts := DocDictDynArray('[{"id":1},{"id":2}]');

  // Convert to IDocList
  list := DocListFrom(dicts);

  // Serialize to JSON
  json := list.Json;
  WriteLn(json);  // [{"id":1},{"id":2}]

  // With formatting
  json := list.ToJson(jsonHumanReadable);
  WriteLn(json);
  // [
  //   {"id":1},
  //   {"id":2}
  // ]
end;
```

## Performance Tips

### 1. Use For-In Loop

```pascal
// ✅ GOOD: More readable and efficient
for dict in dicts do
  Process(dict);

// ❌ BAD: Less efficient (unless index needed)
for i := 0 to High(dicts) do
  Process(dicts[i]);
```

### 2. Avoid Unnecessary Copies

```pascal
// ✅ GOOD: No copy for read-only
for dict in dicts do
  WriteLn(dict.U['name']);

// ❌ BAD: Unnecessary copy
for dict in dicts do
begin
  copy := dict.Copy;
  WriteLn(copy.U['name']);
end;
```

### 3. Filter Early

```pascal
// ✅ GOOD: Use IDocList.Filter when possible
list := DocListFrom(dicts);
filtered := list.Filter('active=', true);

// ❌ BAD: Manual filtering (more code)
result := DocList;
for dict in dicts do
  if dict.B['active'] then
    result.AppendDoc(dict.Copy);
```

### 4. Pre-allocate When Possible

```pascal
// Not directly applicable to IDocDicts (dynamic array)
// But for IDocList results, consider batch operations
```

### 5. Batch Operations

Process multiple records in single iteration:

```pascal
// ✅ GOOD: Single pass
total := 0;
count := 0;
for dict in dicts do
begin
  total := total + dict.I['amount'];
  Inc(count);
end;
avgAmount := total / count;

// ❌ BAD: Multiple passes
total := 0;
for dict in dicts do
  total := total + dict.I['amount'];
count := Length(dicts);
avgAmount := total / count;
```

## Best Practices

### 1. Check Length Before Access

```pascal
// ✅ GOOD: Safe access
dicts := DocDictDynArray(jsonString);
if Length(dicts) > 0 then
  firstId := dicts[0].I['id'];

// ❌ BAD: May raise exception
firstId := dicts[0].I['id'];
```

### 2. Always Copy When Modifying

```pascal
// ✅ GOOD: Independent modifications
for dict in dicts do
begin
  modified := dict.Copy;
  modified.U['status'] := 'processed';
  SaveResult(modified);
end;

// ❌ BAD: Modifies original array
for dict in dicts do
  dict.U['status'] := 'processed';
```

### 3. Convert to IDocList for Complex Operations

```pascal
// ✅ GOOD: Use IDocList features
list := DocListFrom(dicts);
filtered := list.Filter('price<', 100);
filtered.SortByKeyValue('name');

// ❌ BAD: Manual implementation
// (requires writing filter and sort logic)
```

### 4. Use Typed Accessors

```pascal
// ✅ GOOD: Type-safe
for dict in dicts do
  total := total + dict.I['amount'];

// ❌ BAD: Variant (slower, error-prone)
for dict in dicts do
  total := total + dict['amount'];
```

## Navigation

- **Previous**: [Chapter 5: IDocDict Guide](JSON-05-IDocDict-Guide)
- **Next**: [Chapter 7: ORM Integration](JSON-07-ORM-Integration)
- **Contents**: [Table of Contents](JSON-Processing-Guide)

---

**Document Information**
- **Chapter**: 6 of 15
- **Last Updated**: 2025-12-24
- **Applies to**: mORMot 2.3+ (version 2.3.13284)
- **Related Units**: `mormot.core.variants`
- **Type Definition**: `IDocDicts = array of IDocDict`
