# Day 3: Arrays, Strings & Collections Basics

## Training Session (1 hour)

### Session Objectives
- Master arrays and multi-dimensional arrays
- Advanced string manipulation techniques
- Introduction to generic collections
- Understand List<T> vs ArrayList

---

## Part 1: Arrays (15 minutes)

### Array Basics

```csharp
// Declaration and initialization
int[] numbers = new int[5];           // Default values (0)
int[] numbers2 = { 1, 2, 3, 4, 5 };   // Initialize with values
int[] numbers3 = new int[] { 1, 2, 3 }; // Explicit initialization

// Array properties
Console.WriteLine(numbers.Length);     // 5
Console.WriteLine(numbers.Rank);       // 1 (dimensions)

// Accessing elements
numbers[0] = 10;
int first = numbers[0];

// Array bounds
int[] arr = new int[3];
arr[3] = 5;  // ❌ Runtime error: IndexOutOfRangeException

// Iterating
foreach (int num in numbers)
{
    Console.WriteLine(num);
}

for (int i = 0; i < numbers.Length; i++)
{
    Console.WriteLine($"{i}: {numbers[i]}");
}
```

### Multi-Dimensional Arrays

```csharp
// RECTANGULAR ARRAY (2D)
int[,] matrix = new int[3, 4];  // 3 rows, 4 columns
int[,] matrix2 = {
    { 1, 2, 3, 4 },
    { 5, 6, 7, 8 },
    { 9, 10, 11, 12 }
};

// Access elements
matrix[0, 0] = 1;
int value = matrix[1, 2];

// Dimensions
Console.WriteLine(matrix.GetLength(0));  // 3 (rows)
Console.WriteLine(matrix.GetLength(1));  // 4 (columns)

// Iterate
for (int i = 0; i < matrix.GetLength(0); i++)
{
    for (int j = 0; j < matrix.GetLength(1); j++)
    {
        Console.Write($"{matrix[i, j]} ");
    }
    Console.WriteLine();
}

// JAGGED ARRAY (array of arrays)
int[][] jagged = new int[3][];
jagged[0] = new int[] { 1, 2 };
jagged[1] = new int[] { 3, 4, 5, 6 };
jagged[2] = new int[] { 7 };

// Access
int val = jagged[1][2];  // 5

// Different row lengths
foreach (int[] row in jagged)
{
    Console.WriteLine(string.Join(", ", row));
}
```

### Array Methods

```csharp
int[] numbers = { 5, 2, 8, 1, 9 };

// Sorting
Array.Sort(numbers);  // In-place: { 1, 2, 5, 8, 9 }
Array.Reverse(numbers);  // { 9, 8, 5, 2, 1 }

// Searching
int index = Array.IndexOf(numbers, 8);  // 1
bool exists = Array.Exists(numbers, n => n > 5);  // true

// Copying
int[] copy = new int[numbers.Length];
Array.Copy(numbers, copy, numbers.Length);

// Finding
int? firstLarge = Array.Find(numbers, n => n > 5);  // 9
int[] allLarge = Array.FindAll(numbers, n => n > 5);  // { 9, 8 }

// Resizing (creates new array)
Array.Resize(ref numbers, 10);  // Now length 10
```

---

## Part 2: Advanced String Operations (20 minutes)

### String Methods

```csharp
string text = "  Hello World  ";

// Trimming
text.Trim();           // "Hello World"
text.TrimStart();      // "Hello World  "
text.TrimEnd();        // "  Hello World"

// Case conversion
text.ToUpper();        // "  HELLO WORLD  "
text.ToLower();        // "  hello world  "

// Searching
text.Contains("World");        // true
text.StartsWith("Hello");      // false (has spaces)
text.EndsWith("World");        // false (has spaces)
text.IndexOf("World");         // 8
text.LastIndexOf("o");         // 9

// Substring
text.Substring(2, 5);          // "Hello"
text.Substring(8);             // "World  "

// Replacement
text.Replace("World", "C#");   // "  Hello C#  "
text.Replace(" ", "");         // "HelloWorld"

// Splitting
string csv = "apple,banana,cherry";
string[] fruits = csv.Split(',');  // { "apple", "banana", "cherry" }

string sentence = "Hello World from C#";
string[] words = sentence.Split(' ');

// With options
string data = "a,,b,,,c";
string[] parts = data.Split(',', StringSplitOptions.RemoveEmptyEntries);
// { "a", "b", "c" }

// Joining
string result = string.Join(", ", fruits);  // "apple, banana, cherry"
```

### String Formatting

```csharp
// Composite formatting
string.Format("Name: {0}, Age: {1}", "Alice", 30);

// String interpolation (preferred)
string name = "Alice";
int age = 30;
string msg = $"Name: {name}, Age: {age}";

// Alignment
$"{"Left",-10}";    // "Left      " (left-aligned, 10 chars)
$"{"Right",10}";    // "     Right" (right-aligned)

// Formatting numbers
double price = 123.456;
$"{price:C}";       // $123.46 (currency)
$"{price:F2}";      // 123.46 (2 decimals)
$"{price:N}";       // 123.46 (thousands separator)
$"{price:P}";       // 12,345.60% (percentage)

// Dates
DateTime now = DateTime.Now;
$"{now:yyyy-MM-dd}";           // 2026-02-24
$"{now:HH:mm:ss}";             // 14:30:45
$"{now:dddd, MMMM dd, yyyy}";  // Tuesday, February 24, 2026
```

### StringBuilder Deep Dive

