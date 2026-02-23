# Day 4: Practice Exercises

## Exercise 1: Bank Account System (60 minutes)

### Task
Create a complete banking system with proper encapsulation.

### Requirements
```csharp
/*
Create BankAccount class with:
1. Private fields: accountNumber, balance, ownerName
2. Properties: read-only AccountNumber, read-only Balance, OwnerName (get/set)
3. Constructor: Initialize account with owner name and optional initial balance
4. Methods:
   - Deposit(amount) - Add money, validate positive amount
   - Withdraw(amount) - Remove money, check sufficient funds
   - Transfer(amount, targetAccount) - Transfer to another account
   - GetTransactionHistory() - Return list of transactions
5. Keep transaction history internally
*/
```

### Template
```csharp
using System;
using System.Collections.Generic;

namespace Exercise01
{
    public class BankAccount
    {
        // Private fields
        private readonly string accountNumber;
        private decimal balance;
        private string ownerName;
        private List<string> transactionHistory;
        
        // Properties
        public string AccountNumber => accountNumber;
        public decimal Balance => balance;
        
        public string OwnerName
        {
            get => ownerName;
            set
            {
                if (string.IsNullOrWhiteSpace(value))
                    throw new ArgumentException("Owner name cannot be empty");
                ownerName = value;
            }
        }
        
        // Constructor
        public BankAccount(string owner, decimal initialBalance = 0)
        {
            if (initialBalance < 0)
                throw new ArgumentException("Initial balance cannot be negative");
            
            accountNumber = $"ACC{Random.Shared.Next(100000, 999999)}";
            OwnerName = owner;  // Uses property for validation
            balance = initialBalance;
            transactionHistory = new List<string>();
            
            if (initialBalance > 0)
                AddTransaction($"Initial deposit: {initialBalance:C}");
        }
        
        // Methods
        public void Deposit(decimal amount)
        {
            if (amount <= 0)
                throw new ArgumentException("Deposit amount must be positive");
            
            balance += amount;
            AddTransaction($"Deposit: {amount:C}");
            Console.WriteLine($"✓ Deposited {amount:C}. New balance: {balance:C}");
        }
        
        public bool Withdraw(decimal amount)
        {
            if (amount <= 0)
                throw new ArgumentException("Withdrawal amount must be positive");
            
            if (amount > balance)
            {
                Console.WriteLine($"✗ Insufficient funds. Balance: {balance:C}");
                return false;
            }
            
            balance -= amount;
            AddTransaction($"Withdrawal: {amount:C}");
            Console.WriteLine($"✓ Withdrew {amount:C}. New balance: {balance:C}");
            return true;
        }
        
        // TODO: Implement Transfer method
        public bool Transfer(decimal amount, BankAccount targetAccount)
        {
            // 1. Validate amount
            // 2. Check if target account is not null
            // 3. Withdraw from this account
            // 4. If successful, deposit to target account
            // 5. Add transaction to both accounts
            return false;
        }
        
        private void AddTransaction(string transaction)
        {
            string timestamp = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss");
            transactionHistory.Add($"[{timestamp}] {transaction}");
        }
        
        public List<string> GetTransactionHistory()
        {
            return new List<string>(transactionHistory);  // Return copy
        }
        
        public void PrintStatement()
        {
            Console.WriteLine($"\n=== Account Statement ===");
            Console.WriteLine($"Account: {AccountNumber}");
            Console.WriteLine($"Owner: {OwnerName}");
            Console.WriteLine($"Balance: {Balance:C}");
            Console.WriteLine($"\nTransaction History:");
            foreach (var transaction in transactionHistory)
            {
                Console.WriteLine(transaction);
            }
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            // Test the BankAccount class
            BankAccount account1 = new BankAccount("Alice", 1000);
            BankAccount account2 = new BankAccount("Bob", 500);
            
            account1.Deposit(200);
            account1.Withdraw(150);
            account1.Transfer(300, account2);
            
            account1.PrintStatement();
            account2.PrintStatement();
        }
    }
}
```

---

## Exercise 2: Product Inventory System (75 minutes)

### Task
Design a product and inventory management system.

### Requirements
```csharp
/*
Create classes:

1. Product class:
   - Properties: Id (readonly), Name, Price (with validation), Stock (private set)
   - Methods: AddStock(quantity), RemoveStock(quantity), GetTotalValue()

2. Inventory class:
   - Dictionary to store products by ID
   - Methods: AddProduct, RemoveProduct, FindProduct, ListAllProducts
   - Method to get total inventory value

3. Implement proper encapsulation and validation
*/
```

