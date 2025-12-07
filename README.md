# ECommerce-Using-ASP.net-EntityFramework
## Folders Architecture
ECommerce.Solution/
│
├── src/
│   │
│   ├── ECommerce.Domain/                          # Core Business Layer
│   │   ├── Entities/                              # Domain Entities
│   │   │   ├── User.cs
│   │   │   ├── Product.cs
│   │   │   ├── Order.cs
│   │   │   ├── OrderItem.cs
│   │   │   ├── Category.cs
│   │   │   ├── Brand.cs
│   │   │   ├── Tag.cs
│   │   │   ├── ProductTag.cs
│   │   │   ├── ProductImage.cs
│   │   │   ├── Review.cs
│   │   │   ├── CartItem.cs
│   │   │   ├── Wishlist.cs
│   │   │   ├── Address.cs
│   │   │   └── Payment.cs
│   │   │
│   │   ├── Interfaces/                            # Repository Contracts
│   │   │   ├── IGenericRepository.cs
│   │   │   ├── IUnitOfWork.cs
│   │   │   ├── IProductRepository.cs
│   │   │   ├── IOrderRepository.cs
│   │   │   ├── IUserRepository.cs
│   │   │   ├── ICategoryRepository.cs
│   │   │   ├── IBrandRepository.cs
│   │   │   ├── ICartRepository.cs
│   │   │   ├── IReviewRepository.cs
│   │   │   └── IWishlistRepository.cs
│   │   │
│   │   ├── Enums/                                 # Domain Enumerations
│   │   │   ├── OrderStatus.cs
│   │   │   ├── PaymentStatus.cs
│   │   │   ├── PaymentMethod.cs
│   │   │   └── UserRole.cs
│   │   │
│   │   ├── Exceptions/                            # Domain Exceptions
│   │   │   ├── DomainException.cs
│   │   │   ├── EntityNotFoundException.cs
│   │   │   ├── InvalidOperationException.cs
│   │   │   └── ValidationException.cs
│   │   │
│   │   └── ECommerce.Domain.csproj
│   │
│   ├── ECommerce.Application/                     # Business Logic Layer
│   │   ├── DTOs/                                  # Data Transfer Objects
│   │   │   ├── Product/
│   │   │   │   ├── ProductDto.cs
│   │   │   │   ├── CreateProductDto.cs
│   │   │   │   ├── UpdateProductDto.cs
│   │   │   │   └── ProductDetailsDto.cs
│   │   │   ├── Order/
│   │   │   │   ├── OrderDto.cs
│   │   │   │   ├── CreateOrderDto.cs
│   │   │   │   ├── OrderItemDto.cs
│   │   │   │   └── CreateOrderItemDto.cs
│   │   │   ├── User/
│   │   │   │   ├── UserDto.cs
│   │   │   │   ├── RegisterUserDto.cs
│   │   │   │   ├── LoginDto.cs
│   │   │   │   └── UserProfileDto.cs
│   │   │   ├── Category/
│   │   │   │   ├── CategoryDto.cs
│   │   │   │   └── CreateCategoryDto.cs
│   │   │   ├── Cart/
│   │   │   │   ├── CartDto.cs
│   │   │   │   └── AddToCartDto.cs
│   │   │   └── Common/
│   │   │       ├── PaginatedResult.cs
│   │   │       └── ApiResponse.cs
│   │   │
│   │   ├── Services/                              # Business Services
│   │   │   ├── Interfaces/
│   │   │   │   ├── IProductService.cs
│   │   │   │   ├── IOrderService.cs
│   │   │   │   ├── IUserService.cs
│   │   │   │   ├── IAuthService.cs
│   │   │   │   ├── ICategoryService.cs
│   │   │   │   ├── ICartService.cs
│   │   │   │   ├── IPaymentService.cs
│   │   │   │   └── IEmailService.cs
│   │   │   │
│   │   │   └── Implementations/
│   │   │       ├── ProductService.cs
│   │   │       ├── OrderService.cs
│   │   │       ├── UserService.cs
│   │   │       ├── AuthService.cs
│   │   │       ├── CategoryService.cs
│   │   │       ├── CartService.cs
│   │   │       ├── PaymentService.cs
│   │   │       └── EmailService.cs
│   │   │
│   │   ├── Mappings/                              # AutoMapper Profiles
│   │   │   ├── ProductProfile.cs
│   │   │   ├── OrderProfile.cs
│   │   │   ├── UserProfile.cs
│   │   │   └── CategoryProfile.cs
│   │   │
│   │   ├── Validators/                            # FluentValidation
│   │   │   ├── CreateProductValidator.cs
│   │   │   ├── CreateOrderValidator.cs
│   │   │   ├── RegisterUserValidator.cs
│   │   │   └── LoginValidator.cs
│   │   │
│   │   ├── Helpers/                               # Utility Classes
│   │   │   ├── PaginationHelper.cs
│   │   │   ├── SlugHelper.cs
│   │   │   └── PriceCalculator.cs
│   │   │
│   │   └── ECommerce.Application.csproj
│   │
│   ├── ECommerce.Infrastructure/                  # Data Access Layer
│   │   ├── Data/                                  # Database Context
│   │   │   ├── ApplicationDbContext.cs
│   │   │   │
│   │   │   ├── Configurations/                    # Entity Configurations
│   │   │   │   ├── UserConfiguration.cs
│   │   │   │   ├── ProductConfiguration.cs
│   │   │   │   ├── OrderConfiguration.cs
│   │   │   │   ├── OrderItemConfiguration.cs
│   │   │   │   ├── CategoryConfiguration.cs
│   │   │   │   ├── BrandConfiguration.cs
│   │   │   │   ├── ProductImageConfiguration.cs
│   │   │   │   ├── ReviewConfiguration.cs
│   │   │   │   ├── CartItemConfiguration.cs
│   │   │   │   ├── AddressConfiguration.cs
│   │   │   │   └── PaymentConfiguration.cs
│   │   │   │
│   │   │   └── Seeders/                           # Database Seeders
│   │   │       ├── DatabaseSeeder.cs
│   │   │       ├── UserSeeder.cs
│   │   │       ├── CategorySeeder.cs
│   │   │       └── ProductSeeder.cs
│   │   │
│   │   ├── Repositories/                          # Repository Implementations
│   │   │   ├── GenericRepository.cs
│   │   │   ├── ProductRepository.cs
│   │   │   ├── OrderRepository.cs
│   │   │   ├── UserRepository.cs
│   │   │   ├── CategoryRepository.cs
│   │   │   ├── BrandRepository.cs
│   │   │   ├── CartRepository.cs
│   │   │   ├── ReviewRepository.cs
│   │   │   ├── WishlistRepository.cs
│   │   │   └── UnitOfWork.cs
│   │   │
│   │   ├── Identity/                              # Authentication & Authorization
│   │   │   ├── JwtTokenGenerator.cs
│   │   │   ├── PasswordHasher.cs
│   │   │   └── ClaimsPrincipalFactory.cs
│   │   │
│   │   ├── Migrations/                            # EF Core Migrations
│   │   │   ├── 20250101000000_InitialCreate.cs
│   │   │   └── 20250102000000_AddProductImages.cs
│   │   │
│   │   ├── Services/                              # Infrastructure Services
│   │   │   ├── FileStorageService.cs
│   │   │   ├── BlobStorageService.cs
│   │   │   └── CacheService.cs
│   │   │
│   │   └── ECommerce.Infrastructure.csproj
│   │
│   └── ECommerce.API/                             # Presentation Layer
│       ├── Controllers/                           # API Controllers
│       │   ├── ProductsController.cs
│       │   ├── OrdersController.cs
│       │   ├── UsersController.cs
│       │   ├── AuthController.cs
│       │   ├── CategoriesController.cs
│       │   ├── BrandsController.cs
│       │   ├── CartController.cs
│       │   ├── ReviewsController.cs
│       │   └── WishlistController.cs
│       │
│       ├── Middleware/                            # Custom Middleware
│       │   ├── ExceptionHandlingMiddleware.cs
│       │   ├── RequestLoggingMiddleware.cs
│       │   └── PerformanceMiddleware.cs
│       │
│       ├── Filters/                               # Action Filters
│       │   ├── ValidationFilter.cs
│       │   └── AuthorizationFilter.cs
│       │
│       ├── Extensions/                            # Extension Methods
│       │   ├── ServiceCollectionExtensions.cs
│       │   └── ApplicationBuilderExtensions.cs
│       │
│       ├── Configurations/                        # App Configurations
│       │   ├── SwaggerConfiguration.cs
│       │   ├── CorsConfiguration.cs
│       │   └── JwtConfiguration.cs
│       │
│       ├── wwwroot/                               # Static Files
│       │   ├── images/
│       │   ├── css/
│       │   └── js/
│       │
│       ├── appsettings.json                       # App Settings
│       ├── appsettings.Development.json
│       ├── appsettings.Production.json
│       ├── Program.cs                             # Entry Point
│       └── ECommerce.API.csproj
│
├── tests/                                         # Test Projects
│   ├── ECommerce.UnitTests/
│   │   ├── Services/
│   │   │   ├── ProductServiceTests.cs
│   │   │   ├── OrderServiceTests.cs
│   │   │   └── UserServiceTests.cs
│   │   ├── Repositories/
│   │   │   ├── ProductRepositoryTests.cs
│   │   │   └── OrderRepositoryTests.cs
│   │   └── ECommerce.UnitTests.csproj
│   │
│   ├── ECommerce.IntegrationTests/
│   │   ├── Controllers/
│   │   │   ├── ProductsControllerTests.cs
│   │   │   └── OrdersControllerTests.cs
│   │   ├── Repositories/
│   │   │   └── RepositoryIntegrationTests.cs
│   │   └── ECommerce.IntegrationTests.csproj
│   │
│   └── ECommerce.FunctionalTests/
│       ├── Scenarios/
│       │   ├── OrderPlacementTests.cs
│       │   └── UserRegistrationTests.cs
│       └── ECommerce.FunctionalTests.csproj
│
├── docs/                                          # Documentation
│   ├── API/
│   │   ├── swagger.json
│   │   └── postman_collection.json
│   ├── Architecture/
│   │   ├── architecture-diagram.png
│   │   ├── database-erd.png
│   │   └── deployment-diagram.png
│   └── README.md
│
├── scripts/                                       # Utility Scripts
│   ├── database/
│   │   ├── setup.sql
│   │   └── seed-data.sql
│   ├── deployment/
│   │   ├── deploy.sh
│   │   └── docker-compose.yml
│   └── migrations/
│       └── apply-migrations.sh
│
├── .gitignore
├── .editorconfig
├── README.md
├── LICENSE
└── ECommerce.sln                                  # Solution File


