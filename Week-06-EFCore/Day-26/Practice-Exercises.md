# Day 26: Practice Exercises

## Exercise 1: Library Management System Setup (90 minutes)

Build a complete library management system with EF Core from scratch.

### Requirements

Create a library database with books, authors, members, and loans. Configure entities using Fluent API.

### Entities

```csharp
public class Book
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Isbn { get; set; } = string.Empty;
    public DateTime PublishedDate { get; set; }
    public int Pages { get; set; }
    public string Publisher { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int AvailableCopies { get; set; }
    public int TotalCopies { get; set; }
    public string? Description { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? LastModified { get; set; }
}

public class Author
{
    public int Id { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public DateTime? BirthDate { get; set; }
    public string? Biography { get; set; }
    public string? Country { get; set; }
    public DateTime CreatedAt { get; set; }
}

public class Member
{
    public int Id { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string Phone { get; set; } = string.Empty;
    public DateTime MembershipDate { get; set; }
    public DateTime? MembershipExpiryDate { get; set; }
    public bool IsActive { get; set; }
    public string Address { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
}

public class Loan
{
    public int Id { get; set; }
    public int BookId { get; set; }
    public int MemberId { get; set; }
    public DateTime LoanDate { get; set; }
    public DateTime DueDate { get; set; }
    public DateTime? ReturnDate { get; set; }
    public decimal? LateFee { get; set; }
    public LoanStatus Status { get; set; }
}

public enum LoanStatus
{
    Active,
    Returned,
    Overdue,
    Lost
}
```

### TODO: Implement DbContext with Fluent API

```csharp
public class LibraryDbContext : DbContext
{
    public LibraryDbContext(DbContextOptions<LibraryDbContext> options)
        : base(options)
    {
    }
    
    public DbSet<Book> Books { get; set; }
    public DbSet<Author> Authors { get; set; }
    public DbSet<Member> Members { get; set; }
    public DbSet<Loan> Loans { get; set; }
    
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // TODO: Configure Book entity
        // - Table name: "Books"
        // - Title: Required, max 200 characters, indexed
        // - ISBN: Required, max 13 characters, unique index, format: XXX-X-XXX-XXXXX-X
        // - PublishedDate: Required
        // - Pages: Required, must be positive
        // - Publisher: Required, max 100 characters
        // - Price: decimal(10,2), required
        // - AvailableCopies: Required, must be >= 0
        // - TotalCopies: Required, must be positive
        // - Description: Optional, max 2000 characters
        // - CreatedAt: Required, default GETUTCDATE()
        // - LastModified: Optional, concurrency token
        
        // TODO: Configure Author entity
        // - Table name: "Authors"
        // - FirstName: Required, max 50 characters
        // - LastName: Required, max 50 characters
        // - Composite index on (FirstName, LastName)
        // - BirthDate: Optional
        // - Biography: Optional, max 5000 characters
        // - Country: Optional, max 50 characters
        // - CreatedAt: Required, default GETUTCDATE()
        
        // TODO: Configure Member entity
        // - Table name: "Members"
        // - FirstName: Required, max 50 characters
        // - LastName: Required, max 50 characters
        // - Email: Required, max 100 characters, unique index
        // - Phone: Required, max 20 characters
        // - MembershipDate: Required, default GETUTCDATE()
        // - MembershipExpiryDate: Optional
        // - IsActive: Required, default true
        // - Address: Required, max 200 characters
        // - CreatedAt: Required, default GETUTCDATE()
        // - Index on IsActive
        
        // TODO: Configure Loan entity
        // - Table name: "Loans"
        // - LoanDate: Required, default GETUTCDATE()
        // - DueDate: Required
        // - ReturnDate: Optional
        // - LateFee: Optional, decimal(10,2)
        // - Status: Required, stored as string, default "Active"
        // - Composite index on (MemberId, Status)
        // - Index on DueDate
    }
}
```

### TODO: Configure in Program.cs

```csharp
// appsettings.json
{
  "ConnectionStrings": {
    "LibraryDb": "Server=(localdb)\\mssqllocaldb;Database=LibraryDb;Trusted_Connection=True"
  }
}

// Program.cs
// TODO: Add DbContext to DI container
// TODO: Configure logging for EF Core queries
```

### TODO: Create Initial Migration

```bash
# TODO: Run commands to:
# 1. Add initial migration named "InitialCreate"
# 2. Review generated migration
# 3. Apply migration to database
# 4. Verify database structure
```

### Tests

