# Day 12: LINQ Fundamentals

## Training Session (1 hour)

### Session Objectives
- Understand LINQ (Language Integrated Query)
- Master query syntax vs method syntax
- Learn deferred execution
- Work with LINQ operators
- Query collections effectively

---

## Part 1: Introduction to LINQ (10 minutes)

### What is LINQ?

**LINQ** = Language Integrated Query - unified way to query data from different sources.

```csharp
// WITHOUT LINQ - Traditional approach
List<int> numbers = new() { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
List<int> evenNumbers = new();

foreach (int num in numbers)
{
    if (num % 2 == 0)
    {
        evenNumbers.Add(num);
    }
}

// WITH LINQ - Declarative approach
var evenNumbers = numbers.Where(n => n % 2 == 0);
```

### Two Syntaxes

```csharp
List<int> numbers = new() { 1, 2, 3, 4, 5 };

// QUERY SYNTAX (SQL-like)
var query1 = from n in numbers
             where n % 2 == 0
             select n;

// METHOD SYNTAX (Fluent)
var query2 = numbers.Where(n => n % 2 == 0);

// Both produce same result: 2, 4
```

---

## Part 2: Basic LINQ Operators (15 minutes)

### Filtering with Where

```csharp
List<int> numbers = new() { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

// Method syntax
var evens = numbers.Where(n => n % 2 == 0);
var greaterThanFive = numbers.Where(n => n > 5);

// Query syntax
var evens2 = from n in numbers
             where n % 2 == 0
             select n;

// Multiple conditions
var filtered = numbers.Where(n => n > 3 && n < 8);
// Result: 4, 5, 6, 7

// With complex objects
List<Person> people = new()
{
    new Person { Name = "Alice", Age = 30 },
    new Person { Name = "Bob", Age = 25 },
    new Person { Name = "Charlie", Age = 35 }
};

var adults = people.Where(p => p.Age >= 30);
// Alice, Charlie
```

### Selecting with Select

```csharp
List<int> numbers = new() { 1, 2, 3, 4, 5 };

// Transform to different type
var doubled = numbers.Select(n => n * 2);
// Result: 2, 4, 6, 8, 10

var strings = numbers.Select(n => $"Number: {n}");
// Result: "Number: 1", "Number: 2", ...

// Project to anonymous type
List<Person> people = GetPeople();

var nameAndAge = people.Select(p => new
{
    p.Name,
    p.Age,
    AgeGroup = p.Age < 30 ? "Young" : "Adult"
});

// Project to specific properties
var names = people.Select(p => p.Name);
// Result: "Alice", "Bob", "Charlie"

// Query syntax
var doubled2 = from n in numbers
               select n * 2;
```

### Ordering with OrderBy

```csharp
List<int> numbers = new() { 5, 2, 8, 1, 9, 3 };

// Ascending
var ascending = numbers.OrderBy(n => n);
// Result: 1, 2, 3, 5, 8, 9

// Descending
var descending = numbers.OrderByDescending(n => n);
// Result: 9, 8, 5, 3, 2, 1

List<Person> people = GetPeople();

// Order by property
var byAge = people.OrderBy(p => p.Age);

// Multiple ordering (ThenBy)
var ordered = people
    .OrderBy(p => p.Age)
    .ThenBy(p => p.Name);

// Query syntax
var ordered2 = from p in people
               orderby p.Age, p.Name
               select p;

// Descending in query syntax
var ordered3 = from p in people
               orderby p.Age descending
               select p;
```

---

## Part 3: Deferred Execution (10 minutes)

### Understanding Lazy Evaluation

```csharp
List<int> numbers = new() { 1, 2, 3, 4, 5 };

// Query is DEFINED but NOT EXECUTED
var query = numbers.Where(n => n > 2);
Console.WriteLine("Query defined");

// Query EXECUTES when you iterate
foreach (int n in query)
{
    Console.WriteLine(n);  // NOW it executes
}

// Modifying source affects query
numbers.Add(6);
numbers.Add(7);

// Query executes AGAIN with new data
foreach (int n in query)
{
    Console.WriteLine(n);  // Includes 6 and 7!
}
```

### Immediate Execution with ToList/ToArray

```csharp
List<int> numbers = new() { 1, 2, 3, 4, 5 };

// DEFERRED - not executed yet
var query = numbers.Where(n => n > 2);

// IMMEDIATE - executes NOW and stores result
var list = numbers.Where(n => n > 2).ToList();
var array = numbers.Where(n => n > 2).ToArray();

// Modifying source doesn't affect materialized results
numbers.Add(6);

// query includes 6 (deferred)
// list does NOT include 6 (already executed)

Console.WriteLine(query.Count());  // 4 (includes 6)
Console.WriteLine(list.Count);     // 3 (snapshot before 6 was added)
```

### Execution Triggers

```csharp
List<int> numbers = new() { 1, 2, 3, 4, 5 };

var query = numbers.Where(n => n > 2);

// These trigger immediate execution:
var list = query.ToList();           // To List
var array = query.ToArray();         // To Array
var dict = query.ToDictionary(n => n); // To Dictionary
int count = query.Count();           // Count
int sum = query.Sum();               // Sum
int max = query.Max();               // Max/Min
int first = query.First();           // First/Last
bool any = query.Any();              // Any/All
```

---

## Part 4: Common LINQ Operators (15 minutes)

### Aggregation

```csharp
List<int> numbers = new() { 1, 2, 3, 4, 5 };

int count = numbers.Count();          // 5
int sum = numbers.Sum();              // 15
double avg = numbers.Average();       // 3
int min = numbers.Min();              // 1
int max = numbers.Max();              // 5

List<Product> products = GetProducts();

// Count with condition
int expensiveCount = products.Count(p => p.Price > 100);

// Sum of property
decimal totalValue = products.Sum(p => p.Price);

// Average of property
double avgPrice = products.Average(p => (double)p.Price);

// Max/Min of property
decimal maxPrice = products.Max(p => p.Price);
Product mostExpensive = products.OrderByDescending(p => p.Price).First();
```

