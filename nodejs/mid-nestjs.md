# Nest.js - Developer Learning Path

This guide is for developers with a few years of programming experience who are learning Nest.js. You know how to code and likely have some backend experience, but Nest.js and its patterns are new to you. This guide focuses specifically on Nest.js - for general Node.js and TypeScript topics, refer to `mid.md`.

Make sure you've read `intro.md` first.

---

### 1. Nest.js Core Concepts

Nest.js is an opinionated framework built on top of Express (or optionally Fastify). It provides structure, conventions, and powerful built-in features. If you've used Spring (Java), ASP.NET (C#), or Laravel (PHP), many patterns will feel familiar.

**Key concepts:**
- **Modules** - The fundamental organizational unit. Every Nest application has a root `AppModule`. Features are organized into feature modules (`AuthModule`, `ResourceModule`). A module declares its controllers, providers (services), imports (other modules it depends on), and exports (providers it makes available to other modules).
- **Controllers** - Handle incoming HTTP requests. Decorated with `@Controller('route-prefix')`. Methods are decorated with HTTP method decorators (`@Get()`, `@Post()`, `@Put()`, `@Delete()`, `@Patch()`). Controllers should be thin - parse the request, call a service, return the response.
- **Providers and Services** - Any class decorated with `@Injectable()` is a provider. Services are the most common type - they contain business logic. Providers are registered in a module's `providers` array.
- **The module system enforces feature-folder structure** - Each module is a self-contained feature. This is not a suggestion, it's how the framework works.

```typescript
// resource/resource.module.ts
@Module({
  controllers: [ResourceController],
  providers: [ResourceService, ResourceRepository],
  exports: [ResourceService], // make available to other modules
})
export class ResourceModule {}
```

