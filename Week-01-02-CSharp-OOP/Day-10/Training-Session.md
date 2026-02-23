# Day 10: SOLID Principles

## Training Session (1 hour)

### Session Objectives
- Master all five SOLID principles
- Understand practical applications
- Recognize code smells and violations
- Refactor code to follow SOLID
- Apply principles in real scenarios

---

## Part 1: Single Responsibility Principle (SRP) (12 minutes)

### The Principle
**A class should have only one reason to change.**

Each class should have one job, one responsibility.

### ❌ Bad Example - Multiple Responsibilities

```csharp
// BAD: This class has multiple responsibilities
public class User
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    
    // Responsibility 1: Data validation
    public bool Validate()
    {
        return !string.IsNullOrEmpty(Name) && Email.Contains('@');
    }
    
    // Responsibility 2: Database operations
    public void Save()
    {
        // Database save logic
        Console.WriteLine($"Saving user to database: {Name}");
    }
    
    // Responsibility 3: Email operations
    public void SendWelcomeEmail()
    {
        Console.WriteLine($"Sending welcome email to {Email}");
    }
    
    // Responsibility 4: Reporting
    public string GenerateReport()
    {
        return $"User Report: {Name} ({Email})";
    }
}
```

### ✅ Good Example - Single Responsibility

```csharp
// GOOD: Each class has one responsibility

// Responsibility 1: Data model
public class User
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}

// Responsibility 2: Validation
public class UserValidator
{
    public bool Validate(User user)
    {
        return !string.IsNullOrEmpty(user.Name) && user.Email.Contains('@');
    }
}

// Responsibility 3: Database operations
public class UserRepository
{
    public void Save(User user)
    {
        Console.WriteLine($"Saving user to database: {user.Name}");
    }
    
    public User? GetById(int id)
    {
        // Retrieve from database
        return null;
    }
}

// Responsibility 4: Email operations
public class EmailService
{
    public void SendWelcomeEmail(User user)
    {
        Console.WriteLine($"Sending welcome email to {user.Email}");
    }
}

// Responsibility 5: Reporting
public class UserReportGenerator
{
    public string GenerateReport(User user)
    {
        return $"User Report: {user.Name} ({user.Email})";
    }
}
```

---

## Part 2: Open/Closed Principle (OCP) (12 minutes)

### The Principle
**Classes should be open for extension but closed for modification.**

You should be able to add new functionality without changing existing code.

### ❌ Bad Example - Modifying Existing Code

```csharp
// BAD: Need to modify class to add new payment methods
public class PaymentProcessor
{
    public void ProcessPayment(string paymentType, decimal amount)
    {
        if (paymentType == "CreditCard")
        {
            Console.WriteLine($"Processing credit card payment: {amount:C}");
        }
        else if (paymentType == "PayPal")
        {
            Console.WriteLine($"Processing PayPal payment: {amount:C}");
        }
        else if (paymentType == "Bitcoin")  // Need to modify for new type
        {
            Console.WriteLine($"Processing Bitcoin payment: {amount:C}");
        }
    }
}
```

### ✅ Good Example - Open for Extension

```csharp
// GOOD: Can add new payment methods without modifying existing code

public interface IPaymentMethod
{
    void ProcessPayment(decimal amount);
}

public class CreditCardPayment : IPaymentMethod
{
    public void ProcessPayment(decimal amount)
    {
        Console.WriteLine($"Processing credit card payment: {amount:C}");
    }
}

public class PayPalPayment : IPaymentMethod
{
    public void ProcessPayment(decimal amount)
    {
        Console.WriteLine($"Processing PayPal payment: {amount:C}");
    }
}

// New payment method - no modification to existing code
public class BitcoinPayment : IPaymentMethod
{
    public void ProcessPayment(decimal amount)
    {
        Console.WriteLine($"Processing Bitcoin payment: {amount:C}");
    }
}

public class PaymentProcessor
{
    public void ProcessPayment(IPaymentMethod paymentMethod, decimal amount)
    {
        paymentMethod.ProcessPayment(amount);
    }
}

// Usage
PaymentProcessor processor = new();
processor.ProcessPayment(new CreditCardPayment(), 99.99m);
processor.ProcessPayment(new BitcoinPayment(), 99.99m);
```

---

## Part 3: Liskov Substitution Principle (LSP) (12 minutes)

