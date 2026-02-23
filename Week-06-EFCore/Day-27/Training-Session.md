# Day 27: Relationships & Navigation Properties

## Training Session (1 hour)

### Session Objectives
- Master One-to-One, One-to-Many, and Many-to-Many relationships
- Use navigation properties effectively
- Configure cascade delete behavior
- Distinguish required vs optional relationships
- Apply relationship configuration patterns

---

## Part 1: One-to-Many Relationships (12 minutes)

### Basic One-to-Many Setup

```csharp
// One Category has Many Products
public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    
    // Navigation property: Collection
    public List<Product> Products { get; set; } = new();
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    
    // Foreign key
    public int CategoryId { get; set; }
    
    // Navigation property: Reference
    public Category Category { get; set; } = null!;
}

// DbContext configuration
public class ShopDbContext : DbContext
{
    public DbSet<Category> Categories { get; set; }
    public DbSet<Product> Products { get; set; }
    
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // EF Core will detect this automatically, but explicit is better:
        modelBuilder.Entity<Product>()
            .HasOne(p => p.Category)
            .WithMany(c => c.Products)
            .HasForeignKey(p => p.CategoryId);
    }
}
```

### Required vs Optional Relationships

```csharp
// REQUIRED relationship (CategoryId cannot be null)
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    
    public int CategoryId { get; set; } // Non-nullable = required
    public Category Category { get; set; } = null!;
}

// OPTIONAL relationship (CategoryId can be null)
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    
    public int? CategoryId { get; set; } // Nullable = optional
    public Category? Category { get; set; }
}

// Configuration
modelBuilder.Entity<Product>()
    .HasOne(p => p.Category)
    .WithMany(c => c.Products)
    .HasForeignKey(p => p.CategoryId)
    .IsRequired(false); // Make optional in Fluent API
```

### Working with One-to-Many

```csharp
public class CategoryService
{
    private readonly ShopDbContext _context;
    
    public CategoryService(ShopDbContext context)
    {
        _context = context;
    }
    
    // Creating related entities
    public async Task<Category> CreateCategoryWithProductsAsync()
    {
        var category = new Category
        {
            Name = "Electronics",
            Products = new List<Product>
            {
                new Product { Name = "Laptop", Price = 999.99m },
                new Product { Name = "Mouse", Price = 29.99m },
                new Product { Name = "Keyboard", Price = 79.99m }
            }
        };
        
        _context.Categories.Add(category);
        await _context.SaveChangesAsync();
        
        return category; // All products are saved with CategoryId set
    }
    
    // Adding product to existing category
    public async Task AddProductToCategoryAsync(int categoryId, Product product)
    {
        var category = await _context.Categories
            .Include(c => c.Products)
            .FirstOrDefaultAsync(c => c.Id == categoryId);
        
        if (category != null)
        {
            category.Products.Add(product);
            await _context.SaveChangesAsync();
        }
    }
    
    // Alternative: Set foreign key directly
    public async Task AddProductToCategoryAlternativeAsync(int categoryId, Product product)
    {
        product.CategoryId = categoryId;
        _context.Products.Add(product);
        await _context.SaveChangesAsync();
    }
    
    // Querying with navigation properties
    public async Task<List<Category>> GetCategoriesWithProductsAsync()
    {
        return await _context.Categories
            .Include(c => c.Products)
            .ToListAsync();
    }
    
    public async Task<Category?> GetCategoryWithExpensiveProductsAsync(int categoryId)
    {
        return await _context.Categories
            .Include(c => c.Products.Where(p => p.Price > 100))
            .FirstOrDefaultAsync(c => c.Id == categoryId);
    }
}
```

---

## Part 2: One-to-One Relationships (12 minutes)

### One-to-One Setup

