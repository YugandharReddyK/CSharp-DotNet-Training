# Day 27: Practice Exercises

## Exercise 1: E-Commerce Order System (120 minutes)

Build a complete order management system with complex relationships.

### Requirements

Implement customers, orders, order items, products, and addresses with proper relationships.

### Entities

```csharp
public class Customer
{
    public int Id { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string Phone { get; set; } = string.Empty;
    public DateTime RegisteredDate { get; set; }
    
    // Relationships
    public List<Order> Orders { get; set; } = new();
    public List<Address> Addresses { get; set; } = new();
}

public class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public DateTime OrderDate { get; set; }
    public OrderStatus Status { get; set; }
    public decimal Total { get; set; }
    
    // Multiple addresses
    public int ShippingAddressId { get; set; }
    public int? BillingAddressId { get; set; } // Can be null if same as shipping
    
    // Relationships
    public Customer Customer { get; set; } = null!;
    public Address ShippingAddress { get; set; } = null!;
    public Address? BillingAddress { get; set; }
    public List<OrderItem> Items { get; set; } = new();
    public Payment? Payment { get; set; }
}

public class OrderItem
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public int ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
    public decimal Discount { get; set; }
    
    // Relationships
    public Order Order { get; set; } = null!;
    public Product Product { get; set; } = null!;
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Sku { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int Stock { get; set; }
    public int CategoryId { get; set; }
    
    // Relationships
    public Category Category { get; set; } = null!;
    public List<OrderItem> OrderItems { get; set; } = new();
}

public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public int? ParentCategoryId { get; set; } // Self-referencing
    
    // Relationships
    public Category? ParentCategory { get; set; }
    public List<Category> SubCategories { get; set; } = new();
    public List<Product> Products { get; set; } = new();
}

public class Address
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public string Street { get; set; } = string.Empty;
    public string City { get; set; } = string.Empty;
    public string State { get; set; } = string.Empty;
    public string ZipCode { get; set; } = string.Empty;
    public string Country { get; set; } = string.Empty;
    public AddressType Type { get; set; }
    public bool IsDefault { get; set; }
    
    // Relationships
    public Customer Customer { get; set; } = null!;
}

public class Payment
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public PaymentMethod Method { get; set; }
    public decimal Amount { get; set; }
    public DateTime PaymentDate { get; set; }
    public string TransactionId { get; set; } = string.Empty;
    
    // Relationships
    public Order Order { get; set; } = null!;
}

public enum OrderStatus
{
    Pending,
    Processing,
    Shipped,
    Delivered,
    Cancelled
}

public enum AddressType
{
    Shipping,
    Billing,
    Both
}

public enum PaymentMethod
{
    CreditCard,
    DebitCard,
    PayPal,
    BankTransfer
}
```

### TODO: Configure All Relationships

```csharp
public class ECommerceDbContext : DbContext
{
    public ECommerceDbContext(DbContextOptions<ECommerceDbContext> options)
        : base(options)
    {
    }
    
    public DbSet<Customer> Customers { get; set; }
    public DbSet<Order> Orders { get; set; }
    public DbSet<OrderItem> OrderItems { get; set; }
    public DbSet<Product> Products { get; set; }
    public DbSet<Category> Categories { get; set; }
    public DbSet<Address> Addresses { get; set; }
    public DbSet<Payment> Payments { get; set; }
    
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // TODO: Customer relationships
        // - One customer has many orders (Cascade delete)
        // - One customer has many addresses (Cascade delete)
        
        // TODO: Order relationships
        // - Order belongs to one customer (Restrict delete)
        // - Order has one shipping address (Restrict delete)
        // - Order has optional billing address (Restrict delete)
        // - Order has many order items (Cascade delete)
        // - Order has one payment (Cascade delete)
        
        // TODO: OrderItem relationships
        // - OrderItem belongs to one order
        // - OrderItem references one product (Restrict delete)
        // - Composite key on (OrderId, ProductId)?
        
        // TODO: Product relationships
        // - Product belongs to one category (Restrict delete)
        // - Product has many order items
        
        // TODO: Category relationships (Self-referencing)
        // - Category can have parent category
        // - Category can have many subcategories
        // - Use Restrict to prevent cascade delete issues
        
        // TODO: Address relationships
        // - Address belongs to one customer
        
        // TODO: Payment relationships
        // - Payment belongs to one order (One-to-One)
        
        // TODO: Additional configurations
        // - Unique indexes
        // - Property constraints
        // - Default values
    }
}
```

### TODO: Create Migrations

```bash
# TODO: Create and apply initial migration
```

### TODO: Implement Order Service

