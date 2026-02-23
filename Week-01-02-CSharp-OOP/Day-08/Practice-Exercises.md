# Day 8: Practice Exercises

## Exercise 1: Generic Collection Classes (90 minutes)

### Task
Implement custom generic collection classes from scratch.

### Requirements
```csharp
/*
Implement these generic collections:
1. CircularBuffer<T>
   - Fixed size buffer that overwrites oldest items
   - Methods: Add(), GetOldest(), IsFull(), Clear()

2. PriorityQueue<T> where T : IComparable<T>
   - Items dequeued by priority (highest first)
   - Methods: Enqueue(), Dequeue(), Peek()

3. BoundedStack<T>
   - Stack with maximum capacity
   - Methods: Push(), Pop(), Peek(), IsFull()
*/
```

### Starter Code
```csharp
// TODO: Implement CircularBuffer<T>
public class CircularBuffer<T>
{
    private T[] buffer;
    private int head;
    private int tail;
    private int count;
    
    public int Capacity { get; }
    public int Count => count;
    public bool IsFull => count == Capacity;
    public bool IsEmpty => count == 0;
    
    public CircularBuffer(int capacity)
    {
        if (capacity <= 0)
            throw new ArgumentException("Capacity must be positive");
        
        Capacity = capacity;
        buffer = new T[capacity];
        head = 0;
        tail = 0;
        count = 0;
    }
    
    public void Add(T item)
    {
        // TODO: Add item to buffer
        // If full, overwrite oldest item
    }
    
    public T GetOldest()
    {
        // TODO: Get oldest item without removing
    }
    
    public T Remove()
    {
        // TODO: Remove and return oldest item
    }
    
    public void Clear()
    {
        // TODO: Clear the buffer
    }
    
    public IEnumerable<T> GetAll()
    {
        // TODO: Return all items from oldest to newest
        yield break;
    }
}

// Test CircularBuffer
CircularBuffer<int> buffer = new(3);
buffer.Add(1);
buffer.Add(2);
buffer.Add(3);
buffer.Add(4);  // Overwrites 1
// Buffer should now contain: 2, 3, 4

foreach (int item in buffer.GetAll())
{
    Console.WriteLine(item);  // 2, 3, 4
}
```

---

## Exercise 2: Generic Repository Pattern (120 minutes)

### Task
Create a complete generic repository with CRUD operations and filtering.

### Requirements
```csharp
/*
Components:
1. IEntity interface: Id property
2. IRepository<T> interface: CRUD methods
3. InMemoryRepository<T>: Implementation
4. Specification<T>: Filter pattern

Features:
- Add, Update, Delete, GetById, GetAll
- Find with specification (predicate)
- Pagination support
- Sorting support
*/
```

### Template
```csharp
public interface IEntity
{
    int Id { get; set; }
}

public interface IRepository<T> where T : IEntity
{
    void Add(T entity);
    void Update(T entity);
    void Delete(int id);
    T? GetById(int id);
    IEnumerable<T> GetAll();
    IEnumerable<T> Find(Func<T, bool> predicate);
    IEnumerable<T> GetPage(int pageNumber, int pageSize);
}

// TODO: Implement InMemoryRepository<T>
public class InMemoryRepository<T> : IRepository<T> where T : IEntity
{
    private readonly List<T> entities = new();
    private int nextId = 1;
    
    public void Add(T entity)
    {
        entity.Id = nextId++;
        entities.Add(entity);
    }
    
    // TODO: Implement other methods
    
    public IEnumerable<T> Find(Func<T, bool> predicate)
    {
        return entities.Where(predicate);
    }
    
    public IEnumerable<T> GetPage(int pageNumber, int pageSize)
    {
        return entities
            .Skip((pageNumber - 1) * pageSize)
            .Take(pageSize);
    }
}

// Test entities
public class Product : IEntity
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty;
}

public class Customer : IEntity
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}

// Test code
IRepository<Product> productRepo = new InMemoryRepository<Product>();
productRepo.Add(new Product { Name = "Laptop", Price = 999.99m, Category = "Electronics" });
productRepo.Add(new Product { Name = "Mouse", Price = 25.50m, Category = "Electronics" });
productRepo.Add(new Product { Name = "Desk", Price = 299.99m, Category = "Furniture" });

// Find expensive products
var expensive = productRepo.Find(p => p.Price > 100);

// Get page
var page = productRepo.GetPage(1, 2);

// Works with different entity types
IRepository<Customer> customerRepo = new InMemoryRepository<Customer>();
customerRepo.Add(new Customer { Name = "Alice", Email = "alice@example.com" });
```

---

## Exercise 3: Generic Utility Methods (60 minutes)

