# Day 15: LINQ Performance & Best Practices

## Training Session (1 hour)

### Session Objectives
- Master LINQ performance optimization
- Understand when to use LINQ vs loops
- Learn memory management with LINQ
- Apply best practices and patterns
- Review Week 3 LINQ concepts

---

## Part 1: Performance Deep Dive (15 minutes)

### Deferred vs Immediate Execution

```csharp
// DEFERRED - Creates query (no execution)
IEnumerable<int> query = numbers
    .Where(n => n > 5)
    .Select(n => n * 2);

// Executes on enumeration
foreach (var n in query) { }  // Executes
var list = query.ToList();    // Executes
var arr = query.ToArray();    // Executes
var first = query.First();    // Executes (partial)

// IMMEDIATE - Executes immediately
var count = numbers.Count(n => n > 5);           // Executes
var max = numbers.Max();                         // Executes
var any = numbers.Any(n => n > 100);            // Executes
var single = numbers.Single(n => n == 5);       // Executes
var list2 = numbers.Where(n => n > 5).ToList(); // Executes
```

### Multiple Enumeration Problem

```csharp
// ❌ BAD - Multiple enumerations
IEnumerable<Product> ExpensiveQuery()
{
    return products
        .Where(p => ComplexFilter(p))  // Expensive operation
        .OrderBy(p => p.Price);
}

var results = ExpensiveQuery();

// Each line enumerates and calls ComplexFilter again!
int count = results.Count();        // 1st enumeration
decimal sum = results.Sum(p => p.Price);   // 2nd enumeration
Product? first = results.FirstOrDefault(); // 3rd enumeration

// ✅ GOOD - Single enumeration
var results = ExpensiveQuery().ToList();  // Enumerate once

int count = results.Count;                 // No enumeration
decimal sum = results.Sum(p => p.Price);   // No LINQ query
Product? first = results.FirstOrDefault(); // No enumeration
```

### Filter Early, Transform Late

```csharp
// ❌ BAD - Filtering after expensive operations
var result = products
    .Select(p => new  // Creates many objects
    {
        p.Id,
        p.Name,
        p.Price,
        FormattedPrice = $"${p.Price:F2}",
        UpperName = p.Name.ToUpper()
    })
    .Where(x => x.Price > 100)  // Filters after transformation
    .Take(10);

// ✅ GOOD - Filter first
var result = products
    .Where(p => p.Price > 100)  // Filter early (fewer items)
    .Take(10)                   // Limit early
    .Select(p => new            // Transform fewer items
    {
        p.Id,
        p.Name,
        p.Price,
        FormattedPrice = $"${p.Price:F2}",
        UpperName = p.Name.ToUpper()
    });
```

### Appropriate Use of ToList/ToArray

```csharp
// ❌ BAD - Unnecessary materialization
public IEnumerable<Product> GetProducts()
{
    return database.Products
        .Where(p => p.IsActive)
        .ToList();  // Materializes everything in memory
}

// ✅ GOOD - Return query (caller decides when to materialize)
public IEnumerable<Product> GetProducts()
{
    return database.Products
        .Where(p => p.IsActive);
}

// Caller can add more filters
var electronics = GetProducts()
    .Where(p => p.Category == "Electronics")  // Added to query
    .ToList();  // Executes once with both filters

// When TO use ToList():
// 1. When you need to enumerate multiple times
var activeProducts = products.Where(p => p.IsActive).ToList();
var count = activeProducts.Count;     // Fast
var max = activeProducts.Max(p => p.Price);   // Fast

// 2. When you need to avoid closure/context issues
List<Product> results = new();
foreach (var category in categories)
{
    // ToList() captures current category value
    var items = products
        .Where(p => p.Category == category)
        .ToList();
    
    results.AddRange(items);
}
```

---

## Part 2: LINQ vs Traditional Loops (12 minutes)

### When to Use LINQ

```csharp
// ✅ GOOD - LINQ is clearer
var highPriceProducts = products
    .Where(p => p.Price > 100)
    .OrderBy(p => p.Name)
    .ToList();

// vs Traditional loop (more verbose)
var highPriceProducts = new List<Product>();
foreach (var p in products)
{
    if (p.Price > 100)
    {
        highPriceProducts.Add(p);
    }
}
highPriceProducts.Sort((a, b) => a.Name.CompareTo(b.Name));

// ✅ GOOD - LINQ for transformations
var names = products
    .Select(p => p.Name)
    .ToList();

// vs
var names = new List<string>();
foreach (var p in products)
{
    names.Add(p.Name);
}
```

