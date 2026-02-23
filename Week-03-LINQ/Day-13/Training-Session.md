# Day 13: Advanced LINQ

## Training Session (1 hour)

### Session Objectives
- Master GroupBy for data grouping
- Learn Join operations (inner, left, group join)
- Understand SelectMany for flattening
- Use Set operations (Union, Intersect, Except)
- Apply complex LINQ patterns

---

## Part 1: GroupBy (15 minutes)

### Basic Grouping

```csharp
List<Product> products = new()
{
    new Product { Name = "Laptop", Category = "Electronics", Price = 999m },
    new Product { Name = "Mouse", Category = "Electronics", Price = 25m },
    new Product { Name = "Desk", Category = "Furniture", Price = 300m },
    new Product { Name = "Chair", Category = "Furniture", Price = 200m },
    new Product { Name = "Monitor", Category = "Electronics", Price = 350m }
};

// GROUP BY category
var byCategory = products.GroupBy(p => p.Category);

foreach (var group in byCategory)
{
    Console.WriteLine($"\n{group.Key}:");  // Category name
    foreach (var product in group)
    {
        Console.WriteLine($"  {product.Name}: {product.Price:C}");
    }
}

// Output:
// Electronics:
//   Laptop: $999.00
//   Mouse: $25.00
//   Monitor: $350.00
// Furniture:
//   Desk: $300.00
//   Chair: $200.00
```

### Grouping with Aggregations

```csharp
// Group and calculate statistics
var categoryStats = products
    .GroupBy(p => p.Category)
    .Select(g => new
    {
        Category = g.Key,
        Count = g.Count(),
        TotalValue = g.Sum(p => p.Price),
        AveragePrice = g.Average(p => p.Price),
        MaxPrice = g.Max(p => p.Price),
        MinPrice = g.Min(p => p.Price)
    });

foreach (var stat in categoryStats)
{
    Console.WriteLine($"{stat.Category}:");
    Console.WriteLine($"  Count: {stat.Count}");
    Console.WriteLine($"  Total: {stat.TotalValue:C}");
    Console.WriteLine($"  Average: {stat.AveragePrice:C}");
}

// Query syntax
var categoryStats2 = from p in products
                     group p by p.Category into g
                     select new
                     {
                         Category = g.Key,
                         Count = g.Count(),
                         Total = g.Sum(p => p.Price)
                     };
```

### Multi-Key Grouping

```csharp
public class Sale
{
    public string Region { get; set; } = string.Empty;
    public string Category { get; set; } = string.Empty;
    public decimal Amount { get; set; }
}

List<Sale> sales = GetSales();

// Group by multiple keys
var grouped = sales.GroupBy(s => new { s.Region, s.Category });

foreach (var group in grouped)
{
    Console.WriteLine($"{group.Key.Region} - {group.Key.Category}: " +
                     $"{group.Sum(s => s.Amount):C}");
}

// Or with tuple
var grouped2 = sales.GroupBy(s => (s.Region, s.Category));
```

---

## Part 2: Join Operations (15 minutes)

### Inner Join

```csharp
public class Customer
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
}

public class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public decimal Total { get; set; }
}

List<Customer> customers = new()
{
    new Customer { Id = 1, Name = "Alice" },
    new Customer { Id = 2, Name = "Bob" },
    new Customer { Id = 3, Name = "Charlie" }
};

List<Order> orders = new()
{
    new Order { Id = 1, CustomerId = 1, Total = 100m },
    new Order { Id = 2, CustomerId = 1, Total = 200m },
    new Order { Id = 3, CustomerId = 2, Total = 150m }
    // Note: No orders for Charlie (Id = 3)
};

// INNER JOIN - Method syntax
var customerOrders = customers.Join(
    orders,                          // Second collection
    c => c.Id,                       // Key from first
    o => o.CustomerId,               // Key from second
    (c, o) => new                    // Result selector
    {
        CustomerName = c.Name,
        OrderId = o.Id,
        Total = o.Total
    }
);

// Result: Alice-Order1, Alice-Order2, Bob-Order3
// Charlie not included (no orders)

// INNER JOIN - Query syntax
var customerOrders2 = from c in customers
                      join o in orders on c.Id equals o.CustomerId
                      select new
                      {
                          CustomerName = c.Name,
                          OrderId = o.Id,
                          Total = o.Total
                      };
```

