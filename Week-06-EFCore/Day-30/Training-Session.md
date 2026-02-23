# Day 30: Advanced Patterns & Best Practices

## Training Session (1 hour)

### Session Objectives
- Implement Repository pattern with EF Core
- Apply Unit of Work pattern
- Use Specification pattern for queries
- Create Query Objects for complex queries
- Master EF Core best practices and avoid common pitfalls

---

## Part 1: Repository Pattern (12 minutes)

### Why Repository Pattern?

The Repository pattern provides an abstraction layer between business logic and data access, making code more testable and maintainable.

### Generic Repository

```csharp
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task<IEnumerable<T>> FindAsync(Expression<Func<T, bool>> predicate);
    Task<T> AddAsync(T entity);
    Task AddRangeAsync(IEnumerable<T> entities);
    void Update(T entity);
    void Remove(T entity);
    void RemoveRange(IEnumerable<T> entities);
}

public class Repository<T> : IRepository<T> where T : class
{
    protected readonly DbContext _context;
    protected readonly DbSet<T> _dbSet;
    
    public Repository(DbContext context)
    {
        _context = context;
        _dbSet = context.Set<T>();
    }
    
    public virtual async Task<T?> GetByIdAsync(int id)
    {
        return await _dbSet.FindAsync(id);
    }
    
    public virtual async Task<IEnumerable<T>> GetAllAsync()
    {
        return await _dbSet.ToListAsync();
    }
    
    public virtual async Task<IEnumerable<T>> FindAsync(
        Expression<Func<T, bool>> predicate)
    {
        return await _dbSet.Where(predicate).ToListAsync();
    }
    
    public virtual async Task<T> AddAsync(T entity)
    {
        await _dbSet.AddAsync(entity);
        return entity;
    }
    
    public virtual async Task AddRangeAsync(IEnumerable<T> entities)
    {
        await _dbSet.AddRangeAsync(entities);
    }
    
    public virtual void Update(T entity)
    {
        _dbSet.Update(entity);
    }
    
    public virtual void Remove(T entity)
    {
        _dbSet.Remove(entity);
    }
    
    public virtual void RemoveRange(IEnumerable<T> entities)
    {
        _dbSet.RemoveRange(entities);
    }
}
```

### Specific Repositories

```csharp
public interface IProductRepository : IRepository<Product>
{
    Task<IEnumerable<Product>> GetActiveProductsAsync();
    Task<IEnumerable<Product>> GetProductsByCategoryAsync(int categoryId);
    Task<Product?> GetBySkuAsync(string sku);
    Task<IEnumerable<Product>> SearchAsync(string searchTerm);
    Task<(IEnumerable<Product> Products, int TotalCount)> GetPagedAsync(
        int page, int pageSize);
}

public class ProductRepository : Repository<Product>, IProductRepository
{
    public ProductRepository(ApplicationDbContext context) : base(context)
    {
    }
    
    private ApplicationDbContext AppContext => (ApplicationDbContext)_context;
    
    public async Task<IEnumerable<Product>> GetActiveProductsAsync()
    {
        return await _dbSet
            .Where(p => p.IsActive)
            .OrderBy(p => p.Name)
            .ToListAsync();
    }
    
    public async Task<IEnumerable<Product>> GetProductsByCategoryAsync(int categoryId)
    {
        return await _dbSet
            .Include(p => p.Category)
            .Where(p => p.CategoryId == categoryId)
            .ToListAsync();
    }
    
    public async Task<Product?> GetBySkuAsync(string sku)
    {
        return await _dbSet
            .FirstOrDefaultAsync(p => p.Sku == sku);
    }
    
    public async Task<IEnumerable<Product>> SearchAsync(string searchTerm)
    {
        return await _dbSet
            .Where(p => p.Name.Contains(searchTerm) || 
                       p.Description!.Contains(searchTerm))
            .ToListAsync();
    }
    
    public async Task<(IEnumerable<Product> Products, int TotalCount)> GetPagedAsync(
        int page, int pageSize)
    {
        var query = _dbSet.Where(p => p.IsActive);
        
        var totalCount = await query.CountAsync();
        
        var products = await query
            .OrderBy(p => p.Name)
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();
        
        return (products, totalCount);
    }
}
```