### The Principle
**Derived classes must be substitutable for their base classes.**

Subclasses should enhance, not replace, the behavior of base classes.

### ❌ Bad Example - Violating LSP

```csharp
// BAD: Square changes behavior of Rectangle
public class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }
    
    public int CalculateArea()
    {
        return Width * Height;
    }
}

public class Square : Rectangle
{
    private int side;
    
    public override int Width
    {
        get => side;
        set
        {
            side = value;
            // Problem: Setting width also sets height
        }
    }
    
    public override int Height
    {
        get => side;
        set
        {
            side = value;
            // Problem: Setting height also sets width
        }
    }
}

// This violates LSP - behavior is unexpected
void TestRectangle(Rectangle rect)
{
    rect.Width = 5;
    rect.Height = 10;
    
    // Expected: 50, but Square will give 100!
    Console.WriteLine($"Area: {rect.CalculateArea()}");
}

Rectangle rectangle = new Rectangle();
TestRectangle(rectangle);  // Area: 50 ✓

Rectangle square = new Square();
TestRectangle(square);     // Area: 100 ✗ Unexpected!
```

### ✅ Good Example - Following LSP

```csharp
// GOOD: Use composition or separate interfaces

public interface IShape
{
    int CalculateArea();
}

public class Rectangle : IShape
{
    public int Width { get; set; }
    public int Height { get; set; }
    
    public int CalculateArea()
    {
        return Width * Height;
    }
}

public class Square : IShape
{
    public int Side { get; set; }
    
    public int CalculateArea()
    {
        return Side * Side;
    }
}

// No inheritance issues - each shape behaves correctly
void TestShape(IShape shape)
{
    Console.WriteLine($"Area: {shape.CalculateArea()}");
}
```

---

## Part 4: Interface Segregation Principle (ISP) (12 minutes)

### The Principle
**Clients should not be forced to depend on interfaces they don't use.**

Many specific interfaces are better than one general-purpose interface.

### ❌ Bad Example - Fat Interface

```csharp
// BAD: Forcing all implementations to implement unused methods
public interface IWorker
{
    void Work();
    void Eat();
    void Sleep();
    void GetSalary();
}

public class Human : IWorker
{
    public void Work() { Console.WriteLine("Working"); }
    public void Eat() { Console.WriteLine("Eating"); }
    public void Sleep() { Console.WriteLine("Sleeping"); }
    public void GetSalary() { Console.WriteLine("Getting salary"); }
}

public class Robot : IWorker
{
    public void Work() { Console.WriteLine("Working"); }
    
    // Robots don't eat or sleep!
    public void Eat() { throw new NotImplementedException(); }
    public void Sleep() { throw new NotImplementedException(); }
    public void GetSalary() { throw new NotImplementedException(); }
}
```

### ✅ Good Example - Segregated Interfaces

```csharp
// GOOD: Small, focused interfaces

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
    void GetSalary();
}

// Human implements all interfaces
public class Human : IWorkable, IFeedable, ISleepable, IPayable
{
    public void Work() { Console.WriteLine("Working"); }
    public void Eat() { Console.WriteLine("Eating"); }
    public void Sleep() { Console.WriteLine("Sleeping"); }
    public void GetSalary() { Console.WriteLine("Getting salary"); }
}

// Robot only implements what it needs
public class Robot : IWorkable
{
    public void Work() { Console.WriteLine("Working"); }
}
```

---

## Part 5: Dependency Inversion Principle (DIP) (12 minutes)

### The Principle
**High-level modules should not depend on low-level modules. Both should depend on abstractions.**

Depend on interfaces, not concrete implementations.

### ❌ Bad Example - Tight Coupling

```csharp
// BAD: High-level class depends on low-level implementations

public class SqlDatabase
{
    public void Save(string data)
    {
        Console.WriteLine($"Saving to SQL: {data}");
    }
}

public class UserService
{
    private SqlDatabase database = new();  // Tight coupling!
    
    public void RegisterUser(string username)
    {
        // Business logic
        database.Save(username);  // Depends on concrete class
    }
}

// Problem: Can't switch to different database without modifying UserService
```

### ✅ Good Example - Dependency Inversion