```csharp
// One User has One Profile
public class User
{
    public int Id { get; set; }
    public string Username { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    
    // Navigation property
    public UserProfile? Profile { get; set; }
}

public class UserProfile
{
    public int Id { get; set; }
    
    // Foreign key (also primary key)
    public int UserId { get; set; }
    
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public DateTime? BirthDate { get; set; }
    public string? Bio { get; set; }
    public string? AvatarUrl { get; set; }
    
    // Navigation property
    public User User { get; set; } = null!;
}

// Configuration
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<User>()
        .HasOne(u => u.Profile)
        .WithOne(p => p.User)
        .HasForeignKey<UserProfile>(p => p.UserId)
        .OnDelete(DeleteBehavior.Cascade);
    
    // Alternative: Make UserProfile.Id the foreign key
    // modelBuilder.Entity<UserProfile>()
    //     .HasKey(p => p.UserId); // UserId becomes both PK and FK
}
```

### Alternative One-to-One Pattern

```csharp
// Without explicit foreign key in principal
public class Order
{
    public int Id { get; set; }
    public DateTime OrderDate { get; set; }
    public decimal Total { get; set; }
    
    public OrderDetails? Details { get; set; }
}

public class OrderDetails
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    
    public string ShippingAddress { get; set; } = string.Empty;
    public string PaymentMethod { get; set; } = string.Empty;
    public string? SpecialInstructions { get; set; }
    
    public Order Order { get; set; } = null!;
}

// Configuration
modelBuilder.Entity<Order>()
    .HasOne(o => o.Details)
    .WithOne(d => d.Order)
    .HasForeignKey<OrderDetails>(d => d.OrderId);
```

### Working with One-to-One

```csharp
public class UserService
{
    private readonly ShopDbContext _context;
    
    public UserService(ShopDbContext context)
    {
        _context = context;
    }
    
    // Create user with profile
    public async Task<User> CreateUserWithProfileAsync(
        string username, 
        string email,
        string firstName,
        string lastName)
    {
        var user = new User
        {
            Username = username,
            Email = email,
            Profile = new UserProfile
            {
                FirstName = firstName,
                LastName = lastName
            }
        };
        
        _context.Users.Add(user);
        await _context.SaveChangesAsync();
        
        return user;
    }
    
    // Add profile to existing user
    public async Task<UserProfile> AddProfileAsync(int userId, UserProfile profile)
    {
        profile.UserId = userId;
        _context.UserProfiles.Add(profile);
        await _context.SaveChangesAsync();
        
        return profile;
    }
    
    // Query with profile
    public async Task<User?> GetUserWithProfileAsync(int userId)
    {
        return await _context.Users
            .Include(u => u.Profile)
            .FirstOrDefaultAsync(u => u.Id == userId);
    }
}
```

---

## Part 3: Many-to-Many Relationships (12 minutes)

### Many-to-Many with Join Entity (Explicit)

```csharp
// Many Students, Many Courses
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    
    // Navigation: Collection of join entities
    public List<StudentCourse> StudentCourses { get; set; } = new();
}

public class Course
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Code { get; set; } = string.Empty;
    public int Credits { get; set; }
    
    // Navigation: Collection of join entities
    public List<StudentCourse> StudentCourses { get; set; } = new();
}

// Join entity (explicit) - allows extra properties
public class StudentCourse
{
    public int StudentId { get; set; }
    public Student Student { get; set; } = null!;
    
    public int CourseId { get; set; }
    public Course Course { get; set; } = null!;
    
    // Extra properties on the relationship
    public DateTime EnrollmentDate { get; set; }
    public decimal? Grade { get; set; }
    public bool IsCompleted { get; set; }
}

// Configuration
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<StudentCourse>()
        .HasKey(sc => new { sc.StudentId, sc.CourseId }); // Composite key
    
    modelBuilder.Entity<StudentCourse>()
        .HasOne(sc => sc.Student)
        .WithMany(s => s.StudentCourses)
        .HasForeignKey(sc => sc.StudentId);
    
    modelBuilder.Entity<StudentCourse>()
        .HasOne(sc => sc.Course)
        .WithMany(c => c.StudentCourses)
        .HasForeignKey(sc => sc.CourseId);
}
```

### Many-to-Many Skip Navigation (EF Core 5+)

