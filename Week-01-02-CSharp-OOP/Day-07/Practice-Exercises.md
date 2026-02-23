# Day 7: Practice Exercises

## Exercise 1: Payment Processing System (90 minutes)

### Task
Create a flexible payment system using interfaces.

### Requirements
```csharp
/*
Interfaces:
1. IPaymentMethod
   - ProcessPayment(amount): bool
   - ValidatePayment(): bool
   - GetTransactionFee(amount): decimal

2. IRefundable
   - ProcessRefund(amount): bool
   - GetRefundFee(amount): decimal

Payment Methods:
1. CreditCardPayment (IPaymentMethod, IRefundable)
   - CardNumber, CVV, ExpiryDate
   - Transaction fee: 2.5%
   - Refund fee: 1%

2. PayPalPayment (IPaymentMethod, IRefundable)
   - Email, Password
   - Transaction fee: 3%
   - Refund fee: 0%

3. CryptoPayment (IPaymentMethod)
   - WalletAddress, PrivateKey
   - Transaction fee: 1%
   - No refunds

4. BankTransferPayment (IPaymentMethod)
   - AccountNumber, RoutingNumber
   - Transaction fee: $5 flat fee
   - Processing takes 2-3 days
*/
```

### Starter Code
```csharp
public interface IPaymentMethod
{
    string PaymentType { get; }
    bool ProcessPayment(decimal amount);
    bool ValidatePayment();
    decimal GetTransactionFee(decimal amount);
}

public interface IRefundable
{
    bool ProcessRefund(decimal amount);
    decimal GetRefundFee(decimal amount);
}

// TODO: Implement CreditCardPayment
public class CreditCardPayment : IPaymentMethod, IRefundable
{
    public string CardNumber { get; set; } = string.Empty;
    public string CVV { get; set; } = string.Empty;
    public DateTime ExpiryDate { get; set; }
    
    public string PaymentType => "Credit Card";
    
    public bool ValidatePayment()
    {
        // Validate card number length, CVV, expiry date
        return true;
    }
    
    public decimal GetTransactionFee(decimal amount)
    {
        return amount * 0.025m;  // 2.5%
    }
    
    public bool ProcessPayment(decimal amount)
    {
        if (!ValidatePayment())
        {
            Console.WriteLine("Payment validation failed");
            return false;
        }
        
        decimal fee = GetTransactionFee(amount);
        decimal total = amount + fee;
        
        Console.WriteLine($"Processing credit card payment: {total:C} (fee: {fee:C})");
        // Simulate payment processing
        return true;
    }
    
    public decimal GetRefundFee(decimal amount)
    {
        return amount * 0.01m;  // 1%
    }
    
    public bool ProcessRefund(decimal amount)
    {
        decimal fee = GetRefundFee(amount);
        decimal refundAmount = amount - fee;
        
        Console.WriteLine($"Processing refund: {refundAmount:C} (fee: {fee:C})");
        return true;
    }
}

// TODO: Implement PayPalPayment

// TODO: Implement CryptoPayment (no IRefundable)

// TODO: Implement BankTransferPayment

// Test code
class PaymentProcessor
{
    public static void ProcessOrder(IPaymentMethod payment, decimal amount)
    {
        Console.WriteLine($"\n--- Processing {payment.PaymentType} ---");
        
        if (payment.ProcessPayment(amount))
        {
            Console.WriteLine("Payment successful!");
            
            // Check if refundable
            if (payment is IRefundable refundable)
            {
                Console.WriteLine("This payment method supports refunds");
                decimal refundFee = refundable.GetRefundFee(amount);
                Console.WriteLine($"Refund fee would be: {refundFee:C}");
            }
            else
            {
                Console.WriteLine("This payment method does NOT support refunds");
            }
        }
    }
    
    static void Main()
    {
        List<IPaymentMethod> payments = new()
        {
            new CreditCardPayment 
            { 
                CardNumber = "1234-5678-9012-3456",
                CVV = "123",
                ExpiryDate = DateTime.Now.AddYears(2)
            },
            new PayPalPayment 
            { 
                Email = "user@example.com",
                Password = "password123"
            },
            new CryptoPayment 
            { 
                WalletAddress = "1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa"
            },
            new BankTransferPayment 
            { 
                AccountNumber = "1234567890",
                RoutingNumber = "111000025"
            }
        };
        
        decimal orderAmount = 100m;
        
        foreach (var payment in payments)
        {
            ProcessOrder(payment, orderAmount);
        }
    }
}
```

---

## Exercise 2: File System with Abstract Classes (90 minutes)

### Task
Create a file system hierarchy using abstract classes.