```csharp
// GOOD: Both depend on abstraction

public interface IDatabase
{
    void Save(string data);
    string Load(int id);
}

// Low-level modules
public class SqlDatabase : IDatabase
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

public class MongoDatabase : IDatabase
{
    public void Save(string data)
    {
        Console.WriteLine($"Saving to MongoDB: {data}");
    }
    
    public string Load(int id)
    {
        return $"Data from MongoDB: {id}";
    }
}

// High-level module depends on abstraction
public class UserService
{
    private readonly IDatabase database;
    
    // Dependency injection
    public UserService(IDatabase database)
    {
        this.database = database;
    }
    
    public void RegisterUser(string username)
    {
        // Business logic
        database.Save(username);  // Works with any IDatabase
    }
}

// Usage - can easily switch implementations
UserService service1 = new UserService(new SqlDatabase());
UserService service2 = new UserService(new MongoDatabase());

service1.RegisterUser("Alice");  // Saves to SQL
service2.RegisterUser("Bob");    // Saves to MongoDB
```

---

## Summary: SOLID Principles

```
┌─────┬──────────────────────────┬────────────────────────────┐
│ S   │ Single Responsibility    │ One class, one job         │
├─────┼──────────────────────────┼────────────────────────────┤
│ O   │ Open/Closed             │ Open for extension,        │
│     │                          │ closed for modification    │
├─────┼──────────────────────────┼────────────────────────────┤
│ L   │ Liskov Substitution     │ Subtypes must be           │
│     │                          │ substitutable              │
├─────┼──────────────────────────┼────────────────────────────┤
│ I   │ Interface Segregation   │ Many specific interfaces   │
│     │                          │ > one general interface    │
├─────┼──────────────────────────┼────────────────────────────┤
│ D   │ Dependency Inversion    │ Depend on abstractions,    │
│     │                          │ not concretions            │
└─────┴──────────────────────────┴────────────────────────────┘
```

---

## Practical Example: E-Commerce System

```csharp
// APPLYING ALL SOLID PRINCIPLES

// SRP: Separate data model
public class Order
{
    public int Id { get; set; }
    public decimal Total { get; set; }
    public List<OrderItem> Items { get; set; } = new();
}

// SRP: Separate validation
public class OrderValidator
{
    public bool Validate(Order order)
    {
        return order.Items.Count > 0 && order.Total > 0;
    }
}

// OCP & DIP: Payment abstraction
public interface IPaymentProcessor
{
    bool ProcessPayment(decimal amount);
}

// OCP: Can add new implementations without modifying existing code
public class StripePayment : IPaymentProcessor
{
    public bool ProcessPayment(decimal amount)
    {
        Console.WriteLine($"Processing via Stripe: {amount:C}");
        return true;
    }
}

// DIP: Repository abstraction
public interface IOrderRepository
{
    void Save(Order order);
    Order? GetById(int id);
}

// ISP: Separate notification concerns
public interface IEmailNotifier
{
    void SendEmail(string to, string subject, string body);
}

// DIP: OrderService depends on abstractions
public class OrderService
{
    private readonly IOrderRepository repository;
    private readonly IPaymentProcessor paymentProcessor;
    private readonly IEmailNotifier emailNotifier;
    
    // Dependency injection
    public OrderService(
        IOrderRepository repository,
        IPaymentProcessor paymentProcessor,
        IEmailNotifier emailNotifier)
    {
        this.repository = repository;
        this.paymentProcessor = paymentProcessor;
        this.emailNotifier = emailNotifier;
    }
    
    public bool PlaceOrder(Order order)
    {
        // SRP: Validation is separate
        OrderValidator validator = new();
        if (!validator.Validate(order))
            return false;
        
        // Process payment
        if (!paymentProcessor.ProcessPayment(order.Total))
            return false;
        
        // Save order
        repository.Save(order);
        
        // Send notification
        emailNotifier.SendEmail("customer@example.com", "Order Confirmed", "Thank you!");
        
        return true;
    }
}
```

---

## Key Takeaways

**✅ Benefits of SOLID:**
- More maintainable code
- Easier to test
- More flexible and extensible
- Reduced coupling
- Better code organization

**❌ Common Mistakes:**
- Over-engineering simple solutions
- Creating too many small classes
- Applying principles without understanding why
- Ignoring pragmatism

**💡 Remember:**
- SOLID are guidelines, not strict rules
- Balance principles with practicality
- Refactor toward SOLID as code evolves
- Consider team understanding and project context

---

## Next Week Preview
Week 3: LINQ - Language Integrated Query for data manipulation
