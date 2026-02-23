# Day 10: Practice Exercises

## Exercise 1: Refactor to SRP (60 minutes)

### Task
Refactor a class that violates SRP into multiple classes following the principle.

### Starting Code
```csharp
// VIOLATES SRP - Fix this!
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public decimal Salary { get; set; }
    public string Department { get; set; } = string.Empty;
    
    // Responsibility 1: Validation
    public bool Validate()
    {
        return !string.IsNullOrEmpty(Name) && 
               Email.Contains('@') && 
               Salary > 0;
    }
    
    // Responsibility 2: Database operations
    public void Save()
    {
        Console.WriteLine($"Saving employee to database: {Name}");
        // Database logic
    }
    
    public Employee? LoadById(int id)
    {
        Console.WriteLine($"Loading employee: {id}");
        // Database logic
        return null;
    }
    
    // Responsibility 3: Salary calculations
    public decimal CalculateAnnualSalary()
    {
        return Salary * 12;
    }
    
    public decimal CalculateTax()
    {
        return Salary * 0.2m;
    }
    
    // Responsibility 4: Email notifications
    public void SendWelcomeEmail()
    {
        Console.WriteLine($"Sending welcome email to {Email}");
    }
    
    public void SendPayslip()
    {
        Console.WriteLine($"Sending payslip to {Email}");
    }
    
    // Responsibility 5: Reporting
    public string GenerateEmployeeReport()
    {
        return $"Employee: {Name}, Department: {Department}, Salary: {Salary:C}";
    }
    
    public string ExportToJson()
    {
        return $"{{\"name\": \"{Name}\", \"salary\": {Salary}}}";
    }
}
```

### Requirements
```csharp
/*
Refactor into separate classes:
1. Employee - Pure data model
2. EmployeeValidator - Validation logic
3. EmployeeRepository - Database operations
4. SalaryCalculator - Salary calculations
5. EmailService - Email operations
6. EmployeeReportGenerator - Reporting

Test that all classes work together correctly.
*/
```

### TODO
```csharp
// TODO: Create Employee model (data only)
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public decimal Salary { get; set; }
    public string Department { get; set; } = string.Empty;
}

// TODO: Create EmployeeValidator
// TODO: Create EmployeeRepository
// TODO: Create SalaryCalculator
// TODO: Create EmailService
// TODO: Create EmployeeReportGenerator

// Test
Employee emp = new()
{
    Id = 1,
    Name = "John Doe",
    Email = "john@company.com",
    Salary = 5000,
    Department = "IT"
};

EmployeeValidator validator = new();
if (validator.Validate(emp))
{
    EmployeeRepository repo = new();
    repo.Save(emp);
    
    SalaryCalculator calculator = new();
    decimal annual = calculator.CalculateAnnualSalary(emp);
    
    EmailService emailService = new();
    emailService.SendWelcomeEmail(emp);
}
```

---

## Exercise 2: Implement OCP with Discount System (90 minutes)

### Task
Create a discount system that's open for extension but closed for modification.

### Requirements
```csharp
/*
Create a flexible discount system:

Base: IDiscountStrategy interface
Implementations:
1. NoDiscount (0%)
2. PercentageDiscount (e.g., 10%, 20%)
3. FixedAmountDiscount (e.g., $10 off)
4. BulkDiscount (buy 3+ items, get 15% off)
5. SeasonalDiscount (specific dates)
6. LoyaltyDiscount (based on customer points)

Should be able to add new discount types without modifying existing code.
*/
```

