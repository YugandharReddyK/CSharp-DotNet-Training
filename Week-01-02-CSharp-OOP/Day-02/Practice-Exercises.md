# Day 2: Practice Exercises

## Exercise 1: Method Overloading & Optional Parameters (45 minutes)

### Task
Create a utility class with overloaded methods for different scenarios.

### Requirements
```csharp
/*
Create a MathUtils class with:
1. Multiple Calculate methods (overloading)
   - Calculate(int, int) - returns int
   - Calculate(double, double) - returns double
   - Calculate(int, int, int) - returns int (3 numbers)
   - Calculate(params int[]) - returns int (variable args)

2. Format method with optional parameters
   - Format(double value, int decimals = 2, string prefix = "$")
   
3. Demonstrate named arguments
*/
```

### Starter Code
```csharp
using System;

namespace Exercise01
{
    class MathUtils
    {
        // TODO: Implement overloaded Calculate methods
        
        public static string Format(double value, int decimals = 2, string prefix = "$")
        {
            return $"{prefix}{value.ToString($"F{decimals}")}";
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            // Test overloading
            Console.WriteLine(MathUtils.Calculate(5, 3));
            Console.WriteLine(MathUtils.Calculate(5.5, 3.2));
            Console.WriteLine(MathUtils.Calculate(1, 2, 3, 4, 5));
            
            // Test optional parameters and named arguments
            Console.WriteLine(MathUtils.Format(123.456));
            Console.WriteLine(MathUtils.Format(123.456, decimals: 1));
            Console.WriteLine(MathUtils.Format(123.456, prefix: "€", decimals: 3));
        }
    }
}
```

---

## Exercise 2: Value vs Reference Types (60 minutes)

### Task
Create examples that clearly demonstrate the difference between value and reference types.

### Requirements
```csharp
/*
1. Create a struct (value type) - Point with X, Y
2. Create a class (reference type) - Rectangle with Width, Height
3. Demonstrate copying behavior for both
4. Show ref parameter usage
5. Demonstrate array behavior (reference type)
*/
```

### Implementation
```csharp
using System;

namespace Exercise02
{
    // Value type
    struct Point
    {
        public int X;
        public int Y;
        
        public Point(int x, int y)
        {
            X = x;
            Y = y;
        }
        
        public override string ToString() => $"({X}, {Y})";
    }
    
    // Reference type
    class Rectangle
    {
        public int Width { get; set; }
        public int Height { get; set; }
        
        public int Area() => Width * Height;
        
        public override string ToString() => $"Rectangle {Width}x{Height}";
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("=== Value Type Behavior ===");
            Point p1 = new Point(10, 20);
            Point p2 = p1;  // Copy
            p2.X = 100;
            
            Console.WriteLine($"p1: {p1}");  // Should still be (10, 20)
            Console.WriteLine($"p2: {p2}");  // Should be (100, 20)
            
            Console.WriteLine("\n=== Reference Type Behavior ===");
            Rectangle r1 = new Rectangle { Width = 10, Height = 20 };
            Rectangle r2 = r1;  // Reference copy
            r2.Width = 100;
            
            Console.WriteLine($"r1: {r1}");  // Should be 100x20 (same object!)
            Console.WriteLine($"r2: {r2}");  // Should be 100x20
            
            Console.WriteLine("\n=== Using ref Parameter ===");
            Point p3 = new Point(5, 5);
            Console.WriteLine($"Before: {p3}");
            MovePoint(ref p3, 10, 10);
            Console.WriteLine($"After: {p3}");
            
            // TODO: Add array demonstration
        }
        
        static void MovePoint(ref Point point, int dx, int dy)
        {
            point.X += dx;
            point.Y += dy;
        }
    }
}
```

---

## Exercise 3: Switch Expression & Pattern Matching (45 minutes)

### Task
Build a shape calculator using modern switch expressions.

### Requirements
```csharp
/*
Create a program that:
1. Accepts different shape types
2. Calculates area/perimeter based on shape
3. Uses switch expressions with pattern matching
4. Handles invalid inputs
*/
```

