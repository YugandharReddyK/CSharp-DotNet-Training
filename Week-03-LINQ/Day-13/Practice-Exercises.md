# Day 13: Practice Exercises

## Exercise 1: GroupBy Mastery (90 minutes)

### Task
Practice grouping data in various ways.

### Data Setup
```csharp
public class Transaction
{
    public int Id { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public string Product { get; set; } = string.Empty;
    public string Category { get; set; } = string.Empty;
    public decimal Amount { get; set; }
    public DateTime Date { get; set; }
    public string Region { get; set; } = string.Empty;
}

List<Transaction> transactions = GenerateTransactions(100);
```

### Requirements
```csharp
/*
Create queries for:
1. Group by category, show count and total
2. Group by customer, show number of purchases and total spent
3. Group by region, find average transaction amount
4. Group by month, show monthly revenue
5. Group by category and region (multi-key)
6. Find categories with more than 10 transactions
7. Group by customer, find customer who spent most
8. Group by product, show products sold in each region
9. Group by date range (weekly)
10. Nested grouping: region -> category -> count
*/
```

### Implementation
```csharp
// TODO: Query 1 - By category
var byCategory = transactions
    .GroupBy(t => t.Category)
    .Select(g => new
    {
        Category = g.Key,
        Count = g.Count(),
        Total = g.Sum(t => t.Amount)
    });

foreach (var group in byCategory)
{
    Console.WriteLine($"{group.Category}: {group.Count} transactions, {group.Total:C}");
}

// TODO: Query 2 - By customer

// TODO: Query 3 - By region with average

// TODO: Query 4 - By month
var byMonth = transactions
    .GroupBy(t => new { t.Date.Year, t.Date.Month })
    .Select(g => new
    {
        Year = g.Key.Year,
        Month = g.Key.Month,
        Revenue = g.Sum(t => t.Amount),
        TransactionCount = g.Count()
    })
    .OrderBy(x => x.Year)
    .ThenBy(x => x.Month);

// TODO: Query 5 - Multi-key grouping

// TODO: Query 6 - Filter groups

// TODO: Query 7 - Top spender

// TODO: Query 8 - Products by region

// TODO: Query 9 - Weekly grouping

// TODO: Query 10 - Nested grouping
```

---

## Exercise 2: Join Operations (90 minutes)

### Task
Practice different types of joins.

### Data Setup
```csharp
public class Customer
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string City { get; set; } = string.Empty;
}

public class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public DateTime OrderDate { get; set; }
    public decimal Total { get; set; }
    public string Status { get; set; } = string.Empty;
}

public class OrderItem
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public string Product { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal Price { get; set; }
}

List<Customer> customers = GetCustomers();
List<Order> orders = GetOrders();
List<OrderItem> orderItems = GetOrderItems();
```

### Requirements
```csharp
/*
Implement joins:
1. Inner join: Customers with their orders
2. Left join: All customers (show those without orders)
3. Group join: Customers with order count and total spent
4. Three-way join: Customers -> Orders -> OrderItems
5. Self join: Orders placed on same date
6. Cross join: All customer-product combinations
7. Join with filtering: Customers with completed orders only
8. Join with grouping: Customer order summary by month
*/
```

### Implementation
```csharp
// TODO: Query 1 - Inner join
var customerOrders = from c in customers
                     join o in orders on c.Id equals o.CustomerId
                     select new
                     {
                         c.Name,
                         c.Email,
                         o.OrderDate,
                         o.Total
                     };

// Method syntax
var customerOrders2 = customers.Join(
    orders,
    c => c.Id,
    o => o.CustomerId,
    (c, o) => new { c.Name, o.OrderDate, o.Total }
);

// TODO: Query 2 - Left join
var allCustomers = from c in customers
                   join o in orders on c.Id equals o.CustomerId into customerOrders
                   from o in customerOrders.DefaultIfEmpty()
                   select new
                   {
                       c.Name,
                       OrderId = o?.Id ?? 0,
                       Total = o?.Total ?? 0
                   };

// TODO: Query 3 - Group join with aggregation
var customerSummary = from c in customers
                      join o in orders on c.Id equals o.CustomerId into customerOrders
                      select new
                      {
                          c.Name,
                          OrderCount = customerOrders.Count(),
                          TotalSpent = customerOrders.Sum(o => o.Total)
                      };

// TODO: Query 4 - Three-way join

// TODO: Query 5 - Self join

// TODO: Query 6 - Cross join

// TODO: Query 7 - Join with filter

// TODO: Query 8 - Join with grouping
```

