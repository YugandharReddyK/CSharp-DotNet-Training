# Day 11: Lambda Expressions & Delegates

## Training Session (1 hour)

### Session Objectives
- Understand delegates as type-safe function pointers
- Master lambda expression syntax
- Use Func, Action, and Predicate delegates
- Understand closures and variable capture
- Learn expression trees basics

---

## Part 1: Delegates (15 minutes)

### What Are Delegates?

**Delegates** = Type-safe function pointers (like function types in Python, functional interfaces in Java)

```csharp
// Define a delegate type (function signature)
public delegate int MathOperation(int a, int b);

// Methods that match the signature
public int Add(int a, int b) => a + b;
public int Multiply(int a, int b) => a * b;

// Use the delegate
MathOperation operation = Add;
int result = operation(5, 3);  // 8

operation = Multiply;
result = operation(5, 3);  // 15

// Pass delegate as parameter (callback pattern)
public void Calculate(int x, int y, MathOperation op)
{
    int result = op(x, y);
    Console.WriteLine($"Result: {result}");
}

Calculate(10, 5, Add);       // Result: 15
Calculate(10, 5, Multiply);  // Result: 50
```

### Built-in Delegates: Func, Action, Predicate

**Most common way to use delegates (no need to declare custom delegates)**

```csharp
// FUNC<T, TResult> - Takes parameters, returns value
Func<int, int, int> add = (a, b) => a + b;
Func<string, int> getLength = s => s.Length;
Func<int, bool> isEven = num => num % 2 == 0;

int sum = add(3, 4);                // 7
int length = getLength("Hello");    // 5
bool even = isEven(6);              // true

// ACTION<T> - Takes parameters, returns void
Action<string> print = message => Console.WriteLine(message);
Action<int, int> printSum = (a, b) => Console.WriteLine(a + b);

print("Hello");       // Hello
printSum(3, 4);       // 7

// PREDICATE<T> - Takes T, returns bool (used for filtering)
Predicate<int> isPositive = num => num > 0;

bool result = isPositive(5);  // true
```

**Comparison with Python/Java:**

```python
# Python
add = lambda a, b: a + b
is_even = lambda num: num % 2 == 0
numbers = list(filter(lambda x: x > 0, data))
```

```java
// Java
Function<String, Integer> getLength = s -> s.length();
Predicate<Integer> isEven = num -> num % 2 == 0;
Consumer<String> print = System.out::println;
```

---

## Part 2: Lambda Expressions (20 minutes)

### Lambda Syntax Variations

```csharp
// BASIC SYNTAX: (parameters) => expression

// No parameters
Func<int> getRandom = () => Random.Shared.Next();

// One parameter (parentheses optional)
Func<int, int> square = x => x * x;
Func<int, int> square2 = (x) => x * x;  // Same thing

// Multiple parameters
Func<int, int, int> add = (a, b) => a + b;

// Statement body (use braces for multiple statements)
Func<int, int> factorial = n =>
{
    int result = 1;
    for (int i = 2; i <= n; i++)
        result *= i;
    return result;  // Explicit return required with braces
};

// Discard parameters (when you don't use them)
Action<string> ignoreParam = _ => Console.WriteLine("Ignored");

// Type inference (compiler infers types)
Func<int, int, int> multiply = (a, b) => a * b;

// Explicit types (sometimes needed for clarity or overload resolution)
Func<int, int, int> divide = (int a, int b) => a / b;
```

### Lambda as Method Parameters

```csharp
List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

// LINQ methods accept delegates (lambdas)
List<int> evens = numbers.Where(n => n % 2 == 0).ToList();
List<int> doubled = numbers.Select(n => n * 2).ToList();
int sum = numbers.Sum(n => n);

// Method that accepts lambda
public List<T> Filter<T>(List<T> items, Func<T, bool> predicate)
{
    List<T> result = new List<T>();
    foreach (T item in items)
    {
        if (predicate(item))
            result.Add(item);
    }
    return result;
}

// Usage
List<int> positive = Filter(numbers, n => n > 0);
List<string> longWords = Filter(words, w => w.Length > 5);
```

### Method Groups (Shorthand)

```csharp
// Instead of lambda, use method name directly
List<string> words = new List<string> { "apple", "banana", "cherry" };

// Using lambda
List<int> lengths = words.Select(w => w.Length).ToList();

// Using method group (shorter when just calling a method)
List<int> lengths2 = words.Select(string.Length).ToList();  // ❌ Doesn't work
// Actually you still need lambda for instance methods

// Static methods work
List<string> upperWords = words.Select(w => w.ToUpper()).ToList();

// For static methods
double[] numbers = { 1.5, 2.3, 3.7 };
int[] rounded = numbers.Select(Math.Round).ToList();  // ❌ Type mismatch

// Method group works well with delegates
Action<string> print = Console.WriteLine;  // Method group
print("Hello");
```

---

## Part 3: Closures & Variable Capture (15 minutes)

