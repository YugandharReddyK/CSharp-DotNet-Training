# Day 5: Practice Exercises

## Exercise 1: Custom Indexer - Shopping Cart (60 minutes)

### Task
Create a shopping cart class with an indexer to access items by product ID.

### Requirements
```csharp
/*
Create classes:
1. CartItem: ProductId, ProductName, Quantity, Price
2. ShoppingCart:
   - Indexer to get/set items by ProductId
   - Add/Remove methods
   - GetTotal() method
   - Clear() method
*/
```

### Template
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Exercise01
{
    public class CartItem
    {
        public string ProductId { get; init; }
        public string ProductName { get; init; }
        public int Quantity { get; set; }
        public decimal Price { get; init; }
        
        public decimal Subtotal => Quantity * Price;
        
        public override string ToString()
        {
            return $"{ProductName} x{Quantity} @ {Price:C} = {Subtotal:C}";
        }
    }
    
    public class ShoppingCart
    {
        private Dictionary<string, CartItem> items = new();
        
        // TODO: Implement indexer
        public CartItem? this[string productId]
        {
            get
            {
                // Return item or null if not found
            }
            set
            {
                // Add or update item
            }
        }
        
        public void AddItem(string productId, string productName, decimal price, int quantity = 1)
        {
            if (items.ContainsKey(productId))
            {
                items[productId].Quantity += quantity;
            }
            else
            {
                items[productId] = new CartItem
                {
                    ProductId = productId,
                    ProductName = productName,
                    Price = price,
                    Quantity = quantity
                };
            }
        }
        
        // TODO: Implement RemoveItem
        
        public decimal GetTotal()
        {
            return items.Values.Sum(item => item.Subtotal);
        }
        
        public void Clear()
        {
            items.Clear();
        }
        
        public void DisplayCart()
        {
            Console.WriteLine("\n=== Shopping Cart ===");
            if (items.Count == 0)
            {
                Console.WriteLine("Cart is empty");
                return;
            }
            
            foreach (var item in items.Values)
            {
                Console.WriteLine(item);
            }
            Console.WriteLine($"\nTotal: {GetTotal():C}");
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            ShoppingCart cart = new();
            
            cart.AddItem("P001", "Laptop", 999.99m, 1);
            cart.AddItem("P002", "Mouse", 25.50m, 2);
            cart.AddItem("P003", "Keyboard", 75.00m, 1);
            
            cart.DisplayCart();
            
            // Using indexer
            Console.WriteLine($"\nLaptop quantity: {cart["P001"]?.Quantity}");
            
            // Update quantity using indexer
            if (cart["P002"] is CartItem mouseItem)
            {
                mouseItem.Quantity = 3;
            }
            
            cart.DisplayCart();
        }
    }
}
```

---

## Exercise 2: Matrix Class with Indexer (75 minutes)

### Task
Create a Matrix class with a 2D indexer.

### Requirements
```csharp
/*
Matrix class with:
1. Two-dimensional indexer [row, col]
2. Rows and Cols properties (read-only)
3. Methods: Add, Multiply, Transpose
4. Constructor from 2D array
5. Fill method to set all values
6. Display method with formatting
*/
```

### Starter Code
```csharp
using System;

namespace Exercise02
{
    public class Matrix
    {
        private double[,] data;
        
        public int Rows => data.GetLength(0);
        public int Cols => data.GetLength(1);
        
        // Constructor
        public Matrix(int rows, int cols)
        {
            if (rows <= 0 || cols <= 0)
                throw new ArgumentException("Dimensions must be positive");
            data = new double[rows, cols];
        }
        
        public Matrix(double[,] array)
        {
            data = (double[,])array.Clone();
        }
        
        // TODO: Implement indexer
        public double this[int row, int col]
        {
            get
            {
                // Validate indices and return value
            }
            set
            {
                // Validate indices and set value
            }
        }
        
        public void Fill(double value)
        {
            for (int i = 0; i < Rows; i++)
            {
                for (int j = 0; j < Cols; j++)
                {
                    data[i, j] = value;
                }
            }
        }
        
        // TODO: Implement Add(Matrix other)
        
        // TODO: Implement Multiply(Matrix other)
        
        public Matrix Transpose()
        {
            Matrix result = new Matrix(Cols, Rows);
            for (int i = 0; i < Rows; i++)
            {
                for (int j = 0; j < Cols; j++)
                {
                    result[j, i] = this[i, j];
                }
            }
            return result;
        }
        