### Requirements
```csharp
/*
Abstract class: FileSystemItem
- Properties: Name, Path, CreatedDate, Size [abstract]
- Methods: GetInfo(), Delete() [abstract], Move(newPath)

Concrete classes:
1. File : FileSystemItem
   - Properties: Extension, Content
   - Size: Length of content
   - Delete: Remove file

2. Directory : FileSystemItem
   - Properties: List<FileSystemItem> Children
   - Size: Sum of children sizes
   - Delete: Delete all children first
   - Methods: AddItem(), RemoveItem()

3. Shortcut : FileSystemItem
   - Properties: TargetPath
   - Size: Always 0
   - Delete: Remove shortcut only
*/
```

### Template
```csharp
public abstract class FileSystemItem
{
    public string Name { get; set; } = string.Empty;
    public string Path { get; set; } = string.Empty;
    public DateTime CreatedDate { get; set; } = DateTime.Now;
    
    public abstract long Size { get; }
    
    public abstract void Delete();
    
    public virtual void Move(string newPath)
    {
        Console.WriteLine($"Moving {Name} from {Path} to {newPath}");
        Path = newPath;
    }
    
    public virtual void GetInfo()
    {
        Console.WriteLine($"Name: {Name}");
        Console.WriteLine($"Path: {Path}");
        Console.WriteLine($"Created: {CreatedDate:yyyy-MM-dd}");
        Console.WriteLine($"Size: {Size} bytes");
    }
}

// TODO: Implement File class
public class File : FileSystemItem
{
    public string Extension { get; set; } = string.Empty;
    public string Content { get; set; } = string.Empty;
    
    public override long Size => Content.Length;
    
    public override void Delete()
    {
        // TODO: Implement file deletion
    }
    
    public override void GetInfo()
    {
        base.GetInfo();
        Console.WriteLine($"Type: File (.{Extension})");
    }
}

// TODO: Implement Directory class
public class Directory : FileSystemItem
{
    private List<FileSystemItem> children = new();
    
    public IReadOnlyList<FileSystemItem> Children => children.AsReadOnly();
    
    public override long Size
    {
        get
        {
            // TODO: Calculate total size of all children
            return 0;
        }
    }
    
    public void AddItem(FileSystemItem item)
    {
        // TODO: Add child item
    }
    
    public void RemoveItem(string name)
    {
        // TODO: Remove child item by name
    }
    
    public override void Delete()
    {
        // TODO: Delete all children first, then directory
    }
    
    public void ListContents()
    {
        // TODO: List all children
    }
}

// TODO: Implement Shortcut class

// Test
Directory root = new() { Name = "Root", Path = "C:\\" };
Directory documents = new() { Name = "Documents", Path = "C:\\Documents" };
File file1 = new() { Name = "readme", Extension = "txt", Content = "Hello World", Path = "C:\\Documents\\readme.txt" };
File file2 = new() { Name = "data", Extension = "json", Content = "{\"key\":\"value\"}", Path = "C:\\Documents\\data.json" };

documents.AddItem(file1);
documents.AddItem(file2);
root.AddItem(documents);

root.GetInfo();
documents.ListContents();

Console.WriteLine($"\nTotal size: {root.Size} bytes");
```

---

## Exercise 3: Shape Drawing Application (120 minutes)

### Task
Create a drawing application using both abstract classes and interfaces.

### Requirements
```csharp
/*
Abstract class: Shape
- Properties: Color, Position (X, Y)
- Abstract: GetArea(), GetPerimeter()
- Virtual: Draw()

Interfaces:
1. IDrawable: Draw()
2. IResizable: Resize(factor)
3. IRotatable: Rotate(degrees)
4. ISelectable: Select(), Deselect(), IsSelected

Shapes:
1. Circle: Shape, IDrawable, IResizable
2. Rectangle: Shape, IDrawable, IResizable, IRotatable
3. Triangle: Shape, IDrawable, IRotatable
4. Line: Shape, IDrawable, IRotatable (Area/Perimeter = 0)
*/
```

