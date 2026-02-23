# Day 6: Practice Exercises

## Exercise 1: Employee Management System (90 minutes)

### Task
Create an inheritance hierarchy for different employee types.

### Requirements
```csharp
/*
Base class: Employee
- Properties: Id, Name, Email, JoinDate, BaseSalary
- Methods: GetDetails(), CalculateSalary() [virtual]

Derived classes:
1. PermanentEmployee
   - Properties: Benefits, PensionContribution
   - CalculateSalary: BaseSalary + Benefits
   
2. ContractEmployee
   - Properties: HourlyRate, HoursWorked
   - CalculateSalary: HourlyRate * HoursWorked
   
3. Manager (extends PermanentEmployee)
   - Properties: TeamSize, Bonus
   - CalculateSalary: base.CalculateSalary() + Bonus
*/
```

### Starter Code
```csharp
// Base class
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public DateTime JoinDate { get; set; }
    public decimal BaseSalary { get; set; }
    
    public Employee(string name, string email, decimal baseSalary)
    {
        Name = name;
        Email = email;
        BaseSalary = baseSalary;
        JoinDate = DateTime.Now;
    }
    
    public virtual decimal CalculateSalary()
    {
        return BaseSalary;
    }
    
    public virtual void GetDetails()
    {
        Console.WriteLine($"Employee: {Name}");
        Console.WriteLine($"Email: {Email}");
        Console.WriteLine($"Salary: {CalculateSalary():C}");
    }
}

// TODO: Implement PermanentEmployee
public class PermanentEmployee : Employee
{
    public decimal Benefits { get; set; }
    public decimal PensionContribution { get; set; }
    
    public PermanentEmployee(string name, string email, decimal baseSalary, decimal benefits)
        : base(name, email, baseSalary)
    {
        Benefits = benefits;
    }
    
    // TODO: Override CalculateSalary to include benefits
    
    // TODO: Override GetDetails to include employee type
}

// TODO: Implement ContractEmployee
// TODO: Implement Manager

// Test code
class Program
{
    static void Main()
    {
        List<Employee> employees = new()
        {
            new PermanentEmployee("Alice", "alice@company.com", 5000, 1000),
            new ContractEmployee("Bob", "bob@contractor.com", 50, 160),
            new Manager("Carol", "carol@company.com", 6000, 1200, 10, 2000)
        };
        
        // Print all employee details (polymorphism)
        foreach (var employee in employees)
        {
            employee.GetDetails();
            Console.WriteLine();
        }
        
        // Calculate total payroll
        decimal totalPayroll = employees.Sum(e => e.CalculateSalary());
        Console.WriteLine($"Total Payroll: {totalPayroll:C}");
    }
}
```

---

## Exercise 2: Shape Hierarchy (60 minutes)

### Task
Create a shape inheritance hierarchy with area and perimeter calculations.

### Requirements
```csharp
/*
Base class: Shape
- Properties: Name, Color
- Methods: GetArea() [virtual], GetPerimeter() [virtual], Display()

Shapes:
1. Rectangle: Width, Height
2. Circle: Radius
3. Triangle: Base, Height, Side1, Side2, Side3
4. Square: Side (inherits from Rectangle)
*/
```

### Template
```csharp
public class Shape
{
    public string Name { get; set; }
    public string Color { get; set; }
    
    public Shape(string name, string color)
    {
        Name = name;
        Color = color;
    }
    
    public virtual double GetArea()
    {
        return 0;
    }
    
    public virtual double GetPerimeter()
    {
        return 0;
    }
    
    public void Display()
    {
        Console.WriteLine($"{Name} ({Color})");
        Console.WriteLine($"Area: {GetArea():F2}");
        Console.WriteLine($"Perimeter: {GetPerimeter():F2}");
    }
}

// TODO: Implement Rectangle
public class Rectangle : Shape
{
    public double Width { get; set; }
    public double Height { get; set; }
    
    public Rectangle(double width, double height, string color)
        : base("Rectangle", color)
    {
        Width = width;
        Height = height;
    }
    
    // TODO: Override GetArea and GetPerimeter
}

// TODO: Implement Circle

// TODO: Implement Triangle

// TODO: Implement Square (inherits from Rectangle)
// Should override constructor to take only one 'side' parameter

// Test
List<Shape> shapes = new()
{
    new Rectangle(5, 10, "Blue"),
    new Circle(7, "Red"),
    new Triangle(6, 4, 5, 5, 6, "Green"),
    new Square(4, "Yellow")
};

foreach (var shape in shapes)
{
    shape.Display();
    Console.WriteLine();
}
```

---

## Exercise 3: Vehicle Rental System (120 minutes)

### Task
Build a vehicle rental system with different vehicle types.