```csharp
using System.Text;

StringBuilder sb = new StringBuilder();

// Append
sb.Append("Hello");
sb.Append(' ');
sb.Append("World");
sb.AppendLine("!");  // Adds newline

// Chaining
sb.Append("First ")
  .Append("Second ")
  .Append("Third");

// Insert
sb.Insert(0, "Start: ");

// Replace
sb.Replace("World", "C#");

// Remove
sb.Remove(0, 7);  // Remove first 7 characters

// Convert to string
string result = sb.ToString();

// Capacity management
StringBuilder sb2 = new StringBuilder(100);  // Initial capacity
Console.WriteLine(sb2.Capacity);  // 100
Console.WriteLine(sb2.Length);    // 0
```

---

## Part 3: Generic Collections (20 minutes)

### List<T> - Most Common Collection

**List<T> vs ArrayList**: List is type-safe and doesn't require boxing!

```csharp
using System.Collections.Generic;

// Create list
List<int> numbers = new List<int>();
List<string> names = new List<string> { "Alice", "Bob", "Charlie" };

// Add elements
numbers.Add(1);
numbers.Add(2);
numbers.AddRange(new[] { 3, 4, 5 });

// Insert
numbers.Insert(0, 0);  // Insert at index 0

// Access
int first = numbers[0];
int last = numbers[numbers.Count - 1];

// Remove
numbers.Remove(3);       // Remove first occurrence of 3
numbers.RemoveAt(0);     // Remove at index
numbers.Clear();         // Remove all

// Search
bool contains = names.Contains("Alice");
int index = names.IndexOf("Bob");

// Iteration
foreach (string name in names)
{
    Console.WriteLine(name);
}

// Sort
numbers.Sort();
numbers.Reverse();

// Filtering (preview of LINQ)
List<int> evens = numbers.FindAll(n => n % 2 == 0);
int? firstEven = numbers.Find(n => n % 2 == 0);
```

### Dictionary<TKey, TValue>

**Like Python dict or Java HashMap**

```csharp
// Create
Dictionary<string, int> ages = new Dictionary<string, int>();
Dictionary<string, string> capitals = new Dictionary<string, string>
{
    { "USA", "Washington" },
    { "France", "Paris" },
    { "Japan", "Tokyo" }
};

// Or with collection initializer (C# 6+)
var scores = new Dictionary<string, int>
{
    ["Alice"] = 95,
    ["Bob"] = 87,
    ["Charlie"] = 92
};

// Add
ages["Alice"] = 30;
ages.Add("Bob", 25);  // Throws if key exists

// Update
ages["Alice"] = 31;

// Get
int aliceAge = ages["Alice"];  // Throws if key doesn't exist

// Safe get
if (ages.TryGetValue("Alice", out int age))
{
    Console.WriteLine(age);
}

// Check existence
bool hasAlice = ages.ContainsKey("Alice");
bool hasAge30 = ages.ContainsValue(30);

// Remove
ages.Remove("Bob");

// Iterate
foreach (KeyValuePair<string, int> pair in ages)
{
    Console.WriteLine($"{pair.Key}: {pair.Value}");
}

// Keys and values
foreach (string name in ages.Keys)
{
    Console.WriteLine(name);
}
```

### HashSet<T>

**Like Python set or Java HashSet**

```csharp
// Create
HashSet<int> set = new HashSet<int> { 1, 2, 3 };

// Add (no duplicates)
set.Add(4);
set.Add(2);  // Ignored, already exists

// Remove
set.Remove(1);

// Check
bool has3 = set.Contains(3);

// Set operations
HashSet<int> set1 = new HashSet<int> { 1, 2, 3 };
HashSet<int> set2 = new HashSet<int> { 3, 4, 5 };

set1.UnionWith(set2);         // { 1, 2, 3, 4, 5 }
set1.IntersectWith(set2);     // { 3 }
set1.ExceptWith(set2);        // { 1, 2 }
```

---

## Part 4: Collection Choice Guide (5 minutes)

### When to Use What

| Collection | Use When | Like In Python/Java |
|------------|----------|---------------------|
| `List<T>` | Ordered, indexed access, frequent additions | Python list / Java ArrayList |
| `Dictionary<K,V>` | Key-value pairs, fast lookups | Python dict / Java HashMap |
| `HashSet<T>` | Unique items, fast membership test | Python set / Java HashSet |
| `Queue<T>` | FIFO operations | Python deque / Java Queue |
| `Stack<T>` | LIFO operations | Python list / Java Stack |
| `Array` | Fixed size, high performance | Python list / Java array |

### Performance Characteristics

```csharp
// List<T>
// Add: O(1) amortized
// Insert: O(n)
// Remove: O(n)
// Index access: O(1)
// Search: O(n)

// Dictionary<K,V>
// Add: O(1) amortized
// Lookup: O(1)
// Remove: O(1)

// HashSet<T>
// Add: O(1)
// Contains: O(1)
// Remove: O(1)
```

---

## Key Takeaways

1. **Arrays** are fixed-size, use List<T> for dynamic sizing
2. **StringBuilder** for multiple string concatenations
3. **List<T>** is the most versatile collection
4. **Dictionary<K,V>** for fast lookups by key
5. **HashSet<T>** for unique items and set operations
6. Always use **generic collections** (List<T>) not old ones (ArrayList)

---

## Common Patterns

```csharp
// Check before add (Dictionary)
if (!dict.ContainsKey(key))
    dict[key] = value;

// Or use TryAdd (C# 10+)
dict.TryAdd(key, value);

// List to Dictionary
List<Person> people = GetPeople();
Dictionary<int, Person> peopleById = people.ToDictionary(p => p.Id);

// Remove while iterating (use ToList() to avoid modification during iteration)
foreach (var item in list.ToList())
{
    if (condition)
        list.Remove(item);
}
```

---

## Next Session Preview
Tomorrow: Classes, objects, constructors, and encapsulation
