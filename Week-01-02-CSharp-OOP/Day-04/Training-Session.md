# Day 4: Classes, Objects & Encapsulation

## Training Session (1 hour)

### Session Objectives
- Master class design and object creation
- Understand constructors (default, parameterized, copy)
- Learn properties vs fields
- Apply encapsulation principles
- Use access modifiers effectively

---

## Part 1: Classes and Objects (15 minutes)

### Class Basics

```csharp
// Class definition
public class Person
{
    // Fields (private by convention)
    private string name;
    private int age;
    
    // Constructor
    public Person(string name, int age)
    {
        this.name = name;
        this.age = age;
    }
    
    // Method
    public void Introduce()
    {
        Console.WriteLine($"Hi, I'm {name}, {age} years old.");
    }
}

// Creating objects
Person person1 = new Person("Alice", 30);
Person person2 = new Person("Bob", 25);

person1.Introduce();  // Hi, I'm Alice, 30 years old.
```

### Constructors

```csharp
public class BankAccount
{
    private string accountNumber;
    private decimal balance;
    private string ownerName;
    
    // Default constructor
    public BankAccount()
    {
        accountNumber = GenerateAccountNumber();
        balance = 0;
        ownerName = "Unknown";
    }
    
    // Parameterized constructor
    public BankAccount(string owner)
    {
        accountNumber = GenerateAccountNumber();
        balance = 0;
        ownerName = owner;
    }
    
    // Full constructor
    public BankAccount(string owner, decimal initialBalance)
    {
        accountNumber = GenerateAccountNumber();
        balance = initialBalance;
        ownerName = owner;
    }
    
    // Constructor chaining (calling another constructor)
    public BankAccount(string owner, decimal initialBalance, string accountNum)
        : this(owner, initialBalance)  // Calls the constructor above
    {
        accountNumber = accountNum;
    }
    
    private string GenerateAccountNumber()
    {
        return $"ACC{Random.Shared.Next(100000, 999999)}";
    }
}

// Usage
BankAccount acc1 = new BankAccount();
BankAccount acc2 = new BankAccount("Alice");
BankAccount acc3 = new BankAccount("Bob", 1000);
```

### Object Initializer Syntax (C# 3.0+)

```csharp
// Traditional way
Person person = new Person("Alice", 30);

// Object initializer (if properties are public or have setters)
public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}

Person person = new Person
{
    Name = "Alice",
    Age = 30
};

// Target-typed new (C# 9+)
Person person = new()  // Type inferred
{
    Name = "Alice",
    Age = 30
};
```

---

## Part 2: Properties (20 minutes)

### Auto-Implemented Properties

**Properties are the C# way of getters/setters**

```csharp
// OLD WAY (Java-style)
public class Person
{
    private string name;
    
    public string GetName()
    {
        return name;
    }
    
    public void SetName(string value)
    {
        name = value;
    }
}

// C# WAY (auto-properties)
public class Person
{
    public string Name { get; set; }  // Compiler creates backing field
    public int Age { get; set; }
}

// Usage looks like fields but actually calls property
Person p = new Person();
p.Name = "Alice";  // Calls setter
string name = p.Name;  // Calls getter
```

### Property Variations

```csharp
public class Person
{
    // Read-write property
    public string Name { get; set; }
    
    // Read-only property (can only set in constructor or initializer)
    public string Id { get; init; }  // C# 9+ 'init' accessor
    
    // Read-only (computed property)
    public int Age { get; set; }
    public int BirthYear => DateTime.Now.Year - Age;  // Expression-bodied
    
    // Property with backing field (when you need validation)
    private decimal _balance;
    public decimal Balance
    {
        get { return _balance; }
        set
        {
            if (value < 0)
                throw new ArgumentException("Balance cannot be negative");
            _balance = value;
        }
    }
    
    // Expression-bodied property accessors (C# 7+)
    private string _name;
    public string Name
    {
        get => _name;
        set => _name = value?.Trim() ?? throw new ArgumentNullException();
    }
    
    // Private setter (read-only from outside)
    public int LoginCount { get; private set; }
    
    public void Login()
    {
        LoginCount++;  // Can modify inside class
    }
}

// Usage
Person p = new Person { Id = "P001", Name = "Alice" };
p.Id = "P002";  // ❌ Compile error (init-only)
```

### Properties vs Fields

```csharp
public class Product
{
    // FIELD - direct storage (typically private)
    private decimal _cost;
    
    // PROPERTY - controlled access
    public decimal Price
    {
        get => _cost * 1.2m;  // Add 20% markup
        set
        {
            if (value <= 0)
                throw new ArgumentException("Price must be positive");
            _cost = value / 1.2m;
        }
    }
    
    // Auto-property (compiler creates hidden field)
    public string Name { get; set; }
}

// Why properties?
// 1. Validation
// 2. Computed values
// 3. Change notification (INotifyPropertyChanged)
// 4. Lazy loading
// 5. Can change implementation without breaking code
```

---

## Part 3: Encapsulation & Access Modifiers (15 minutes)

### Access Modifiers

```csharp
public class BankAccount
{
    // PUBLIC - accessible from anywhere
    public string AccountNumber { get; set; }
    
    // PRIVATE - only accessible within this class
    private decimal balance;
    
    // PROTECTED - accessible in this class and derived classes
    protected string internalId;
    
    // INTERNAL - accessible within same assembly (project)
    internal void ProcessTransaction() { }
    
    // PROTECTED INTERNAL - accessible in same assembly OR derived classes
    protected internal void AuditLog() { }
    
    // PRIVATE PROTECTED (C# 7.2+) - accessible in derived classes in same assembly
    private protected void InternalAudit() { }
}

// Default access modifiers
class MyClass { }  // internal (default for classes)
public class MyPublicClass
{
    int field;  // private (default for members)
}
```

