# Day 6: Inheritance & Polymorphism

## Training Session (1 hour)

### Session Objectives
- Understand inheritance and class hierarchies
- Master polymorphism with virtual and override
- Learn base keyword usage
- Understand method hiding vs overriding
- Apply inheritance in real scenarios

---

## Part 1: Inheritance Basics (15 minutes)

### Basic Inheritance

```csharp
// BASE CLASS (parent/superclass)
public class Animal
{
    public string Name { get; set; }
    public int Age { get; set; }
    
    public void Eat()
    {
        Console.WriteLine($"{Name} is eating");
    }
    
    public void Sleep()
    {
        Console.WriteLine($"{Name} is sleeping");
    }
}

// DERIVED CLASS (child/subclass)
public class Dog : Animal  // Dog inherits from Animal
{
    public string Breed { get; set; }
    
    public void Bark()
    {
        Console.WriteLine($"{Name} says: Woof!");
    }
}

// Usage
Dog dog = new Dog
{
    Name = "Buddy",
    Age = 3,
    Breed = "Golden Retriever"
};

dog.Eat();   // Inherited from Animal
dog.Sleep(); // Inherited from Animal
dog.Bark();  // Defined in Dog
```

### Constructor Chaining

```csharp
public class Animal
{
    public string Name { get; set; }
    public int Age { get; set; }
    
    public Animal(string name, int age)
    {
        Name = name;
        Age = age;
        Console.WriteLine("Animal constructor called");
    }
}

public class Dog : Animal
{
    public string Breed { get; set; }
    
    // Must call base constructor
    public Dog(string name, int age, string breed) 
        : base(name, age)  // Calls Animal constructor first
    {
        Breed = breed;
        Console.WriteLine("Dog constructor called");
    }
}

// Order: Animal constructor → Dog constructor
Dog dog = new Dog("Buddy", 3, "Golden Retriever");
```

---

## Part 2: Polymorphism (20 minutes)

### Virtual Methods and Override

```csharp
public class Animal
{
    public string Name { get; set; }
    
    // VIRTUAL - can be overridden by derived classes
    public virtual void MakeSound()
    {
        Console.WriteLine("Some generic animal sound");
    }
    
    public virtual void Move()
    {
        Console.WriteLine($"{Name} is moving");
    }
}

public class Dog : Animal
{
    // OVERRIDE - provides new implementation
    public override void MakeSound()
    {
        Console.WriteLine($"{Name} says: Woof!");
    }
    
    public override void Move()
    {
        Console.WriteLine($"{Name} is running");
    }
}

public class Cat : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine($"{Name} says: Meow!");
    }
}

// Polymorphism in action
Animal animal1 = new Dog { Name = "Buddy" };
Animal animal2 = new Cat { Name = "Whiskers" };

animal1.MakeSound();  // Woof! (calls Dog's implementation)
animal2.MakeSound();  // Meow! (calls Cat's implementation)

// Can store different types in same collection
List<Animal> animals = new()
{
    new Dog { Name = "Buddy" },
    new Cat { Name = "Whiskers" },
    new Animal { Name = "Generic" }
};

foreach (Animal animal in animals)
{
    animal.MakeSound();  // Polymorphic call
}
```

### Calling Base Implementation

```csharp
public class Animal
{
    public virtual void Eat()
    {
        Console.WriteLine("Eating...");
    }
}

public class Dog : Animal
{
    public override void Eat()
    {
        base.Eat();  // Call base implementation
        Console.WriteLine("Dog is munching on dog food");
    }
}

Dog dog = new Dog();
dog.Eat();
// Output:
// Eating...
// Dog is munching on dog food
```

---

## Part 3: Override vs New (Method Hiding) (10 minutes)

### Override vs New

```csharp
public class BaseClass
{
    public virtual void Method1()
    {
        Console.WriteLine("BaseClass Method1");
    }
    
    public void Method2()  // Not virtual
    {
        Console.WriteLine("BaseClass Method2");
    }
}

public class DerivedClass : BaseClass
{
    // OVERRIDE - true polymorphism
    public override void Method1()
    {
        Console.WriteLine("DerivedClass Method1");
    }
    
    // NEW (hiding) - hides base method
    public new void Method2()
    {
        Console.WriteLine("DerivedClass Method2");
    }
}

// Test
DerivedClass derived = new DerivedClass();
derived.Method1();  // "DerivedClass Method1"
derived.Method2();  // "DerivedClass Method2"

// Key difference with polymorphism
BaseClass baseRef = new DerivedClass();
baseRef.Method1();  // "DerivedClass Method1" (override - polymorphic)
baseRef.Method2();  // "BaseClass Method2" (new - NOT polymorphic)

// ❌ BAD: Using 'new' breaks polymorphism
// ✅ GOOD: Use 'virtual' and 'override'
```

