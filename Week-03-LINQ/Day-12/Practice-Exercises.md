# Day 12: Practice Exercises

## Exercise 1: Basic LINQ Queries (60 minutes)

### Task
Practice fundamental LINQ operations with both syntaxes.

### Data Setup
```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public int Age { get; set; }
    public string Major { get; set; } = string.Empty;
    public double GPA { get; set; }
}

List<Student> students = new()
{
    new Student { Id = 1, Name = "Alice", Age = 20, Major = "Computer Science", GPA = 3.8 },
    new Student { Id = 2, Name = "Bob", Age = 22, Major = "Mathematics", GPA = 3.5 },
    new Student { Id = 3, Name = "Charlie", Age = 21, Major = "Computer Science", GPA = 3.9 },
    new Student { Id = 4, Name = "David", Age = 23, Major = "Physics", GPA = 3.2 },
    new Student { Id = 5, Name = "Eve", Age = 20, Major = "Mathematics", GPA = 3.7 },
    new Student { Id = 6, Name = "Frank", Age = 22, Major = "Computer Science", GPA = 3.4 },
    new Student { Id = 7, Name = "Grace", Age = 21, Major = "Physics", GPA = 3.6 }
};
```

### Requirements
```csharp
/*
Write LINQ queries for:
1. All students with GPA > 3.5
2. All Computer Science students
3. Names of all students (string list)
4. Students ordered by GPA descending
5. Average GPA of all students
6. Count of students in each major
7. Oldest student
8. Top 3 students by GPA
9. Students aged 21 or 22
10. All unique majors

Implement each query with BOTH query syntax and method syntax.
*/
```

### Template
```csharp
// TODO: Query 1 - GPA > 3.5
// Method syntax
var highGPA = students.Where(s => s.GPA > 3.5);

// Query syntax
var highGPA2 = from s in students
               where s.GPA > 3.5
               select s;

Console.WriteLine("Students with GPA > 3.5:");
foreach (var student in highGPA)
{
    Console.WriteLine($"{student.Name}: {student.GPA}");
}

// TODO: Query 2 - Computer Science students

// TODO: Query 3 - Names only

// TODO: Query 4 - Ordered by GPA

// TODO: Query 5 - Average GPA
double avgGPA = students.Average(s => s.GPA);
Console.WriteLine($"Average GPA: {avgGPA:F2}");

// TODO: Query 6 - Count per major
var countByMajor = students
    .GroupBy(s => s.Major)
    .Select(g => new { Major = g.Key, Count = g.Count() });

// TODO: Query 7 - Oldest student

// TODO: Query 8 - Top 3 by GPA

// TODO: Query 9 - Age 21 or 22

// TODO: Query 10 - Unique majors
```

---

## Exercise 2: Filtering and Projection (75 minutes)

### Task
Work with product data using Where and Select.

### Data Setup
```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty;
    public int Stock { get; set; }
    public string Supplier { get; set; } = string.Empty;
}

List<Product> products = new()
{
    new Product { Id = 1, Name = "Laptop", Price = 999.99m, Category = "Electronics", Stock = 5, Supplier = "TechCorp" },
    new Product { Id = 2, Name = "Mouse", Price = 25.50m, Category = "Electronics", Stock = 50, Supplier = "TechCorp" },
    new Product { Id = 3, Name = "Desk", Price = 299.99m, Category = "Furniture", Stock = 10, Supplier = "OfficePlus" },
    new Product { Id = 4, Name = "Chair", Price = 199.99m, Category = "Furniture", Stock = 15, Supplier = "OfficePlus" },
    new Product { Id = 5, Name = "Monitor", Price = 349.99m, Category = "Electronics", Stock = 0, Supplier = "TechCorp" },
    new Product { Id = 6, Name = "Keyboard", Price = 79.99m, Category = "Electronics", Stock = 30, Supplier = "TechCorp" },
    new Product { Id = 7, Name = "Bookshelf", Price = 149.99m, Category = "Furniture", Stock = 8, Supplier = "OfficePlus" },
    new Product { Id = 8, Name = "Webcam", Price = 89.99m, Category = "Electronics", Stock = 20, Supplier = "TechCorp" }
};
```