### Task
Create a library of generic utility methods.

### Requirements
```csharp
/*
Implement these generic utilities:
1. FindMax<T>(list) where T : IComparable<T>
2. FindMin<T>(list) where T : IComparable<T>
3. Swap<T>(ref a, ref b)
4. Clone<T>(obj) where T : ICloneable
5. AreEqual<T>(a, b) where T : IEquatable<T>
6. ConvertAll<TInput, TOutput>(list, converter)
*/
```

### Implementation
```csharp
public static class GenericUtilities
{
    // TODO: Find maximum value
    public static T FindMax<T>(List<T> list) where T : IComparable<T>
    {
        if (list == null || list.Count == 0)
            throw new ArgumentException("List cannot be null or empty");
        
        T max = list[0];
        foreach (T item in list)
        {
            if (item.CompareTo(max) > 0)
                max = item;
        }
        return max;
    }
    
    // TODO: Find minimum value
    public static T FindMin<T>(List<T> list) where T : IComparable<T>
    {
        // Similar to FindMax
        throw new NotImplementedException();
    }
    
    // TODO: Swap two values
    public static void Swap<T>(ref T a, ref T b)
    {
        T temp = a;
        a = b;
        b = temp;
    }
    
    // TODO: Check if two values are equal
    public static bool AreEqual<T>(T a, T b) where T : IEquatable<T>
    {
        if (a == null && b == null) return true;
        if (a == null || b == null) return false;
        return a.Equals(b);
    }
    
    // TODO: Convert list from one type to another
    public static List<TOutput> ConvertAll<TInput, TOutput>(
        List<TInput> input,
        Func<TInput, TOutput> converter)
    {
        List<TOutput> result = new();
        foreach (TInput item in input)
        {
            result.Add(converter(item));
        }
        return result;
    }
    
    // TODO: Filter list
    public static List<T> Filter<T>(List<T> list, Predicate<T> predicate)
    {
        // Return only items matching predicate
        throw new NotImplementedException();
    }
    
    // TODO: Partition list into two groups
    public static (List<T> matching, List<T> notMatching) Partition<T>(
        List<T> list,
        Predicate<T> predicate)
    {
        // Split list into matching and not matching
        throw new NotImplementedException();
    }
}

// Test
List<int> numbers = new() { 5, 2, 8, 1, 9 };
int max = GenericUtilities.FindMax(numbers);  // 9
int min = GenericUtilities.FindMin(numbers);  // 1

int x = 10, y = 20;
GenericUtilities.Swap(ref x, ref y);  // x=20, y=10

List<string> names = new() { "Alice", "Bob", "Charlie" };
List<int> lengths = GenericUtilities.ConvertAll(names, n => n.Length);
// [5, 3, 7]

var (even, odd) = GenericUtilities.Partition(numbers, n => n % 2 == 0);
// even: [2, 8], odd: [5, 1, 9]
```

---

## Exercise 4: Generic Factory Pattern (90 minutes)

### Task
Implement a generic factory with object pooling.

### Requirements
```csharp
/*
Components:
1. IFactory<T> interface
2. SimpleFactory<T> - creates new instances
3. PooledFactory<T> - reuses instances
4. CachedFactory<T> - caches by key

All factories must work with types that have parameterless constructors.
*/
```

### Starter Code
```csharp
public interface IFactory<T> where T : new()
{
    T Create();
    void Release(T instance);  // Return to pool if applicable
}

// TODO: Simple factory
public class SimpleFactory<T> : IFactory<T> where T : new()
{
    public T Create()
    {
        return new T();
    }
    
    public void Release(T instance)
    {
        // Do nothing - no pooling
    }
}

// TODO: Pooled factory (object pooling)
public class PooledFactory<T> : IFactory<T> where T : new()
{
    private readonly Stack<T> pool = new();
    private readonly int maxPoolSize;
    
    public int PoolSize => pool.Count;
    
    public PooledFactory(int maxPoolSize = 10)
    {
        this.maxPoolSize = maxPoolSize;
    }
    
    public T Create()
    {
        if (pool.Count > 0)
        {
            Console.WriteLine("Reusing from pool");
            return pool.Pop();
        }
        
        Console.WriteLine("Creating new instance");
        return new T();
    }
    
    public void Release(T instance)
    {
        if (pool.Count < maxPoolSize)
        {
            // Reset instance if needed
            pool.Push(instance);
            Console.WriteLine($"Returned to pool (size: {pool.Count})");
        }
    }
}

// TODO: Cached factory (singleton per key)
public class CachedFactory<TKey, TValue> where TValue : new()
{
    private readonly Dictionary<TKey, TValue> cache = new();
    
    public TValue GetOrCreate(TKey key)
    {
        if (!cache.ContainsKey(key))
        {
            cache[key] = new TValue();
        }
        return cache[key];
    }
    
    public void Clear()
    {
        cache.Clear();
    }
}

// Test classes
public class Connection
{
    public int ConnectionId { get; set; }
    public bool IsOpen { get; set; }
    
    public Connection()
    {
        ConnectionId = Random.Shared.Next(1000);
        IsOpen = true;
    }
}

// Test
IFactory<Connection> pooledFactory = new PooledFactory<Connection>(5);

Connection conn1 = pooledFactory.Create();  // Creates new
Connection conn2 = pooledFactory.Create();  // Creates new
pooledFactory.Release(conn1);               // Returns to pool
Connection conn3 = pooledFactory.Create();  // Reuses conn1
```