---

## Part 2: Unit of Work Pattern (12 minutes)

### Why Unit of Work?

The Unit of Work pattern coordinates multiple repository operations in a single transaction, ensuring all changes succeed or fail together.

### Unit of Work Interface

```csharp
public interface IUnitOfWork : IDisposable
{
    IProductRepository Products { get; }
    ICategoryRepository Categories { get; }
    IOrderRepository Orders { get; }
    ICustomerRepository Customers { get; }
    
    Task<int> SaveChangesAsync();
    Task BeginTransactionAsync();
    Task CommitTransactionAsync();
    Task RollbackTransactionAsync();
}
```

### Unit of Work Implementation

```csharp
public class UnitOfWork : IUnitOfWork
{
    private readonly ApplicationDbContext _context;
    private IDbContextTransaction? _transaction;
    
    // Lazy initialization of repositories
    private IProductRepository? _productRepository;
    private ICategoryRepository? _categoryRepository;
    private IOrderRepository? _orderRepository;
    private ICustomerRepository? _customerRepository;
    
    public UnitOfWork(ApplicationDbContext context)
    {
        _context = context;
    }
    
    public IProductRepository Products => 
        _productRepository ??= new ProductRepository(_context);
    
    public ICategoryRepository Categories => 
        _categoryRepository ??= new CategoryRepository(_context);
    
    public IOrderRepository Orders => 
        _orderRepository ??= new OrderRepository(_context);
    
    public ICustomerRepository Customers => 
        _customerRepository ??= new CustomerRepository(_context);
    
    public async Task<int> SaveChangesAsync()
    {
        return await _context.SaveChangesAsync();
    }
    
    public async Task BeginTransactionAsync()
    {
        _transaction = await _context.Database.BeginTransactionAsync();
    }
    
    public async Task CommitTransactionAsync()
    {
        try
        {
            await _context.SaveChangesAsync();
            
            if (_transaction != null)
            {
                await _transaction.CommitAsync();
            }
        }
        catch
        {
            await RollbackTransactionAsync();
            throw;
        }
        finally
        {
            if (_transaction != null)
            {
                await _transaction.DisposeAsync();
                _transaction = null;
            }
        }
    }
    
    public async Task RollbackTransactionAsync()
    {
        if (_transaction != null)
        {
            await _transaction.RollbackAsync();
            await _transaction.DisposeAsync();
            _transaction = null;
        }
    }
    
    public void Dispose()
    {
        _transaction?.Dispose();
        _context.Dispose();
    }
}
```

### Using Unit of Work

```csharp
public class OrderService
{
    private readonly IUnitOfWork _unitOfWork;
    
    public OrderService(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }
    
    public async Task<Order> CreateOrderAsync(int customerId, List<OrderItemDto> items)
    {
        await _unitOfWork.BeginTransactionAsync();
        
        try
        {
            // Verify customer exists
            var customer = await _unitOfWork.Customers.GetByIdAsync(customerId);
            if (customer == null)
                throw new Exception("Customer not found");
            
            // Create order
            var order = new Order
            {
                CustomerId = customerId,
                OrderDate = DateTime.UtcNow,
                Status = OrderStatus.Pending
            };
            
            // Add order items and update stock
            foreach (var item in items)
            {
                var product = await _unitOfWork.Products.GetByIdAsync(item.ProductId);
                if (product == null)
                    throw new Exception($"Product {item.ProductId} not found");
                
                if (product.Stock < item.Quantity)
                    throw new Exception($"Insufficient stock for {product.Name}");
                
                order.Items.Add(new OrderItem
                {
                    ProductId = item.ProductId,
                    Quantity = item.Quantity,
                    UnitPrice = product.Price
                });
                
                // Reduce stock
                product.Stock -= item.Quantity;
                _unitOfWork.Products.Update(product);
            }
            
            // Calculate total
            order.Total = order.Items.Sum(i => i.Quantity * i.UnitPrice);
            
            // Save order
            await _unitOfWork.Orders.AddAsync(order);
            
            // Commit transaction
            await _unitOfWork.CommitTransactionAsync();
            
            return order;
        }
        catch
        {
            await _unitOfWork.RollbackTransactionAsync();
            throw;
        }
    }
}

// Register in Program.cs
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();
```