### Requirements
```csharp
/*
Create queries for:
1. Electronics products under $100
2. Out of stock products
3. Products with low stock (< 10)
4. All product names and prices as anonymous type
5. Products with 10% discount applied
6. Product summary: Name, Category, InStock (bool)
7. Expensive products (> $200) from TechCorp
8. Products grouped by category, show count and total value
*/
```

### Implementation
```csharp
// TODO: Query 1 - Cheap electronics
var cheapElectronics = products
    .Where(p => p.Category == "Electronics" && p.Price < 100);

Console.WriteLine("Cheap Electronics:");
foreach (var p in cheapElectronics)
{
    Console.WriteLine($"{p.Name}: {p.Price:C}");
}

// TODO: Query 2 - Out of stock

// TODO: Query 3 - Low stock

// TODO: Query 4 - Name and price projection
var priceList = products.Select(p => new
{
    p.Name,
    p.Price
});

// TODO: Query 5 - With discount
var discounted = products.Select(p => new
{
    p.Name,
    OriginalPrice = p.Price,
    DiscountedPrice = p.Price * 0.9m,
    Savings = p.Price * 0.1m
});

// TODO: Query 6 - Product summary

// TODO: Query 7 - Expensive TechCorp products

// TODO: Query 8 - Category analysis
```

---

## Exercise 3: Ordering and Pagination (60 minutes)

### Task
Practice sorting and pagination with employee data.

### Data Setup
```csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Department { get; set; } = string.Empty;
    public decimal Salary { get; set; }
    public DateTime HireDate { get; set; }
    public int Age { get; set; }
}

List<Employee> employees = GenerateEmployees(50);  // Generate sample data

static List<Employee> GenerateEmployees(int count)
{
    var departments = new[] { "IT", "HR", "Sales", "Marketing", "Finance" };
    var random = new Random();
    
    return Enumerable.Range(1, count).Select(i => new Employee
    {
        Id = i,
        Name = $"Employee{i}",
        Department = departments[random.Next(departments.Length)],
        Salary = random.Next(30000, 120000),
        HireDate = DateTime.Now.AddYears(-random.Next(1, 10)),
        Age = random.Next(22, 65)
    }).ToList();
}
```

### Requirements
```csharp
/*
Implement:
1. Order by salary (descending)
2. Order by department, then by name
3. Top 10 highest paid employees
4. Bottom 5 lowest paid employees
5. Pagination: Get page 3 (page size 10)
6. Skip first 20, take next 10
7. Employees ordered by hire date (oldest first)
8. IT department ordered by salary
*/
```

### Template
```csharp
// TODO: Query 1 - By salary
var bySalary = employees.OrderByDescending(e => e.Salary);

// TODO: Query 2 - By department then name
var byDeptAndName = employees
    .OrderBy(e => e.Department)
    .ThenBy(e => e.Name);

// TODO: Query 3 - Top 10 highest paid
var top10 = employees
    .OrderByDescending(e => e.Salary)
    .Take(10);

// TODO: Query 4 - Bottom 5 lowest paid

// TODO: Query 5 - Page 3
int pageSize = 10;
int pageNumber = 3;
var page3 = employees
    .OrderBy(e => e.Id)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize);

// TODO: Query 6 - Skip 20, take 10

// TODO: Query 7 - By hire date

// TODO: Query 8 - IT by salary
```

---

## Exercise 4: Aggregations (45 minutes)

### Task
Calculate statistics on order data.

### Data Setup
```csharp
public class Order
{
    public int OrderId { get; set; }
    public string Customer { get; set; } = string.Empty;
    public decimal Total { get; set; }
    public DateTime OrderDate { get; set; }
    public string Status { get; set; } = string.Empty;
}

List<Order> orders = new()
{
    new Order { OrderId = 1, Customer = "Alice", Total = 150.00m, OrderDate = DateTime.Now.AddDays(-30), Status = "Completed" },
    new Order { OrderId = 2, Customer = "Bob", Total = 200.00m, OrderDate = DateTime.Now.AddDays(-25), Status = "Completed" },
    new Order { OrderId = 3, Customer = "Alice", Total = 75.50m, OrderDate = DateTime.Now.AddDays(-20), Status = "Completed" },
    new Order { OrderId = 4, Customer = "Charlie", Total = 300.00m, OrderDate = DateTime.Now.AddDays(-15), Status = "Pending" },
    new Order { OrderId = 5, Customer = "Bob", Total = 125.00m, OrderDate = DateTime.Now.AddDays(-10), Status = "Completed" },
    new Order { OrderId = 6, Customer = "Alice", Total = 180.00m, OrderDate = DateTime.Now.AddDays(-5), Status = "Cancelled" },
    new Order { OrderId = 7, Customer = "David", Total = 250.00m, OrderDate = DateTime.Now.AddDays(-3), Status = "Completed" }
};
```

