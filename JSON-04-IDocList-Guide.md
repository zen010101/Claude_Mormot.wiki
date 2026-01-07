# Chapter 4: IDocList Guide

## Overview

`IDocList` is a high-level interface for working with JSON arrays. It provides Python-like list operations with Pascal's type safety and performance.

### Key Features

- **Typed Accessors**: `.I[]`, `.U[]`, `.F[]`, `.B[]`, `.C[]`, `.L[]`, `.D[]`
- **List Operations**: Append, Insert, Extend, Delete, Remove, Pop
- **Iteration**: For-in loops, Range slicing, Objects filtering
- **Searching**: Exists, Index, Count, Filter, Find
- **Sorting**: Sort values, Sort objects by key
- **Transformation**: Reduce, Copy, Compare

## Accessing Elements

### Index-Based Access

IDocList supports **0-based indexing** with **negative indexes** from the end:

```pascal
var
  list: IDocList;
begin
  list := DocList([10, 20, 30, 40, 50]);

  // Positive indexes (0-based)
  WriteLn(list[0]);   // 10 (first)
  WriteLn(list[2]);   // 30

  // Negative indexes (from end)
  WriteLn(list[-1]);  // 50 (last)
  WriteLn(list[-2]);  // 40
end;
```

**Index Behavior:**
```
Index:   0   1   2   3   4
Value:  10  20  30  40  50
Index:  -5  -4  -3  -2  -1
```

### Typed Accessors (Recommended)

Typed accessors provide **compile-time type safety** and **better performance**:

```pascal
property I[index: integer]: Int64;      // Integer
property U[index: integer]: RawUtf8;    // UTF-8 string
property F[index: integer]: double;     // Float
property B[index: integer]: boolean;    // Boolean
property C[index: integer]: currency;   // Currency
property L[index: integer]: IDocList;   // Nested list (alias: A[])
property D[index: integer]: IDocDict;   // Nested dict (alias: O[])
```

**Example:**
```pascal
var
  list: IDocList;
  id: Int64;
  name: RawUtf8;
  price: double;
  active: boolean;
  tags: IDocList;
  user: IDocDict;
begin
  list := DocList('[' +
    '{"id":1,"name":"Product","price":99.99,"active":true,' +
    '"tags":["new","sale"],"user":{"name":"Alice"}}' +
  ']');

  // Type-safe access
  id := list.D[0].I['id'];           // 1
  name := list.D[0].U['name'];       // "Product"
  price := list.D[0].F['price'];     // 99.99
  active := list.D[0].B['active'];   // true
  tags := list.D[0].L['tags'];       // IDocList
  user := list.D[0].D['user'];       // IDocDict

  WriteLn('Product: ', name, ', Price: ', price:0:2);
  WriteLn('Tags: ', tags.Json);
  WriteLn('User: ', user.U['name']);
end;
```

**Output:**
```
Product: Product, Price: 99.99
Tags: ["new","sale"]
User: Alice
```

### Type Accessor Comparison

| Accessor | Type | Example | Use Case |
|----------|------|---------|----------|
| `Value[]` or `[]` | variant | `list[0]` | Dynamic typing |
| `.I[]` | Int64 | `list.I[0]` | IDs, counts, integers |
| `.U[]` | RawUtf8 | `list.U[0]` | Strings, text |
| `.F[]` | double | `list.F[0]` | Floating-point numbers |
| `.B[]` | boolean | `list.B[0]` | Flags, states |
| `.C[]` | currency | `list.C[0]` | Money, precise decimals |
| `.L[]` or `.A[]` | IDocList | `list.L[0]` | Nested arrays |
| `.D[]` or `.O[]` | IDocDict | `list.D[0]` | Nested objects |

**Performance Note:**
- Typed accessors are **faster** than variant `[]`
- Compiler catches type errors at compile time
- Always prefer typed accessors when you know the data type

## Modifying Operations

### Append - Add to End

```pascal
function Append(const value: variant): integer;
```

Adds an element to the end of the list, returns the new count.

```pascal
var
  list: IDocList;
begin
  list := DocList;

  list.Append(1);
  list.Append('text');
  list.Append(true);
  list.Append(3.14);

  WriteLn(list.Json);  // [1,"text",true,3.14]
  WriteLn('Length: ', list.Len);  // 4
end;
```

