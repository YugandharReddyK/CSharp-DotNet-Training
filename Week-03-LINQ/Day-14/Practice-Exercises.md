# Day 14: Practice Exercises

## Exercise 1: File System Analysis (90 minutes)

Build a comprehensive file system analyzer using LINQ.

### Data Model

```csharp
public class FileAnalysis
{
    public string FilePath { get; set; } = string.Empty;
    public string FileName { get; set; } = string.Empty;
    public string Extension { get; set; } = string.Empty;
    public long SizeBytes { get; set; }
    public DateTime CreatedDate { get; set; }
    public DateTime ModifiedDate { get; set; }
    public string Directory { get; set; } = string.Empty;
}
```

### Requirements

1. **Scan Directory**: Recursively scan a directory and get all files
2. **Extension Statistics**: Group files by extension and show:
   - Count of files
   - Total size
   - Average file size
   - Largest file
3. **Find Duplicates**: Find files with same name but in different directories
4. **Old Files**: Find files not modified in last 6 months
5. **Large Files**: Find top 20 largest files with their sizes
6. **Directory Analysis**: For each subdirectory, show:
   - File count
   - Total size
   - Most common extension

### Starter Code

```csharp
public class FileSystemAnalyzer
{
    private readonly string rootPath;
    
    public FileSystemAnalyzer(string rootPath)
    {
        this.rootPath = rootPath;
    }
    
    public List<FileAnalysis> ScanFiles()
    {
        // TODO: Implement file scanning
        // Use Directory.GetFiles with SearchOption.AllDirectories
        // Map to FileAnalysis objects
        throw new NotImplementedException();
    }
    
    public Dictionary<string, ExtensionStats> GetExtensionStatistics()
    {
        var files = ScanFiles();
        
        // TODO: Group by extension and calculate statistics
        throw new NotImplementedException();
    }
    
    public List<DuplicateFileInfo> FindDuplicateNames()
    {
        var files = ScanFiles();
        
        // TODO: Find files with same name in different directories
        throw new NotImplementedException();
    }
    
    public List<FileAnalysis> FindOldFiles(int months)
    {
        var files = ScanFiles();
        
        // TODO: Find files not modified in specified months
        throw new NotImplementedException();
    }
    
    public List<FileAnalysis> GetLargestFiles(int count)
    {
        var files = ScanFiles();
        
        // TODO: Find largest files
        throw new NotImplementedException();
    }
    
    public Dictionary<string, DirectoryStats> GetDirectoryStatistics()
    {
        var files = ScanFiles();
        
        // TODO: Analyze each directory
        throw new NotImplementedException();
    }
}

public class ExtensionStats
{
    public int FileCount { get; set; }
    public long TotalSizeBytes { get; set; }
    public long AverageSizeBytes { get; set; }
    public string LargestFile { get; set; } = string.Empty;
    public long LargestFileSize { get; set; }
}

public class DuplicateFileInfo
{
    public string FileName { get; set; } = string.Empty;
    public List<string> Paths { get; set; } = new();
    public int Count { get; set; }
}

public class DirectoryStats
{
    public int FileCount { get; set; }
    public long TotalSizeBytes { get; set; }
    public string MostCommonExtension { get; set; } = string.Empty;
}
```

### Expected Output

```
Extension Statistics:
.cs    - 45 files, 2.3 MB total, 52 KB average, largest: Program.cs (250 KB)
.txt   - 12 files, 450 KB total, 37 KB average, largest: log.txt (150 KB)
.json  - 8 files, 120 KB total, 15 KB average, largest: config.json (45 KB)

Duplicate Files Found:
config.json - found in 3 locations:
  - C:\Project\config.json
  - C:\Project\backup\config.json
  - C:\Project\tests\config.json

Old Files (not modified in 6 months): 23 files
Largest file: data.csv (5.2 MB)
```

---

## Exercise 2: Text Processing Pipeline (90 minutes)

Build a text analysis tool using LINQ.