### Requirements
```csharp
/*
Calculate:
1. Total number of orders
2. Total revenue (all orders)
3. Average order value
4. Highest order value
5. Lowest order value
6. Number of completed orders
7. Revenue from completed orders only
8. Average order value per customer
9. Total orders per status
*/
```

### Implementation
```csharp
// TODO: Total orders
int totalOrders = orders.Count();
Console.WriteLine($"Total Orders: {totalOrders}");

// TODO: Total revenue
decimal totalRevenue = orders.Sum(o => o.Total);
Console.WriteLine($"Total Revenue: {totalRevenue:C}");

// TODO: Average order
double avgOrder = orders.Average(o => (double)o.Total);
Console.WriteLine($"Average Order: {avgOrder:C}");

// TODO: Max and Min
decimal maxOrder = orders.Max(o => o.Total);
decimal minOrder = orders.Min(o => o.Total);

// TODO: Completed orders
int completedCount = orders.Count(o => o.Status == "Completed");
decimal completedRevenue = orders
    .Where(o => o.Status == "Completed")
    .Sum(o => o.Total);

// TODO: Average per customer

// TODO: Orders per status
```

---

## Exercise 5: Chaining Operations (90 minutes)

### Task
Build complex queries by chaining multiple LINQ operators.

### Requirements
```csharp
/*
Using the Student, Product, and Employee data from previous exercises:

1. Find CS students with GPA > 3.5, get their names, sort alphabetically
2. Get top 5 in-stock electronics, sorted by price, with 15% discount
3. Get IT employees hired in last 5 years, earning > 50k, ordered by salary
4. Calculate total inventory value by category (in stock products only)
5. Find the 3 departments with highest average salary
6. Get students, project to { Name, Age, IsHonorRoll }, filter honor roll only
7. Products low in stock, group by supplier, count per supplier
8. Employees in top 25% salary range
*/
```

### Template
```csharp
// TODO: Query 1 - CS students
var csHonorRoll = students
    .Where(s => s.Major == "Computer Science" && s.GPA > 3.5)
    .Select(s => s.Name)
    .OrderBy(name => name);

// TODO: Query 2 - Electronics deals

// TODO: Query 3 - Recent high-earning IT employees

// TODO: Query 4 - Inventory value by category

// TODO: Query 5 - Top 3 departments by salary

// TODO: Query 6 - Honor roll students

// TODO: Query 7 - Low stock by supplier

// TODO: Query 8 - Top salary quartile
```

---

## Challenge Exercise 6: Real-World Scenario (120 minutes)

### Task
Analyze sales data with complex LINQ queries.

### Data Setup
```csharp
public class Sale
{
    public int SaleId { get; set; }
    public string Product { get; set; } = string.Empty;
    public string Category { get; set; } = string.Empty;
    public decimal Amount { get; set; }
    public int Quantity { get; set; }
    public string Salesperson { get; set; } = string.Empty;
    public string Region { get; set; } = string.Empty;
    public DateTime SaleDate { get; set; }
}

// Generate 100 sample sales
```

### Requirements
```csharp
/*
Generate comprehensive sales report:

1. Total sales by region
2. Top 5 best-selling products
3. Average sale amount by category
4. Salesperson performance (total and count)
5. Monthly sales trend
6. Products sold in multiple regions
7. Sales above average
8. Year-over-year comparison
9. Category contribution percentage
10. Identify underperforming products (< $500 total sales)

Present results in formatted output.
*/
```

---

## Self-Study

### Practice Dataset
Create your own data:
- Movie collection with ratings, genres, year
- Book library with authors, genres, ratings
- Sports team statistics

### Research
- IQueryable vs IEnumerable
- LINQ query optimization
- LINQ providers (LINQ to SQL, LINQ to XML)

---

**Tomorrow**: Advanced LINQ - GroupBy, Join, and complex operations