### Starter Code
```csharp
public interface IDiscountStrategy
{
    decimal ApplyDiscount(decimal originalPrice);
    string GetDescription();
}

// TODO: Implement NoDiscount
public class NoDiscount : IDiscountStrategy
{
    public decimal ApplyDiscount(decimal originalPrice)
    {
        return originalPrice;
    }
    
    public string GetDescription()
    {
        return "No discount";
    }
}

// TODO: Implement PercentageDiscount
public class PercentageDiscount : IDiscountStrategy
{
    private readonly decimal percentage;
    
    public PercentageDiscount(decimal percentage)
    {
        if (percentage < 0 || percentage > 100)
            throw new ArgumentException("Percentage must be between 0 and 100");
        
        this.percentage = percentage;
    }
    
    public decimal ApplyDiscount(decimal originalPrice)
    {
        // TODO: Apply percentage discount
        return originalPrice;
    }
    
    public string GetDescription()
    {
        return $"{percentage}% discount";
    }
}

// TODO: Implement FixedAmountDiscount
// TODO: Implement BulkDiscount (requires quantity parameter)
// TODO: Implement SeasonalDiscount (check date)
// TODO: Implement LoyaltyDiscount (requires customer points)

// Shopping cart that uses strategy
public class ShoppingCart
{
    private List<decimal> items = new();
    private IDiscountStrategy discountStrategy;
    
    public ShoppingCart(IDiscountStrategy discountStrategy)
    {
        this.discountStrategy = discountStrategy;
    }
    
    public void AddItem(decimal price)
    {
        items.Add(price);
    }
    
    public void SetDiscountStrategy(IDiscountStrategy strategy)
    {
        discountStrategy = strategy;
    }
    
    public decimal GetTotal()
    {
        decimal subtotal = items.Sum();
        return discountStrategy.ApplyDiscount(subtotal);
    }
    
    public void Checkout()
    {
        decimal subtotal = items.Sum();
        decimal total = GetTotal();
        decimal discount = subtotal - total;
        
        Console.WriteLine($"Subtotal: {subtotal:C}");
        Console.WriteLine($"Discount: {discountStrategy.GetDescription()}");
        Console.WriteLine($"Discount Amount: {discount:C}");
        Console.WriteLine($"Total: {total:C}");
    }
}

// Test
ShoppingCart cart = new(new NoDiscount());
cart.AddItem(100);
cart.AddItem(200);
cart.AddItem(150);

// Apply different discounts
cart.SetDiscountStrategy(new PercentageDiscount(10));
cart.Checkout();

cart.SetDiscountStrategy(new FixedAmountDiscount(50));
cart.Checkout();
```

---

## Exercise 3: Fix LSP Violations (60 minutes)

### Task
Identify and fix Liskov Substitution Principle violations.

### Code with Violations
```csharp
// VIOLATES LSP - Fix this!

public class Bird
{
    public string Name { get; set; } = string.Empty;
    
    public virtual void Fly()
    {
        Console.WriteLine($"{Name} is flying");
    }
}

public class Sparrow : Bird
{
    public override void Fly()
    {
        Console.WriteLine($"{Name} is flying fast");
    }
}

public class Penguin : Bird
{
    public override void Fly()
    {
        // Penguins can't fly!
        throw new NotSupportedException("Penguins can't fly");
    }
}

public class Ostrich : Bird
{
    public override void Fly()
    {
        // Ostriches can't fly!
        throw new NotSupportedException("Ostriches can't fly");
    }
}

// This breaks LSP - can't substitute all birds
void MakeBirdFly(Bird bird)
{
    bird.Fly();  // Throws exception for Penguin and Ostrich!
}
```

### Requirements
```csharp
/*
Refactor to follow LSP:
1. Create proper abstraction
2. Separate flying and non-flying birds
3. All implementations should be substitutable

Hierarchy:
- Bird (base)
  - FlyingBird (can fly)
    - Sparrow
    - Eagle
  - NonFlyingBird (can't fly)
    - Penguin
    - Ostrich
*/
```

### TODO
```csharp
// TODO: Create proper bird hierarchy
public abstract class Bird
{
    public string Name { get; set; } = string.Empty;
    
    public abstract void Move();  // All birds can move
}

// TODO: Create FlyingBird
// TODO: Create NonFlyingBird
// TODO: Implement specific birds
// TODO: Test substitutability
```

---

## Exercise 4: Apply ISP (90 minutes)