```csharp
public class LibraryDbContextTests
{
    [Fact]
    public async Task Book_ISBN_MustBeUnique()
    {
        // Arrange
        var options = new DbContextOptionsBuilder<LibraryDbContext>()
            .UseInMemoryDatabase(databaseName: Guid.NewGuid().ToString())
            .Options;
        
        await using var context = new LibraryDbContext(options);
        
        var book1 = new Book { Isbn = "978-0-123-45678-9", Title = "Book 1", /* ... */ };
        var book2 = new Book { Isbn = "978-0-123-45678-9", Title = "Book 2", /* ... */ };
        
        // Act & Assert
        context.Books.Add(book1);
        await context.SaveChangesAsync();
        
        context.Books.Add(book2);
        await Assert.ThrowsAsync<DbUpdateException>(() => context.SaveChangesAsync());
    }
    
    // TODO: Add more tests
}
```

---

## Exercise 2: Book Repository with Advanced Queries (75 minutes)

Implement a repository with comprehensive query operations.

### Repository Interface

```csharp
public interface IBookRepository
{
    Task<Book?> GetByIdAsync(int id);
    Task<Book?> GetByIsbnAsync(string isbn);
    Task<List<Book>> GetAllAsync();
    Task<List<Book>> GetAvailableAsync();
    Task<(List<Book> Books, int TotalCount)> SearchAsync(BookSearchCriteria criteria);
    Task<Book> CreateAsync(Book book);
    Task<Book> UpdateAsync(Book book);
    Task DeleteAsync(int id);
    Task<BookStatistics> GetStatisticsAsync();
}

public class BookSearchCriteria
{
    public string? Title { get; set; }
    public string? Publisher { get; set; }
    public int? MinPages { get; set; }
    public int? MaxPages { get; set; }
    public decimal? MinPrice { get; set; }
    public decimal? MaxPrice { get; set; }
    public DateTime? PublishedAfter { get; set; }
    public DateTime? PublishedBefore { get; set; }
    public bool? OnlyAvailable { get; set; }
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 10;
    public string SortBy { get; set; } = "Title";
    public bool SortDescending { get; set; }
}

public class BookStatistics
{
    public int TotalBooks { get; set; }
    public int AvailableBooks { get; set; }
    public decimal TotalValue { get; set; }
    public decimal AveragePrice { get; set; }
    public int TotalPages { get; set; }
    public string MostExpensiveBook { get; set; } = string.Empty;
    public string LongestBook { get; set; } = string.Empty;
}
```

### TODO: Implement Repository

```csharp
public class BookRepository : IBookRepository
{
    private readonly LibraryDbContext _context;
    
    public BookRepository(LibraryDbContext context)
    {
        _context = context;
    }
    
    public async Task<Book?> GetByIdAsync(int id)
    {
        // TODO: Implement with Find
    }
    
    public async Task<Book?> GetByIsbnAsync(string isbn)
    {
        // TODO: Implement with FirstOrDefault
    }
    
    public async Task<List<Book>> GetAllAsync()
    {
        // TODO: Return all books ordered by title
    }
    
    public async Task<List<Book>> GetAvailableAsync()
    {
        // TODO: Return books with AvailableCopies > 0
    }
    
    public async Task<(List<Book> Books, int TotalCount)> SearchAsync(
        BookSearchCriteria criteria)
    {
        // TODO: Implement advanced search with:
        // - Dynamic filtering based on provided criteria
        // - Pagination
        // - Sorting
        // - Return both results and total count
        
        var query = _context.Books.AsQueryable();
        
        // TODO: Apply filters
        
        // TODO: Get total count
        
        // TODO: Apply sorting
        
        // TODO: Apply pagination
        
        throw new NotImplementedException();
    }
    
    public async Task<Book> CreateAsync(Book book)
    {
        // TODO: Set CreatedAt, add to context, save
    }
    
    public async Task<Book> UpdateAsync(Book book)
    {
        // TODO: Set LastModified, update context, save
    }
    
    public async Task DeleteAsync(int id)
    {
        // TODO: Find and remove book
    }
    
    public async Task<BookStatistics> GetStatisticsAsync()
    {
        // TODO: Calculate all statistics with efficient queries
        // Use Count, Sum, Average, Max, etc.
        // Use Select to project only needed data
    }
}
```

### Tests

```csharp
public class BookRepositoryTests
{
    private LibraryDbContext CreateContext()
    {
        var options = new DbContextOptionsBuilder<LibraryDbContext>()
            .UseInMemoryDatabase(databaseName: Guid.NewGuid().ToString())
            .Options;
        
        return new LibraryDbContext(options);
    }
    
    [Fact]
    public async Task SearchAsync_FiltersByTitle()
    {
        // Arrange
        await using var context = CreateContext();
        var repository = new BookRepository(context);
        
        context.Books.AddRange(
            new Book { Title = "C# Programming", /* ... */ },
            new Book { Title = "Java Programming", /* ... */ },
            new Book { Title = "Python Programming", /* ... */ }
        );
        await context.SaveChangesAsync();
        
        var criteria = new BookSearchCriteria { Title = "C#" };
        
        // Act
        var (books, totalCount) = await repository.SearchAsync(criteria);
        
        // Assert
        Assert.Single(books);
        Assert.Equal("C# Programming", books[0].Title);
        Assert.Equal(1, totalCount);
    }
    
    // TODO: Add more tests for:
    // - Price range filtering
    // - Date range filtering
    // - Pagination
    // - Sorting
    // - Statistics calculation
}
```