════════════════════════════════════════════════════════════════════════
PROJECT DEPENDENCIES (Reference Flow)
════════════════════════════════════════════════════════════════════════

ECommerce.API
    ↓ (depends on)
    ├── ECommerce.Application
    └── ECommerce.Infrastructure

ECommerce.Application
    ↓ (depends on)
    └── ECommerce.Domain

ECommerce.Infrastructure
    ↓ (depends on)
    └── ECommerce.Domain

ECommerce.Domain
    ↓ (depends on)
    └── Nothing! (Pure business logic, no dependencies)


════════════════════════════════════════════════════════════════════════
KEY PRINCIPLES
════════════════════════════════════════════════════════════════════════

1. DOMAIN LAYER (Core)
   - No dependencies on other projects
   - Contains entities and interfaces only
   - Pure business logic
   - Framework-agnostic

2. APPLICATION LAYER (Use Cases)
   - Depends only on Domain
   - Contains business logic and orchestration
   - Defines DTOs and service interfaces
   - Independent of infrastructure details

3. INFRASTRUCTURE LAYER (Implementation)
   - Implements Domain interfaces
   - Contains EF Core, database, external services
   - Can be swapped without affecting other layers

4. API LAYER (Presentation)
   - Depends on Application and Infrastructure
   - Entry point for HTTP requests
   - Contains controllers and middleware
   - Thin layer, delegates to services