---

## Part 3: Specification Pattern (12 minutes)

### Why Specification Pattern?

The Specification pattern encapsulates query logic into reusable, testable, and composable objects.

### Specification Base

```csharp
public interface ISpecification<T>
{
    Expression<Func<T, bool>>? Criteria { get; }
    List<Expression<Func<T, object>>> Includes { get; }
    List<string> IncludeStrings { get; }
    Expression<Func<T, object>>? OrderBy { get; }
    Expression<Func<T, object>>? OrderByDescending { get; }
    int Take { get; }
    int Skip { get; }
    bool IsPagingEnabled { get; }
}

public abstract class BaseSpecification<T> : ISpecification<T>
{
    public Expression<Func<T, bool>>? Criteria { get; private set; }
    public List<Expression<Func<T, object>>> Includes { get; } = new();
    public List<string> IncludeStrings { get; } = new();
    public Expression<Func<T, object>>? OrderBy { get; private set; }
    public Expression<Func<T, object>>? OrderByDescending { get; private set; }
    public int Take { get; private set; }
    public int Skip { get; private set; }
    public bool IsPagingEnabled { get; private set; }
    
    protected BaseSpecification()
    {
    }
    
    protected BaseSpecification(Expression<Func<T, bool>> criteria)
    {
        Criteria = criteria;
    }
    
    protected void AddInclude(Expression<Func<T, object>> includeExpression)
    {
        Includes.Add(includeExpression);
    }
    
    protected void AddInclude(string includeString)
    {
        IncludeStrings.Add(includeString);
    }
    
    protected void ApplyOrderBy(Expression<Func<T, object>> orderByExpression)
    {
        OrderBy = orderByExpression;
    }
    
    protected void ApplyOrderByDescending(Expression<Func<T, object>> orderByDescExpression)
    {
        OrderByDescending = orderByDescExpression;
    }
    
    protected void ApplyPaging(int skip, int take)
    {
        Skip = skip;
        Take = take;
        IsPagingEnabled = true;
    }
}
```

### Specification Evaluator

```csharp
public static class SpecificationEvaluator<T> where T : class
{
    public static IQueryable<T> GetQuery(
        IQueryable<T> inputQuery,
        ISpecification<T> specification)
    {
        var query = inputQuery;
        
        // Apply criteria
        if (specification.Criteria != null)
        {
            query = query.Where(specification.Criteria);
        }
        
        // Apply includes
        query = specification.Includes.Aggregate(
            query,
            (current, include) => current.Include(include));
        
        query = specification.IncludeStrings.Aggregate(
            query,
            (current, include) => current.Include(include));
        
        // Apply ordering
        if (specification.OrderBy != null)
        {
            query = query.OrderBy(specification.OrderBy);
        }
        else if (specification.OrderByDescending != null)
        {
            query = query.OrderByDescending(specification.OrderByDescending);
        }
        
        // Apply paging
        if (specification.IsPagingEnabled)
        {
            query = query.Skip(specification.Skip).Take(specification.Take);
        }
        
        return query;
    }
}
```

### Concrete Specifications

```csharp
public class ActiveProductsSpecification : BaseSpecification<Product>
{
    public ActiveProductsSpecification() 
        : base(p => p.IsActive)
    {
        AddInclude(p => p.Category);
        ApplyOrderBy(p => p.Name);
    }
}

public class ProductsByCategorySpecification : BaseSpecification<Product>
{
    public ProductsByCategorySpecification(int categoryId)
        : base(p => p.CategoryId == categoryId && p.IsActive)
    {
        AddInclude(p => p.Category);
        ApplyOrderBy(p => p.Name);
    }
}

public class ProductSearchSpecification : BaseSpecification<Product>
{
    public ProductSearchSpecification(string searchTerm, decimal? minPrice, decimal? maxPrice)
    {
        // Build criteria dynamically
        Expression<Func<Product, bool>> criteria = p => p.IsActive;
        
        if (!string.IsNullOrWhiteSpace(searchTerm))
        {
            criteria = p => p.IsActive && 
                (p.Name.Contains(searchTerm) || p.Description!.Contains(searchTerm));
        }
        
        if (minPrice.HasValue)
        {
            var oldCriteria = criteria;
            criteria = p => oldCriteria.Compile()(p) && p.Price >= minPrice.Value;
        }
        
        if (maxPrice.HasValue)
        {
            var oldCriteria = criteria;
            criteria = p => oldCriteria.Compile()(p) && p.Price <= maxPrice.Value;
        }
        
        Criteria = criteria;
        AddInclude(p => p.Category);
        ApplyOrderBy(p => p.Name);
    }
}

public class PagedProductsSpecification : BaseSpecification<Product>
{
    public PagedProductsSpecification(int page, int pageSize)
        : base(p => p.IsActive)
    {
        ApplyPaging((page - 1) * pageSize, pageSize);
        ApplyOrderBy(p => p.Name);
    }
}
```

