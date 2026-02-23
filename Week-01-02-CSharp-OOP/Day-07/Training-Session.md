# Day 7: Interfaces & Abstract Classes

## Training Session (1 hour)

### Session Objectives
- Understand abstract classes and when to use them
- Master interfaces and multiple interface implementation
- Learn interface vs abstract class decision-making
- Understand explicit interface implementation
- Apply design patterns with interfaces

---

## Part 1: Abstract Classes (15 minutes)

### Abstract Class Basics

```csharp
// ABSTRACT CLASS - cannot be instantiated
public abstract class Animal
{
    // Regular property
    public string Name { get; set; }
    public int Age { get; set; }
    
    // Abstract property - must be implemented
    public abstract string Species { get; }
    
    // Regular method with implementation
    public void Eat()
    {
        Console.WriteLine($"{Name} is eating");
    }
    
    // Abstract method - no implementation
    public abstract void MakeSound();
    
    // Virtual method - can be overridden
    public virtual void Sleep()
    {
        Console.WriteLine($"{Name} is sleeping");
    }
}

// Concrete implementation
public class Dog : Animal
{
    // Must implement abstract property
    public override string Species => "Canis familiaris";
    
    // Must implement abstract method
    public override void MakeSound()
    {
        Console.WriteLine($"{Name} says: Woof!");
    }
    
    // Can optionally override virtual method
    public override void Sleep()
    {
        Console.WriteLine($"{Name} is sleeping in the kennel");
    }
}

// Usage
// Animal animal = new Animal();  // ❌ Cannot instantiate abstract class
Animal dog = new Dog { Name = "Buddy", Age = 3 };
dog.MakeSound();  // Woof!
Console.WriteLine(dog.Species);  // Canis familiaris
```

### Template Method Pattern

```csharp
public abstract class DataProcessor
{
    // Template method - defines algorithm structure
    public void ProcessData()
    {
        LoadData();
        ValidateData();
        TransformData();
        SaveData();
        Cleanup();
    }
    
    // Abstract methods - must implement
    protected abstract void LoadData();
    protected abstract void TransformData();
    protected abstract void SaveData();
    
    // Virtual methods - optional to override
    protected virtual void ValidateData()
    {
        Console.WriteLine("Performing basic validation");
    }
    
    protected virtual void Cleanup()
    {
        Console.WriteLine("Performing basic cleanup");
    }
}

public class CsvDataProcessor : DataProcessor
{
    protected override void LoadData()
    {
        Console.WriteLine("Loading data from CSV file");
    }
    
    protected override void TransformData()
    {
        Console.WriteLine("Transforming CSV data");
    }
    
    protected override void SaveData()
    {
        Console.WriteLine("Saving to database");
    }
    
    // Override optional method
    protected override void ValidateData()
    {
        base.ValidateData();  // Call base implementation
        Console.WriteLine("Performing CSV-specific validation");
    }
}

// Usage
DataProcessor processor = new CsvDataProcessor();
processor.ProcessData();
```

---

## Part 2: Interfaces (20 minutes)

### Interface Basics

```csharp
// INTERFACE - contract definition
public interface IPlayable
{
    // Properties (no implementation)
    string Name { get; set; }
    int Duration { get; }
    
    // Methods (no implementation)
    void Play();
    void Pause();
    void Stop();
}

// Implementation
public class Song : IPlayable
{
    public string Name { get; set; } = string.Empty;
    public int Duration { get; private set; }
    public string Artist { get; set; } = string.Empty;
    
    public Song(string name, string artist, int duration)
    {
        Name = name;
        Artist = artist;
        Duration = duration;
    }
    
    public void Play()
    {
        Console.WriteLine($"Playing: {Name} by {Artist}");
    }
    
    public void Pause()
    {
        Console.WriteLine($"Paused: {Name}");
    }
    
    public void Stop()
    {
        Console.WriteLine($"Stopped: {Name}");
    }
}

// Usage
IPlayable media = new Song("Shape of You", "Ed Sheeran", 235);
media.Play();
media.Pause();
```

### Multiple Interface Implementation