### Requirements
```csharp
/*
Base class: Vehicle
- Properties: Id, Brand, Model, Year, DailyRate, IsRented
- Methods: Rent(), Return(), GetRentalCost(days) [virtual]

Vehicle types:
1. Car
   - Properties: NumberOfDoors, FuelType
   - GetRentalCost: DailyRate * days (10% discount if > 7 days)
   
2. Motorcycle
   - Properties: EngineCC
   - GetRentalCost: DailyRate * days (15% discount if > 3 days)
   
3. Truck
   - Properties: LoadCapacity
   - GetRentalCost: DailyRate * days + (LoadCapacity * 0.1 * days)
   
4. ElectricCar (extends Car)
   - Properties: BatteryCapacity, Range
   - GetRentalCost: base cost - 20% (eco-friendly discount)
*/
```

### Implementation
```csharp
public class Vehicle
{
    public int Id { get; set; }
    public string Brand { get; set; } = string.Empty;
    public string Model { get; set; } = string.Empty;
    public int Year { get; set; }
    public decimal DailyRate { get; set; }
    public bool IsRented { get; set; }
    
    public virtual bool Rent()
    {
        if (IsRented)
        {
            Console.WriteLine($"{Brand} {Model} is already rented");
            return false;
        }
        
        IsRented = true;
        Console.WriteLine($"{Brand} {Model} rented successfully");
        return true;
    }
    
    public virtual void Return()
    {
        IsRented = false;
        Console.WriteLine($"{Brand} {Model} returned");
    }
    
    public virtual decimal GetRentalCost(int days)
    {
        return DailyRate * days;
    }
    
    public virtual void DisplayInfo()
    {
        Console.WriteLine($"{Brand} {Model} ({Year})");
        Console.WriteLine($"Daily Rate: {DailyRate:C}");
        Console.WriteLine($"Status: {(IsRented ? "Rented" : "Available")}");
    }
}

// TODO: Implement Car, Motorcycle, Truck, ElectricCar

// Test scenario
class RentalSystem
{
    static void Main()
    {
        List<Vehicle> fleet = new()
        {
            new Car { Brand = "Toyota", Model = "Camry", DailyRate = 50, NumberOfDoors = 4 },
            new Motorcycle { Brand = "Honda", Model = "CBR", DailyRate = 30, EngineCC = 600 },
            new Truck { Brand = "Ford", Model = "F-150", DailyRate = 80, LoadCapacity = 1000 },
            new ElectricCar { Brand = "Tesla", Model = "Model 3", DailyRate = 70, Range = 350 }
        };
        
        // Display all available vehicles
        Console.WriteLine("Available Vehicles:");
        foreach (var vehicle in fleet.Where(v => !v.IsRented))
        {
            vehicle.DisplayInfo();
            Console.WriteLine($"Cost for 10 days: {vehicle.GetRentalCost(10):C}");
            Console.WriteLine();
        }
        
        // Rent a vehicle
        fleet[0].Rent();
        
        // Calculate total revenue for 10-day rentals
        decimal revenue = fleet.Sum(v => v.GetRentalCost(10));
        Console.WriteLine($"Total potential revenue (10 days): {revenue:C}");
    }
}
```

---

## Exercise 4: Bank Account Hierarchy (90 minutes)

### Task
Create a banking system with different account types.

### Requirements
```csharp
/*
Base class: BankAccount
- Properties: AccountNumber, HolderName, Balance
- Methods: Deposit(), Withdraw() [virtual], GetAccountInfo()

Account types:
1. SavingsAccount
   - Properties: InterestRate
   - Withdraw: Cannot withdraw if balance < 100 (minimum balance)
   - Method: CalculateInterest()
   
2. CheckingAccount
   - Properties: OverdraftLimit
   - Withdraw: Can overdraft up to limit (negative balance)
   - Property: AvailableBalance (Balance + OverdraftLimit)
   
3. FixedDepositAccount (extends SavingsAccount)
   - Properties: MaturityDate, PenaltyRate
   - Withdraw: Cannot withdraw before maturity (penalty applies)
*/
```

