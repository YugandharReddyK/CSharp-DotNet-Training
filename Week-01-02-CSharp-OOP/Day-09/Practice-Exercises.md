# Day 9: Practice Exercises

## Exercise 1: Covariance and Contravariance (60 minutes)

### Task
Practice variance with realistic scenarios.

### Requirements
```csharp
/*
Create:
1. IReader<out T> - Covariant interface for reading
2. IWriter<in T> - Contravariant interface for writing
3. IRepository<T> - Invariant (both read and write)

Demonstrate variance behavior with inheritance hierarchy
*/
```

### Implementation
```csharp
// TODO: Covariant interface
public interface IReader<out T>
{
    T Read();
    IEnumerable<T> ReadAll();
}

// TODO: Contravariant interface
public interface IWriter<in T>
{
    void Write(T item);
    void WriteAll(IEnumerable<T> items);
}

// Test hierarchy
public class Animal
{
    public string Name { get; set; } = string.Empty;
    public int Age { get; set; }
}

public class Dog : Animal
{
    public string Breed { get; set; } = string.Empty;
}

public class Cat : Animal
{
    public int Lives { get; set; } = 9;
}

// Implementations
public class DogReader : IReader<Dog>
{
    private List<Dog> dogs = new()
    {
        new Dog { Name = "Buddy", Age = 3, Breed = "Golden Retriever" },
        new Dog { Name = "Max", Age = 5, Breed = "German Shepherd" }
    };
    
    public Dog Read() => dogs[0];
    public IEnumerable<Dog> ReadAll() => dogs;
}

public class AnimalWriter : IWriter<Animal>
{
    public void Write(Animal item)
    {
        Console.WriteLine($"Writing animal: {item.Name}");
    }
    
    public void WriteAll(IEnumerable<Animal> items)
    {
        foreach (var item in items)
        {
            Write(item);
        }
    }
}

// Test variance
class Program
{
    static void Main()
    {
        // COVARIANCE TEST
        IReader<Dog> dogReader = new DogReader();
        
        // ✅ Can assign to less derived type
        IReader<Animal> animalReader = dogReader;
        
        Animal animal = animalReader.Read();  // Gets a Dog
        Console.WriteLine($"Read animal: {animal.Name}");
        
        // CONTRAVARIANCE TEST
        IWriter<Animal> animalWriter = new AnimalWriter();
        
        // ✅ Can assign to more derived type
        IWriter<Dog> dogWriter = animalWriter;
        
        dogWriter.Write(new Dog { Name = "Rex", Age = 4 });
        
        // TODO: Test with Cat, demonstrate flexibility
    }
}
```

---

## Exercise 2: Generic Event System (90 minutes)

### Task
Build a flexible event system using generic delegates.

### Requirements
```csharp
/*
Create:
1. Event<TEventArgs> - Generic event class
2. EventBus - Publish/subscribe pattern
3. Multiple event types

Events:
- UserLoggedInEvent (Username, Timestamp)
- OrderPlacedEvent (OrderId, Total, CustomerId)
- EmailSentEvent (To, Subject, Success)
*/
```

### Template
```csharp
// TODO: Generic event arguments base
public abstract class EventArgs
{
    public DateTime Timestamp { get; } = DateTime.Now;
    public string EventId { get; } = Guid.NewGuid().ToString();
}

// TODO: Specific event types
public class UserLoggedInEventArgs : EventArgs
{
    public required string Username { get; init; }
    public string IpAddress { get; init; } = string.Empty;
}

public class OrderPlacedEventArgs : EventArgs
{
    public required int OrderId { get; init; }
    public required decimal Total { get; init; }
    public required string CustomerId { get; init; }
}

// TODO: Generic event bus
public class EventBus
{
    private readonly Dictionary<Type, List<Delegate>> subscribers = new();
    
    public void Subscribe<TEventArgs>(Action<TEventArgs> handler)
        where TEventArgs : EventArgs
    {
        Type eventType = typeof(TEventArgs);
        
        if (!subscribers.ContainsKey(eventType))
        {
            subscribers[eventType] = new List<Delegate>();
        }
        
        subscribers[eventType].Add(handler);
        Console.WriteLine($"Subscribed to {eventType.Name}");
    }
    
    public void Unsubscribe<TEventArgs>(Action<TEventArgs> handler)
        where TEventArgs : EventArgs
    {
        Type eventType = typeof(TEventArgs);
        
        if (subscribers.ContainsKey(eventType))
        {
            subscribers[eventType].Remove(handler);
        }
    }
    
    public void Publish<TEventArgs>(TEventArgs eventArgs)
        where TEventArgs : EventArgs
    {
        Type eventType = typeof(TEventArgs);
        
        if (!subscribers.ContainsKey(eventType))
        {
            Console.WriteLine($"No subscribers for {eventType.Name}");
            return;
        }
        
        Console.WriteLine($"\nPublishing {eventType.Name}...");
        
        foreach (Delegate handler in subscribers[eventType])
        {
            handler.DynamicInvoke(eventArgs);
        }
    }
}

// TODO: Subscribers/Handlers
public class Logger
{
    public void OnUserLoggedIn(UserLoggedInEventArgs e)
    {
        Console.WriteLine($"[LOG] User {e.Username} logged in at {e.Timestamp}");
    }
    
    public void OnOrderPlaced(OrderPlacedEventArgs e)
    {
        Console.WriteLine($"[LOG] Order {e.OrderId} placed: {e.Total:C}");
    }
}

public class EmailService
{
    public void OnUserLoggedIn(UserLoggedInEventArgs e)
    {
        Console.WriteLine($"[EMAIL] Sending welcome email to {e.Username}");
    }
    
    public void OnOrderPlaced(OrderPlacedEventArgs e)
    {
        Console.WriteLine($"[EMAIL] Sending order confirmation for #{e.OrderId}");
    }
}

// Test
EventBus bus = new();
Logger logger = new();
EmailService emailService = new();

// Subscribe to events
bus.Subscribe<UserLoggedInEventArgs>(logger.OnUserLoggedIn);
bus.Subscribe<UserLoggedInEventArgs>(emailService.OnUserLoggedIn);
bus.Subscribe<OrderPlacedEventArgs>(logger.OnOrderPlaced);
bus.Subscribe<OrderPlacedEventArgs>(emailService.OnOrderPlaced);

// Publish events
bus.Publish(new UserLoggedInEventArgs { Username = "alice", IpAddress = "192.168.1.1" });
bus.Publish(new OrderPlacedEventArgs { OrderId = 123, Total = 99.99m, CustomerId = "C001" });
```

