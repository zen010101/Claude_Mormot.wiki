# RawUtf8-Related Functions in mORMot 2 - Complete Guide

This comprehensive guide covers **all** RawUtf8-related functions in the mORMot 2 framework.

---

## Table of Contents

1. [Overview](#overview)
2. [Type Conversion - To RawUtf8](#1-type-conversion---to-rawutf8)
   - [1.1 Integer/Number to RawUtf8](#11-integernumber-to-rawutf8)
   - [1.2 Variant to RawUtf8](#12-variant-to-rawutf8)
   - [1.3 Unicode/Wide String to RawUtf8](#13-unicodewide-string-to-rawutf8)
   - [1.4 ANSI/String to RawUtf8](#14-ansistring-to-rawutf8)
   - [1.5 GUID to RawUtf8](#15-guid-to-rawutf8)
   - [1.6 UCS4/Special Encoding to RawUtf8](#16-ucs4special-encoding-to-rawutf8)
   - [1.7 Special Types to RawUtf8](#17-special-types-to-rawutf8)
3. [Type Conversion - From RawUtf8](#2-type-conversion---from-rawutf8)
   - [2.1 RawUtf8 to Integer/Number](#21-rawutf8-to-integernumber)
   - [2.2 RawUtf8 to String/Unicode](#22-rawutf8-to-stringunicode)
   - [2.3 RawUtf8 to ANSI](#23-rawutf8-to-ansi)
   - [2.4 RawUtf8 to Variant/GUID](#24-rawutf8-to-variantguid)
   - [2.5 RawUtf8 to UCS4/Special](#25-rawutf8-to-ucs4special)
4. [UTF-8 Validation and Detection](#3-utf-8-validation-and-detection)
5. [UTF-8 String Manipulation](#4-utf-8-string-manipulation)
   - [4.1 Truncation/Length Operations](#41-truncationlength-operations)
   - [4.2 Append/Buffer Operations](#42-appendbuffer-operations)
   - [4.3 Case Conversion](#43-case-conversion)
   - [4.4 Trim Operations](#44-trim-operations)
   - [4.5 Unique/Ensure Operations](#45-uniqueensure-operations)
6. [RawUtf8 Dynamic Array Operations](#5-rawutf8-dynamic-array-operations)
7. [UTF-8 Comparison Functions](#6-utf-8-comparison-functions)
   - [6.1 Standard Comparison](#61-standard-comparison)
   - [6.2 ORM Comparison Functions](#62-orm-comparison-functions)
   - [6.3 Prefix Matching (Idem Functions)](#63-prefix-matching-idem-functions)
8. [UTF-8 Search/Locate Functions](#7-utf-8-searchlocate-functions)
9. [Formatting Functions](#8-formatting-functions)
10. [CSV/Array Conversion](#9-csvarray-conversion)
11. [Exception Handling](#10-exception-handling)
12. [Date/Time ISO8601](#11-datetime-iso8601)
13. [Database Column Operations](#12-database-column-operations)
14. [ORM Specific Functions](#13-orm-specific-functions)
15. [File Operations](#14-file-operations)
16. [JSON Related](#15-json-related)

---

## Overview

`RawUtf8` is the fundamental string type in mORMot 2, designed for:

- **High Performance**: Optimized memory management, minimal allocations
- **UTF-8 Encoding**: Native UTF-8 throughout the framework
- **JSON/REST Compatibility**: Perfect for web APIs and data exchange
- **Cross-Platform Consistency**: Same behavior on Windows, Linux, macOS

### Required Units

```pascal
uses
  mormot.core.base,       // Basic types and functions
  mormot.core.text,       // Text processing, FormatUtf8
  mormot.core.unicode,    // Unicode/string conversions
  mormot.core.variants,   // Variant support
  mormot.core.datetime,   // Date/time parsing
  mormot.core.buffers,    // Buffer operations
  mormot.core.json,       // JSON support
  mormot.core.search,     // Search functions
  mormot.core.rtti,       // RTTI support
  mormot.core.os,         // OS-specific functions
  mormot.db.core,         // Database core
  mormot.db.sql,          // SQL database
  mormot.db.raw.sqlite3,  // SQLite3 direct access
  mormot.orm.base,        // ORM base functions
  mormot.crypt.secure;    // Cryptography
```

---

## 1. Type Conversion - To RawUtf8

### 1.1 Integer/Number to RawUtf8

| Function          | Type      | Description                            | Unit               |
|-------------------|-----------|----------------------------------------|--------------------|
| Int32ToUtf8       | function  | Convert 32-bit integer to RawUtf8      | mormot.core.text   |
| Int32ToUtf8       | procedure | Convert 32-bit integer to var result   | mormot.core.text   |
| Int64ToUtf8       | function  | Convert 64-bit integer to RawUtf8      | mormot.core.text   |
| Int64ToUtf8       | procedure | Convert 64-bit integer to var result   | mormot.core.text   |
| UInt32ToUtf8      | function  | Convert unsigned 32-bit to RawUtf8     | mormot.core.text   |
| UInt32ToUtf8      | procedure | Convert unsigned 32-bit to var result  | mormot.core.text   |
| UInt64ToUtf8      | procedure | Convert unsigned 64-bit to var result  | mormot.core.text   |
| UInt3DigitsToUtf8 | function  | Convert 3-digit cardinal to RawUtf8    | mormot.core.text   |
| UInt4DigitsToUtf8 | function  | Convert 4-digit cardinal to RawUtf8    | mormot.core.text   |
| ToUtf8            | function  | Generic integer to RawUtf8             | mormot.core.text   |
| ToUtf8            | function  | Generic Int64 to RawUtf8               | mormot.core.text   |
| DoubleToStr       | function  | Convert double to RawUtf8              | mormot.core.text   |
| ExtendedToStr     | function  | Convert extended to RawUtf8            | mormot.core.text   |
| CurrencyToStr     | function  | Convert currency to RawUtf8            | mormot.core.text   |

**Examples:**

```pascal
var
  S: RawUtf8;
  V64: Int64;
  Q: QWord;
  D: Double;
  E: Extended;
  C: Currency;
begin
  // Int32ToUtf8 - function version
  S := Int32ToUtf8(42);           // S = '42'
  S := Int32ToUtf8(-123);         // S = '-123'

  // Int32ToUtf8 - procedure version
  Int32ToUtf8(999, S);            // S = '999'

  // Int64ToUtf8
  S := Int64ToUtf8(9223372036854775807);
  Int64ToUtf8(123456789012345, S);

  // UInt32ToUtf8
  S := UInt32ToUtf8(4294967295);
  UInt32ToUtf8(12345, S);

  // UInt64ToUtf8 - procedure only
  Q := 18446744073709551615;
  UInt64ToUtf8(Q, S);

  // Formatted digits with leading zeros
  S := UInt3DigitsToUtf8(7);      // S = '007'
  S := UInt4DigitsToUtf8(2024);   // S = '2024'

  // ToUtf8 - generic overloads
  S := ToUtf8(42);
  S := ToUtf8(Int64(9876543210));

  // DoubleToStr
  D := 3.14159265358979;
  S := DoubleToStr(D);            // S = '3.14159265358979'

  // ExtendedToStr
  E := 2.718281828;
  S := ExtendedToStr(E);          // S = '2.718281828'

  // CurrencyToStr
  C := 1234.5678;
  S := CurrencyToStr(C);          // S = '1234.5678'
end;
```

### 1.2 Variant to RawUtf8

| Function             | Type      | Description                            | Unit               |
|----------------------|-----------|----------------------------------------|--------------------|
| VariantToUtf8        | function  | Convert Variant to RawUtf8             | mormot.core.text   |
| VariantToUtf8        | procedure | Convert Variant with string flag       | mormot.core.text   |
| VariantStringToUtf8  | function  | Convert string Variant to RawUtf8      | mormot.core.base   |
| VariantStringToUtf8  | procedure | Convert string Variant to var result   | mormot.core.base   |
| ToUtf8               | function  | Generic Variant to RawUtf8             | mormot.core.text   |
| ToUtf8               | function  | Generic TVarData to RawUtf8            | mormot.core.text   |
| VarRecToUtf8         | procedure | Convert TVarRec to RawUtf8             | mormot.core.text   |
| VarRecToUtf8IsString | function  | Convert TVarRec, return if was string  | mormot.core.text   |

**Examples:**

```pascal
var
  V: Variant;
  VD: TVarData;
  S: RawUtf8;
  WasString: boolean;
begin
  // VariantToUtf8 - function
  V := 'Hello Variant';
  S := VariantToUtf8(V);          // S = 'Hello Variant'

  V := 42;
  S := VariantToUtf8(V);          // S = '42'

  // VariantToUtf8 - procedure with wasString flag
  V := 'Text';
  VariantToUtf8(V, S, WasString);
  // S = 'Text', WasString = true

  // VariantStringToUtf8
  V := 'String Only';
  S := VariantStringToUtf8(V);
  VariantStringToUtf8(V, S);      // procedure version

  // ToUtf8 - Variant overload
  S := ToUtf8(V);

  // ToUtf8 - TVarData overload
  VD := TVarData(V);
  S := ToUtf8(VD);

  // VarRecToUtf8 - convert TVarRec to RawUtf8
  // IMPORTANT: First parameter is POINTER to TVarRec, not TVarRec directly
  var
    Rec: TVarRec;
    Res: RawUtf8;
  begin
    Rec.VType := vtInteger;
    Rec.VInteger := 42;
    VarRecToUtf8(@Rec, Res);      // Note: @Rec - pointer to TVarRec
    // Res = '42'
  end;

  // VarRecToUtf8IsString - returns true if was originally a string
  var
    Rec2: TVarRec;
    Res2: RawUtf8;
    WasStr: boolean;
  begin
    Rec2.VType := vtInteger;
    Rec2.VInteger := 123;
    WasStr := VarRecToUtf8IsString(Rec2, Res2);
    // WasStr = false (was integer, not string)
  end;
end;
```

### 1.3 Unicode/Wide String to RawUtf8

| Function                   | Type      | Description                            | Unit                 |
|----------------------------|-----------|----------------------------------------|----------------------|
| StringToUtf8               | function  | Convert native string to RawUtf8       | mormot.core.unicode  |
| StringToUtf8               | procedure | Convert string to var result           | mormot.core.unicode  |
| StringToUtf8               | procedure | Convert PChar buffer to var result     | mormot.core.unicode  |
| StringBufferToUtf8         | function  | Convert string buffer to dest          | mormot.core.unicode  |
| WideStringToUtf8           | function  | Convert WideString to RawUtf8          | mormot.core.unicode  |
| SynUnicodeToUtf8           | function  | Convert SynUnicode to RawUtf8          | mormot.core.unicode  |
| RawUnicodeToUtf8           | function  | Convert Unicode buffer to RawUtf8      | mormot.core.unicode  |
| RawUnicodeToUtf8           | procedure | Convert Unicode to var result          | mormot.core.unicode  |
| RawUnicodeToUtf8           | function  | Convert to dest buffer                 | mormot.core.unicode  |
| UnicodeStringToUtf8        | function  | Convert UnicodeString to RawUtf8       | mormot.core.unicode  |
| UnicodeBufferToUtf8        | function  | Convert PWideChar buffer to RawUtf8    | mormot.core.unicode  |
| UnicodeBufferTrimmedToUtf8 | function  | Convert trimmed PWideChar to RawUtf8   | mormot.core.unicode  |
| Utf16ToUtf8                | function  | Convert UTF-16 to UTF-8                | mormot.core.unicode  |
| ShortStringToUtf8          | function  | Convert ShortString to RawUtf8         | mormot.core.text     |
| ToUtf8                     | function  | Generic overload for strings           | mormot.core.text     |
| Win32PWideCharToUtf8       | procedure | Convert Win32 PWideChar to RawUtf8     | mormot.core.os       |

**Examples:**

```pascal
var
  S: RawUtf8;
  Str: string;
  W: WideString;
  U: UnicodeString;
  Short: ShortString;
  Buf: array[0..255] of WideChar;
begin
  // StringToUtf8
  Str := 'Hello World';
  S := StringToUtf8(Str);
  StringToUtf8(Str, S);
  StringToUtf8(PChar(Str), Length(Str), S);

  // StringBufferToUtf8 - convert string buffer to destination
  var
    DestBuf: array[0..255] of AnsiChar;
    DestLen: PtrInt;
  begin
    DestLen := StringBufferToUtf8(@DestBuf, PChar(Str), Length(Str));
    // DestBuf now contains UTF-8, DestLen = byte count
  end;

  // WideStringToUtf8
  W := 'Wide String';
  S := WideStringToUtf8(W);

  // SynUnicodeToUtf8
  S := SynUnicodeToUtf8(SynUnicode('SynUnicode Test'));

  // RawUnicodeToUtf8
  S := RawUnicodeToUtf8(PWideChar(W), Length(W));
  RawUnicodeToUtf8(PWideChar(W), Length(W), S);

  // UnicodeStringToUtf8
  U := 'UnicodeString Test';
  S := UnicodeStringToUtf8(U);

  // UnicodeBufferToUtf8
  S := UnicodeBufferToUtf8(@Buf);

  // UnicodeBufferTrimmedToUtf8
  S := UnicodeBufferTrimmedToUtf8(@Buf);

  // Utf16ToUtf8
  S := Utf16ToUtf8(@Buf, Length(W));

  // ShortStringToUtf8
  Short := 'Short';
  S := ShortStringToUtf8(Short);

  // ToUtf8 - generic
  S := ToUtf8(Str);
  S := ToUtf8(Short);

  // Win32PWideCharToUtf8
  Win32PWideCharToUtf8(@Buf, Length(W), S);
end;
```

### 1.4 ANSI/String to RawUtf8

| Function            | Type      | Description                            | Unit                 |
|---------------------|-----------|----------------------------------------|----------------------|
| WinAnsiToUtf8       | function  | Convert WinAnsi string to RawUtf8      | mormot.core.unicode  |
| WinAnsiToUtf8       | function  | Convert WinAnsi buffer to RawUtf8      | mormot.core.unicode  |
| WinAnsiBufferToUtf8 | function  | Convert WinAnsi buffer to dest         | mormot.core.unicode  |
| AnyAnsiToUtf8       | function  | Convert any Ansi codepage to RawUtf8   | mormot.core.unicode  |
| AnyAnsiToUtf8Var    | procedure | Convert any Ansi to var result         | mormot.core.unicode  |
| AnsiToUtf8          | function  | Convert Ansi with codepage to RawUtf8  | mormot.core.unicode  |
| AnsiCharToUtf8      | procedure | Convert AnsiChar buffer to RawUtf8     | mormot.core.unicode  |
| CurrentAnsiToUtf8   | function  | Convert using current system codepage  | mormot.core.unicode  |
| ToUtf8              | function  | Generic string to RawUtf8              | mormot.core.unicode  |
| ToUtf8              | function  | ShortString to RawUtf8                 | mormot.core.unicode  |

**Examples:**

```pascal
var
  S: RawUtf8;
  A: WinAnsiString;
  R: RawByteString;
begin
  // WinAnsiToUtf8
  A := 'WinAnsi String';
  S := WinAnsiToUtf8(A);
  S := WinAnsiToUtf8(PAnsiChar(A), Length(A));

  // WinAnsiBufferToUtf8 - convert to destination buffer
  var
    DestBuf: array[0..255] of AnsiChar;
    DestLen: PtrInt;
  begin
    DestLen := WinAnsiBufferToUtf8(@DestBuf, PAnsiChar(A), Length(A));
    // DestBuf now contains UTF-8, DestLen = byte count
  end;

  // AnyAnsiToUtf8
  R := 'Some ANSI text';
  S := AnyAnsiToUtf8(R);
  AnyAnsiToUtf8Var(R, S);

  // AnsiToUtf8 - explicit codepage
  S := AnsiToUtf8(R, 1251);       // Cyrillic codepage

  // AnsiCharToUtf8
  AnsiCharToUtf8(PAnsiChar(R), Length(R), S, 1252);

  // CurrentAnsiToUtf8
  S := CurrentAnsiToUtf8(R);

  // ToUtf8 - generic
  S := ToUtf8('String');
end;
```

### 1.5 GUID to RawUtf8

| Function        | Type      | Description                            | Unit               |
|-----------------|-----------|----------------------------------------|--------------------|
| GuidToRawUtf8   | function  | Convert GUID to RawUtf8 (38 chars)     | mormot.core.text   |
| ToUtf8          | function  | Generic GUID to RawUtf8 (36 chars)     | mormot.core.text   |
| ToUtf8          | procedure | Convert GUID to var result             | mormot.core.text   |
| NotNullGuidToUtf8 | function | Convert non-null GUID to RawUtf8       | mormot.core.text   |
| GuidToText      | procedure | Write GUID to buffer                   | mormot.core.text   |
| GuidToShort     | procedure | Convert to TShort32                    | mormot.core.text   |

**Important:** `GuidToRawUtf8` returns **38 characters WITH braces** `{...}`, while `ToUtf8(TGuid)` returns **36 characters WITHOUT braces**.

**Examples:**

```pascal
var
  G: TGuid;
  S: RawUtf8;
  Buf: array[0..39] of AnsiChar;
  Short: TShort32;
begin
  G := StringToGuid('{12345678-1234-1234-1234-123456789ABC}');

  // GuidToRawUtf8 - WITH braces (38 chars)
  S := GuidToRawUtf8(G);
  // S = '{12345678-1234-1234-1234-123456789ABC}'

  // ToUtf8(TGuid) - WITHOUT braces (36 chars)
  S := ToUtf8(G);
  // S = '12345678-1234-1234-1234-123456789ABC'

  // ToUtf8 - procedure version
  ToUtf8(G, S);

  // NotNullGuidToUtf8
  S := NotNullGuidToUtf8(G);

  // GuidToText - write to buffer
  GuidToText(@Buf, @G);

  // GuidToShort - convert to TShort32
  GuidToShort(G, Short);
end;
```

### 1.6 UCS4/Special Encoding to RawUtf8

| Function               | Type      | Description                            | Unit                 |
|------------------------|-----------|----------------------------------------|----------------------|
| Ucs4ToUtf8             | function  | Convert UCS4 codepoint to UTF-8 buffer | mormot.core.unicode  |
| Ucs4ArrayToUtf8        | function  | Convert UCS-4 array to RawUtf8         | mormot.core.unicode  |
| RawUcs4ToUtf8          | function  | Convert RawUcs4 array to RawUtf8       | mormot.core.unicode  |
| RawUcs4ToUtf8          | procedure | Convert UCS4 array to var result       | mormot.core.unicode  |
| Utf16SurrogateToUtf8   | function  | Convert UTF-16 surrogate pair to UTF-8 | mormot.core.unicode  |
| Utf16HiCharToUtf8      | function  | Convert high UTF-16 char to UTF-8      | mormot.core.unicode  |
| IsoUcsToUtf8           | function  | Convert ISO/UCS codepoint to UTF-8     | mormot.core.unicode  |
| JsonUnicodeEscapeToUtf8| function  | Convert JSON \uXXXX escape to UTF-8    | mormot.core.json     |

**Examples:**

```pascal
var
  S: RawUtf8;
  CodePoint: cardinal;
  Ucs4Arr: array of cardinal;
  RawUcs4Arr: RawUcs4;
  Buf: array[0..7] of AnsiChar;
  Len: PtrInt;
begin
  // Ucs4ToUtf8 - single codepoint
  CodePoint := $0041;  // 'A'
  Len := Ucs4ToUtf8(CodePoint, @Buf);

  CodePoint := $1F600;  // Emoji
  Len := Ucs4ToUtf8(CodePoint, @Buf);

  // Ucs4ArrayToUtf8
  SetLength(Ucs4Arr, 3);
  Ucs4Arr[0] := $0048;  // 'H'
  Ucs4Arr[1] := $0069;  // 'i'
  Ucs4Arr[2] := $0021;  // '!'
  S := Ucs4ArrayToUtf8(@Ucs4Arr[0], Length(Ucs4Arr));
  // S = 'Hi!'

  // RawUcs4ToUtf8
  S := RawUcs4ToUtf8(RawUcs4Arr);
  RawUcs4ToUtf8(@RawUcs4Arr[0], Length(RawUcs4Arr), S);

  // Utf16SurrogateToUtf8 - surrogate pair
  Len := Utf16SurrogateToUtf8(@Buf, $D83D, $DE00);

  // Utf16HiCharToUtf8 - convert high UTF-16 char (>= $80)
  var
    HiChar: WideChar;
  begin
    HiChar := WideChar($00E9);  // 'e' with acute
    Len := Utf16HiCharToUtf8(@Buf, ord(HiChar));
    // Buf now contains UTF-8 encoding of the character
  end;

  // IsoUcsToUtf8
  Len := IsoUcsToUtf8($00E9, @Buf);  // 'e' with acute

  // JsonUnicodeEscapeToUtf8 - convert \uXXXX escape sequence
  var
    JsonEsc: PUtf8Char;
    OutBuf: array[0..7] of AnsiChar;
  begin
    JsonEsc := PUtf8Char('0048');  // Points to hex digits after \u
    Len := JsonUnicodeEscapeToUtf8(@OutBuf, JsonEsc);
    // OutBuf = 'H' (single char), Len = 1
  end;
end;
```

### 1.7 Special Types to RawUtf8

| Function              | Type      | Description                            | Unit                   |
|-----------------------|-----------|----------------------------------------|------------------------|
| RttiKindToUtf8        | function  | Convert RTTI kind to RawUtf8           | mormot.core.rtti       |
| BcdToUtf8             | function  | Convert BCD to RawUtf8                 | mormot.db.rad          |
| BcdToUtf8             | procedure | Convert BCD to var result              | mormot.db.rad          |
| ToUtf8 (TSignAlgo)    | function  | Convert TSignAlgo to RawUtf8           | mormot.crypt.secure    |
| ToUtf8 (THashAlgo)    | function  | Convert THashAlgo to RawUtf8           | mormot.crypt.secure    |
| ToUtf8 (TExprParserResult) | function | Convert TExprParserResult to RawUtf8 | mormot.core.search     |

**Examples:**

```pascal
var
  S: RawUtf8;
  SignAlgo: TSignAlgo;
  HashAlgo: THashAlgo;
  ExprResult: TExprParserResult;
  Bcd: TBcd;
begin
  // RttiKindToUtf8 - convert RTTI kind enum value to text
  var
    Kind: TRttiKind;
    KindName: RawUtf8;
  begin
    Kind := rkInteger;
    KindName := GetEnumNameTrimed(TypeInfo(TRttiKind), ord(Kind));
    // KindName = 'Integer'
  end;

  // BcdToUtf8 - convert Binary Coded Decimal to RawUtf8
  // (requires mormot.db.rad unit for TBcd support)
  Bcd := StrToBcd('12345.6789');
  S := BcdToUtf8(Bcd);
  // S = '12345.6789'

  // BcdToUtf8 - procedure version
  BcdToUtf8(Bcd, S);

  // ToUtf8 (TSignAlgo)
  SignAlgo := saSha256;
  S := ToUtf8(SignAlgo);
  // S = 'SHA256'

  // ToUtf8 (THashAlgo)
  HashAlgo := hfSHA256;
  S := ToUtf8(HashAlgo);
  // S = 'SHA256'

  // ToUtf8 (TExprParserResult) - expression parser result
  ExprResult := eprSuccess;
  S := ToUtf8(ExprResult);
  // S = 'Success'

  ExprResult := eprNoExpression;
  S := ToUtf8(ExprResult);
  // S = 'NoExpression'
end;
```

---

## 2. Type Conversion - From RawUtf8

### 2.1 RawUtf8 to Integer/Number

| Function          | Type      | Description                            | Unit               |
|-------------------|-----------|----------------------------------------|--------------------|
| Utf8ToInteger     | function  | Convert RawUtf8 to integer             | mormot.core.base   |
| Utf8ToInteger     | function  | Convert with min/max bounds            | mormot.core.base   |
| Utf8ToInt64       | function  | Convert RawUtf8 to Int64               | mormot.core.base   |
| GetInteger        | function  | Fast integer parsing from PUtf8Char    | mormot.core.text   |
| GetInt64          | function  | Fast 64-bit parsing                    | mormot.core.text   |
| GetCardinal       | function  | Fast unsigned parsing                  | mormot.core.text   |
| Utf8ToFloatNan    | function  | Convert to float, detect NaN/Inf       | mormot.core.text   |
| RawUtf8ToFloatNan | function  | Convert RawUtf8 to TFloatNan           | mormot.core.text   |

**Examples:**

```pascal
var
  S: RawUtf8;
  I: PtrInt;
  I64: Int64;
  C: cardinal;
  P: PUtf8Char;
  FN: TFloatNan;
begin
  // Utf8ToInteger
  S := '42';
  I := Utf8ToInteger(S);          // I = 42
  I := Utf8ToInteger(S, -1);      // with default
  I := Utf8ToInteger(S, 0, 100, -1); // with bounds

  // Utf8ToInt64
  S := '9223372036854775807';
  I64 := Utf8ToInt64(S);
  I64 := Utf8ToInt64(S, -999);    // with default

  // GetInteger - fast parsing
  S := '12345';
  P := pointer(S);
  I := GetInteger(P);

  // GetInt64
  S := '9876543210';
  P := pointer(S);
  I64 := GetInt64(P);

  // GetCardinal
  S := '4294967295';
  P := pointer(S);
  C := GetCardinal(P);

  // Utf8ToFloatNan
  S := '3.14159';
  FN := Utf8ToFloatNan(pointer(S), Length(S));

  S := 'NaN';
  FN := Utf8ToFloatNan(pointer(S), Length(S));

  // RawUtf8ToFloatNan
  S := '-Infinity';
  FN := RawUtf8ToFloatNan(S);
end;
```

### 2.2 RawUtf8 to String/Unicode

| Function                  | Type      | Description                            | Unit                 |
|---------------------------|-----------|----------------------------------------|----------------------|
| Utf8ToString              | function  | Convert RawUtf8 to native string       | mormot.core.unicode  |
| Utf8ToStringVar           | procedure | Convert RawUtf8 to var string          | mormot.core.unicode  |
| Utf8ToFileName            | procedure | Convert RawUtf8 to TFileName           | mormot.core.unicode  |
| Utf8ToWideString          | function  | Convert RawUtf8 to WideString          | mormot.core.unicode  |
| Utf8ToWideString          | procedure | Convert RawUtf8 to var WideString      | mormot.core.unicode  |
| Utf8ToSynUnicode          | function  | Convert RawUtf8 to SynUnicode          | mormot.core.unicode  |
| Utf8ToSynUnicode          | procedure | Convert RawUtf8 to var SynUnicode      | mormot.core.unicode  |
| Utf8ToWideChar            | function  | Convert UTF-8 to wide char buffer      | mormot.core.unicode  |
| Utf8ToUnicodeLength       | function  | Calculate Unicode length from UTF-8    | mormot.core.unicode  |
| Utf8DecodeToString        | function  | Decode UTF-8 buffer to string          | mormot.core.unicode  |
| Utf8DecodeToUnicodeString | function  | Decode UTF-8 to UnicodeString          | mormot.core.unicode  |
| Utf8DecodeToUnicode       | function  | Decode UTF-8 to temp Unicode buffer    | mormot.core.unicode  |

**Examples:**

```pascal
var
  U: RawUtf8;
  S: string;
  W: WideString;
  SU: SynUnicode;
  US: UnicodeString;
  FN: TFileName;
  Len: PtrInt;
begin
  U := 'UTF-8 String';

  // Utf8ToString
  S := Utf8ToString(U);
  Utf8ToStringVar(U, S);

  // Utf8ToFileName
  Utf8ToFileName(U, FN);

  // Utf8ToWideString
  W := Utf8ToWideString(U);
  Utf8ToWideString(U, W);

  // Utf8ToSynUnicode
  SU := Utf8ToSynUnicode(U);
  Utf8ToSynUnicode(U, SU);

  // Utf8ToWideChar
  // Len := Utf8ToWideChar(@WideBuf, pointer(U), Length(U));

  // Utf8ToUnicodeLength
  Len := Utf8ToUnicodeLength(pointer(U));

  // Utf8DecodeToString
  S := Utf8DecodeToString(pointer(U), Length(U));

  // Utf8DecodeToUnicodeString
  US := Utf8DecodeToUnicodeString(U);

  // Utf8DecodeToUnicode - decode to temporary Unicode buffer
  var
    Tmp: TSynTempBuffer;
    UniLen: PtrInt;
  begin
    UniLen := Utf8DecodeToUnicode(pointer(U), Length(U), Tmp);
    // Tmp.buf contains PWideChar, UniLen = character count
    // Use the Unicode data...
    Tmp.Done;  // Release temporary buffer
  end;
end;
```

### 2.3 RawUtf8 to ANSI

| Function        | Type      | Description                            | Unit                 |
|-----------------|-----------|----------------------------------------|----------------------|
| Utf8ToWinAnsi   | function  | Convert RawUtf8 to WinAnsi             | mormot.core.unicode  |
| Utf8ToWinAnsi   | function  | Convert PUtf8Char to WinAnsi           | mormot.core.unicode  |
| Utf8ToWinPChar  | function  | Convert UTF-8 to WinAnsi PChar         | mormot.core.unicode  |
| Utf8ToAnsi      | function  | Convert with explicit codepage         | mormot.core.unicode  |
| Utf8ToConsole   | function  | Convert RawUtf8 to console encoding    | mormot.core.os       |
| Utf8ToRawUtf8   | procedure | Copy PUtf8Char to RawUtf8              | mormot.core.unicode  |

**Examples:**

```pascal
var
  U: RawUtf8;
  A: WinAnsiString;
  R: RawByteString;
begin
  U := 'UTF-8 text';

  // Utf8ToWinAnsi
  A := Utf8ToWinAnsi(U);
  A := Utf8ToWinAnsi(pointer(U));

  // Utf8ToWinPChar - convert UTF-8 to WinAnsi PChar buffer
  var
    Tmp: TSynTempBuffer;
    WinP: PAnsiChar;
  begin
    WinP := Utf8ToWinPChar(pointer(U), Tmp);
    // WinP points to WinAnsi text in Tmp buffer
    // Use WinP...
    Tmp.Done;  // Release buffer when done
  end;

  // Utf8ToAnsi - explicit codepage
  R := Utf8ToAnsi(U, 1251);

  // Utf8ToConsole
  WriteLn(Utf8ToConsole(U));

  // Utf8ToRawUtf8
  Utf8ToRawUtf8(pointer(U), R);
end;
```

### 2.4 RawUtf8 to Variant/GUID

| Function         | Type      | Description                            | Unit                  |
|------------------|-----------|----------------------------------------|-----------------------|
| RawUtf8ToVariant | procedure | Convert RawUtf8 to Variant             | mormot.core.base      |
| RawUtf8ToVariant | procedure | Convert PUtf8Char to Variant           | mormot.core.base      |
| RawUtf8ToVariant | function  | Convert RawUtf8 to Variant result      | mormot.core.base      |
| RawUtf8ToVariant | procedure | Convert with ExpectType option         | mormot.core.variants  |
| RawUtf8ToGuid    | function  | Convert RawUtf8 to GUID                | mormot.core.text      |
| RawUtf8ToGuid    | function  | Convert with success flag              | mormot.core.text      |
| TextToGuid       | function  | Parse GUID from text buffer            | mormot.core.text      |

**Examples:**

```pascal
var
  S: RawUtf8;
  V: Variant;
  G: TGuid;
  P: PUtf8Char;
  Success: boolean;
begin
  S := 'To Variant';

  // RawUtf8ToVariant
  RawUtf8ToVariant(S, V);
  V := RawUtf8ToVariant(S);
  RawUtf8ToVariant(pointer(S), Length(S), V);

  // RawUtf8ToGuid
  S := '{12345678-1234-1234-1234-123456789ABC}';
  G := RawUtf8ToGuid(S);
  Success := RawUtf8ToGuid(S, G);

  // TextToGuid
  P := pointer(S);
  if TextToGuid(P, @G) <> nil then
    // Successfully parsed
end;
```

### 2.5 RawUtf8 to UCS4/Special

| Function          | Type      | Description                            | Unit                 |
|-------------------|-----------|----------------------------------------|----------------------|
| Utf8ToUcs4        | function  | Convert UTF-8 to UCS-4 array           | mormot.core.unicode  |
| Utf8ToRawUcs4     | function  | Convert RawUtf8 to UCS4 array          | mormot.core.unicode  |
| Utf8ToRawUcs4     | procedure | Convert UTF-8 buffer to UCS4 array     | mormot.core.unicode  |
| NextUtf8Ucs4      | function  | Get next UCS-4 codepoint from UTF-8    | mormot.core.unicode  |
| TryUtf8ToBcd      | function  | Try convert RawUtf8 to BCD             | mormot.db.rad        |
| RttiKindFromUtf8  | function  | Convert RawUtf8 to RTTI kind           | mormot.core.rtti     |

**Examples:**

```pascal
var
  S: RawUtf8;
  Ucs4: TIntegerDynArray;
  RawUcs4Arr: RawUcs4;
  P: PUtf8Char;
  CodePoint: cardinal;
begin
  // Utf8ToUcs4
  S := 'Hello';
  Ucs4 := Utf8ToUcs4(S);

  // Utf8ToRawUcs4
  RawUcs4Arr := Utf8ToRawUcs4(S);
  Utf8ToRawUcs4(pointer(S), Length(S), RawUcs4Arr);

  // NextUtf8Ucs4 - iterate codepoints
  S := 'ABC';
  P := pointer(S);
  while P^ <> #0 do
  begin
    CodePoint := NextUtf8Ucs4(P);
    // Process each codepoint
  end;

  // TryUtf8ToBcd - try to convert RawUtf8 to BCD
  // (requires mormot.db.rad unit)
  var
    Bcd: TBcd;
  begin
    S := '12345.6789';
    if TryUtf8ToBcd(pointer(S), Length(S), Bcd) then
      // Bcd now contains the decimal value
    else
      // Conversion failed
  end;

  // RttiKindFromUtf8 - convert RawUtf8 to RTTI kind enum
  var
    Kind: TRttiKind;
  begin
    S := 'Integer';
    Kind := RttiKindFromUtf8(S);
    // Kind = rkInteger

    S := 'String';
    Kind := RttiKindFromUtf8(S);
    // Kind = rkLString or rkUString depending on platform
  end;
end;
```

---

## 3. UTF-8 Validation and Detection

| Function                       | Type      | Description                            | Unit                  |
|--------------------------------|-----------|----------------------------------------|-----------------------|
| IsValidUtf8                    | function  | Check if buffer is valid UTF-8         | mormot.core.unicode   |
| IsValidUtf8                    | function  | Check if RawUtf8 is valid UTF-8        | mormot.core.unicode   |
| IsValidUtf8Pas                 | function  | Pascal implementation of UTF-8 check   | mormot.core.unicode   |
| IsValidUtf8Small               | function  | Fast check for small buffers (< 8)     | mormot.core.unicode   |
| IsValidUtf8NotVoid             | function  | Check valid UTF-8 without embedded #0  | mormot.core.unicode   |
| IsValidUtf8Ptr                 | function  | Check UTF-8 from null-terminated ptr   | mormot.core.unicode   |
| IsValidUtf8WithoutControlChars | function  | Check valid UTF-8 without control chars| mormot.core.unicode   |
| DetectRawUtf8                  | function  | Detect if raw buffer is UTF-8 encoded  | mormot.core.unicode   |
| IsContentUtf8                  | function  | Check content is UTF-8 format          | mormot.core.buffers   |
| IsAnsiCompatible               | function  | Check if UTF-8 is ASCII compatible     | mormot.core.unicode   |

**Important:** `IsValidUtf8NotVoid` checks for **embedded null characters (#0)**, not for empty strings.

**Examples:**

```pascal
var
  S: RawUtf8;
  R: RawByteString;
  Len: PtrInt;
begin
  // IsValidUtf8
  S := 'Hello World';
  Assert(IsValidUtf8(S) = true);
  Assert(IsValidUtf8(pointer(S), Length(S)) = true);

  // IsValidUtf8Pas - pure Pascal
  Assert(IsValidUtf8Pas(pointer(S), Length(S)) = true);

  // IsValidUtf8Small - optimized for < 8 chars
  S := 'Short';
  Assert(IsValidUtf8Small(pointer(S), Length(S)) = true);

  // IsValidUtf8NotVoid
  S := 'Content';
  Assert(IsValidUtf8NotVoid(S) = true);

  // IsValidUtf8Ptr - null-terminated
  if IsValidUtf8Ptr(pointer(S), Len) then
    // Len = string length

  // IsValidUtf8WithoutControlChars
  S := 'No control chars';
  Assert(IsValidUtf8WithoutControlChars(pointer(S), Length(S)) = true);

  S := 'With'#9'Tab';
  Assert(IsValidUtf8WithoutControlChars(pointer(S), Length(S)) = false);

  // DetectRawUtf8
  R := 'Plain ASCII';
  if DetectRawUtf8(R) then
    // Detected as UTF-8

  // IsContentUtf8
  if IsContentUtf8(pointer(S), Length(S)) then
    // Content is UTF-8

  // IsAnsiCompatible
  S := 'Pure ASCII text';
  Assert(IsAnsiCompatible(S) = true);
end;
```

---

## 4. UTF-8 String Manipulation

### 4.1 Truncation/Length Operations

| Function                   | Type      | Description                            | Unit                 |
|----------------------------|-----------|----------------------------------------|----------------------|
| Utf8TruncateToUnicodeLength| function  | Truncate to max Unicode char count     | mormot.core.unicode  |
| Utf8TruncateToLength       | function  | Truncate to max byte length            | mormot.core.unicode  |
| Utf8TruncatedLength        | function  | Get truncated length for max bytes     | mormot.core.unicode  |
| Utf8FirstLineToUtf16Length | function  | Get UTF-16 length of first line        | mormot.core.unicode  |

**Examples:**

```pascal
var
  S: RawUtf8;
  Len: PtrInt;
begin
  // Utf8TruncateToUnicodeLength
  S := 'Hello World Unicode';
  if Utf8TruncateToUnicodeLength(S, 5) then
    // S = 'Hello'

  // Utf8TruncateToLength
  S := 'Hello World';
  if Utf8TruncateToLength(S, 5) then
    // S = 'Hello'

  // Utf8TruncatedLength
  Len := Utf8TruncatedLength(S, 5);
  Len := Utf8TruncatedLength(pointer(S), Length(S), 5);

  // Utf8FirstLineToUtf16Length
  S := 'First line'#13#10'Second line';
  Len := Utf8FirstLineToUtf16Length(pointer(S), Length(S));
end;
```

### 4.2 Append/Buffer Operations

| Function                | Type      | Description                            | Unit                 |
|-------------------------|-----------|----------------------------------------|----------------------|
| Append                  | procedure | Append string to RawUtf8               | mormot.core.text     |
| AppendBufferToUtf8      | procedure | Append buffer to RawUtf8               | mormot.core.base     |
| AppendShortToUtf8       | procedure | Append ShortString to RawUtf8          | mormot.core.base     |
| AppendRawUtf8ToBuffer   | function  | Append RawUtf8 to buffer               | mormot.core.buffers  |
| AppendBuffersToRawUtf8  | procedure | Append multiple buffers to RawUtf8     | mormot.core.buffers  |
| AppendCharOnceToRawUtf8 | function  | Append char if not already present     | mormot.core.buffers  |

**Examples:**

```pascal
var
  S: RawUtf8;
  Short: ShortString;
begin
  // Append
  S := 'Hello';
  Append(S, ' World');
  // S = 'Hello World'

  Append(S, [' ', 'More', ' ', 'Text']);
  // S = 'Hello World More Text'

  // AppendBufferToUtf8
  S := 'Hello';
  AppendBufferToUtf8(PUtf8Char(' World'), 6, S);

  // AppendShortToUtf8
  S := 'Prefix';
  Short := 'Suffix';
  AppendShortToUtf8(Short, S);
  // S = 'PrefixSuffix'

  // AppendRawUtf8ToBuffer - append RawUtf8 to existing buffer
  var
    Buf: array[0..255] of AnsiChar;
    P: PAnsiChar;
  begin
    P := @Buf;
    S := 'Hello';
    P := AppendRawUtf8ToBuffer(P, S);
    // P now points past appended text
    S := ' World';
    P := AppendRawUtf8ToBuffer(P, S);
    // Buf = 'Hello World'
  end;

  // AppendBuffersToRawUtf8 - append multiple buffers
  var
    Buf1, Buf2: RawByteString;
  begin
    Buf1 := 'First';
    Buf2 := 'Second';
    S := '';
    AppendBuffersToRawUtf8(S, [pointer(Buf1), pointer(Buf2)],
                              [Length(Buf1), Length(Buf2)]);
    // S = 'FirstSecond'
  end;

  // AppendCharOnceToRawUtf8
  S := 'path/to/file';
  if AppendCharOnceToRawUtf8(S, '/') then
    // S = 'path/to/file/'
end;
```

### 4.3 Case Conversion

| Function            | Type      | Description                            | Unit                 |
|---------------------|-----------|----------------------------------------|----------------------|
| UpperCaseU          | function  | Convert to uppercase                   | mormot.core.unicode  |
| LowerCaseU          | function  | Convert to lowercase                   | mormot.core.unicode  |
| ConvertCaseUtf8     | function  | Convert case of UTF-8 string           | mormot.core.unicode  |
| Utf8UpperCopy       | function  | Copy UTF-8 converting to uppercase     | mormot.core.unicode  |
| Utf8UpperCopy255    | function  | Copy to ShortString converting to upper| mormot.core.unicode  |
| Utf8UpperReference  | function  | Convert to uppercase using reference   | mormot.core.unicode  |

**Examples:**

```pascal
var
  S: RawUtf8;
  Src, Dest: array[0..255] of AnsiChar;
  Short: ShortString;
  Len: PtrInt;
begin
  // UpperCaseU
  S := 'hello world';
  S := UpperCaseU(S);             // S = 'HELLO WORLD'

  // LowerCaseU
  S := 'HELLO WORLD';
  S := LowerCaseU(S);             // S = 'hello world'

  // ConvertCaseUtf8
  Len := ConvertCaseUtf8(@Src, NormToUpperByte);

  // Utf8UpperCopy
  S := 'hello';
  Move(S[1], Src, Length(S));
  Src[Length(S)] := #0;
  Utf8UpperCopy(@Dest, @Src, Length(S));
  // Dest = 'HELLO'

  // Utf8UpperCopy255
  Len := Utf8UpperCopy255(@Short, pointer(S), Length(S));

  // Utf8UpperReference - convert to uppercase using reference table
  S := 'hello world';
  if Utf8UpperReference(pointer(S)) then
    // S converted in-place to uppercase
  // Note: only works for ASCII chars, returns false for non-ASCII
end;
```

### 4.4 Trim Operations

| Function    | Type      | Description                            | Unit                 |
|-------------|-----------|----------------------------------------|----------------------|
| TrimU       | function  | Trim whitespace                        | mormot.core.unicode  |
| TrimLeftU   | function  | Trim left whitespace                   | mormot.core.unicode  |
| TrimRightU  | function  | Trim right whitespace                  | mormot.core.unicode  |

**Examples:**

```pascal
var
  S: RawUtf8;
begin
  // TrimU - trim both sides
  S := '  spaced text  ';
  S := TrimU(S);                  // S = 'spaced text'

  // TrimLeftU - trim left only
  S := '  left spaced';
  S := TrimLeftU(S);              // S = 'left spaced'

  // TrimRightU - trim right only
  S := 'right spaced  ';
  S := TrimRightU(S);             // S = 'right spaced'
end;
```

### 4.5 Unique/Ensure Operations

| Function                 | Type      | Description                            | Unit                 |
|--------------------------|-----------|----------------------------------------|----------------------|
| UniqueRawUtf8            | function  | Make RawUtf8 unique (copy-on-write)    | mormot.core.base     |
| UniqueRawUtf8ZeroToTilde | procedure | Make unique, replace #0 with `~`       | mormot.core.unicode  |
| EnsureRawUtf8            | function  | Ensure string is valid RawUtf8         | mormot.core.base     |
| FastAssignUtf8           | procedure | Fast assign without ref count          | mormot.core.base     |

**Examples:**

```pascal
var
  S, S2: RawUtf8;
  R: RawByteString;
  P: PUtf8Char;
begin
  // UniqueRawUtf8
  S := 'Shared String';
  S2 := S;
  P := UniqueRawUtf8(S);

  // UniqueRawUtf8ZeroToTilde
  // IMPORTANT: Direct assignment like S := 'Hello'#0'World' does NOT work correctly
  // because RawUtf8 will truncate at the #0. Use RawByteString + SetString instead:
  var
    Bin: RawByteString;
  begin
    Bin := 'Hello'#0'World';
    SetString(S, PAnsiChar(pointer(Bin)), Length(Bin));
    // Now S correctly contains 11 bytes including the #0
    UniqueRawUtf8ZeroToTilde(S);
    // S = 'Hello~World'
  end;

  // EnsureRawUtf8
  R := 'Some raw bytes';
  if EnsureRawUtf8(R) then
    // R now has UTF-8 codepage

  if EnsureRawUtf8(R, 1252) then
    // Converted from Windows-1252

  // FastAssignUtf8
  FastAssignUtf8(S2, pointer(S));
end;
```

---

## 5. RawUtf8 Dynamic Array Operations

| Function               | Type      | Description                            | Unit                 |
|------------------------|-----------|----------------------------------------|----------------------|
| AddRawUtf8             | function  | Add item to RawUtf8 dynamic array      | mormot.core.unicode  |
| AddRawUtf8             | procedure | Add item at index position             | mormot.core.unicode  |
| AddSortedRawUtf8       | function  | Add item keeping sorted order          | mormot.core.unicode  |
| DeleteRawUtf8          | procedure | Delete item from array                 | mormot.core.unicode  |
| DeleteRawUtf8          | procedure | Delete with count update               | mormot.core.unicode  |
| FindRawUtf8            | function  | Find value in array                    | mormot.core.unicode  |
| FindNonVoidRawUtf8     | function  | Find string in non-void array          | mormot.core.base     |
| FindNonVoidRawUtf8I    | function  | Find string, case insensitive          | mormot.core.base     |
| QuickSortRawUtf8       | procedure | QuickSort RawUtf8 array                | mormot.core.unicode  |
| DeduplicateRawUtf8     | function  | Remove duplicates from array           | mormot.core.unicode  |
| RawUtf8DynArrayEquals  | function  | Compare two arrays for equality        | mormot.core.unicode  |
| RawUtf8DynArrayContains| function  | Check if array contains value          | mormot.core.unicode  |
| RawUtf8DynArraySame    | function  | Check arrays have same content         | mormot.core.unicode  |
| SumRawUtf8Length       | function  | Sum of all string lengths              | mormot.core.unicode  |
| RawUtf8DynArrayClear   | procedure | Clear all strings in array             | mormot.core.rtti     |
| IsRawUtf8DynArray      | function  | Check if TypeInfo is TRawUtf8DynArray  | mormot.core.rtti     |
| TRawUtf8DynArrayFrom   | function  | Create array from values               | mormot.core.unicode  |

**Examples:**

```pascal
var
  A, B: TRawUtf8DynArray;
  Idx: PtrInt;
  Count: integer;
begin
  // AddRawUtf8
  Idx := AddRawUtf8(A, 'First');
  Idx := AddRawUtf8(A, 'Second');

  Count := 0;
  SetLength(A, 10);
  AddRawUtf8(A, Count, 'Item');

  // FindRawUtf8
  Idx := FindRawUtf8(A, 'First', true);   // case sensitive
  Idx := FindRawUtf8(A, 'FIRST', false);  // case insensitive

  // FindNonVoidRawUtf8 - search for a string in array of non-empty strings
  // IMPORTANT: The array must contain non-empty strings only.
  // This function is used internally for property name lookups.
  var
    SearchStr: RawUtf8;
  begin
    A := TRawUtf8DynArrayFrom(['Name', 'Value', 'Count']);  // All non-empty!
    SearchStr := 'Value';
    Idx := FindNonVoidRawUtf8(pointer(A), pointer(SearchStr),
                               Length(SearchStr), Length(A));
    // Idx = 1 (found 'Value' at index 1)
  end;

  // FindNonVoidRawUtf8I - case insensitive search
  var
    SearchStr2: RawUtf8;
  begin
    A := TRawUtf8DynArrayFrom(['Name', 'Value', 'Count']);
    SearchStr2 := 'VALUE';  // uppercase
    Idx := FindNonVoidRawUtf8I(pointer(A), pointer(SearchStr2),
                                Length(SearchStr2), Length(A));
    // Idx = 1 (matches 'Value' case-insensitively)
  end;

  // DeleteRawUtf8
  DeleteRawUtf8(A, 0);

  // QuickSortRawUtf8
  A := TRawUtf8DynArrayFrom(['Charlie', 'Alpha', 'Bravo']);
  QuickSortRawUtf8(A, 0, High(A), false);

  // AddSortedRawUtf8
  Count := Length(A);
  AddSortedRawUtf8(A, Count, 'Beta', nil, -1, nil);

  // DeduplicateRawUtf8
  DeduplicateRawUtf8(A);

  // RawUtf8DynArrayEquals
  B := TRawUtf8DynArrayFrom(['One', 'Two']);
  Assert(RawUtf8DynArrayEquals(A, B) = false);

  // RawUtf8DynArrayContains
  if RawUtf8DynArrayContains(A, 'Alpha', true) then
    // Found

  // RawUtf8DynArraySame - check if arrays have same elements (order ignored)
  A := TRawUtf8DynArrayFrom(['One', 'Two', 'Three']);
  B := TRawUtf8DynArrayFrom(['Two', 'Three', 'One']);
  if RawUtf8DynArraySame(A, B) then
    // Arrays contain same elements (regardless of order)

  // SumRawUtf8Length - requires pointer and count parameters
  Idx := SumRawUtf8Length(pointer(A), Length(A));

  // RawUtf8DynArrayClear
  RawUtf8DynArrayClear(A);

  // IsRawUtf8DynArray - check if TypeInfo is for TRawUtf8DynArray
  if IsRawUtf8DynArray(TypeInfo(TRawUtf8DynArray)) then
    // True - it is a RawUtf8 dynamic array type

  if not IsRawUtf8DynArray(TypeInfo(TIntegerDynArray)) then
    // False - not a RawUtf8 dynamic array

  // TRawUtf8DynArrayFrom
  A := TRawUtf8DynArrayFrom(['One', 'Two', 'Three']);
end;
```

---

## 6. UTF-8 Comparison Functions

### 6.1 Standard Comparison

| Function              | Type      | Description                            | Unit                 |
|-----------------------|-----------|----------------------------------------|----------------------|
| Utf8IComp             | function  | Case-insensitive UTF-8 comparison      | mormot.core.unicode  |
| Utf8ILComp            | function  | Case-insensitive with length           | mormot.core.unicode  |
| Utf8CompareOS         | function  | OS-level UTF-8 comparison              | mormot.core.unicode  |
| Utf8CompareIOS        | function  | OS-level case-insensitive comparison   | mormot.core.unicode  |
| Utf8ICompReference    | function  | Reference implementation of IComp      | mormot.core.unicode  |
| Utf8ILCompReference   | function  | Reference implementation of ILComp     | mormot.core.unicode  |
| StrComp               | function  | Case-sensitive comparison              | mormot.core.base     |
| StrIComp              | function  | Case-insensitive comparison            | mormot.core.base     |
| SortDynArrayPUtf8Char | function  | Compare PUtf8Char for sorting          | mormot.core.base     |
| SortDynArrayPUtf8CharI| function  | Case-insensitive PUtf8Char sort compare| mormot.core.unicode  |

**Examples:**

```pascal
var
  Cmp: PtrInt;
  S1, S2: RawUtf8;
begin
  S1 := 'HELLO';
  S2 := 'hello';

  // Utf8IComp - case insensitive
  Cmp := Utf8IComp(pointer(S1), pointer(S2));
  // Cmp = 0 (equal)

  // Utf8ILComp - with lengths
  Cmp := Utf8ILComp(pointer(S1), pointer(S2), 5, 5);

  // Utf8CompareOS - OS-level
  Cmp := Utf8CompareOS(pointer(S1), pointer(S2));

  // Utf8CompareIOS - OS-level case-insensitive
  Cmp := Utf8CompareIOS(pointer(S1), pointer(S2));

  // StrComp - case sensitive
  S1 := 'ABC';
  S2 := 'ABC';
  Cmp := StrComp(pointer(S1), pointer(S2));
  // Cmp = 0 (equal)

  S2 := 'abc';
  Cmp := StrComp(pointer(S1), pointer(S2));
  // Cmp <> 0 (different)

  // StrIComp - case insensitive
  Cmp := StrIComp(pointer(S1), pointer(S2));
  // Cmp = 0 (equal)

  // SortDynArrayPUtf8Char
  Cmp := SortDynArrayPUtf8Char(S1, S2);

  // SortDynArrayPUtf8CharI
  Cmp := SortDynArrayPUtf8CharI(S1, S2);

  // Utf8ICompReference - reference implementation for testing
  S1 := 'Hello';
  S2 := 'HELLO';
  Cmp := Utf8ICompReference(pointer(S1), pointer(S2));
  // Cmp = 0 (equal, case-insensitive)

  // Utf8ILCompReference - reference implementation with lengths
  Cmp := Utf8ILCompReference(pointer(S1), pointer(S2), 5, 5);
  // Cmp = 0 (equal)
end;
```

### 6.2 ORM Comparison Functions

| Function            | Type      | Description                            | Unit               |
|---------------------|-----------|----------------------------------------|--------------------|
| Utf8CompareRecord   | function  | Compare record IDs as UTF-8            | mormot.orm.base    |
| Utf8CompareBoolean  | function  | Compare boolean values as UTF-8        | mormot.orm.base    |
| Utf8CompareUInt32   | function  | Compare UInt32 values as UTF-8         | mormot.orm.base    |
| Utf8CompareInt64    | function  | Compare Int64 values as UTF-8          | mormot.orm.base    |
| Utf8CompareCurr64   | function  | Compare Currency values as UTF-8       | mormot.orm.base    |
| Utf8CompareDouble   | function  | Compare Double values as UTF-8         | mormot.orm.base    |
| Utf8CompareIso8601  | function  | Compare ISO8601 dates as UTF-8         | mormot.orm.base    |

**Examples:**

```pascal
var
  Cmp: PtrInt;
  S1, S2: RawUtf8;
begin
  // Utf8CompareRecord
  S1 := '123';
  S2 := '456';
  Cmp := Utf8CompareRecord(pointer(S1), pointer(S2));

  // Utf8CompareBoolean
  S1 := 'true';
  S2 := 'false';
  Cmp := Utf8CompareBoolean(pointer(S1), pointer(S2));

  // Utf8CompareUInt32
  S1 := '100';
  S2 := '200';
  Cmp := Utf8CompareUInt32(pointer(S1), pointer(S2));

  // Utf8CompareInt64 - compare Int64 values as UTF-8
  S1 := '-9223372036854775808';
  S2 := '9223372036854775807';
  Cmp := Utf8CompareInt64(pointer(S1), pointer(S2));
  // Cmp < 0 (S1 is smaller)

  // Utf8CompareCurr64 - compare Currency values as UTF-8
  S1 := '1234.5678';
  S2 := '9876.5432';
  Cmp := Utf8CompareCurr64(pointer(S1), pointer(S2));
  // Cmp < 0 (S1 is smaller)

  // Utf8CompareDouble
  S1 := '3.14159';
  S2 := '2.71828';
  Cmp := Utf8CompareDouble(pointer(S1), pointer(S2));

  // Utf8CompareIso8601
  S1 := '2024-01-15T10:30:00';
  S2 := '2024-01-15T14:30:00';
  Cmp := Utf8CompareIso8601(pointer(S1), pointer(S2));
end;
```

### 6.3 Prefix Matching (Idem Functions)

Case-insensitive prefix matching and property name comparison functions. The `up` parameter must be **UPPERCASE**.

| Function                    | Type     | Description                              | Unit                |
|-----------------------------|----------|------------------------------------------|---------------------|
| IdemPropName                | function | Case-insensitive property name compare   | mormot.core.unicode |
| IdemPropNameU               | function | RawUtf8 property name compare            | mormot.core.unicode |
| IdemPropNameUSameLenNotNull | function | Fast same-length property compare        | mormot.core.unicode |
| IdemPChar                   | function | Check prefix match (up must be UPPER)    | mormot.core.unicode |
| IdemPCharU                  | function | UTF-8 prefix match with accents          | mormot.core.unicode |
| IdemPCharW                  | function | Wide char prefix match                   | mormot.core.unicode |
| IdemPCharWithoutWhiteSpace  | function | Prefix match ignoring whitespace         | mormot.core.unicode |
| IdemPCharArray              | function | Find matching prefix in array            | mormot.core.unicode |
| IdemPPChar                  | function | Find in nil-terminated array             | mormot.core.unicode |
| IdemPCharSep                | function | Find in '\|' separated string            | mormot.core.unicode |
| IdemPCharArrayBy2           | function | Match 2-char prefixes                    | mormot.core.unicode |
| IdemFileExt                 | function | Match file extension                     | mormot.core.unicode |
| IdemFileExts                | function | Match multiple extensions                | mormot.core.unicode |
| IdemPCharAndGetNextItem     | function | Match prefix and get next item           | mormot.core.text    |
| IdemPCharAndGetNextLine     | function | Match prefix and get rest of line        | mormot.core.unicode |

**Examples:**

```pascal
var
  S: RawUtf8;
  P: PUtf8Char;
  Idx: PtrInt;
begin
  // IdemPropName - property name comparison (ASCII 7-bit, case-insensitive)
  if IdemPropName('FieldName', 'FIELDNAME') then  // true
    WriteLn('Properties match');

  // IdemPropNameU - RawUtf8 version
  if IdemPropNameU('UserName', 'username') then   // true
    WriteLn('Same property');

  // IdemPChar - prefix matching (up must be UPPERCASE)
  P := PUtf8Char('Content-Type: application/json');
  if IdemPChar(P, 'CONTENT-TYPE') then
    WriteLn('Is Content-Type header');

  // IdemPChar for HTTP method detection
  P := PUtf8Char('GET /index.html HTTP/1.1');
  if IdemPChar(P, 'GET') then
    WriteLn('HTTP GET request');

  // IdemPCharU - UTF-8 with accent support (slower)
  P := PUtf8Char('Café au lait');
  if IdemPCharU(P, 'CAFE') then  // true, é treated as E
    WriteLn('Match with accents');

  // IdemPCharWithoutWhiteSpace - ignore spaces in input
  P := PUtf8Char('  Content  Type');
  if IdemPCharWithoutWhiteSpace(P, 'CONTENTTYPE') then
    WriteLn('Match ignoring spaces');

  // IdemPCharArray - find matching prefix, returns index (-1 if none)
  P := PUtf8Char('POST /api/users');
  case IdemPCharArray(P, ['GET', 'POST', 'PUT', 'DELETE']) of
    0: WriteLn('GET');
    1: WriteLn('POST');    // matches this
    2: WriteLn('PUT');
    3: WriteLn('DELETE');
  else
    WriteLn('Unknown');
  end;

  // IdemPPChar - faster with nil-terminated array
  const
    METHODS: array[0..4] of PAnsiChar = ('GET', 'POST', 'PUT', 'DELETE', nil);
  Idx := IdemPPChar(P, @METHODS);
  // Idx = 1 (POST)

  // IdemPCharSep - find in '|' separated string (must end with '|')
  P := PUtf8Char('two');
  Idx := IdemPCharSep(P, 'ZERO|ONE|TWO|THREE|');
  // Idx = 2

  // IdemFileExt - file extension matching (extup includes dot, UPPERCASE)
  P := PUtf8Char('document.PDF');
  if IdemFileExt(P, '.PDF') then
    WriteLn('Is PDF file');

  // IdemFileExts - multiple extensions, returns index
  P := PUtf8Char('image.png');
  case IdemFileExts(P, ['.JPG', '.PNG', '.GIF']) of
    0: WriteLn('JPEG');
    1: WriteLn('PNG');     // matches this
    2: WriteLn('GIF');
  end;

  // IdemPCharAndGetNextItem - match and extract next item
  P := PUtf8Char('name=John Doe');
  if IdemPCharAndGetNextItem(P, 'NAME=', S, #0) then
    WriteLn('Name: ', S);  // 'John Doe'
end;
```

**Quick Reference:**

| Function           | Returns        | Use Case                              |
|--------------------|----------------|---------------------------------------|
| IdemPropName       | boolean        | Property/identifier comparison        |
| IdemPChar          | boolean        | Check string starts with prefix       |
| IdemPCharArray     | integer (-1..) | Find which prefix matches             |
| IdemPPChar         | PtrInt (-1..)  | Faster array search (nil-terminated)  |
| IdemPCharSep       | PtrInt (-1..)  | Search in '\|' delimited string       |
| IdemFileExt        | boolean        | Check file extension                  |
| IdemFileExts       | integer (-1..) | Find which extension matches          |

---

## 7. UTF-8 Search/Locate Functions

| Function                   | Type      | Description                            | Unit                 |
|----------------------------|-----------|----------------------------------------|----------------------|
| PosEx                      | function  | Find substring position                | mormot.core.base     |
| PosI                       | function  | Case-insensitive find                  | mormot.core.unicode  |
| FindUtf8                   | function  | Find UTF-8 substring (case-insensitive)| mormot.core.unicode  |
| ContainsUtf8               | function  | Check if text contains substring       | mormot.core.unicode  |
| FindPropName               | function  | Find property name                     | mormot.core.text     |
| GetNextUtf8Upper           | function  | Get next uppercased UTF-8 char         | mormot.core.unicode  |
| FindNextUtf8WordBegin      | function  | Find next word boundary                | mormot.core.unicode  |
| FastLocatePUtf8CharSorted  | function  | Binary search in sorted array          | mormot.core.unicode  |
| FastFindPUtf8CharSorted    | function  | Fast find in sorted array              | mormot.core.unicode  |
| FastFindUpperPUtf8CharSorted | function | Fast find uppercase in sorted          | mormot.core.unicode  |
| FastFindIndexedPUtf8Char   | function  | Find with index table                  | mormot.core.unicode  |
| ScanUtf8                   | function  | Scan UTF-8 with format pattern         | mormot.core.search   |
| SoundExUtf8                | function  | Compute SoundEx value for UTF-8        | mormot.core.search   |

**Examples:**

```pascal
var
  S, Sub: RawUtf8;
  A: TRawUtf8DynArray;
  Pos: PtrInt;
begin
  // PosEx - find substring (1-based)
  S := 'Hello World Hello';
  Sub := 'World';
  Pos := PosEx(Sub, S);           // Pos = 7
  Pos := PosEx('Hello', S, 8);    // Pos = 13

  // PosI - case-insensitive
  // IMPORTANT: Second parameter is RawUtf8, not pointer
  S := 'Hello World';
  Sub := 'WORLD';
  Pos := PosI(pointer(Sub), S);   // Note: S is RawUtf8, not pointer(S)

  // FindUtf8 - find substring with case conversion table
  var
    P: PUtf8Char;
    Found: PUtf8Char;
  begin
    S := 'Hello World';
    P := pointer(S);
    Found := FindUtf8(P, pointer('world'), Length('world'));
    if Found <> nil then
      // Found points to 'World' in S
  end;

  // ContainsUtf8
  S := 'The quick brown fox';
  if ContainsUtf8(pointer(S), PUtf8Char('quick')) then
    // Found

  // FindPropName - find property name in list
  var
    PropNames: array[0..2] of RawUtf8;
    PropIdx: integer;
  begin
    PropNames[0] := 'name';
    PropNames[1] := 'age';
    PropNames[2] := 'city';
    PropIdx := FindPropName(@PropNames, Length(PropNames), 'age', 3);
    // PropIdx = 1
  end;

  // GetNextUtf8Upper - get next uppercase UTF-8 character
  var
    P2: PUtf8Char;
    Upper: cardinal;
  begin
    S := 'hello';
    P2 := pointer(S);
    Upper := GetNextUtf8Upper(P2);
    // Upper = ord('H'), P2 now points to 'ello'
  end;

  // FindNextUtf8WordBegin - find next word boundary
  var
    WordStart: PUtf8Char;
  begin
    S := 'hello world test';
    WordStart := pointer(S);
    WordStart := FindNextUtf8WordBegin(WordStart);
    // WordStart points to 'world test'
  end;

  // FastLocatePUtf8CharSorted
  A := TRawUtf8DynArrayFrom(['Alpha', 'Beta', 'Delta', 'Gamma']);
  QuickSortRawUtf8(A, 0, High(A), false);
  Pos := FastLocatePUtf8CharSorted(pointer(A), High(A), 'Beta', nil);

  // FastFindPUtf8CharSorted
  Pos := FastFindPUtf8CharSorted(pointer(A), High(A), 'Delta');

  // FastFindUpperPUtf8CharSorted - find uppercase match in sorted array
  A := TRawUtf8DynArrayFrom(['ALPHA', 'BETA', 'DELTA', 'GAMMA']);
  QuickSortRawUtf8(A, 0, High(A), false);
  Pos := FastFindUpperPUtf8CharSorted(pointer(A), High(A), 'beta', 4);
  // Pos = index of 'BETA' (case-insensitive match)

  // FastFindIndexedPUtf8Char - find with index table for O(1) lookup
  var
    IndexTable: TCardinalDynArray;
  begin
    // Create index table for faster lookup
    SetLength(IndexTable, 256);  // 256 = first char hash
    // ... populate index table ...
    Pos := FastFindIndexedPUtf8Char(pointer(A), High(A),
      pointer(IndexTable), 'Delta', 5);
  end;

  // ScanUtf8 - scan UTF-8 with format pattern
  var
    Name: RawUtf8;
    Age: integer;
  begin
    S := 'John is 30 years old';
    if ScanUtf8(pointer(S), '% is % years old', [@Name, @Age]) = 2 then
      // Name = 'John', Age = 30
  end;

  // SoundExUtf8 - compute phonetic SoundEx value
  var
    SoundEx1, SoundEx2: cardinal;
  begin
    SoundEx1 := SoundExUtf8(pointer(RawUtf8('Robert')));
    SoundEx2 := SoundExUtf8(pointer(RawUtf8('Rupert')));
    if SoundEx1 = SoundEx2 then
      // Phonetically similar names
  end;
end;
```

---

## 8. Formatting Functions

| Function        | Type      | Description                            | Unit                 |
|-----------------|-----------|----------------------------------------|----------------------|
| FormatUtf8      | function  | Format string with arguments           | mormot.core.text     |
| FormatUtf8      | procedure | Format to var result                   | mormot.core.text     |
| FormatUtf8Raw   | function  | Raw format without extended types      | mormot.core.text     |
| Make            | function  | Build string from parts                | mormot.core.text     |
| RandomUtf8      | function  | Generate random UTF-8 string           | mormot.core.text     |
| BinToHex        | function  | Binary to hexadecimal                  | mormot.core.text     |
| HexToBin        | function  | Hexadecimal to binary                  | mormot.core.text     |
| crc32cUtf8ToHex | function  | CRC32c of UTF-8 string as hex          | mormot.core.text     |
| RawUtf8OfChar   | function  | Create RawUtf8 of repeated char        | mormot.core.unicode  |

**Examples:**

```pascal
var
  S, Hex: RawUtf8;
  Bin: RawByteString;
  Data: array[0..3] of byte;
begin
  // FormatUtf8
  S := FormatUtf8('Hello %', ['World']);
  S := FormatUtf8('% + % = %', [1, 2, 3]);
  FormatUtf8('Name: %, Age: %', ['John', 30], S);

  // FormatUtf8Raw - faster, no TDocVariant support
  S := FormatUtf8Raw('Simple: %', [42]);

  // Make
  S := Make(['Hello', ' ', 'World', '!']);
  // S = 'Hello World!'

  // RandomUtf8
  S := RandomUtf8(10);

  // BinToHex
  Data[0] := $DE;
  Data[1] := $AD;
  Data[2] := $BE;
  Data[3] := $EF;
  Hex := BinToHex(@Data, 4);
  // Hex = 'DEADBEEF'

  // HexToBin
  Hex := 'CAFEBABE';
  SetLength(Bin, Length(Hex) div 2);
  if HexToBin(pointer(Hex), pointer(Bin), Length(Bin)) then
    // Bin = [$CA, $FE, $BA, $BE]

  // crc32cUtf8ToHex
  S := 'Hello World';
  Hex := crc32cUtf8ToHex(S);

  // RawUtf8OfChar
  S := RawUtf8OfChar('-', 40);
  // S = '----------------------------------------'
end;
```

---

## 9. CSV/Array Conversion

| Function                        | Type      | Description                            | Unit                  |
|---------------------------------|-----------|----------------------------------------|-----------------------|
| CsvToRawUtf8DynArray            | procedure | Parse CSV to RawUtf8 array             | mormot.core.text      |
| CsvToRawUtf8DynArray            | function  | Parse CSV, return array                | mormot.core.text      |
| RawUtf8ArrayToCsv               | function  | Convert array to CSV string            | mormot.core.text      |
| PRawUtf8ToCsv                   | procedure | Convert PPUtf8Char array to CSV        | mormot.core.text      |
| RawUtf8ArrayToQuotedCsv         | function  | Convert array to quoted CSV            | mormot.core.text      |
| SumRawUtf8Length                | function  | Sum of all element lengths             | mormot.core.text      |
| StringDynArrayToRawUtf8DynArray | procedure | Convert string array to RawUtf8 array  | mormot.core.unicode   |
| StringListToRawUtf8DynArray     | procedure | Convert TStrings to RawUtf8 array      | mormot.core.unicode   |
| VariantDynArrayToRawUtf8DynArray| procedure | Convert Variant array to RawUtf8 array | mormot.core.variants  |
| RawUtf8DynArrayToArrayOfConst   | function  | Convert RawUtf8 array to array of const| mormot.core.variants  |

**Examples:**

```pascal
var
  A: TRawUtf8DynArray;
  StrArr: TStringDynArray;
  VarArr: TVariantDynArray;
  StrList: TStringList;
  Csv, S: RawUtf8;
  TotalLen: PtrInt;
begin
  // CsvToRawUtf8DynArray
  Csv := 'one,two,three';
  CsvToRawUtf8DynArray(pointer(Csv), A, ',');
  A := CsvToRawUtf8DynArray('alpha;beta', ';');

  // RawUtf8ArrayToCsv
  S := RawUtf8ArrayToCsv(A, ',');
  S := RawUtf8ArrayToCsv(A, ';');

  // PRawUtf8ToCsv
  PRawUtf8ToCsv(pointer(A), Length(A), ';', S);

  // RawUtf8ArrayToQuotedCsv
  S := RawUtf8ArrayToQuotedCsv(A, ',', '"');
  // S = '"alpha","beta"'

  // SumRawUtf8Length - requires pointer and count
  TotalLen := SumRawUtf8Length(pointer(A), Length(A));

  // StringDynArrayToRawUtf8DynArray
  SetLength(StrArr, 2);
  StrArr[0] := 'First';
  StrArr[1] := 'Second';
  StringDynArrayToRawUtf8DynArray(StrArr, A);

  // StringListToRawUtf8DynArray
  StrList := TStringList.Create;
  try
    StrList.Add('Item1');
    StrList.Add('Item2');
    StringListToRawUtf8DynArray(StrList, A);
  finally
    StrList.Free;
  end;

  // VariantDynArrayToRawUtf8DynArray
  SetLength(VarArr, 2);
  VarArr[0] := 'VarOne';
  VarArr[1] := 123;
  VariantDynArrayToRawUtf8DynArray(VarArr, A);

  // RawUtf8DynArrayToArrayOfConst - convert to array of const for formatting
  var
    Args: TTVarRecDynArray;
    Formatted: RawUtf8;
  begin
    A := TRawUtf8DynArrayFrom(['Hello', 'World', '123']);
    Args := RawUtf8DynArrayToArrayOfConst(A);
    // Args can be used with FormatUtf8 or similar functions
    // Note: Args lifetime is tied to A - don't free A while using Args
  end;
end;
```

---

## 10. Exception Handling

| Function                   | Type           | Description                            | Unit               |
|----------------------------|----------------|----------------------------------------|--------------------|
| ESynException.CreateUtf8   | constructor    | Create exception with formatted message| mormot.core.base   |
| ESynException.RaiseUtf8    | class procedure| Raise exception with formatted message | mormot.core.base   |
| CreateUtf8                 | function       | Create exception (standalone)          | mormot.core.text   |
| CreateAfterSetMessageUtf8  | function       | Create exception after setting message | mormot.core.text   |
| RaiseUtf8                  | procedure      | Raise exception (standalone)           | mormot.core.text   |
| ExceptionUtf8              | function       | Format exception info as RawUtf8       | mormot.core.text   |
| WinApiErrorUtf8            | function       | Get Windows API error as RawUtf8       | mormot.core.os     |
| ObjectToJsonDebug          | function       | Object to JSON for debugging           | mormot.core.rtti   |

**Examples:**

```pascal
var
  E: Exception;
  S: RawUtf8;
begin
  // ESynException.CreateUtf8
  E := ESynException.CreateUtf8('Error: % at line %', ['Division by zero', 42]);
  E.Free;

  // ESynException.RaiseUtf8
  try
    ESynException.RaiseUtf8('Test error: %', [123]);
  except
    on Ex: ESynException do
      // Ex.Message = 'Test error: 123'
  end;

  // CreateUtf8 - standalone
  E := CreateUtf8(Exception, 'Error: %', [456]);
  E.Free;

  // RaiseUtf8 - standalone
  try
    RaiseUtf8(Exception, 'Error: %', [789]);
  except
    on Ex: Exception do
      // Handle
  end;

  // ExceptionUtf8
  try
    raise Exception.Create('Test');
  except
    on E: Exception do
      S := ExceptionUtf8(E);
  end;

  // WinApiErrorUtf8
  S := WinApiErrorUtf8(GetLastError);

  // CreateAfterSetMessageUtf8 - create exception after setting message
  var
    Ex: Exception;
  begin
    Ex := Exception.Create('');
    Ex.Message := 'Custom message';
    // CreateAfterSetMessageUtf8 is used internally to finalize exception creation
    // after the message has been set via other means
  end;

  // ObjectToJsonDebug - convert object to JSON for debugging
  var
    Obj: TStringList;
    JsonDebug: RawUtf8;
  begin
    Obj := TStringList.Create;
    try
      Obj.Add('item1');
      Obj.Add('item2');
      JsonDebug := ObjectToJsonDebug(Obj);
      // JsonDebug contains JSON representation of the object
      // Useful for logging and debugging
    finally
      Obj.Free;
    end;
  end;
end;
```

---

## 11. Date/Time ISO8601

| Function                      | Type      | Description                            | Unit                   |
|-------------------------------|-----------|----------------------------------------|------------------------|
| Iso8601ToDateTimePUtf8Char    | function  | Parse ISO8601 to TDateTime             | mormot.core.datetime   |
| Iso8601ToDateTimePUtf8CharVar | function  | Parse ISO8601 to var TDateTime         | mormot.core.datetime   |
| Iso8601ToDatePUtf8Char        | function  | Parse ISO8601 date only                | mormot.core.datetime   |
| Iso8601ToDatePUtf8CharVar     | function  | Parse date to var TDateTime            | mormot.core.datetime   |
| Iso8601ToTimePUtf8Char        | function  | Parse ISO8601 time only                | mormot.core.datetime   |
| Iso8601ToTimePUtf8CharVar     | function  | Parse time to var TDateTime            | mormot.core.datetime   |
| Iso8601ToTimeLogPUtf8Char     | function  | Parse ISO8601 to TTimeLog              | mormot.core.datetime   |
| DateTimeToIso8601             | function  | Convert TDateTime to ISO8601 string    | mormot.core.datetime   |
| DateToIso8601                 | function  | Convert TDateTime to ISO8601 date      | mormot.core.datetime   |
| TimeToIso8601                 | function  | Convert TDateTime to ISO8601 time      | mormot.core.datetime   |

**Examples:**

```pascal
var
  S: RawUtf8;
  DT: TDateTime;
  TL: TTimeLog;
  Success: boolean;
begin
  // Iso8601ToDateTimePUtf8Char
  S := '2024-01-15T14:30:00';
  DT := Iso8601ToDateTimePUtf8Char(pointer(S), Length(S));

  // Iso8601ToDateTimePUtf8CharVar
  Success := Iso8601ToDateTimePUtf8CharVar(pointer(S), Length(S), DT);

  // Iso8601ToDatePUtf8Char - returns boolean with var params
  // IMPORTANT: This function has multiple overloads.
  // The version with Year, Month, Day var params returns boolean:
  var
    Y, M, D: cardinal;
  begin
    S := '2024-12-25';
    if Iso8601ToDatePUtf8Char(pointer(S), Length(S), Y, M, D) then
    begin
      DT := EncodeDate(Y, M, D);
      // Y = 2024, M = 12, D = 25
    end;
  end;

  // Iso8601ToDatePUtf8CharVar - parse date with success flag
  S := '2024-12-25';
  if Iso8601ToDatePUtf8CharVar(pointer(S), Length(S), DT) then
    // DT now contains the date
  else
    // Invalid date format

  // Iso8601ToTimePUtf8Char
  S := '14:30:45';
  DT := Iso8601ToTimePUtf8Char(pointer(S), Length(S));

  // Iso8601ToTimePUtf8CharVar - parse time with success flag
  S := '14:30:45';
  if Iso8601ToTimePUtf8CharVar(pointer(S), Length(S), DT) then
    // DT now contains the time
  else
    // Invalid time format

  // Iso8601ToTimeLogPUtf8Char
  S := '2024-01-15T14:30:00';
  TL := Iso8601ToTimeLogPUtf8Char(pointer(S), Length(S));

  // DateTimeToIso8601
  DT := Now;
  S := DateTimeToIso8601(DT, true);
  // S = '2024-01-15T14:30:00'

  // DateToIso8601
  DT := Date;
  S := DateToIso8601(DT, true);
  // S = '2024-01-15'

  // TimeToIso8601
  DT := Time;
  S := TimeToIso8601(DT, true);
  // S = '14:30:00'
end;
```

---

## 12. Database Column Operations

| Function                    | Type      | Description                            | Unit                    |
|-----------------------------|-----------|----------------------------------------|-------------------------|
| GetFieldValue               | function  | Get field value as RawUtf8             | mormot.db.core          |
| ColumnUtf8                  | function  | Get column value as RawUtf8            | mormot.db.sql           |
| ColumnPUtf8                 | function  | Get column as PUtf8Char                | mormot.db.sql           |
| SQLite3ColumnText           | function  | Get SQLite3 column text                | mormot.db.raw.sqlite3   |
| FieldUtf8                   | function  | Get field by name as RawUtf8           | mormot.db.raw.sqlite3   |
| FieldPUtf8                  | function  | Get field by name as PUtf8Char         | mormot.db.raw.sqlite3   |
| RawUtf8ToSQlite3Context     | procedure | Set SQLite3 context from RawUtf8       | mormot.db.raw.sqlite3   |
| OCISTRToUtf8                | procedure | Convert Oracle string to RawUtf8       | mormot.db.sql.oracle    |
| NullableUtf8Text            | function  | Create nullable UTF-8 text             | mormot.db.core          |
| NullableUtf8TextIsEmptyOrNull | function | Check if nullable is empty/null        | mormot.db.core          |
| NullableUtf8TextToValue     | function  | Get value from nullable                | mormot.db.core          |

**Examples:**

```pascal
var
  Value: RawUtf8;
  Nullable: TNullableUtf8Text;
begin
  // ColumnUtf8
  // Value := Stmt.ColumnUtf8(0);
  // Value := Stmt.ColumnUtf8('username');

  // ColumnPUtf8
  // PValue := Stmt.ColumnPUtf8(0);

  // SQLite3ColumnText
  // Text := sqlite3_column_text(Stmt, 0);

  // FieldUtf8
  // Value := SQLite3Statement.FieldUtf8('fieldname');

  // FieldPUtf8 - get field by name as PUtf8Char pointer
  // var
  //   PVal: PUtf8Char;
  //   Len: integer;
  // begin
  //   PVal := SQLite3Statement.FieldPUtf8('fieldname', Len);
  //   // PVal points to field value, Len = string length
  // end;

  // RawUtf8ToSQlite3Context - set SQLite3 function result from RawUtf8
  // procedure MyScalarFunc(Context: TSqlite3FunctionContext;
  //   argc: integer; var argv: TSqlite3ValueArray); cdecl;
  // var
  //   ResultValue: RawUtf8;
  // begin
  //   ResultValue := 'computed result';
  //   RawUtf8ToSQlite3Context(Context, ResultValue);
  // end;

  // OCISTRToUtf8 - convert Oracle string to RawUtf8
  // (requires mormot.db.sql.oracle unit)
  // var
  //   OracleStr: pointer;  // POCIStmt result
  //   OracleLen: integer;
  //   Utf8Result: RawUtf8;
  // begin
  //   OCISTRToUtf8(OracleStr, OracleLen, Utf8Result, CP_UTF8);
  // end;

  // NullableUtf8Text
  Nullable := NullableUtf8Text('Some value');

  // NullableUtf8TextIsEmptyOrNull
  if not NullableUtf8TextIsEmptyOrNull(Nullable) then
  begin
    // NullableUtf8TextToValue
    Value := NullableUtf8TextToValue(Nullable);
  end;
end;
```

---

## 13. ORM Specific Functions

| Function                 | Type      | Description                            | Unit               |
|--------------------------|-----------|----------------------------------------|--------------------|
| IsRawUtf8PropInfo        | function  | Check if property is RawUtf8           | mormot.core.rtti   |
| RttiDecodePropUtf8       | function  | Decode property to RawUtf8             | mormot.core.rtti   |
| Utf8ContentType          | function  | Determine content type of UTF-8 field  | mormot.orm.base    |
| Utf8ContentNumberType    | function  | Determine number type of UTF-8         | mormot.orm.base    |
| FieldAsRawUtf8           | function  | Get ORM field as RawUtf8               | mormot.orm.base    |
| BlobFieldPropFromRawUtf8 | function  | Set blob field from RawUtf8            | mormot.orm.base    |
| BlobFieldPropFromUtf8    | function  | Set blob field from PUtf8Char          | mormot.orm.base    |
| NamesToRawUtf8DynArray   | function  | Convert names to RawUtf8 array         | mormot.orm.base    |

**Examples:**

```pascal
var
  S: RawUtf8;
  ContentType: TUtf8ContentType;
  NumberType: TUtf8ContentNumberType;
begin
  // IsRawUtf8PropInfo / RttiDecodePropUtf8
  // Used internally for RTTI processing

  // Utf8ContentType
  S := '12345';
  ContentType := Utf8ContentType(pointer(S));

  S := '3.14159';
  ContentType := Utf8ContentType(pointer(S));

  S := '2024-01-15';
  ContentType := Utf8ContentType(pointer(S));

  // Utf8ContentNumberType
  S := '42';
  NumberType := Utf8ContentNumberType(pointer(S));

  // FieldAsRawUtf8
  S := FieldAsRawUtf8(pointer(S), Length(S));

  // BlobFieldPropFromRawUtf8 - set blob field property from RawUtf8
  // Used internally for ORM blob handling
  // var
  //   BlobData: RawBlob;
  //   PropInfo: PRttiProp;
  //   Instance: TObject;
  // begin
  //   BlobFieldPropFromRawUtf8(Instance, PropInfo, 'base64data');
  // end;

  // BlobFieldPropFromUtf8 - set blob field from PUtf8Char
  // var
  //   PropInfo: PRttiProp;
  //   Instance: TObject;
  //   Data: PUtf8Char;
  //   DataLen: integer;
  // begin
  //   BlobFieldPropFromUtf8(Instance, PropInfo, Data, DataLen);
  // end;

  // NamesToRawUtf8DynArray - convert property names to array
  var
    Names: TRawUtf8DynArray;
  begin
    // Typically used with RTTI to get property names as array
    // Names := NamesToRawUtf8DynArray(TypeInfo(TSomeClass));
  end;
end;
```

---

## 14. File Operations

| Function             | Type      | Description                            | Unit                 |
|----------------------|-----------|----------------------------------------|----------------------|
| StringFromFile       | function  | Read file content as RawUtf8           | mormot.core.os       |
| FileFromString       | function  | Write RawUtf8 to file                  | mormot.core.os       |
| StringFromFiles      | function  | Read multiple files                    | mormot.core.os       |
| RawUtf8FromFile      | function  | Read file content as RawUtf8           | mormot.core.unicode  |
| AnyTextFileToRawUtf8 | function  | Read any text file as RawUtf8          | mormot.core.unicode  |

**Examples:**

```pascal
var
  Content: RawUtf8;
  Files: TFileNameDynArray;
  AllContent: TRawUtf8DynArray;
  Success: boolean;
begin
  // StringFromFile
  Content := StringFromFile('config.json');
  if Content <> '' then
    // File read successfully

  // FileFromString
  Content := '{"key": "value", "count": 42}';
  Success := FileFromString(Content, 'output.json');

  // StringFromFiles
  SetLength(Files, 2);
  Files[0] := 'file1.txt';
  Files[1] := 'file2.txt';
  AllContent := StringFromFiles(Files);

  // RawUtf8FromFile
  Content := RawUtf8FromFile('data.txt', false);

  // AnyTextFileToRawUtf8 - handles BOM detection
  Content := AnyTextFileToRawUtf8('document.txt', true);
end;
```

---

## 15. JSON Related

| Function               | Type      | Description                            | Unit               |
|------------------------|-----------|----------------------------------------|--------------------|
| JsonUnicodeEscape      | function  | Escape Unicode to \uXXXX               | mormot.core.json   |
| JsonUnicodeUnescape    | function  | Unescape \uXXXX to Unicode             | mormot.core.json   |
| JsonUnicodeEscapeToUtf8| function  | Convert JSON \uXXXX to UTF-8           | mormot.core.json   |
| RawUtf8ArrayToJson     | function  | Convert array to JSON                  | mormot.core.json   |
| JsonArrayToRawUtf8     | function  | Parse JSON array                       | mormot.core.json   |
| GetJsonItemAsRawUtf8   | function  | Get JSON item as RawUtf8               | mormot.core.json   |
| JsonEncodeArrayUtf8    | function  | Encode RawUtf8 array as JSON           | mormot.core.json   |

**Examples:**

```pascal
var
  S, Json, Item: RawUtf8;
  A: TRawUtf8DynArray;
  P: PUtf8Char;
begin
  // JsonUnicodeEscape - escape special chars for JSON
  var
    Escaped: RawUtf8;
    W: TJsonWriter;
  begin
    W := TJsonWriter.CreateOwnedStream;
    try
      W.AddJsonEscape(pointer(RawUtf8('Hello "World"')));
      Escaped := W.Text;
      // Escaped = 'Hello \"World\"'
    finally
      W.Free;
    end;
  end;

  // JsonUnicodeUnescape - convert \uXXXX back to characters
  var
    Unescaped: RawUtf8;
    JsonStr: RawUtf8;
  begin
    JsonStr := '"\u0048\u0065\u006C\u006C\u006F"';
    // Parse the JSON string to unescape
    Unescaped := JsonDecode(pointer(JsonStr));
    // Unescaped = 'Hello'
  end;

  // JsonUnicodeEscapeToUtf8 - convert \uXXXX escape to UTF-8
  var
    Buf: array[0..7] of AnsiChar;
    HexPtr: PUtf8Char;
    Len: integer;
  begin
    HexPtr := PUtf8Char('0048');  // 'H' in hex
    Len := JsonUnicodeEscapeToUtf8(@Buf, HexPtr);
    // Buf[0] = 'H', Len = 1
  end;

  // RawUtf8ArrayToJson
  SetLength(A, 3);
  A[0] := 'one';
  A[1] := 'two';
  A[2] := 'three';
  Json := RawUtf8ArrayToJson(A);
  // Json = '["one","two","three"]'

  // JsonArrayToRawUtf8
  Json := '["apple","banana","cherry"]';
  A := nil;
  JsonArrayToRawUtf8(pointer(Json), A);
  // A = ['apple', 'banana', 'cherry']

  // GetJsonItemAsRawUtf8
  Json := '["first", "second", "third"]';
  P := pointer(Json);
  Inc(P);  // Skip '['
  P := GetJsonItemAsRawUtf8(P, Item);
  // Item = 'first'

  // JsonEncodeArrayUtf8
  Json := JsonEncodeArrayUtf8(['one', 'two', 'three']);
  // Json = '["one","two","three"]'
end;
```