### Closures

**Lambda captures variables from enclosing scope**

```csharp
int multiplier = 5;

Func<int, int> multiplyBy = x => x * multiplier;  // Captures 'multiplier'

Console.WriteLine(multiplyBy(3));  // 15

multiplier = 10;  // Change outer variable
Console.WriteLine(multiplyBy(3));  // 30 (lambda sees the change!)

// Closure in loops (GOTCHA!)
List<Func<int>> functions = new List<Func<int>>();

for (int i = 0; i < 3; i++)
{
    functions.Add(() => i);  // Captures 'i' by reference!
}

foreach (var func in functions)
{
    Console.WriteLine(func());  // 3, 3, 3 (all see final value of i)
}

// FIX: Capture loop variable locally
for (int i = 0; i < 3; i++)
{
    int captured = i;  // Local copy
    functions.Add(() => captured);
}

foreach (var func in functions)
{
    Console.WriteLine(func());  // 0, 1, 2 (correct!)
}
```

### Practical Closure Examples

```csharp
// Factory pattern with closures
public Func<int, int> CreateMultiplier(int factor)
{
    return x => x * factor;  // Captures 'factor'
}

var double = CreateMultiplier(2);
var triple = CreateMultiplier(3);

Console.WriteLine(double(5));  // 10
Console.WriteLine(triple(5));  // 15

// Counter with closure
public Func<int> CreateCounter()
{
    int count = 0;
    return () => ++count;  // Captures and modifies 'count'
}

var counter = CreateCounter();
Console.WriteLine(counter());  // 1
Console.WriteLine(counter());  // 2
Console.WriteLine(counter());  // 3
```

---

## Part 4: Expression Trees (10 minutes)

### Expression<Func<T>> vs Func<T>

```csharp
// FUNC<T> - Compiled code
Func<int, bool> isEven = n => n % 2 == 0;
bool result = isEven(4);  // Executes the function

// EXPRESSION<FUNC<T>> - Expression tree (data structure representing code)
Expression<Func<int, bool>> isEvenExpr = n => n % 2 == 0;
// Can analyze, modify, or translate to other languages (e.g., SQL)

// Compile expression to get executable function
Func<int, bool> compiled = isEvenExpr.Compile();
bool result2 = compiled(4);

// Why use expressions?
// 1. LINQ to SQL/EF Core translates expressions to SQL
// 2. Can inspect/modify code at runtime
// 3. Build dynamic queries

// Example: Expression inspection
Console.WriteLine(isEvenExpr.Body);  // (n % 2) == 0
Console.WriteLine(isEvenExpr.Parameters[0].Name);  // n
```

### LINQ and Expressions

```csharp
// LINQ to Objects uses Func<T> (executes in memory)
List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };
IEnumerable<int> evens = numbers.Where(n => n % 2 == 0);  // Func<int, bool>

// LINQ to Entities (EF Core) uses Expression<Func<T>> (translates to SQL)
// DbSet<Product> products = context.Products;
// IQueryable<Product> expensive = products.Where(p => p.Price > 100);
// SQL: SELECT * FROM Products WHERE Price > 100

// Expression allows EF to translate lambda to SQL
```

---

## Key Takeaways

1. **Delegates** are type-safe function pointers
2. **Func/Action** are built-in delegate types (use instead of custom delegates)
3. **Lambdas** are anonymous functions: `(parameters) => expression`
4. **Closures** capture variables from outer scope
5. **Expression<T>** represents code as data (used by EF Core)

---

## Lambda Cheat Sheet

```csharp
// No parameters
() => 42
() => Console.WriteLine("Hi")

// One parameter
x => x * 2
x => { return x * 2; }  // Statement body

// Multiple parameters
(a, b) => a + b
(x, y, z) => x + y + z

// Explicit types
(int x, int y) => x + y

// Multiple statements
(a, b) =>
{
    int sum = a + b;
    Console.WriteLine(sum);
    return sum;
}

// Discard parameter
_ => Console.WriteLine("Ignored")
(_, value) => value * 2  // Ignore first parameter
```

---

## Comparison: Python vs Java vs C#

| Feature | Python | Java | C# |
|---------|--------|------|-----|
| Lambda | `lambda x: x * 2` | `x -> x * 2` | `x => x * 2` |
| Function Type | Function object | `Function<T,R>` | `Func<T,TResult>` |
| No Return | - | `Consumer<T>` | `Action<T>` |
| Boolean Return | - | `Predicate<T>` | `Predicate<T>` or `Func<T,bool>` |
| Method Reference | `method` | `Class::method` | Method group or lambda |

---

## Questions to Ask
1. "When would you use Expression<Func<T>> instead of Func<T>?"
2. "What happens if you capture a loop variable in a lambda?"
3. "What's the difference between Func and Action?"

---

## Next Session Preview
Tomorrow: LINQ fundamentals - query syntax, method syntax, and basic operations
