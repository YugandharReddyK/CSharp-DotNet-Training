# Day 14: LINQ to Objects & Patterns

## Training Session (1 hour)

### Session Objectives
- Master LINQ with files and directories
- Work with strings using LINQ
- Understand custom LINQ operators
- Learn LINQ best practices and patterns
- Optimize LINQ queries

---

## Part 1: LINQ with Files (15 minutes)

### Reading and Processing Files

```csharp
// Read all lines from file
string[] lines = File.ReadAllLines("data.txt");

// Process with LINQ
var longLines = lines
    .Where(line => line.Length > 50)
    .OrderBy(line => line)
    .ToList();

// Read and parse CSV
var products = File.ReadAllLines("products.csv")
    .Skip(1)  // Skip header
    .Select(line => line.Split(','))
    .Select(parts => new Product
    {
        Id = int.Parse(parts[0]),
        Name = parts[1],
        Price = decimal.Parse(parts[2])
    })
    .ToList();

// Find files in directory
string[] allFiles = Directory.GetFiles(@"C:\Data", "*.*", SearchOption.AllDirectories);

var csvFiles = allFiles
    .Where(f => f.EndsWith(".csv"))
    .Select(f => new FileInfo(f))
    .OrderByDescending(f => f.Length)
    .Take(10);

// Group files by extension
var filesByExtension = Directory.GetFiles(@"C:\Data")
    .Select(f => new FileInfo(f))
    .GroupBy(f => f.Extension)
    .Select(g => new
    {
        Extension = g.Key,
        Count = g.Count(),
        TotalSize = g.Sum(f => f.Length)
    });
```

### Working with Directories

```csharp
// Find large files
var largeFiles = Directory.GetFiles(@"C:\Data", "*.*", SearchOption.AllDirectories)
    .Select(f => new FileInfo(f))
    .Where(f => f.Length > 1024 * 1024)  // > 1MB
    .OrderByDescending(f => f.Length)
    .Select(f => new
    {
        f.Name,
        SizeMB = f.Length / (1024 * 1024),
        f.LastWriteTime
    });

// Find duplicate files by name
var duplicates = Directory.GetFiles(@"C:\Data", "*.*", SearchOption.AllDirectories)
    .Select(f => new FileInfo(f))
    .GroupBy(f => f.Name)
    .Where(g => g.Count() > 1)
    .Select(g => new
    {
        FileName = g.Key,
        Count = g.Count(),
        Paths = g.Select(f => f.FullName).ToList()
    });

// Find empty directories
var emptyDirectories = Directory.GetDirectories(@"C:\Data", "*", SearchOption.AllDirectories)
    .Where(dir => !Directory.EnumerateFileSystemEntries(dir).Any());
```

---

## Part 2: LINQ with Strings (12 minutes)

### String Processing

```csharp
string text = "The quick brown fox jumps over the lazy dog";

// Split and analyze words
var words = text.Split(' ');

var longWords = words
    .Where(w => w.Length > 4)
    .OrderBy(w => w);

// Character frequency
var charFrequency = text
    .Where(c => char.IsLetter(c))
    .GroupBy(c => char.ToLower(c))
    .Select(g => new
    {
        Character = g.Key,
        Count = g.Count()
    })
    .OrderByDescending(x => x.Count);

// Find palindromes
List<string> words = new() { "radar", "hello", "level", "world", "civic" };

var palindromes = words
    .Where(w => w == new string(w.Reverse().ToArray()));

// Word statistics
var stats = words
    .Select(w => new
    {
        Word = w,
        Length = w.Length,
        Vowels = w.Count(c => "aeiou".Contains(char.ToLower(c))),
        Consonants = w.Count(c => char.IsLetter(c) && !"aeiou".Contains(char.ToLower(c)))
    });
```

### Text Analysis

```csharp
string document = File.ReadAllText("article.txt");

// Word count
var words = document
    .Split(new[] { ' ', '\n', '\r', '\t', '.', ',', '!', '?' }, 
           StringSplitOptions.RemoveEmptyEntries);

var wordCount = words
    .GroupBy(w => w.ToLower())
    .Select(g => new { Word = g.Key, Count = g.Count() })
    .OrderByDescending(x => x.Count)
    .Take(20);

// Find sentences
var sentences = document
    .Split(new[] { '.', '!', '?' }, StringSplitOptions.RemoveEmptyEntries)
    .Select(s => s.Trim())
    .Where(s => s.Length > 0);

var longSentences = sentences
    .Where(s => s.Split(' ').Length > 15)
    .ToList();

// Extract emails
string text = "Contact us at support@example.com or sales@company.org";

var emails = text
    .Split(' ')
    .Where(w => w.Contains('@') && w.Contains('.'));
```