---

## Exercise 3: Generic Validator Framework (120 minutes)

### Task
Create a flexible validation framework using generics and delegates.

### Requirements
```csharp
/*
Components:
1. IValidator<T> - Generic validator interface
2. ValidationResult - Result with errors
3. Validator<T> - Configurable validator
4. Built-in validators: Required, Range, Email, Custom

Features:
- Fluent API for rules
- Multiple validation rules
- Custom error messages
*/
```

### Starter Code
```csharp
public class ValidationResult
{
    public bool IsValid => !Errors.Any();
    public List<string> Errors { get; } = new();
    
    public void AddError(string error)
    {
        Errors.Add(error);
    }
}

public interface IValidator<T>
{
    ValidationResult Validate(T instance);
}

// TODO: Implement Validator<T>
public class Validator<T> : IValidator<T>
{
    private readonly List<(Func<T, bool> rule, string errorMessage)> rules = new();
    
    public Validator<T> AddRule(Func<T, bool> rule, string errorMessage)
    {
        rules.Add((rule, errorMessage));
        return this;
    }
    
    public Validator<T> Required(Func<T, string?> property, string fieldName)
    {
        return AddRule(
            obj => !string.IsNullOrWhiteSpace(property(obj)),
            $"{fieldName} is required"
        );
    }
    
    public Validator<T> Range(Func<T, int> property, int min, int max, string fieldName)
    {
        return AddRule(
            obj =>
            {
                int value = property(obj);
                return value >= min && value <= max;
            },
            $"{fieldName} must be between {min} and {max}"
        );
    }
    
    public Validator<T> Email(Func<T, string> property, string fieldName)
    {
        return AddRule(
            obj =>
            {
                string email = property(obj);
                return email.Contains('@') && email.Contains('.');
            },
            $"{fieldName} must be a valid email"
        );
    }
    
    public ValidationResult Validate(T instance)
    {
        ValidationResult result = new();
        
        foreach (var (rule, errorMessage) in rules)
        {
            if (!rule(instance))
            {
                result.AddError(errorMessage);
            }
        }
        
        return result;
    }
}

// TODO: Test models
public class User
{
    public string Username { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public int Age { get; set; }
    public string Password { get; set; } = string.Empty;
}

// Test
Validator<User> userValidator = new Validator<User>()
    .Required(u => u.Username, "Username")
    .Required(u => u.Email, "Email")
    .Email(u => u.Email, "Email")
    .Range(u => u.Age, 18, 120, "Age")
    .AddRule(u => u.Password.Length >= 8, "Password must be at least 8 characters");

User user = new()
{
    Username = "",
    Email = "invalid-email",
    Age = 15,
    Password = "123"
};

ValidationResult result = userValidator.Validate(user);

if (!result.IsValid)
{
    Console.WriteLine("Validation failed:");
    foreach (string error in result.Errors)
    {
        Console.WriteLine($"- {error}");
    }
}
```

---

## Exercise 4: Generic Pipeline Pattern (90 minutes)

### Task
Build a data processing pipeline using generics.

### Requirements
```csharp
/*
Create:
1. IPipelineStep<TIn, TOut> - Transform data
2. Pipeline<T> - Chain steps together
3. Multiple pipeline steps

Example pipeline:
Input (string) -> Parse -> Validate -> Transform -> Output
*/
```