---

## Exercise 5: Generic Comparison and Sorting (60 minutes)

### Task
Create generic comparison and sorting utilities.

### Requirements
```csharp
/*
Implement:
1. Custom IComparer<T> implementations
2. Generic sorting algorithms
3. Multi-key sorting

Create comparers for:
- Product by price (ascending/descending)
- Person by age then name
- String by length
*/
```

### Template
```csharp
// TODO: Generic comparer for products
public class ProductPriceComparer : IComparer<Product>
{
    private readonly bool ascending;
    
    public ProductPriceComparer(bool ascending = true)
    {
        this.ascending = ascending;
    }
    
    public int Compare(Product? x, Product? y)
    {
        if (x == null && y == null) return 0;
        if (x == null) return -1;
        if (y == null) return 1;
        
        int result = x.Price.CompareTo(y.Price);
        return ascending ? result : -result;
    }
}

// TODO: Generic multi-key comparer
public class PersonComparer : IComparer<Person>
{
    public int Compare(Person? x, Person? y)
    {
        if (x == null && y == null) return 0;
        if (x == null) return -1;
        if (y == null) return 1;
        
        // First by age
        int ageComparison = x.Age.CompareTo(y.Age);
        if (ageComparison != 0)
            return ageComparison;
        
        // Then by name
        return string.Compare(x.Name, y.Name, StringComparison.Ordinal);
    }
}

// TODO: Generic sorting class
public class Sorter<T>
{
    public static void BubbleSort(List<T> list, IComparer<T> comparer)
    {
        // Implement bubble sort using comparer
    }
    
    public static void QuickSort(List<T> list, IComparer<T> comparer)
    {
        // Implement quicksort using comparer
    }
}

// Test
List<Product> products = new()
{
    new Product { Name = "Laptop", Price = 999.99m },
    new Product { Name = "Mouse", Price = 25.50m },
    new Product { Name = "Keyboard", Price = 75.00m }
};

// Sort by price ascending
products.Sort(new ProductPriceComparer(true));

// Sort by price descending
products.Sort(new ProductPriceComparer(false));

List<Person> people = new()
{
    new Person { Name = "Alice", Age = 30 },
    new Person { Name = "Bob", Age = 25 },
    new Person { Name = "Charlie", Age = 25 }
};

// Sort by age then name
people.Sort(new PersonComparer());
```

---

## Challenge Exercise 6: Generic Linked List (150 minutes)

### Task
Implement a complete generic doubly-linked list from scratch.

### Requirements
```csharp
/*
Implement:
1. Node<T> class
2. LinkedList<T> class
3. Enumerator for foreach support
4. ICollection<T> interface

Methods:
- AddFirst(), AddLast(), AddBefore(), AddAfter()
- RemoveFirst(), RemoveLast(), Remove(value)
- Find(), Contains()
- Clear(), Count

Properties:
- First, Last
- Count

Support foreach iteration
*/
```

### Expected API
```csharp
LinkedList<int> list = new();
list.AddLast(1);
list.AddLast(2);
list.AddLast(3);
list.AddFirst(0);

foreach (int value in list)
{
    Console.WriteLine(value);  // 0, 1, 2, 3
}

list.Remove(2);
bool contains = list.Contains(2);  // false

Node<int>? node = list.Find(1);
if (node != null)
{
    list.AddAfter(node, 99);  // 0, 1, 99, 3
}
```

---

## Self-Study

### Research Topics
1. **Generic Constraints** - All constraint types and combinations
2. **Generic Delegates** - `Func<T>`, `Action<T>`, `Predicate<T>`
3. **Generic Variance** - Covariance and contravariance
4. **Generic Methods** - Type inference rules

### Practice
- Implement generic binary search tree
- Create generic graph data structure
- Build generic observer pattern

---

**Tomorrow**: Advanced generics, covariance, and contravariance