```csharp
public interface IOrderService
{
    Task<Order> CreateOrderAsync(int customerId, CreateOrderRequest request);
    Task<Order?> GetOrderWithDetailsAsync(int orderId);
    Task<Order> UpdateOrderStatusAsync(int orderId, OrderStatus newStatus);
    Task<Payment> ProcessPaymentAsync(int orderId, ProcessPaymentRequest request);
    Task<List<Order>> GetCustomerOrdersAsync(int customerId);
    Task<decimal> CalculateOrderTotalAsync(int orderId);
}

public class CreateOrderRequest
{
    public List<OrderItemRequest> Items { get; set; } = new();
    public int ShippingAddressId { get; set; }
    public int? BillingAddressId { get; set; }
}

public class OrderItemRequest
{
    public int ProductId { get; set; }
    public int Quantity { get; set; }
}

public class ProcessPaymentRequest
{
    public PaymentMethod Method { get; set; }
    public decimal Amount { get; set; }
    public string TransactionId { get; set; } = string.Empty;
}

public class OrderService : IOrderService
{
    private readonly ECommerceDbContext _context;
    
    public OrderService(ECommerceDbContext context)
    {
        _context = context;
    }
    
    public async Task<Order> CreateOrderAsync(int customerId, CreateOrderRequest request)
    {
        // TODO: Implement
        // 1. Verify customer exists
        // 2. Verify addresses exist and belong to customer
        // 3. Verify all products exist and have sufficient stock
        // 4. Create order with items
        // 5. Reduce product stock
        // 6. Calculate total
        // 7. Save all changes in one transaction
        throw new NotImplementedException();
    }
    
    public async Task<Order?> GetOrderWithDetailsAsync(int orderId)
    {
        // TODO: Load order with all related data:
        // - Customer
        // - Shipping and billing addresses
        // - Order items with products
        // - Payment (if exists)
        throw new NotImplementedException();
    }
    
    public async Task<Order> UpdateOrderStatusAsync(int orderId, OrderStatus newStatus)
    {
        // TODO: Implement with validation
        // - Cannot cancel if already shipped
        // - Cannot ship if not paid
        throw new NotImplementedException();
    }
    
    public async Task<Payment> ProcessPaymentAsync(int orderId, ProcessPaymentRequest request)
    {
        // TODO: Implement
        // 1. Verify order exists and has no payment yet
        // 2. Verify payment amount matches order total
        // 3. Create payment record
        // 4. Update order status to Processing
        throw new NotImplementedException();
    }
    
    public async Task<List<Order>> GetCustomerOrdersAsync(int customerId)
    {
        // TODO: Return all orders for customer with items and products
        // Order by date descending
        throw new NotImplementedException();
    }
    
    public async Task<decimal> CalculateOrderTotalAsync(int orderId)
    {
        // TODO: Calculate: Sum of (quantity * unitPrice - discount) for all items
        throw new NotImplementedException();
    }
}
```

### Tests

```csharp
public class OrderServiceTests
{
    [Fact]
    public async Task CreateOrder_CreatesOrderWithItems()
    {
        // TODO: Test order creation
    }
    
    [Fact]
    public async Task CreateOrder_ReducesProductStock()
    {
        // TODO: Verify stock is reduced
    }
    
    [Fact]
    public async Task CreateOrder_ThrowsWhenInsufficientStock()
    {
        // TODO: Verify exception when stock is insufficient
    }
    
    [Fact]
    public async Task ProcessPayment_UpdatesOrderStatus()
    {
        // TODO: Verify status changes after payment
    }
    
    [Fact]
    public async Task ProcessPayment_ThrowsWhenAmountMismatch()
    {
        // TODO: Verify exception on amount mismatch
    }
}
```

---

## Exercise 2: Blog System with Many-to-Many (90 minutes)

Implement a blog with posts, tags, categories, authors, and comments.

### Entities

```csharp
public class Author
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string? Bio { get; set; }
    
    public List<Post> Posts { get; set; } = new();
}

public class Post
{
    public int Id { get; set; }
    public int AuthorId { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Content { get; set; } = string.Empty;
    public DateTime PublishedDate { get; set; }
    public bool IsPublished { get; set; }
    public int ViewCount { get; set; }
    
    public Author Author { get; set; } = null!;
    public List<Comment> Comments { get; set; } = new();
    public List<Tag> Tags { get; set; } = new(); // Many-to-Many
    public List<Category> Categories { get; set; } = new(); // Many-to-Many
}

public class Tag
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public int UsageCount { get; set; }
    
    public List<Post> Posts { get; set; } = new();
}

public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Slug { get; set; } = string.Empty;
    
    public List<Post> Posts { get; set; } = new();
}

public class Comment
{
    public int Id { get; set; }
    public int PostId { get; set; }
    public int? ParentCommentId { get; set; } // Self-referencing for replies
    public string AuthorName { get; set; } = string.Empty;
    public string AuthorEmail { get; set; } = string.Empty;
    public string Content { get; set; } = string.Empty;
    public DateTime CreatedDate { get; set; }
    public bool IsApproved { get; set; }
    
    public Post Post { get; set; } = null!;
    public Comment? ParentComment { get; set; }
    public List<Comment> Replies { get; set; } = new();
}
```

