# Day 3: Practice Exercises

## Exercise 1: Array Manipulation (45 minutes)

### Task
Create an array utility library with common operations.

### Requirements
```csharp
/*
Implement:
1. FindMax(int[] array) - Return maximum value
2. FindMin(int[] array) - Return minimum value
3. CalculateAverage(int[] array) - Return average
4. RemoveDuplicates(int[] array) - Return new array without duplicates
5. Reverse(int[] array) - Reverse array in-place
6. Rotate(int[] array, int positions) - Rotate array right
*/
```

### Template
```csharp
using System;
using System.Collections.Generic;

namespace Exercise01
{
    class ArrayUtils
    {
        public static int FindMax(int[] array)
        {
            if (array == null || array.Length == 0)
                throw new ArgumentException("Array cannot be null or empty");
            
            int max = array[0];
            foreach (int num in array)
            {
                if (num > max)
                    max = num;
            }
            return max;
        }
        
        // TODO: Implement FindMin
        
        // TODO: Implement CalculateAverage
        
        public static int[] RemoveDuplicates(int[] array)
        {
            // Hint: Use HashSet<int>
            // TODO
            return array;
        }
        
        public static void Reverse(int[] array)
        {
            // In-place reversal
            int left = 0, right = array.Length - 1;
            while (left < right)
            {
                // Swap
                int temp = array[left];
                array[left] = array[right];
                array[right] = temp;
                left++;
                right--;
            }
        }
        
        // TODO: Implement Rotate
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            int[] numbers = { 5, 2, 8, 2, 9, 1, 5, 8 };
            
            Console.WriteLine($"Array: {string.Join(", ", numbers)}");
            Console.WriteLine($"Max: {ArrayUtils.FindMax(numbers)}");
            Console.WriteLine($"Min: {ArrayUtils.FindMin(numbers)}");
            Console.WriteLine($"Average: {ArrayUtils.CalculateAverage(numbers)}");
            
            int[] unique = ArrayUtils.RemoveDuplicates(numbers);
            Console.WriteLine($"Unique: {string.Join(", ", unique)}");
            
            ArrayUtils.Reverse(numbers);
            Console.WriteLine($"Reversed: {string.Join(", ", numbers)}");
        }
    }
}
```

---

## Exercise 2: Matrix Operations (60 minutes)

### Task
Implement basic matrix operations using 2D arrays.

### Requirements
```csharp
/*
Create a Matrix class with:
1. Constructor to create matrix from 2D array
2. Add(Matrix other) - Matrix addition
3. Multiply(Matrix other) - Matrix multiplication
4. Transpose() - Return transposed matrix
5. Display() - Print matrix nicely formatted
*/
```

### Starter Code
```csharp
using System;

namespace Exercise02
{
    class Matrix
    {
        private int[,] data;
        
        public int Rows => data.GetLength(0);
        public int Cols => data.GetLength(1);
        
        public Matrix(int rows, int cols)
        {
            data = new int[rows, cols];
        }
        
        public Matrix(int[,] array)
        {
            data = array;
        }
        
        public int this[int row, int col]
        {
            get => data[row, col];
            set => data[row, col] = value;
        }
        
        public Matrix Add(Matrix other)
        {
            if (Rows != other.Rows || Cols != other.Cols)
                throw new ArgumentException("Matrices must have same dimensions");
            
            Matrix result = new Matrix(Rows, Cols);
            for (int i = 0; i < Rows; i++)
            {
                for (int j = 0; j < Cols; j++)
                {
                    result[i, j] = this[i, j] + other[i, j];
                }
            }
            return result;
        }
        
        // TODO: Implement Multiply
        // Hint: result[i,j] = sum of row i of this * column j of other
        
        public Matrix Transpose()
        {
            Matrix result = new Matrix(Cols, Rows);
            for (int i = 0; i < Rows; i++)
            {
                for (int j = 0; j < Cols; j++)
                {
                    result[j, i] = this[i, j];
                }
            }
            return result;
        }
        
        public void Display()
        {
            for (int i = 0; i < Rows; i++)
            {
                for (int j = 0; j < Cols; j++)
                {
                    Console.Write($"{data[i, j],4}");
                }
                Console.WriteLine();
            }
        }
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            Matrix m1 = new Matrix(new int[,] {
                { 1, 2, 3 },
                { 4, 5, 6 }
            });
            
            Matrix m2 = new Matrix(new int[,] {
                { 7, 8, 9 },
                { 10, 11, 12 }
            });
            
            Console.WriteLine("Matrix 1:");
            m1.Display();
            
            Console.WriteLine("\nMatrix 2:");
            m2.Display();
            
            Console.WriteLine("\nSum:");
            Matrix sum = m1.Add(m2);
            sum.Display();
            
            Console.WriteLine("\nTranspose of Matrix 1:");
            Matrix transpose = m1.Transpose();
            transpose.Display();
        }
    }
}
```

