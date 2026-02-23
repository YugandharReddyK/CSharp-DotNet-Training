# Day 5: Properties, Indexers & Auto-Properties

## Training Session (1 hour)

### Session Objectives
- Master property syntax variations
- Implement indexers for custom collections
- Use init-only properties for immutable objects
- Understand required properties (C# 11)
- Learn expression-bodied properties

---

## Part 1: Property Deep Dive (20 minutes)

### Full Property Syntax

```csharp
public class Person
{
    // FULL PROPERTY with backing field
    private string _name;
    public string Name
    {
        get
        {
            Console.WriteLine("Getting name");
            return _name;
        }
        set
        {
            if (string.IsNullOrWhiteSpace(value))
                throw new ArgumentException("Name required");
            Console.WriteLine($"Setting name to {value}");
            _name = value;
        }
    }
    
    // EXPRESSION-BODIED PROPERTY (C# 7)
    private string _email;
    public string Email
    {
        get => _email;
        set => _email = value?.ToLower() ?? throw new ArgumentNullException();
    }
    
    // READ-ONLY PROPERTY (computed)
    public string DisplayName => $"{FirstName} {LastName}";
    
    // PROPERTY with different access levels
    public int Age { get; private set; }
    
    // INIT-ONLY PROPERTY (C# 9) - can only be set during initialization
    public string Id { get; init; }
    
    // REQUIRED PROPERTY (C# 11) - must be set during initialization
    public required string Email { get; init; }
}

// Usage
Person person = new Person
{
    Id = "P001",
    Email = "alice@example.com"  // Must be provided (required)
};

// person.Id = "P002";  // ❌ Compile error (init-only)
```

### Property Patterns

```csharp
public class Product
{
    // Lazy initialization
    private List<string>? _tags;
    public List<string> Tags
    {
        get
        {
            if (_tags == null)
                _tags = LoadTagsFromDatabase();
            return _tags;
        }
    }
    
    // Cached property
    private decimal? _totalPrice;
    public decimal TotalPrice
    {
        get
        {
            if (_totalPrice == null)
                _totalPrice = CalculatePrice();
            return _totalPrice.Value;
        }
    }
    
    // Property with notification (change tracking)
    private string _name;
    public string Name
    {
        get => _name;
        set
        {
            if (_name != value)
            {
                _name = value;
                OnPropertyChanged(nameof(Name));
            }
        }
    }
    
    protected virtual void OnPropertyChanged(string propertyName)
    {
        // Notify listeners
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
```

---

## Part 2: Indexers (20 minutes)

### What Are Indexers?

**Indexers** allow objects to be indexed like arrays

```csharp
// Built-in indexer examples
string text = "Hello";
char firstChar = text[0];  // 'H' (string has indexer)

List<int> numbers = new() { 1, 2, 3 };
int first = numbers[0];  // 1 (List<T> has indexer)

Dictionary<string, int> ages = new();
ages["Alice"] = 30;  // Dictionary has indexer
```

### Custom Indexer Implementation

```csharp
public class StudentGrades
{
    private Dictionary<string, int> grades = new();
    
    // INDEXER - allows studentGrades["Math"] syntax
    public int this[string subject]
    {
        get
        {
            if (grades.TryGetValue(subject, out int grade))
                return grade;
            return 0;  // Default grade
        }
        set
        {
            if (value < 0 || value > 100)
                throw new ArgumentException("Grade must be 0-100");
            grades[subject] = value;
        }
    }
    
    // Can have multiple indexers with different parameter types
    public int this[int index]
    {
        get => grades.Values.ElementAt(index);
    }
    
    // Multi-parameter indexer (like 2D array)
    public class Matrix
    {
        private int[,] data;
        
        public int this[int row, int col]
        {
            get => data[row, col];
            set => data[row, col] = value;
        }
    }
}

// Usage
StudentGrades grades = new StudentGrades();
grades["Math"] = 95;      // Uses indexer setter
grades["Science"] = 87;
int mathGrade = grades["Math"];  // Uses indexer getter
Console.WriteLine(mathGrade);  // 95
```

### Practical Indexer Example

```csharp
public class WeekSchedule
{
    private Dictionary<DayOfWeek, string> schedule = new();
    
    public string this[DayOfWeek day]
    {
        get => schedule.TryGetValue(day, out string? activity) ? activity : "Free";
        set => schedule[day] = value;
    }
}

// Usage
WeekSchedule myWeek = new();
myWeek[DayOfWeek.Monday] = "Team Meeting";
myWeek[DayOfWeek.Wednesday] = "Client Presentation";
myWeek[DayOfWeek.Friday] = "Code Review";

Console.WriteLine(myWeek[DayOfWeek.Monday]);  // "Team Meeting"
Console.WriteLine(myWeek[DayOfWeek.Tuesday]); // "Free"
```

---

## Part 3: Immutable Objects (15 minutes)

### Init-Only Properties (C# 9)

```csharp
public class Person
{
    public string FirstName { get; init; }
    public string LastName { get; init; }
    public DateTime BirthDate { get; init; }
    
    // Computed property
    public int Age => DateTime.Now.Year - BirthDate.Year;
}

// Can only set during object initialization
Person person = new Person
{
    FirstName = "Alice",
    LastName = "Smith",
    BirthDate = new DateTime(1990, 5, 15)
};

// person.FirstName = "Bob";  // ❌ Compile error
```

### Record Types (C# 9)

**Records** = Immutable reference types with value-based equality

```csharp
// Record (shorthand for immutable class)
public record Person(string FirstName, string LastName, int Age);

// Equivalent to:
public class Person
{
    public string FirstName { get; init; }
    public string LastName { get; init; }
    public int Age { get; init; }
    
    // Plus: value-based equality, ToString, deconstruction
}

// Usage
Person person1 = new("Alice", "Smith", 30);
Person person2 = new("Alice", "Smith", 30);

Console.WriteLine(person1 == person2);  // true (value equality)
Console.WriteLine(person1);  // Person { FirstName = Alice, LastName = Smith, Age = 30 }

// With-expression (create copy with changes)
Person person3 = person1 with { Age = 31 };
```

### Required Properties (C# 11)

```csharp
public class User
{
    public required string Username { get; init; }
    public required string Email { get; init; }
    public string? PhoneNumber { get; init; }  // Optional
}

// Must provide required properties
User user = new User
{
    Username = "alice123",
    Email = "alice@example.com"
    // PhoneNumber is optional
};

// ❌ Compile error - missing required properties
// User user2 = new User { Username = "bob" };
```

---

## Part 4: Advanced Property Features (5 minutes)

### Property vs Field Performance

```csharp
public class PerformanceExample
{
    // FIELD - direct memory access (fastest)
    public int fieldValue;
    
    // AUTO-PROPERTY - compiler creates hidden field (minimal overhead)
    public int PropertyValue { get; set; }
    
    // FULL PROPERTY - method call overhead
    private int _value;
    public int FullPropertyValue
    {
        get { return _value; }
        set { _value = value; }
    }
}

// Performance: Field ≈ Auto-Property > Full Property
// But: Always prefer properties for public API (encapsulation, future flexibility)
```

### Property Attributes

```csharp
using System.ComponentModel.DataAnnotations;

public class User
{
    [Required]
    [StringLength(50, MinimumLength = 3)]
    public string Username { get; set; }
    
    [EmailAddress]
    public string Email { get; set; }
    
    [Range(18, 120)]
    public int Age { get; set; }
    
    [RegularExpression(@"^\d{10}$")]
    public string PhoneNumber { get; set; }
}
```

---

## Key Takeaways

1. **Auto-properties** for simple get/set
2. **Full properties** when validation or logic needed
3. **init** for immutable objects
4. **required** to enforce initialization
5. **Indexers** for array-like access to custom collections
6. **Records** for immutable data transfer objects
7. Properties provide **encapsulation** and **flexibility**

---

## Common Patterns

```csharp
// DTO (Data Transfer Object) with records
public record ProductDto(int Id, string Name, decimal Price);

// Entity with validation
public class Product
{
    public int Id { get; init; }
    
    private string _name;
    public required string Name
    {
        get => _name;
        init => _name = !string.IsNullOrWhiteSpace(value) 
            ? value 
            : throw new ArgumentException("Name required");
    }
    
    private decimal _price;
    public decimal Price
    {
        get => _price;
        set => _price = value >= 0 
            ? value 
            : throw new ArgumentException("Price must be non-negative");
    }
}

// Configuration with readonly
public class AppConfig
{
    public string ConnectionString { get; init; }
    public int MaxRetries { get; init; }
    public TimeSpan Timeout { get; init; }
}
```

---

## Questions to Ask
1. "When would you use init vs set?"
2. "What's the benefit of indexers?"
3. "When should you use a record vs a class?"

---

## Next Session Preview
Tomorrow: Inheritance, polymorphism, and virtual methods