```csharp
public interface IDrawable
{
    void Draw();
}

public interface IResizable
{
    void Resize(double factor);
}

public interface IRotatable
{
    void Rotate(double degrees);
}

// Class implementing multiple interfaces
public class Rectangle : IDrawable, IResizable, IRotatable
{
    public double Width { get; set; }
    public double Height { get; set; }
    public double X { get; set; }
    public double Y { get; set; }
    
    public void Draw()
    {
        Console.WriteLine($"Drawing rectangle at ({X}, {Y}) - {Width}x{Height}");
    }
    
    public void Resize(double factor)
    {
        Width *= factor;
        Height *= factor;
        Console.WriteLine($"Resized to {Width}x{Height}");
    }
    
    public void Rotate(double degrees)
    {
        Console.WriteLine($"Rotated {degrees} degrees");
    }
}

// Polymorphism with interfaces
List<IDrawable> drawables = new()
{
    new Rectangle { Width = 100, Height = 50, X = 10, Y = 20 },
    new Circle { Radius = 25, X = 50, Y = 50 }
};

foreach (IDrawable item in drawables)
{
    item.Draw();
}
```

### Default Interface Methods (C# 8.0+)

```csharp
public interface ILogger
{
    void Log(string message);
    
    // Default implementation
    void LogError(string message)
    {
        Log($"ERROR: {message}");
    }
    
    void LogWarning(string message)
    {
        Log($"WARNING: {message}");
    }
}

public class ConsoleLogger : ILogger
{
    public void Log(string message)
    {
        Console.WriteLine(message);
    }
    
    // Can use default implementations or override
}

ConsoleLogger logger = new();
logger.Log("Info message");
logger.LogError("Something went wrong");  // Uses default implementation
```

---

## Part 3: Interface vs Abstract Class (10 minutes)

### When to Use What

```csharp
// USE ABSTRACT CLASS when:
// - You need to share implementation
// - You need protected members
// - You have a clear "is-a" relationship

public abstract class Vehicle
{
    protected int wheels;
    protected string fuelType;
    
    // Shared implementation
    public void StartEngine()
    {
        Console.WriteLine("Engine started");
    }
    
    // Force implementation
    public abstract void Move();
}

// USE INTERFACE when:
// - You want to define capabilities
// - You need multiple inheritance
// - You want to ensure specific behavior

public interface IFlyable
{
    double MaxAltitude { get; }
    void TakeOff();
    void Land();
}

public interface ISwimmable
{
    double MaxDepth { get; }
    void Dive();
    void Surface();
}

// Can implement multiple interfaces but inherit from one class
public class Duck : Animal, IFlyable, ISwimmable
{
    public double MaxAltitude => 1000;
    public double MaxDepth => 10;
    
    public override void MakeSound()
    {
        Console.WriteLine("Quack!");
    }
    
    public void TakeOff()
    {
        Console.WriteLine("Duck taking off");
    }
    
    public void Land()
    {
        Console.WriteLine("Duck landing");
    }
    
    public void Dive()
    {
        Console.WriteLine("Duck diving");
    }
    
    public void Surface()
    {
        Console.WriteLine("Duck surfacing");
    }
}
```

### Comparison Table

```
┌──────────────────────┬────────────────────┬──────────────────────┐
│ Feature              │ Abstract Class     │ Interface            │
├──────────────────────┼────────────────────┼──────────────────────┤
│ Multiple inheritance │ No (single)        │ Yes (multiple)       │
│ Fields               │ Yes                │ No                   │
│ Constructors         │ Yes                │ No                   │
│ Access modifiers     │ All                │ Public only          │
│ Implementation       │ Can have           │ No (except default)  │
│ When to use          │ "Is-a" relation    │ "Can-do" capability  │
└──────────────────────┴────────────────────┴──────────────────────┘
```

---

## Part 4: Advanced Interface Concepts (15 minutes)

### Explicit Interface Implementation

```csharp
public interface IAnimal
{
    void MakeSound();
}

public interface IRobot
{
    void MakeSound();  // Same method name
}

public class RoboDog : IAnimal, IRobot
{
    // Explicit implementation for IAnimal
    void IAnimal.MakeSound()
    {
        Console.WriteLine("Woof! (organic)");
    }
    
    // Explicit implementation for IRobot
    void IRobot.MakeSound()
    {
        Console.WriteLine("Beep boop (robotic)");
    }
    
    // Public method
    public void Bark()
    {
        Console.WriteLine("Regular bark");
    }
}

// Usage
RoboDog roboDog = new();
roboDog.Bark();  // Regular bark

IAnimal animal = roboDog;
animal.MakeSound();  // Woof! (organic)

IRobot robot = roboDog;
robot.MakeSound();  // Beep boop (robotic)
```

### Interface Segregation

