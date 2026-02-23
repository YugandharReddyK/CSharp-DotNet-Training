# Day 2: Control Flow, Methods & Value vs Reference Types

## Training Session (1 hour)

### Session Objectives
- Master C# control flow structures
- Write and organize methods effectively
- Deeply understand value vs reference type behavior
- Learn parameter passing mechanisms (ref, out, in)

---

## Part 1: Control Flow (15 minutes)

### Switch Expression (Modern C# 8+)

**Old switch statement vs New switch expression**

```csharp
// OLD WAY (still valid but verbose)
string GetDayType(int day)
{
    switch (day)
    {
        case 1:
        case 7:
            return "Weekend";
        case 2:
        case 3:
        case 4:
        case 5:
        case 6:
            return "Weekday";
        default:
            return "Invalid";
    }
}

// NEW WAY (C# 8+ switch expression)
string GetDayType(int day) => day switch
{
    1 or 7 => "Weekend",
    >= 2 and <= 6 => "Weekday",
    _ => "Invalid"
};

// Pattern matching
string DescribeNumber(object obj) => obj switch
{
    int n when n < 0 => "Negative integer",
    int n when n == 0 => "Zero",
    int n => $"Positive integer: {n}",
    double d => $"Double: {d}",
    string s => $"String: {s}",
    _ => "Unknown type"
};
```

### Loops - Key Differences

```csharp
// FOREACH (like Python's for...in)
string[] names = { "Alice", "Bob", "Charlie" };
foreach (string name in names)
{
    Console.WriteLine(name);
}

// FOR loop (like Java, different from Python)
for (int i = 0; i < names.Length; i++)
{
    Console.WriteLine($"{i}: {names[i]}");
}

// WHILE loop
int count = 0;
while (count < 5)
{
    Console.WriteLine(count++);
}

// DO-WHILE (executes at least once)
do
{
    Console.WriteLine("Executed once");
} while (false);

// Range-based iteration (C# 8+)
foreach (int i in 1..10)  // Not directly supported, use Enumerable.Range
{
    // Use Enumerable.Range(1, 10) instead
}
```

---

## Part 2: Methods (20 minutes)

### Method Syntax

```csharp
// Standard method
public int Add(int a, int b)
{
    return a + b;
}

// Expression-bodied method (C# 6+)
public int Add(int a, int b) => a + b;

// Optional parameters (like Python default arguments)
public void Greet(string name, string greeting = "Hello")
{
    Console.WriteLine($"{greeting}, {name}!");
}

// Named arguments (like Python kwargs)
Greet(greeting: "Hi", name: "Alice");

// Method overloading (like Java, not in Python)
public int Calculate(int a, int b) => a + b;
public double Calculate(double a, double b) => a + b;
public int Calculate(int a, int b, int c) => a + b + c;
```

### Parameter Passing

**This is CRITICAL - Different from Python!**

```csharp
// By VALUE (default) - Copy is passed
void IncrementValue(int x)
{
    x++;  // Only changes local copy
}

int num = 5;
IncrementValue(num);
Console.WriteLine(num);  // Still 5

// By REFERENCE (ref) - Original is modified
void IncrementRef(ref int x)
{
    x++;  // Changes original
}

int num = 5;
IncrementRef(ref num);  // Must use 'ref' at call site
Console.WriteLine(num);  // Now 6

// OUT parameter - Must be initialized in method
bool TryParse(string input, out int result)
{
    result = 0;  // Must assign before returning
    return int.TryParse(input, out result);
}

// OUT can be declared inline (C# 7+)
if (int.TryParse("123", out int value))
{
    Console.WriteLine(value);  // 123
}

// IN parameter (C# 7.2+) - Read-only reference (for performance)
void ProcessLargeStruct(in LargeStruct data)
{
    // Can read 'data' but cannot modify
    // Avoids copying large structs
}
```

### Variable Arguments (params)

```csharp
// Like Python *args
public int Sum(params int[] numbers)
{
    return numbers.Sum();
}

// Can call with any number of arguments
Sum(1, 2, 3);
Sum(1, 2, 3, 4, 5);
int[] arr = { 1, 2, 3 };
Sum(arr);
```

---

## Part 3: Value vs Reference Types Deep Dive (20 minutes)

### Memory Allocation

```csharp
// VALUE TYPE - Stored on STACK
struct Point  // Struct = value type
{
    public int X;
    public int Y;
}

Point p1 = new Point { X = 10, Y = 20 };
Point p2 = p1;  // COPIES the entire struct
p2.X = 100;

Console.WriteLine(p1.X);  // Still 10 (independent copy)
Console.WriteLine(p2.X);  // 100

// REFERENCE TYPE - Stored on HEAP
class Person  // Class = reference type
{
    public string Name { get; set; }
    public int Age { get; set; }
}

Person person1 = new Person { Name = "Alice", Age = 30 };
Person person2 = person1;  // COPIES the reference (pointer)
person2.Age = 31;

Console.WriteLine(person1.Age);  // 31 (same object!)
Console.WriteLine(person2.Age);  // 31
```