### When to Use Loops

```csharp
// ✅ GOOD - Loop for early termination
public bool HasExpensiveProduct(List<Product> products)
{
    foreach (var p in products)
    {
        if (p.Price > 1000)
        {
            return true;  // Exit immediately
        }
    }
    return false;
}

// ❌ BAD - LINQ processes all elements
public bool HasExpensiveProduct(List<Product> products)
{
    return products
        .Select(p => p.Price > 1000)  // Processes all!
        .Any(result => result);
}

// ✅ BETTER - But still use Any() correctly
public bool HasExpensiveProduct(List<Product> products)
{
    return products.Any(p => p.Price > 1000);  // Stops early
}

// ✅ GOOD - Loop for complex state
public Dictionary<string, int> CountByCategory(List<Product> products)
{
    var counts = new Dictionary<string, int>();
    
    foreach (var p in products)
    {
        if (!counts.ContainsKey(p.Category))
        {
            counts[p.Category] = 0;
        }
        counts[p.Category]++;
    }
    
    return counts;
}

// ❌ WORSE - LINQ is less clear here
var counts = products
    .GroupBy(p => p.Category)
    .ToDictionary(g => g.Key, g => g.Count());

// ✅ GOOD - Loop for side effects
public void UpdatePrices(List<Product> products, decimal multiplier)
{
    foreach (var p in products)
    {
        p.Price *= multiplier;
    }
}

// ❌ BAD - LINQ not designed for side effects
products
    .Select(p => { p.Price *= multiplier; return p; })
    .ToList();  // Must materialize to execute
```

### Performance Comparison

```csharp
// Scenario: Sum of squares of even numbers

// LINQ
var sum = numbers
    .Where(n => n % 2 == 0)
    .Select(n => n * n)
    .Sum();

// For loop
int sum = 0;
foreach (var n in numbers)
{
    if (n % 2 == 0)
    {
        sum += n * n;
    }
}

// Results for 1 million numbers:
// LINQ:    ~45ms (more allocations)
// For loop: ~25ms (no allocations)

// Use LINQ when:
// - Readability matters more
// - Data size is small/medium
// - Not in tight performance loop

// Use loops when:
// - Maximum performance critical
// - Very large datasets
// - Complex state management
// - Early termination needed
```

---

## Part 3: Memory Management (13 minutes)

### Avoiding Excessive Allocations

```csharp
// ❌ BAD - Many intermediate lists
var result = products
    .Where(p => p.IsActive).ToList()        // List 1
    .Where(p => p.Price > 100).ToList()     // List 2
    .OrderBy(p => p.Name).ToList()          // List 3
    .Take(10).ToList();                     // List 4

// ✅ GOOD - Single materialization
var result = products
    .Where(p => p.IsActive)
    .Where(p => p.Price > 100)
    .OrderBy(p => p.Name)
    .Take(10)
    .ToList();  // Single list

// ✅ GOOD - Or use query syntax
var result = (
    from p in products
    where p.IsActive && p.Price > 100
    orderby p.Name
    select p
).Take(10).ToList();
```

### Large Dataset Handling

```csharp
// ❌ BAD - Loads everything into memory
public List<Order> GetAllOrders()
{
    return database.Orders.ToList();  // 1 million orders!
}

// Process
var orders = GetAllOrders();
foreach (var order in orders)
{
    ProcessOrder(order);
}

// ✅ GOOD - Stream processing
public IEnumerable<Order> GetAllOrders()
{
    return database.Orders;  // Returns query
}

// Process one at a time
foreach (var order in GetAllOrders())
{
    ProcessOrder(order);  // Only one order in memory
}

// ✅ GOOD - Batch processing
public IEnumerable<List<Order>> GetOrderBatches(int batchSize)
{
    var orders = database.Orders;
    var batch = new List<Order>(batchSize);
    
    foreach (var order in orders)
    {
        batch.Add(order);
        
        if (batch.Count == batchSize)
        {
            yield return batch;
            batch = new List<Order>(batchSize);
        }
    }
    
    if (batch.Count > 0)
    {
        yield return batch;
    }
}

// Process in batches
foreach (var batch in GetOrderBatches(1000))
{
    ProcessBatch(batch);  // 1000 orders at a time
}
```

### Using Span<T> with LINQ

```csharp
// For arrays/spans, consider alternatives
int[] numbers = GetLargeArray();

// ❌ LINQ creates IEnumerable overhead
var sum = numbers.Where(n => n > 0).Sum();

// ✅ BETTER - Direct iteration
int sum = 0;
foreach (var n in numbers)
{
    if (n > 0) sum += n;
}

// ✅ BEST - Span<T> for performance critical code
Span<int> span = numbers.AsSpan();
int sum = 0;
foreach (var n in span)
{
    if (n > 0) sum += n;
}
```