### Template
```csharp
using System;

namespace Exercise03
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Shape Calculator");
            Console.WriteLine("1. Circle");
            Console.WriteLine("2. Rectangle");
            Console.WriteLine("3. Triangle");
            Console.Write("Choose shape: ");
            
            string? choice = Console.ReadLine();
            
            double area = choice switch
            {
                "1" => CalculateCircleArea(),
                "2" => CalculateRectangleArea(),
                "3" => CalculateTriangleArea(),
                _ => throw new InvalidOperationException("Invalid choice")
            };
            
            Console.WriteLine($"Area: {area:F2}");
        }
        
        static double CalculateCircleArea()
        {
            Console.Write("Enter radius: ");
            double radius = double.Parse(Console.ReadLine() ?? "0");
            return Math.PI * radius * radius;
        }
        
        // TODO: Implement other shape calculations
        
        static double CalculateRectangleArea()
        {
            // TODO
            return 0;
        }
        
        static double CalculateTriangleArea()
        {
            // TODO
            return 0;
        }
    }
}
```

### Bonus Challenge
Add pattern matching for object types:
```csharp
static string DescribeShape(object shape) => shape switch
{
    Circle c when c.Radius < 0 => "Invalid circle",
    Circle c => $"Circle with radius {c.Radius}",
    Rectangle r => $"Rectangle {r.Width}x{r.Height}",
    _ => "Unknown shape"
};
```

---

## Exercise 4: Out Parameters & TryParse Pattern (60 minutes)

### Task
Create a robust input validation system using out parameters.

### Requirements
```csharp
/*
Build utility methods that:
1. TryParseEmail - validates email format
2. TryParseAge - validates age (1-120)
3. TryParsePhoneNumber - validates phone format
4. Use these in a registration form
*/
```

### Implementation
```csharp
using System;
using System.Text.RegularExpressions;

namespace Exercise04
{
    class InputValidator
    {
        public static bool TryParseEmail(string input, out string email)
        {
            email = string.Empty;
            
            if (string.IsNullOrWhiteSpace(input))
                return false;
            
            // Simple email validation
            if (input.Contains("@") && input.Contains("."))
            {
                email = input.Trim().ToLower();
                return true;
            }
            
            return false;
        }
        
        public static bool TryParseAge(string input, out int age)
        {
            age = 0;
            
            if (!int.TryParse(input, out age))
                return false;
            
            return age >= 1 && age <= 120;
        }
        
        // TODO: Implement TryParsePhoneNumber
        public static bool TryParsePhoneNumber(string input, out string phoneNumber)
        {
            phoneNumber = string.Empty;
            // TODO: Validate format (e.g., 10 digits)
            return false;
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("=== Registration Form ===\n");
            
            // Email validation
            Console.Write("Email: ");
            string? emailInput = Console.ReadLine();
            
            if (InputValidator.TryParseEmail(emailInput ?? "", out string email))
            {
                Console.WriteLine($"✓ Valid email: {email}");
            }
            else
            {
                Console.WriteLine("✗ Invalid email format");
            }
            
            // Age validation
            Console.Write("Age: ");
            string? ageInput = Console.ReadLine();
            
            if (InputValidator.TryParseAge(ageInput ?? "", out int age))
            {
                Console.WriteLine($"✓ Valid age: {age}");
            }
            else
            {
                Console.WriteLine("✗ Invalid age (must be 1-120)");
            }
            
            // TODO: Add phone validation
        }
    }
}
```

---

## Exercise 5: StringBuilder Performance (45 minutes)

### Task
Compare string concatenation vs StringBuilder performance.

### Requirements
```csharp
/*
1. Build a large string (10,000 concatenations) using:
   a. String concatenation (+=)
   b. StringBuilder
2. Measure and compare execution time
3. Display results
*/
```

