# Day 1: Practice Exercises

## Setup Instructions (15 minutes)

### 1. Install .NET 8 SDK
```bash
# Verify installation
dotnet --version
# Should show 8.0.x or higher
```

### 2. Create Your First Project
```bash
# Navigate to your workspace
cd c:\HAL-Sperry\CSharp-DotNet-Training\Week-01-02-CSharp-OOP\Day-01

# Create console app
dotnet new console -n Exercise01
cd Exercise01

# Run the app
dotnet run
```

---

## Exercise 1: Type Exploration (30 minutes)

### Task
Create a program that demonstrates different data types and their ranges.

### Requirements
```csharp
/*
1. Declare variables of each numeric type: byte, int, long, float, double, decimal
2. Display the min and max values of each type
3. Perform arithmetic operations on different types
4. Show what happens when you try to assign a larger type to a smaller one
*/
```

### Starter Code
```csharp
using System;

namespace Exercise01
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("=== C# Type System Exploration ===\n");
            
            // TODO: Declare and display byte range
            byte minByte = byte.MinValue;
            byte maxByte = byte.MaxValue;
            Console.WriteLine($"byte: {minByte} to {maxByte}");
            
            // TODO: Continue for int, long, float, double, decimal
            
            // TODO: Arithmetic operations
            int a = 10;
            int b = 3;
            Console.WriteLine($"\n=== Integer Division ===");
            Console.WriteLine($"{a} / {b} = {a / b}");  // Integer division
            Console.WriteLine($"{a} / (double){b} = {a / (double)b}");  // Float division
            
            // TODO: Type casting examples
            
        }
    }
}
```

### Expected Output
```
=== C# Type System Exploration ===

byte: 0 to 255
int: -2147483648 to 2147483647
...

=== Integer Division ===
10 / 3 = 3
10 / 3.0 = 3.333333...
```

---

## Exercise 2: String Manipulation (45 minutes)

### Task
Build a simple text analyzer that processes user input.

### Requirements
1. Accept a sentence from the user
2. Count words, characters (with/without spaces)
3. Display the sentence in:
   - UPPERCASE
   - lowercase
   - Title Case
4. Check if it contains specific keywords
5. Extract substrings

### Template
```csharp
using System;

namespace Exercise02
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("=== Text Analyzer ===\n");
            
            Console.Write("Enter a sentence: ");
            string? input = Console.ReadLine();
            
            if (string.IsNullOrWhiteSpace(input))
            {
                Console.WriteLine("No input provided.");
                return;
            }
            
            // TODO: Count characters (including spaces)
            
            // TODO: Count characters (excluding spaces)
            
            // TODO: Count words (split by spaces)
            
            // TODO: Display transformations
            
            // TODO: Check for keywords (e.g., "C#", "programming")
            
            // TODO: Extract first 3 words
        }
    }
}
```

### Hints
```csharp
// String methods you'll need:
input.Length                    // Total characters
input.ToUpper()                 // Uppercase
input.ToLower()                 // Lowercase
input.Split(' ')                // Split into words
input.Contains("keyword")       // Check substring
input.Replace(" ", "")          // Remove spaces
string.Join(" ", words)         // Join words
```

---

## Exercise 3: Calculator with Type Safety (60 minutes)

### Task
Create a console calculator that handles different numeric types and demonstrates type safety.

### Requirements
1. Display a menu with operations: Add, Subtract, Multiply, Divide, Power
2. Accept two numbers from user
3. Let user choose calculation type (integer, decimal, or double)
4. Perform the operation
5. Handle division by zero
6. Show type conversion examples

### Starter Code
```csharp
using System;

namespace Exercise03
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("=== Advanced Calculator ===\n");
            
            bool running = true;
            
            while (running)
            {
                DisplayMenu();
                string? choice = Console.ReadLine();
                
                switch (choice)
                {
                    case "1":
                        PerformCalculation("Add");
                        break;
                    case "2":
                        PerformCalculation("Subtract");
                        break;
                    // TODO: Add other cases
                    case "0":
                        running = false;
                        Console.WriteLine("Goodbye!");
                        break;
                    default:
                        Console.WriteLine("Invalid choice.");
                        break;
                }
                
                Console.WriteLine();
            }
        }
        
        static void DisplayMenu()
        {
            Console.WriteLine("Choose an operation:");
            Console.WriteLine("1. Add");
            Console.WriteLine("2. Subtract");
            Console.WriteLine("3. Multiply");
            Console.WriteLine("4. Divide");
            Console.WriteLine("5. Power");
            Console.WriteLine("0. Exit");
            Console.Write("Enter choice: ");
        }
        
        static void PerformCalculation(string operation)
        {
            // TODO: Get first number
            Console.Write("Enter first number: ");
            string? input1 = Console.ReadLine();
            
            // TODO: Get second number
            Console.Write("Enter second number: ");
            string? input2 = Console.ReadLine();
            
            // TODO: Ask for precision (int, decimal, double)
            Console.Write("Precision (1=int, 2=double, 3=decimal): ");
            string? precisionChoice = Console.ReadLine();
            
            // TODO: Parse and calculate based on precision
            // TODO: Handle errors (invalid input, division by zero)
            
            Console.WriteLine($"Result: {/* result */}");
        }
    }
}
```