        public void Display()
        {
            for (int i = 0; i < Rows; i++)
            {
                for (int j = 0; j < Cols; j++)
                {
                    Console.Write($"{data[i, j],8:F2}");
                }
                Console.WriteLine();
            }
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            Matrix m1 = new Matrix(new double[,] {
                { 1, 2, 3 },
                { 4, 5, 6 }
            });
            
            Console.WriteLine("Matrix 1:");
            m1.Display();
            
            // Using indexer
            Console.WriteLine($"\nElement at [0,0]: {m1[0, 0]}");
            m1[0, 0] = 10;
            
            Console.WriteLine("\nAfter modification:");
            m1.Display();
        }
    }
}
```

---

## Exercise 3: Immutable Person Record (45 minutes)

### Task
Create an immutable Person class using init-only properties and records.

### Requirements
```csharp
/*
1. Create Person record with: FirstName, LastName, BirthDate, Email
2. Add computed properties: Age, FullName
3. Add method: IsAdult()
4. Demonstrate with-expressions for creating modified copies
5. Show value-based equality
*/
```

### Implementation
```csharp
using System;

namespace Exercise03
{
    // Using record for immutability
    public record Person
    {
        public required string FirstName { get; init; }
        public required string LastName { get; init; }
        public required DateTime BirthDate { get; init; }
        public required string Email { get; init; }
        
        // Computed properties
        public string FullName => $"{FirstName} {LastName}";
        
        public int Age
        {
            get
            {
                var today = DateTime.Today;
                int age = today.Year - BirthDate.Year;
                if (BirthDate.Date > today.AddYears(-age))
                    age--;
                return age;
            }
        }
        
        public bool IsAdult() => Age >= 18;
        
        // Custom ToString (or use default record ToString)
        public override string ToString()
        {
            return $"{FullName} (Age: {Age}, Email: {Email})";
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            // Create person (all required properties must be provided)
            Person person1 = new Person
            {
                FirstName = "Alice",
                LastName = "Smith",
                BirthDate = new DateTime(1990, 5, 15),
                Email = "alice@example.com"
            };
            
            Console.WriteLine(person1);
            Console.WriteLine($"Is adult: {person1.IsAdult()}");
            
            // Try to create copy with different email (with-expression)
            Person person2 = person1 with { Email = "alice.smith@example.com" };
            
            Console.WriteLine($"\nOriginal: {person1.Email}");
            Console.WriteLine($"Modified copy: {person2.Email}");
            
            // Value-based equality
            Person person3 = new Person
            {
                FirstName = "Alice",
                LastName = "Smith",
                BirthDate = new DateTime(1990, 5, 15),
                Email = "alice@example.com"
            };
            
            Console.WriteLine($"\nperson1 == person3: {person1 == person3}");  // true
            Console.WriteLine($"ReferenceEquals: {ReferenceEquals(person1, person3)}");  // false
            
            // TODO: Create more persons and demonstrate immutability
        }
    }
}
```

---

## Exercise 4: Configuration Class (60 minutes)

### Task
Create an application configuration system with validation.

### Requirements
```csharp
/*
Create classes:
1. DatabaseConfig (record): ConnectionString, MaxConnections, Timeout
2. ApiConfig (record): BaseUrl, ApiKey, RateLimitPerMinute
3. AppConfig (class): DatabaseConfig, ApiConfig, AppName, Version
4. Use required and init properties appropriately
5. Add validation in setters/init
6. Create ValidateConfiguration method
*/
```

### Template
```csharp
using System;

namespace Exercise04
{
    public record DatabaseConfig
    {
        public required string ConnectionString { get; init; }
        
        private int _maxConnections;
        public required int MaxConnections
        {
            get => _maxConnections;
            init
            {
                if (value <= 0 || value > 1000)
                    throw new ArgumentException("MaxConnections must be 1-1000");
                _maxConnections = value;
            }
        }
        
        public TimeSpan Timeout { get; init; } = TimeSpan.FromSeconds(30);
    }
    
    public record ApiConfig
    {
        public required string BaseUrl { get; init; }
        public required string ApiKey { get; init; }
        public int RateLimitPerMinute { get; init; } = 60;
    }
    
    public class AppConfig
    {
        public required DatabaseConfig Database { get; init; }
        public required ApiConfig Api { get; init; }
        public required string AppName { get; init; }
        public string Version { get; init; } = "1.0.0";
        
        public bool ValidateConfiguration()
        {
            // TODO: Validate all configuration values
            if (string.IsNullOrWhiteSpace(AppName))
                return false;
            
            if (string.IsNullOrWhiteSpace(Database.ConnectionString))
                return false;
            
            if (string.IsNullOrWhiteSpace(Api.ApiKey))
                return false;
            
            return true;
        }
        