### Left Join (Group Join)

```csharp
// LEFT JOIN - Include all customers, even without orders
var allCustomers = from c in customers
                   join o in orders on c.Id equals o.CustomerId into customerOrders
                   select new
                   {
                       Customer = c.Name,
                       OrderCount = customerOrders.Count(),
                       TotalSpent = customerOrders.Sum(o => o.Total)
                   };

// Result includes Charlie with 0 orders

// Method syntax
var allCustomers2 = customers.GroupJoin(
    orders,
    c => c.Id,
    o => o.CustomerId,
    (c, orderGroup) => new
    {
        Customer = c.Name,
        OrderCount = orderGroup.Count(),
        TotalSpent = orderGroup.Sum(o => o.Total)
    }
);

foreach (var c in allCustomers)
{
    Console.WriteLine($"{c.Customer}: {c.OrderCount} orders, {c.TotalSpent:C}");
}
// Alice: 2 orders, $300.00
// Bob: 1 orders, $150.00
// Charlie: 0 orders, $0.00
```

### Left Join with DefaultIfEmpty

```csharp
// Traditional LEFT JOIN pattern
var leftJoin = from c in customers
               join o in orders on c.Id equals o.CustomerId into orderGroup
               from o in orderGroup.DefaultIfEmpty()
               select new
               {
                   Customer = c.Name,
                   OrderId = o?.Id ?? 0,
                   Total = o?.Total ?? 0
               };

// Creates separate row for each customer-order combination
// Customers without orders get one row with default values
```

---

## Part 3: SelectMany (Flattening) (10 minutes)

### Flattening Collections

```csharp
public class Department
{
    public string Name { get; set; } = string.Empty;
    public List<Employee> Employees { get; set; } = new();
}

List<Department> departments = new()
{
    new Department
    {
        Name = "IT",
        Employees = new()
        {
            new Employee { Name = "Alice", Salary = 80000 },
            new Employee { Name = "Bob", Salary = 75000 }
        }
    },
    new Department
    {
        Name = "HR",
        Employees = new()
        {
            new Employee { Name = "Charlie", Salary = 60000 },
            new Employee { Name = "David", Salary = 65000 }
        }
    }
};

// SELECT many employees from all departments
var allEmployees = departments.SelectMany(d => d.Employees);

// Result: Alice, Bob, Charlie, David (flat list)

// With department information
var employeeInfo = departments.SelectMany(
    d => d.Employees,
    (dept, emp) => new
    {
        Department = dept.Name,
        Employee = emp.Name,
        emp.Salary
    }
);

// Query syntax
var employeeInfo2 = from d in departments
                    from e in d.Employees
                    select new
                    {
                        Department = d.Name,
                        Employee = e.Name,
                        e.Salary
                    };
```

### Cartesian Product

```csharp
List<string> colors = new() { "Red", "Blue", "Green" };
List<string> sizes = new() { "Small", "Medium", "Large" };

// All combinations
var combinations = colors.SelectMany(
    color => sizes,
    (color, size) => $"{color} {size}"
);

// Result: Red Small, Red Medium, Red Large,
//         Blue Small, Blue Medium, Blue Large,
//         Green Small, Green Medium, Green Large

// Query syntax
var combinations2 = from color in colors
                    from size in sizes
                    select $"{color} {size}";
```

---

## Part 4: Set Operations (10 minutes)

### Union, Intersect, Except

