# Day 15: Practice Exercises

## Exercise 1: Performance Optimization Challenge (120 minutes)

Optimize LINQ queries on a large dataset and measure improvements.

### Setup

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty;
    public int Stock { get; set; }
    public bool IsActive { get; set; }
    public DateTime CreatedDate { get; set; }
    public int Rating { get; set; }
}

// Generate large dataset
public static List<Product> GenerateProducts(int count)
{
    var random = new Random(42);
    var categories = new[] { "Electronics", "Clothing", "Food", "Books", "Toys", "Sports" };
    
    return Enumerable.Range(1, count)
        .Select(i => new Product
        {
            Id = i,
            Name = $"Product {i}",
            Price = (decimal)(random.NextDouble() * 1000),
            Category = categories[random.Next(categories.Length)],
            Stock = random.Next(0, 1000),
            IsActive = random.Next(2) == 0,
            CreatedDate = DateTime.Now.AddDays(-random.Next(365)),
            Rating = random.Next(1, 6)
        })
        .ToList();
}
```

### Requirements

For each task below, implement:
1. **Naive version** - First implementation
2. **Optimized version** - Improved performance
3. **Benchmark** - Measure and compare execution times

### Task 1: Complex Filtering

```csharp
// Find products matching multiple criteria
public class ProductSearcher
{
    private readonly List<Product> products;
    
    public ProductSearcher(List<Product> products)
    {
        this.products = products;
    }
    
    // Version 1: Naive implementation
    public List<Product> SearchNaive(
        decimal? minPrice,
        decimal? maxPrice,
        List<string>? categories,
        int? minRating,
        bool? isActive)
    {
        // TODO: Implement with separate Where clauses
        // Apply each filter separately
        throw new NotImplementedException();
    }
    
    // Version 2: Optimized implementation
    public List<Product> SearchOptimized(
        decimal? minPrice,
        decimal? maxPrice,
        List<string>? categories,
        int? minRating,
        bool? isActive)
    {
        // TODO: Implement with combined predicate
        // Build single where clause
        throw new NotImplementedException();
    }
}
```

### Task 2: Category Statistics

```csharp
public class CategoryAnalyzer
{
    private readonly List<Product> products;
    
    public CategoryAnalyzer(List<Product> products)
    {
        this.products = products;
    }
    
    // Version 1: Multiple queries
    public Dictionary<string, CategoryStats> GetStatsNaive()
    {
        var categories = products.Select(p => p.Category).Distinct();
        var result = new Dictionary<string, CategoryStats>();
        
        foreach (var category in categories)
        {
            // TODO: Separate query for each statistic
            // Count, sum, average, etc. in separate queries
            throw new NotImplementedException();
        }
        
        return result;
    }
    
    // Version 2: Single pass
    public Dictionary<string, CategoryStats> GetStatsOptimized()
    {
        // TODO: Calculate all stats in one GroupBy operation
        throw new NotImplementedException();
    }
}

public class CategoryStats
{
    public string Category { get; set; } = string.Empty;
    public int ProductCount { get; set; }
    public decimal TotalValue { get; set; }
    public decimal AveragePrice { get; set; }
    public int ActiveCount { get; set; }
    public int LowStockCount { get; set; }  // Stock < 50
}
```

### Task 3: Top N Per Category

```csharp
public class TopProductsFinder
{
    private readonly List<Product> products;
    
    public TopProductsFinder(List<Product> products)
    {
        this.products = products;
    }
    
    // Version 1: Separate queries
    public Dictionary<string, List<Product>> GetTopNNaive(int n)
    {
        var categories = products.Select(p => p.Category).Distinct();
        var result = new Dictionary<string, List<Product>>();
        
        foreach (var category in categories)
        {
            // TODO: Query products for each category separately
            throw new NotImplementedException();
        }
        
        return result;
    }
    
    // Version 2: Single query with grouping
    public Dictionary<string, List<Product>> GetTopNOptimized(int n)
    {
        // TODO: Group and take in single pass
        throw new NotImplementedException();
    }
}
```

### Task 4: Parallel Processing

```csharp
public class ProductProcessor
{
    // Simulate expensive computation
    private static double ExpensiveCalculation(Product product)
    {
        double result = 0;
        for (int i = 0; i < 10000; i++)
        {
            result += Math.Sqrt(product.Price) * Math.Log(product.Stock + 1);
        }
        return result;
    }
    