**Resources:**
- [Nest.js Official Documentation: First Steps](https://docs.nestjs.com/first-steps)
- [Nest.js Official Documentation: Modules](https://docs.nestjs.com/modules)

---

### 2. Dependency Injection

DI is the backbone of Nest.js. Understanding it deeply will make everything else click.

**Key concepts:**
- **How it works** - You declare dependencies in a class constructor. Nest's IoC (Inversion of Control) container resolves and injects them automatically:
  ```typescript
  @Injectable()
  export class ResourceService {
    constructor(private readonly resourceRepository: ResourceRepository) {}
  }
  ```
- **Provider registration** - List providers in the module's `providers` array. Nest instantiates them and manages their lifecycle.
- **Injection scopes:**
  - `DEFAULT` (singleton) - One instance shared across the entire application. This is what you want most of the time.
  - `REQUEST` - New instance per incoming request. Use when a provider needs request-specific data (e.g., the current user). Be aware: request-scoped providers make all their dependents request-scoped too, which impacts performance.
  - `TRANSIENT` - New instance every time it's injected. Rarely needed.
- **Custom providers** - Beyond simple class providers, Nest supports:
  - `useValue` - Provide a specific value (configuration objects, constants)
  - `useFactory` - Create the provider dynamically (async initialization, conditional logic)
  - `useExisting` - Alias one provider to another
- **Injection tokens** - When you can't inject by class type (e.g., interfaces, strings, symbols), use `@Inject('TOKEN')` with a custom token:
  ```typescript
  // Register
  { provide: 'DATABASE_POOL', useFactory: () => createPool(config) }

  // Inject
  constructor(@Inject('DATABASE_POOL') private readonly pool: Pool) {}
  ```

**Resources:**
- [Nest.js: Custom Providers](https://docs.nestjs.com/fundamentals/custom-providers)
- [Nest.js: Injection Scopes](https://docs.nestjs.com/fundamentals/injection-scopes)

---

### 3. Controllers and Routing

Controllers are the HTTP layer. Keep them focused on request/response handling.

**Key concepts:**
- **Route parameters** - `@Param('id')` extracts named route parameters
- **Query parameters** - `@Query('page')` extracts query string values
- **Request body** - `@Body()` extracts the parsed request body
- **Response handling** - By default, return a value and Nest serializes it to JSON with status 200 (or 201 for `@Post()`). Use `@HttpCode(204)` to override.
- **Route grouping** - The controller decorator sets the prefix: `@Controller('resources')` means all routes start with `/resources`.
- **Sub-routes** - Each method decorator adds to the controller prefix:
  ```typescript
  @Controller('resources')
  export class ResourceController {
    @Get()           // GET /resources
    findAll() {}

    @Get(':id')      // GET /resources/:id
    findOne(@Param('id') id: string) {}

    @Post()          // POST /resources
    create(@Body() dto: CreateResourceDto) {}

    @Delete(':id')   // DELETE /resources/:id
    remove(@Param('id') id: string) {}
  }
  ```
- **Versioning** - Nest supports URI versioning (`/v1/resources`), header versioning, and media type versioning out of the box.

**Resources:**
- [Nest.js: Controllers](https://docs.nestjs.com/controllers)
- [Nest.js: Versioning](https://docs.nestjs.com/techniques/versioning)

---

### 4. Pipes - Validation and Transformation

Pipes transform and validate incoming data before it reaches your handler.

**Key concepts:**
- **Built-in ValidationPipe** - The most important pipe. Validates request bodies against DTO classes decorated with `class-validator` decorators:
  ```typescript
  // dto
  export class CreateResourceDto {
    @IsString()
    @MinLength(1)
    name: string;

    @IsOptional()
    @IsString()
    description?: string;
  }

  // main.ts - enable globally
  app.useGlobalPipes(new ValidationPipe({
    whitelist: true,        // strip properties not in the DTO
    forbidNonWhitelisted: true, // throw if unknown properties are sent
    transform: true,        // auto-transform payloads to DTO instances
  }));
  ```
- **`whitelist: true`** - Critical. Strips any properties not defined in the DTO. Without this, clients can send arbitrary fields.
- **`transform: true`** - Automatically transforms plain objects to DTO class instances and converts types (e.g., string `"1"` from a route param to number `1`).
- **ParseIntPipe, ParseUUIDPipe** - Built-in pipes for transforming and validating route parameters:
  ```typescript
  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {}
  ```
- **Custom pipes** - Implement `PipeTransform` for custom transformation or validation logic.
- **class-validator decorators** - `@IsString()`, `@IsEmail()`, `@IsNumber()`, `@MinLength()`, `@MaxLength()`, `@IsEnum()`, `@IsArray()`, `@ValidateNested()`, `@IsOptional()`, `@IsNotEmpty()`. These cover most validation needs.
- **class-transformer** - Works alongside class-validator. `@Transform()` for custom transformations, `@Exclude()` to omit fields from responses, `@Expose()` to control serialization.

**Resources:**
- [Nest.js: Pipes](https://docs.nestjs.com/pipes)
- [Nest.js: Validation](https://docs.nestjs.com/techniques/validation)
- [class-validator documentation](https://github.com/typestack/class-validator)

---

### 5. Guards - Authentication and Authorization

Guards determine whether a request should proceed. They run after middleware but before pipes and interceptors.

**Key concepts:**
- **AuthGuard** - Verifies the user is authenticated. Typically validates a JWT token and attaches the user to the request:
  ```typescript
  @Injectable()
  export class JwtAuthGuard implements CanActivate {
    canActivate(context: ExecutionContext): boolean {
      const request = context.switchToHttp().getRequest();
      const token = this.extractToken(request);
      const user = this.validateToken(token);
      request.user = user;
      return true;
    }
  }
  ```
- **RolesGuard** - Checks if the authenticated user has the required role. Use custom metadata to define required roles:
  ```typescript
  // decorator
  export const Roles = (...roles: string[]) => SetMetadata('roles', roles);

  // usage
  @Roles('admin')
  @Delete(':id')
  remove(@Param('id') id: string) {}
  ```
- **`@UseGuards()`** - Apply guards at the method, controller, or global level.
- **Passport integration** - `@nestjs/passport` integrates Passport.js strategies (JWT, local, Google OAuth) with Nest's guard system. `AuthGuard('jwt')` and `AuthGuard('google')` are common.
- **Custom decorators** - Create a `@CurrentUser()` parameter decorator to extract the user from the request cleanly:
  ```typescript
  export const CurrentUser = createParamDecorator(
    (data: unknown, ctx: ExecutionContext) => {
      return ctx.switchToHttp().getRequest().user;
    },
  );

  // usage
  @Get('profile')
  getProfile(@CurrentUser() user: User) {}
  ```

**Resources:**
- [Nest.js: Guards](https://docs.nestjs.com/guards)
- [Nest.js: Authentication](https://docs.nestjs.com/security/authentication)

---

### 6. Interceptors

Interceptors add logic before and after handler execution. They're powerful for cross-cutting concerns.

**Key concepts:**
- **How they work** - Interceptors implement `NestInterceptor` and use RxJS `Observable` to wrap the handler execution. The `handle()` call represents the route handler.
- **Common use cases:**
  - **Response transformation** - Wrap all responses in a standard format:
    ```typescript
    @Injectable()
    export class TransformInterceptor implements NestInterceptor {
      intercept(context: ExecutionContext, next: CallHandler) {
        return next.handle().pipe(
          map(data => ({ data, timestamp: new Date().toISOString() })),
        );
      }
    }
    ```
  - **Logging** - Log request details and response times
  - **Caching** - Return cached responses without hitting the handler
  - **Timeout** - Fail requests that take too long
- **Execution order** - Guards -> Interceptors (before) -> Pipes -> Handler -> Interceptors (after) -> Exception Filters. Understanding this order is essential for debugging.
- **`@UseInterceptors()`** - Apply at method, controller, or global level.

**Resources:**
- [Nest.js: Interceptors](https://docs.nestjs.com/interceptors)

---

### 7. Exception Filters

Exception filters handle errors thrown during request processing and transform them into HTTP responses.

**Key concepts:**
- **Built-in exceptions** - Nest provides HTTP exception classes: `NotFoundException`, `BadRequestException`, `UnauthorizedException`, `ForbiddenException`, `ConflictException`, `InternalServerErrorException`. Throw them directly from services or controllers:
  ```typescript
  throw new NotFoundException(`Resource with id ${id} not found`);
  ```
- **Custom exception filters** - Catch specific exception types and format the response:
  ```typescript
  @Catch(ValidationError)
  export class ValidationExceptionFilter implements ExceptionFilter {
    catch(exception: ValidationError, host: ArgumentsHost) {
      const ctx = host.switchToHttp();
      const response = ctx.getResponse();
      response.status(422).json({
        error: {
          code: 'VALIDATION_FAILED',
          message: exception.message,
          details: exception.errors,
        },
      });
    }
  }
  ```
- **Domain exceptions** - Create your own exception classes that extend `HttpException` for domain-specific errors (`InsufficientCreditsException`, `DuplicateEmailException`). Map them to appropriate HTTP status codes.
- **Global exception filter** - Catches all unhandled exceptions and returns a consistent error format. Register with `app.useGlobalFilters()`.
- **Operational vs programmer errors** - Operational errors (not found, validation failed, unauthorized) should return clean error responses. Programmer errors (null reference, type error) should log a stack trace and return a generic 500.

**Resources:**
- [Nest.js: Exception Filters](https://docs.nestjs.com/exception-filters)
- [Nest.js: Built-in HTTP Exceptions](https://docs.nestjs.com/exception-filters#built-in-http-exceptions)

---

### 8. Database Integration with TypeORM

Nest has first-class TypeORM integration. This section covers the Nest-specific patterns.

**Key concepts:**
- **`@nestjs/typeorm`** - Register TypeORM in the root module:
  ```typescript
  @Module({
    imports: [
      TypeOrmModule.forRoot({
        type: 'postgres',
        host: 'localhost',
        port: 5432,
        database: 'myapp',
        entities: [User, Resource],
        synchronize: false, // NEVER true in production
      }),
    ],
  })
  export class AppModule {}
  ```
- **`TypeOrmModule.forFeature()`** - Register entities per feature module. This makes the repository available for injection within that module:
  ```typescript
  @Module({
    imports: [TypeOrmModule.forFeature([Resource])],
    controllers: [ResourceController],
    providers: [ResourceService],
  })
  export class ResourceModule {}
  ```
- **Repository injection** - Use `@InjectRepository()` to inject the TypeORM repository:
  ```typescript
  @Injectable()
  export class ResourceService {
    constructor(
      @InjectRepository(Resource)
      private readonly resourceRepo: Repository<Resource>,
    ) {}
  }
  ```
- **Custom repositories** - For complex query logic, create a custom repository class that extends `Repository<Entity>` or wraps the injected repository.
- **Transactions** - Use `DataSource.transaction()` or the `QueryRunner` for manual transaction control when multiple operations must be atomic.
- **Migrations** - Use TypeORM CLI for generating and running migrations. Never use `synchronize: true` outside of early development.

**For Prisma instead:** Use `@prisma/client` directly. Create a `PrismaService` that extends `PrismaClient` and implements `OnModuleInit` (to call `$connect()` on startup). Register it as a global provider or per-module.

**Resources:**
- [Nest.js: Database (TypeORM)](https://docs.nestjs.com/techniques/database)
- [Nest.js: Database (Prisma)](https://docs.nestjs.com/recipes/prisma)

---

### 9. Configuration Management

Nest has a built-in configuration module that handles environment variables, validation, and typed access.

**Key concepts:**
- **`@nestjs/config`** - The official config module. Loads `.env` files and `process.env`:
  ```typescript
  @Module({
    imports: [
      ConfigModule.forRoot({
        isGlobal: true,       // available everywhere without importing
        envFilePath: '.env',
        validationSchema: Joi.object({
          PORT: Joi.number().default(3000),
          DATABASE_URL: Joi.string().required(),
          JWT_SECRET: Joi.string().required(),
        }),
      }),
    ],
  })
  export class AppModule {}
  ```
- **`ConfigService`** - Inject and use to access config values:
  ```typescript
  constructor(private readonly config: ConfigService) {}

  getPort(): number {
    return this.config.get<number>('PORT');
  }
  ```
- **Validation at startup** - The `validationSchema` (using Joi) validates all env vars when the application starts. Missing or invalid values cause the app to fail immediately with a clear error, rather than crashing later with a cryptic message.
- **Namespaced configuration** - For complex config, define configuration factories that group related settings:
  ```typescript
  export default registerAs('database', () => ({
    host: process.env.DB_HOST,
    port: parseInt(process.env.DB_PORT, 10),
  }));
  ```

**Resources:**
- [Nest.js: Configuration](https://docs.nestjs.com/techniques/configuration)

---

### 10. Testing in Nest.js

Nest's architecture makes testing natural. DI means every dependency is mockable.

**Key concepts:**
- **Testing module** - `Test.createTestingModule()` creates an isolated module for testing. Override providers with mocks:
  ```typescript
  const module = await Test.createTestingModule({
    providers: [
      ResourceService,
      {
        provide: ResourceRepository,
        useValue: {
          findOne: jest.fn(),
          create: jest.fn(),
          save: jest.fn(),
        },
      },
    ],
  }).compile();

  service = module.get<ResourceService>(ResourceService);
  repository = module.get<ResourceRepository>(ResourceRepository);
  ```
- **Unit testing services** - Mock all dependencies. Test business logic in isolation. Assert that the right repository methods are called with the right arguments.
- **Unit testing controllers** - Mock the service. Verify that the controller calls the correct service method and returns the expected response.
- **E2E testing** - Use `@nestjs/testing` with `supertest`:
  ```typescript
  const app = moduleFixture.createNestApplication();
  app.useGlobalPipes(new ValidationPipe({ whitelist: true }));
  await app.init();

  await request(app.getHttpServer())
    .post('/resources')
    .send({ name: 'test' })
    .expect(201);
  ```
- **Integration testing** - Use the testing module with real database connections (testcontainers) to test the full flow from service to database.
- **Important:** Apply the same global pipes, guards, and filters in your test app that you use in production. Otherwise your e2e tests won't catch validation or auth issues.

**Resources:**
- [Nest.js: Testing](https://docs.nestjs.com/fundamentals/testing)
- [testcontainers for Node.js](https://github.com/testcontainers/testcontainers-node)

---

### 11. Swagger/OpenAPI Documentation

Nest has excellent built-in Swagger support. Documentation is generated from your decorators and DTOs.

**Key concepts:**
- **Setup** - Install `@nestjs/swagger` and `swagger-ui-express`, then configure in `main.ts`:
  ```typescript
  const config = new DocumentBuilder()
    .setTitle('Resource Management API')
    .setVersion('1.0')
    .addBearerAuth()
    .build();

  const document = SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('api/docs', app, document);
  ```
- **DTO decorators** - `@ApiProperty()` documents each field. If you use `class-validator` decorators and the Swagger plugin, most of this is inferred automatically.
- **Controller decorators:**
  - `@ApiTags('resources')` - Group endpoints
  - `@ApiOperation({ summary: 'Create a resource' })` - Describe an endpoint
  - `@ApiResponse({ status: 201, type: ResourceDto })` - Document responses
  - `@ApiBearerAuth()` - Mark endpoints as requiring authentication
- **The CLI plugin** - Nest's Swagger plugin (`@nestjs/swagger/plugin` in `nest-cli.json`) automatically infers `@ApiProperty()` from TypeScript types. Reduces decorator boilerplate significantly.
- **Keep it accurate** - Since documentation is generated from your actual DTOs and decorators, it stays in sync with your code. This is one of Nest's biggest advantages.

**Resources:**
- [Nest.js: OpenAPI](https://docs.nestjs.com/openapi/introduction)

---

### 12. Middleware, Logging, and Request Lifecycle

Understanding the full request lifecycle in Nest.js helps you know where to put logic.

**Key concepts:**
- **Full request lifecycle:**
  1. Middleware (Express-level, runs first)
  2. Guards (authentication, authorization)
  3. Interceptors (before handler)
  4. Pipes (validation, transformation)
  5. Route handler
  6. Interceptors (after handler)
  7. Exception filters (if an error was thrown)
- **Middleware** - Same as Express middleware. Use for logging, CORS, body parsing, or anything that needs to run before Nest's request pipeline. Register in the module's `configure()` method:
  ```typescript
  export class AppModule implements NestModule {
    configure(consumer: MiddlewareConsumer) {
      consumer.apply(LoggingMiddleware).forRoutes('*');
    }
  }
  ```
- **Logging** - Nest has a built-in `Logger` class. For production, replace it with a custom logger (pino or winston) using Nest's logger interface:
  ```typescript
  const app = await NestFactory.create(AppModule, {
    logger: new PinoLogger(),
  });
  ```
- **Correlation IDs** - Use middleware to generate a request ID (or read from headers), attach it to the request, and include it in all log entries for that request.

**Resources:**
- [Nest.js: Middleware](https://docs.nestjs.com/middleware)
- [Nest.js: Logger](https://docs.nestjs.com/techniques/logger)

---

### 13. Common Patterns and Best Practices

Patterns that come up repeatedly when building real Nest.js applications.

**Key concepts:**
- **DTOs everywhere** - Separate DTOs for create, update, and response. Never expose your database entity directly as an API response. Use `class-transformer` with `@Exclude()` to strip sensitive fields (password hash, internal IDs).
- **Partial updates** - Use `PartialType(CreateResourceDto)` from `@nestjs/mapped-types` to create an update DTO where all fields are optional. Also available: `PickType`, `OmitType`, `IntersectionType`.
- **Pagination** - Create a reusable pagination DTO and a paginated response wrapper:
  ```typescript
  export class PaginationDto {
    @IsOptional()
    @IsInt()
    @Min(1)
    page?: number = 1;

    @IsOptional()
    @IsInt()
    @Min(1)
    @Max(100)
    limit?: number = 20;
  }
  ```
- **Async module configuration** - Use `forRootAsync()` when module configuration depends on injected services (e.g., loading database URL from ConfigService):
  ```typescript
  TypeOrmModule.forRootAsync({
    inject: [ConfigService],
    useFactory: (config: ConfigService) => ({
      type: 'postgres',
      url: config.get('DATABASE_URL'),
    }),
  })
  ```
- **Global vs feature-scoped** - Guards, pipes, filters, and interceptors can be global or scoped. Use global for cross-cutting concerns (validation, error formatting). Use scoped for feature-specific logic (role checks on specific routes).
- **Circular dependencies** - Nest will throw if two modules depend on each other. Use `forwardRef(() => OtherModule)` to resolve circular imports. Better yet, restructure to avoid the circular dependency.

**Resources:**
- [Nest.js: Mapped Types](https://docs.nestjs.com/openapi/mapped-types)
- [Nest.js: Circular Dependency](https://docs.nestjs.com/fundamentals/circular-dependency)

---

## How to Approach the Project

Work fairly independently through the project (`project.md`). Nest.js provides the structure - your job is to use it well.

Pay attention to:
- **Module boundaries** - Each feature is a module. Modules should be cohesive and loosely coupled.
- **The request lifecycle** - Know whether to use a guard, pipe, interceptor, or middleware for each concern.
- **Validation** - Use DTOs with `class-validator` for every endpoint. `whitelist: true` is non-negotiable.
- **DI over manual wiring** - Let Nest manage your dependencies. If you're using `new` to create services, you're doing it wrong.
- **Error handling** - Use Nest's exception classes and filters. Don't catch errors in controllers and manually send responses.

Your mentor will push you on architectural decisions, proper use of Nest's features, and whether you're leveraging the framework or fighting it.