### Using Specifications in Repository

```csharp
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id);
    Task<IEnumerable<T>> ListAsync(ISpecification<T> spec);
    Task<int> CountAsync(ISpecification<T> spec);
    // ... other methods
}

public class Repository<T> : IRepository<T> where T : class
{
    protected readonly DbContext _context;
    
    public Repository(DbContext context)
    {
        _context = context;
    }
    
    public async Task<IEnumerable<T>> ListAsync(ISpecification<T> spec)
    {
        var query = SpecificationEvaluator<T>.GetQuery(_context.Set<T>().AsQueryable(), spec);
        return await query.ToListAsync();
    }
    
    public async Task<int> CountAsync(ISpecification<T> spec)
    {
        var query = SpecificationEvaluator<T>.GetQuery(_context.Set<T>().AsQueryable(), spec);
        return await query.CountAsync();
    }
}

// Usage
public class ProductService
{
    private readonly IRepository<Product> _productRepository;
    
    public ProductService(IRepository<Product> productRepository)
    {
        _productRepository = productRepository;
    }
    
    public async Task<IEnumerable<Product>> GetActiveProductsAsync()
    {
        var spec = new ActiveProductsSpecification();
        return await _productRepository.ListAsync(spec);
    }
    
    public async Task<IEnumerable<Product>> SearchProductsAsync(
        string searchTerm, decimal? minPrice, decimal? maxPrice)
    {
        var spec = new ProductSearchSpecification(searchTerm, minPrice, maxPrice);
        return await _productRepository.ListAsync(spec);
    }
}
```

---

## Part 4: Query Objects (12 minutes)

### Why Query Objects?

Query Objects encapsulate complex query logic, making queries reusable and testable without the overhead of full specifications.

### Query Object Pattern

```csharp
public interface IQuery<TResult>
{
    Task<TResult> ExecuteAsync(DbContext context);
}

public class GetProductsByPriceRangeQuery : IQuery<List<Product>>
{
    private readonly decimal _minPrice;
    private readonly decimal _maxPrice;
    
    public GetProductsByPriceRangeQuery(decimal minPrice, decimal maxPrice)
    {
        _minPrice = minPrice;
        _maxPrice = maxPrice;
    }
    
    public async Task<List<Product>> ExecuteAsync(DbContext context)
    {
        return await context.Set<Product>()
            .Where(p => p.Price >= _minPrice && p.Price <= _maxPrice)
            .OrderBy(p => p.Price)
            .ToListAsync();
    }
}

public class GetCustomerOrderSummaryQuery : IQuery<CustomerOrderSummary>
{
    private readonly int _customerId;
    
    public GetCustomerOrderSummaryQuery(int customerId)
    {
        _customerId = customerId;
    }
    
    public async Task<CustomerOrderSummary> ExecuteAsync(DbContext context)
    {
        var orders = await context.Set<Order>()
            .Where(o => o.CustomerId == _customerId)
            .Include(o => o.Items)
            .ToListAsync();
        
        return new CustomerOrderSummary
        {
            CustomerId = _customerId,
            TotalOrders = orders.Count,
            TotalSpent = orders.Sum(o => o.Total),
            AverageOrderValue = orders.Average(o => o.Total),
            LastOrderDate = orders.Max(o => o.OrderDate)
        };
    }
}
```