---

## Exercise 4: Nullable Types Practice (45 minutes)

### Task
Simulate a user registration system that handles optional data.

### Requirements
```csharp
/*
Create a program that:
1. Collects user information (some fields optional)
   - Required: Username, Email
   - Optional: Age, Phone, MiddleName
2. Uses nullable types appropriately
3. Demonstrates null-coalescing operators (??, ?.)
4. Validates data before saving
*/
```

### Implementation
```csharp
using System;

namespace Exercise04
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("=== User Registration ===\n");
            
            // Required fields
            Console.Write("Username (required): ");
            string? username = Console.ReadLine();
            
            Console.Write("Email (required): ");
            string? email = Console.ReadLine();
            
            // Optional fields
            Console.Write("Age (optional, press Enter to skip): ");
            string? ageInput = Console.ReadLine();
            int? age = string.IsNullOrWhiteSpace(ageInput) ? null : int.Parse(ageInput);
            
            // TODO: Add phone (optional)
            
            // TODO: Add middle name (optional)
            
            // Display summary using null-coalescing
            Console.WriteLine("\n=== Registration Summary ===");
            Console.WriteLine($"Username: {username ?? "N/A"}");
            Console.WriteLine($"Email: {email ?? "N/A"}");
            Console.WriteLine($"Age: {age?.ToString() ?? "Not provided"}");
            
            // TODO: Display other fields
            
            // Validation
            bool isValid = !string.IsNullOrWhiteSpace(username) 
                        && !string.IsNullOrWhiteSpace(email);
            
            Console.WriteLine($"\nRegistration {(isValid ? "successful" : "failed")}");
        }
    }
}
```

---

## Challenge Exercise 5: Number Guessing Game (90 minutes)

### Task
Build a complete number guessing game incorporating all Day 1 concepts.

### Features
1. Generate random number (1-100)
2. Track number of attempts
3. Provide hints (higher/lower)
4. Difficulty levels (easy: 1-50, medium: 1-100, hard: 1-1000)
5. Score calculation based on attempts
6. Option to play again
7. High score tracking

### Bonus Points
- Input validation
- Colorful console output (Console.ForegroundColor)
- Statistics (average attempts, total games)
- Save high scores to memory

### Expected Features
```csharp
// Your implementation should include:
- Random number generation
- Input validation with TryParse
- String interpolation for messages
- Nullable types where appropriate
- Loop structures
- Conditional logic
```

---

## Submission Checklist

For each exercise, ensure:
- [ ] Code compiles without errors
- [ ] Proper naming conventions (PascalCase for classes/methods, camelCase for variables)
- [ ] Comments explaining your logic
- [ ] Input validation where needed
- [ ] Meaningful variable names
- [ ] Test with various inputs

---

## Self-Study Resources (Optional)

### Reading (30 minutes)
- [Microsoft C# Documentation - Type System](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/types/)
- [Value Types vs Reference Types](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types)

### Video (Optional)
- "C# for Python Developers" or "C# for Java Developers"

### Experiment
Try these in your own programs:
```csharp
// Format specifiers
Console.WriteLine($"{123.456:F2}");   // 123.46
Console.WriteLine($"{123.456:C}");    // Currency: $123.46
Console.WriteLine($"{0.75:P}");       // Percentage: 75.00%

// Escape sequences
Console.WriteLine("Line 1\nLine 2");  // Newline
Console.WriteLine("Column1\tColumn2"); // Tab

// Raw string literals (C# 11)
var path = @"C:\Users\Documents";
```

---

## Questions for Tomorrow's Session
Write down any questions or confusing concepts to discuss during tomorrow's training session.

**Tomorrow's Topics**: Control flow, methods, value vs reference types deep dive
