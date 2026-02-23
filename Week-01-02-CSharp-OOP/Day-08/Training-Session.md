# Day 8: Generics

## Training Session (1 hour)

### Session Objectives
- Understand generic types and methods
- Master type parameters and constraints
- Learn built-in generic collections
- Understand covariance and contravariance basics
- Apply generics to create reusable code

---

## Part 1: Introduction to Generics (15 minutes)

### Without Generics - The Problem

```csharp
// ❌ WITHOUT GENERICS - Need different classes for each type
public class IntStack
{
    private List<int> items = new();
    public void Push(int item) => items.Add(item);
    public int Pop() => items[^1];
}

public class StringStack
{
    private List<string> items = new();
    public void Push(string item) => items.Add(item);
    public string Pop() => items[^1];
}

// Using object - loses type safety
public class ObjectStack
{
    private List<object> items = new();
    public void Push(object item) => items.Add(item);
    public object Pop() => items[^1];  // Must cast
}

ObjectStack stack = new();
stack.Push(42);
int value = (int)stack.Pop();  // Runtime cast, can fail!
```

### With Generics - The Solution

```csharp
// ✅ WITH GENERICS - One class for all types
public class Stack<T>
{
    private List<T> items = new();
    
    public void Push(T item)
    {
        items.Add(item);
    }
    
    public T Pop()
    {
        if (items.Count == 0)
            throw new InvalidOperationException("Stack is empty");
        
        T item = items[^1];
        items.RemoveAt(items.Count - 1);
        return item;
    }
    
    public T Peek()
    {
        if (items.Count == 0)
            throw new InvalidOperationException("Stack is empty");
        
        return items[^1];
    }
    
    public int Count => items.Count;
}

// Type-safe usage
Stack<int> intStack = new();
intStack.Push(42);
intStack.Push(100);
int value = intStack.Pop();  // No cast needed!

Stack<string> stringStack = new();
stringStack.Push("Hello");
string text = stringStack.Pop();  // Type-safe!
```

---

## Part 2: Generic Methods (15 minutes)

### Generic Method Syntax

```csharp
public class Utilities
{
    // Generic method
    public static void Swap<T>(ref T a, ref T b)
    {
        T temp = a;
        a = b;
        b = temp;
    }
    
    // Generic method with multiple type parameters
    public static KeyValuePair<TKey, TValue> CreatePair<TKey, TValue>(TKey key, TValue value)
    {
        return new KeyValuePair<TKey, TValue>(key, value);
    }
    
    // Generic method to find item
    public static T? Find<T>(List<T> list, Predicate<T> match)
    {
        foreach (T item in list)
        {
            if (match(item))
                return item;
        }
        return default(T);  // null for reference types, 0 for value types
    }
}

// Usage
int x = 10, y = 20;
Utilities.Swap(ref x, ref y);  // Type inference
Console.WriteLine($"x={x}, y={y}");  // x=20, y=10

var pair = Utilities.CreatePair("name", 42);  // <string, int>

List<int> numbers = new() { 1, 2, 3, 4, 5 };
int? result = Utilities.Find(numbers, n => n > 3);  // 4
```

### Generic Extension Methods

```csharp
public static class Extensions
{
    // Generic extension method
    public static bool IsEmpty<T>(this List<T> list)
    {
        return list.Count == 0;
    }
    
    public static T GetRandomElement<T>(this List<T> list)
    {
        Random random = new();
        int index = random.Next(list.Count);
        return list[index];
    }
    
    public static List<T> Shuffle<T>(this List<T> list)
    {
        Random random = new();
        return list.OrderBy(x => random.Next()).ToList();
    }
}

// Usage
List<string> names = new() { "Alice", "Bob", "Charlie" };
if (!names.IsEmpty())
{
    string randomName = names.GetRandomElement();
    Console.WriteLine($"Random: {randomName}");
}

List<int> numbers = new() { 1, 2, 3, 4, 5 };
List<int> shuffled = numbers.Shuffle();
```