### Task
Refactor a fat interface into segregated interfaces.

### Starting Code
```csharp
// VIOLATES ISP - Fat interface

public interface IDevice
{
    void Print(string document);
    void Scan(string document);
    void Fax(string document);
    void Copy(string document);
    void SendEmail(string email);
}

public class MultiFunctionPrinter : IDevice
{
    public void Print(string document)
    {
        Console.WriteLine($"Printing: {document}");
    }
    
    public void Scan(string document)
    {
        Console.WriteLine($"Scanning: {document}");
    }
    
    public void Fax(string document)
    {
        Console.WriteLine($"Faxing: {document}");
    }
    
    public void Copy(string document)
    {
        Console.WriteLine($"Copying: {document}");
    }
    
    public void SendEmail(string email)
    {
        Console.WriteLine($"Sending email: {email}");
    }
}

public class BasicPrinter : IDevice
{
    public void Print(string document)
    {
        Console.WriteLine($"Printing: {document}");
    }
    
    // Forced to implement methods it doesn't support
    public void Scan(string document)
    {
        throw new NotSupportedException();
    }
    
    public void Fax(string document)
    {
        throw new NotSupportedException();
    }
    
    public void Copy(string document)
    {
        throw new NotSupportedException();
    }
    
    public void SendEmail(string email)
    {
        throw new NotSupportedException();
    }
}
```

### Requirements
```csharp
/*
Refactor into segregated interfaces:
1. IPrinter - Print()
2. IScanner - Scan()
3. IFax - Fax()
4. ICopier - Copy()
5. IEmailSender - SendEmail()

Implementations:
1. MultiFunctionPrinter - all interfaces
2. BasicPrinter - only IPrinter
3. Scanner - only IScanner
4. SmartPrinter - IPrinter, IScanner, ICopier, IEmailSender (no fax)
*/
```

### TODO
```csharp
// TODO: Create segregated interfaces
// TODO: Implement devices with only needed interfaces
// TODO: Test that devices only implement what they support
```

---

## Exercise 5: Implement DIP (120 minutes)

### Task
Refactor tightly coupled code to follow Dependency Inversion Principle.

### Starting Code
```csharp
// VIOLATES DIP - Tight coupling

public class EmailSender
{
    public void SendEmail(string to, string message)
    {
        Console.WriteLine($"Sending email to {to}: {message}");
    }
}

public class SmsSender
{
    public void SendSms(string to, string message)
    {
        Console.WriteLine($"Sending SMS to {to}: {message}");
    }
}

public class UserService
{
    private EmailSender emailSender = new();  // Tight coupling!
    private SmsSender smsSender = new();      // Tight coupling!
    
    public void NotifyUser(string userId, string message)
    {
        // Hard-coded to use email
        emailSender.SendEmail($"{userId}@example.com", message);
    }
}

// Can't easily switch notification methods or test
```

### Requirements
```csharp
/*
Refactor to follow DIP:
1. Create INotificationService interface
2. Implement EmailNotificationService
3. Implement SmsNotificationService
4. Implement PushNotificationService
5. UserService depends on INotificationService
6. Use dependency injection
7. Create composite notification service (send to multiple channels)
*/
```

### TODO
```csharp
// TODO: Create abstraction
public interface INotificationService
{
    void Send(string recipient, string message);
}

// TODO: Implement concrete services
// TODO: Refactor UserService to depend on abstraction
// TODO: Implement CompositeNotificationService
// TODO: Test with different implementations

// Test
INotificationService emailService = new EmailNotificationService();
INotificationService smsService = new SmsNotificationService();

UserService service1 = new UserService(emailService);
service1.NotifyUser("user123", "Hello via email");

UserService service2 = new UserService(smsService);
service2.NotifyUser("user123", "Hello via SMS");

// Composite - send to multiple channels
INotificationService composite = new CompositeNotificationService(
    new[] { emailService, smsService }
);
UserService service3 = new UserService(composite);
service3.NotifyUser("user123", "Hello via all channels");
```