### Query Handler

```csharp
public interface IQueryHandler
{
    Task<TResult> ExecuteAsync<TResult>(IQuery<TResult> query);
}

public class QueryHandler : IQueryHandler
{
    private readonly DbContext _context;
    
    public QueryHandler(DbContext context)
    {
        _context = context;
    }
    
    public async Task<TResult> ExecuteAsync<TResult>(IQuery<TResult> query)
    {
        return await query.ExecuteAsync(_context);
    }
}

// Usage
public class ProductController : ControllerBase
{
    private readonly IQueryHandler _queryHandler;
    
    public ProductController(IQueryHandler queryHandler)
    {
        _queryHandler = queryHandler;
    }
    
    [HttpGet("by-price-range")]
    public async Task<IActionResult> GetByPriceRange(
        [FromQuery] decimal minPrice, 
        [FromQuery] decimal maxPrice)
    {
        var query = new GetProductsByPriceRangeQuery(minPrice, maxPrice);
        var products = await _queryHandler.ExecuteAsync(query);
        return Ok(products);
    }
}
```

---

## Part 5: Best Practices & Common Pitfalls (12 minutes)

### Best Practices

```csharp
public class BestPractices
{
    private readonly ApplicationDbContext _context;
    
    // ✅ DO: Use async/await
    public async Task<Product?> GetProductAsync(int id)
    {
        return await _context.Products.FindAsync(id);
    }
    
    // ❌ DON'T: Block async calls
    public Product? GetProductSync(int id)
    {
        return _context.Products.FindAsync(id).Result; // Deadlock risk!
    }
    
    // ✅ DO: Use AsNoTracking for read-only queries
    public async Task<List<Product>> GetProductsForDisplayAsync()
    {
        return await _context.Products
            .AsNoTracking()
            .ToListAsync();
    }
    
    // ✅ DO: Use Include for related data
    public async Task<Order?> GetOrderWithDetailsAsync(int id)
    {
        return await _context.Orders
            .Include(o => o.Items)
            .ThenInclude(i => i.Product)
            .FirstOrDefaultAsync(o => o.Id == id);
    }
    
    // ❌ DON'T: Use lazy loading in loops (N+1 problem)
    public async Task<List<string>> GetOrderDescriptionsBadAsync()
    {
        var orders = await _context.Orders.ToListAsync();
        return orders.Select(o => $"Order by {o.Customer.Name}").ToList();
        // Each iteration loads Customer separately!
    }
    
    // ✅ DO: Project only needed data
    public async Task<List<ProductDto>> GetProductListAsync()
    {
        return await _context.Products
            .Select(p => new ProductDto
            {
                Id = p.Id,
                Name = p.Name,
                Price = p.Price
            })
            .ToListAsync();
    }
    
    // ❌ DON'T: Load entities then project
    public async Task<List<ProductDto>> GetProductListBadAsync()
    {
        var products = await _context.Products.ToListAsync();
        return products.Select(p => new ProductDto
        {
            Id = p.Id,
            Name = p.Name,
            Price = p.Price
        }).ToList();
    }
    
    // ✅ DO: Batch SaveChanges calls
    public async Task AddProductsEfficientAsync(List<Product> products)
    {
        _context.Products.AddRange(products);
        await _context.SaveChangesAsync(); // Single call
    }
    
    // ❌ DON'T: Call SaveChanges in loop
    public async Task AddProductsInefficient Async(List<Product> products)
    {
        foreach (var product in products)
        {
            _context.Products.Add(product);
            await _context.SaveChangesAsync(); // Multiple database roundtrips!
        }
    }
    
    // ✅ DO: Use transactions for multiple operations
    public async Task TransferProductAsync(int productId, int fromCategoryId, int toCategoryId)
    {
        using var transaction = await _context.Database.BeginTransactionAsync();
        
        try
        {
            var product = await _context.Products.FindAsync(productId);
            product!.CategoryId = toCategoryId;
            
            // Update counts or other related data
            
            await _context.SaveChangesAsync();
            await transaction.CommitAsync();
        }
        catch
        {
            await transaction.RollbackAsync();
            throw;
        }
    }
    
    // ✅ DO: Use Find for primary key lookups
    public async Task<Product?> GetByIdAsync(int id)
    {
        return await _context.Products.FindAsync(id);
        // Checks cache first, then queries database
    }
    
    // ⚠️ Use FirstOrDefault for other queries
    public async Task<Product?> GetBySkuAsync(string sku)
    {
        return await _context.Products
            .FirstOrDefaultAsync(p => p.Sku == sku);
    }
}
```