```csharp
// ❌ BAD: Fat interface
public interface IWorker
{
    void Work();
    void Eat();
    void Sleep();
    void GetPaid();
}

// ✅ GOOD: Segregated interfaces
public interface IWorkable
{
    void Work();
}

public interface IFeedable
{
    void Eat();
}

public interface ISleepable
{
    void Sleep();
}

public interface IPayable
{
    void GetPaid();
}

// Human implements all
public class Human : IWorkable, IFeedable, ISleepable, IPayable
{
    public void Work() { }
    public void Eat() { }
    public void Sleep() { }
    public void GetPaid() { }
}

// Robot only implements what makes sense
public class Robot : IWorkable
{
    public void Work() { }
    // Doesn't need Eat, Sleep, GetPaid
}
```

### Dependency Inversion with Interfaces

```csharp
// High-level module depends on abstraction
public interface IDataRepository
{
    void Save(string data);
    string Load(int id);
}

// Low-level modules implement abstraction
public class SqlRepository : IDataRepository
{
    public void Save(string data)
    {
        Console.WriteLine($"Saving to SQL: {data}");
    }
    
    public string Load(int id)
    {
        return $"Data from SQL: {id}";
    }
}

public class FileRepository : IDataRepository
{
    public void Save(string data)
    {
        Console.WriteLine($"Saving to file: {data}");
    }
    
    public string Load(int id)
    {
        return $"Data from file: {id}";
    }
}

// Business logic depends on interface, not concrete implementation
public class DataService
{
    private readonly IDataRepository repository;
    
    // Dependency injection
    public DataService(IDataRepository repository)
    {
        this.repository = repository;
    }
    
    public void ProcessData(string data)
    {
        repository.Save(data);
    }
}

// Can swap implementations easily
DataService service1 = new DataService(new SqlRepository());
DataService service2 = new DataService(new FileRepository());
```

---

## Part 5: Common Patterns (5 minutes)

### Repository Pattern

```csharp
public interface IRepository<T> where T : class
{
    T GetById(int id);
    IEnumerable<T> GetAll();
    void Add(T entity);
    void Update(T entity);
    void Delete(int id);
}

public class ProductRepository : IRepository<Product>
{
    private List<Product> products = new();
    
    public Product GetById(int id) => products.FirstOrDefault(p => p.Id == id);
    public IEnumerable<Product> GetAll() => products;
    public void Add(Product entity) => products.Add(entity);
    public void Update(Product entity) { /* implementation */ }
    public void Delete(int id) => products.RemoveAll(p => p.Id == id);
}
```

### Strategy Pattern

```csharp
public interface IPaymentStrategy
{
    void Pay(decimal amount);
}

public class CreditCardPayment : IPaymentStrategy
{
    public void Pay(decimal amount)
    {
        Console.WriteLine($"Paid {amount:C} with credit card");
    }
}

public class PayPalPayment : IPaymentStrategy
{
    public void Pay(decimal amount)
    {
        Console.WriteLine($"Paid {amount:C} with PayPal");
    }
}

public class ShoppingCart
{
    private IPaymentStrategy paymentStrategy;
    
    public void SetPaymentStrategy(IPaymentStrategy strategy)
    {
        paymentStrategy = strategy;
    }
    
    public void Checkout(decimal amount)
    {
        paymentStrategy.Pay(amount);
    }
}

// Usage
ShoppingCart cart = new();
cart.SetPaymentStrategy(new CreditCardPayment());
cart.Checkout(99.99m);

cart.SetPaymentStrategy(new PayPalPayment());
cart.Checkout(49.99m);
```

---

## Key Takeaways

1. **Abstract class**: Partial implementation, single inheritance
2. **Interface**: Contract only, multiple implementation
3. **Use abstract class**: When you share implementation
4. **Use interface**: When you define capabilities
5. **Explicit implementation**: Resolve naming conflicts
6. **Interface segregation**: Small, focused interfaces
7. **Dependency inversion**: Depend on abstractions

---

## Comparison with Python/Java

```csharp
// C# INTERFACE
public interface IComparable
{
    int CompareTo(object obj);
}

// Python equivalent (ABC)
from abc import ABC, abstractmethod

class Comparable(ABC):
    @abstractmethod
    def compare_to(self, other):
        pass

// Java equivalent
interface Comparable {
    int compareTo(Object obj);
}
```

---

## Best Practices

**✅ DO:**
- Program to interfaces, not implementations
- Keep interfaces small and focused
- Use interfaces for dependency injection
- Name interfaces with "I" prefix

**❌ DON'T:**
- Create "fat" interfaces with too many methods
- Use abstract classes when interface is sufficient
- Depend on concrete classes in high-level modules

---

## Next Session Preview
Tomorrow: Generics and generic constraints with interfaces