    // Version 1: Sequential
    public List<ProductScore> ProcessSequential(List<Product> products)
    {
        // TODO: Process each product sequentially
        throw new NotImplementedException();
    }
    
    // Version 2: Parallel (PLINQ)
    public List<ProductScore> ProcessParallel(List<Product> products)
    {
        // TODO: Use AsParallel() for parallel processing
        throw new NotImplementedException();
    }
    
    // Version 3: Parallel with optimal degree
    public List<ProductScore> ProcessParallelOptimized(List<Product> products)
    {
        // TODO: Use WithDegreeOfParallelism
        throw new NotImplementedException();
    }
}

public class ProductScore
{
    public int ProductId { get; set; }
    public double Score { get; set; }
}
```

### Benchmarking Framework

```csharp
public class PerformanceBenchmark
{
    public static BenchmarkResult Measure(string name, Action action, int iterations = 5)
    {
        // Warmup
        action();
        
        var times = new List<long>();
        var memoryBefore = GC.GetTotalMemory(true);
        
        for (int i = 0; i < iterations; i++)
        {
            var sw = Stopwatch.StartNew();
            action();
            sw.Stop();
            times.Add(sw.ElapsedMilliseconds);
        }
        
        var memoryAfter = GC.GetTotalMemory(false);
        var memoryUsed = memoryAfter - memoryBefore;
        
        return new BenchmarkResult
        {
            Name = name,
            AverageMs = times.Average(),
            MinMs = times.Min(),
            MaxMs = times.Max(),
            MemoryUsedBytes = memoryUsed
        };
    }
    
    public static void CompareBenchmarks(BenchmarkResult baseline, BenchmarkResult optimized)
    {
        var speedup = baseline.AverageMs / optimized.AverageMs;
        var memoryReduction = 
            (baseline.MemoryUsedBytes - optimized.MemoryUsedBytes) / 
            (double)baseline.MemoryUsedBytes * 100;
        
        Console.WriteLine($"\n=== Performance Comparison ===");
        Console.WriteLine($"Baseline:  {baseline.AverageMs:F2}ms");
        Console.WriteLine($"Optimized: {optimized.AverageMs:F2}ms");
        Console.WriteLine($"Speedup:   {speedup:F2}x");
        Console.WriteLine($"Memory saved: {memoryReduction:F1}%");
    }
}

public class BenchmarkResult
{
    public string Name { get; set; } = string.Empty;
    public double AverageMs { get; set; }
    public long MinMs { get; set; }
    public long MaxMs { get; set; }
    public long MemoryUsedBytes { get; set; }
}
```

### Testing

```csharp
// Test with different dataset sizes
var products1K = GenerateProducts(1_000);
var products10K = GenerateProducts(10_000);
var products100K = GenerateProducts(100_000);

// Test Task 1
var searcher = new ProductSearcher(products100K);

var result1 = PerformanceBenchmark.Measure("Search Naive", () =>
{
    searcher.SearchNaive(100, 500, new[] { "Electronics" }, 3, true);
});

var result2 = PerformanceBenchmark.Measure("Search Optimized", () =>
{
    searcher.SearchOptimized(100, 500, new[] { "Electronics" }, 3, true);
});

PerformanceBenchmark.CompareBenchmarks(result1, result2);
```

### Expected Improvements

Aim for:
- Task 1: 2-3x speedup
- Task 2: 5-10x speedup (avoiding multiple passes)
- Task 3: 3-5x speedup
- Task 4: 3-4x speedup on 4-core machine

---

## Exercise 2: LINQ vs Loop Comparison (60 minutes)

Compare LINQ and traditional loops for various scenarios.

### Scenarios to Implement

```csharp
public class LinqVsLoopComparison
{
    private readonly List<Product> products;
    
    public LinqVsLoopComparison(List<Product> products)
    {
        this.products = products;
    }
    
    // Scenario 1: Simple filtering
    public List<Product> FilterLinq()
    {
        // TODO: Filter active products with LINQ
        throw new NotImplementedException();
    }
    
    public List<Product> FilterLoop()
    {
        // TODO: Filter active products with foreach loop
        throw new NotImplementedException();
    }
    
    // Scenario 2: Transformation
    public List<string> TransformLinq()
    {
        // TODO: Get uppercase product names with LINQ
        throw new NotImplementedException();
    }
    
    public List<string> TransformLoop()
    {
        // TODO: Get uppercase product names with loop
        throw new NotImplementedException();
    }
    