### Template
```csharp
// TODO: Pipeline step interface
public interface IPipelineStep<TIn, TOut>
{
    TOut Process(TIn input);
}

// TODO: Pipeline class
public class Pipeline<T>
{
    private Func<T, T> pipeline = input => input;
    
    public Pipeline<T> AddStep(Func<T, T> step)
    {
        Func<T, T> currentPipeline = pipeline;
        pipeline = input => step(currentPipeline(input));
        return this;
    }
    
    public T Execute(T input)
    {
        return pipeline(input);
    }
}

// TODO: Generic pipeline with type transformation
public class TransformPipeline
{
    // Start pipeline with initial type
    public static PipelineBuilder<TInput> Create<TInput>(TInput input)
    {
        return new PipelineBuilder<TInput>(input);
    }
}

public class PipelineBuilder<T>
{
    private T current;
    
    public PipelineBuilder(T initial)
    {
        current = initial;
    }
    
    public PipelineBuilder<TNext> Then<TNext>(Func<T, TNext> transform)
    {
        TNext next = transform(current);
        return new PipelineBuilder<TNext>(next);
    }
    
    public T GetResult() => current;
}

// Test
string csvData = "John,30,john@example.com";

var result = TransformPipeline.Create(csvData)
    .Then(csv => csv.Split(','))              // string -> string[]
    .Then(parts => new
    {
        Name = parts[0],
        Age = int.Parse(parts[1]),
        Email = parts[2]
    })                                         // string[] -> anonymous
    .Then(user => $"User: {user.Name}, Age: {user.Age}")  // anonymous -> string
    .GetResult();

Console.WriteLine(result);
```

---

## Exercise 5: Generic Result Pattern (60 minutes)

### Task
Implement Result<T> pattern for error handling.

### Requirements
```csharp
/*
Create:
1. Result<T> - Success or Failure
2. Extension methods for Result<T>
3. Railway-oriented programming style

Features:
- Success/Failure states
- Error messages
- Map, Bind, Match operations
*/
```

### Implementation
```csharp
public class Result<T>
{
    public T? Value { get; }
    public string Error { get; }
    public bool IsSuccess { get; }
    public bool IsFailure => !IsSuccess;
    
    private Result(T value)
    {
        Value = value;
        Error = string.Empty;
        IsSuccess = true;
    }
    
    private Result(string error)
    {
        Value = default;
        Error = error;
        IsSuccess = false;
    }
    
    public static Result<T> Success(T value) => new(value);
    public static Result<T> Failure(string error) => new(error);
    
    // TODO: Implement Map
    public Result<TOutput> Map<TOutput>(Func<T, TOutput> transform)
    {
        return IsSuccess
            ? Result<TOutput>.Success(transform(Value!))
            : Result<TOutput>.Failure(Error);
    }
    
    // TODO: Implement Bind (flatMap)
    public Result<TOutput> Bind<TOutput>(Func<T, Result<TOutput>> transform)
    {
        return IsSuccess
            ? transform(Value!)
            : Result<TOutput>.Failure(Error);
    }
    
    // TODO: Implement Match
    public TOutput Match<TOutput>(
        Func<T, TOutput> onSuccess,
        Func<string, TOutput> onFailure)
    {
        return IsSuccess
            ? onSuccess(Value!)
            : onFailure(Error);
    }
}

// Test
Result<string> ParseInt(string input)
{
    if (int.TryParse(input, out int value))
        return Result<string>.Success(input);
    return Result<string>.Failure("Invalid number");
}

Result<int> ConvertToInt(string input)
{
    if (int.TryParse(input, out int value))
        return Result<int>.Success(value);
    return Result<int>.Failure("Conversion failed");
}

Result<int> MultiplyByTwo(int number)
{
    return Result<int>.Success(number * 2);
}

// Railway-oriented programming
var result = ParseInt("42")
    .Bind(ConvertToInt)
    .Bind(MultiplyByTwo);

string output = result.Match(
    onSuccess: value => $"Success: {value}",
    onFailure: error => $"Error: {error}"
);

Console.WriteLine(output);  // Success: 84
```

---

## Challenge Exercise 6: Generic Fluent Builder (150 minutes)

### Task
Create a flexible fluent builder framework.

### Requirements
```csharp
/*
Build:
1. Generic builder base class
2. Builders for different entities
3. Validation in builders
4. Clone/Copy functionality

Example:
ProductBuilder
    .Create()
    .WithName("Laptop")
    .WithPrice(999.99m)
    .InCategory("Electronics")
    .Build();
*/
```

---

## Self-Study

### Research Topics
1. **Variance in Practice** - Real-world examples
2. **Expression Trees** - Generic expression building
3. **Generic Attributes** - C# 11 feature
4. **Generic Math** - C# 11 static abstract members

### Advanced Reading
- Repository pattern with generics
- Specification pattern
- Builder pattern with fluent API

---

**Tomorrow**: SOLID Principles and design patterns