---

## Part 4: Common Mistakes & Solutions (10 minutes)

### Mistake 1: Closure in Loops

```csharp
// ❌ BAD - Closure captures variable
var queries = new List<Func<IEnumerable<Product>>>();

foreach (var category in categories)
{
    // All lambdas capture same 'category' variable!
    queries.Add(() => products.Where(p => p.Category == category));
}

// All queries return last category!
var results = queries[0]();  // Wrong results

// ✅ GOOD - Capture loop variable
var queries = new List<Func<IEnumerable<Product>>>();

foreach (var category in categories)
{
    var currentCategory = category;  // Local copy
    queries.Add(() => products.Where(p => p.Category == currentCategory));
}
```

### Mistake 2: Modifying Collection While Iterating

```csharp
// ❌ BAD - Runtime exception
foreach (var product in products)
{
    if (product.Price > 1000)
    {
        products.Remove(product);  // InvalidOperationException!
    }
}

// ✅ GOOD - Create new list
products = products.Where(p => p.Price <= 1000).ToList();

// ✅ GOOD - Remove in reverse
for (int i = products.Count - 1; i >= 0; i--)
{
    if (products[i].Price > 1000)
    {
        products.RemoveAt(i);
    }
}
```

### Mistake 3: Using OrderBy Multiple Times

```csharp
// ❌ BAD - Second OrderBy replaces first!
var result = products
    .OrderBy(p => p.Category)
    .OrderBy(p => p.Price);  // Only sorted by Price!

// ✅ GOOD - Use ThenBy for secondary sort
var result = products
    .OrderBy(p => p.Category)
    .ThenBy(p => p.Price);
```

### Mistake 4: Not Using IQueryable

```csharp
// ❌ BAD - Brings all data to memory first
public List<Product> SearchProducts(string category)
{
    var allProducts = database.Products.ToList();  // Fetches all!
    
    return allProducts
        .Where(p => p.Category == category)
        .ToList();
}

// ✅ GOOD - Filter in database
public List<Product> SearchProducts(string category)
{
    return database.Products  // IQueryable
        .Where(p => p.Category == category)  // Sent to database
        .ToList();  // Execute query
}
```

---

## Part 5: Best Practices Summary (10 minutes)

### Performance Checklist

**✅ DO:**

```csharp
// 1. Filter early
products.Where(p => p.IsActive).Select(p => p.Name)

// 2. Limit early
products.Where(condition).Take(10).Select(transform)

// 3. Use appropriate operators
products.Any(p => p.Price > 100)  // Not: Count() > 0
products.FirstOrDefault()         // Not: Where().First()

// 4. Avoid multiple enumerations
var list = query.ToList();
var count = list.Count;  // Not: query.Count()
var max = list.Max();    // Not: query.Max()

// 5. Use ToDictionary for lookups
var lookup = products.ToDictionary(p => p.Id);
var product = lookup[id];  // O(1) lookup

// 6. Consider parallel for CPU-bound work
var result = largeList
    .AsParallel()
    .Where(expensive condition)
    .ToList();
```

**❌ DON'T:**

```csharp
// 1. Don't chain ToList/ToArray unnecessarily
.Where().ToList().OrderBy().ToList()

// 2. Don't use LINQ for side effects
.Select(x => { x.Process(); return x; })

// 3. Don't use Count() to check existence
if (items.Count() > 0)  // Use: items.Any()

// 4. Don't filter after ordering entire set
.OrderBy().Where().Take(10)

// 5. Don't ignore context in Entity Framework
dbContext.Products.ToList().Where()  // Bad
dbContext.Products.Where().ToList()  // Good
```

### Readability Guidelines

```csharp
// ✅ GOOD - Clear single responsibility
var activeProducts = products
    .Where(p => p.IsActive)
    .ToList();

var sortedActive = activeProducts
    .OrderBy(p => p.Name)
    .ToList();

// ❌ BAD - Too complex
var result = products
    .Where(p => p.IsActive)
    .GroupBy(p => p.Category)
    .Select(g => new
    {
        Category = g.Key,
        Products = g.OrderBy(p => p.Price)
                    .Take(5)
                    .Select(p => new { p.Name, p.Price })
    })
    .OrderByDescending(x => x.Products.Sum(p => p.Price))
    .ToList();

// ✅ BETTER - Break down
var activeByCategory = products
    .Where(p => p.IsActive)
    .GroupBy(p => p.Category);

var topProductsByCategory = activeByCategory
    .Select(g => new
    {
        Category = g.Key,
        Products = GetTopProducts(g, 5)
    })
    .OrderByDescending(x => CalculateTotalValue(x.Products))
    .ToList();
```

