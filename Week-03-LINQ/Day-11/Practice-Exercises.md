# Day 11: Practice Exercises

## Exercise 1: Lambda Expression Practice (45 minutes)

### Task
Practice writing lambda expressions for various scenarios.

### Requirements
```csharp
/*
Create utility class with methods that accept lambdas:
1. Filter<T>(List<T> items, Predicate<T> predicate)
2. Transform<T, R>(List<T> items, Func<T, R> transformer)
3. ForEach<T>(List<T> items, Action<T> action)
4. FindFirst<T>(List<T> items, Predicate<T> predicate)
5. Aggregate<T, R>(List<T> items, R seed, Func<R, T, R> accumulator)
*/
```

### Template
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Exercise01
{
    public static class FunctionalUtils
    {
        public static List<T> Filter<T>(List<T> items, Predicate<T> predicate)
        {
            List<T> result = new();
            foreach (T item in items)
            {
                if (predicate(item))
                    result.Add(item);
            }
            return result;
        }
        
        // TODO: Implement Transform
        public static List<R> Transform<T, R>(List<T> items, Func<T, R> transformer)
        {
            // Apply transformer to each item
            return new List<R>();
        }
        
        // TODO: Implement ForEach
        public static void ForEach<T>(List<T> items, Action<T> action)
        {
            // Execute action for each item
        }
        
        // TODO: Implement FindFirst
        public static T? FindFirst<T>(List<T> items, Predicate<T> predicate)
        {
            // Return first item matching predicate or default
            return default;
        }
        
        // TODO: Implement Aggregate (like fold/reduce)
        public static R Aggregate<T, R>(List<T> items, R seed, Func<R, T, R> accumulator)
        {
            // Accumulate result starting from seed
            return seed;
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            List<int> numbers = new() { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
            
            // Filter even numbers
            List<int> evens = FunctionalUtils.Filter(numbers, n => n % 2 == 0);
            Console.WriteLine("Evens: " + string.Join(", ", evens));
            
            // Transform: square each number
            List<int> squares = FunctionalUtils.Transform(numbers, n => n * n);
            Console.WriteLine("Squares: " + string.Join(", ", squares));
            
            // ForEach: print each number
            Console.Write("Numbers: ");
            FunctionalUtils.ForEach(numbers, n => Console.Write($"{n} "));
            Console.WriteLine();
            
            // FindFirst: first number > 5
            int? first = FunctionalUtils.FindFirst(numbers, n => n > 5);
            Console.WriteLine($"First > 5: {first}");
            
            // Aggregate: sum all numbers
            int sum = FunctionalUtils.Aggregate(numbers, 0, (acc, n) => acc + n);
            Console.WriteLine($"Sum: {sum}");
            
            // TODO: Test with strings
            List<string> words = new() { "apple", "banana", "cherry", "date" };
            
            // Filter words longer than 5 characters
            // Transform to uppercase
            // Find first word starting with 'c'
        }
    }
}
```

---

## Exercise 2: Custom Delegate Types (60 minutes)

### Task
Create a calculator with custom delegates and operation history.

### Requirements
```csharp
/*
1. Define delegate types for calculator operations
2. Store operation history with delegates
3. Implement undo functionality
4. Support chaining operations
5. Add custom operations dynamically
*/
```

### Implementation
```csharp
using System;
using System.Collections.Generic;

namespace Exercise02
{
    // Custom delegate types
    public delegate double MathOperation(double a, double b);
    public delegate double UnaryOperation(double value);
    
    public class Calculator
    {
        private double currentValue = 0;
        private Stack<double> history = new();
        private Dictionary<string, MathOperation> operations = new();
        
        public double CurrentValue => currentValue;
        
        public Calculator()
        {
            // Register default operations
            RegisterOperation("add", (a, b) => a + b);
            RegisterOperation("subtract", (a, b) => a - b);
            RegisterOperation("multiply", (a, b) => a * b);
            RegisterOperation("divide", (a, b) => b != 0 ? a / b : throw new DivideByZeroException());
        }
        
        public void RegisterOperation(string name, MathOperation operation)
        {
            operations[name.ToLower()] = operation;
        }
        
        public void Set(double value)
        {
            history.Push(currentValue);
            currentValue = value;
        }
        
        public void Execute(string operationName, double operand)
        {
            if (!operations.TryGetValue(operationName.ToLower(), out MathOperation? operation))
                throw new ArgumentException($"Unknown operation: {operationName}");
            
            history.Push(currentValue);
            currentValue = operation(currentValue, operand);
            Console.WriteLine($"{operationName}({operand}) = {currentValue}");
        }
        
        // TODO: Implement Undo
        public void Undo()
        {
            if (history.Count > 0)
            {
                // Restore previous value
            }
        }
        
        // TODO: Implement Apply for unary operations
        public void Apply(UnaryOperation operation)
        {
            history.Push(currentValue);
            currentValue = operation(currentValue);
        }
        
        // Fluent interface with lambda
        public Calculator Chain(Func<double, double> operation)
        {
            history.Push(currentValue);
            currentValue = operation(currentValue);
            return this;  // Return self for chaining
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            Calculator calc = new Calculator();
            
            calc.Set(10);
            calc.Execute("add", 5);       // 15
            calc.Execute("multiply", 2);  // 30
            calc.Execute("subtract", 10); // 20
            
            Console.WriteLine($"Current: {calc.CurrentValue}");
            
            calc.Undo();
            Console.WriteLine($"After undo: {calc.CurrentValue}");
            
            // Register custom operation
            calc.RegisterOperation("power", Math.Pow);
            calc.Execute("power", 2);  // Square
            
            // Unary operations
            calc.Apply(Math.Sqrt);
            Console.WriteLine($"After sqrt: {calc.CurrentValue}");
            
            // Chaining
            calc.Set(10)
                .Chain(x => x * 2)
                .Chain(x => x + 5)
                .Chain(Math.Sqrt);
            
            Console.WriteLine($"After chaining: {calc.CurrentValue}");
        }
    }
}
```

---

## Exercise 3: Event System with Delegates (75 minutes)

### Task
Build an event-driven system for a simple game.

### Requirements
```csharp
/*
Create:
1. Game class with events (PlayerMoved, ItemCollected, EnemyDefeated)
2. Subscribe multiple handlers to events
3. Use custom EventArgs
4. Implement event filters (only fire for certain conditions)
5. Unsubscribe handlers
*/
```

### Starter Code
```csharp
using System;
using System.Collections.Generic;

namespace Exercise03
{
    // Custom EventArgs
    public class PlayerMovedEventArgs : EventArgs
    {
        public int X { get; init; }
        public int Y { get; init; }
        public DateTime Timestamp { get; init; }
    }
    
    public class ItemCollectedEventArgs : EventArgs
    {
        public string ItemName { get; init; }
        public int Points { get; init; }
    }
    
    public class Game
    {
        // Define events
        public event EventHandler<PlayerMovedEventArgs>? PlayerMoved;
        public event EventHandler<ItemCollectedEventArgs>? ItemCollected;
        public event EventHandler? GameOver;
        
        private int playerX = 0;
        private int playerY = 0;
        private int score = 0;
        
        public int Score => score;
        
        public void MovePlayer(int deltaX, int deltaY)
        {
            playerX += deltaX;
            playerY += deltaY;
            
            // Raise event
            PlayerMoved?.Invoke(this, new PlayerMovedEventArgs
            {
                X = playerX,
                Y = playerY,
                Timestamp = DateTime.Now
            });
        }
        
        public void CollectItem(string itemName, int points)
        {
            score += points;
            
            // TODO: Raise ItemCollected event
            ItemCollected?.Invoke(this, new ItemCollectedEventArgs
            {
                ItemName = itemName,
                Points = points
            });
            
            if (score >= 100)
            {
                // TODO: Raise GameOver event
            }
        }
    }
    
    // Event handlers
    public class GameLogger
    {
        public void OnPlayerMoved(object? sender, PlayerMovedEventArgs e)
        {
            Console.WriteLine($"[{e.Timestamp:HH:mm:ss}] Player moved to ({e.X}, {e.Y})");
        }
        
        public void OnItemCollected(object? sender, ItemCollectedEventArgs e)
        {
            Console.WriteLine($"Collected {e.ItemName} (+{e.Points} points)");
        }
    }
    
    public class ScoreTracker
    {
        public void OnItemCollected(object? sender, ItemCollectedEventArgs e)
        {
            if (sender is Game game)
            {
                Console.WriteLine($"Total score: {game.Score}");
            }
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            Game game = new Game();
            GameLogger logger = new GameLogger();
            ScoreTracker tracker = new ScoreTracker();
            
            // Subscribe to events
            game.PlayerMoved += logger.OnPlayerMoved;
            game.ItemCollected += logger.OnItemCollected;
            game.ItemCollected += tracker.OnItemCollected;
            
            // Subscribe with lambda
            game.PlayerMoved += (sender, e) =>
            {
                if (e.X > 10 || e.Y > 10)
                    Console.WriteLine("Warning: Player is far from origin!");
            };
            
            // Play game
            game.MovePlayer(5, 3);
            game.CollectItem("Coin", 10);
            game.MovePlayer(2, -1);
            game.CollectItem("Gem", 25);
            game.MovePlayer(15, 15);
            
            // TODO: Unsubscribe and test
        }
    }
}
```

---

## Exercise 4: Closure Practice (60 minutes)

### Task
Demonstrate closures with practical examples.

### Requirements
```csharp
/*
Create functions that demonstrate closures:
1. Counter factory - creates independent counters
2. Filter builder - builds composite predicates
3. Caching function - memoization
4. Rate limiter - limits function calls
*/
```

### Template
```csharp
using System;
using System.Collections.Generic;

namespace Exercise04
{
    public static class ClosureExamples
    {
        // Counter factory
        public static Func<int> CreateCounter(int start = 0)
        {
            int count = start;
            return () => ++count;  // Closure captures 'count'
        }
        
        // TODO: Multiplier factory
        public static Func<int, int> CreateMultiplier(int factor)
        {
            // Return function that multiplies by factor
            return null;
        }
        
        // Filter builder
        public static Func<T, bool> And<T>(Func<T, bool> predicate1, Func<T, bool> predicate2)
        {
            return item => predicate1(item) && predicate2(item);
        }
        
        public static Func<T, bool> Or<T>(Func<T, bool> predicate1, Func<T, bool> predicate2)
        {
            return item => predicate1(item) || predicate2(item);
        }
        
        // TODO: Implement Caching/Memoization
        public static Func<T, R> Memoize<T, R>(Func<T, R> func) where T : notnull
        {
            Dictionary<T, R> cache = new();
            
            return arg =>
            {
                // Check cache first, compute if not found
                if (cache.TryGetValue(arg, out R? result))
                {
                    Console.WriteLine($"Cache hit for {arg}");
                    return result;
                }
                
                Console.WriteLine($"Computing for {arg}");
                result = func(arg);
                cache[arg] = result;
                return result;
            };
        }
        
        // TODO: Rate limiter
        public static Func<T> RateLimit<T>(Func<T> func, TimeSpan interval)
        {
            DateTime lastCall = DateTime.MinValue;
            T? lastResult = default;
            
            return () =>
            {
                // Only execute if enough time has passed
                // Otherwise return cached result
                return default!;
            };
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            // Counter example
            var counter1 = ClosureExamples.CreateCounter();
            var counter2 = ClosureExamples.CreateCounter(100);
            
            Console.WriteLine("Counter 1:");
            Console.WriteLine(counter1());  // 1
            Console.WriteLine(counter1());  // 2
            Console.WriteLine(counter1());  // 3
            
            Console.WriteLine("\nCounter 2:");
            Console.WriteLine(counter2());  // 101
            Console.WriteLine(counter2());  // 102
            
            // Multiplier
            var double = ClosureExamples.CreateMultiplier(2);
            var triple = ClosureExamples.CreateMultiplier(3);
            
            Console.WriteLine($"\nDouble 5: {double(5)}");
            Console.WriteLine($"Triple 5: {triple(5)}");
            
            // Filter composition
            Func<int, bool> isEven = n => n % 2 == 0;
            Func<int, bool> isPositive = n => n > 0;
            Func<int, bool> isLarge = n => n > 10;
            
            var positiveEvens = ClosureExamples.And(isEven, isPositive);
            var largeOrEven = ClosureExamples.Or(isLarge, isEven);
            
            Console.WriteLine($"\n5 is positive even: {positiveEvens(5)}");
            Console.WriteLine($"4 is positive even: {positiveEvens(4)}");
            
            // Memoization
            Func<int, int> expensiveCalculation = n =>
            {
                System.Threading.Thread.Sleep(1000);  // Simulate slow operation
                return n * n;
            };
            
            var memoized = ClosureExamples.Memoize(expensiveCalculation);
            
            Console.WriteLine("\nMemoization test:");
            Console.WriteLine(memoized(5));  // Slow (computes)
            Console.WriteLine(memoized(5));  // Fast (cached)
            Console.WriteLine(memoized(6));  // Slow (computes)
        }
    }
}
```

---

## Exercise 5: Expression Trees (Advanced - 90 minutes)

### Task
Work with expression trees to build dynamic queries.

### Requirements
```csharp
/*
1. Create expression trees programmatically
2. Compile and execute expressions
3. Build dynamic predicates for filtering
4. Combine expressions
5. Inspect expression structure
*/
```

### Starter Code
```csharp
using System;
using System.Linq;
using System.Linq.Expressions;
using System.Collections.Generic;

namespace Exercise05
{
    public class Product
    {
        public int Id { get; set; }
        public string Name { get; set; } = "";
        public decimal Price { get; set; }
        public string Category { get; set; } = "";
    }
    
    public static class ExpressionBuilder
    {
        // Build predicate: product => product.Price > minPrice
        public static Expression<Func<Product, bool>> BuildPriceFilter(decimal minPrice)
        {
            // Parameter: product
            ParameterExpression param = Expression.Parameter(typeof(Product), "product");
            
            // Property access: product.Price
            MemberExpression property = Expression.Property(param, "Price");
            
            // Constant: minPrice
            ConstantExpression constant = Expression.Constant(minPrice);
            
            // Comparison: product.Price > minPrice
            BinaryExpression comparison = Expression.GreaterThan(property, constant);
            
            // Lambda: product => product.Price > minPrice
            return Expression.Lambda<Func<Product, bool>>(comparison, param);
        }
        
        // TODO: Build category filter
        public static Expression<Func<Product, bool>> BuildCategoryFilter(string category)
        {
            // product => product.Category == category
            return null!;
        }
        
        // TODO: Combine expressions with AND
        public static Expression<Func<T, bool>> And<T>(
            Expression<Func<T, bool>> expr1,
            Expression<Func<T, bool>> expr2)
        {
            // Combine two expressions with &&
            return null!;
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            List<Product> products = new()
            {
                new Product { Id = 1, Name = "Laptop", Price = 999, Category = "Electronics" },
                new Product { Id = 2, Name = "Mouse", Price = 25, Category = "Electronics" },
                new Product { Id = 3, Name = "Desk", Price = 300, Category = "Furniture" },
                new Product { Id = 4, Name = "Chair", Price = 150, Category = "Furniture" },
            };
            
            // Build expression
            var priceFilter = ExpressionBuilder.BuildPriceFilter(100);
            
            // Compile and use
            Func<Product, bool> compiledFilter = priceFilter.Compile();
            var expensiveProducts = products.Where(compiledFilter).ToList();
            
            Console.WriteLine("Products over $100:");
            foreach (var product in expensiveProducts)
            {
                Console.WriteLine($"{product.Name}: ${product.Price}");
            }
            
            // Inspect expression
            Console.WriteLine($"\nExpression: {priceFilter}");
            
            // TODO: Build category filter
            // TODO: Combine filters with AND
            // TODO: Test with LINQ queries
        }
    }
}
```

---

## Challenge Exercise 6: Custom LINQ Operators (120 minutes)

### Task
Implement custom LINQ-like extension methods.

### Requirements
- Implement: Batch, Window, TakeUntil, DistinctBy
- Use delegates and lambdas
- Make them generic
- Support method chaining
- Test with various data types

---

## Self-Study

### Topics to Research
1. **Covariance and contravariance** in delegates
2. **Multicast delegates** - Multiple subscribers
3. **Anonymous methods** vs lambdas
4. **Local functions** - Functions inside functions

### Practice
```csharp
// Multicast delegates
Action multiAction = () => Console.WriteLine("First");
multiAction += () => Console.WriteLine("Second");
multiAction();  // Calls both

// Local functions
int Factorial(int n)
{
    return CalculateFactorial(n);
    
    int CalculateFactorial(int num)
    {
        return num <= 1 ? 1 : num * CalculateFactorial(num - 1);
    }
}
```

---

**Tomorrow**: LINQ fundamentals - Where, Select, OrderBy, and more