### Boxing and Unboxing

**Important for performance!**

```csharp
// BOXING - Value type → Reference type (slow!)
int num = 123;
object obj = num;  // Boxing: num is copied to heap

// UNBOXING - Reference type → Value type (slow!)
int num2 = (int)obj;  // Unboxing: cast required

// Avoid boxing in performance-critical code
// Use generics instead of object type
List<int> numbers = new List<int>();  // No boxing
ArrayList oldList = new ArrayList();  // Boxing when adding int!
```

### Strings are Special (Immutable Reference Types)

```csharp
// String is a reference type but behaves like value type
string s1 = "Hello";
string s2 = s1;  // Reference copied
s2 = "World";    // Creates NEW string, s1 unchanged

Console.WriteLine(s1);  // "Hello"
Console.WriteLine(s2);  // "World"

// String concatenation creates new strings
string result = "";
for (int i = 0; i < 1000; i++)
{
    result += i;  // BAD! Creates 1000 new strings
}

// Use StringBuilder for multiple concatenations
using System.Text;
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++)
{
    sb.Append(i);  // Efficient
}
string result = sb.ToString();
```

### Arrays (Reference Types)

```csharp
// Arrays are reference types
int[] arr1 = { 1, 2, 3 };
int[] arr2 = arr1;  // Reference copied
arr2[0] = 100;

Console.WriteLine(arr1[0]);  // 100 (same array!)

// To create independent copy
int[] arr3 = (int[])arr1.Clone();
// or
int[] arr4 = arr1.ToArray();  // Using LINQ
```

---

## Part 4: Live Coding Demo (5 minutes)

```csharp
using System;

namespace Day02Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Demonstrate value vs reference
            Console.WriteLine("=== Value Type Demo ===");
            int x = 10;
            ModifyValue(x);
            Console.WriteLine($"After ModifyValue: {x}");  // Still 10
            
            ModifyValueRef(ref x);
            Console.WriteLine($"After ModifyValueRef: {x}");  // Now 20
            
            Console.WriteLine("\n=== Reference Type Demo ===");
            Person person = new Person { Name = "Alice", Age = 30 };
            ModifyPerson(person);
            Console.WriteLine($"After ModifyPerson: {person.Name}, {person.Age}");
            
            // Try Parse demo
            Console.WriteLine("\n=== TryParse Pattern ===");
            Console.Write("Enter a number: ");
            if (int.TryParse(Console.ReadLine(), out int number))
            {
                Console.WriteLine($"You entered: {number}");
            }
            else
            {
                Console.WriteLine("Invalid number");
            }
        }
        
        static void ModifyValue(int num)
        {
            num = 20;  // Only changes local copy
        }
        
        static void ModifyValueRef(ref int num)
        {
            num = 20;  // Changes original
        }
        
        static void ModifyPerson(Person p)
        {
            p.Age = 31;  // Modifies original object
            p = new Person { Name = "Bob", Age = 25 };  // Only changes local reference
        }
    }
    
    class Person
    {
        public string Name { get; set; }
        public int Age { get; set; }
    }
}
```

---

## Key Takeaways

1. **Switch expressions** (modern C#) are cleaner than old switch statements
2. **ref/out/in** parameters allow passing by reference
3. **Value types** (struct, int, double) are copied; **reference types** (class, array) share references
4. **Boxing/unboxing** has performance cost - avoid when possible
5. **Strings are immutable** - use StringBuilder for many concatenations
6. **Method overloading** allows same name with different signatures

---

## Common Pitfalls

```csharp
// ❌ WRONG: Modifying value type in method
void SetZero(int x) { x = 0; }  // Won't affect original

// ✅ CORRECT: Use ref
void SetZero(ref int x) { x = 0; }

// ❌ WRONG: String concatenation in loop
string s = "";
for (int i = 0; i < 1000; i++) s += i;

// ✅ CORRECT: Use StringBuilder
var sb = new StringBuilder();
for (int i = 0; i < 1000; i++) sb.Append(i);

// ❌ WRONG: Assuming copy behavior for classes
Person p2 = p1;
p2.Age = 100;  // Also changes p1.Age!

// ✅ CORRECT: Create explicit copy
Person p2 = new Person { Name = p1.Name, Age = p1.Age };
```

---

## Questions to Ask
1. "When would you use ref vs out?"
2. "Why are strings immutable?"
3. "What's the performance difference: List<int> vs ArrayList?"

---

## Next Session Preview
Tomorrow: Arrays, collections, and string manipulation techniques.