    // Scenario 3: Aggregation
    public decimal SumLinq()
    {
        // TODO: Sum prices with LINQ
        throw new NotImplementedException();
    }
    
    public decimal SumLoop()
    {
        // TODO: Sum prices with loop
        throw new NotImplementedException();
    }
    
    // Scenario 4: Complex calculation
    public Dictionary<string, decimal> GroupSumLinq()
    {
        // TODO: Sum prices by category with LINQ
        throw new NotImplementedException();
    }
    
    public Dictionary<string, decimal> GroupSumLoop()
    {
        // TODO: Sum prices by category with loop
        throw new NotImplementedException();
    }
    
    // Scenario 5: Early termination
    public bool AnyExpensiveLinq()
    {
        // TODO: Check if any product > 900 with LINQ
        throw new NotImplementedException();
    }
    
    public bool AnyExpensiveLoop()
    {
        // TODO: Check if any product > 900 with loop
        throw new NotImplementedException();
    }
}
```

### Analysis Template

For each scenario, measure and analyze:

```csharp
public class ScenarioAnalysis
{
    public string ScenarioName { get; set; } = string.Empty;
    public long LinqTimeMs { get; set; }
    public long LoopTimeMs { get; set; }
    public long LinqMemoryBytes { get; set; }
    public long LoopMemoryBytes { get; set; }
    public string Winner { get; set; } = string.Empty;
    public string Recommendation { get; set; } = string.Empty;
}
```

### Questions to Answer

1. When is LINQ faster? When is loop faster?
2. What's the memory difference?
3. Which is more readable?
4. When would you choose each approach?

---

## Exercise 3: Memory-Efficient Data Processing (75 minutes)

Process a large dataset with minimal memory usage.

### Scenario

You have a 1GB CSV file with 10 million product records. Process it efficiently.

### Requirements

1. **Streaming Read**: Don't load entire file
2. **Filter**: Only active products
3. **Transform**: Calculate derived fields
4. **Aggregate**: Category summaries
5. **Export**: Write to output file

### Implementation

```csharp
public class LargeDataProcessor
{
    private readonly string inputPath;
    private readonly string outputPath;
    
    public LargeDataProcessor(string inputPath, string outputPath)
    {
        this.inputPath = inputPath;
        this.outputPath = outputPath;
    }
    
    // Version 1: Load all (memory intensive)
    public void ProcessLoadAll()
    {
        // TODO: 
        // 1. Read all lines into memory
        // 2. Parse all products
        // 3. Process
        // 4. Write output
        throw new NotImplementedException();
    }
    
    // Version 2: Stream processing
    public void ProcessStreaming()
    {
        // TODO:
        // 1. Read line by line
        // 2. Parse on the fly
        // 3. Process incrementally
        // 4. Write incrementally
        throw new NotImplementedException();
    }
    
    // Version 3: Batch processing
    public void ProcessBatches(int batchSize)
    {
        // TODO:
        // 1. Read in batches
        // 2. Process each batch
        // 3. Aggregate results
        // 4. Write output
        throw new NotImplementedException();
    }
    
    public CategorySummary[] GetCategorySummaries()
    {
        // TODO: Calculate summaries efficiently
        throw new NotImplementedException();
    }
}

public class CategorySummary
{
    public string Category { get; set; } = string.Empty;
    public int Count { get; set; }
    public decimal TotalValue { get; set; }
    public decimal AveragePrice { get; set; }
}
```

### Test Data Generation

```csharp
public static void GenerateLargeCsv(string path, int rows)
{
    using var writer = new StreamWriter(path);
    writer.WriteLine("Id,Name,Price,Category,Stock,IsActive");
    
    var random = new Random();
    var categories = new[] { "Electronics", "Clothing", "Food", "Books" };
    
    for (int i = 1; i <= rows; i++)
    {
        writer.WriteLine(
            $"{i},Product{i},{random.Next(10, 1000)}," +
            $"{categories[random.Next(categories.Length)]}," +
            $"{random.Next(0, 1000)},{random.Next(2) == 0}");
    }
}
```

### Memory Monitoring

```csharp
public class MemoryMonitor
{
    public static void MonitorMemory(string name, Action action)
    {
        GC.Collect();
        GC.WaitForPendingFinalizers();
        GC.Collect();
        
        var before = GC.GetTotalMemory(false);
        var sw = Stopwatch.StartNew();
        
        action();
        
        sw.Stop();
        var after = GC.GetTotalMemory(false);
        var used = (after - before) / (1024 * 1024); // MB
        
        Console.WriteLine($"{name}:");
        Console.WriteLine($"  Time: {sw.ElapsedMilliseconds}ms");
        Console.WriteLine($"  Memory: {used}MB");
    }
}
```

### Expected Results

- **LoadAll**: ~500MB memory usage
- **Streaming**: ~5MB memory usage
- **Batches**: ~50MB memory usage

---

## Exercise 4: Query Optimization Refactoring (60 minutes)

Refactor poorly written LINQ queries.

### Bad Queries to Fix

```csharp
public class BadQueries
{
    private readonly List<Product> products;
    