### AppendDoc - Add Interface

```pascal
procedure AppendDoc(const value: IDocAny);
```

Adds an IDocList or IDocDict to the list (more efficient than Append for interfaces).

```pascal
var
  list: IDocList;
  item: IDocDict;
begin
  list := DocList;

  // Append dict
  item := DocDict(['id', 1, 'name', 'Alice']);
  list.AppendDoc(item);

  // Append another dict
  list.AppendDoc(DocDict(['id', 2, 'name', 'Bob']));

  // Append nested list
  list.AppendDoc(DocList([1, 2, 3]));

  WriteLn(list.Json);
  // [{"id":1,"name":"Alice"},{"id":2,"name":"Bob"},[1,2,3]]
end;
```

### Insert - Add at Position

```pascal
procedure Insert(position: integer; const value: variant);
```

Inserts an element at the specified position (0-based).

```pascal
var
  list: IDocList;
begin
  list := DocList([1, 2, 4, 5]);

  // Insert at position 2
  list.Insert(2, 3);

  WriteLn(list.Json);  // [1,2,3,4,5]

  // Insert at beginning
  list.Insert(0, 0);
  WriteLn(list.Json);  // [0,1,2,3,4,5]

  // Insert at end (same as Append)
  list.Insert(list.Len, 6);
  WriteLn(list.Json);  // [0,1,2,3,4,5,6]
end;
```

### Extend - Add Multiple Elements

```pascal
procedure Extend(const value: IDocList); overload;
procedure Extend(const value: array of const); overload;
```

Appends all elements from another list or array.

```pascal
var
  list1, list2: IDocList;
begin
  list1 := DocList([1, 2, 3]);

  // Extend from IDocList
  list2 := DocList([4, 5, 6]);
  list1.Extend(list2);
  WriteLn(list1.Json);  // [1,2,3,4,5,6]

  // Extend from array
  list1.Extend([7, 8, 9]);
  WriteLn(list1.Json);  // [1,2,3,4,5,6,7,8,9]
end;
```

### Del - Delete by Index

```pascal
procedure Del(position: integer);
```

Removes element at the specified position.

```pascal
var
  list: IDocList;
begin
  list := DocList([10, 20, 30, 40, 50]);

  // Delete at position 2
  list.Del(2);
  WriteLn(list.Json);  // [10,20,40,50]

  // Delete last using negative index
  list.Del(-1);
  WriteLn(list.Json);  // [10,20,40]

  // Delete first
  list.Del(0);
  WriteLn(list.Json);  // [20,40]
end;
```

### Remove - Delete by Value

```pascal
procedure Remove(const value: variant);
```

Removes the **first occurrence** of the specified value.

```pascal
var
  list: IDocList;
begin
  list := DocList([1, 2, 3, 2, 4]);

  // Remove first occurrence of 2
  list.Remove(2);
  WriteLn(list.Json);  // [1,3,2,4]

  // Remove text
  list := DocList(['a', 'b', 'c', 'b']);
  list.Remove('b');
  WriteLn(list.Json);  // ["a","c","b"]
end;
```

**Note:** If value doesn't exist, no error is raised (silently ignored).

### Pop - Remove and Return Last

```pascal
function Pop: variant; overload;
function PopItem(out value: variant; position: integer = -1): boolean; overload;
```

**Pop()**: Removes and returns the last element.

```pascal
var
  list: IDocList;
  v: variant;
begin
  list := DocList([1, 2, 3, 4, 5]);

  v := list.Pop;
  WriteLn('Popped: ', v);  // 5
  WriteLn(list.Json);      // [1,2,3,4]

  v := list.Pop;
  WriteLn('Popped: ', v);  // 4
  WriteLn(list.Json);      // [1,2,3]
end;
```

**PopItem()**: Safely removes element at position (default: last).

```pascal
var
  list: IDocList;
  v: variant;
begin
  list := DocList([10, 20, 30]);

  // Pop from position
  if list.PopItem(v, 1) then
  begin
    WriteLn('Popped: ', v);  // 20
    WriteLn(list.Json);      // [10,30]
  end;

  // Pop last (default)
  if list.PopItem(v) then
    WriteLn('Popped: ', v);  // 30
end;
```