### Testing with LINQ

```csharp
[Fact]
public void GetActiveProducts_ReturnsOnlyActive()
{
    // Arrange
    var products = new List<Product>
    {
        new() { Id = 1, IsActive = true },
        new() { Id = 2, IsActive = false },
        new() { Id = 3, IsActive = true }
    };
    
    // Act
    var result = products.Where(p => p.IsActive).ToList();
    
    // Assert
    Assert.Equal(2, result.Count);
    Assert.All(result, p => Assert.True(p.IsActive));
}

[Theory]
[InlineData("Electronics", 3)]
[InlineData("Books", 2)]
public void CountByCategory_ReturnsCorrectCount(string category, int expected)
{
    var products = GetTestProducts();
    
    var count = products.Count(p => p.Category == category);
    
    Assert.Equal(expected, count);
}
```

---

## Week 3 Review: LINQ Mastery

### What We Covered

**Day 11: Lambda & Delegates**
- Lambda expressions
- Func, Action, Predicate
- Expression trees

**Day 12: LINQ Fundamentals**
- Query syntax vs Method syntax
- Where, Select, OrderBy
- Deferred execution
- Aggregations (Count, Sum, Average, Min, Max)

**Day 13: Advanced LINQ**
- GroupBy with aggregations
- Join operations (inner, left, group)
- SelectMany for flattening
- Set operations (Union, Intersect, Except)

**Day 14: LINQ Patterns**
- File system queries
- String processing
- Custom LINQ operators
- Repository pattern

**Day 15: Performance (Today)**
- Execution models
- Optimization techniques
- When to use LINQ vs loops
- Best practices

### Key Concepts to Remember

```csharp
// 1. Deferred execution
var query = items.Where(predicate);  // Not executed
var list = query.ToList();           // Executed

// 2. Method chaining
var result = items
    .Where(filter)
    .OrderBy(sort)
    .Select(transform);

// 3. Query syntax alternative
var result = from item in items
             where filter(item)
             orderby sort(item)
             select transform(item);

// 4. Aggregations
var count = items.Count();
var sum = items.Sum(i => i.Value);
var avg = items.Average(i => i.Value);

// 5. Grouping
var groups = items.GroupBy(i => i.Category);

// 6. Joining
var joined = items1.Join(
    items2,
    i1 => i1.Id,
    i2 => i2.ForeignId,
    (i1, i2) => new { i1, i2 });
```

---

## Key Takeaways

1. **Understand execution models**: Deferred vs immediate
2. **Optimize queries**: Filter early, limit early
3. **Avoid multiple enumerations**: Use ToList() when needed
4. **Choose wisely**: LINQ for clarity, loops for performance
5. **Memory matters**: Don't materialize unnecessary data
6. **Readability counts**: Break complex queries into steps

---

## Comparison: Python/Java vs C# LINQ

### Python (comprehensions & functional)

```python
# Python
products = [p for p in products if p.price > 100]
names = [p.name for p in products]
total = sum(p.price for p in products)
groups = {k: list(v) for k, v in groupby(products, key=lambda p: p.category)}
```

```csharp
// C# LINQ
var products = products.Where(p => p.Price > 100);
var names = products.Select(p => p.Name);
var total = products.Sum(p => p.Price);
var groups = products.GroupBy(p => p.Category);
```

### Java (Streams)

```java
// Java
List<Product> filtered = products.stream()
    .filter(p -> p.getPrice() > 100)
    .collect(Collectors.toList());

double average = products.stream()
    .mapToDouble(Product::getPrice)
    .average()
    .orElse(0.0);
```

```csharp
// C#
var filtered = products
    .Where(p => p.Price > 100)
    .ToList();

double average = products
    .Average(p => p.Price);
```

---

## Next Week Preview

**Week 4-5: Web APIs with ASP.NET Core**
- REST principles
- Controllers and routing
- Model binding and validation
- Authentication and authorization
- Best practices

---

## Weekend Challenge

Optimize a real-world data processing pipeline:

1. Read a large CSV file (millions of rows)
2. Clean and validate data
3. Perform complex aggregations
4. Export results
5. Benchmark and optimize each step

Compare LINQ vs traditional approaches and document findings!