---

## Exercise 3: SelectMany Applications (60 minutes)

### Task
Practice flattening nested collections.

### Data Setup
```csharp
public class School
{
    public string Name { get; set; } = string.Empty;
    public List<Department> Departments { get; set; } = new();
}

public class Department
{
    public string Name { get; set; } = string.Empty;
    public List<Course> Courses { get; set; } = new();
}

public class Course
{
    public string Name { get; set; } = string.Empty;
    public int Credits { get; set; }
    public List<Student> Students { get; set; } = new();
}

List<School> schools = GenerateSchools();
```

### Requirements
```csharp
/*
Implement:
1. All departments across all schools
2. All courses across all departments and schools
3. All students enrolled in any course
4. Courses with department and school information
5. Students with their course and department info
6. Total credits per school
7. Flattened list of all courses with enrollment count
8. Cross-product of departments and courses
*/
```

### Implementation
```csharp
// TODO: Query 1 - All departments
var allDepartments = schools.SelectMany(s => s.Departments);

// TODO: Query 2 - All courses
var allCourses = schools
    .SelectMany(s => s.Departments)
    .SelectMany(d => d.Courses);

// Or in one SelectMany
var allCourses2 = schools
    .SelectMany(s => s.Departments.SelectMany(d => d.Courses));

// TODO: Query 3 - All students

// TODO: Query 4 - Courses with context
var coursesWithInfo = schools.SelectMany(
    s => s.Departments.SelectMany(
        d => d.Courses,
        (dept, course) => new { dept, course }),
    (school, dc) => new
    {
        School = school.Name,
        Department = dc.dept.Name,
        Course = dc.course.Name,
        Credits = dc.course.Credits
    }
);

// Query syntax
var coursesWithInfo2 = from s in schools
                       from d in s.Departments
                       from c in d.Courses
                       select new
                       {
                           School = s.Name,
                           Department = d.Name,
                           Course = c.Name,
                           c.Credits
                       };

// TODO: Query 5 - Students with full context

// TODO: Query 6 - Total credits per school

// TODO: Query 7 - Courses with enrollment

// TODO: Query 8 - Cross-product
```

---

## Exercise 4: Set Operations (45 minutes)

### Task
Work with set operations.

### Data Setup
```csharp
List<string> team1Skills = new() { "C#", "SQL", "Azure", "Git", "Docker" };
List<string> team2Skills = new() { "Python", "SQL", "AWS", "Git", "Kubernetes" };
List<string> team3Skills = new() { "Java", "SQL", "Azure", "Git", "Jenkins" };

List<Product> onlineStore = GetOnlineStoreProducts();
List<Product> physicalStore = GetPhysicalStoreProducts();
```

### Requirements
```csharp
/*
Implement:
1. Skills known by at least one team (Union)
2. Skills common to all teams (Intersect)
3. Skills unique to team1 (Except)
4. Skills that any two teams share
5. Products available in both stores
6. Products only available online
7. Combine all products from both stores (no duplicates)
8. Products with different prices in different stores
*/
```

### Implementation
```csharp
// TODO: Query 1 - All skills
var allSkills = team1Skills
    .Union(team2Skills)
    .Union(team3Skills)
    .OrderBy(s => s);

Console.WriteLine("All Skills:");
foreach (var skill in allSkills)
{
    Console.WriteLine($"  {skill}");
}

// TODO: Query 2 - Common skills
var commonSkills = team1Skills
    .Intersect(team2Skills)
    .Intersect(team3Skills);

// TODO: Query 3 - Team1 unique

// TODO: Query 4 - Shared by any two

// TODO: Query 5 - Both stores
var inBothStores = onlineStore
    .IntersectBy(physicalStore.Select(p => p.Id), p => p.Id);

// TODO: Query 6 - Online only

// TODO: Query 7 - All products combined

// TODO: Query 8 - Price differences
```