### Clear - Remove All

```pascal
procedure Clear;
```

Removes all elements from the list.

```pascal
var
  list: IDocList;
begin
  list := DocList([1, 2, 3, 4, 5]);

  WriteLn('Before: ', list.Len);  // 5
  list.Clear;
  WriteLn('After: ', list.Len);   // 0
  WriteLn(list.Json);             // []
end;
```

## Iteration

### For-In Loop - All Elements

The simplest way to iterate through all elements:

```pascal
var
  list: IDocList;
  v: variant;
begin
  list := DocList([1, 2, 3, 'four', true, 3.14]);

  for v in list do
    WriteLn(v);
end;
```

**Output:**
```
1
2
3
four
True
3.14
```

### Range - Python-Style Slicing

```pascal
function Range(start: integer = 0; stop: integer = 0): IDocListEnumerator;
```

Returns an enumerator for a slice of the list (**left-closed, right-open** like Python).

**Syntax:** `list.Range(start, stop)` returns elements `[start:stop)`

```pascal
var
  list: IDocList;
  v: variant;
begin
  list := DocList([0, 1, 2, 3, 4, 5, 6, 7, 8, 9]);

  // Range [1:4) - elements 1, 2, 3
  WriteLn('Range(1, 4):');
  for v in list.Range(1, 4) do
    Write(v, ' ');  // 1 2 3
  WriteLn;

  // Range [5:end)
  WriteLn('Range(5, 0):');
  for v in list.Range(5) do
    Write(v, ' ');  // 5 6 7 8 9
  WriteLn;

  // Negative indexes - all except last
  WriteLn('Range(0, -1):');
  for v in list.Range(0, -1) do
    Write(v, ' ');  // 0 1 2 3 4 5 6 7 8
  WriteLn;

  // Last 3 elements
  WriteLn('Range(-3, 0):');
  for v in list.Range(-3) do
    Write(v, ' ');  // 7 8 9
  WriteLn;
end;
```

**Range Patterns:**

| Pattern | Meaning | Example |
|---------|---------|---------|
| `Range(2, 5)` | Elements [2:5) | Indexes 2, 3, 4 |
| `Range(3)` | From index 3 to end | [3:end) |
| `Range(0, -1)` | All except last | [0:-1) |
| `Range(-3)` | Last 3 elements | [-3:end) |
| `Range(1, -2)` | Skip first and last 2 | [1:-2) |

### Objects - Iterate Over Nested Objects

```pascal
function Objects(const expression: RawUtf8 = '';
  const value: variant = null): IDocObjectEnumerator;
```

Iterates only over **IDocDict** elements in the list, optionally filtering by expression.

**Basic Usage:**
```pascal
var
  list: IDocList;
  dict: IDocDict;
begin
  list := DocList('[' +
    '{"id":1,"name":"Alice","age":25},' +
    '{"id":2,"name":"Bob","age":30},' +
    '"not an object",' +
    '123,' +
    '{"id":3,"name":"Carol","age":22}' +
  ']');

  // Iterate only over objects (non-objects skipped)
  for dict in list.Objects do
    WriteLn(dict.I['id'], ': ', dict.U['name']);
end;
```

**Output:**
```
1: Alice
2: Bob
3: Carol
```

**With Filter Expression:**
```pascal
var
  list: IDocList;
  dict: IDocDict;
begin
  list := DocList('[' +
    '{"name":"Laptop","price":999,"category":"electronics"},' +
    '{"name":"Book","price":15,"category":"books"},' +
    '{"name":"Phone","price":599,"category":"electronics"},' +
    '{"name":"Pen","price":2,"category":"stationery"}' +
  ']');

  // Filter: price < 100
  WriteLn('Products under $100:');
  for dict in list.Objects('price<100') do
    WriteLn('- ', dict.U['name'], ': $', dict.I['price']);

  // Filter: category = 'electronics'
  WriteLn(#10'Electronics:');
  for dict in list.Objects('category=', 'electronics') do
    WriteLn('- ', dict.U['name']);
end;
```

**Output:**
```
Products under $100:
- Book: $15
- Pen: $2

Electronics:
- Laptop
- Phone
```