### Common Pitfalls

```csharp
public class CommonPitfalls
{
    // ❌ PITFALL 1: Cartesian explosion
    public async Task<Order> BadMultipleIncludes(int id)
    {
        return await _context.Orders
            .Include(o => o.Items)      // Collection 1
            .Include(o => o.Shipments)  // Collection 2
            .Include(o => o.Payments)   // Collection 3
            .FirstAsync(o => o.Id == id);
        // Returns Items * Shipments * Payments rows!
    }
    
    // ✅ FIX: Use AsSplitQuery
    public async Task<Order> FixedMultipleIncludes(int id)
    {
        return await _context.Orders
            .Include(o => o.Items)
            .Include(o => o.Shipments)
            .Include(o => o.Payments)
            .AsSplitQuery()
            .FirstAsync(o => o.Id == id);
    }
    
    // ❌ PITFALL 2: Comparing with DateTime.Now in query
    public async Task<List<Order>> BadDateQuery()
    {
        return await _context.Orders
            .Where(o => o.OrderDate > DateTime.Now.AddDays(-7))
            .ToListAsync();
        // DateTime.Now evaluated for each row!
    }
    
    // ✅ FIX: Capture date before query
    public async Task<List<Order>> FixedDateQuery()
    {
        var sevenDaysAgo = DateTime.Now.AddDays(-7);
        return await _context.Orders
            .Where(o => o.OrderDate > sevenDaysAgo)
            .ToListAsync();
    }
    
    // ❌ PITFALL 3: Modifying entities in AsNoTracking query
    public async Task BadNoTrackingUpdate(int id)
    {
        var product = await _context.Products
            .AsNoTracking()
            .FirstAsync(p => p.Id == id);
        
        product.Price = 99.99m;
        await _context.SaveChangesAsync(); // Nothing happens!
    }
    
    // ✅ FIX: Don't use AsNoTracking for updates
    public async Task FixedUpdate(int id)
    {
        var product = await _context.Products.FindAsync(id);
        product!.Price = 99.99m;
        await _context.SaveChangesAsync();
    }
    
    // ❌ PITFALL 4: Disposing context too early
    public async Task<Product> BadDisposal(int id)
    {
        Product product;
        using (var context = new ApplicationDbContext())
        {
            product = await context.Products.FindAsync(id);
        } // Context disposed
        
        // product.Category access will fail!
        return product;
    }
    
    // ✅ FIX: Load all needed data before disposal
    public async Task<Product> FixedDisposal(int id)
    {
        using var context = new ApplicationDbContext();
        return await context.Products
            .Include(p => p.Category)
            .FirstAsync(p => p.Id == id);
    }
}
```

---

## Summary

### Key Takeaways

1. **Repository Pattern**: Abstracts data access, improves testability
2. **Unit of Work**: Coordinates multiple repositories, manages transactions
3. **Specification Pattern**: Encapsulates reusable query logic
4. **Query Objects**: Simplifies complex queries
5. **Best Practices**: Use async, AsNoTracking, Include, projections, batch operations

### Pattern Comparison

| Pattern | Use Case | Complexity | Benefits |
|---------|----------|------------|----------|
| **Generic Repository** | Simple CRUD | Low | Quick setup, basic abstraction |
| **Specific Repository** | Domain queries | Medium | Domain-specific operations |
| **Unit of Work** | Transactions | Medium | Transaction management |
| **Specification** | Reusable queries | High | Composable, testable queries |
| **Query Objects** | Complex reports | Medium | Encapsulated query logic |

### Final Advice

- Start simple, add patterns as needed
- Don't abstract too early
- Test your patterns
- Keep performance in mind
- Use EF Core features wisely

Congratulations on completing Week 6: Entity Framework Core!