### Starter Code
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Exercise02
{
    public class Product
    {
        private decimal price;
        private int stock;
        
        public string Id { get; init; }
        public string Name { get; set; }
        
        public decimal Price
        {
            get => price;
            set
            {
                if (value < 0)
                    throw new ArgumentException("Price cannot be negative");
                price = value;
            }
        }
        
        public int Stock => stock;
        
        public Product(string id, string name, decimal price, int initialStock = 0)
        {
            Id = id;
            Name = name;
            Price = price;  // Uses property setter for validation
            stock = initialStock;
        }
        
        public void AddStock(int quantity)
        {
            if (quantity <= 0)
                throw new ArgumentException("Quantity must be positive");
            stock += quantity;
        }
        
        public bool RemoveStock(int quantity)
        {
            if (quantity <= 0)
                throw new ArgumentException("Quantity must be positive");
            
            if (quantity > stock)
                return false;
            
            stock -= quantity;
            return true;
        }
        
        public decimal GetTotalValue()
        {
            return price * stock;
        }
        
        public override string ToString()
        {
            return $"{Id} | {Name,-20} | Price: {Price:C} | Stock: {Stock} | Value: {GetTotalValue():C}";
        }
    }
    
    public class Inventory
    {
        private Dictionary<string, Product> products = new Dictionary<string, Product>();
        
        public bool AddProduct(Product product)
        {
            if (products.ContainsKey(product.Id))
                return false;
            
            products[product.Id] = product;
            return true;
        }
        
        // TODO: Implement RemoveProduct
        
        // TODO: Implement FindProduct by ID
        
        // TODO: Implement FindProductsByName (partial match)
        
        public List<Product> ListAllProducts()
        {
            return products.Values.OrderBy(p => p.Name).ToList();
        }
        
        public decimal GetTotalInventoryValue()
        {
            return products.Values.Sum(p => p.GetTotalValue());
        }
        
        public void PrintInventoryReport()
        {
            Console.WriteLine("\n=== Inventory Report ===");
            Console.WriteLine($"Total Products: {products.Count}");
            Console.WriteLine($"Total Value: {GetTotalInventoryValue():C}\n");
            
            foreach (var product in ListAllProducts())
            {
                Console.WriteLine(product);
            }
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            Inventory inventory = new Inventory();
            
            // Add products
            inventory.AddProduct(new Product("P001", "Laptop", 999.99m, 10));
            inventory.AddProduct(new Product("P002", "Mouse", 25.50m, 50));
            inventory.AddProduct(new Product("P003", "Keyboard", 75.00m, 30));
            
            inventory.PrintInventoryReport();
            
            // TODO: Add interactive menu for inventory management
        }
    }
}
```

---

## Exercise 3: Temperature Converter with Validation (45 minutes)

### Task
Create a Temperature class with proper encapsulation and validation.

### Requirements
```csharp
/*
Temperature class:
1. Store temperature in Celsius (private field)
2. Properties:
   - Celsius (get/set with validation: >= -273.15)
   - Fahrenheit (computed property)
   - Kelvin (computed property)
3. Constructor accepts temperature and unit (C, F, or K)
4. Methods: ToString() override with all three units
5. Static methods: FromFahrenheit(), FromKelvin()
*/
```

### Implementation
```csharp
using System;

namespace Exercise03
{
    public class Temperature
    {
        private const double AbsoluteZeroCelsius = -273.15;
        private double celsius;
        
        public double Celsius
        {
            get => celsius;
            set
            {
                if (value < AbsoluteZeroCelsius)
                    throw new ArgumentException($"Temperature cannot be below absolute zero ({AbsoluteZeroCelsius}°C)");
                celsius = value;
            }
        }
        
        public double Fahrenheit
        {
            get => (Celsius * 9 / 5) + 32;
            set => Celsius = (value - 32) * 5 / 9;
        }
        
        public double Kelvin
        {
            get => Celsius + 273.15;
            set => Celsius = value - 273.15;
        }
        
        // Constructor
        public Temperature(double value, char unit = 'C')
        {
            switch (char.ToUpper(unit))
            {
                case 'C':
                    Celsius = value;
                    break;
                case 'F':
                    Fahrenheit = value;
                    break;
                case 'K':
                    Kelvin = value;
                    break;
                default:
                    throw new ArgumentException("Unit must be C, F, or K");
            }
        }
        
        // Static factory methods
        public static Temperature FromCelsius(double celsius)
        {
            return new Temperature(celsius, 'C');
        }
        
        public static Temperature FromFahrenheit(double fahrenheit)
        {
            return new Temperature(fahrenheit, 'F');
        }
        
        public static Temperature FromKelvin(double kelvin)
        {
            return new Temperature(kelvin, 'K');
        }
        
        public override string ToString()
        {
            return $"{Celsius:F2}°C = {Fahrenheit:F2}°F = {Kelvin:F2}K";
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            Temperature temp1 = new Temperature(25, 'C');
            Console.WriteLine(temp1);
            
            Temperature temp2 = Temperature.FromFahrenheit(98.6);
            Console.WriteLine($"Body temperature: {temp2}");
            
            Temperature temp3 = Temperature.FromKelvin(300);
            Console.WriteLine(temp3);
            
            // Test validation
            try
            {
                Temperature invalid = new Temperature(-300, 'C');
            }
            catch (ArgumentException ex)
            {
                Console.WriteLine($"Error: {ex.Message}");
            }
        }
    }
}
```

---

## Exercise 4: Static Counter System (45 minutes)

### Task
Demonstrate static members with a tracking system.

### Requirements
```csharp
/*
Create classes that demonstrate static members:

1. User class:
   - Instance properties: Username, UserId
   - Static field: totalUsers (increments with each new user)
   - Static method: GetTotalUsers()
   - Instance field: loginCount
   - Static field: totalLogins (across all users)

2. IdGenerator static class:
   - Generate unique IDs for different entity types
   - Static methods: GenerateUserId(), GenerateProductId(), etc.
*/
```

### Template
```csharp
using System;
using System.Collections.Generic;