```csharp
// Simpler approach when you don't need extra properties
public class Post
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Content { get; set; } = string.Empty;
    
    // Skip navigation - direct access to related entities
    public List<Tag> Tags { get; set; } = new();
}

public class Tag
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    
    // Skip navigation
    public List<Post> Posts { get; set; } = new();
}

// Configuration (optional - EF Core detects automatically)
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Post>()
        .HasMany(p => p.Tags)
        .WithMany(t => t.Posts)
        .UsingEntity<Dictionary<string, object>>(
            "PostTag", // Join table name
            j => j.HasOne<Tag>().WithMany().HasForeignKey("TagId"),
            j => j.HasOne<Post>().WithMany().HasForeignKey("PostId")
        );
}

// Or with explicit join entity configuration
modelBuilder.Entity<Post>()
    .HasMany(p => p.Tags)
    .WithMany(t => t.Posts)
    .UsingEntity(j => j.ToTable("PostTags"));
```

### Working with Many-to-Many

```csharp
public class EnrollmentService
{
    private readonly ShopDbContext _context;
    
    public EnrollmentService(ShopDbContext context)
    {
        _context = context;
    }
    
    // Enroll student in course (explicit join entity)
    public async Task<StudentCourse> EnrollStudentAsync(int studentId, int courseId)
    {
        var enrollment = new StudentCourse
        {
            StudentId = studentId,
            CourseId = courseId,
            EnrollmentDate = DateTime.UtcNow,
            IsCompleted = false
        };
        
        _context.StudentCourses.Add(enrollment);
        await _context.SaveChangesAsync();
        
        return enrollment;
    }
    
    // Get student with courses
    public async Task<Student?> GetStudentWithCoursesAsync(int studentId)
    {
        return await _context.Students
            .Include(s => s.StudentCourses)
                .ThenInclude(sc => sc.Course)
            .FirstOrDefaultAsync(s => s.Id == studentId);
    }
    
    // Get course with students
    public async Task<Course?> GetCourseWithStudentsAsync(int courseId)
    {
        return await _context.Courses
            .Include(c => c.StudentCourses)
                .ThenInclude(sc => sc.Student)
            .FirstOrDefaultAsync(c => c.Id == courseId);
    }
    
    // Remove enrollment
    public async Task UnenrollStudentAsync(int studentId, int courseId)
    {
        var enrollment = await _context.StudentCourses
            .FirstOrDefaultAsync(sc => 
                sc.StudentId == studentId && sc.CourseId == courseId);
        
        if (enrollment != null)
        {
            _context.StudentCourses.Remove(enrollment);
            await _context.SaveChangesAsync();
        }
    }
}

// Skip navigation example
public class BlogService
{
    private readonly ShopDbContext _context;
    
    public BlogService(ShopDbContext context)
    {
        _context = context;
    }
    
    // Add tags to post
    public async Task AddTagsToPostAsync(int postId, List<string> tagNames)
    {
        var post = await _context.Posts
            .Include(p => p.Tags)
            .FirstOrDefaultAsync(p => p.Id == postId);
        
        if (post == null) return;
        
        foreach (var tagName in tagNames)
        {
            var tag = await _context.Tags
                .FirstOrDefaultAsync(t => t.Name == tagName);
            
            if (tag == null)
            {
                tag = new Tag { Name = tagName };
                _context.Tags.Add(tag);
            }
            
            if (!post.Tags.Contains(tag))
            {
                post.Tags.Add(tag);
            }
        }
        
        await _context.SaveChangesAsync();
    }
    
    // Get posts by tag
    public async Task<List<Post>> GetPostsByTagAsync(string tagName)
    {
        return await _context.Posts
            .Where(p => p.Tags.Any(t => t.Name == tagName))
            .ToListAsync();
    }
}
```

---

## Part 4: Cascade Delete Behavior (12 minutes)

### Delete Behaviors

```csharp
public enum DeleteBehavior
{
    // Cascade: Delete dependents when principal is deleted
    Cascade,
    
    // Restrict: Prevent deletion if dependents exist (throws exception)
    Restrict,
    
    // SetNull: Set foreign key to null in dependents
    SetNull,
    
    // NoAction: Do nothing (may violate database constraints)
    NoAction,
    
    // ClientSetNull: Set FK to null only for tracked entities
    ClientSetNull
}
```