---

## Exercise 5: Complex Queries (120 minutes)

### Task
Combine multiple LINQ operations for complex scenarios.

### Data Setup
```csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public int DepartmentId { get; set; }
    public decimal Salary { get; set; }
    public int ManagerId { get; set; }
}

public class Department
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Budget { get; set; }
}

public class Project
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public List<int> EmployeeIds { get; set; } = new();
}

List<Employee> employees = GetEmployees();
List<Department> departments = GetDepartments();
List<Project> projects = GetProjects();
```

### Requirements
```csharp
/*
Create comprehensive queries:

1. Department report:
   - Department name
   - Employee count
   - Total payroll
   - Average salary
   - Budget vs actual spending

2. Employee hierarchy:
   - Employee name
   - Manager name
   - Number of direct reports

3. Project staffing:
   - Project name
   - Number of employees
   - Total cost (sum of salaries)
   - Departments involved

4. Salary analysis:
   - Employees earning above department average
   - Salary distribution by department
   - Top 10% earners

5. Cross-department analysis:
   - Employees working on multiple projects
   - Projects with cross-department teams
   - Department collaboration matrix

Output formatted reports with all information.
*/
```

### Template
```csharp
// TODO: Query 1 - Department report
var departmentReport = from d in departments
                       join e in employees on d.Id equals e.DepartmentId into deptEmployees
                       select new
                       {
                           Department = d.Name,
                           EmployeeCount = deptEmployees.Count(),
                           TotalPayroll = deptEmployees.Sum(e => e.Salary),
                           AverageSerSalary = deptEmployees.Average(e => (double)e.Salary),
                           Budget = d.Budget,
                           Variance = d.Budget - deptEmployees.Sum(e => e.Salary)
                       };

// TODO: Query 2 - Employee hierarchy

// TODO: Query 3 - Project staffing

// TODO: Query 4 - Salary analysis

// TODO: Query 5 - Cross-department analysis

// Print formatted reports
Console.WriteLine("=" 50);
Console.WriteLine("DEPARTMENT REPORT");
Console.WriteLine("=".PadRight(50, '='));
foreach (var dept in departmentReport)
{
    Console.WriteLine($"\n{dept.Department}");
    Console.WriteLine($"  Employees: {dept.EmployeeCount}");
    Console.WriteLine($"  Payroll: {dept.TotalPayroll:C}");
    Console.WriteLine($"  Average: {dept.AverageSalary:C}");
    Console.WriteLine($"  Budget: {dept.Budget:C}");
    Console.WriteLine($"  Variance: {dept.Variance:C}");
}
```

---

## Challenge Exercise 6: E-Commerce Analytics (180 minutes)

### Task
Build comprehensive e-commerce analytics using all advanced LINQ operations.

### Data Models
```csharp
public class Customer { }
public class Product { }
public class Order { }
public class OrderItem { }
public class Review { }
public class Category { }
```

### Requirements
```csharp
/*
Generate complete analytics dashboard:

1. Sales Overview:
   - Total revenue by category
   - Top 10 best-selling products
   - Average order value by customer segment

2. Customer Insights:
   - Customer lifetime value
   - Purchase frequency
   - Customer segmentation (high/medium/low value)

3. Product Analysis:
   - Products never ordered
   - Products with low stock
   - Products by category performance

4. Trend Analysis:
   - Monthly sales trends
   - Category growth
   - Seasonal patterns

5. Review Analytics:
   - Average rating by product
   - Products with no reviews
   - Correlation between reviews and sales

Present all results in professional formatted reports.
*/
```

---

## Self-Study

### Research
1. **LINQ Performance** - When to use AsParallel()
2. **Query Optimization** - Avoiding multiple enumerations
3. **LINQ to XML** - Querying XML documents
4. **LINQ Expressions** - Building dynamic queries

### Practice
- Analyze your own data (files, JSON, etc.)
- Solve LeetCode problems using LINQ
- Explore Entity Framework LINQ queries

---

**Tomorrow**: LINQ to Objects patterns and best practices