**Filter Expression Syntax:**

| Expression | Meaning | Example |
|------------|---------|---------|
| `'price<100'` | price < 100 | Numeric comparison |
| `'age>18'` | age > 18 | Greater than |
| `'status=active'` | status = "active" | Exact match |
| `'category=', 'electronics'` | category = "electronics" | Value parameter |
| `'name='` | name is defined | Key exists |

## Searching & Filtering

### Exists - Check Element Presence

```pascal
function Exists(const value: variant): boolean;
```

Returns `true` if the value exists in the list.

```pascal
var
  list: IDocList;
begin
  list := DocList([1, 2, 3, 'four', true]);

  if list.Exists(3) then
    WriteLn('Found 3');  // ✓

  if list.Exists('four') then
    WriteLn('Found "four"');  // ✓

  if not list.Exists(99) then
    WriteLn('99 not found');  // ✓
end;
```

### Index - Find Position

```pascal
function Index(const value: variant): integer;
```

Returns the **0-based index** of the first occurrence, or `-1` if not found.

```pascal
var
  list: IDocList;
  idx: integer;
begin
  list := DocList(['a', 'b', 'c', 'b', 'd']);

  idx := list.Index('b');
  WriteLn('First "b" at: ', idx);  // 1

  idx := list.Index('d');
  WriteLn('"d" at: ', idx);        // 4

  idx := list.Index('z');
  if idx = -1 then
    WriteLn('"z" not found');      // ✓
end;
```

### Count - Count Occurrences

```pascal
function Count(const value: variant): integer;
```

Returns the number of times a value appears in the list.

```pascal
var
  list: IDocList;
begin
  list := DocList([1, 2, 3, 2, 4, 2, 5]);

  WriteLn('Count of 2: ', list.Count(2));  // 3
  WriteLn('Count of 5: ', list.Count(5));  // 1
  WriteLn('Count of 9: ', list.Count(9));  // 0
end;
```

### Filter - Create Filtered List

```pascal
function Filter(const expression: RawUtf8;
  const value: variant = null): IDocList;
```

Returns a **new IDocList** containing only elements matching the filter expression.

**Example:**
```pascal
var
  products, filtered: IDocList;
begin
  products := DocList('[' +
    '{"name":"Laptop","price":999,"inStock":true},' +
    '{"name":"Mouse","price":25,"inStock":false},' +
    '{"name":"Keyboard","price":75,"inStock":true},' +
    '{"name":"Monitor","price":299,"inStock":true}' +
  ']');

  // Filter by price
  filtered := products.Filter('price<', 100);
  WriteLn('Affordable items (', filtered.Len, '):');
  WriteLn(filtered.ToJson(jsonHumanReadable));

  // Filter by stock status
  filtered := products.Filter('inStock=', true);
  WriteLn(#10'In stock (', filtered.Len, '):');
  WriteLn(filtered.ToJson(jsonHumanReadable));

  // Chain filters
  filtered := products
    .Filter('inStock=', true)
    .Filter('price<', 100);
  WriteLn(#10'In stock AND affordable (', filtered.Len, '):');
  WriteLn(filtered.Json);
end;
```

### First - Find First Match

```pascal
function First(const expression: RawUtf8 = '';
  const value: variant = null): variant;
```

Returns the **first element** matching the expression, or `null` if not found.

```pascal
var
  users: IDocList;
  user: variant;
begin
  users := DocList('[' +
    '{"id":1,"name":"Alice","active":false},' +
    '{"id":2,"name":"Bob","active":true},' +
    '{"id":3,"name":"Carol","active":true}' +
  ']');

  // Find first active user
  user := users.First('active=', true);
  if not VarIsNull(user) then
    WriteLn('First active user: ', _Safe(user)^.U['name']);  // Bob
end;
```

### Reduce - Extract Specific Keys

```pascal
function Reduce(const keys: array of RawUtf8): IDocList;
```

Returns a **new IDocList** with only the specified keys from each object.