### Encapsulation Principles

```csharp
// ❌ BAD - Direct field access, no validation
public class BankAccount
{
    public decimal balance;  // Anyone can modify!
}

var account = new BankAccount();
account.balance = -1000;  // No validation!

// ✅ GOOD - Encapsulation with properties and methods
public class BankAccount
{
    private decimal balance;  // Private field
    
    public decimal Balance => balance;  // Read-only property
    
    public void Deposit(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentException("Deposit must be positive");
        balance += amount;
    }
    
    public bool Withdraw(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentException("Withdrawal must be positive");
        
        if (amount > balance)
            return false;  // Insufficient funds
        
        balance -= amount;
        return true;
    }
}

// Usage
var account = new BankAccount();
account.Deposit(1000);
account.Withdraw(500);
Console.WriteLine(account.Balance);  // 500
```

### Data Hiding & Information Hiding

```csharp
public class EmailService
{
    // IMPLEMENTATION DETAIL (private)
    private string smtpServer = "smtp.gmail.com";
    private int port = 587;
    
    // PUBLIC INTERFACE
    public void SendEmail(string to, string subject, string body)
    {
        // Users don't need to know about SMTP details
        ConnectToServer();
        AuthenticateUser();
        SendMessage(to, subject, body);
        DisconnectFromServer();
    }
    
    // PRIVATE IMPLEMENTATION
    private void ConnectToServer() { /* ... */ }
    private void AuthenticateUser() { /* ... */ }
    private void SendMessage(string to, string subject, string body) { /* ... */ }
    private void DisconnectFromServer() { /* ... */ }
}

// Clean interface for users
EmailService email = new EmailService();
email.SendEmail("user@example.com", "Hello", "Message body");
// User doesn't see or need to know about SMTP, ports, etc.
```

---

## Part 4: Static Members (10 minutes)

### Static Fields and Methods

```csharp
public class Counter
{
    // Instance field (each object has its own)
    private int instanceCount;
    
    // Static field (shared by all instances)
    private static int totalInstances = 0;
    
    public Counter()
    {
        totalInstances++;  // Shared counter
        instanceCount = totalInstances;  // Individual number
    }
    
    // Instance method (requires object)
    public void ShowInstanceNumber()
    {
        Console.WriteLine($"I am instance #{instanceCount}");
    }
    
    // Static method (called on class, not object)
    public static int GetTotalInstances()
    {
        return totalInstances;
        // Cannot access instanceCount here!
    }
}

// Usage
Console.WriteLine(Counter.GetTotalInstances());  // 0

Counter c1 = new Counter();
Counter c2 = new Counter();
Counter c3 = new Counter();

c1.ShowInstanceNumber();  // I am instance #1
c2.ShowInstanceNumber();  // I am instance #2

Console.WriteLine(Counter.GetTotalInstances());  // 3
```

### Static Classes

```csharp
// Static class - cannot be instantiated, only static members
public static class MathHelper
{
    public static double Pi = 3.14159;
    
    public static double CircleArea(double radius)
    {
        return Pi * radius * radius;
    }
    
    public static double CircleCircumference(double radius)
    {
        return 2 * Pi * radius;
    }
}

// Usage (no object creation)
double area = MathHelper.CircleArea(5);
double circ = MathHelper.CircleCircumference(5);

// ❌ Cannot do this:
// MathHelper helper = new MathHelper();  // Compile error
```

### Constants and Readonly

```csharp
public class Configuration
{
    // CONST - compile-time constant, implicitly static
    public const double TaxRate = 0.08;
    public const string AppName = "MyApp";
    
    // READONLY - runtime constant, can be set in constructor
    public readonly string InstanceId;
    public static readonly DateTime StartTime;
    
    static Configuration()  // Static constructor
    {
        StartTime = DateTime.Now;
    }
    
    public Configuration()
    {
        InstanceId = Guid.NewGuid().ToString();
    }
}

// Usage
Console.WriteLine(Configuration.TaxRate);  // 0.08
var config = new Configuration();
Console.WriteLine(config.InstanceId);  // "abc-123-..."

// ❌ Cannot modify
// Configuration.TaxRate = 0.10;  // Compile error
// config.InstanceId = "new";  // Compile error
```

---

## Key Takeaways

1. **Properties** are preferred over public fields (encapsulation)
2. **Auto-properties** for simple get/set, full properties for validation
3. **init** accessors for immutable objects (C# 9+)
4. **Private fields** with **public methods** for controlled access
5. **Static** members are shared across all instances
6. **const** for compile-time constants, **readonly** for runtime constants

---

## Common Patterns

```csharp
// Immutable object pattern (C# 9+)
public class Person
{
    public string Name { get; init; }
    public int Age { get; init; }
}

var person = new Person { Name = "Alice", Age = 30 };
// person.Age = 31;  // ❌ Compile error

// Fluent interface pattern
public class StringBuilder
{
    public StringBuilder Append(string text)
    {
        // ... append logic
        return this;  // Return self for chaining
    }
}

var sb = new StringBuilder()
    .Append("Hello")
    .Append(" ")
    .Append("World");

// Lazy initialization
public class DataService
{
    private List<string>? _data;
    
    public List<string> Data
    {
        get
        {
            if (_data == null)
                _data = LoadDataFromDatabase();
            return _data;
        }
    }
}
```

---

## Questions to Ask
1. "When would you use a property vs a public field?"
2. "What's the difference between const and readonly?"
3. "Why use private fields with public properties instead of just public fields?"

---

## Next Session Preview
Tomorrow: Properties deep dive, indexers, and auto-properties with init