### Requirements

1. **Word Frequency**: Count word occurrences (case-insensitive)
2. **Sentence Analysis**: Extract and analyze sentences
3. **Character Statistics**: Letter frequency, vowel/consonant ratio
4. **Find Patterns**: Extract emails, URLs, phone numbers
5. **Readability Score**: Calculate average words per sentence
6. **Unique Words**: Find words that appear only once

### Starter Code

```csharp
public class TextAnalyzer
{
    private readonly string text;
    
    public TextAnalyzer(string text)
    {
        this.text = text;
    }
    
    public Dictionary<string, int> GetWordFrequency()
    {
        // TODO: Split text into words and count occurrences
        // Remove punctuation, convert to lowercase
        throw new NotImplementedException();
    }
    
    public List<SentenceInfo> AnalyzeSentences()
    {
        // TODO: Split by .!? and analyze each sentence
        throw new NotImplementedException();
    }
    
    public Dictionary<char, int> GetCharacterFrequency()
    {
        // TODO: Count each letter (case-insensitive)
        throw new NotImplementedException();
    }
    
    public TextStatistics GetStatistics()
    {
        // TODO: Calculate comprehensive statistics
        throw new NotImplementedException();
    }
    
    public List<string> ExtractEmails()
    {
        // TODO: Find patterns like word@word.word
        throw new NotImplementedException();
    }
    
    public List<string> FindUniqueWords()
    {
        // TODO: Find words that appear only once
        throw new NotImplementedException();
    }
}

public class SentenceInfo
{
    public string Text { get; set; } = string.Empty;
    public int WordCount { get; set; }
    public int CharacterCount { get; set; }
    public bool IsQuestion { get; set; }
    public bool IsExclamation { get; set; }
}

public class TextStatistics
{
    public int TotalWords { get; set; }
    public int UniqueWords { get; set; }
    public int TotalSentences { get; set; }
    public double AverageWordsPerSentence { get; set; }
    public double AverageSentenceLength { get; set; }
    public int VowelCount { get; set; }
    public int ConsonantCount { get; set; }
    public double VowelConsonantRatio { get; set; }
}
```

### Test Data

```csharp
string article = @"
Artificial Intelligence is transforming the world. Machine learning algorithms 
can analyze vast amounts of data. Is AI the future? Yes, it certainly is! 
Contact us at support@example.com for more information.

Deep learning models achieve remarkable accuracy. Neural networks mimic the 
human brain. What makes them so powerful? Their ability to learn from data.
";
```

### Expected Output

```
Text Statistics:
- Total Words: 52
- Unique Words: 45
- Total Sentences: 8
- Average Words per Sentence: 6.5
- Vowels: 142, Consonants: 186
- Vowel/Consonant Ratio: 0.76

Top 10 Words:
1. the - 4 occurrences
2. learning - 2 occurrences
3. data - 2 occurrences

Emails Found: support@example.com

Unique Words: transforming, algorithms, analyze, vast, amounts, certainly...
```

---

## Exercise 3: Custom LINQ Extensions (60 minutes)

Create useful LINQ extension methods.

### Requirements

Implement the following extensions:

