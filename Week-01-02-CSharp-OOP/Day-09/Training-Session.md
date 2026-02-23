# Day 9: Advanced Generics & Collections

## Training Session (1 hour)

### Session Objectives
- Master covariance and contravariance
- Understand generic delegates (Func, Action, Predicate)
- Learn advanced collection techniques
- Apply LINQ with generics
- Build flexible APIs with generics

---

## Part 1: Generic Delegates (15 minutes)

### Built-in Generic Delegates

```csharp
// FUNC<T> - Returns a value
Func<int, int, int> add = (a, b) => a + b;
int sum = add(5, 3);  // 8

Func<string, int> getLength = s => s.Length;
int length = getLength("Hello");  // 5

Func<int, bool> isEven = n => n % 2 == 0;
bool result = isEven(4);  // true

// ACTION<T> - Returns void
Action<string> print = message => Console.WriteLine(message);
print("Hello");

Action<int, int> printSum = (a, b) => Console.WriteLine($"Sum: {a + b}");
printSum(5, 3);

// PREDICATE<T> - Returns bool
Predicate<int> isPositive = n => n > 0;
bool positive = isPositive(5);  // true

Predicate<string> isEmpty = s => string.IsNullOrEmpty(s);
bool empty = isEmpty("");  // true
```

### Using Delegates with Collections

```csharp
public class DataProcessor<T>
{
    private List<T> items = new();
    
    public void AddItem(T item) => items.Add(item);
    
    // Use Func<T, bool> for filtering
    public List<T> Filter(Func<T, bool> predicate)
    {
        List<T> result = new();
        foreach (T item in items)
        {
            if (predicate(item))
                result.Add(item);
        }
        return result;
    }
    
    // Use Func<T, TResult> for transformation
    public List<TResult> Transform<TResult>(Func<T, TResult> selector)
    {
        List<TResult> result = new();
        foreach (T item in items)
        {
            result.Add(selector(item));
        }
        return result;
    }
    
    // Use Action<T> for iteration
    public void ForEach(Action<T> action)
    {
        foreach (T item in items)
        {
            action(item);
        }
    }
}

// Usage
DataProcessor<int> processor = new();
processor.AddItem(1);
processor.AddItem(2);
processor.AddItem(3);
processor.AddItem(4);

// Filter even numbers
List<int> evens = processor.Filter(n => n % 2 == 0);  // [2, 4]

// Transform to strings
List<string> strings = processor.Transform(n => $"Number: {n}");

// Print all
processor.ForEach(n => Console.WriteLine(n));
```

---

## Part 2: Covariance (10 minutes)

### Covariance with out keyword

```csharp
// COVARIANCE - Can use more derived type
// Applies to: interfaces and delegates with 'out' keyword

public interface IProducer<out T>  // 'out' = covariant
{
    T Produce();  // Can only return T (output position)
    // void Consume(T item);  // ❌ Cannot have T as parameter
}

public class AnimalProducer : IProducer<Animal>
{
    public Animal Produce() => new Animal();
}

public class DogProducer : IProducer<Dog>
{
    public Dog Produce() => new Dog();
}

// Covariance in action
IProducer<Dog> dogProducer = new DogProducer();

// ✅ Can assign to less derived type (Dog -> Animal)
IProducer<Animal> animalProducer = dogProducer;  // Covariance

Animal animal = animalProducer.Produce();  // Works! Gets Dog
```

### Real-World Example: IEnumerable<out T>

```csharp
// IEnumerable<T> is covariant
List<string> strings = new() { "Hello", "World" };

// ✅ Can assign to IEnumerable<object>
IEnumerable<object> objects = strings;  // Covariance!

foreach (object obj in objects)
{
    Console.WriteLine(obj);  // Works - strings are objects
}

// Another example
List<Dog> dogs = new() { new Dog(), new Dog() };
IEnumerable<Animal> animals = dogs;  // Covariance
```

---

## Part 3: Contravariance (10 minutes)

### Contravariance with in keyword