---

## Part 3: Generic Constraints (15 minutes)

### Type Constraints

```csharp
// 1. CLASS CONSTRAINT - must be reference type
public class Repository<T> where T : class
{
    private List<T> items = new();
    
    public void Add(T item)
    {
        if (item == null)  // Can check for null with class constraint
            throw new ArgumentNullException(nameof(item));
        
        items.Add(item);
    }
}

// 2. STRUCT CONSTRAINT - must be value type
public class ValueStorage<T> where T : struct
{
    private T value;
    
    public bool HasValue { get; private set; }
    
    public T Value
    {
        get => HasValue ? value : throw new InvalidOperationException();
        set
        {
            this.value = value;
            HasValue = true;
        }
    }
}

// 3. NEW() CONSTRAINT - must have parameterless constructor
public class Factory<T> where T : new()
{
    public T Create()
    {
        return new T();  // Can create instances
    }
    
    public List<T> CreateMany(int count)
    {
        List<T> items = new();
        for (int i = 0; i < count; i++)
        {
            items.Add(new T());
        }
        return items;
    }
}

// 4. BASE CLASS CONSTRAINT
public class AnimalRepository<T> where T : Animal
{
    public void MakeAllSounds(List<T> animals)
    {
        foreach (T animal in animals)
        {
            animal.MakeSound();  // Can access Animal members
        }
    }
}

// 5. INTERFACE CONSTRAINT
public class Sorter<T> where T : IComparable<T>
{
    public List<T> Sort(List<T> items)
    {
        return items.OrderBy(x => x).ToList();  // Can use IComparable
    }
}

// 6. MULTIPLE CONSTRAINTS
public class AdvancedRepository<T> where T : class, IEntity, new()
{
    // T must be:
    // - Reference type (class)
    // - Implement IEntity
    // - Have parameterless constructor (new())
    
    public T Create(int id)
    {
        T item = new T();
        item.Id = id;
        return item;
    }
}
```

### Constraint Examples

```csharp
public interface IEntity
{
    int Id { get; set; }
    string Name { get; set; }
}

public class Product : IEntity
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    
    public Product() { }  // Parameterless constructor
}

// Usage
Factory<Product> factory = new();
Product product = factory.Create();

AdvancedRepository<Product> repo = new();
Product newProduct = repo.Create(1);
```

---

## Part 4: Generic Collections (10 minutes)

### Built-in Generic Collections

```csharp
// LIST<T> - Dynamic array
List<int> numbers = new() { 1, 2, 3, 4, 5 };
numbers.Add(6);
numbers.Remove(3);
int first = numbers[0];

// DICTIONARY<TKey, TValue> - Key-value pairs
Dictionary<string, int> ages = new()
{
    ["Alice"] = 30,
    ["Bob"] = 25,
    ["Charlie"] = 35
};

ages.Add("David", 28);
int aliceAge = ages["Alice"];
bool hasKey = ages.ContainsKey("Bob");
ages.Remove("Charlie");

// HASHSET<T> - Unique values
HashSet<string> uniqueNames = new() { "Alice", "Bob", "Charlie" };
uniqueNames.Add("Alice");  // Won't add duplicate
bool added = uniqueNames.Add("David");  // true
bool contains = uniqueNames.Contains("Bob");  // true

// QUEUE<T> - FIFO (First-In-First-Out)
Queue<string> queue = new();
queue.Enqueue("First");
queue.Enqueue("Second");
queue.Enqueue("Third");
string first = queue.Dequeue();  // "First"
string peek = queue.Peek();      // "Second" (doesn't remove)

// STACK<T> - LIFO (Last-In-First-Out)
Stack<int> stack = new();
stack.Push(1);
stack.Push(2);
stack.Push(3);
int top = stack.Pop();   // 3
int peek2 = stack.Peek(); // 2

// LINKEDLIST<T> - Doubly-linked list
LinkedList<string> linkedList = new();
linkedList.AddFirst("First");
linkedList.AddLast("Last");
linkedList.AddAfter(linkedList.First!, "Second");

// SORTEDSET<T> - Sorted unique values
SortedSet<int> sortedSet = new() { 5, 2, 8, 1, 9 };
// Automatically sorted: { 1, 2, 5, 8, 9 }
```