---

## Part 3: Custom LINQ Operators (10 minutes)

### Extension Methods

```csharp
public static class LinqExtensions
{
    // Custom ForEach extension
    public static void ForEach<T>(this IEnumerable<T> source, Action<T> action)
    {
        foreach (T item in source)
        {
            action(item);
        }
    }
    
    // Batch items
    public static IEnumerable<IEnumerable<T>> Batch<T>(
        this IEnumerable<T> source, 
        int batchSize)
    {
        var batch = new List<T>(batchSize);
        
        foreach (T item in source)
        {
            batch.Add(item);
            
            if (batch.Count == batchSize)
            {
                yield return batch;
                batch = new List<T>(batchSize);
            }
        }
        
        if (batch.Count > 0)
        {
            yield return batch;
        }
    }
    
    // DistinctBy (C# 10 already has this, but as example)
    public static IEnumerable<T> DistinctBy<T, TKey>(
        this IEnumerable<T> source,
        Func<T, TKey> keySelector)
    {
        var seenKeys = new HashSet<TKey>();
        
        foreach (T item in source)
        {
            if (seenKeys.Add(keySelector(item)))
            {
                yield return item;
            }
        }
    }
    
    // MaxBy
    public static T? MaxBy<T, TKey>(
        this IEnumerable<T> source,
        Func<T, TKey> keySelector)
        where TKey : IComparable<TKey>
    {
        T? max = default;
        TKey? maxKey = default;
        bool hasValue = false;
        
        foreach (T item in source)
        {
            TKey key = keySelector(item);
            
            if (!hasValue || key.CompareTo(maxKey) > 0)
            {
                max = item;
                maxKey = key;
                hasValue = true;
            }
        }
        
        return max;
    }
}

// Usage
List<int> numbers = new() { 1, 2, 3, 4, 5 };

numbers.ForEach(n => Console.WriteLine(n));

var batches = numbers.Batch(2);
// [[1, 2], [3, 4], [5]]

List<Product> products = GetProducts();

var unique = products.DistinctBy(p => p.Name);

Product mostExpensive = products.MaxBy(p => p.Price);
```

---

## Part 4: LINQ Performance (13 minutes)

### Avoiding Multiple Enumerations

```csharp
// ❌ BAD - Enumerates multiple times
IEnumerable<int> numbers = GetNumbers().Where(n => n > 0);

int count = numbers.Count();      // Enumerates once
int sum = numbers.Sum();          // Enumerates again
int max = numbers.Max();          // Enumerates again

// ✅ GOOD - Enumerate once
var numbers = GetNumbers().Where(n => n > 0).ToList();

int count = numbers.Count;        // No enumeration
int sum = numbers.Sum();          // No enumeration
int max = numbers.Max();          // No enumeration
```

### Deferred vs Immediate Execution

```csharp
List<int> numbers = new() { 1, 2, 3, 4, 5 };

// DEFERRED - no execution yet
var query = numbers.Where(n =>
{
    Console.WriteLine($"Checking {n}");
    return n > 2;
});

Console.WriteLine("Query created");

// Executes when iterated
foreach (int n in query)
{
    Console.WriteLine($"Result: {n}");
}

// IMMEDIATE - executes now
var list = numbers.Where(n =>
{
    Console.WriteLine($"Checking {n}");
    return n > 2;
}).ToList();

Console.WriteLine("List created");
```

### Query Optimization

```csharp
// ❌ BAD - Filtering after ordering
var result = products
    .OrderBy(p => p.Price)
    .Where(p => p.Category == "Electronics")  // Late filter
    .Take(10);

// ✅ GOOD - Filter first
var result = products
    .Where(p => p.Category == "Electronics")  // Early filter
    .OrderBy(p => p.Price)
    .Take(10);

// ❌ BAD - Unnecessary transformations
var names = products
    .Select(p => new { p.Name, p.Price })
    .Select(x => x.Name);

// ✅ GOOD - Direct selection
var names = products.Select(p => p.Name);

// ❌ BAD - Multiple iterations
bool hasExpensive = products.Any(p => p.Price > 1000);
bool hasCheap = products.Any(p => p.Price < 10);

// ✅ GOOD - Single iteration
var (hasExpensive, hasCheap) = products.Aggregate(
    (expensive: false, cheap: false),
    (acc, p) => (
        acc.expensive || p.Price > 1000,
        acc.cheap || p.Price < 10
    ));
```