---

## Exercise 3: String Analyzer (60 minutes)

### Task
Build a comprehensive string analysis tool.

### Requirements
```csharp
/*
Create a StringAnalyzer class that:
1. Counts vowels and consonants
2. Finds most frequent character
3. Checks if palindrome
4. Counts word frequency
5. Removes punctuation
6. Converts to title case properly
*/
```

### Implementation
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Exercise03
{
    class StringAnalyzer
    {
        private string text;
        
        public StringAnalyzer(string input)
        {
            text = input ?? string.Empty;
        }
        
        public (int vowels, int consonants) CountVowelsAndConsonants()
        {
            int vowels = 0, consonants = 0;
            string vowelChars = "aeiouAEIOU";
            
            foreach (char c in text)
            {
                if (char.IsLetter(c))
                {
                    if (vowelChars.Contains(c))
                        vowels++;
                    else
                        consonants++;
                }
            }
            
            return (vowels, consonants);
        }
        
        public char GetMostFrequentCharacter()
        {
            Dictionary<char, int> frequency = new Dictionary<char, int>();
            
            foreach (char c in text.ToLower())
            {
                if (char.IsLetter(c))
                {
                    if (frequency.ContainsKey(c))
                        frequency[c]++;
                    else
                        frequency[c] = 1;
                }
            }
            
            if (frequency.Count == 0)
                return '\0';
            
            return frequency.OrderByDescending(p => p.Value).First().Key;
        }
        
        public bool IsPalindrome()
        {
            // Remove non-alphanumeric and compare
            string cleaned = new string(text.Where(char.IsLetterOrDigit).ToArray()).ToLower();
            
            int left = 0, right = cleaned.Length - 1;
            while (left < right)
            {
                if (cleaned[left] != cleaned[right])
                    return false;
                left++;
                right--;
            }
            return true;
        }
        
        // TODO: Implement GetWordFrequency
        // Return Dictionary<string, int> with word counts
        
        public string RemovePunctuation()
        {
            StringBuilder sb = new StringBuilder();
            foreach (char c in text)
            {
                if (!char.IsPunctuation(c))
                    sb.Append(c);
            }
            return sb.ToString();
        }
        
        // TODO: Implement ToProperTitleCase
        // Capitalize first letter of each word
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            Console.Write("Enter a text: ");
            string input = Console.ReadLine() ?? "";
            
            StringAnalyzer analyzer = new StringAnalyzer(input);
            
            var (vowels, consonants) = analyzer.CountVowelsAndConsonants();
            Console.WriteLine($"Vowels: {vowels}, Consonants: {consonants}");
            
            Console.WriteLine($"Most frequent: {analyzer.GetMostFrequentCharacter()}");
            Console.WriteLine($"Is palindrome: {analyzer.IsPalindrome()}");
            Console.WriteLine($"Without punctuation: {analyzer.RemovePunctuation()}");
        }
    }
}
```

---

## Exercise 4: Contact List Manager (90 minutes)

### Task
Create a contact management system using List and Dictionary.

### Requirements
```csharp
/*
Build a system with:
1. Contact class (Name, Phone, Email, Category)
2. ContactManager class using Dictionary<string, Contact> (key = email)
3. Operations:
   - Add contact
   - Remove contact
   - Find by name (partial match)
   - Find by category
   - List all contacts
   - Update contact
   - Import from CSV format
   - Export to CSV format
*/
```

### Template
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Exercise04
{
    class Contact
    {
        public string Name { get; set; }
        public string Phone { get; set; }
        public string Email { get; set; }
        public string Category { get; set; }  // Personal, Work, etc.
        
        public override string ToString()
        {
            return $"{Name} | {Email} | {Phone} | {Category}";
        }
    }
    
    class ContactManager
    {
        private Dictionary<string, Contact> contacts = new Dictionary<string, Contact>();
        
        public bool AddContact(Contact contact)
        {
            if (contacts.ContainsKey(contact.Email))
                return false;
            
            contacts[contact.Email] = contact;
            return true;
        }
        
        public bool RemoveContact(string email)
        {
            return contacts.Remove(email);
        }
        
        public Contact? FindByEmail(string email)
        {
            contacts.TryGetValue(email, out Contact? contact);
            return contact;
        }
        
        public List<Contact> FindByName(string partialName)
        {
            return contacts.Values
                .Where(c => c.Name.Contains(partialName, StringComparison.OrdinalIgnoreCase))
                .ToList();
        }
        
        // TODO: Implement FindByCategory
        
        public List<Contact> GetAllContacts()
        {
            return contacts.Values.OrderBy(c => c.Name).ToList();
        }
        
        // TODO: Implement UpdateContact
        
        // TODO: Implement ExportToCsv
        // Format: Name,Email,Phone,Category
        
        // TODO: Implement ImportFromCsv
    }
    
    class Program
    {
        static void Main(string[] args)
        {
            ContactManager manager = new ContactManager();
            bool running = true;
            
            while (running)
            {
                Console.WriteLine("\n=== Contact Manager ===");
                Console.WriteLine("1. Add Contact");
                Console.WriteLine("2. Remove Contact");
                Console.WriteLine("3. Find by Name");
                Console.WriteLine("4. Find by Category");
                Console.WriteLine("5. List All");
                Console.WriteLine("0. Exit");
                Console.Write("Choice: ");
                
                string? choice = Console.ReadLine();
                
                switch (choice)
                {
                    case "1":
                        AddContactMenu(manager);
                        break;
                    // TODO: Implement other menu options
                    case "0":
                        running = false;
                        break;
                }
            }
        }
        
        static void AddContactMenu(ContactManager manager)
        {
            Console.Write("Name: ");
            string name = Console.ReadLine() ?? "";
            
            Console.Write("Email: ");
            string email = Console.ReadLine() ?? "";
            
            Console.Write("Phone: ");
            string phone = Console.ReadLine() ?? "";
            
            Console.Write("Category: ");
            string category = Console.ReadLine() ?? "";
            
            Contact contact = new Contact
            {
                Name = name,
                Email = email,
                Phone = phone,
                Category = category
            };
            
            if (manager.AddContact(contact))
                Console.WriteLine("✓ Contact added");
            else
                Console.WriteLine("✗ Contact already exists");
        }
    }
}
```