1. **TakeEveryNth**: Take every Nth element
2. **WhereNotNull**: Filter out null values with proper types
3. **Partition**: Split into two groups based on predicate
4. **Chunk**: Split into fixed-size chunks
5. **RandomSample**: Get random elements
6. **MaxBy/MinBy**: Get max/min by selector (if not using C# 10+)

### Starter Code

```csharp
public static class LinqExtensions
{
    public static IEnumerable<T> TakeEveryNth<T>(
        this IEnumerable<T> source, 
        int n)
    {
        // TODO: Yield every Nth element (1st, (n+1)th, (2n+1)th, etc.)
        throw new NotImplementedException();
    }
    
    public static IEnumerable<T> WhereNotNull<T>(
        this IEnumerable<T?> source) 
        where T : class
    {
        // TODO: Filter nulls and return non-nullable enumerable
        throw new NotImplementedException();
    }
    
    public static (IEnumerable<T> Matching, IEnumerable<T> NonMatching) Partition<T>(
        this IEnumerable<T> source,
        Func<T, bool> predicate)
    {
        // TODO: Split into two groups without enumerating twice
        throw new NotImplementedException();
    }
    
    public static IEnumerable<IEnumerable<T>> Chunk<T>(
        this IEnumerable<T> source,
        int size)
    {
        // TODO: Split into chunks of specified size
        throw new NotImplementedException();
    }
    
    public static IEnumerable<T> RandomSample<T>(
        this IEnumerable<T> source,
        int count)
    {
        // TODO: Get random sample of elements
        // Hint: Use reservoir sampling algorithm
        throw new NotImplementedException();
    }
    
    public static T? MaxBy<T, TKey>(
        this IEnumerable<T> source,
        Func<T, TKey> selector)
        where TKey : IComparable<TKey>
    {
        // TODO: Find element with maximum key value
        throw new NotImplementedException();
    }
}
```

### Test Cases

```csharp
// Test TakeEveryNth
var numbers = Enumerable.Range(1, 20);
var everyThird = numbers.TakeEveryNth(3);
// Expected: [1, 4, 7, 10, 13, 16, 19]

// Test WhereNotNull
List<string?> words = new() { "hello", null, "world", null, "test" };
var nonNull = words.WhereNotNull();
// Expected: ["hello", "world", "test"]

// Test Partition
var (evens, odds) = numbers.Partition(n => n % 2 == 0);
// evens: [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
// odds:  [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]

// Test Chunk
var chunks = numbers.Chunk(5);
// Expected: [[1,2,3,4,5], [6,7,8,9,10], [11,12,13,14,15], [16,17,18,19,20]]

// Test RandomSample
var sample = numbers.RandomSample(5);
// Expected: 5 random numbers from 1-20

// Test MaxBy
List<Product> products = GetProducts();
var mostExpensive = products.MaxBy(p => p.Price);
// Expected: Product with highest price
```

---

## Exercise 4: CSV Data Processor (75 minutes)

Build a CSV file processor using LINQ.

### Requirements

1. Read CSV file with headers
2. Parse into typed objects
3. Handle different delimiters
4. Validate data
5. Transform and filter
6. Generate summary reports
7. Export to different format

### Starter Code

```csharp
public class CsvProcessor<T> where T : new()
{
    private readonly string filePath;
    private readonly char delimiter;
    
    public CsvProcessor(string filePath, char delimiter = ',')
    {
        this.filePath = filePath;
        this.delimiter = delimiter;
    }
    
    public List<T> ReadAll()
    {
        // TODO: Read CSV and map to type T
        // Use reflection to set properties
        throw new NotImplementedException();
    }
    
    public List<T> ReadWithValidation(Func<T, bool> validator)
    {
        // TODO: Read and validate each row
        throw new NotImplementedException();
    }
    
    public void WriteCsv(List<T> data, string outputPath)
    {
        // TODO: Write data to CSV format
        throw new NotImplementedException();
    }
    
    public Dictionary<string, object> GetSummary()
    {
        // TODO: Generate summary statistics
        throw new NotImplementedException();
    }
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty;
    public int Stock { get; set; }
}
```

### Sample CSV

```csv
Id,Name,Price,Category,Stock
1,Laptop,999.99,Electronics,50
2,Mouse,19.99,Electronics,200
3,Desk,299.99,Furniture,30
4,Chair,199.99,Furniture,45
5,Monitor,349.99,Electronics,60
```

### Tasks

```csharp
// 1. Read all products
var processor = new CsvProcessor<Product>("products.csv");
var products = processor.ReadAll();

// 2. Find expensive products
var expensive = products.Where(p => p.Price > 200);

// 3. Group by category with statistics
var categorySummary = products
    .GroupBy(p => p.Category)
    .Select(g => new
    {
        Category = g.Key,
        Count = g.Count(),
        TotalValue = g.Sum(p => p.Price * p.Stock),
        AvgPrice = g.Average(p => p.Price)
    });

// 4. Find low stock items
var lowStock = products.Where(p => p.Stock < 50);

// 5. Export filtered data
var electronics = products.Where(p => p.Category == "Electronics");
processor.WriteCsv(electronics, "electronics.csv");
```

---

## Exercise 5: Query Builder (90 minutes)

Create a dynamic query builder using LINQ expressions.

### Requirements

Build a flexible query system that allows:
1. Dynamic filtering
2. Sorting by any property
3. Pagination
4. Field selection
5. Composable queries

### Starter Code

```csharp
public class QueryBuilder<T>
{
    private IQueryable<T> query;
    
    public QueryBuilder(IEnumerable<T> data)
    {
        query = data.AsQueryable();
    }
    
    public QueryBuilder<T> Where(Expression<Func<T, bool>> predicate)
    {
        // TODO: Add where clause
        throw new NotImplementedException();
    }
    
    public QueryBuilder<T> OrderBy<TKey>(Expression<Func<T, TKey>> keySelector)
    {
        // TODO: Add order by clause
        throw new NotImplementedException();
    }
    
    public QueryBuilder<T> OrderByDescending<TKey>(Expression<Func<T, TKey>> keySelector)
    {
        // TODO: Add order by descending clause
        throw new NotImplementedException();
    }
    
    public QueryBuilder<T> Skip(int count)
    {
        query = query.Skip(count);
        return this;
    }
    
    public QueryBuilder<T> Take(int count)
    {
        query = query.Take(count);
        return this;
    }
    
    public List<T> ToList()
    {
        return query.ToList();
    }
    
    public PagedResult<T> ToPagedList(int page, int pageSize)
    {
        // TODO: Implement pagination
        throw new NotImplementedException();
    }
    
    public List<TResult> Select<TResult>(Expression<Func<T, TResult>> selector)
    {
        // TODO: Project to different type
        throw new NotImplementedException();
    }
}

public class PagedResult<T>
{
    public List<T> Items { get; set; } = new();
    public int TotalCount { get; set; }
    public int Page { get; set; }
    public int PageSize { get; set; }
    public int TotalPages { get; set; }
}
```

### Usage Example

```csharp
var products = GetProducts();

var queryBuilder = new QueryBuilder<Product>(products);

// Build complex query
var result = queryBuilder
    .Where(p => p.Category == "Electronics")
    .Where(p => p.Price > 100)
    .OrderByDescending(p => p.Price)
    .Skip(10)
    .Take(20)
    .ToList();

// Paginated query
var paged = new QueryBuilder<Product>(products)
    .Where(p => p.Stock > 0)
    .OrderBy(p => p.Name)
    .ToPagedList(page: 2, pageSize: 10);

// With projection
var names = new QueryBuilder<Product>(products)
    .Where(p => p.Price < 50)
    .OrderBy(p => p.Name)
    .Select(p => p.Name)
    .ToList();
```

---

## Exercise 6: Performance Challenge (120 minutes)

Optimize LINQ queries for large datasets.

### Scenario

You have a large product catalog (1 million products) and need to perform various queries efficiently.

### Setup

```csharp
// Generate test data
public static List<Product> GenerateLargeDataset(int count)
{
    var random = new Random(42);
    var categories = new[] { "Electronics", "Clothing", "Food", "Books", "Toys" };
    
    return Enumerable.Range(1, count)
        .Select(i => new Product
        {
            Id = i,
            Name = $"Product {i}",
            Price = (decimal)(random.NextDouble() * 1000),
            Category = categories[random.Next(categories.Length)],
            Stock = random.Next(0, 1000),
            Rating = random.Next(1, 6)
        })
        .ToList();
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty;
    public int Stock { get; set; }
    public int Rating { get; set; }
}
```

### Tasks

For each task, provide two implementations:
1. **Naive**: First implementation that works
2. **Optimized**: Improved version with better performance

```csharp
// 1. Find top 100 products by price in each category
public Dictionary<string, List<Product>> GetTopProductsByCategory(
    List<Product> products)
{
    // Naive implementation
    
    // Optimized implementation
}

// 2. Calculate statistics for multiple categories at once
public Dictionary<string, CategoryStats> GetCategoryStatistics(
    List<Product> products, 
    List<string> categories)
{
    // Naive implementation
    
    // Optimized implementation
}

// 3. Find products matching multiple criteria
public List<Product> SearchProducts(
    List<Product> products,
    decimal? minPrice,
    decimal? maxPrice,
    List<string>? categories,
    int? minRating)
{
    // Naive implementation
    
    // Optimized implementation
}

// 4. Parallel processing
public List<ProductAnalysis> AnalyzeProducts(List<Product> products)
{
    // Sequential implementation
    
    // Parallel implementation (PLINQ)
}

public class CategoryStats
{
    public int Count { get; set; }
    public decimal AveragePrice { get; set; }
    public decimal TotalValue { get; set; }
    public int LowStockCount { get; set; }
}

public class ProductAnalysis
{
    public int ProductId { get; set; }
    public decimal Score { get; set; }
    // Complex calculation: (Rating * 20) + (Stock / 10) - (Age in days / 100)
}
```

### Performance Benchmarking

```csharp
using System.Diagnostics;

public class PerformanceTester
{
    public static void BenchmarkQuery(string name, Action query, int iterations = 5)
    {
        var times = new List<long>();
        
        for (int i = 0; i < iterations; i++)
        {
            var sw = Stopwatch.StartNew();
            query();
            sw.Stop();
            times.Add(sw.ElapsedMilliseconds);
        }
        
        Console.WriteLine($"{name}:");
        Console.WriteLine($"  Average: {times.Average():F2}ms");
        Console.WriteLine($"  Min: {times.Min()}ms");
        Console.WriteLine($"  Max: {times.Max()}ms");
    }
}
```

### Optimization Hints

- Cache intermediate results
- Use appropriate data structures (HashSet, Dictionary)
- Filter early, transform late
- Avoid multiple enumerations
- Consider PLINQ for CPU-intensive operations
- Use indexed access when possible
- Minimize allocations

---

## Bonus Challenge: LINQ Expression Builder

Build a system that constructs LINQ queries from user input (like a search form).

```csharp
public class DynamicQueryBuilder<T>
{
    public IQueryable<T> BuildQuery(
        IQueryable<T> source,
        List<FilterCriteria> filters,
        string? sortField,
        bool sortDescending)
    {
        // TODO: Build query dynamically using Expression trees
        // Handle: equals, not equals, greater than, less than, contains
    }
}

public class FilterCriteria
{
    public string FieldName { get; set; } = string.Empty;
    public string Operator { get; set; } = string.Empty; // "eq", "ne", "gt", "lt", "contains"
    public object Value { get; set; } = null!;
}
```

---

## Submission Guidelines

For each exercise:
1. Complete implementation
2. Test with provided data
3. Add error handling
4. Document complex logic
5. For Exercise 6, include performance measurements

## Testing

Create unit tests for your implementations:

```csharp
[Fact]
public void FileSystemAnalyzer_FindsDuplicates()
{
    var analyzer = new FileSystemAnalyzer(@"C:\TestData");
    var duplicates = analyzer.FindDuplicateNames();
    
    Assert.NotEmpty(duplicates);
    Assert.All(duplicates, d => Assert.True(d.Count > 1));
}

[Fact]
public void TextAnalyzer_CountsWordsCorrectly()
{
    var analyzer = new TextAnalyzer("Hello world. Hello C#!");
    var freq = analyzer.GetWordFrequency();
    
    Assert.Equal(2, freq["hello"]);
    Assert.Equal(1, freq["world"]);
}
```

Good luck! 🚀