```csharp
// CONTRAVARIANCE - Can use less derived type
// Applies to: interfaces and delegates with 'in' keyword

public interface IConsumer<in T>  // 'in' = contravariant
{
    void Consume(T item);  // Can only take T as parameter (input position)
    // T Produce();  // ❌ Cannot return T
}

public class AnimalConsumer : IConsumer<Animal>
{
    public void Consume(Animal animal)
    {
        Console.WriteLine($"Consuming {animal.GetType().Name}");
    }
}

// Contravariance in action
IConsumer<Animal> animalConsumer = new AnimalConsumer();

// ✅ Can assign to more derived type (Animal -> Dog)
IConsumer<Dog> dogConsumer = animalConsumer;  // Contravariance!

dogConsumer.Consume(new Dog());  // Works! AnimalConsumer can consume dogs
```

### Real-World Example: IComparer<in T>

```csharp
// IComparer<T> is contravariant
public class AnimalAgeComparer : IComparer<Animal>
{
    public int Compare(Animal? x, Animal? y)
    {
        if (x == null && y == null) return 0;
        if (x == null) return -1;
        if (y == null) return 1;
        return x.Age.CompareTo(y.Age);
    }
}

// Can use Animal comparer for Dogs
IComparer<Animal> animalComparer = new AnimalAgeComparer();
IComparer<Dog> dogComparer = animalComparer;  // Contravariance!

List<Dog> dogs = new() { new Dog { Age = 5 }, new Dog { Age = 3 } };
dogs.Sort(dogComparer);  // Works! Uses AnimalAgeComparer
```

---

## Part 4: Variance Summary (5 minutes)

### Variance Rules

```csharp
┌──────────────────┬────────────┬──────────────┬──────────────────────┐
│ Variance Type    │ Keyword    │ Direction    │ Example              │
├──────────────────┼────────────┼──────────────┼──────────────────────┤
│ Covariance       │ out        │ More→Less    │ IEnumerable<T>       │
│                  │            │ (Dog→Animal) │ IProducer<T>         │
├──────────────────┼────────────┼──────────────┼──────────────────────┤
│ Contravariance   │ in         │ Less→More    │ IComparer<T>         │
│                  │            │ (Animal→Dog) │ IConsumer<T>         │
├──────────────────┼────────────┼──────────────┼──────────────────────┤
│ Invariance       │ (none)     │ Exact match  │ List<T>              │
│                  │            │              │ IRepository<T>       │
└──────────────────┴────────────┴──────────────┴──────────────────────┘

// COVARIANCE (out) - Produce/return values
interface IProducer<out T>
{
    T Produce();  // ✅ Return T
    // void Consume(T item);  // ❌ Cannot accept T
}

// CONTRAVARIANCE (in) - Consume/accept values
interface IConsumer<in T>
{
    void Consume(T item);  // ✅ Accept T
    // T Produce();  // ❌ Cannot return T
}

// INVARIANCE (no keyword) - Both input and output
interface IRepository<T>
{
    T Get();      // Both
    void Add(T item);  // input and output
}
```

---

## Part 5: Advanced Collection Patterns (20 minutes)

### Custom Collection with IEnumerable<T>

```csharp
public class PagedCollection<T> : IEnumerable<T>
{
    private readonly List<T> items;
    private readonly int pageSize;
    
    public int TotalPages => (int)Math.Ceiling((double)items.Count / pageSize);
    public int TotalItems => items.Count;
    
    public PagedCollection(IEnumerable<T> items, int pageSize)
    {
        this.items = items.ToList();
        this.pageSize = pageSize;
    }
    
    public IEnumerable<T> GetPage(int pageNumber)
    {
        return items
            .Skip((pageNumber - 1) * pageSize)
            .Take(pageSize);
    }
    
    public IEnumerator<T> GetEnumerator()
    {
        return items.GetEnumerator();
    }
    
    IEnumerator IEnumerable.GetEnumerator()
    {
        return GetEnumerator();
    }
}

// Usage
List<int> numbers = Enumerable.Range(1, 100).ToList();
PagedCollection<int> paged = new(numbers, 10);

Console.WriteLine($"Total pages: {paged.TotalPages}");

var page1 = paged.GetPage(1);  // 1-10
var page2 = paged.GetPage(2);  // 11-20
```

### Observable Collection