```pascal
var
  users, reduced: IDocList;
begin
  users := DocList('[' +
    '{"id":1,"name":"Alice","age":25,"email":"alice@example.com","city":"NYC"},' +
    '{"id":2,"name":"Bob","age":30,"email":"bob@example.com","city":"LA"},' +
    '{"id":3,"name":"Carol","age":22,"email":"carol@example.com","city":"SF"}' +
  ']');

  // Extract only id and name
  reduced := users.Reduce(['id', 'name']);
  WriteLn(reduced.ToJson(jsonHumanReadable));
end;
```

**Output:**
```json
[
  {"id":1,"name":"Alice"},
  {"id":2,"name":"Bob"},
  {"id":3,"name":"Carol"}
]
```

**Use Cases:**
- API response filtering
- Privacy (remove sensitive fields)
- Performance (reduce data size)
- Data transformation

### ObjectsDicts - Extract All Objects

```pascal
function ObjectsDicts: IDocDicts;
```

Extracts all IDocDict elements into an `array of IDocDict`.

```pascal
var
  list: IDocList;
  dicts: IDocDicts;
  i: integer;
begin
  list := DocList('[{"id":1}, "text", 123, {"id":2}, true, {"id":3}]');

  // Extract only objects
  dicts := list.ObjectsDicts;
  WriteLn('Found ', Length(dicts), ' objects');

  // Access by index
  for i := 0 to High(dicts) do
    WriteLn('Object ', i, ': ', dicts[i].Json);
end;
```

**Output:**
```
Found 3 objects
Object 0: {"id":1}
Object 1: {"id":2}
Object 2: {"id":3}
```

## Sorting

### Sort - Sort Values

```pascal
procedure Sort(reverse: boolean = false; compare: TVariantCompare = nil);
```

Sorts the list elements in place.

**Ascending Order:**
```pascal
var
  list: IDocList;
begin
  list := DocList([5, 2, 8, 1, 9, 3]);
  list.Sort;
  WriteLn(list.Json);  // [1,2,3,5,8,9]

  list := DocList(['dog', 'cat', 'elephant', 'ant']);
  list.Sort;
  WriteLn(list.Json);  // ["ant","cat","dog","elephant"]
end;
```

**Descending Order:**
```pascal
var
  list: IDocList;
begin
  list := DocList([5, 2, 8, 1, 9]);
  list.Sort(true);  // reverse=true
  WriteLn(list.Json);  // [9,8,5,2,1]
end;
```

### SortByKeyValue - Sort Objects by Key

```pascal
procedure SortByKeyValue(const key: RawUtf8;
  reverse: boolean = false); overload;

procedure SortByKeyValue(const keys: array of RawUtf8;
  reverse: boolean = false); overload;
```

Sorts objects in the list by specified key(s).

**Single Key:**
```pascal
var
  products: IDocList;
begin
  products := DocList('[' +
    '{"name":"Laptop","price":999},' +
    '{"name":"Mouse","price":25},' +
    '{"name":"Monitor","price":299},' +
    '{"name":"Keyboard","price":75}' +
  ']');

  // Sort by price (ascending)
  products.SortByKeyValue('price');
  WriteLn(products.ToJson(jsonHumanReadable));

  // Sort by name (descending)
  products.SortByKeyValue('name', true);
  WriteLn(products.ToJson(jsonHumanReadable));
end;
```

**Multiple Keys (Primary/Secondary Sort):**
```pascal
var
  employees: IDocList;
begin
  employees := DocList('[' +
    '{"name":"Alice","department":"Sales","salary":50000},' +
    '{"name":"Bob","department":"IT","salary":60000},' +
    '{"name":"Carol","department":"Sales","salary":55000},' +
    '{"name":"Dave","department":"IT","salary":58000}' +
  ']');

  // Sort by department (primary), then salary (secondary)
  employees.SortByKeyValue(['department', 'salary']);
  WriteLn(employees.ToJson(jsonHumanReadable));
end;
```

**Output:**
```json
[
  {"name":"Bob","department":"IT","salary":60000},
  {"name":"Dave","department":"IT","salary":58000},
  {"name":"Alice","department":"Sales","salary":50000},
  {"name":"Carol","department":"Sales","salary":55000}
]
```

## Copy & Compare

### Copy - Deep Copy

```pascal
function Copy(start: integer = 0; stop: integer = 0): IDocList;
```