---

## Exercise 5: Word Frequency Counter (60 minutes)

### Task
Analyze text and count word frequencies.

### Requirements
```csharp
/*
Create a program that:
1. Reads text input (multi-line)
2. Removes punctuation and converts to lowercase
3. Splits into words
4. Counts frequency of each word using Dictionary
5. Displays top N most frequent words
6. Shows statistics (total words, unique words, average word length)
*/
```

### Expected Output
```
Enter text (type END on new line to finish):
> The quick brown fox jumps over the lazy dog.
> The dog was really lazy.
> END

=== Analysis ===
Total words: 15
Unique words: 12
Average word length: 3.8

Top 5 most frequent words:
1. the - 3 times
2. lazy - 2 times
3. dog - 2 times
4. quick - 1 time
5. brown - 1 time
```

---

## Challenge Exercise 6: Text-Based Tic-Tac-Toe (120 minutes)

### Task
Build a complete Tic-Tac-Toe game using arrays.

### Features
1. 3x3 board represented as char[,]
2. Two players (X and O)
3. Input validation
4. Win detection (rows, columns, diagonals)
5. Draw detection
6. Play again option
7. Score tracking using Dictionary<string, int>

### Bonus
- Allow custom board size (4x4, 5x5)
- AI opponent (simple: random valid move)

---

## Self-Study

### Topics to Research
1. **Span<T> and Memory<T>** - Modern high-performance array handling
2. **Collection expressions (C# 12)** - New syntax for collections
3. **System.Linq** - Preview for next week

### Practice
- Implement your own basic version of List<T>
- Create a custom comparer for sorting complex objects
- Experiment with different string encoding (UTF-8, Unicode)

---

**Tomorrow**: Classes, constructors, properties, and encapsulation