    // Problem 1: Multiple enumerations
    public ProductStats GetStats()
    {
        IEnumerable<Product> activeProducts = 
            products.Where(p => p.IsActive);
        
        return new ProductStats
        {
            Count = activeProducts.Count(),              // Enumeration 1
            TotalValue = activeProducts.Sum(p => p.Price), // Enumeration 2
            AvgPrice = activeProducts.Average(p => p.Price), // Enumeration 3
            MaxPrice = activeProducts.Max(p => p.Price)      // Enumeration 4
        };
    }
    
    // Problem 2: Late filtering
    public List<Product> GetExpensiveElectronics()
    {
        return products
            .OrderBy(p => p.Price)              // Orders everything
            .Select(p => new Product            // Transforms everything
            {
                Id = p.Id,
                Name = p.Name.ToUpper(),
                Price = p.Price
            })
            .Where(p => p.Price > 500)          // Then filters
            .Where(p => p.Category == "Electronics") // Then filters more
            .Take(10)
            .ToList();
    }
    
    // Problem 3: Unnecessary complexity
    public List<string> GetCategoryNames()
    {
        return products
            .Select(p => new { p.Category, p.IsActive })
            .Where(x => x.IsActive)
            .Select(x => x.Category)
            .Distinct()
            .OrderBy(c => c)
            .ToList();
    }
    
    // Problem 4: Inefficient grouping
    public Dictionary<string, int> CountByCategory()
    {
        var categories = products.Select(p => p.Category).Distinct();
        var result = new Dictionary<string, int>();
        
        foreach (var category in categories)
        {
            result[category] = products.Count(p => p.Category == category);
        }
        
        return result;
    }
    
    // Problem 5: Wrong operator usage
    public bool HasProducts()
    {
        return products.Count() > 0;  // Should use Any()
    }
    
    public Product? GetFirst()
    {
        return products.Where(p => p.IsActive).First(); // Should use FirstOrDefault
    }
}

public class ProductStats
{
    public int Count { get; set; }
    public decimal TotalValue { get; set; }
    public decimal AvgPrice { get; set; }
    public decimal MaxPrice { get; set; }
}
```

### Your Task

Refactor each method following best practices:

```csharp
public class GoodQueries
{
    private readonly List<Product> products;
    
    public ProductStats GetStats()
    {
        // TODO: Optimize to single enumeration
        throw new NotImplementedException();
    }
    
    public List<Product> GetExpensiveElectronics()
    {
        // TODO: Filter first, then order, then transform
        throw new NotImplementedException();
    }
    
    public List<string> GetCategoryNames()
    {
        // TODO: Simplify the query
        throw new NotImplementedException();
    }
    
    public Dictionary<string, int> CountByCategory()
    {
        // TODO: Use GroupBy
        throw new NotImplementedException();
    }
    
    public bool HasProducts()
    {
        // TODO: Use Any()
        throw new NotImplementedException();
    }
    
    public Product? GetFirst()
    {
        // TODO: Use FirstOrDefault
        throw new NotImplementedException();
    }
}
```

---

## Exercise 5: Real-World Scenario - Order Processing (90 minutes)

Build an efficient order processing system.

### Data Models

```csharp
public class Order
{
    public int Id { get; set; }
    public DateTime OrderDate { get; set; }
    public string CustomerId { get; set; } = string.Empty;
    public List<OrderItem> Items { get; set; } = new();
    public string Status { get; set; } = string.Empty;
    public decimal ShippingCost { get; set; }
}

public class OrderItem
{
    public int ProductId { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}

public class Customer
{
    public string Id { get; set; } = string.Empty;
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string Tier { get; set; } = string.Empty; // "Gold", "Silver", "Bronze"
}
```

### Requirements

Implement the following operations efficiently:

```csharp
public class OrderProcessor
{
    private readonly List<Order> orders;
    private readonly List<Customer> customers;
    