### Starter Code
```csharp
public abstract class Shape
{
    public string Color { get; set; } = "Black";
    public double X { get; set; }
    public double Y { get; set; }
    
    public abstract double GetArea();
    public abstract double GetPerimeter();
    
    public virtual void Draw()
    {
        Console.WriteLine($"Drawing {GetType().Name} at ({X}, {Y}) in {Color}");
    }
}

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

public interface ISelectable
{
    bool IsSelected { get; }
    void Select();
    void Deselect();
}

// TODO: Implement shapes
public class Circle : Shape, IDrawable, IResizable, ISelectable
{
    public double Radius { get; set; }
    public bool IsSelected { get; private set; }
    
    public override double GetArea()
    {
        return Math.PI * Radius * Radius;
    }
    
    public override double GetPerimeter()
    {
        return 2 * Math.PI * Radius;
    }
    
    public void Resize(double factor)
    {
        Radius *= factor;
        Console.WriteLine($"Circle resized to radius: {Radius}");
    }
    
    public void Select()
    {
        IsSelected = true;
        Console.WriteLine("Circle selected");
    }
    
    public void Deselect()
    {
        IsSelected = false;
        Console.WriteLine("Circle deselected");
    }
}

// TODO: Implement Rectangle
// TODO: Implement Triangle
// TODO: Implement Line

// Canvas to manage shapes
public class Canvas
{
    private List<Shape> shapes = new();
    
    public void AddShape(Shape shape)
    {
        shapes.Add(shape);
        Console.WriteLine($"Added {shape.GetType().Name}");
    }
    
    public void DrawAll()
    {
        Console.WriteLine("\n--- Drawing Canvas ---");
        foreach (var shape in shapes)
        {
            shape.Draw();
            Console.WriteLine($"  Area: {shape.GetArea():F2}, Perimeter: {shape.GetPerimeter():F2}");
        }
    }
    
    public void ResizeAll(double factor)
    {
        Console.WriteLine($"\n--- Resizing all shapes by {factor}x ---");
        foreach (var shape in shapes)
        {
            if (shape is IResizable resizable)
            {
                resizable.Resize(factor);
            }
        }
    }
    
    public void RotateAll(double degrees)
    {
        Console.WriteLine($"\n--- Rotating all shapes by {degrees}° ---");
        foreach (var shape in shapes)
        {
            if (shape is IRotatable rotatable)
            {
                rotatable.Rotate(degrees);
            }
        }
    }
}

// Test
Canvas canvas = new();
canvas.AddShape(new Circle { X = 10, Y = 10, Radius = 5, Color = "Red" });
canvas.AddShape(new Rectangle { X = 20, Y = 20, Width = 10, Height = 5, Color = "Blue" });
canvas.AddShape(new Triangle { X = 30, Y = 30, Base = 10, Height = 8, Color = "Green" });

canvas.DrawAll();
canvas.ResizeAll(1.5);
canvas.RotateAll(45);
canvas.DrawAll();
```

---

## Exercise 4: Plugin System (90 minutes)

### Task
Create a plugin system using interfaces.

### Requirements
```csharp
/*
Create a plugin architecture:

Interfaces:
1. IPlugin
   - Name, Version, Author
   - Initialize(), Execute(), Cleanup()

2. IConfigurable
   - LoadConfig(settings), SaveConfig()

3. ILoggable
   - LogInfo(message), LogError(message)

Plugins:
1. DataExportPlugin (IPlugin, IConfigurable)
   - Exports data to different formats

2. EmailPlugin (IPlugin, IConfigurable, ILoggable)
   - Sends emails

3. ReportGeneratorPlugin (IPlugin, ILoggable)
   - Generates reports

PluginManager:
- LoadPlugin(), UnloadPlugin()
- ExecuteAll()
- GetPlugin<T>()
*/
```

### Template
```csharp
public interface IPlugin
{
    string Name { get; }
    string Version { get; }
    string Author { get; }
    
    void Initialize();
    void Execute();
    void Cleanup();
}

public interface IConfigurable
{
    void LoadConfig(Dictionary<string, string> settings);
    Dictionary<string, string> SaveConfig();
}

public interface ILoggable
{
    void LogInfo(string message);
    void LogError(string message);
}

// TODO: Implement plugins

public class DataExportPlugin : IPlugin, IConfigurable
{
    public string Name => "Data Exporter";
    public string Version => "1.0.0";
    public string Author => "Your Company";
    
    private string exportFormat = "CSV";
    
    public void Initialize()
    {
        Console.WriteLine($"{Name} v{Version} initialized");
    }
    
    public void Execute()
    {
        Console.WriteLine($"Exporting data as {exportFormat}");
        // Export logic
    }
    
    public void Cleanup()
    {
        Console.WriteLine($"{Name} cleaned up");
    }
    
    public void LoadConfig(Dictionary<string, string> settings)
    {
        if (settings.ContainsKey("format"))
        {
            exportFormat = settings["format"];
        }
    }
    
    public Dictionary<string, string> SaveConfig()
    {
        return new Dictionary<string, string>
        {
            ["format"] = exportFormat
        };
    }
}

// TODO: Implement EmailPlugin

// TODO: Implement ReportGeneratorPlugin

// Plugin Manager
public class PluginManager
{
    private List<IPlugin> plugins = new();
    
    public void LoadPlugin(IPlugin plugin)
    {
        plugins.Add(plugin);
        plugin.Initialize();
        
        // Configure if possible
        if (plugin is IConfigurable configurable)
        {
            var config = new Dictionary<string, string>
            {
                ["format"] = "JSON"
            };
            configurable.LoadConfig(config);
        }
    }
    
    public void ExecuteAll()
    {
        foreach (var plugin in plugins)
        {
            plugin.Execute();
        }
    }
    
    public void UnloadAll()
    {
        foreach (var plugin in plugins)
        {
            plugin.Cleanup();
        }
        plugins.Clear();
    }
    
    public T? GetPlugin<T>() where T : IPlugin
    {
        return plugins.OfType<T>().FirstOrDefault();
    }
}

// Test
PluginManager manager = new();
manager.LoadPlugin(new DataExportPlugin());
manager.LoadPlugin(new EmailPlugin());
manager.LoadPlugin(new ReportGeneratorPlugin());

manager.ExecuteAll();
manager.UnloadAll();
```