---

## Part 5: Generic Interfaces (5 minutes)

### Implementing Generic Interfaces

```csharp
// Generic interface
public interface IRepository<T>
{
    void Add(T item);
    void Remove(T item);
    T? GetById(int id);
    IEnumerable<T> GetAll();
}

// Implementation
public class InMemoryRepository<T> : IRepository<T> where T : IEntity
{
    private List<T> items = new();
    
    public void Add(T item)
    {
        items.Add(item);
    }
    
    public void Remove(T item)
    {
        items.Remove(item);
    }
    
    public T? GetById(int id)
    {
        return items.FirstOrDefault(x => x.Id == id);
    }
    
    public IEnumerable<T> GetAll()
    {
        return items;
    }
}

// Usage
IRepository<Product> productRepo = new InMemoryRepository<Product>();
productRepo.Add(new Product { Id = 1, Name = "Laptop" });
Product? product = productRepo.GetById(1);
```

### IComparable<T> and IEquatable<T>

```csharp
public class Person : IComparable<Person>, IEquatable<Person>
{
    public string Name { get; set; } = string.Empty;
    public int Age { get; set; }
    
    // IComparable<T> - for sorting
    public int CompareTo(Person? other)
    {
        if (other == null) return 1;
        return Age.CompareTo(other.Age);
    }
    
    // IEquatable<T> - for equality comparison
    public bool Equals(Person? other)
    {
        if (other == null) return false;
        return Name == other.Name && Age == other.Age;
    }
    
    public override bool Equals(object? obj)
    {
        return Equals(obj as Person);
    }
    
    public override int GetHashCode()
    {
        return HashCode.Combine(Name, Age);
    }
}

// Usage
List<Person> people = new()
{
    new Person { Name = "Alice", Age = 30 },
    new Person { Name = "Bob", Age = 25 },
    new Person { Name = "Charlie", Age = 35 }
};

people.Sort();  // Uses IComparable<Person>
// Now sorted by age: Bob(25), Alice(30), Charlie(35)

Person alice1 = new Person { Name = "Alice", Age = 30 };
Person alice2 = new Person { Name = "Alice", Age = 30 };
bool equal = alice1.Equals(alice2);  // true (uses IEquatable<Person>)
```

---

## Key Takeaways

1. **Generics**: Write once, use with many types
2. **Type safety**: Compile-time checking, no casting
3. **Constraints**: `where T : class`, `where T : new()`
4. **Collections**: `List<T>`, `Dictionary<TKey, TValue>`, `HashSet<T>`
5. **Methods**: Can be generic even in non-generic classes
6. **Interfaces**: `IComparable<T>`, `IEquatable<T>`, custom interfaces

---

## Comparison with Python/Java

```csharp
// C# GENERICS
public class Box<T>
{
    public T Value { get; set; }
}

// Python (duck typing - no generics needed)
class Box:
    def __init__(self, value):
        self.value = value

// Java (similar to C#)
public class Box<T> {
    private T value;
    public T getValue() { return value; }
    public void setValue(T value) { this.value = value; }
}
```

---

## Best Practices

**✅ DO:**
- Use generics for type-safe collections and algorithms
- Apply constraints when you need specific capabilities
- Use built-in generic collections (`List<T>`, `Dictionary<TKey, TValue>`)
- Name type parameters descriptively (T, TKey, TValue, TResult)

**❌ DON'T:**
- Overuse generics for simple, single-type scenarios
- Create too many type parameters (confusing)
- Forget default(T) returns null for reference types
- Use object when generics would be better

---

## Next Session Preview
Tomorrow: Advanced generics, covariance, contravariance, and generic delegates
