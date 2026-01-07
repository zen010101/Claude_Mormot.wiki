# Chapter 11: Complete API Reference

## Overview

This chapter provides a complete alphabetical reference for all interfaces, methods, properties, and types in the mORMot 2 JSON processing API.

### Quick Navigation

- [IDocAny Interface](#idocany-interface)
- [IDocList Interface](#idoclist-interface)
- [IDocDict Interface](#idocdict-interface)
- [IDocDicts Type](#idocdicts-type)
- [Factory Functions](#factory-functions)
- [Enumerator Types](#enumerator-types)
- [TDocVariantModel](#tdocvariantmodel)
- [TTextWriterJsonFormat](#ttextwriterjsonformat)

## IDocAny Interface

Base interface for both IDocList and IDocDict.

### Properties

```pascal
property Len: integer read;
```
- **Returns**: Number of elements (list) or keys (dict)
- **Read-only**
- **Example**: `if list.Len > 0 then`

```pascal
property Json: RawUtf8 read;
```
- **Returns**: Compact JSON representation
- **Read-only**
- **Equivalent**: `ToJson(jsonCompact)`
- **Example**: `json := list.Json;`

```pascal
property AsVariant: variant read;
```
- **Returns**: Underlying TDocVariantData as variant
- **Read-only**
- **Use**: Passing to variant-based APIs
- **Example**: `v := list.AsVariant;`

### Methods

```pascal
function ToJson(format: TTextWriterJsonFormat = jsonCompact): RawUtf8;
```
- **Purpose**: Serialize to JSON with formatting options
- **Parameters**:
  - `format`: Output format (default: `jsonCompact`)
- **Returns**: Formatted JSON string
- **Example**: `json := list.ToJson(jsonHumanReadable);`

```pascal
function Copy: IDocAny;
```
- **Purpose**: Create deep copy with independent data
- **Returns**: New instance with copied data
- **Example**: `copy := list.Copy;`

```pascal
function Compare(const another: IDocAny): integer;
```
- **Purpose**: Compare with another instance
- **Parameters**:
  - `another`: Instance to compare with
- **Returns**:
  - `0` if equal
  - `<0` if this < another
  - `>0` if this > another
- **Example**: `if list1.Compare(list2) = 0 then`

```pascal
procedure Clear;
```
- **Purpose**: Remove all elements/keys
- **Example**: `list.Clear;`

## IDocList Interface

Interface for JSON arrays.

### Properties

#### Element Access

```pascal
property Value[index: integer]: variant read write; default;
```
- **Purpose**: Access element as variant
- **Parameters**: `index` - 0-based, supports negative (from end)
- **Returns**: Element value or `null` if out of bounds
- **Example**: `v := list[0];` `list[1] := 'value';`

```pascal
property I[index: integer]: Int64 read write;
```
- **Purpose**: Access element as Int64
- **Returns**: Integer value or `0` if out of bounds/wrong type
- **Example**: `id := list.I[0];`

```pascal
property U[index: integer]: RawUtf8 read write;
```
- **Purpose**: Access element as UTF-8 string
- **Returns**: String value or `''` if out of bounds/wrong type
- **Example**: `name := list.U[1];`

```pascal
property F[index: integer]: double read write;
```
- **Purpose**: Access element as double
- **Returns**: Float value or `0.0` if out of bounds/wrong type
- **Example**: `price := list.F[2];`

```pascal
property B[index: integer]: boolean read write;
```
- **Purpose**: Access element as boolean
- **Returns**: Boolean value or `false` if out of bounds/wrong type
- **Example**: `active := list.B[3];`

```pascal
property C[index: integer]: currency read write;
```
- **Purpose**: Access element as currency
- **Returns**: Currency value or `0` if out of bounds/wrong type
- **Example**: `amount := list.C[0];`

```pascal
property L[index: integer]: IDocList read;
property A[index: integer]: IDocList read;  // Alias
```
- **Purpose**: Access nested list
- **Returns**: IDocList or `nil` if not a list
- **Example**: `nested := list.L[0];`

```pascal
property D[index: integer]: IDocDict read;
property O[index: integer]: IDocDict read;  // Alias
```
- **Purpose**: Access nested dict
- **Returns**: IDocDict or `nil` if not a dict
- **Example**: `obj := list.D[0];`

### Modification Methods

```pascal
function Append(const value: variant): integer;
```
- **Purpose**: Add element to end
- **Parameters**: `value` - Value to append
- **Returns**: New length
- **Example**: `list.Append(42);`

```pascal
procedure AppendDoc(const value: IDocAny);
```
- **Purpose**: Add IDocList/IDocDict to end
- **Parameters**: `value` - Interface to append
- **Example**: `list.AppendDoc(DocDict(['key', 'value']));`

```pascal
procedure Insert(position: integer; const value: variant);
```
- **Purpose**: Insert element at position
- **Parameters**:
  - `position` - 0-based index
  - `value` - Value to insert
- **Example**: `list.Insert(0, 'first');`

```pascal
procedure Extend(const value: IDocList); overload;
procedure Extend(const value: array of const); overload;
```
- **Purpose**: Append multiple elements
- **Parameters**: `value` - List or array to append
- **Example**: `list.Extend([1, 2, 3]);`

```pascal
procedure Del(position: integer);
```
- **Purpose**: Delete element at position
- **Parameters**: `position` - 0-based index (supports negative)
- **Example**: `list.Del(0);` `list.Del(-1);`

```pascal
procedure Remove(const value: variant);
```
- **Purpose**: Remove first occurrence of value
- **Parameters**: `value` - Value to remove
- **Example**: `list.Remove('old');`

```pascal
function Pop: variant; overload;
```
- **Purpose**: Remove and return last element
- **Returns**: Last element value
- **Example**: `last := list.Pop;`

```pascal
function PopItem(out value: variant; position: integer = -1): boolean; overload;
```
- **Purpose**: Safely remove element at position
- **Parameters**:
  - `value` - Receives popped value
  - `position` - Index (default: -1 = last)
- **Returns**: `true` if successful
- **Example**: `if list.PopItem(v, 0) then`

### Search & Filter Methods

```pascal
function Exists(const value: variant): boolean;
```
- **Purpose**: Check if value exists
- **Parameters**: `value` - Value to search for
- **Returns**: `true` if found
- **Example**: `if list.Exists(42) then`

```pascal
function Index(const value: variant): integer;
```
- **Purpose**: Find first occurrence index
- **Parameters**: `value` - Value to search for
- **Returns**: 0-based index or `-1` if not found
- **Example**: `idx := list.Index('target');`

```pascal
function Count(const value: variant): integer;
```
- **Purpose**: Count occurrences of value
- **Parameters**: `value` - Value to count
- **Returns**: Number of occurrences
- **Example**: `n := list.Count(null);`

```pascal
function Filter(const expression: RawUtf8; const value: variant = null): IDocList;
```
- **Purpose**: Create filtered list
- **Parameters**:
  - `expression` - Filter expression (e.g., `'price<100'`, `'name='`)
  - `value` - Optional value parameter
- **Returns**: New filtered list
- **Example**: `filtered := list.Filter('age>', 18);`

```pascal
function First(const expression: RawUtf8 = ''; const value: variant = null): variant;
```
- **Purpose**: Find first matching element
- **Parameters**:
  - `expression` - Filter expression (optional)
  - `value` - Optional value parameter
- **Returns**: First match or `null`
- **Example**: `first := list.First('active=', true);`

```pascal
function Reduce(const keys: array of RawUtf8): IDocList;
```
- **Purpose**: Extract specific keys from objects
- **Parameters**: `keys` - Keys to extract
- **Returns**: New list with reduced objects
- **Example**: `reduced := list.Reduce(['id', 'name']);`

```pascal
function ObjectsDicts: IDocDicts;
```
- **Purpose**: Extract all dict elements
- **Returns**: Array of IDocDict
- **Example**: `dicts := list.ObjectsDicts;`

### Iteration Methods

```pascal
function Range(start: integer = 0; stop: integer = 0): IDocListEnumerator;
```
- **Purpose**: Python-style slice iteration
- **Parameters**:
  - `start` - Start index (default: 0)
  - `stop` - Stop index (default: 0 = end)
- **Returns**: Enumerator for range [start:stop)
- **Example**: `for v in list.Range(1, 4) do`

```pascal
function Objects(const expression: RawUtf8 = ''; const value: variant = null): IDocObjectEnumerator;
```
- **Purpose**: Iterate over dict elements
- **Parameters**:
  - `expression` - Optional filter expression
  - `value` - Optional value parameter
- **Returns**: Enumerator for dict elements
- **Example**: `for dict in list.Objects do`
- **Note**: Enumerator reuses IDocDict instance (weak references)

### Sorting Methods

```pascal
procedure Sort(reverse: boolean = false; compare: TVariantCompare = nil);
```
- **Purpose**: Sort elements in place
- **Parameters**:
  - `reverse` - Sort descending (default: `false`)
  - `compare` - Custom compare function (optional)
- **Example**: `list.Sort;` `list.Sort(true);`

```pascal
procedure SortByKeyValue(const key: RawUtf8; reverse: boolean = false); overload;
```
- **Purpose**: Sort objects by single key
- **Parameters**:
  - `key` - Key name to sort by
  - `reverse` - Sort descending (default: `false`)
- **Example**: `list.SortByKeyValue('name');`

```pascal
procedure SortByKeyValue(const keys: array of RawUtf8; reverse: boolean = false); overload;
```
- **Purpose**: Sort objects by multiple keys
- **Parameters**:
  - `keys` - Array of key names
  - `reverse` - Sort descending (default: `false`)
- **Example**: `list.SortByKeyValue(['dept', 'salary']);`

### Copy Methods

```pascal
function Copy(start: integer = 0; stop: integer = 0): IDocList;
```
- **Purpose**: Create deep copy or slice
- **Parameters**:
  - `start` - Start index (default: 0)
  - `stop` - Stop index (default: 0 = end)
- **Returns**: New independent list
- **Example**: `copy := list.Copy;` `slice := list.Copy(2, 5);`

## IDocDict Interface

Interface for JSON objects.

### Properties

#### Key Access

```pascal
property Value[const key: RawUtf8]: variant read write; default;
```
- **Purpose**: Access value as variant
- **Parameters**: `key` - Key name
- **Returns**: Value or `null` if key doesn't exist
- **Example**: `v := dict['key'];` `dict['key'] := 'value';`

```pascal
property I[const key: RawUtf8]: Int64 read write;
```
- **Purpose**: Access value as Int64
- **Returns**: Integer value or `0` if key missing/wrong type
- **Example**: `id := dict.I['id'];`

```pascal
property U[const key: RawUtf8]: RawUtf8 read write;
```
- **Purpose**: Access value as UTF-8 string
- **Returns**: String value or `''` if key missing/wrong type
- **Example**: `name := dict.U['name'];`

```pascal
property F[const key: RawUtf8]: double read write;
```
- **Purpose**: Access value as double
- **Returns**: Float value or `0.0` if key missing/wrong type
- **Example**: `price := dict.F['price'];`

```pascal
property B[const key: RawUtf8]: boolean read write;
```
- **Purpose**: Access value as boolean
- **Returns**: Boolean value or `false` if key missing/wrong type
- **Example**: `active := dict.B['active'];`

```pascal
property C[const key: RawUtf8]: currency read write;
```
- **Purpose**: Access value as currency
- **Returns**: Currency value or `0` if key missing/wrong type
- **Example**: `amount := dict.C['amount'];`

```pascal
property L[const key: RawUtf8]: IDocList read;
property A[const key: RawUtf8]: IDocList read;  // Alias
```
- **Purpose**: Access nested list
- **Returns**: IDocList or `nil` if key missing/not a list
- **Example**: `list := dict.L['items'];`

```pascal
property D[const key: RawUtf8]: IDocDict read;
property O[const key: RawUtf8]: IDocDict read;  // Alias
```
- **Purpose**: Access nested dict
- **Returns**: IDocDict or `nil` if key missing/not a dict
- **Example**: `nested := dict.D['config'];`

```pascal
property PathDelim: AnsiChar read write;
```
- **Purpose**: Enable path-based nested access
- **Type**: Character (typically `'.'`)
- **Example**: `dict.PathDelim := '.';` `dict.U['server.host'] := 'localhost';`

### Access Methods

```pascal
function Get(const key: RawUtf8; const default: variant): variant; overload;
```
- **Purpose**: Get value with default
- **Parameters**:
  - `key` - Key name
  - `default` - Default value if key missing
- **Returns**: Value or default
- **Example**: `port := dict.Get('port', 8080);`

```pascal
function Get(const key: RawUtf8; var value: variant): boolean; overload;
```
- **Purpose**: Safe get with boolean result
- **Parameters**:
  - `key` - Key name
  - `value` - Receives value
- **Returns**: `true` if key exists
- **Example**: `if dict.Get('key', v) then`

```pascal
function GetDef(const key: RawUtf8; const default: variant): variant;
```
- **Purpose**: Get value with default fallback
- **Parameters**:
  - `key` - Dictionary key
  - `default` - Default value if key missing
- **Returns**: Value if exists, otherwise default
- **Example**: `port := dict.GetDef('port', 8080);`
- **Note**: For typed access, use `Get()` overloads with `out` parameters

```pascal
function Exists(const key: RawUtf8): boolean;
```
- **Purpose**: Check if key exists
- **Parameters**: `key` - Key name
- **Returns**: `true` if key exists
- **Example**: `if dict.Exists('optional') then`

### Modification Methods

```pascal
procedure Del(const key: RawUtf8);
```
- **Purpose**: Delete key
- **Parameters**: `key` - Key to delete
- **Example**: `dict.Del('old');`
- **Note**: Silent if key doesn't exist

```pascal
procedure Update(const doc: IDocDict); overload;
```
- **Purpose**: Shallow merge from dict
- **Parameters**: `doc` - Dict to merge
- **Example**: `dict.Update(other);`
- **Note**: Overwrites existing keys, replaces nested objects

```pascal
procedure Update(const keyValuePairs: array of const); overload;
```
- **Purpose**: Shallow merge from key-value pairs
- **Parameters**: `keyValuePairs` - Alternating keys and values
- **Example**: `dict.Update(['key', 'value', 'num', 42]);`

```pascal
procedure Merge(const doc: IDocDict);
```
- **Purpose**: Deep merge from dict
- **Parameters**: `doc` - Dict to merge
- **Example**: `dict.Merge(other);`
- **Note**: Recursively merges nested objects

```pascal
function SetDefault(const key: RawUtf8; const default: variant): variant;
```
- **Purpose**: Set if key doesn't exist, return value
- **Parameters**:
  - `key` - Key name
  - `default` - Value to set if missing
- **Returns**: Existing value or default (now set)
- **Example**: `count := dict.SetDefault('count', 0);`

### Iteration Methods

```pascal
function Keys: IDocKeyEnumerator;
```
- **Purpose**: Enumerate all keys
- **Returns**: Key enumerator
- **Example**: `for key in dict.Keys do`

```pascal
function Values: IDocValueEnumerator;
```
- **Purpose**: Enumerate all values
- **Returns**: Value enumerator
- **Example**: `for v in dict.Values do`

#### Direct Enumeration (Key-Value Pairs)

```pascal
for pair in dict do
  // pair.Key: RawUtf8
  // pair.Value: variant
```
- **Purpose**: Enumerate key-value pairs
- **Example**: `for pair in dict do WriteLn(pair.Key, '=', pair.Value);`

### Utility Methods

```pascal
procedure Sort;
```
- **Purpose**: Sort keys alphabetically (enables O(log n) lookup)
- **Example**: `dict.Sort;`

```pascal
function Copy: IDocDict;
```
- **Purpose**: Create deep copy
- **Returns**: New independent dict
- **Example**: `copy := dict.Copy;`

## IDocDicts Type

Dynamic array of IDocDict.

```pascal
type
  IDocDicts = array of IDocDict;
```

### Operations

**Length:**
```pascal
n := Length(dicts);
```

**Index Access:**
```pascal
dict := dicts[0];
dicts[1] := DocDict;
```

**Iteration:**
```pascal
for dict in dicts do
  // Process dict
```

**High Index:**
```pascal
last := dicts[High(dicts)];
```

## Factory Functions

### IDocList Creation

```pascal
function DocList(const json: RawUtf8 = ''; model: TDocVariantModel = mFastFloat): IDocList;
```
- **Purpose**: Parse JSON array
- **Parameters**:
  - `json` - JSON array string
  - `model` - Variant model (default: `mFastFloat`)
- **Returns**: IDocList (empty if parse fails)
- **Example**: `list := DocList('[1,2,3]');`

```pascal
function DocList(const values: array of const; model: TDocVariantModel = mFastFloat): IDocList;
```
- **Purpose**: Create from values
- **Parameters**:
  - `values` - Array of values
  - `model` - Variant model
- **Returns**: IDocList
- **Example**: `list := DocList([1, 'two', true]);`

```pascal
function DocListFromResults(const json: RawUtf8; model: TDocVariantModel = mFastFloat): IDocList;
```
- **Purpose**: Parse ORM results (optimized, 2-3x faster)
- **Parameters**:
  - `json` - ORM JSON result
  - `model` - Variant model
- **Returns**: IDocList
- **Example**: `list := DocListFromResults(orm.RetrieveListJson(...));`

```pascal
function DocListFrom(const value: variant): IDocList;
```
- **Purpose**: Create weak reference from variant
- **Parameters**: `value` - Source variant
- **Returns**: IDocList (shares data)
- **Example**: `list := DocListFrom(v);`

```pascal
function DocListFrom(const dicts: IDocDicts): IDocList;
```
- **Purpose**: Convert IDocDicts to IDocList
- **Parameters**: `dicts` - Source array
- **Returns**: IDocList
- **Example**: `list := DocListFrom(dicts);`

```pascal
function DocListCopy(const value: variant): IDocList;
```
- **Purpose**: Create deep copy from variant
- **Parameters**: `value` - Source variant
- **Returns**: IDocList (independent data)
- **Example**: `list := DocListCopy(v);`

### IDocDict Creation

```pascal
function DocDict(const json: RawUtf8 = ''; model: TDocVariantModel = mFastFloat): IDocDict;
```
- **Purpose**: Parse JSON object
- **Parameters**:
  - `json` - JSON object string
  - `model` - Variant model
- **Returns**: IDocDict (empty if parse fails)
- **Example**: `dict := DocDict('{"key":"value"}');`

```pascal
function DocDict(const keyValuePairs: array of const; model: TDocVariantModel = mFastFloat): IDocDict;
```
- **Purpose**: Create from key-value pairs
- **Parameters**:
  - `keyValuePairs` - Alternating keys and values
  - `model` - Variant model
- **Returns**: IDocDict
- **Example**: `dict := DocDict(['name', 'Alice', 'age', 30]);`

```pascal
function DocDictFromKeys(const keys: array of RawUtf8; const value: variant = null; model: TDocVariantModel = mFastFloat): IDocDict;
```
- **Purpose**: Initialize keys with value
- **Parameters**:
  - `keys` - Key names
  - `value` - Initial value (default: `null`)
  - `model` - Variant model
- **Returns**: IDocDict
- **Example**: `dict := DocDictFromKeys(['a', 'b'], 0);`

```pascal
function DocDictFrom(const value: variant): IDocDict;
```
- **Purpose**: Create weak reference from variant
- **Parameters**: `value` - Source variant
- **Returns**: IDocDict (shares data)
- **Example**: `dict := DocDictFrom(v);`

```pascal
function DocDictCopy(const value: variant): IDocDict;
```
- **Purpose**: Create deep copy from variant
- **Parameters**: `value` - Source variant
- **Returns**: IDocDict (independent data)
- **Example**: `dict := DocDictCopy(v);`

### IDocDicts Creation

```pascal
function DocDictDynArray(const json: RawUtf8; model: TDocVariantModel = mFastFloat; jsonfromresults: boolean = false): IDocDicts;
```
- **Purpose**: Parse array of objects
- **Parameters**:
  - `json` - JSON array string
  - `model` - Variant model
  - `jsonfromresults` - `true` for ORM format
- **Returns**: Array of IDocDict
- **Example**: `dicts := DocDictDynArray('[{...}, {...}]');`

## Enumerator Types

### TDocListEnumerator

Returned by `Range()`:

```pascal
for v in list.Range(1, 4) do
  // v: variant
```

### TDocObjectEnumerator

Returned by `Objects()`:

```pascal
for dict in list.Objects do
  // dict: IDocDict (weak reference, reused)
```

**WARNING**: `dict` is a weak reference that's reused for each iteration. Use `.Copy` if saving references.

### TDocKeyEnumerator

Returned by `Keys()`:

```pascal
for key in dict.Keys do
  // key: RawUtf8
```

### TDocValueEnumerator

Returned by `Values()`:

```pascal
for v in dict.Values do
  // v: variant
```

### TDocDictEnumerator

Used by direct dict enumeration:

```pascal
for pair in dict do
  // pair.Key: RawUtf8
  // pair.Value: variant
```

## TDocVariantModel

```pascal
type
  TDocVariantModel = (
    mFastFloat,     // Fastest, double for numbers
    mDefault,       // Balanced, currency for numbers
    mFast,          // Fast with extended options
    mFastExtended   // Fast + extended double precision
  );
```

### Model Characteristics

| Model | Parse Speed | Number Type | Precision | Use Case |
|-------|-------------|-------------|-----------|----------|
| `mFastFloat` | Fastest | double | 15-16 digits | Scientific, graphics |
| `mDefault` | Slower | currency | Fixed-point | Financial |
| `mFast` | Fast | double | 15-16 digits | General purpose |
| `mFastExtended` | Fast | extended | 19-20 digits | High precision |

### Usage

```pascal
// Fast parsing for non-financial
list := DocList(json, mFastFloat);

// Precise decimals for money
prices := DocList(json, mDefault);
```

## TTextWriterJsonFormat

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

### Usage

```pascal
// Compact (production)
json := list.Json;
json := list.ToJson(jsonCompact);

// Human-readable (debug)
json := list.ToJson(jsonHumanReadable);

// MongoDB-compatible
json := dict.ToJson(jsonUnquotedPropName);
```

## Navigation

- **Previous**: [Chapter 10: Memory Management](JSON-10-Memory-Management)
- **Next**: [Chapter 12: Practical Examples](JSON-12-Examples)
- **Contents**: [Table of Contents](JSON-Processing-Guide)

---

**Document Information**
- **Chapter**: 11 of 14
- **Last Updated**: 2025-12-24
- **Applies to**: mORMot 2.3+ (version 2.3.13284)
- **Related Units**: `mormot.core.variants`
- **Reference Type**: Complete API documentation