### First, Last, Single

```csharp
List<int> numbers = new() { 1, 2, 3, 4, 5 };

// First - throws if empty
int first = numbers.First();          // 1
int firstEven = numbers.First(n => n % 2 == 0);  // 2

// FirstOrDefault - returns default if empty
int firstOrDefault = numbers.FirstOrDefault(n => n > 10);  // 0

// Last
int last = numbers.Last();            // 5
int lastOdd = numbers.Last(n => n % 2 == 1);  // 5

// Single - throws if 0 or more than 1 element
List<int> single = new() { 42 };
int value = single.Single();          // 42

// SingleOrDefault
int value2 = numbers.SingleOrDefault(n => n == 3);  // 3

// ElementAt
int third = numbers.ElementAt(2);     // 3 (zero-based)
```

### Any, All, Contains

```csharp
List<int> numbers = new() { 1, 2, 3, 4, 5 };

// Any - check if any element matches
bool hasEvens = numbers.Any(n => n % 2 == 0);     // true
bool hasNegative = numbers.Any(n => n < 0);       // false
bool hasAny = numbers.Any();                      // true (has elements)

// All - check if all elements match
bool allPositive = numbers.All(n => n > 0);       // true
bool allEven = numbers.All(n => n % 2 == 0);      // false

// Contains - check if contains specific value
bool hasThree = numbers.Contains(3);              // true
bool hasTen = numbers.Contains(10);               // false

List<Product> products = GetProducts();

// Check if any products in Electronics
bool hasElectronics = products.Any(p => p.Category == "Electronics");

// Check if all products are in stock
bool allInStock = products.All(p => p.Stock > 0);
```

### Distinct, Skip, Take

```csharp
List<int> numbers = new() { 1, 2, 2, 3, 3, 3, 4, 5, 5 };

// Distinct - remove duplicates
var unique = numbers.Distinct();
// Result: 1, 2, 3, 4, 5

// Skip - skip first N elements
var skipFirst3 = numbers.Skip(3);
// Result: 3, 3, 3, 4, 5, 5

// Take - take first N elements
var takeFirst3 = numbers.Take(3);
// Result: 1, 2, 2

// Pagination
int pageSize = 10;
int pageNumber = 2;
var page = products
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize);

// SkipWhile, TakeWhile
var skipWhileLessThan3 = numbers.SkipWhile(n => n < 3);
// Result: 3, 3, 3, 4, 5, 5

var takeWhileLessThan4 = numbers.TakeWhile(n => n < 4);
// Result: 1, 2, 2, 3, 3, 3
```

---

## Part 5: Chaining Operators (10 minutes)

### Building Complex Queries

```csharp
List<Product> products = new()
{
    new Product { Name = "Laptop", Price = 999.99m, Category = "Electronics", Stock = 5 },
    new Product { Name = "Mouse", Price = 25.50m, Category = "Electronics", Stock = 50 },
    new Product { Name = "Desk", Price = 299.99m, Category = "Furniture", Stock = 10 },
    new Product { Name = "Chair", Price = 199.99m, Category = "Furniture", Stock = 15 },
    new Product { Name = "Monitor", Price = 349.99m, Category = "Electronics", Stock = 0 }
};

// Chain multiple operations
var result = products
    .Where(p => p.Category == "Electronics")     // Filter
    .Where(p => p.Stock > 0)                     // Filter again
    .OrderByDescending(p => p.Price)             // Sort
    .Select(p => new                             // Project
    {
        p.Name,
        p.Price,
        Discount = p.Price * 0.1m
    })
    .Take(3);                                    // Limit results

foreach (var item in result)
{
    Console.WriteLine($"{item.Name}: {item.Price:C} (Save {item.Discount:C})");
}

// Query syntax equivalent
var result2 = (from p in products
               where p.Category == "Electronics" && p.Stock > 0
               orderby p.Price descending
               select new
               {
                   p.Name,
                   p.Price,
                   Discount = p.Price * 0.1m
               }).Take(3);
```

---

## Key Takeaways

1. **LINQ**: Unified query syntax for collections
2. **Two syntaxes**: Query (SQL-like) and Method (fluent)
3. **Deferred execution**: Query doesn't run until iterated
4. **ToList/ToArray**: Forces immediate execution
5. **Common operators**: Where, Select, OrderBy, Count, Sum, etc.
6. **Chaining**: Combine operators for complex queries

---

## Comparison with Python

```csharp
// C# LINQ
var evens = numbers.Where(n => n % 2 == 0).ToList();
var doubled = numbers.Select(n => n * 2).ToList();
var sum = numbers.Sum();

// Python equivalent
evens = [n for n in numbers if n % 2 == 0]
doubled = [n * 2 for n in numbers]
sum_val = sum(numbers)

// C# LINQ chaining
var result = numbers
    .Where(n => n > 0)
    .Select(n => n * 2)
    .OrderBy(n => n)
    .Take(5);

// Python equivalent
result = sorted([n * 2 for n in numbers if n > 0])[:5]
```

---

## Best Practices

**✅ DO:**
- Use method syntax for simple queries
- Use query syntax for complex multi-source queries
- Call ToList() when you need snapshot of data
- Chain operators for readability
- Use meaningful variable names

**❌ DON'T:**
- Forget about deferred execution
- Call ToList() unnecessarily (performance cost)
- Mix query and method syntax randomly
- Create overly complex single-line queries

---

## Next Session Preview
Tomorrow: Advanced LINQ - grouping, joining, and complex queries