### Starter Code
```csharp
public class BankAccount
{
    public string AccountNumber { get; set; } = string.Empty;
    public string HolderName { get; set; } = string.Empty;
    protected decimal balance;
    
    public decimal Balance => balance;
    
    public BankAccount(string accountNumber, string holderName, decimal initialBalance)
    {
        AccountNumber = accountNumber;
        HolderName = holderName;
        balance = initialBalance;
    }
    
    public virtual void Deposit(decimal amount)
    {
        if (amount <= 0)
        {
            Console.WriteLine("Deposit amount must be positive");
            return;
        }
        
        balance += amount;
        Console.WriteLine($"Deposited {amount:C}. New balance: {balance:C}");
    }
    
    public virtual bool Withdraw(decimal amount)
    {
        if (amount <= 0)
        {
            Console.WriteLine("Withdrawal amount must be positive");
            return false;
        }
        
        if (amount > balance)
        {
            Console.WriteLine("Insufficient funds");
            return false;
        }
        
        balance -= amount;
        Console.WriteLine($"Withdrawn {amount:C}. New balance: {balance:C}");
        return true;
    }
    
    public virtual void GetAccountInfo()
    {
        Console.WriteLine($"Account: {AccountNumber}");
        Console.WriteLine($"Holder: {HolderName}");
        Console.WriteLine($"Balance: {balance:C}");
    }
}

// TODO: Implement SavingsAccount
// TODO: Implement CheckingAccount
// TODO: Implement FixedDepositAccount

// Test
SavingsAccount savings = new("SAV001", "Alice", 1000, 0.03m);
savings.Withdraw(950);  // Should fail (minimum balance)
savings.CalculateInterest();

CheckingAccount checking = new("CHK001", "Bob", 500, 200);
checking.Withdraw(600);  // Should succeed (overdraft)
Console.WriteLine($"Available: {checking.AvailableBalance:C}");

FixedDepositAccount fd = new("FD001", "Carol", 10000, 0.05m, DateTime.Now.AddMonths(6));
fd.Withdraw(1000);  // Should fail or apply penalty
```

---

## Exercise 5: Protected Access Modifier (45 minutes)

### Task
Understand and practice using protected members.

### Requirements
```csharp
/*
Create a Logger hierarchy:
1. Logger (base)
   - protected: LogLevel, OutputPath
   - protected method: FormatMessage(message)
   - public method: Log(message)
   
2. FileLogger
   - Uses protected members to write to file
   
3. ConsoleLogger
   - Uses protected members to write to console with colors
*/
```

### Template
```csharp
public enum LogLevel
{
    Debug,
    Info,
    Warning,
    Error
}

public class Logger
{
    protected LogLevel minLevel;
    protected string outputPath;
    
    public Logger(LogLevel minLevel)
    {
        this.minLevel = minLevel;
        outputPath = "logs";
    }
    
    protected string FormatMessage(string message, LogLevel level)
    {
        return $"[{DateTime.Now:yyyy-MM-dd HH:mm:ss}] [{level}] {message}";
    }
    
    public virtual void Log(string message, LogLevel level)
    {
        if (level < minLevel)
            return;
        
        Console.WriteLine(FormatMessage(message, level));
    }
}

// TODO: Implement FileLogger
public class FileLogger : Logger
{
    public FileLogger(LogLevel minLevel, string filePath) : base(minLevel)
    {
        // Set outputPath using protected member
    }
    
    public override void Log(string message, LogLevel level)
    {
        // Use protected FormatMessage
        // Write to file
    }
}

// TODO: Implement ConsoleLogger with colors
```

---

## Challenge Exercise 6: Gaming Character System (150 minutes)

### Task
Create a complex RPG character system with multiple inheritance levels.

### Requirements
```csharp
/*
Hierarchy:
1. Character (base)
   - Properties: Name, Level, Health, MaxHealth
   - Methods: TakeDamage(), Heal(), LevelUp() [virtual]
   
2. PlayableCharacter : Character
   - Properties: Experience, ExperienceToNextLevel
   - Methods: GainExperience()
   
3. Warrior : PlayableCharacter
   - Properties: Strength, Armor
   - Methods: Attack(), Defend()
   - LevelUp: Increases Strength and Armor
   
4. Mage : PlayableCharacter
   - Properties: Mana, MaxMana, SpellPower
   - Methods: CastSpell(), RestoreMana()
   - LevelUp: Increases Mana and SpellPower
   
5. Paladin : Warrior
   - Properties: Faith (combines melee and healing)
   - Methods: HolyStrike(), Heal()
   - LevelUp: Increases Strength, Armor, and Faith

Features:
- Implement a battle system
- Character progression
- Polymorphic character collection
*/
```

### Expected Output
```
Game start with 3 characters
Display all character stats
Simulate battle
Characters gain experience
Level up (polymorphic)
Display updated stats
```

---

## Self-Study

### Research Topics
1. **Liskov Substitution Principle** - When inheritance is appropriate
2. **Composition vs Inheritance** - "Has-a" vs "Is-a"
3. **C# sealed keyword** - When and why to use
4. **Covariance and Contravariance** - Return types in overrides

### Reading
- Read about Template Method pattern
- Explore Factory pattern with inheritance
- Study Strategy pattern as alternative to inheritance

---

**Tomorrow**: Abstract classes, interfaces, and composition patterns