### Cascade Delete Examples

```csharp
// Example entities
public class Blog
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public List<Post> Posts { get; set; } = new();
}

public class Post
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public int BlogId { get; set; }
    public Blog Blog { get; set; } = null!;
    public List<Comment> Comments { get; set; } = new();
}

public class Comment
{
    public int Id { get; set; }
    public string Content { get; set; } = string.Empty;
    public int PostId { get; set; }
    public Post Post { get; set; } = null!;
}

protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // CASCADE: Deleting blog deletes all posts and comments
    modelBuilder.Entity<Blog>()
        .HasMany(b => b.Posts)
        .WithOne(p => p.Blog)
        .OnDelete(DeleteBehavior.Cascade); // Default for required relationships
    
    modelBuilder.Entity<Post>()
        .HasMany(p => p.Comments)
        .WithOne(c => c.Post)
        .OnDelete(DeleteBehavior.Cascade);
    
    // RESTRICT: Cannot delete category if products exist
    modelBuilder.Entity<Category>()
        .HasMany(c => c.Products)
        .WithOne(p => p.Category)
        .OnDelete(DeleteBehavior.Restrict);
    
    // SET NULL: Deleting category sets products.CategoryId to null
    // (Requires nullable foreign key)
    modelBuilder.Entity<Category>()
        .HasMany(c => c.Products)
        .WithOne(p => p.Category)
        .OnDelete(DeleteBehavior.SetNull);
}
```

### Delete Behavior in Action

```csharp
public class DeleteExamples
{
    private readonly ShopDbContext _context;
    
    public DeleteExamples(ShopDbContext context)
    {
        _context = context;
    }
    
    // Cascade delete
    public async Task DeleteBlogCascadeAsync(int blogId)
    {
        var blog = await _context.Blogs.FindAsync(blogId);
        if (blog != null)
        {
            _context.Blogs.Remove(blog);
            await _context.SaveChangesAsync();
            // All posts and comments are automatically deleted
        }
    }
    
    // Restrict delete
    public async Task<bool> TryDeleteCategoryAsync(int categoryId)
    {
        try
        {
            var category = await _context.Categories.FindAsync(categoryId);
            if (category != null)
            {
                _context.Categories.Remove(category);
                await _context.SaveChangesAsync();
                return true;
            }
        }
        catch (DbUpdateException ex)
        {
            // Deletion prevented because products exist
            Console.WriteLine($"Cannot delete: {ex.Message}");
            return false;
        }
        
        return false;
    }
    
    // Set null delete
    public async Task DeleteCategorySetNullAsync(int categoryId)
    {
        var category = await _context.Categories.FindAsync(categoryId);
        if (category != null)
        {
            _context.Categories.Remove(category);
            await _context.SaveChangesAsync();
            // All products' CategoryId is set to null
        }
    }
    
    // Manual cascade (when using Restrict)
    public async Task DeleteCategoryWithProductsAsync(int categoryId)
    {
        var category = await _context.Categories
            .Include(c => c.Products)
            .FirstOrDefaultAsync(c => c.Id == categoryId);
        
        if (category != null)
        {
            // Manually delete products first
            _context.Products.RemoveRange(category.Products);
            _context.Categories.Remove(category);
            await _context.SaveChangesAsync();
        }
    }
}
```

---

## Part 5: Self-Referencing and Complex Relationships (12 minutes)

### Self-Referencing Relationships

```csharp
// Employee hierarchy
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Position { get; set; } = string.Empty;
    
    // Self-referencing foreign key
    public int? ManagerId { get; set; }
    
    // Navigation: Reference to manager
    public Employee? Manager { get; set; }
    
    // Navigation: Collection of subordinates
    public List<Employee> Subordinates { get; set; } = new();
}

// Configuration
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Employee>()
        .HasOne(e => e.Manager)
        .WithMany(e => e.Subordinates)
        .HasForeignKey(e => e.ManagerId)
        .OnDelete(DeleteBehavior.Restrict); // Prevent cascade delete loops
}

// Usage
public class EmployeeService
{
    private readonly ShopDbContext _context;
    
    public EmployeeService(ShopDbContext context)
    {
        _context = context;
    }
    
    public async Task<Employee?> GetEmployeeWithSubordinatesAsync(int employeeId)
    {
        return await _context.Employees
            .Include(e => e.Subordinates)
            .FirstOrDefaultAsync(e => e.Id == employeeId);
    }
    
    public async Task<List<Employee>> GetOrganizationHierarchyAsync()
    {
        // Get all top-level employees (no manager)
        return await _context.Employees
            .Include(e => e.Subordinates)
                .ThenInclude(s => s.Subordinates) // Two levels deep
            .Where(e => e.ManagerId == null)
            .ToListAsync();
    }
}
```

