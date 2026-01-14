# Chapter 12: Practical Examples

## Overview

This chapter provides comprehensive, real-world examples demonstrating common JSON processing patterns with mORMot 2 interfaces. Each example is complete and ready to adapt.

### Example Categories

- **Basic Operations**: Parse, build, transform JSON data
- **ORM Integration**: Queries, batch processing, reports
- **Advanced Applications**: Export, merge, nested structures
- **Error Handling**: Robust parsing and validation

## Basic Operations

### Example 1: Parse and Validate JSON

**Scenario**: Parse user JSON from API request and validate required fields.

```pascal
uses
  mormot.core.variants,
  mormot.core.base;

function ParseAndValidateUser(const jsonRequest: RawUtf8;
  out user: IDocDict; out error: RawUtf8): boolean;
const
  REQUIRED_FIELDS: array[0..2] of RawUtf8 = ('username', 'email', 'password');
var
  field: RawUtf8;
begin
  result := false;
  user := DocDict(jsonRequest);

  // Check parse success
  if user.Len = 0 then
  begin
    error := 'Invalid JSON format';
    Exit;
  end;

  // Validate required fields
  for field in REQUIRED_FIELDS do
  begin
    if not user.Exists(field) then
    begin
      error := Format('Missing required field: %s', [field]);
      Exit;
    end;

    if user.U[field] = '' then
    begin
      error := Format('Field "%s" cannot be empty', [field]);
      Exit;
    end;
  end;

  // Validate email format
  if Pos('@', user.U['email']) = 0 then
  begin
    error := 'Invalid email format';
    Exit;
  end;

  // Validate password length
  if Length(user.U['password']) < 8 then
  begin
    error := 'Password must be at least 8 characters';
    Exit;
  end;

  result := true;
end;

// Usage
var
  user: IDocDict;
  error: RawUtf8;
  jsonRequest: RawUtf8;
begin
  jsonRequest := '{"username":"alice","email":"alice@example.com","password":"secret123"}';

  if ParseAndValidateUser(jsonRequest, user, error) then
  begin
    WriteLn('User validated: ', user.U['username']);
    // Proceed with registration
  end
  else
    WriteLn('Validation error: ', error);
end;
```

### Example 2: Build JSON Response

**Scenario**: Build standard API response with data, status, and metadata.

```pascal
function BuildApiResponse(success: boolean;
  const data: variant = null;
  const errorMsg: RawUtf8 = '';
  statusCode: integer = 200): RawUtf8;
var
  response: IDocDict;
begin
  response := DocDict([
    'success', success,
    'statusCode', statusCode,
    'timestamp', DateTimeToIso8601(NowUtc, true)
  ]);

  if success then
  begin
    if not VarIsNull(data) then
      response.Value['data'] := data;
  end
  else
  begin
    response.U['error'] := errorMsg;
  end;

  result := response.Json;
end;

// Usage - Success Response
var
  users: IDocList;
  response: RawUtf8;
begin
  users := DocList([
    DocDict(['id', 1, 'name', 'Alice']).AsVariant,
    DocDict(['id', 2, 'name', 'Bob']).AsVariant
  ]);

  response := BuildApiResponse(true, users.AsVariant);
  WriteLn(response);
  // {"success":true,"statusCode":200,"timestamp":"2025-12-24T10:30:00Z","data":[...]}
end;

// Usage - Error Response
begin
  response := BuildApiResponse(false, null, 'User not found', 404);
  WriteLn(response);
  // {"success":false,"statusCode":404,"timestamp":"2025-12-24T10:30:00Z","error":"User not found"}
end;
```