### Parallel LINQ (PLINQ)

```csharp
// Process large dataset in parallel
var largeList = Enumerable.Range(1, 10_000_000).ToList();

// Regular LINQ
var result = largeList
    .Where(n => IsPrime(n))
    .Sum();

// Parallel LINQ
var resultParallel = largeList
    .AsParallel()
    .Where(n => IsPrime(n))
    .Sum();

// With degree of parallelism
var resultParallel2 = largeList
    .AsParallel()
    .WithDegreeOfParallelism(4)
    .Where(n => IsPrime(n))
    .Sum();

// Ordered parallel query
var ordered = largeList
    .AsParallel()
    .AsOrdered()
    .Where(n => n % 2 == 0)
    .Take(1000);
```

---

## Part 5: Common Patterns (10 minutes)

### Repository Pattern with LINQ

```csharp
public interface IRepository<T>
{
    IQueryable<T> GetAll();
    T? GetById(int id);
    IEnumerable<T> Find(Expression<Func<T, bool>> predicate);
}

public class Repository<T> : IRepository<T> where T : class
{
    private readonly List<T> data = new();
    
    public IQueryable<T> GetAll()
    {
        return data.AsQueryable();
    }
    
    public T? GetById(int id)
    {
        // Assumes T has Id property
        var idProperty = typeof(T).GetProperty("Id");
        return data.FirstOrDefault(item => 
            (int)idProperty.GetValue(item)! == id);
    }
    
    public IEnumerable<T> Find(Expression<Func<T, bool>> predicate)
    {
        return data.AsQueryable().Where(predicate);
    }
}

// Usage
var productRepo = new Repository<Product>();

// Caller can build complex queries
var electronics = productRepo.GetAll()
    .Where(p => p.Category == "Electronics")
    .OrderBy(p => p.Price)
    .Take(10);
```

### Specification Pattern

```csharp
public interface ISpecification<T>
{
    bool IsSatisfiedBy(T entity);
    Expression<Func<T, bool>> ToExpression();
}

public class ProductInCategorySpec : ISpecification<Product>
{
    private readonly string category;
    
    public ProductInCategorySpec(string category)
    {
        this.category = category;
    }
    
    public bool IsSatisfiedBy(Product entity)
    {
        return entity.Category == category;
    }
    
    public Expression<Func<Product, bool>> ToExpression()
    {
        return p => p.Category == category;
    }
}

// Combine specifications
public class AndSpecification<T> : ISpecification<T>
{
    private readonly ISpecification<T> left;
    private readonly ISpecification<T> right;
    
    public AndSpecification(ISpecification<T> left, ISpecification<T> right)
    {
        this.left = left;
        this.right = right;
    }
    
    public bool IsSatisfiedBy(T entity)
    {
        return left.IsSatisfiedBy(entity) && right.IsSatisfiedBy(entity);
    }
    
    public Expression<Func<T, bool>> ToExpression()
    {
        // Combine expressions
        var leftExpr = left.ToExpression();
        var rightExpr = right.ToExpression();
        
        var parameter = Expression.Parameter(typeof(T));
        var combined = Expression.AndAlso(
            Expression.Invoke(leftExpr, parameter),
            Expression.Invoke(rightExpr, parameter));
        
        return Expression.Lambda<Func<T, bool>>(combined, parameter);
    }
}

// Usage
var spec = new AndSpecification<Product>(
    new ProductInCategorySpec("Electronics"),
    new PriceRangeSpec(100, 1000));

var products = allProducts.Where(spec.ToExpression().Compile());
```

---

## Key Takeaways

1. **Files**: LINQ works great with file system operations
2. **Strings**: Process text efficiently with LINQ
3. **Custom operators**: Extend LINQ with your own methods
4. **Performance**: Be aware of deferred execution and multiple enumerations
5. **PLINQ**: Use for CPU-intensive operations on large datasets

---

## Best Practices

**✅ DO:**
- Call `ToList()` when you need to enumerate multiple times
- Filter before ordering for better performance
- Use `AsParallel()` for CPU-intensive operations
- Create custom extensions for domain-specific operations

**❌ DON'T:**
- Enumerate deferred queries multiple times
- Use PLINQ for small datasets (overhead)
- Forget about lazy evaluation
- Create overly complex custom operators

---

## Next Session Preview
Tomorrow: LINQ performance optimization and advanced techniques