        public void DisplayConfiguration()
        {
            Console.WriteLine("=== Application Configuration ===");
            Console.WriteLine($"App: {AppName} v{Version}");
            Console.WriteLine($"\nDatabase:");
            Console.WriteLine($"  Connection: {Database.ConnectionString}");
            Console.WriteLine($"  Max Connections: {Database.MaxConnections}");
            Console.WriteLine($"  Timeout: {Database.Timeout}");
            Console.WriteLine($"\nAPI:");
            Console.WriteLine($"  Base URL: {Api.BaseUrl}");
            Console.WriteLine($"  Rate Limit: {Api.RateLimitPerMinute}/min");
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            try
            {
                AppConfig config = new AppConfig
                {
                    AppName = "MyApplication",
                    Version = "1.0.0",
                    Database = new DatabaseConfig
                    {
                        ConnectionString = "Server=localhost;Database=MyDb;",
                        MaxConnections = 100,
                        Timeout = TimeSpan.FromSeconds(45)
                    },
                    Api = new ApiConfig
                    {
                        BaseUrl = "https://api.example.com",
                        ApiKey = "abc123xyz",
                        RateLimitPerMinute = 100
                    }
                };
                
                if (config.ValidateConfiguration())
                {
                    config.DisplayConfiguration();
                }
                else
                {
                    Console.WriteLine("Configuration validation failed");
                }
                
                // Try to modify (should fail - init only)
                // config.AppName = "NewName";  // Compile error
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error: {ex.Message}");
            }
        }
    }
}
```

---

## Exercise 5: Custom Collection with Indexer (90 minutes)

### Task
Create a generic collection class with multiple indexer overloads.

### Requirements
```csharp
/*
Create NamedCollection<T> class:
1. Store items with string keys and integer indices
2. Indexer by int: collection[0]
3. Indexer by string: collection["key"]
4. Add, Remove, Contains methods
5. Count property
6. GetAll() method
7. Support foreach iteration (implement IEnumerable<T>)
*/
```

### Starter Code
```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

namespace Exercise05
{
    public class NamedCollection<T> : IEnumerable<T>
    {
        private List<T> items = new();
        private Dictionary<string, T> namedItems = new();
        
        public int Count => items.Count;
        
        // Indexer by integer
        public T this[int index]
        {
            get
            {
                if (index < 0 || index >= items.Count)
                    throw new IndexOutOfRangeException();
                return items[index];
            }
            set
            {
                if (index < 0 || index >= items.Count)
                    throw new IndexOutOfRangeException();
                items[index] = value;
            }
        }
        
        // TODO: Implement indexer by string
        public T this[string key]
        {
            get
            {
                // Return item by name
            }
            set
            {
                // Set/add item by name
            }
        }
        
        public void Add(T item, string? name = null)
        {
            items.Add(item);
            if (name != null)
                namedItems[name] = item;
        }
        
        // TODO: Implement Remove(T item)
        
        // TODO: Implement Remove(string name)
        
        public bool Contains(string name)
        {
            return namedItems.ContainsKey(name);
        }
        
        public IEnumerable<T> GetAll()
        {
            return items;
        }
        
        // Implement IEnumerable
        public IEnumerator<T> GetEnumerator()
        {
            return items.GetEnumerator();
        }
        
        IEnumerator IEnumerable.GetEnumerator()
        {
            return GetEnumerator();
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            NamedCollection<string> collection = new();
            
            // Add items with optional names
            collection.Add("First item", "first");
            collection.Add("Second item", "second");
            collection.Add("Third item");
            
            // Access by index
            Console.WriteLine($"Item at index 0: {collection[0]}");
            
            // Access by name
            Console.WriteLine($"Item named 'first': {collection["first"]}");
            
            // Iterate
            Console.WriteLine("\nAll items:");
            foreach (var item in collection)
            {
                Console.WriteLine(item);
            }
        }
    }
}
```

---

## Challenge Exercise 6: Sparse Matrix (120 minutes)

### Task
Implement a memory-efficient sparse matrix (stores only non-zero values).

### Requirements
- 2D indexer for accessing elements
- Only store non-zero values internally
- GetRow, GetColumn methods
- Matrix operations (Add, Multiply if possible)
- Display with proper formatting
- Memory usage comparison with dense matrix

---

## Self-Study

### Topics to Research
1. **Property patterns in C# 10** - Pattern matching on properties
2. **Positional records** - Record with primary constructor
3. **Indexer performance** - When to use vs direct access
4. **INotifyPropertyChanged** - For WPF/MVVM

### Modern C# Features
```csharp
// Property patterns (C# 10)
if (person is { Age: > 18, Name: not null })
{
    // Adult with name
}

// Positional records
public record Point(int X, int Y);
var (x, y) = point;  // Deconstruction

// Record structs (C# 10)
public record struct Temperature(double Celsius)
{
    public double Fahrenheit => Celsius * 9/5 + 32;
}
```

---

**Tomorrow**: Inheritance, polymorphism, and virtual methods