namespace Exercise04
{
    public class User
    {
        // Static members (shared across all instances)
        private static int totalUsers = 0;
        private static int totalLogins = 0;
        private static List<string> allUsernames = new List<string>();
        
        // Instance members (each object has its own)
        public string Username { get; init; }
        public string UserId { get; init; }
        private int loginCount = 0;
        private DateTime createdAt;
        
        // Constructor
        public User(string username)
        {
            if (allUsernames.Contains(username))
                throw new ArgumentException("Username already exists");
            
            Username = username;
            UserId = $"U{++totalUsers:D4}";
            createdAt = DateTime.Now;
            allUsernames.Add(username);
        }
        
        // Instance method
        public void Login()
        {
            loginCount++;
            totalLogins++;
            Console.WriteLine($"{Username} logged in (login #{loginCount})");
        }
        
        // Static methods
        public static int GetTotalUsers() => totalUsers;
        public static int GetTotalLogins() => totalLogins;
        
        public static bool IsUsernameTaken(string username)
        {
            return allUsernames.Contains(username);
        }
        
        public override string ToString()
        {
            return $"User: {Username} (ID: {UserId}, Created: {createdAt:yyyy-MM-dd}, Logins: {loginCount})";
        }
    }
    
    // Static utility class
    public static class IdGenerator
    {
        private static int userIdCounter = 0;
        private static int productIdCounter = 0;
        private static int orderIdCounter = 0;
        
        public static string GenerateUserId()
        {
            return $"USR{++userIdCounter:D6}";
        }
        
        public static string GenerateProductId()
        {
            return $"PRD{++productIdCounter:D6}";
        }
        
        public static string GenerateOrderId()
        {
            return $"ORD{++orderIdCounter:D6}";
        }
        
        public static void ResetCounters()
        {
            userIdCounter = 0;
            productIdCounter = 0;
            orderIdCounter = 0;
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine($"Total users: {User.GetTotalUsers()}");
            
            User user1 = new User("alice");
            User user2 = new User("bob");
            User user3 = new User("charlie");
            
            Console.WriteLine($"\nTotal users: {User.GetTotalUsers()}");
            
            user1.Login();
            user1.Login();
            user2.Login();
            user3.Login();
            user1.Login();
            
            Console.WriteLine($"\nTotal logins across all users: {User.GetTotalLogins()}");
            
            Console.WriteLine($"\nUser details:");
            Console.WriteLine(user1);
            Console.WriteLine(user2);
            Console.WriteLine(user3);
            
            // Test IdGenerator
            Console.WriteLine($"\n=== ID Generator ===");
            Console.WriteLine(IdGenerator.GenerateUserId());
            Console.WriteLine(IdGenerator.GenerateUserId());
            Console.WriteLine(IdGenerator.GenerateProductId());
            Console.WriteLine(IdGenerator.GenerateOrderId());
        }
    }
}
```

---

## Exercise 5: Shopping Cart System (90 minutes)

### Task
Build a complete shopping cart with proper OOP design.

### Requirements
```csharp
/*
Create classes:

1. Product: Id, Name, Price, Category
2. CartItem: Product, Quantity, Subtotal (computed)
3. ShoppingCart:
   - Add/Remove items
   - Update quantity
   - Calculate total
   - Apply discount codes
   - Clear cart
4. Proper encapsulation and validation
*/
```

### Expected Features
- Can't add negative quantities
- Can't have more than max quantity per item (e.g., 99)
- Discount codes (percentage or fixed amount)
- Display formatted cart summary

---

## Challenge Exercise 6: Simple Library System (120 minutes)

### Task
Design a library management system with multiple classes.

### Classes Needed
1. **Book**: ISBN, Title, Author, IsAvailable
2. **Member**: MemberId, Name, BorrowedBooks (max 3)
3. **Library**: Collection of books, members, borrowing operations

### Features
- Add/remove books
- Register members
- Borrow/return books
- Check book availability
- List borrowed books by member
- Calculate late fees (after 14 days)
- Search books by title/author

### Bonus
- Track borrowing history
- Implement reservation system
- Statistics (most borrowed books, active members)

---

## Self-Study

### Topics to Research
1. **Record types (C# 9+)** - Immutable reference types
2. **Primary constructors (C# 12)** - Simplified constructor syntax
3. **Required members (C# 11)** - Force initialization of properties

### Example: Modern C# Features
```csharp
// Record type (C# 9)
public record Person(string Name, int Age);

// Primary constructor (C# 12)
public class Product(string name, decimal price)
{
    public string Name => name;
    public decimal Price => price;
}

// Required members (C# 11)
public class User
{
    public required string Username { get; init; }
    public required string Email { get; init; }
}
```

---

**Tomorrow**: Properties deep dive, indexers, and immutable objects