---

## Exercise 3: Member and Loan Services (80 minutes)

Implement business logic for member management and book loans.

### Service Interfaces

```csharp
public interface IMemberService
{
    Task<Member> RegisterMemberAsync(RegisterMemberRequest request);
    Task<Member> RenewMembershipAsync(int memberId, int months);
    Task<Member?> GetMemberByEmailAsync(string email);
    Task<List<Member>> GetExpiringMembershipsAsync(int daysAhead);
    Task DeactivateMemberAsync(int memberId);
}

public interface ILoanService
{
    Task<Loan> CheckoutBookAsync(int bookId, int memberId, int loanDays = 14);
    Task<Loan> ReturnBookAsync(int loanId);
    Task<List<Loan>> GetActiveLoansByMemberAsync(int memberId);
    Task<List<Loan>> GetOverdueLoansAsync();
    Task<decimal> CalculateLateFeeAsync(int loanId);
}

public class RegisterMemberRequest
{
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string Phone { get; set; } = string.Empty;
    public string Address { get; set; } = string.Empty;
}
```

### TODO: Implement Member Service

```csharp
public class MemberService : IMemberService
{
    private readonly LibraryDbContext _context;
    
    public MemberService(LibraryDbContext context)
    {
        _context = context;
    }
    
    public async Task<Member> RegisterMemberAsync(RegisterMemberRequest request)
    {
        // TODO: Implement
        // - Check if email already exists
        // - Create member with 1-year membership
        // - Set IsActive = true
        // - Set CreatedAt
        // - Save and return member
        throw new NotImplementedException();
    }
    
    public async Task<Member> RenewMembershipAsync(int memberId, int months)
    {
        // TODO: Implement
        // - Find member
        // - Extend expiry date by specified months
        // - If expired, start from today
        // - Save and return member
        throw new NotImplementedException();
    }
    
    public async Task<Member?> GetMemberByEmailAsync(string email)
    {
        // TODO: Case-insensitive email search
        throw new NotImplementedException();
    }
    
    public async Task<List<Member>> GetExpiringMembershipsAsync(int daysAhead)
    {
        // TODO: Return active members whose membership expires within daysAhead
        // Order by expiry date
        throw new NotImplementedException();
    }
    
    public async Task DeactivateMemberAsync(int memberId)
    {
        // TODO: Set IsActive = false
        // Check if member has active loans first
        throw new NotImplementedException();
    }
}
```

### TODO: Implement Loan Service

```csharp
public class LoanService : ILoanService
{
    private readonly LibraryDbContext _context;
    private const decimal LateFeePerDay = 0.50m;
    
    public LoanService(LibraryDbContext context)
    {
        _context = context;
    }
    
    public async Task<Loan> CheckoutBookAsync(int bookId, int memberId, int loanDays = 14)
    {
        // TODO: Implement
        // - Verify book exists and is available
        // - Verify member exists and is active
        // - Verify member doesn't have overdue loans
        // - Create loan record
        // - Decrease book's AvailableCopies
        // - Save both changes
        // - Return loan
        throw new NotImplementedException();
    }
    
    public async Task<Loan> ReturnBookAsync(int loanId)
    {
        // TODO: Implement
        // - Find loan
        // - Set ReturnDate = now
        // - Calculate and set late fee if overdue
        // - Update status (Returned or Overdue)
        // - Increase book's AvailableCopies
        // - Save changes
        // - Return loan
        throw new NotImplementedException();
    }
    
    public async Task<List<Loan>> GetActiveLoansByMemberAsync(int memberId)
    {
        // TODO: Return active loans for member
        // Order by due date
        throw new NotImplementedException();
    }
    
    public async Task<List<Loan>> GetOverdueLoansAsync()
    {
        // TODO: Return loans where DueDate < today and Status = Active
        // Order by due date (oldest first)
        throw new NotImplementedException();
    }
    
    public async Task<decimal> CalculateLateFeeAsync(int loanId)
    {
        // TODO: Calculate late fee
        // - Find loan
        // - If not returned yet, calculate from DueDate to today
        // - If returned, calculate from DueDate to ReturnDate
        // - Fee = days overdue * LateFeePerDay
        // - Return 0 if not overdue
        throw new NotImplementedException();
    }
}
```

### Tests