    // 1. Get revenue by month
    public Dictionary<string, decimal> GetMonthlyRevenue(int year)
    {
        // TODO: Group orders by month and sum total values
        throw new NotImplementedException();
    }
    
    // 2. Find top customers by total spend
    public List<CustomerSpending> GetTopCustomers(int count)
    {
        // TODO: Join orders with customers, sum spending
        throw new NotImplementedException();
    }
    
    // 3. Get product sales summary
    public List<ProductSales> GetProductSalesSummary()
    {
        // TODO: Flatten order items, group by product, calculate stats
        throw new NotImplementedException();
    }
    
    // 4. Find orders needing attention
    public List<Order> GetProblematicOrders()
    {
        // TODO: Find orders that are:
        // - Pending for more than 7 days
        // - Have total value > $1000
        // - Customer is Gold tier
        throw new NotImplementedException();
    }
    
    // 5. Calculate customer lifetime value
    public Dictionary<string, CustomerLifetimeValue> GetCustomerLTV()
    {
        // TODO: For each customer calculate:
        // - Total orders
        // - Total revenue
        // - Average order value
        // - Last order date
        throw new NotImplementedException();
    }
}

public class CustomerSpending
{
    public string CustomerId { get; set; } = string.Empty;
    public string CustomerName { get; set; } = string.Empty;
    public decimal TotalSpent { get; set; }
    public int OrderCount { get; set; }
}

public class ProductSales
{
    public int ProductId { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public int QuantitySold { get; set; }
    public decimal Revenue { get; set; }
    public int OrderCount { get; set; }
}

public class CustomerLifetimeValue
{
    public string CustomerId { get; set; } = string.Empty;
    public int TotalOrders { get; set; }
    public decimal TotalRevenue { get; set; }
    public decimal AverageOrderValue { get; set; }
    public DateTime LastOrderDate { get; set; }
}
```

### Test Data

```csharp
public static (List<Order>, List<Customer>) GenerateOrderData()
{
    var customers = Enumerable.Range(1, 100)
        .Select(i => new Customer
        {
            Id = $"CUST{i:D3}",
            Name = $"Customer {i}",
            Email = $"customer{i}@example.com",
            Tier = i % 10 == 0 ? "Gold" : i % 5 == 0 ? "Silver" : "Bronze"
        })
        .ToList();
    
    var random = new Random(42);
    var orders = new List<Order>();
    
    for (int i = 1; i <= 10000; i++)
    {
        var itemCount = random.Next(1, 6);
        var items = Enumerable.Range(1, itemCount)
            .Select(j => new OrderItem
            {
                ProductId = random.Next(1, 1001),
                ProductName = $"Product {random.Next(1, 1001)}",
                Quantity = random.Next(1, 10),
                UnitPrice = (decimal)(random.NextDouble() * 200)
            })
            .ToList();
        
        orders.Add(new Order
        {
            Id = i,
            OrderDate = DateTime.Now.AddDays(-random.Next(365)),
            CustomerId = customers[random.Next(customers.Count)].Id,
            Items = items,
            Status = random.Next(10) < 8 ? "Completed" : "Pending",
            ShippingCost = (decimal)(random.NextDouble() * 20)
        });
    }
    
    return (orders, customers);
}
```

---

## Submission Guidelines

For all exercises:

1. **Implementations**: Complete all naive and optimized versions
2. **Benchmarks**: Include performance measurements
3. **Analysis**: Document findings and explain optimizations
4. **Tests**: Add unit tests to verify correctness

### Documentation Template

```markdown
## Exercise [N]: [Title]

### Optimizations Applied
1. [Optimization 1]
2. [Optimization 2]

### Performance Results
- Naive: [X]ms, [Y]MB
- Optimized: [A]ms, [B]MB
- Improvement: [N]x faster, [M]% less memory

### Key Learnings
- [Learning 1]
- [Learning 2]

### Code Quality
- [✓] Error handling
- [✓] Unit tests
- [✓] Documentation
```

---

## Bonus: Performance Profiling

Use Visual Studio's profiling tools to analyze:
1. CPU usage
2. Memory allocations
3. Hot paths
4. GC pressure

Document findings and optimization opportunities!

Good luck with Week 3 completion! 🎯