```csharp
public class ObservableCollection<T> : ICollection<T>
{
    private readonly List<T> items = new();
    
    public event Action<T>? ItemAdded;
    public event Action<T>? ItemRemoved;
    public event Action? CollectionCleared;
    
    public int Count => items.Count;
    public bool IsReadOnly => false;
    
    public void Add(T item)
    {
        items.Add(item);
        ItemAdded?.Invoke(item);
    }
    
    public bool Remove(T item)
    {
        bool removed = items.Remove(item);
        if (removed)
        {
            ItemRemoved?.Invoke(item);
        }
        return removed;
    }
    
    public void Clear()
    {
        items.Clear();
        CollectionCleared?.Invoke();
    }
    
    public bool Contains(T item) => items.Contains(item);
    
    public void CopyTo(T[] array, int arrayIndex)
    {
        items.CopyTo(array, arrayIndex);
    }
    
    public IEnumerator<T> GetEnumerator() => items.GetEnumerator();
    
    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
}

// Usage
ObservableCollection<int> collection = new();

collection.ItemAdded += item => Console.WriteLine($"Added: {item}");
collection.ItemRemoved += item => Console.WriteLine($"Removed: {item}");
collection.CollectionCleared += () => Console.WriteLine("Cleared!");

collection.Add(1);     // Triggers ItemAdded
collection.Add(2);     // Triggers ItemAdded
collection.Remove(1);  // Triggers ItemRemoved
collection.Clear();    // Triggers CollectionCleared
```

### Generic Builder Pattern

```csharp
public class QueryBuilder<T>
{
    private IEnumerable<T> source;
    private readonly List<Func<T, bool>> filters = new();
    private Func<T, object>? orderBy;
    private bool descending;
    private int? take;
    private int? skip;
    
    public QueryBuilder(IEnumerable<T> source)
    {
        this.source = source;
    }
    
    public QueryBuilder<T> Where(Func<T, bool> predicate)
    {
        filters.Add(predicate);
        return this;
    }
    
    public QueryBuilder<T> OrderBy(Func<T, object> selector)
    {
        orderBy = selector;
        descending = false;
        return this;
    }
    
    public QueryBuilder<T> OrderByDescending(Func<T, object> selector)
    {
        orderBy = selector;
        descending = true;
        return this;
    }
    
    public QueryBuilder<T> Take(int count)
    {
        take = count;
        return this;
    }
    
    public QueryBuilder<T> Skip(int count)
    {
        skip = count;
        return this;
    }
    
    public List<T> ToList()
    {
        IEnumerable<T> query = source;
        
        // Apply filters
        foreach (var filter in filters)
        {
            query = query.Where(filter);
        }
        
        // Apply ordering
        if (orderBy != null)
        {
            query = descending
                ? query.OrderByDescending(orderBy)
                : query.OrderBy(orderBy);
        }
        
        // Apply skip
        if (skip.HasValue)
        {
            query = query.Skip(skip.Value);
        }
        
        // Apply take
        if (take.HasValue)
        {
            query = query.Take(take.Value);
        }
        
        return query.ToList();
    }
}

// Extension method
public static class QueryBuilderExtensions
{
    public static QueryBuilder<T> Query<T>(this IEnumerable<T> source)
    {
        return new QueryBuilder<T>(source);
    }
}

// Usage
List<Product> products = GetProducts();

var result = products.Query()
    .Where(p => p.Price > 100)
    .Where(p => p.Category == "Electronics")
    .OrderByDescending(p => p.Price)
    .Take(10)
    .ToList();
```

---

## Key Takeaways

1. **Func<T>**: Generic delegate that returns a value
2. **Action<T>**: Generic delegate that returns void
3. **Predicate<T>**: Generic delegate that returns bool
4. **Covariance (out)**: Can use more derived type
5. **Contravariance (in)**: Can use less derived type
6. **IEnumerable<T>**: Covariant - safe for reading
7. **Custom collections**: Implement IEnumerable<T> or ICollection<T>

---

## Best Practices

**✅ DO:**
- Use `out` for interfaces that only produce values
- Use `in` for interfaces that only consume values
- Leverage built-in generic delegates (`Func`, `Action`)
- Implement `IEnumerable<T>` for custom collections
- Use fluent builder pattern with generics

**❌ DON'T:**
- Try to make `List<T>` covariant (it's invariant)
- Use variance when you need both input and output
- Overcomplicate with variance when not needed

---

## Next Session Preview
Tomorrow: SOLID principles and advanced OOP patterns
