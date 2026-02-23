# Day 1: .NET Ecosystem & C# Basics

## Training Session (1 hour)

### Session Objectives
- Understand the .NET ecosystem (.NET Framework vs .NET Core vs .NET 8)
- Set up development environment
- Learn C# type system and basic syntax
- Understand key differences from Python/Java

---

## Part 1: .NET Ecosystem (15 minutes)

### What is .NET?
```
.NET Platform
├── Runtime (CLR - Common Language Runtime)
├── Base Class Library (BCL)
├── Languages (C#, F#, VB.NET)
└── Application Models (Console, Web, Desktop, Mobile)
```

### .NET Evolution
- **.NET Framework**: Windows-only, legacy (4.8 is final)
- **.NET Core**: Cross-platform, modern
- **.NET 5/6/7/8+**: Unified platform (just ".NET")

### Why .NET 8?
- Cross-platform (Windows, Linux, macOS)
- High performance
- Open source
- Modern language features
- Large ecosystem

---

## Part 2: C# Type System (20 minutes)

### Value Types vs Reference Types

**Key Concept**: This is different from Python, similar to Java but with important nuances

```csharp
// VALUE TYPES (stored on stack)
int age = 25;              // Struct
decimal price = 99.99m;    // Struct
bool isActive = true;      // Struct
DateTime today = DateTime.Now; // Struct

// REFERENCE TYPES (stored on heap)
string name = "Alice";     // Special case: immutable reference type
int[] numbers = {1, 2, 3}; // Array
Person person = new Person(); // Class
```

### C# vs Python/Java Quick Reference

| Feature | C# | Python | Java |
|---------|----|----|------|
| Variable Declaration | `int x = 5;` | `x = 5` | `int x = 5;` |
| Type Inference | `var x = 5;` | `x = 5` | `var x = 5;` (Java 10+) |
| String Interpolation | `$"Hello {name}"` | `f"Hello {name}"` | `"Hello " + name` |
| Null Safety | `string? name` | `None` | `String name` (can be null) |
| Properties | Built-in syntax | `@property` | Getters/setters |
| Access Modifiers | `public`, `private`, `protected`, `internal` | Convention-based | `public`, `private`, `protected` |

---

## Part 3: C# Syntax Essentials (20 minutes)

### Basic Data Types

```csharp
// Numeric types
byte b = 255;           // 8-bit unsigned (0 to 255)
int count = 42;         // 32-bit signed
long bigNum = 1000000L; // 64-bit signed
float f = 3.14f;        // 32-bit floating point
double d = 3.14;        // 64-bit floating point (default for decimals)
decimal money = 99.99m; // 128-bit, use for financial calculations

// Text
char grade = 'A';       // Single character
string name = "Alice";  // String (reference type but immutable)

// Boolean
bool isValid = true;

// Type inference with var
var message = "Hello";  // Compiler infers string
var score = 100;        // Compiler infers int
```

### String Interpolation (Modern C#)

```csharp
string name = "Bob";
int age = 30;

// Old way (avoid)
string msg1 = "Name: " + name + ", Age: " + age;

// String interpolation (preferred)
string msg2 = $"Name: {name}, Age: {age}";

// With expressions
string msg3 = $"Next year: {age + 1}";

// Verbatim strings (for paths, multi-line)
string path = @"C:\Users\Documents\file.txt";

// Raw string literals (C# 11+)
string json = """
{
    "name": "Alice",
    "age": 25
}
""";
```

### Nullable Types (Important!)

```csharp
// Non-nullable (default with nullable reference types enabled)
int age = 25;        // Cannot be null
string name = "Bob"; // Cannot be null (with nullable context)

// Nullable value types
int? nullableAge = null;  // Can be null
double? optionalValue = 100.5;

// Nullable reference types (C# 8+)
string? nullableName = null; // Can be null

// Null-coalescing operators
string result = nullableName ?? "Default"; // Use "Default" if null
int length = nullableName?.Length ?? 0;    // Safe navigation
```

### Console I/O

```csharp
// Output
Console.WriteLine("Hello, World!");  // With newline
Console.Write("Enter name: ");       // Without newline

// Input
string? input = Console.ReadLine();  // Returns nullable string

// Formatted output
int score = 95;
Console.WriteLine($"Score: {score:F2}"); // 95.00
Console.WriteLine($"Hex: {score:X}");    // 5F
```

---

## Part 4: Live Coding Demo (5 minutes)

```csharp
// Create a simple program
using System;

namespace Day01Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Greet user
            Console.Write("Enter your name: ");
            string? name = Console.ReadLine();
            
            Console.Write("Enter your age: ");
            string? ageInput = Console.ReadLine();
            
            if (int.TryParse(ageInput, out int age))
            {
                int birthYear = DateTime.Now.Year - age;
                Console.WriteLine($"Hello {name ?? "Guest"}! You were born around {birthYear}.");
            }
            else
            {
                Console.WriteLine("Invalid age entered.");
            }
        }
    }
}
```

---

## Key Takeaways
1. .NET 8 is modern, cross-platform, and unified
2. C# has value types (stack) and reference types (heap)
3. Use `var` for type inference, but explicit types for clarity
4. String interpolation with `$""` is preferred
5. Nullable types (`?`) prevent null reference errors
6. C# is statically typed (like Java), unlike Python

---

## Questions to Ask During Session
1. "What's confusing coming from Python/Java?"
2. "When would you use `decimal` vs `double`?"
3. "What's the benefit of nullable reference types?"

---

## Next Session Preview
Tomorrow: Control flow, methods, and deeper dive into value vs reference types with practical examples.