════════════════════════════════════════════════════════════════════════
FILE NAMING CONVENTIONS
════════════════════════════════════════════════════════════════════════

✅ Entities:          Product.cs, Order.cs
✅ Interfaces:        IProductService.cs, IProductRepository.cs
✅ Implementations:   ProductService.cs, ProductRepository.cs
✅ DTOs:              ProductDto.cs, CreateProductDto.cs
✅ Controllers:       ProductsController.cs (plural)
✅ Configurations:    ProductConfiguration.cs
✅ Validators:        CreateProductValidator.cs
✅ Tests:             ProductServiceTests.cs


════════════════════════════════════════════════════════════════════════
CSPROJ REFERENCES EXAMPLE
════════════════════════════════════════════════════════════════════════

<!-- ECommerce.API.csproj -->
<ItemGroup>
  <ProjectReference Include="..\ECommerce.Application\ECommerce.Application.csproj" />
  <ProjectReference Include="..\ECommerce.Infrastructure\ECommerce.Infrastructure.csproj" />
</ItemGroup>

<!-- ECommerce.Application.csproj -->
<ItemGroup>
  <ProjectReference Include="..\ECommerce.Domain\ECommerce.Domain.csproj" />
</ItemGroup>

<!-- ECommerce.Infrastructure.csproj -->
<ItemGroup>
  <ProjectReference Include="..\ECommerce.Domain\ECommerce.Domain.csproj" />
</ItemGroup>

<!-- ECommerce.Domain.csproj -->
<ItemGroup>
  <!-- NO PROJECT REFERENCES - Pure domain logic -->
</ItemGroup>