> **Note:** This example uses `IDocDict` which is suitable for general application code.
> For **SOA interface-based services**, prefer `RawJson` with `JsonEncode()` for better performance.
> See [FAQ Q16](JSON-13-FAQ#q16-should-i-use-idocdictidoclist-in-soa-service-methods) for details.

### Example 3: Transform Data Structure

**Scenario**: Transform array of objects into different structure.

```pascal
function TransformOrdersToSummary(const orders: IDocList): IDocDict;
var
  order: IDocDict;
  summary: IDocDict;
  total: currency;
  count: integer;
  statusCounts: IDocDict;
  status: RawUtf8;
begin
  summary := DocDict;
  statusCounts := DocDict;
  total := 0;
  count := 0;

  for order in orders.Objects do
  begin
    // Sum totals
    total := total + order.C['amount'];
    Inc(count);

    // Count by status
    status := order.U['status'];
    if statusCounts.Exists(status) then
      statusCounts.I[status] := statusCounts.I[status] + 1
    else
      statusCounts.I[status] := 1;
  end;

  // Build summary
  summary.I['totalOrders'] := count;
  summary.C['totalAmount'] := total;
  summary.F['averageAmount'] := total / count;
  summary.Value['statusBreakdown'] := statusCounts.AsVariant;

  result := summary;
end;

// Usage
var
  orders, result: IDocList;
  summary: IDocDict;
begin
  orders := DocList([
    DocDict(['id', 1, 'amount', 100.00, 'status', 'completed']).AsVariant,
    DocDict(['id', 2, 'amount', 150.00, 'status', 'completed']).AsVariant,
    DocDict(['id', 3, 'amount', 200.00, 'status', 'pending']).AsVariant
  ]);

  summary := TransformOrdersToSummary(orders);
  WriteLn(summary.ToJson(jsonHumanReadable));
  {
    "totalOrders": 3,
    "totalAmount": 450.00,
    "averageAmount": 150.00,
    "statusBreakdown": {
      "completed": 2,
      "pending": 1
    }
  }
end;
```

### Example 4: Filter and Map

**Scenario**: Filter list by criteria and transform results.

```pascal
function FilterAndMapProducts(const products: IDocList;
  minPrice: currency; maxPrice: currency): IDocList;
var
  product, mapped: IDocDict;
  filtered: IDocList;
  price: currency;
begin
  filtered := DocList;

  for product in products.Objects do
  begin
    price := product.C['price'];

    // Filter by price range
    if (price >= minPrice) and (price <= maxPrice) then
    begin
      // Map to simplified structure
      mapped := DocDict([
        'id', product.I['id'],
        'name', product.U['name'],
        'price', price,
        'discount', CalculateDiscount(price),
        'finalPrice', price * (1 - CalculateDiscount(price))
      ]);

      filtered.AppendDoc(mapped);
    end;
  end;

  result := filtered;
end;

function CalculateDiscount(price: currency): double;
begin
  if price >= 200 then
    result := 0.20
  else if price >= 100 then
    result := 0.10
  else
    result := 0.05;
end;

// Usage
var
  products, filtered: IDocList;
begin
  products := DocList([
    DocDict(['id', 1, 'name', 'Widget A', 'price', 50.00]).AsVariant,
    DocDict(['id', 2, 'name', 'Widget B', 'price', 150.00]).AsVariant,
    DocDict(['id', 3, 'name', 'Widget C', 'price', 250.00]).AsVariant
  ]);

  filtered := FilterAndMapProducts(products, 100, 300);
  WriteLn(filtered.ToJson(jsonHumanReadable));
  {
    [
      {
        "id": 2,
        "name": "Widget B",
        "price": 150.00,
        "discount": 0.10,
        "finalPrice": 135.00
      },
      {
        "id": 3,
        "name": "Widget C",
        "price": 250.00,
        "discount": 0.20,
        "finalPrice": 200.00
      }
    ]
  }
end;
```

## ORM Integration Examples

### Example 5: Query Users with Filtering

**Scenario**: Query users from database with filtering and transformation.

```pascal
uses
  mormot.orm.core,
  mormot.core.variants;

function QueryActiveUsers(orm: TRestOrm; department: RawUtf8): IDocList;
var
  users: IDocList;
  user, enhanced: IDocDict;
  result: IDocList;
begin
  // Query from database using optimized parser
  users := DocListFromResults(
    orm.RetrieveListJson(TUser,
      'active=? AND department=?',
      [true, department])
  );

  if users.Len = 0 then
  begin
    result := DocList;
    Exit(result);
  end;

  result := DocList;

  // Enhance with computed fields
  for user in users.Objects do
  begin
    enhanced := user.Copy;

    // Add full name
    enhanced.U['fullName'] := Format('%s %s',
      [user.U['firstName'], user.U['lastName']]);

    // Add age from birthdate
    enhanced.I['age'] := YearsBetween(Now,
      Iso8601ToDateTime(user.U['birthdate']));

    // Remove sensitive fields
    enhanced.Del('password');
    enhanced.Del('ssn');

    result.AppendDoc(enhanced);
  end;
end;

// Usage
var
  orm: TRestOrm;
  users: IDocList;
begin
  users := QueryActiveUsers(orm, 'Engineering');

  WriteLn(Format('Found %d active users', [users.Len]));

  for dict in users.Objects do
    WriteLn(Format('  %s (%d years)',
      [dict.U['fullName'], dict.I['age']]));
end;
```

### Example 6: Batch Insert with Validation

**Scenario**: Batch insert records with validation and error tracking.

```pascal
type
  TBatchInsertResult = record
    successCount: integer;
    errorCount: integer;
    errors: IDocList;
  end;

function BatchInsertProducts(orm: TRestOrm;
  const products: IDocList): TBatchInsertResult;
var
  product: IDocDict;
  productRecord: TOrmProduct;
  idx: integer;
  errorInfo: IDocDict;
begin
  result.successCount := 0;
  result.errorCount := 0;
  result.errors := DocList;

  productRecord := TOrmProduct.Create;
  try
    idx := 0;

    for product in products.Objects do
    begin
      Inc(idx);

      // Validate
      if not product.Exists('name') or (product.U['name'] = '') then
      begin
        Inc(result.errorCount);
        result.errors.AppendDoc(DocDict([
          'index', idx,
          'error', 'Missing or empty name field',
          'data', product.AsVariant
        ]));
        Continue;
      end;

      if product.C['price'] <= 0 then
      begin
        Inc(result.errorCount);
        result.errors.AppendDoc(DocDict([
          'index', idx,
          'error', 'Price must be positive',
          'data', product.AsVariant
        ]));
        Continue;
      end;

      // Map to ORM record
      productRecord.Name := product.U['name'];
      productRecord.Price := product.C['price'];
      productRecord.InStock := product.B['inStock'];
      productRecord.Category := product.U['category'];

      // Insert
      try
        if orm.Add(productRecord, true) > 0 then
          Inc(result.successCount)
        else
        begin
          Inc(result.errorCount);
          result.errors.AppendDoc(DocDict([
            'index', idx,
            'error', 'Database insert failed',
            'data', product.AsVariant
          ]));
        end;
      except
        on E: Exception do
        begin
          Inc(result.errorCount);
          result.errors.AppendDoc(DocDict([
            'index', idx,
            'error', E.Message,
            'data', product.AsVariant
          ]));
        end;
      end;
    end;
  finally
    productRecord.Free;
  end;
end;

// Usage
var
  products: IDocList;
  batchResult: TBatchInsertResult;
begin
  // Create products with nested DocDict using .AsVariant
  products := DocList([
    DocDict(['name', 'Product A', 'price', 99.99, 'inStock', true]).AsVariant,
    DocDict(['name', '', 'price', 50.00, 'inStock', true]).AsVariant,           // Error: empty name
    DocDict(['name', 'Product C', 'price', -10.00, 'inStock', false]).AsVariant, // Error: negative price
    DocDict(['name', 'Product D', 'price', 150.00, 'inStock', true]).AsVariant
  ]);

  batchResult := BatchInsertProducts(orm, products);

  WriteLn(Format('Success: %d, Errors: %d',
    [batchResult.successCount, batchResult.errorCount]));

  if batchResult.errorCount > 0 then
  begin
    WriteLn('Errors:');
    WriteLn(batchResult.errors.ToJson(jsonHumanReadable));
  end;
end;
```

### Example 7: Generate Report

**Scenario**: Generate sales report with aggregations.

```pascal
function GenerateSalesReport(orm: TRestOrm;
  startDate, endDate: TDateTime): IDocDict;
var
  orders: IDocList;
  order: IDocDict;
  report: IDocDict;
  byCategory: IDocDict;
  topProducts: IDocList;
  productSales: IDocDict;
  totalRevenue: currency;
  category, productName: RawUtf8;
  amount, productTotal: currency;
begin
  // Query orders in date range
  orders := DocListFromResults(
    orm.RetrieveListJson(TOrder,
      'orderDate>=? AND orderDate<=?',
      [DateTimeToIso8601(startDate), DateTimeToIso8601(endDate)])
  );

  report := DocDict;
  byCategory := DocDict;
  productSales := DocDict;
  totalRevenue := 0;

  // Process orders
  for order in orders.Objects do
  begin
    amount := order.C['amount'];
    category := order.U['category'];
    productName := order.U['productName'];

    // Total revenue
    totalRevenue := totalRevenue + amount;

    // Revenue by category
    if byCategory.Exists(category) then
      byCategory.C[category] := byCategory.C[category] + amount
    else
      byCategory.C[category] := amount;

    // Sales by product
    if productSales.Exists(productName) then
      productSales.C[productName] := productSales.C[productName] + amount
    else
      productSales.C[productName] := amount;
  end;

  // Sort products by sales
  topProducts := DocList;
  for productName in productSales.Keys do
  begin
    topProducts.AppendDoc(DocDict([
      'product', productName,
      'revenue', productSales.C[productName]
    ]));
  end;
  topProducts.SortByKeyValue('revenue', true);  // Descending

  // Build report
  report.I['orderCount'] := orders.Len;
  report.C['totalRevenue'] := totalRevenue;
  report.F['averageOrderValue'] := totalRevenue / orders.Len;
  report.Value['revenueByCategory'] := byCategory.AsVariant;
  report.Value['topProducts'] := topProducts.Copy(0, 10).AsVariant;  // Top 10
  report.U['periodStart'] := DateTimeToIso8601(startDate);
  report.U['periodEnd'] := DateTimeToIso8601(endDate);

  result := report;
end;

// Usage
var
  report: IDocDict;
begin
  report := GenerateSalesReport(orm,
    EncodeDate(2025, 1, 1),
    EncodeDate(2025, 12, 31));

  WriteLn('Sales Report:');
  WriteLn(report.ToJson(jsonHumanReadable));

  // Export to file
  FileFromString(
    report.ToJson(jsonHumanReadable),
    'sales-report-2025.json');
end;
```

### Example 8: Paginated Results

**Scenario**: Implement pagination for large result sets.

```pascal
type
  TPaginatedResult = record
    data: IDocList;
    page: integer;
    pageSize: integer;
    totalItems: integer;
    totalPages: integer;
    hasNext: boolean;
    hasPrevious: boolean;
  end;

function GetPaginatedUsers(orm: TRestOrm;
  page: integer = 1;
  pageSize: integer = 20): TPaginatedResult;
var
  allUsers: IDocList;
  startIdx, endIdx: integer;
begin
  // Get total count
  result.totalItems := orm.TableRowCount(TUser);
  result.totalPages := (result.totalItems + pageSize - 1) div pageSize;
  result.page := page;
  result.pageSize := pageSize;

  // Validate page
  if (page < 1) or (page > result.totalPages) then
  begin
    result.data := DocList;
    result.hasNext := false;
    result.hasPrevious := false;
    Exit;
  end;

  // Calculate range
  startIdx := (page - 1) * pageSize;
  endIdx := startIdx + pageSize - 1;

  // Query with LIMIT/OFFSET
  allUsers := DocListFromResults(
    orm.RetrieveListJson(TUser, '', [],
      Format('LIMIT %d OFFSET %d', [pageSize, startIdx]))
  );

  result.data := allUsers;
  result.hasNext := page < result.totalPages;
  result.hasPrevious := page > 1;
end;

function PaginatedResultToJson(const pr: TPaginatedResult): RawUtf8;
var
  response: IDocDict;
begin
  response := DocDict([
    'data', pr.data.AsVariant,
    'pagination', DocDict([
      'page', pr.page,
      'pageSize', pr.pageSize,
      'totalItems', pr.totalItems,
      'totalPages', pr.totalPages,
      'hasNext', pr.hasNext,
      'hasPrevious', pr.hasPrevious
    ]).AsVariant
  ]);

  result := response.Json;
end;

// Usage
var
  pageResult: TPaginatedResult;
  jsonResponse: RawUtf8;
begin
  // Get page 2
  pageResult := GetPaginatedUsers(orm, 2, 20);

  jsonResponse := PaginatedResultToJson(pageResult);

  WriteLn(Format('Page %d of %d (%d items)',
    [pageResult.page, pageResult.totalPages, pageResult.totalItems]));

  // Send to client
  SendHttpResponse(jsonResponse);
end;
```

## Advanced Applications

### Example 9: Export to Multiple Formats

**Scenario**: Export data to JSON, CSV, and XML formats.

```pascal
procedure ExportToJson(const data: IDocList; const filename: string);
begin
  FileFromString(data.ToJson(jsonHumanReadable), filename);
  WriteLn('Exported to JSON: ', filename);
end;

procedure ExportToCsv(const data: IDocList; const filename: string);
var
  csv: TStringList;
  dict: IDocDict;
  keys: array of RawUtf8;
  key: RawUtf8;
  header, line: RawUtf8;
  i: integer;
begin
  if data.Len = 0 then Exit;

  csv := TStringList.Create;
  try
    // Get keys from first object
    dict := data.D[0];
    SetLength(keys, dict.Len);
    i := 0;
    for key in dict.Keys do
    begin
      keys[i] := key;
      Inc(i);
    end;

    // Write header
    header := '';
    for i := 0 to High(keys) do
    begin
      if i > 0 then
        header := header + ',';
      header := header + keys[i];
    end;
    csv.Add(header);

    // Write rows
    for dict in data.Objects do
    begin
      line := '';
      for i := 0 to High(keys) do
      begin
        if i > 0 then
          line := line + ',';
        line := line + QuotedStr(dict.U[keys[i]]);
      end;
      csv.Add(line);
    end;

    csv.SaveToFile(filename);
    WriteLn('Exported to CSV: ', filename);
  finally
    csv.Free;
  end;
end;

procedure ExportToXml(const data: IDocList; const filename: string);
var
  xml: RawUtf8;
  dict: IDocDict;
  key: RawUtf8;
begin
  xml := '<?xml version="1.0" encoding="UTF-8"?>'#13#10'<data>'#13#10;

  for dict in data.Objects do
  begin
    xml := xml + '  <item>'#13#10;
    for key in dict.Keys do
    begin
      xml := xml + Format('    <%s>%s</%s>'#13#10,
        [key, XmlEscape(dict.U[key]), key]);
    end;
    xml := xml + '  </item>'#13#10;
  end;

  xml := xml + '</data>';

  FileFromString(xml, filename);
  WriteLn('Exported to XML: ', filename);
end;

function XmlEscape(const s: RawUtf8): RawUtf8;
begin
  result := StringReplaceAll(s, '&', '&amp;');
  result := StringReplaceAll(result, '<', '&lt;');
  result := StringReplaceAll(result, '>', '&gt;');
  result := StringReplaceAll(result, '"', '&quot;');
  result := StringReplaceAll(result, '''', '&apos;');
end;

// Usage - Export to all formats
var
  users: IDocList;
begin
  users := DocListFromResults(
    orm.RetrieveListJson(TUser, '', [])
  );

  ExportToJson(users, 'users.json');
  ExportToCsv(users, 'users.csv');
  ExportToXml(users, 'users.xml');
end;
```

### Example 10: Deep Merge JSON Objects

**Scenario**: Merge multiple configuration objects with deep merging.

```pascal
function DeepMergeConfigs(const configs: array of IDocDict): IDocDict;
var
  merged: IDocDict;
  config: IDocDict;
  i: integer;
begin
  if Length(configs) = 0 then
  begin
    result := DocDict;
    Exit;
  end;

  // Start with copy of first config
  merged := configs[0].Copy;

  // Deep merge remaining configs
  for i := 1 to High(configs) do
  begin
    config := configs[i];
    merged.Merge(config);  // Deep merge
  end;

  result := merged;
end;

// Usage - Merge default, environment, and user configs
var
  defaultConfig, envConfig, userConfig, finalConfig: IDocDict;
begin
  // Default configuration
  defaultConfig := DocDict([
    'server', DocDict([
      'host', 'localhost',
      'port', 8080,
      'ssl', false
    ]),
    'database', DocDict([
      'host', 'localhost',
      'port', 5432,
      'name', 'myapp'
    ]),
    'features', DocDict([
      'logging', true,
      'caching', true
    ])
  ]);

  // Environment-specific config
  envConfig := DocDict([
    'server', DocDict([
      'host', '0.0.0.0',
      'ssl', true
    ]),
    'database', DocDict([
      'host', 'db.production.com'
    ])
  ]);

  // User config
  userConfig := DocDict([
    'features', DocDict([
      'logging', false
    ])
  ]);

  // Merge all configs (later configs override earlier)
  finalConfig := DeepMergeConfigs([defaultConfig, envConfig, userConfig]);

  WriteLn(finalConfig.ToJson(jsonHumanReadable));
  {
    "server": {
      "host": "0.0.0.0",
      "port": 8080,
      "ssl": true
    },
    "database": {
      "host": "db.production.com",
      "port": 5432,
      "name": "myapp"
    },
    "features": {
      "logging": false,
      "caching": true
    }
  }
end;
```

### Example 11: Nested Structure Navigation

**Scenario**: Navigate and manipulate deeply nested JSON structures.

```pascal
function GetNestedValue(const root: IDocDict;
  const path: RawUtf8; delimiter: AnsiChar = '.'): variant;
var
  parts: TRawUtf8DynArray;
  current: IDocDict;
  i: integer;
begin
  result := null;

  // Split path
  parts := SplitString(path, delimiter);
  if Length(parts) = 0 then Exit;

  current := root;

  // Navigate to parent
  for i := 0 to High(parts) - 1 do
  begin
    if not current.Exists(parts[i]) then Exit;

    current := current.D[parts[i]];
    if current = nil then Exit;
  end;

  // Get final value
  if current.Exists(parts[High(parts)]) then
    result := current[parts[High(parts)]];
end;

procedure SetNestedValue(const root: IDocDict;
  const path: RawUtf8; const value: variant; delimiter: AnsiChar = '.');
var
  parts: TRawUtf8DynArray;
  current: IDocDict;
  i: integer;
begin
  // Split path
  parts := SplitString(path, delimiter);
  if Length(parts) = 0 then Exit;

  current := root;

  // Navigate/create path to parent
  for i := 0 to High(parts) - 1 do
  begin
    if not current.Exists(parts[i]) then
      current.Value[parts[i]] := DocDict.AsVariant
    else if current.D[parts[i]] = nil then
      current.Value[parts[i]] := DocDict.AsVariant;

    current := current.D[parts[i]];
  end;

  // Set final value
  current.Value[parts[High(parts)]] := value;
end;

// Usage
var
  config: IDocDict;
  value: variant;
begin
  config := DocDict([
    'server', DocDict([
      'database', DocDict([
        'connection', DocDict([
          'host', 'localhost',
          'port', 5432
        ])
      ])
    ])
  ]);

  // Get nested value
  value := GetNestedValue(config, 'server.database.connection.host');
  WriteLn('Host: ', value);  // localhost

  // Set nested value
  SetNestedValue(config, 'server.database.connection.timeout', 30);
  SetNestedValue(config, 'server.api.version', '2.0');

  WriteLn(config.ToJson(jsonHumanReadable));
end;
```

### Example 12: JSON Schema Validation

**Scenario**: Validate JSON data against a schema definition.

```pascal
type
  TFieldType = (ftString, ftInteger, ftBoolean, ftFloat, ftObject, ftArray);

  TSchemaField = record
    name: RawUtf8;
    fieldType: TFieldType;
    required: boolean;
    minValue: variant;
    maxValue: variant;
  end;

  TValidationError = record
    field: RawUtf8;
    error: RawUtf8;
  end;

  TValidationResult = record
    valid: boolean;
    errors: array of TValidationError;
  end;

function ValidateAgainstSchema(const data: IDocDict;
  const schema: array of TSchemaField): TValidationResult;
var
  i: integer;
  field: TSchemaField;
  value: variant;
  error: TValidationError;
begin
  result.valid := true;
  SetLength(result.errors, 0);

  for i := 0 to High(schema) do
  begin
    field := schema[i];

    // Check required fields
    if field.required and not data.Exists(field.name) then
    begin
      result.valid := false;
      error.field := field.name;
      error.error := 'Required field is missing';
      SetLength(result.errors, Length(result.errors) + 1);
      result.errors[High(result.errors)] := error;
      Continue;
    end;

    if not data.Exists(field.name) then
      Continue;  // Optional field not present

    value := data[field.name];

    // Type validation
    case field.fieldType of
      ftString:
        if not VarIsStr(value) then
        begin
          result.valid := false;
          error.field := field.name;
          error.error := 'Must be string';
          SetLength(result.errors, Length(result.errors) + 1);
          result.errors[High(result.errors)] := error;
        end;

      ftInteger:
        if not VarIsOrdinal(value) then
        begin
          result.valid := false;
          error.field := field.name;
          error.error := 'Must be integer';
          SetLength(result.errors, Length(result.errors) + 1);
          result.errors[High(result.errors)] := error;
        end
        else
        begin
          // Range validation
          if not VarIsNull(field.minValue) and (value < field.minValue) then
          begin
            result.valid := false;
            error.field := field.name;
            error.error := Format('Must be >= %s', [field.minValue]);
            SetLength(result.errors, Length(result.errors) + 1);
            result.errors[High(result.errors)] := error;
          end;

          if not VarIsNull(field.maxValue) and (value > field.maxValue) then
          begin
            result.valid := false;
            error.field := field.name;
            error.error := Format('Must be <= %s', [field.maxValue]);
            SetLength(result.errors, Length(result.errors) + 1);
            result.errors[High(result.errors)] := error;
          end;
        end;

      ftBoolean:
        if not VarIsType(value, varBoolean) then
        begin
          result.valid := false;
          error.field := field.name;
          error.error := 'Must be boolean';
          SetLength(result.errors, Length(result.errors) + 1);
          result.errors[High(result.errors)] := error;
        end;
    end;
  end;
end;

// Usage
var
  userSchema: array of TSchemaField;
  userData: IDocDict;
  validationResult: TValidationResult;
  i: integer;
begin
  // Define schema
  SetLength(userSchema, 4);
  userSchema[0].name := 'username';
  userSchema[0].fieldType := ftString;
  userSchema[0].required := true;

  userSchema[1].name := 'age';
  userSchema[1].fieldType := ftInteger;
  userSchema[1].required := true;
  userSchema[1].minValue := 18;
  userSchema[1].maxValue := 120;

  userSchema[2].name := 'email';
  userSchema[2].fieldType := ftString;
  userSchema[2].required := true;

  userSchema[3].name := 'active';
  userSchema[3].fieldType := ftBoolean;
  userSchema[3].required := false;

  // Test data
  userData := DocDict([
    'username', 'alice',
    'age', 15,  // Invalid: < 18
    'email', 'alice@example.com'
    // Missing 'active' is OK (not required)
  ]);

  validationResult := ValidateAgainstSchema(userData, userSchema);

  if validationResult.valid then
    WriteLn('Validation passed')
  else
  begin
    WriteLn('Validation failed:');
    for i := 0 to High(validationResult.errors) do
      WriteLn(Format('  %s: %s',
        [validationResult.errors[i].field, validationResult.errors[i].error]));
  end;
end;
```

## Error Handling Examples

### Example 13: Robust JSON Parser

**Scenario**: Parse JSON with comprehensive error handling and logging.

```pascal
type
  TParseResult = record
    success: boolean;
    data: IDocDict;
    errorMessage: RawUtf8;
    errorCode: integer;
  end;

const
  ERR_INVALID_JSON = 1001;
  ERR_EMPTY_INPUT = 1002;
  ERR_MISSING_FIELD = 1003;
  ERR_INVALID_TYPE = 1004;

function ParseJsonRobust(const jsonString: RawUtf8;
  const requiredFields: array of RawUtf8): TParseResult;
var
  field: RawUtf8;
begin
  result.success := false;
  result.data := nil;

  // Check empty input
  if jsonString = '' then
  begin
    result.errorMessage := 'Empty JSON input';
    result.errorCode := ERR_EMPTY_INPUT;
    Exit;
  end;

  // Parse JSON
  result.data := DocDict(jsonString);

  // Check parse success
  if result.data.Len = 0 then
  begin
    result.errorMessage := 'Invalid JSON format';
    result.errorCode := ERR_INVALID_JSON;
    Exit;
  end;

  // Validate required fields
  for field in requiredFields do
  begin
    if not result.data.Exists(field) then
    begin
      result.errorMessage := Format('Missing required field: %s', [field]);
      result.errorCode := ERR_MISSING_FIELD;
      Exit;
    end;
  end;

  result.success := true;
end;

// Usage with error handling
var
  parseResult: TParseResult;
  jsonInput: RawUtf8;
begin
  jsonInput := GetJsonFromRequest;

  parseResult := ParseJsonRobust(jsonInput, ['userId', 'action']);

  if parseResult.success then
  begin
    ProcessRequest(parseResult.data);
  end
  else
  begin
    LogError(Format('Parse error [%d]: %s',
      [parseResult.errorCode, parseResult.errorMessage]));

    SendErrorResponse(
      parseResult.errorCode,
      parseResult.errorMessage
    );
  end;
end;
```

### Example 14: Safe Iteration with Error Recovery

**Scenario**: Process array with error handling for individual items.

```pascal
type
  TProcessingResult = record
    totalItems: integer;
    successCount: integer;
    errorCount: integer;
    errors: IDocList;
  end;

function ProcessItemsWithErrorHandling(const items: IDocList): TProcessingResult;
var
  item: IDocDict;
  idx: integer;
  errorInfo: IDocDict;
begin
  result.totalItems := items.Len;
  result.successCount := 0;
  result.errorCount := 0;
  result.errors := DocList;

  if items.Len = 0 then
    Exit;

  idx := 0;

  for item in items.Objects do
  begin
    Inc(idx);

    try
      // Validate item
      if not item.Exists('id') then
        raise Exception.Create('Missing id field');

      if item.I['id'] <= 0 then
        raise Exception.Create('Invalid id value');

      // Process item
      ProcessSingleItem(item);
      Inc(result.successCount);

    except
      on E: Exception do
      begin
        Inc(result.errorCount);

        // Log error with context
        errorInfo := DocDict([
          'index', idx,
          'itemId', item.Get('id', null),
          'errorMessage', E.Message,
          'errorClass', E.ClassName,
          'timestamp', DateTimeToIso8601(NowUtc, true),
          'item', item.AsVariant
        ]);

        result.errors.AppendDoc(errorInfo);

        LogError(Format('Error processing item %d: %s',
          [idx, E.Message]));
      end;
    end;
  end;
end;

// Usage
var
  items: IDocList;
  processingResult: TProcessingResult;
begin
  items := DocList(jsonInput);

  processingResult := ProcessItemsWithErrorHandling(items);

  WriteLn(Format('Processed %d items: %d success, %d errors',
    [processingResult.totalItems,
     processingResult.successCount,
     processingResult.errorCount]));

  if processingResult.errorCount > 0 then
  begin
    WriteLn('Errors:');
    FileFromString(
      processingResult.errors.ToJson(jsonHumanReadable),
      'processing-errors.json'
    );
  end;
end;
```

### Example 15: Transaction-Safe ORM Operations

**Scenario**: Perform database operations with transaction rollback on error.

```pascal
function SaveOrderWithDetails(orm: TRestOrm;
  const orderData: IDocDict): boolean;
var
  order: TOrmOrder;
  orderDetail: TOrmOrderDetail;
  details: IDocList;
  detailData: IDocDict;
  orderId: TID;
begin
  result := false;

  order := TOrmOrder.Create;
  orderDetail := TOrmOrderDetail.Create;
  try
    // Start transaction
    orm.TransactionBegin(TOrmOrder);
    try
      // Validate order data
      if not orderData.Exists('customerId') then
        raise Exception.Create('Missing customerId');

      if not orderData.Exists('details') then
        raise Exception.Create('Missing order details');

      // Create order
      order.CustomerId := orderData.I['customerId'];
      order.OrderDate := NowUtc;
      order.Status := orderData.U['status'];
      order.TotalAmount := orderData.C['totalAmount'];

      orderId := orm.Add(order, true);
      if orderId = 0 then
        raise Exception.Create('Failed to create order');

      // Create order details
      details := orderData.L['details'];
      if details = nil then
        raise Exception.Create('Invalid details format');

      for detailData in details.Objects do
      begin
        orderDetail.OrderId := orderId;
        orderDetail.ProductId := detailData.I['productId'];
        orderDetail.Quantity := detailData.I['quantity'];
        orderDetail.UnitPrice := detailData.C['unitPrice'];

        if orm.Add(orderDetail, true) = 0 then
          raise Exception.Create('Failed to create order detail');
      end;

      // Commit transaction
      orm.Commit;
      result := true;

      LogInfo(Format('Order %d created successfully', [orderId]));

    except
      on E: Exception do
      begin
        // Rollback on any error
        orm.RollBack;
        LogError(Format('Order creation failed: %s', [E.Message]));
        raise;
      end;
    end;
  finally
    order.Free;
    orderDetail.Free;
  end;
end;

// Usage
var
  orderData: IDocDict;
begin
  orderData := DocDict([
    'customerId', 123,
    'status', 'pending',
    'totalAmount', 299.98,
    'details', DocList([
      DocDict(['productId', 1, 'quantity', 2, 'unitPrice', 99.99]),
      DocDict(['productId', 2, 'quantity', 1, 'unitPrice', 100.00])
    ]).AsVariant
  ]);

  try
    if SaveOrderWithDetails(orm, orderData) then
      WriteLn('Order saved successfully')
    else
      WriteLn('Order save failed');
  except
    on E: Exception do
      WriteLn('Error: ', E.Message);
  end;
end;
```

## Best Practices Summary

### 1. Always Validate Input

```pascal
// ✅ GOOD: Validate before processing
if not dict.Exists('requiredField') then
begin
  LogError('Validation failed');
  Exit;
end;

// ❌ BAD: Assume data is valid
value := dict.U['requiredField'];  // May be empty string
```

### 2. Use DocListFromResults for ORM

```pascal
// ✅ GOOD: Optimized ORM parser
users := DocListFromResults(orm.RetrieveListJson(TUser, '', []));

// ❌ BAD: Standard parser for ORM results
users := DocList(orm.RetrieveListJson(TUser, '', []));
```

### 3. Copy When Modifying

```pascal
// ✅ GOOD: Copy before modifying
for dict in list.Objects do
begin
  modified := dict.Copy;
  modified.U['status'] := 'processed';
  results.AppendDoc(modified);
end;

// ❌ BAD: Modify weak reference
for dict in list.Objects do
begin
  dict.U['status'] := 'processed';  // Modifies source!
  results.AppendDoc(dict);
end;
```

### 4. Handle Errors Gracefully

```pascal
// ✅ GOOD: Comprehensive error handling
try
  result := ProcessData(data);
except
  on E: Exception do
  begin
    LogError(E.Message);
    SendErrorResponse(500, 'Processing failed');
  end;
end;

// ❌ BAD: No error handling
result := ProcessData(data);  // May crash
```

### 5. Use Typed Accessors

```pascal
// ✅ GOOD: Fast typed access
id := dict.I['id'];
name := dict.U['name'];

// ❌ BAD: Slower variant access
id := dict['id'];
name := dict['name'];
```

## Navigation

- **Previous**: [Chapter 11: API Reference](JSON-11-API-Reference)
- **Next**: [Chapter 13: FAQ](JSON-13-FAQ)
- **Contents**: [Table of Contents](JSON-Processing-Guide)

---

**Document Information**
- **Chapter**: 12 of 14
- **Last Updated**: 2025-01-14
- **Applies to**: mORMot 2.4+ (version 2.4.13376)
- **Related Units**: `mormot.core.variants`, `mormot.orm.core`
- **Examples**: 15 complete, production-ready code samples