### TODO: Configure Relationships

```csharp
public class BlogDbContext : DbContext
{
    public DbSet<Author> Authors { get; set; }
    public DbSet<Post> Posts { get; set; }
    public DbSet<Tag> Tags { get; set; }
    public DbSet<Category> Categories { get; set; }
    public DbSet<Comment> Comments { get; set; }
    
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // TODO: Post-Author (One-to-Many)
        
        // TODO: Post-Tag (Many-to-Many with skip navigation)
        // Use join table named "PostTags"
        
        // TODO: Post-Category (Many-to-Many with skip navigation)
        // Use join table named "PostCategories"
        
        // TODO: Post-Comment (One-to-Many with cascade delete)
        
        // TODO: Comment self-referencing (ParentComment-Replies)
        // Use restrict to prevent cascade loops
        
        // TODO: Indexes for performance
        // - Tag.Name (unique)
        // - Category.Slug (unique)
        // - Post.PublishedDate
        // - Post.IsPublished
    }
}
```

### TODO: Implement Blog Service

```csharp
public interface IBlogService
{
    Task<Post> CreatePostAsync(CreatePostRequest request);
    Task<Post> PublishPostAsync(int postId);
    Task<Post?> GetPostWithAllDataAsync(int postId);
    Task<List<Post>> GetPostsByTagAsync(string tagName);
    Task<List<Post>> GetPostsByCategoryAsync(string categorySlug);
    Task AddTagsToPostAsync(int postId, List<string> tagNames);
    Task AddCategoriesToPostAsync(int postId, List<string> categoryNames);
    Task<List<Tag>> GetPopularTagsAsync(int count);
}

public class CreatePostRequest
{
    public int AuthorId { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Content { get; set; } = string.Empty;
    public List<string> Tags { get; set; } = new();
    public List<string> Categories { get; set; } = new();
}

public class BlogService : IBlogService
{
    private readonly BlogDbContext _context;
    
    public BlogService(BlogDbContext context)
    {
        _context = context;
    }
    
    public async Task<Post> CreatePostAsync(CreatePostRequest request)
    {
        // TODO: Create post with tags and categories
        // - Create new tags if they don't exist
        // - Create new categories if they don't exist
        // - Increment tag usage counts
        throw new NotImplementedException();
    }
    
    public async Task<Post> PublishPostAsync(int postId)
    {
        // TODO: Set IsPublished = true and PublishedDate = now
        throw new NotImplementedException();
    }
    
    public async Task<Post?> GetPostWithAllDataAsync(int postId)
    {
        // TODO: Load post with:
        // - Author
        // - Tags
        // - Categories
        // - Comments with replies
        // Increment view count
        throw new NotImplementedException();
    }
    
    public async Task<List<Post>> GetPostsByTagAsync(string tagName)
    {
        // TODO: Find all published posts with given tag
        throw new NotImplementedException();
    }
    
    public async Task<List<Post>> GetPostsByCategoryAsync(string categorySlug)
    {
        // TODO: Find all published posts in category
        throw new NotImplementedException();
    }
    
    public async Task AddTagsToPostAsync(int postId, List<string> tagNames)
    {
        // TODO: Add tags to existing post
        // Create new tags if needed
        throw new NotImplementedException();
    }
    
    public async Task AddCategoriesToPostAsync(int postId, List<string> categoryNames)
    {
        // TODO: Add categories to existing post
        throw new NotImplementedException();
    }
    
    public async Task<List<Tag>> GetPopularTagsAsync(int count)
    {
        // TODO: Return top N tags by usage count
        throw new NotImplementedException();
    }
}
```

---

## Exercise 3: Hierarchical Organization Structure (60 minutes)

Implement a company organizational chart with self-referencing relationships.

### Entities