### Multiple Relationships Between Same Entities

```csharp
public class Person
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    
    // Multiple relationships to Address
    public int? HomeAddressId { get; set; }
    public Address? HomeAddress { get; set; }
    
    public int? WorkAddressId { get; set; }
    public Address? WorkAddress { get; set; }
    
    public int? BillingAddressId { get; set; }
    public Address? BillingAddress { get; set; }
}

public class Address
{
    public int Id { get; set; }
    public string Street { get; set; } = string.Empty;
    public string City { get; set; } = string.Empty;
    public string ZipCode { get; set; } = string.Empty;
}

// Configuration
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Person>()
        .HasOne(p => p.HomeAddress)
        .WithMany()
        .HasForeignKey(p => p.HomeAddressId)
        .OnDelete(DeleteBehavior.Restrict);
    
    modelBuilder.Entity<Person>()
        .HasOne(p => p.WorkAddress)
        .WithMany()
        .HasForeignKey(p => p.WorkAddressId)
        .OnDelete(DeleteBehavior.Restrict);
    
    modelBuilder.Entity<Person>()
        .HasOne(p => p.BillingAddress)
        .WithMany()
        .HasForeignKey(p => p.BillingAddressId)
        .OnDelete(DeleteBehavior.Restrict);
}
```

### Composite Foreign Keys

```csharp
public class OrderItem
{
    public int OrderId { get; set; }
    public int ProductId { get; set; }
    
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
    
    public Order Order { get; set; } = null!;
    public Product Product { get; set; } = null!;
}

public class Order
{
    // Composite key
    public int Id { get; set; }
    public int Year { get; set; }
    
    public DateTime OrderDate { get; set; }
    public List<OrderItem> Items { get; set; } = new();
}

// Configuration
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // Composite primary key
    modelBuilder.Entity<Order>()
        .HasKey(o => new { o.Id, o.Year });
    
    // Relationship with composite foreign key
    modelBuilder.Entity<OrderItem>()
        .HasOne(oi => oi.Order)
        .WithMany(o => o.Items)
        .HasForeignKey(oi => new { oi.OrderId });
}
```

---

## Summary

### Key Takeaways

1. **One-to-Many**: Most common relationship, use `HasOne().WithMany()`
2. **One-to-One**: Use `HasOne().WithOne()`, specify `HasForeignKey<Dependent>()`
3. **Many-to-Many**: Use join entity for extra properties, skip navigation for simple cases
4. **Cascade Delete**: Choose behavior based on business rules (Cascade, Restrict, SetNull)
5. **Navigation Properties**: Collection for "many" side, reference for "one" side

### Relationship Configuration Quick Reference

| Pattern | Principal | Dependent | Configuration |
|---------|-----------|-----------|---------------|
| **One-to-Many** | Category | Product | `.HasOne(p => p.Category).WithMany(c => c.Products)` |
| **One-to-One** | User | UserProfile | `.HasOne(u => u.Profile).WithOne(p => p.User)` |
| **Many-to-Many** | Student | Course | `.HasMany(s => s.Courses).WithMany(c => c.Students)` |
| **Self-Ref** | Employee | Employee | `.HasOne(e => e.Manager).WithMany(e => e.Subordinates)` |

### Next Steps

Tomorrow we'll cover:
- Eager loading with Include/ThenInclude
- Lazy loading and explicit loading
- AsNoTracking for performance
- Raw SQL queries
- Query optimization techniques