```csharp
public class LoanServiceTests
{
    [Fact]
    public async Task CheckoutBook_DecreasesAvailableCopies()
    {
        // TODO: Implement test
    }
    
    [Fact]
    public async Task CheckoutBook_ThrowsWhenBookNotAvailable()
    {
        // TODO: Implement test
    }
    
    [Fact]
    public async Task ReturnBook_IncreasesAvailableCopies()
    {
        // TODO: Implement test
    }
    
    [Fact]
    public async Task ReturnBook_CalculatesLateFee()
    {
        // TODO: Implement test
    }
}
```

---

## Exercise 4: Data Migrations and Seeding (60 minutes)

Add categories for books and seed initial data.

### TODO: Add Category Entity

```csharp
public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public int BookCount { get; set; }
}

// TODO: Add to DbContext
// TODO: Add CategoryId to Book entity (nullable initially)
// TODO: Configure relationship in Fluent API
```

### TODO: Create Migration

```bash
# TODO: Create migration "AddCategoryTable"
# TODO: Review migration
# TODO: Apply migration
```

### TODO: Seed Initial Data

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    base.OnModelCreating(modelBuilder);
    
    // TODO: Seed categories
    modelBuilder.Entity<Category>().HasData(
        new Category { Id = 1, Name = "Fiction", Description = "Fictional works" },
        new Category { Id = 2, Name = "Non-Fiction", Description = "Factual works" },
        new Category { Id = 3, Name = "Science", Description = "Scientific literature" },
        new Category { Id = 4, Name = "Technology", Description = "Technology and computing" },
        new Category { Id = 5, Name = "History", Description = "Historical works" }
    );
    
    // TODO: Seed some sample books
    // TODO: Seed sample authors
    // TODO: Seed sample members
}

// TODO: Create migration "SeedInitialData"
// TODO: Apply migration
```

---

## Exercise 5: Performance Optimization (75 minutes)

Analyze and optimize query performance.

### TODO: Create Performance Tests

```csharp
public class PerformanceTests
{
    [Fact]
    public async Task CompareTrackingVsNoTracking()
    {
        // TODO: Create test database with 1000 books
        // TODO: Query with tracking - measure time
        // TODO: Query with AsNoTracking - measure time
        // TODO: Assert AsNoTracking is faster
        // TODO: Log results
    }
    
    [Fact]
    public async Task CompareProjectionPerformance()
    {
        // TODO: Query full entities - measure time and memory
        // TODO: Query with Select projection - measure time and memory
        // TODO: Assert projection is more efficient
    }
}
```

### TODO: Optimize BookRepository Queries

```csharp
public class BookRepository
{
    // TODO: Add this method and optimize it
    public async Task<List<BookSummaryDto>> GetBookSummariesAsync()
    {
        // ❌ BAD: Loads full entities
        // var books = await _context.Books.ToListAsync();
        // return books.Select(b => new BookSummaryDto { ... }).ToList();
        
        // ✅ GOOD: Projects directly in database
        // return await _context.Books
        //     .Select(b => new BookSummaryDto { ... })
        //     .ToListAsync();
    }
    
    // TODO: Optimize search to use AsNoTracking
    // TODO: Add index hints where beneficial
}

public class BookSummaryDto
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Isbn { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public bool IsAvailable { get; set; }
}
```

### TODO: Add Database Indexes

```csharp
// TODO: Analyze queries and add appropriate indexes
// Consider indexes for:
// - Member.Email (already unique)
// - Book.Title (for search)
// - Loan.Status + Loan.DueDate (for overdue queries)
// - Member.IsActive (for active member queries)

// TODO: Create migration "AddPerformanceIndexes"
```

---

## Bonus Challenge: Concurrency Handling (30 minutes)

Implement optimistic concurrency control.

### TODO: Add RowVersion to Book

```csharp
public class Book
{
    // ... existing properties ...
    
    [Timestamp]
    public byte[] RowVersion { get; set; } = Array.Empty<byte>();
}

// TODO: Create migration
// TODO: Handle DbUpdateConcurrencyException in repository
```

### TODO: Implement Retry Logic

```csharp
public async Task<Book> UpdateWithRetryAsync(Book book, int maxRetries = 3)
{
    for (int i = 0; i < maxRetries; i++)
    {
        try
        {
            // TODO: Implement update with concurrency handling
        }
        catch (DbUpdateConcurrencyException)
        {
            if (i == maxRetries - 1) throw;
            // TODO: Reload entity and retry
        }
    }
    
    throw new Exception("Max retries exceeded");
}
```

---

## Submission Checklist

- [ ] All entities configured with Fluent API
- [ ] Migrations created and applied successfully
- [ ] All repository methods implemented
- [ ] All service methods implemented
- [ ] Tests passing for all services
- [ ] Data seeding working correctly
- [ ] Performance optimizations applied
- [ ] Bonus concurrency handling (optional)