```csharp
public class Department
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public int? ParentDepartmentId { get; set; }
    
    public Department? ParentDepartment { get; set; }
    public List<Department> SubDepartments { get; set; } = new();
    public List<Employee> Employees { get; set; } = new();
    public Employee? Manager { get; set; }
}

public class Employee
{
    public int Id { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string JobTitle { get; set; } = string.Empty;
    public decimal Salary { get; set; }
    public DateTime HireDate { get; set; }
    
    public int DepartmentId { get; set; }
    public int? ManagerId { get; set; }
    
    public Department Department { get; set; } = null!;
    public Employee? Manager { get; set; }
    public List<Employee> Subordinates { get; set; } = new();
}
```

### TODO: Configure Relationships

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // TODO: Department self-referencing
    // - Use Restrict to prevent cascade delete issues
    
    // TODO: Employee-Department (One-to-Many)
    
    // TODO: Employee self-referencing (Manager-Subordinates)
    // - Use Restrict
    
    // TODO: Department-Manager (One-to-One, optional)
    // - One department has one manager (employee)
}
```

### TODO: Implement Organization Service

```csharp
public interface IOrganizationService
{
    Task<Department> CreateDepartmentAsync(string name, int? parentDepartmentId);
    Task<Employee> HireEmployeeAsync(HireEmployeeRequest request);
    Task AssignManagerAsync(int employeeId, int managerId);
    Task<Department?> GetDepartmentHierarchyAsync(int departmentId);
    Task<Employee?> GetEmployeeWithTeamAsync(int employeeId);
    Task<List<Employee>> GetAllSubordinatesAsync(int managerId);
    Task<List<Department>> GetCompanyStructureAsync(); // All top-level departments with recursion
}

public class OrganizationService : IOrganizationService
{
    private readonly OrganizationDbContext _context;
    
    public OrganizationService(OrganizationDbContext context)
    {
        _context = context;
    }
    
    // TODO: Implement all methods
    // Handle self-referencing queries carefully
    // Use Include/ThenInclude for hierarchical data
}
```

---

## Exercise 4: Cascade Delete Scenarios (45 minutes)

Test and understand different cascade delete behaviors.

### TODO: Create Test Scenarios

```csharp
public class CascadeDeleteTests
{
    [Fact]
    public async Task DeleteBlog_CascadesTo Posts_And_Comments()
    {
        // TODO: Create blog with posts and comments
        // Delete blog
        // Verify all posts and comments are deleted
    }
    
    [Fact]
    public async Task DeleteCategory_Restricted_When_Products_Exist()
    {
        // TODO: Create category with products
        // Try to delete category
        // Verify exception is thrown
    }
    
    [Fact]
    public async Task DeleteCategory_SetNull_Updates_Products()
    {
        // TODO: Configure SetNull behavior
        // Create category with products
        // Delete category
        // Verify products have null CategoryId
    }
    
    [Fact]
    public async Task DeleteStudent_Removes_Enrollments_Only()
    {
        // TODO: Create student with course enrollments
        // Delete student
        // Verify enrollments deleted but courses remain
    }
}
```

---

## Exercise 5: Complex Query with Multiple Relationships (60 minutes)

Build advanced queries across relationships.

### TODO: Implement Report Service

```csharp
public interface IReportService
{
    Task<CustomerOrderReport> GetCustomerReportAsync(int customerId);
    Task<ProductSalesReport> GetProductSalesReportAsync(int productId);
    Task<CategoryPerformanceReport> GetCategoryPerformanceAsync();
    Task<List<TopCustomer>> GetTopCustomersAsync(int count, DateTime from, DateTime to);
}

public class CustomerOrderReport
{
    public int CustomerId { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public int TotalOrders { get; set; }
    public decimal TotalSpent { get; set; }
    public decimal AverageOrderValue { get; set; }
    public DateTime LastOrderDate { get; set; }
    public List<string> FavoriteCategories { get; set; } = new();
}

public class ProductSalesReport
{
    public int ProductId { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public int TotalQuantitySold { get; set; }
    public decimal TotalRevenue { get; set; }
    public int UniqueCustomers { get; set; }
    public int TimesOrdered { get; set; }
}

public class ReportService : IReportService
{
    private readonly ECommerceDbContext _context;
    
    public ReportService(ECommerceDbContext context)
    {
        _context = context;
    }
    
    // TODO: Implement complex queries joining multiple tables
    // Use GroupBy, Select, Include where appropriate
}
```

---

## Submission Checklist

- [ ] All entity relationships configured correctly
- [ ] Migrations created and applied
- [ ] Order service fully implemented and tested
- [ ] Blog service with many-to-many working
- [ ] Organization hierarchy queries working
- [ ] Cascade delete behaviors tested
- [ ] Complex report queries implemented
- [ ] All tests passing