---

## Exercise 5: Explicit Interface Implementation (45 minutes)

### Task
Practice explicit interface implementation.

### Requirements
```csharp
/*
Create interfaces with conflicting method names:

1. IEnglishSpeaker: Greet() returns "Hello"
2. ISpanishSpeaker: Greet() returns "Hola"
3. IFrenchSpeaker: Greet() returns "Bonjour"

Person implements all three:
- Explicit implementations for each
- Default Greet() asks for language
*/
```

### Implementation
```csharp
public interface IEnglishSpeaker
{
    string Greet();
    string Goodbye();
}

public interface ISpanishSpeaker
{
    string Greet();
    string Goodbye();
}

public interface IFrenchSpeaker
{
    string Greet();
    string Goodbye();
}

public class PolyglotPerson : IEnglishSpeaker, ISpanishSpeaker, IFrenchSpeaker
{
    public string Name { get; set; } = string.Empty;
    
    // Explicit implementations
    string IEnglishSpeaker.Greet() => $"{Name} says: Hello!";
    string IEnglishSpeaker.Goodbye() => "Goodbye!";
    
    string ISpanishSpeaker.Greet() => $"{Name} says: ¡Hola!";
    string ISpanishSpeaker.Goodbye() => "¡Adiós!";
    
    string IFrenchSpeaker.Greet() => $"{Name} says: Bonjour!";
    string IFrenchSpeaker.Goodbye() => "Au revoir!";
    
    // Public method
    public void GreetInLanguage(string language)
    {
        string greeting = language.ToLower() switch
        {
            "english" => ((IEnglishSpeaker)this).Greet(),
            "spanish" => ((ISpanishSpeaker)this).Greet(),
            "french" => ((IFrenchSpeaker)this).Greet(),
            _ => "Language not supported"
        };
        
        Console.WriteLine(greeting);
    }
}

// Test
PolyglotPerson person = new() { Name = "Alice" };

// Must cast to interface to access explicit implementation
IEnglishSpeaker english = person;
Console.WriteLine(english.Greet());

ISpanishSpeaker spanish = person;
Console.WriteLine(spanish.Greet());

IFrenchSpeaker french = person;
Console.WriteLine(french.Greet());

// Or use public method
person.GreetInLanguage("spanish");
```

---

## Challenge Exercise 6: Notification System (180 minutes)

### Task
Build a comprehensive notification system.

### Requirements
```csharp
/*
Abstract class: Notification
- Properties: Message, CreatedAt, Priority
- Abstract: Send()
- Virtual: Validate()

Interfaces:
1. ISchedulable: ScheduleFor(dateTime), CancelSchedule()
2. IRetryable: RetryCount, MaxRetries, Retry()
3. ITrackable: TrackingId, Status, GetDeliveryStatus()

Notification types:
1. EmailNotification: Notification, ISchedulable, IRetryable, ITrackable
2. SMSNotification: Notification, IRetryable, ITrackable
3. PushNotification: Notification, ITrackable
4. SlackNotification: Notification, ISchedulable

NotificationService:
- Register notification handlers
- Send notification
- Retry failed notifications
- Track delivery status
*/
```

---

## Self-Study

### Research Topics
1. **SOLID Principles** - Especially ISP and DIP
2. **Marker Interfaces** - Empty interfaces for tagging
3. **Interface Covariance** - Return type flexibility
4. **Generic Interfaces** - IEnumerable<T>, IComparable<T>

### Advanced Reading
- Abstract Factory pattern
- Adapter pattern with interfaces
- Proxy pattern implementation

---

**Tomorrow**: Generics with interface constraints