---

## Challenge Exercise 6: Complete SOLID Refactoring (180 minutes)

### Task
Refactor an entire e-commerce order system to follow all SOLID principles.

### Starting Code (Violates Multiple Principles)
```csharp
public class OrderManager
{
    public void PlaceOrder(
        string customerName,
        string customerEmail,
        List<string> productNames,
        List<decimal> productPrices,
        string paymentMethod)
    {
        // Validation
        if (string.IsNullOrEmpty(customerName) || !customerEmail.Contains('@'))
        {
            throw new Exception("Invalid customer data");
        }
        
        // Calculate total
        decimal total = 0;
        for (int i = 0; i < productPrices.Count; i++)
        {
            total += productPrices[i];
        }
        
        // Apply discount
        if (total > 100)
        {
            total *= 0.9m;  // 10% discount
        }
        
        // Process payment
        if (paymentMethod == "CreditCard")
        {
            Console.WriteLine($"Processing credit card payment: {total:C}");
        }
        else if (paymentMethod == "PayPal")
        {
            Console.WriteLine($"Processing PayPal payment: {total:C}");
        }
        
        // Save to database
        Console.WriteLine($"Saving order to database for {customerName}");
        
        // Send email
        Console.WriteLine($"Sending confirmation email to {customerEmail}");
        
        // Update inventory
        foreach (string product in productNames)
        {
            Console.WriteLine($"Updating inventory for {product}");
        }
        
        // Generate invoice
        Console.WriteLine($"Generating invoice for order");
    }
}
```

### Requirements
```csharp
/*
Refactor applying ALL SOLID principles:

S - Separate concerns:
    - Order (model)
    - Customer (model)
    - Product (model)
    - OrderValidator
    - DiscountCalculator
    - InventoryManager
    - InvoiceGenerator

O - Open/Closed:
    - IPaymentProcessor with multiple implementations
    - IDiscountStrategy

L - Liskov Substitution:
    - Ensure all implementations are substitutable

I - Interface Segregation:
    - IEmailSender
    - IOrderRepository
    - IInventoryRepository

D - Dependency Inversion:
    - OrderService depends on abstractions
    - Use dependency injection
*/
```

### Expected Structure
```csharp
// Models (SRP)
public class Customer { }
public class Product { }
public class Order { }
public class OrderItem { }

// Interfaces (ISP & DIP)
public interface IPaymentProcessor { }
public interface IOrderRepository { }
public interface IEmailSender { }
public interface IInventoryService { }

// Implementations (OCP)
public class CreditCardPayment : IPaymentProcessor { }
public class PayPalPayment : IPaymentProcessor { }

// Main service (DIP - depends on abstractions)
public class OrderService
{
    public OrderService(
        IOrderRepository orderRepo,
        IPaymentProcessor payment,
        IEmailSender emailSender,
        IInventoryService inventory)
    {
        // Dependency injection
    }
    
    public void PlaceOrder(Order order)
    {
        // Orchestrate using injected dependencies
    }
}
```

---

## Self-Study

### Research Topics
1. **Dependency Injection Containers** - Autofac, Microsoft.Extensions.DependencyInjection
2. **Design Patterns and SOLID** - How patterns implement SOLID
3. **GRASP Principles** - Complement to SOLID
4. **Clean Architecture** - Applying SOLID at architectural level

### Reading
- Robert C. Martin's "Clean Code"
- Martin Fowler's "Refactoring"
- Study real-world OSS projects following SOLID

### Practice
- Review your previous exercises
- Identify SOLID violations
- Refactor to follow principles

---

## Week 1-2 Review

You've completed:
- ✅ C# fundamentals
- ✅ OOP concepts
- ✅ Inheritance and polymorphism
- ✅ Interfaces and abstract classes
- ✅ Generics
- ✅ SOLID principles

**Next Week**: LINQ - powerful data querying in C#

---

**Congratulations on completing Week 1-2!** 🎉