Creates a **deep copy** (independent data).

**Full Copy:**
```pascal
var
  original, copy: IDocList;
begin
  original := DocList([1, 2, 3]);

  copy := original.Copy;
  copy.Append(4);

  WriteLn('Original: ', original.Json);  // [1,2,3]
  WriteLn('Copy: ', copy.Json);          // [1,2,3,4]
end;
```

**Slice Copy:**
```pascal
var
  list, slice: IDocList;
begin
  list := DocList([0, 1, 2, 3, 4, 5, 6, 7, 8, 9]);

  // Copy elements [2:5)
  slice := list.Copy(2, 5);
  WriteLn(slice.Json);  // [2,3,4]

  // Copy last 3 elements
  slice := list.Copy(-3);
  WriteLn(slice.Json);  // [7,8,9]
end;
```

### Compare - Equality Check

```pascal
function Compare(const another: IDocAny): integer;
```

Compares two lists. Returns:
- `0` if equal
- `<0` if this < another
- `>0` if this > another

```pascal
var
  list1, list2, list3: IDocList;
begin
  list1 := DocList([1, 2, 3]);
  list2 := DocList([1, 2, 3]);
  list3 := DocList([1, 2, 4]);

  if list1.Compare(list2) = 0 then
    WriteLn('list1 = list2');  // ✓

  if list1.Compare(list3) <> 0 then
    WriteLn('list1 ≠ list3');  // ✓
end;
```

## Complete Method Reference

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Len` | integer | Number of elements (read-only) |
| `Value[i]` or `[i]` | variant | Get/set element by index |
| `I[i]` | Int64 | Get element as integer |
| `U[i]` | RawUtf8 | Get element as UTF-8 string |
| `F[i]` | double | Get element as float |
| `B[i]` | boolean | Get element as boolean |
| `C[i]` | currency | Get element as currency |
| `L[i]` or `A[i]` | IDocList | Get element as nested list |
| `D[i]` or `O[i]` | IDocDict | Get element as nested dict |
| `Json` | RawUtf8 | JSON representation |

### Modification Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `Append(value)` | integer | Add element to end |
| `AppendDoc(doc)` | - | Add IDocList/IDocDict |
| `Insert(pos, value)` | - | Insert at position |
| `Extend(list)` | - | Append all from list |
| `Extend(values)` | - | Append array values |
| `Del(pos)` | - | Delete at position |
| `Remove(value)` | - | Remove first occurrence |
| `Pop()` | variant | Remove & return last |
| `PopItem(out v, pos)` | boolean | Safe remove |
| `Clear()` | - | Remove all elements |

### Search & Filter Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `Exists(value)` | boolean | Check if value exists |
| `Index(value)` | integer | Find index (-1 if not found) |
| `Count(value)` | integer | Count occurrences |
| `Filter(expr, value)` | IDocList | Filter by expression |
| `First(expr, value)` | variant | Find first match |
| `Reduce(keys)` | IDocList | Extract specific keys |
| `ObjectsDicts` | IDocDicts | Extract all objects |

### Iteration Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `Range(start, stop)` | Enumerator | Slice iteration |
| `Objects(expr, val)` | Enumerator | Iterate over objects |

### Sorting Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `Sort(reverse)` | - | Sort values |
| `SortByKeyValue(key)` | - | Sort objects by key |
| `SortByKeyValue(keys)` | - | Multi-key sort |

### Utility Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `Copy(start, stop)` | IDocList | Deep copy / slice |
| `Compare(another)` | integer | Equality check |
| `ToJson(format)` | RawUtf8 | Format JSON output |
| `AsVariant` | variant | Convert to variant |

## Navigation

- **Previous**: [Chapter 3: Creating Instances](JSON-03-Creating-Instances)
- **Next**: [Chapter 5: IDocDict Guide](JSON-05-IDocDict-Guide)
- **Contents**: [Table of Contents](JSON-Processing-Guide)

---

**Document Information**
- **Chapter**: 4 of 15
- **Last Updated**: 2025-12-24
- **Applies to**: mORMot 2.3+ (version 2.3.13284)
- **Related Units**: `mormot.core.variants`
- **Source Location**: `src/core/mormot.core.variants.pas` lines 3249-3456