---

## Part 4: Access Modifiers in Inheritance (10 minutes)

### Protected Modifier

```csharp
public class BankAccount
{
    private decimal balance;  // Only accessible in BankAccount
    protected decimal interestRate;  // Accessible in derived classes
    public string AccountNumber { get; set; }
    
    protected decimal Balance => balance;  // Protected property
    
    protected void UpdateBalance(decimal amount)
    {
        balance += amount;
    }
}

public class SavingsAccount : BankAccount
{
    public void AddInterest()
    {
        // Can access protected members
        decimal interest = Balance * interestRate;
        UpdateBalance(interest);
        Console.WriteLine($"Added interest: {interest:C}");
    }
    
    // Cannot access private members
    // balance = 100;  // ❌ Compile error
}
```

### Sealed Classes and Methods

```csharp
// SEALED CLASS - cannot be inherited
public sealed class Configuration
{
    public string Setting { get; set; }
}

// ❌ Cannot inherit from sealed class
// public class MyConfig : Configuration { }  // Compile error

// SEALED METHOD - cannot be overridden further
public class Animal
{
    public virtual void Move() { }
}

public class Dog : Animal
{
    public sealed override void Move()  // Cannot be overridden in further derived classes
    {
        Console.WriteLine("Dog is running");
    }
}

public class GermanShepherd : Dog
{
    // ❌ Cannot override sealed method
    // public override void Move() { }  // Compile error
}
```

---

## Part 5: Abstract Classes (5 minutes)

### Abstract Classes (Preview - detailed tomorrow)

```csharp
// ABSTRACT CLASS - cannot be instantiated
public abstract class Shape
{
    public string Name { get; set; }
    
    // Abstract method - must be implemented by derived classes
    public abstract double CalculateArea();
    
    // Regular method
    public void Display()
    {
        Console.WriteLine($"{Name} - Area: {CalculateArea()}");
    }
}

public class Circle : Shape
{
    public double Radius { get; set; }
    
    // Must implement abstract method
    public override double CalculateArea()
    {
        return Math.PI * Radius * Radius;
    }
}

// Usage
// Shape shape = new Shape();  // ❌ Cannot instantiate abstract class
Shape circle = new Circle { Name = "Circle", Radius = 5 };
circle.Display();
```

---

## Key Takeaways

1. **Inheritance**: `class Derived : Base` - reuse code
2. **virtual**: Method can be overridden
3. **override**: Provides new implementation (polymorphism)
4. **base**: Access base class members
5. **protected**: Accessible in derived classes
6. **sealed**: Prevent further inheritance/overriding
7. **abstract**: Must be overridden (more tomorrow)

---

## Inheritance Guidelines

**✅ DO:**
- Use inheritance for "is-a" relationships (Dog IS-A Animal)
- Keep hierarchies shallow (2-3 levels max)
- Use virtual/override for polymorphism
- Use protected for members needed by derived classes

**❌ DON'T:**
- Use inheritance just for code reuse (use composition)
- Create deep hierarchies (hard to maintain)
- Use 'new' keyword to hide methods (use override)
- Make everything virtual (performance cost)

---

## Common Patterns

```csharp
// Template Method Pattern
public abstract class DataProcessor
{
    // Template method
    public void Process()
    {
        LoadData();
        ValidateData();
        TransformData();
        SaveData();
    }
    
    protected abstract void LoadData();
    protected abstract void TransformData();
    
    protected virtual void ValidateData()
    {
        // Default implementation
    }
    
    protected virtual void SaveData()
    {
        // Default implementation
    }
}

// Strategy Pattern with inheritance
public abstract class SortStrategy
{
    public abstract void Sort<T>(List<T> list) where T : IComparable<T>;
}

public class QuickSort : SortStrategy
{
    public override void Sort<T>(List<T> list)
    {
        // QuickSort implementation
    }
}
```

---

## Next Session Preview
Tomorrow: Abstract classes, interfaces, and when to use each