```csharp
List<int> list1 = new() { 1, 2, 3, 4, 5 };
List<int> list2 = new() { 4, 5, 6, 7, 8 };

// UNION - All unique elements from both
var union = list1.Union(list2);
// Result: 1, 2, 3, 4, 5, 6, 7, 8

// INTERSECT - Common elements
var intersect = list1.Intersect(list2);
// Result: 4, 5

// EXCEPT - Elements in first but not second
var except = list1.Except(list2);
// Result: 1, 2, 3

// Concat vs Union
var concat = list1.Concat(list2);
// Result: 1, 2, 3, 4, 5, 4, 5, 6, 7, 8 (duplicates included)

// With custom objects (need custom comparer or use DistinctBy)
List<Product> store1Products = GetStore1Products();
List<Product> store2Products = GetStore2Products();

var allProducts = store1Products
    .Union(store2Products, new ProductComparer());

// Or in C# 10+
var allProducts2 = store1Products
    .UnionBy(store2Products, p => p.Id);
```

---

## Part 5: Complex Patterns (10 minutes)

### Subqueries

```csharp
List<Product> products = GetProducts();

// Products with above-average price
decimal avgPrice = products.Average(p => p.Price);

var expensive = products.Where(p => p.Price > avgPrice);

// In one query
var expensive2 = products.Where(p => 
    p.Price > products.Average(x => x.Price));

// Subquery with Any
List<Customer> customers = GetCustomers();
List<Order> orders = GetOrders();

// Customers who have placed orders
var customersWithOrders = customers.Where(c =>
    orders.Any(o => o.CustomerId == c.Id));

// Customers without orders
var customersWithoutOrders = customers.Where(c =>
    !orders.Any(o => o.CustomerId == c.Id));
```

### Let Keyword

```csharp
// Query syntax with intermediate variable
var results = from p in products
              let discount = p.Price * 0.1m
              let finalPrice = p.Price - discount
              where finalPrice < 100
              select new
              {
                  p.Name,
                  OriginalPrice = p.Price,
                  Discount = discount,
                  FinalPrice = finalPrice
              };

// Avoid recalculating
```

### Into Keyword

```csharp
// Continue query after GroupBy
var categoryReport = from p in products
                     group p by p.Category into categoryGroup
                     where categoryGroup.Count() > 2
                     select new
                     {
                         Category = categoryGroup.Key,
                         Count = categoryGroup.Count(),
                         Average = categoryGroup.Average(p => p.Price)
                     };

// Into with Join
var result = from c in customers
             join o in orders on c.Id equals o.CustomerId into customerOrders
             where customerOrders.Any()
             select new
             {
                 c.Name,
                 OrderCount = customerOrders.Count()
             };
```

---

## Key Takeaways

1. **GroupBy**: Group data by key, aggregate within groups
2. **Join**: Combine data from multiple sources
3. **SelectMany**: Flatten nested collections
4. **Set operations**: Union, Intersect, Except
5. **Complex queries**: Subqueries, let, into keywords

---

## Common Patterns

```csharp
// Pattern 1: Group and aggregate
var summary = items
    .GroupBy(x => x.Category)
    .Select(g => new { Category = g.Key, Total = g.Sum(x => x.Value) });

// Pattern 2: Filter groups
var largeGroups = items
    .GroupBy(x => x.Category)
    .Where(g => g.Count() > 5)
    .Select(g => g.Key);

// Pattern 3: Nested grouping
var nested = items
    .GroupBy(x => x.Category)
    .Select(g => new
    {
        Category = g.Key,
        Subcategories = g.GroupBy(x => x.Subcategory)
    });

// Pattern 4: Join and group
var report = from c in customers
             join o in orders on c.Id equals o.CustomerId
             group o by c.Name into customerOrders
             select new
             {
                 Customer = customerOrders.Key,
                 Total = customerOrders.Sum(o => o.Amount)
             };
```

---

## Best Practices

**✅ DO:**
- Use appropriate join type for your needs
- Consider performance with large datasets
- Use method syntax for complex operations
- Test edge cases (empty groups, no matches)

**❌ DON'T:**
- Forget to handle null in left joins
- Use SelectMany when Select is sufficient
- Over-complicate with nested queries
- Ignore deferred execution implications

---

## Next Session Preview
Tomorrow: LINQ to Objects in depth and practical applications