### Template
```csharp
using System;
using System.Text;
using System.Diagnostics;

namespace Exercise05
{
    class Program
    {
        static void Main(string[] args)
        {
            const int iterations = 10000;
            
            // Test 1: String concatenation
            Stopwatch sw1 = Stopwatch.StartNew();
            string result1 = "";
            for (int i = 0; i < iterations; i++)
            {
                result1 += i.ToString();
            }
            sw1.Stop();
            
            Console.WriteLine($"String concatenation: {sw1.ElapsedMilliseconds}ms");
            Console.WriteLine($"Result length: {result1.Length}");
            
            // Test 2: StringBuilder
            Stopwatch sw2 = Stopwatch.StartNew();
            StringBuilder sb = new StringBuilder();
            for (int i = 0; i < iterations; i++)
            {
                sb.Append(i);
            }
            string result2 = sb.ToString();
            sw2.Stop();
            
            Console.WriteLine($"StringBuilder: {sw2.ElapsedMilliseconds}ms");
            Console.WriteLine($"Result length: {result2.Length}");
            
            // Performance difference
            double speedup = (double)sw1.ElapsedMilliseconds / sw2.ElapsedMilliseconds;
            Console.WriteLine($"\nStringBuilder is {speedup:F2}x faster");
        }
    }
}
```

---

## Challenge Exercise 6: Student Grade System (90 minutes)

### Task
Create a complete student grade management system.

### Features
1. Student class with properties (Name, ID, Grades list)
2. Methods to add grades
3. Calculate average (use params for flexible input)
4. Grade classification (A, B, C, D, F) using switch expression
5. Display formatted report

### Requirements
```csharp
/*
- Use classes and structs appropriately
- Implement ref/out parameters where beneficial
- Use modern switch expressions
- Handle edge cases (empty grades, invalid input)
- Format output nicely
*/
```

### Starter Code
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Exercise06
{
    class Student
    {
        public string Name { get; set; }
        public string ID { get; set; }
        private List<double> grades = new List<double>();
        
        public Student(string name, string id)
        {
            Name = name;
            ID = id;
        }
        
        public void AddGrade(double grade)
        {
            if (grade >= 0 && grade <= 100)
                grades.Add(grade);
            else
                throw new ArgumentException("Grade must be 0-100");
        }
        
        public void AddGrades(params double[] newGrades)
        {
            foreach (var grade in newGrades)
                AddGrade(grade);
        }
        
        public double GetAverage()
        {
            return grades.Count > 0 ? grades.Average() : 0;
        }
        
        public string GetLetterGrade()
        {
            double avg = GetAverage();
            return avg switch
            {
                >= 90 => "A",
                >= 80 => "B",
                >= 70 => "C",
                >= 60 => "D",
                _ => "F"
            };
        }
        
        public void PrintReport()
        {
            Console.WriteLine($"\n=== Report Card ===");
            Console.WriteLine($"Name: {Name}");
            Console.WriteLine($"ID: {ID}");
            Console.WriteLine($"Grades: {string.Join(", ", grades)}");
            Console.WriteLine($"Average: {GetAverage():F2}");
            Console.WriteLine($"Letter Grade: {GetLetterGrade()}");
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            Student student = new Student("Alice Smith", "S001");
            
            // Add individual grades
            student.AddGrade(95);
            student.AddGrade(87);
            student.AddGrade(92);
            
            // Add multiple grades at once
            student.AddGrades(88, 91, 85);
            
            student.PrintReport();
            
            // TODO: Add menu for interactive grade entry
            // TODO: Add multiple students with comparison
        }
    }
}
```

---

## Self-Study Topics

### Read About
1. **params keyword** - Variable-length arguments
2. **ref vs out vs in** - Parameter modifiers
3. **Expression-bodied members** - Concise syntax
4. **Pattern matching** - Modern C# feature

### Experiment
```csharp
// Tuple deconstruction with out
(int x, int y) = GetCoordinates();

// Discards
if (int.TryParse(input, out _))  // Don't need the value
{
    // Just checking if valid
}

// Local functions
void Main()
{
    int Add(int a, int b) => a + b;  // Local function
    Console.WriteLine(Add(5, 3));
}
```

---

**Tomorrow**: Arrays, collections, and advanced string operations
