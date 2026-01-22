# The Journey of Raj: Part 4 - System Design

*Continuing Raj's journey from Junior to Senior Developer*

---

## Previously...

Raj has mastered SOLID principles, Design Patterns, and Testing. His code is clean, well-tested, and maintainable. Now ShopEasy is growing rapidly - 10x more users than last year. The systems that worked for 1,000 users are breaking at 100,000 users.

It's time for Raj to think bigger. It's time to learn System Design.

---

# Prologue: The Growing Pains

## Month 10 at ShopEasy

ShopEasy appeared on Shark Tank India. The investor deal brought massive publicity. User signups went from 500/day to 50,000/day overnight.

**Monday morning - Chaos:**

```
Alert: Database CPU at 98%
Alert: API response time > 10 seconds
Alert: 5,000 failed requests in the last hour
Alert: Redis connection pool exhausted
```

The Slack channel is on fire:

> **CEO:** "Why is the site so slow? Users are complaining on Twitter!"
> **CTO:** "We're investigating. The database is overwhelmed."
> **Customer Support:** "We've received 200 complaint tickets in the last hour."

Raj's manager Arjun pulls him aside:

> **Arjun:** "Raj, you write great code. But writing code that works and designing systems that SCALE are different skills. Let me teach you System Design."

---

# Part 1: API Design

*"The contract between your system and the world"*

---

## Chapter 1: The Messy API Problem

Raj looks at ShopEasy's current APIs:

```
GET  /getProducts
GET  /fetchUserById?id=123
POST /createNewOrder
POST /api/v1/users/updateUser
GET  /product_details/123
POST /DeleteProduct
GET  /api/orders/getOrdersByUserId/456
```

> **Arjun:** "What's wrong with these APIs?"

> **Raj:** "They... work?"

> **Arjun:** "They work, but they're inconsistent, hard to understand, and will cause problems as we scale. Let me show you proper REST API design."

---

## Chapter 2: RESTful API Design Principles

### REST Fundamentals

> **REST (Representational State Transfer)** treats everything as a **resource** that can be accessed via standard HTTP methods.

```
┌─────────────────────────────────────────────────────────────────────┐
│                     REST FUNDAMENTALS                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  RESOURCES, NOT ACTIONS                                             │
│  ─────────────────────                                              │
│  Bad:  /getProducts, /createOrder, /deleteUser                      │
│  Good: /products, /orders, /users                                   │
│                                                                      │
│  The HTTP method defines the action:                                │
│  GET    = Read                                                      │
│  POST   = Create                                                    │
│  PUT    = Replace entirely                                          │
│  PATCH  = Update partially                                          │
│  DELETE = Remove                                                    │
│                                                                      │
│  NOUNS, NOT VERBS                                                   │
│  ────────────────                                                   │
│  Bad:  /createProduct, /updateProduct                               │
│  Good: POST /products, PATCH /products/123                          │
│                                                                      │
│  PLURAL NOUNS                                                       │
│  ────────────                                                       │
│  Bad:  /product/123, /user/456                                      │
│  Good: /products/123, /users/456                                    │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### The Corrected API Design

```
BEFORE (Messy):                      AFTER (RESTful):
────────────────                     ────────────────

GET  /getProducts                    GET  /products
GET  /fetchUserById?id=123           GET  /users/123
POST /createNewOrder                 POST /orders
POST /updateUser                     PATCH /users/123
GET  /product_details/123            GET  /products/123
POST /DeleteProduct                  DELETE /products/123
GET  /getOrdersByUserId/456          GET  /users/456/orders
```

### Resource Hierarchy

```typescript
// Users and their resources
GET    /users                    // List all users
POST   /users                    // Create a user
GET    /users/123                // Get user 123
PATCH  /users/123                // Update user 123
DELETE /users/123                // Delete user 123

// User's orders (nested resource)
GET    /users/123/orders         // Get all orders for user 123
POST   /users/123/orders         // Create order for user 123
GET    /users/123/orders/456     // Get order 456 for user 123

// User's addresses
GET    /users/123/addresses      // Get user's addresses
POST   /users/123/addresses      // Add new address
PATCH  /users/123/addresses/1    // Update address
DELETE /users/123/addresses/1    // Delete address

// Products
GET    /products                 // List products
GET    /products?category=electronics&sort=price  // Filtered list
GET    /products/789             // Get product 789
GET    /products/789/reviews     // Get reviews for product

// Orders
GET    /orders/456               // Get order details
PATCH  /orders/456               // Update order (e.g., cancel)
GET    /orders/456/items         // Get items in order
GET    /orders/456/tracking      // Get tracking info
```

---

## Chapter 3: API Response Standards

### Consistent Response Structure

```typescript
// Success Response
{
  "success": true,
  "data": {
    "id": "prod_123",
    "name": "Laptop Pro",
    "price": 75000,
    "stock": 50
  },
  "meta": {
    "requestId": "req_abc123",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}

// Success Response (List)
{
  "success": true,
  "data": [
    { "id": "prod_123", "name": "Laptop Pro" },
    { "id": "prod_124", "name": "Laptop Air" }
  ],
  "meta": {
    "requestId": "req_abc124",
    "timestamp": "2024-01-15T10:30:00Z"
  },
  "pagination": {
    "page": 1,
    "limit": 20,
    "totalItems": 156,
    "totalPages": 8,
    "hasNextPage": true,
    "hasPrevPage": false
  }
}

// Error Response
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request data",
    "details": [
      {
        "field": "email",
        "message": "Email format is invalid"
      },
      {
        "field": "price",
        "message": "Price must be a positive number"
      }
    ]
  },
  "meta": {
    "requestId": "req_abc125",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

### HTTP Status Codes

```
┌─────────────────────────────────────────────────────────────────────┐
│                      HTTP STATUS CODES                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  2xx SUCCESS                                                        │
│  ───────────                                                        │
│  200 OK              - Request succeeded                            │
│  201 Created         - Resource created (POST success)              │
│  204 No Content      - Success, no body (DELETE success)            │
│                                                                      │
│  4xx CLIENT ERROR                                                   │
│  ────────────────                                                   │
│  400 Bad Request     - Invalid request data                         │
│  401 Unauthorized    - Not authenticated (no token)                 │
│  403 Forbidden       - Authenticated but not authorized             │
│  404 Not Found       - Resource doesn't exist                       │
│  409 Conflict        - Resource state conflict (duplicate)          │
│  422 Unprocessable   - Validation failed                            │
│  429 Too Many Req    - Rate limit exceeded                          │
│                                                                      │
│  5xx SERVER ERROR                                                   │
│  ────────────────                                                   │
│  500 Internal Error  - Server error (bug)                           │
│  502 Bad Gateway     - Upstream service failed                      │
│  503 Unavailable     - Service temporarily down                     │
│  504 Gateway Timeout - Upstream service timeout                     │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Implementation

```typescript
// src/utils/apiResponse.ts

export class ApiResponse {
  static success<T>(data: T, meta?: object): SuccessResponse<T> {
    return {
      success: true,
      data,
      meta: {
        requestId: generateRequestId(),
        timestamp: new Date().toISOString(),
        ...meta
      }
    };
  }

  static paginated<T>(
    data: T[],
    pagination: PaginationInfo
  ): PaginatedResponse<T> {
    return {
      success: true,
      data,
      meta: {
        requestId: generateRequestId(),
        timestamp: new Date().toISOString()
      },
      pagination
    };
  }

  static error(
    code: string,
    message: string,
    details?: ErrorDetail[],
    statusCode: number = 400
  ): ErrorResponse {
    return {
      success: false,
      error: {
        code,
        message,
        details
      },
      meta: {
        requestId: generateRequestId(),
        timestamp: new Date().toISOString()
      }
    };
  }
}

// Error codes enum
export const ErrorCodes = {
  VALIDATION_ERROR: 'VALIDATION_ERROR',
  NOT_FOUND: 'NOT_FOUND',
  UNAUTHORIZED: 'UNAUTHORIZED',
  FORBIDDEN: 'FORBIDDEN',
  CONFLICT: 'CONFLICT',
  RATE_LIMITED: 'RATE_LIMITED',
  INTERNAL_ERROR: 'INTERNAL_ERROR',
  SERVICE_UNAVAILABLE: 'SERVICE_UNAVAILABLE'
} as const;
```

```typescript
// src/controllers/ProductController.ts

class ProductController {
  async getProducts(req: Request, res: Response) {
    try {
      const { page = 1, limit = 20, category, sort } = req.query;

      const { products, total } = await this.productService.findAll({
        page: Number(page),
        limit: Number(limit),
        category: category as string,
        sort: sort as string
      });

      const pagination = {
        page: Number(page),
        limit: Number(limit),
        totalItems: total,
        totalPages: Math.ceil(total / Number(limit)),
        hasNextPage: Number(page) < Math.ceil(total / Number(limit)),
        hasPrevPage: Number(page) > 1
      };

      res.status(200).json(ApiResponse.paginated(products, pagination));
    } catch (error) {
      this.handleError(error, res);
    }
  }

  async getProduct(req: Request, res: Response) {
    try {
      const { id } = req.params;
      const product = await this.productService.findById(id);

      if (!product) {
        return res.status(404).json(
          ApiResponse.error(
            ErrorCodes.NOT_FOUND,
            `Product with ID ${id} not found`
          )
        );
      }

      res.status(200).json(ApiResponse.success(product));
    } catch (error) {
      this.handleError(error, res);
    }
  }

  async createProduct(req: Request, res: Response) {
    try {
      const validationResult = validateProductInput(req.body);

      if (!validationResult.isValid) {
        return res.status(422).json(
          ApiResponse.error(
            ErrorCodes.VALIDATION_ERROR,
            'Invalid product data',
            validationResult.errors
          )
        );
      }

      const product = await this.productService.create(req.body);

      res.status(201).json(ApiResponse.success(product));
    } catch (error) {
      if (error instanceof DuplicateError) {
        return res.status(409).json(
          ApiResponse.error(
            ErrorCodes.CONFLICT,
            'Product with this SKU already exists'
          )
        );
      }
      this.handleError(error, res);
    }
  }

  async deleteProduct(req: Request, res: Response) {
    try {
      const { id } = req.params;
      await this.productService.delete(id);

      res.status(204).send();
    } catch (error) {
      this.handleError(error, res);
    }
  }

  private handleError(error: Error, res: Response) {
    console.error(error);
    res.status(500).json(
      ApiResponse.error(
        ErrorCodes.INTERNAL_ERROR,
        'An unexpected error occurred'
      )
    );
  }
}
```

---

## Chapter 4: API Versioning

### The Problem

ShopEasy's mobile app uses v1 of the API. A breaking change is needed, but old apps can't be forced to update immediately.

> **Arjun:** "Never break existing clients. Use API versioning so old and new versions can coexist."

### Versioning Strategies

```
┌─────────────────────────────────────────────────────────────────────┐
│                    API VERSIONING STRATEGIES                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1. URL PATH VERSIONING (Recommended for most cases)                │
│     GET /api/v1/products                                            │
│     GET /api/v2/products                                            │
│     ✓ Clear and explicit                                            │
│     ✓ Easy to route                                                 │
│     ✓ Cacheable                                                     │
│                                                                      │
│  2. QUERY PARAMETER                                                 │
│     GET /api/products?version=1                                     │
│     GET /api/products?version=2                                     │
│     ✓ Flexible                                                      │
│     ✗ Easy to forget                                                │
│                                                                      │
│  3. HEADER VERSIONING                                               │
│     GET /api/products                                               │
│     Header: Accept-Version: v1                                      │
│     Header: Accept-Version: v2                                      │
│     ✓ Clean URLs                                                    │
│     ✗ Not visible in browser                                        │
│     ✗ Harder to test                                                │
│                                                                      │
│  4. CONTENT NEGOTIATION                                             │
│     Header: Accept: application/vnd.shopeasy.v1+json                │
│     ✓ RESTful purists prefer this                                   │
│     ✗ Complex to implement                                          │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Implementation: URL Path Versioning

```typescript
// src/routes/index.ts

import { Router } from 'express';
import v1Routes from './v1';
import v2Routes from './v2';

const router = Router();

// Version 1 - Original API
router.use('/api/v1', v1Routes);

// Version 2 - New features, some breaking changes
router.use('/api/v2', v2Routes);

export default router;
```

```typescript
// src/routes/v1/products.ts

import { Router } from 'express';
import { ProductControllerV1 } from '../../controllers/v1/ProductController';

const router = Router();
const controller = new ProductControllerV1();

// V1 response format
// GET /api/v1/products/123
// Response: { id, name, price, description }

router.get('/', controller.getProducts);
router.get('/:id', controller.getProduct);
router.post('/', controller.createProduct);

export default router;
```

```typescript
// src/routes/v2/products.ts

import { Router } from 'express';
import { ProductControllerV2 } from '../../controllers/v2/ProductController';

const router = Router();
const controller = new ProductControllerV2();

// V2 response format (breaking change - different structure)
// GET /api/v2/products/123
// Response: {
//   id,
//   details: { name, description },
//   pricing: { basePrice, salePrice, currency },
//   inventory: { stock, warehouse }
// }

router.get('/', controller.getProducts);
router.get('/:id', controller.getProduct);
router.post('/', controller.createProduct);

export default router;
```

### Version Deprecation

```typescript
// Middleware to warn about deprecated versions
function deprecationWarning(version: string, sunsetDate: string) {
  return (req: Request, res: Response, next: NextFunction) => {
    res.setHeader('Deprecation', `version="${version}"`);
    res.setHeader('Sunset', sunsetDate);
    res.setHeader(
      'Link',
      '</api/v2>; rel="successor-version"'
    );

    // Also include in response body for visibility
    res.locals.deprecationWarning = {
      message: `API ${version} is deprecated and will be removed on ${sunsetDate}`,
      migrateUrl: 'https://docs.shopeasy.com/api/migration-guide'
    };

    next();
  };
}

// Apply to v1 routes
router.use('/api/v1', deprecationWarning('v1', '2025-06-01'), v1Routes);
```

---

## Chapter 5: Authentication & Authorization

### JWT-Based Authentication

```typescript
// src/middleware/auth.ts

import jwt from 'jsonwebtoken';

interface JWTPayload {
  userId: string;
  email: string;
  role: 'customer' | 'admin' | 'vendor';
  iat: number;
  exp: number;
}

export function authenticate(req: Request, res: Response, next: NextFunction) {
  const authHeader = req.headers.authorization;

  if (!authHeader?.startsWith('Bearer ')) {
    return res.status(401).json(
      ApiResponse.error(
        ErrorCodes.UNAUTHORIZED,
        'Authentication required'
      )
    );
  }

  const token = authHeader.split(' ')[1];

  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET!) as JWTPayload;

    // Attach user info to request
    req.user = {
      id: payload.userId,
      email: payload.email,
      role: payload.role
    };

    next();
  } catch (error) {
    if (error instanceof jwt.TokenExpiredError) {
      return res.status(401).json(
        ApiResponse.error(
          ErrorCodes.UNAUTHORIZED,
          'Token has expired'
        )
      );
    }

    return res.status(401).json(
      ApiResponse.error(
        ErrorCodes.UNAUTHORIZED,
        'Invalid token'
      )
    );
  }
}

// Role-based authorization
export function authorize(...allowedRoles: string[]) {
  return (req: Request, res: Response, next: NextFunction) => {
    if (!req.user) {
      return res.status(401).json(
        ApiResponse.error(ErrorCodes.UNAUTHORIZED, 'Authentication required')
      );
    }

    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json(
        ApiResponse.error(
          ErrorCodes.FORBIDDEN,
          'You do not have permission to perform this action'
        )
      );
    }

    next();
  };
}
```

### Usage in Routes

```typescript
// Public routes
router.get('/products', productController.getProducts);
router.get('/products/:id', productController.getProduct);

// Authenticated routes
router.post('/orders', authenticate, orderController.createOrder);
router.get('/profile', authenticate, userController.getProfile);

// Admin only routes
router.post('/products', authenticate, authorize('admin'), productController.createProduct);
router.delete('/products/:id', authenticate, authorize('admin'), productController.deleteProduct);

// Multiple roles
router.get('/reports/sales', authenticate, authorize('admin', 'vendor'), reportController.getSales);
```

---

## Chapter 6: Rate Limiting

### The Problem

After Shark Tank, bots started scraping product data. One IP made 10,000 requests per minute, overwhelming the API.

```typescript
// src/middleware/rateLimiter.ts

import rateLimit from 'express-rate-limit';
import RedisStore from 'rate-limit-redis';
import { redis } from '../config/redis';

// Basic rate limiter - 100 requests per minute
export const basicLimiter = rateLimit({
  windowMs: 60 * 1000, // 1 minute
  max: 100,
  standardHeaders: true,
  legacyHeaders: false,
  message: ApiResponse.error(
    ErrorCodes.RATE_LIMITED,
    'Too many requests, please try again later'
  ),
  // Use Redis for distributed rate limiting (across multiple servers)
  store: new RedisStore({
    sendCommand: (...args: string[]) => redis.call(...args)
  })
});

// Strict limiter for sensitive endpoints
export const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // 5 attempts per 15 minutes
  message: ApiResponse.error(
    ErrorCodes.RATE_LIMITED,
    'Too many login attempts, please try again in 15 minutes'
  ),
  store: new RedisStore({
    sendCommand: (...args: string[]) => redis.call(...args)
  })
});

// Generous limiter for public read endpoints
export const publicLimiter = rateLimit({
  windowMs: 60 * 1000,
  max: 1000, // 1000 requests per minute for product listings
  store: new RedisStore({
    sendCommand: (...args: string[]) => redis.call(...args)
  })
});
```

### Applying Rate Limits

```typescript
// src/routes/index.ts

// Apply different limits to different routes
router.use('/api/v1/auth/login', authLimiter);
router.use('/api/v1/auth/register', authLimiter);

router.use('/api/v1/products', publicLimiter);
router.use('/api/v1/categories', publicLimiter);

router.use('/api/v1/orders', basicLimiter);
router.use('/api/v1/users', basicLimiter);
```

---

# Part 2: Database Design

*"The foundation of your data"*

---

## Chapter 7: The Slow Query Crisis

### The Problem

```sql
-- This query takes 45 seconds!
SELECT * FROM orders
WHERE user_id = 'user_123'
AND status = 'completed'
AND created_at > '2024-01-01'
ORDER BY created_at DESC;
```

The `orders` table has 50 million rows. Without proper design, every query scans the entire table.

> **Arjun:** "Database design is about two things: organizing data correctly (normalization) and accessing it efficiently (indexing). Get these wrong, and no amount of caching will save you."

---

## Chapter 8: Normalization - Organizing Data

### What is Normalization?

> **Normalization** is organizing data to reduce redundancy and improve data integrity.

### The Problem: Denormalized Data

```sql
-- Bad: Denormalized orders table
CREATE TABLE orders (
    id VARCHAR(50) PRIMARY KEY,
    user_id VARCHAR(50),
    user_name VARCHAR(100),        -- Duplicate! Stored in users table
    user_email VARCHAR(100),       -- Duplicate!
    user_phone VARCHAR(20),        -- Duplicate!
    product_id VARCHAR(50),
    product_name VARCHAR(200),     -- Duplicate! Stored in products table
    product_price DECIMAL(10,2),   -- Duplicate!
    product_category VARCHAR(50),  -- Duplicate!
    quantity INT,
    total_amount DECIMAL(10,2),
    shipping_street VARCHAR(200),
    shipping_city VARCHAR(100),
    shipping_pincode VARCHAR(10),
    created_at TIMESTAMP
);
```

**Problems:**
1. **Redundancy:** User name stored in every order (100 orders = 100 copies)
2. **Update anomaly:** User changes name → must update ALL orders
3. **Inconsistency risk:** Some orders have old name, some have new
4. **Wasted space:** Storing same data repeatedly

### Normal Forms

```
┌─────────────────────────────────────────────────────────────────────┐
│                      NORMAL FORMS                                    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1NF (First Normal Form)                                            │
│  ───────────────────────                                            │
│  • Each column contains atomic (indivisible) values                 │
│  • No repeating groups                                              │
│                                                                      │
│  Bad:  products VARCHAR  -- "laptop, mouse, keyboard"               │
│  Good: Separate order_items table with one product per row          │
│                                                                      │
│  2NF (Second Normal Form)                                           │
│  ───────────────────────                                            │
│  • Must be in 1NF                                                   │
│  • All non-key columns depend on the ENTIRE primary key             │
│                                                                      │
│  Bad:  In order_items(order_id, product_id, product_name)           │
│        product_name depends only on product_id, not order_id        │
│  Good: Move product_name to products table                          │
│                                                                      │
│  3NF (Third Normal Form)                                            │
│  ───────────────────────                                            │
│  • Must be in 2NF                                                   │
│  • No transitive dependencies (A→B→C, so remove A→C)                │
│                                                                      │
│  Bad:  orders(id, user_id, user_city, user_pincode)                │
│        user_city depends on user_id, not order                      │
│  Good: Keep only user_id, get city from users table                 │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### The Normalized Design

```sql
-- Users table (single source of truth for user data)
CREATE TABLE users (
    id VARCHAR(50) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- User addresses (one user can have multiple addresses)
CREATE TABLE addresses (
    id VARCHAR(50) PRIMARY KEY,
    user_id VARCHAR(50) NOT NULL REFERENCES users(id),
    type VARCHAR(20) NOT NULL, -- 'shipping', 'billing'
    street VARCHAR(200) NOT NULL,
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100) NOT NULL,
    pincode VARCHAR(10) NOT NULL,
    is_default BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Products table
CREATE TABLE products (
    id VARCHAR(50) PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    price DECIMAL(10,2) NOT NULL,
    category_id VARCHAR(50) REFERENCES categories(id),
    stock INT NOT NULL DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Categories table
CREATE TABLE categories (
    id VARCHAR(50) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    parent_id VARCHAR(50) REFERENCES categories(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Orders table (references users and addresses)
CREATE TABLE orders (
    id VARCHAR(50) PRIMARY KEY,
    user_id VARCHAR(50) NOT NULL REFERENCES users(id),
    shipping_address_id VARCHAR(50) REFERENCES addresses(id),
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    subtotal DECIMAL(10,2) NOT NULL,
    discount DECIMAL(10,2) DEFAULT 0,
    tax DECIMAL(10,2) NOT NULL,
    shipping_cost DECIMAL(10,2) NOT NULL,
    total DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Order items (many-to-many between orders and products)
CREATE TABLE order_items (
    id VARCHAR(50) PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL REFERENCES orders(id),
    product_id VARCHAR(50) NOT NULL REFERENCES products(id),
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,  -- Price at time of order (historical)
    total_price DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### The Trade-off: Joins

Normalization requires joins to get complete data:

```sql
-- Get order with all details
SELECT
    o.id,
    o.status,
    o.total,
    o.created_at,
    u.name AS customer_name,
    u.email AS customer_email,
    a.street,
    a.city,
    a.pincode,
    json_agg(json_build_object(
        'product_id', p.id,
        'product_name', p.name,
        'quantity', oi.quantity,
        'unit_price', oi.unit_price
    )) AS items
FROM orders o
JOIN users u ON o.user_id = u.id
JOIN addresses a ON o.shipping_address_id = a.id
JOIN order_items oi ON o.id = oi.order_id
JOIN products p ON oi.product_id = p.id
WHERE o.id = 'order_123'
GROUP BY o.id, u.name, u.email, a.street, a.city, a.pincode;
```

---

## Chapter 9: Indexing - Making Queries Fast

### What is an Index?

> **Index:** A data structure that improves the speed of data retrieval operations on a database table.

Think of it like a book's index. Without it, you'd read every page to find a topic. With it, you jump directly to the right page.

### How Indexes Work

```
┌─────────────────────────────────────────────────────────────────────┐
│                     WITHOUT INDEX                                    │
│                                                                      │
│  Query: SELECT * FROM orders WHERE user_id = 'user_123'             │
│                                                                      │
│  Database must scan ALL 50 million rows                             │
│  Time: ~45 seconds                                                  │
│                                                                      │
├─────────────────────────────────────────────────────────────────────┤
│                      WITH INDEX                                      │
│                                                                      │
│  Index on user_id is like a sorted lookup table:                    │
│                                                                      │
│  user_id      │ Row Location                                        │
│  ─────────────┼───────────────                                      │
│  user_001     │ Row 45, 892, 1204...                                │
│  user_002     │ Row 12, 553, 9982...                                │
│  user_123     │ Row 234, 567, 890...  ← Jump directly here!         │
│  user_124     │ Row 111, 222, 333...                                │
│                                                                      │
│  Database uses B-tree to find user_123 in O(log n) time            │
│  Time: ~10 milliseconds                                             │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Creating Indexes

```sql
-- Single column index
CREATE INDEX idx_orders_user_id ON orders(user_id);

-- Composite index (multiple columns)
-- Order matters! This helps queries filtering by user_id,
-- or by user_id AND status, but NOT by just status
CREATE INDEX idx_orders_user_status ON orders(user_id, status);

-- Index with sort order (for ORDER BY queries)
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC);

-- Partial index (only index certain rows - saves space)
CREATE INDEX idx_orders_pending ON orders(user_id, created_at)
WHERE status = 'pending';

-- Unique index (also enforces uniqueness)
CREATE UNIQUE INDEX idx_users_email ON users(email);
```

### Which Columns to Index?

```
┌─────────────────────────────────────────────────────────────────────┐
│                    INDEXING GUIDELINES                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ✅ DO INDEX:                                                       │
│  • Primary keys (automatic in most databases)                       │
│  • Foreign keys (user_id, product_id, order_id)                     │
│  • Columns used in WHERE clauses frequently                         │
│  • Columns used in JOIN conditions                                  │
│  • Columns used in ORDER BY (for sorting)                           │
│                                                                      │
│  ❌ DON'T INDEX:                                                    │
│  • Columns with very few unique values (status, boolean)            │
│  • Columns rarely used in queries                                   │
│  • Small tables (full scan is fast enough)                          │
│  • Columns that change very frequently (index rebuild cost)         │
│                                                                      │
│  ⚠️ REMEMBER:                                                       │
│  • Indexes speed up reads but slow down writes                      │
│  • Each insert/update must update the index                         │
│  • Too many indexes = slow writes                                   │
│  • Find the right balance based on your read/write ratio            │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Analyzing Query Performance

```sql
-- Use EXPLAIN to see how a query is executed
EXPLAIN ANALYZE
SELECT * FROM orders
WHERE user_id = 'user_123'
AND status = 'completed'
ORDER BY created_at DESC
LIMIT 10;

-- Output shows:
-- • Whether indexes are used
-- • Estimated vs actual row counts
-- • Execution time
-- • Whether a sequential scan (bad) or index scan (good) is used
```

### ShopEasy's Index Strategy

```sql
-- Orders table indexes
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);
CREATE INDEX idx_orders_user_status_created
    ON orders(user_id, status, created_at DESC);

-- Order items indexes
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
CREATE INDEX idx_order_items_product_id ON order_items(product_id);

-- Products indexes
CREATE INDEX idx_products_category_id ON products(category_id);
CREATE INDEX idx_products_name ON products(name);  -- For search
CREATE INDEX idx_products_price ON products(price);  -- For price filtering

-- Full-text search index (PostgreSQL)
CREATE INDEX idx_products_search ON products
    USING gin(to_tsvector('english', name || ' ' || description));

-- Users indexes
CREATE UNIQUE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);
```

---

## Chapter 10: When to Denormalize

> **Arjun:** "Normalization is the default. But sometimes, for performance, we intentionally denormalize. The key is knowing when."

### Strategic Denormalization

```sql
-- Problem: Getting order count for each user requires a join every time
SELECT u.*, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id;
-- Slow with millions of orders!

-- Solution: Denormalize by adding order_count to users table
ALTER TABLE users ADD COLUMN order_count INT DEFAULT 0;
ALTER TABLE users ADD COLUMN total_spent DECIMAL(12,2) DEFAULT 0;
ALTER TABLE users ADD COLUMN last_order_at TIMESTAMP;

-- Update these when orders change (via triggers or application code)
```

```typescript
// Application-level denormalization
class OrderService {
  async createOrder(orderData: CreateOrderData): Promise<Order> {
    const order = await this.orderRepository.create(orderData);

    // Update denormalized fields
    await this.userRepository.updateStats(orderData.userId, {
      $inc: { orderCount: 1, totalSpent: order.total },
      $set: { lastOrderAt: new Date() }
    });

    return order;
  }
}
```

### When to Denormalize

| Scenario | Denormalize? |
|----------|-------------|
| Read-heavy, write-light | Consider it |
| Frequently computed aggregates | Yes (store the result) |
| Data that rarely changes | Yes (low sync overhead) |
| Real-time dashboards | Yes (pre-compute) |
| Write-heavy workloads | Avoid (too much sync) |
| Rapidly changing data | Avoid (hard to keep in sync) |

---

# Part 3: Caching

*"The fastest database query is the one you don't make"*

---

## Chapter 11: The Performance Breakthrough

### Before Caching

```
User Request → API Server → Database Query → Response
                              ↑
                         ~200ms average
                         50,000 queries/min
                         Database CPU: 95%
```

### After Caching

```
User Request → API Server → Cache Hit? → Response (~5ms)
                              ↓ (miss)
                           Database → Cache Store → Response
                              ↑
                         Only ~5,000 queries/min (90% cache hit)
                         Database CPU: 30%
```

---

## Chapter 12: Redis Fundamentals

### What is Redis?

> **Redis** is an in-memory data store used as a database, cache, and message broker. It's extremely fast because data lives in RAM.

### Setting Up Redis

```typescript
// src/config/redis.ts

import Redis from 'ioredis';

export const redis = new Redis({
  host: process.env.REDIS_HOST || 'localhost',
  port: parseInt(process.env.REDIS_PORT || '6379'),
  password: process.env.REDIS_PASSWORD,
  db: parseInt(process.env.REDIS_DB || '0'),
  retryDelayOnFailover: 100,
  maxRetriesPerRequest: 3
});

redis.on('connect', () => {
  console.log('Connected to Redis');
});

redis.on('error', (error) => {
  console.error('Redis error:', error);
});
```

### Basic Redis Operations

```typescript
// String operations
await redis.set('key', 'value');
await redis.set('key', 'value', 'EX', 3600); // Expires in 1 hour
const value = await redis.get('key');

// JSON storage (common pattern)
await redis.set('user:123', JSON.stringify(user));
const user = JSON.parse(await redis.get('user:123') || '{}');

// Hash operations (for objects)
await redis.hset('user:123', 'name', 'Raj');
await redis.hset('user:123', 'email', 'raj@example.com');
await redis.hgetall('user:123'); // { name: 'Raj', email: 'raj@example.com' }

// List operations
await redis.lpush('recent:products', 'prod_123');
await redis.lrange('recent:products', 0, 9); // Get 10 most recent

// Set operations
await redis.sadd('user:123:favorites', 'prod_456');
await redis.sismember('user:123:favorites', 'prod_456'); // true/false

// Sorted sets (for leaderboards, rankings)
await redis.zadd('product:views', 100, 'prod_123');
await redis.zadd('product:views', 250, 'prod_456');
await redis.zrevrange('product:views', 0, 9, 'WITHSCORES'); // Top 10
```

---

## Chapter 13: Caching Strategies

### Cache-Aside (Lazy Loading)

The most common pattern. Application manages the cache.

```typescript
// src/services/ProductService.ts

class ProductService {
  private readonly CACHE_TTL = 3600; // 1 hour

  async getProduct(productId: string): Promise<Product | null> {
    const cacheKey = `product:${productId}`;

    // 1. Try to get from cache
    const cached = await redis.get(cacheKey);
    if (cached) {
      return JSON.parse(cached);
    }

    // 2. Cache miss - fetch from database
    const product = await this.productRepository.findById(productId);

    if (product) {
      // 3. Store in cache for next time
      await redis.set(cacheKey, JSON.stringify(product), 'EX', this.CACHE_TTL);
    }

    return product;
  }

  async updateProduct(productId: string, data: UpdateProductData): Promise<Product> {
    // 1. Update database
    const product = await this.productRepository.update(productId, data);

    // 2. Invalidate cache (delete, don't update)
    await redis.del(`product:${productId}`);

    // 3. Also invalidate any list caches that might include this product
    await redis.del('products:featured');
    await redis.del(`products:category:${product.categoryId}`);

    return product;
  }
}
```

### Write-Through

Cache is updated whenever database is updated.

```typescript
class ProductService {
  async updateProduct(productId: string, data: UpdateProductData): Promise<Product> {
    // 1. Update database
    const product = await this.productRepository.update(productId, data);

    // 2. Update cache (write-through)
    await redis.set(
      `product:${productId}`,
      JSON.stringify(product),
      'EX',
      this.CACHE_TTL
    );

    return product;
  }
}
```

### Time-Based Expiration

```typescript
// Different TTLs for different data
const CACHE_CONFIG = {
  // Static data - cache longer
  categories: 24 * 60 * 60,      // 24 hours
  productDetails: 60 * 60,       // 1 hour

  // Dynamic data - cache shorter
  productStock: 5 * 60,          // 5 minutes
  prices: 15 * 60,               // 15 minutes

  // User-specific - cache briefly
  cart: 30 * 60,                 // 30 minutes
  userProfile: 60 * 60,          // 1 hour

  // Real-time data - don't cache or cache very briefly
  orderStatus: 60,               // 1 minute
  inventory: 30                  // 30 seconds
};
```

---

## Chapter 14: Caching Patterns for ShopEasy

### Product Listing Cache

```typescript
// src/services/ProductService.ts

class ProductService {
  async getProducts(filters: ProductFilters): Promise<PaginatedProducts> {
    // Create a cache key from the filters
    const cacheKey = this.buildCacheKey('products', filters);

    // Try cache first
    const cached = await redis.get(cacheKey);
    if (cached) {
      return JSON.parse(cached);
    }

    // Fetch from database
    const result = await this.productRepository.findAll(filters);

    // Cache for 5 minutes (products change frequently)
    await redis.set(cacheKey, JSON.stringify(result), 'EX', 300);

    return result;
  }

  private buildCacheKey(prefix: string, params: object): string {
    const sortedParams = Object.keys(params)
      .sort()
      .map(key => `${key}:${params[key]}`)
      .join(':');
    return `${prefix}:${sortedParams}`;
  }
}
```

### User Session Cache

```typescript
// src/services/SessionService.ts

class SessionService {
  private readonly SESSION_TTL = 24 * 60 * 60; // 24 hours

  async createSession(userId: string, deviceInfo: DeviceInfo): Promise<string> {
    const sessionId = generateSessionId();
    const sessionData = {
      userId,
      deviceInfo,
      createdAt: new Date().toISOString(),
      lastActivityAt: new Date().toISOString()
    };

    await redis.set(
      `session:${sessionId}`,
      JSON.stringify(sessionData),
      'EX',
      this.SESSION_TTL
    );

    // Also maintain a set of user's active sessions
    await redis.sadd(`user:${userId}:sessions`, sessionId);

    return sessionId;
  }

  async getSession(sessionId: string): Promise<SessionData | null> {
    const data = await redis.get(`session:${sessionId}`);
    if (!data) return null;

    // Update last activity
    const session = JSON.parse(data);
    session.lastActivityAt = new Date().toISOString();
    await redis.set(`session:${sessionId}`, JSON.stringify(session), 'EX', this.SESSION_TTL);

    return session;
  }

  async invalidateSession(sessionId: string): Promise<void> {
    const session = await this.getSession(sessionId);
    if (session) {
      await redis.del(`session:${sessionId}`);
      await redis.srem(`user:${session.userId}:sessions`, sessionId);
    }
  }

  async invalidateAllUserSessions(userId: string): Promise<void> {
    const sessions = await redis.smembers(`user:${userId}:sessions`);
    if (sessions.length > 0) {
      await redis.del(...sessions.map(s => `session:${s}`));
      await redis.del(`user:${userId}:sessions`);
    }
  }
}
```

### Shopping Cart Cache

```typescript
// src/services/CartService.ts

class CartService {
  private readonly CART_TTL = 7 * 24 * 60 * 60; // 7 days

  async getCart(userId: string): Promise<Cart> {
    const cartKey = `cart:${userId}`;
    const cartData = await redis.hgetall(cartKey);

    if (Object.keys(cartData).length === 0) {
      return { userId, items: [], total: 0 };
    }

    // Cart is stored as hash: { productId: quantity }
    const items = await Promise.all(
      Object.entries(cartData).map(async ([productId, quantity]) => {
        const product = await this.productService.getProduct(productId);
        return {
          productId,
          quantity: parseInt(quantity),
          product
        };
      })
    );

    const total = items.reduce(
      (sum, item) => sum + (item.product?.price || 0) * item.quantity,
      0
    );

    return { userId, items, total };
  }

  async addToCart(userId: string, productId: string, quantity: number): Promise<void> {
    const cartKey = `cart:${userId}`;

    // Increment quantity (or set if new)
    await redis.hincrby(cartKey, productId, quantity);

    // Reset expiration
    await redis.expire(cartKey, this.CART_TTL);
  }

  async removeFromCart(userId: string, productId: string): Promise<void> {
    await redis.hdel(`cart:${userId}`, productId);
  }

  async clearCart(userId: string): Promise<void> {
    await redis.del(`cart:${userId}`);
  }
}
```

### Cache Warming

Pre-populate cache for frequently accessed data:

```typescript
// src/jobs/cacheWarmer.ts

class CacheWarmer {
  async warmProductCache(): Promise<void> {
    console.log('Warming product cache...');

    // Cache featured products
    const featured = await this.productRepository.findFeatured();
    await redis.set('products:featured', JSON.stringify(featured), 'EX', 3600);

    // Cache top categories
    const categories = await this.categoryRepository.findAll();
    for (const category of categories) {
      const products = await this.productRepository.findByCategory(category.id);
      await redis.set(
        `products:category:${category.id}`,
        JSON.stringify(products),
        'EX', 3600
      );
    }

    // Cache top 100 most viewed products
    const popular = await this.productRepository.findPopular(100);
    for (const product of popular) {
      await redis.set(
        `product:${product.id}`,
        JSON.stringify(product),
        'EX', 3600
      );
    }

    console.log('Product cache warmed');
  }
}

// Run on server startup and periodically
const warmer = new CacheWarmer();
await warmer.warmProductCache();

// Also run every hour
cron.schedule('0 * * * *', () => warmer.warmProductCache());
```

---

## Chapter 15: Cache Invalidation

> "There are only two hard things in Computer Science: cache invalidation and naming things." - Phil Karlton

### Strategies for Cache Invalidation

```typescript
// src/services/CacheInvalidator.ts

class CacheInvalidator {
  // Pattern 1: Delete on update
  async onProductUpdate(productId: string): Promise<void> {
    await redis.del(`product:${productId}`);
    await redis.del('products:featured');
    // Delete all category caches that might include this product
    await this.invalidatePatternMatch('products:category:*');
  }

  // Pattern 2: Delete related caches
  async onOrderCreate(order: Order): Promise<void> {
    // Invalidate user's order cache
    await redis.del(`user:${order.userId}:orders`);
    // Invalidate product stock cache
    for (const item of order.items) {
      await redis.del(`product:${item.productId}:stock`);
    }
  }

  // Pattern 3: Version-based invalidation
  async invalidateWithVersion(key: string): Promise<void> {
    const version = Date.now();
    await redis.set(`${key}:version`, version.toString());
    // Old cache entries with different version will be considered stale
  }

  // Pattern 4: Pattern matching invalidation (use carefully - expensive)
  private async invalidatePatternMatch(pattern: string): Promise<void> {
    const keys = await redis.keys(pattern);
    if (keys.length > 0) {
      await redis.del(...keys);
    }
  }
}
```

### Event-Driven Cache Invalidation

```typescript
// src/events/cacheInvalidation.ts

// Listen to domain events and invalidate relevant caches
eventBus.on('product.updated', async (event: ProductUpdatedEvent) => {
  await cacheInvalidator.onProductUpdate(event.productId);
});

eventBus.on('order.created', async (event: OrderCreatedEvent) => {
  await cacheInvalidator.onOrderCreate(event.order);
});

eventBus.on('inventory.updated', async (event: InventoryUpdatedEvent) => {
  await redis.del(`product:${event.productId}`);
  await redis.del(`product:${event.productId}:stock`);
});

eventBus.on('price.changed', async (event: PriceChangedEvent) => {
  await redis.del(`product:${event.productId}`);
  await cacheInvalidator.invalidatePatternMatch('products:*');
});
```

---

# Part 4: Message Queues

*"Decoupling services through asynchronous communication"*

---

## Chapter 16: The Synchronous Bottleneck

### The Problem

When a user places an order, ShopEasy does many things:

```typescript
// Current synchronous flow - SLOW
async function createOrder(orderData) {
  await validateInventory();          // 100ms
  await processPayment();             // 500ms
  await createOrderRecord();          // 100ms
  await updateInventory();            // 100ms
  await sendConfirmationEmail();      // 300ms
  await sendSMS();                    // 200ms
  await notifyWarehouse();            // 150ms
  await updateAnalytics();            // 100ms
  await triggerRecommendations();     // 200ms
  // Total: 1.75 seconds!

  return order;
}
```

**Problems:**
1. **User waits 1.75 seconds** - Bad UX
2. **If email service is slow/down** - Order fails
3. **Tightly coupled** - Every service must be available
4. **No retry mechanism** - If something fails, it's lost

> **Arjun:** "The user only cares about: 'Is my order placed?' They don't need to wait for emails and analytics. Use a message queue to handle background tasks asynchronously."

---

## Chapter 17: Message Queue Concepts

### What is a Message Queue?

```
┌─────────────────────────────────────────────────────────────────────┐
│                      MESSAGE QUEUE                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  PRODUCER           QUEUE              CONSUMER                     │
│  ─────────          ─────              ────────                     │
│                                                                      │
│  ┌─────────┐      ┌─────────┐       ┌─────────┐                    │
│  │ Order   │      │ Message │       │ Email   │                    │
│  │ Service │ ──▶  │  Queue  │  ──▶  │ Service │                    │
│  └─────────┘      │         │       └─────────┘                    │
│                   │ [][][]  │       ┌─────────┐                    │
│                   │ [][][]  │  ──▶  │   SMS   │                    │
│                   │ [][][]  │       │ Service │                    │
│                   └─────────┘       └─────────┘                    │
│                                                                      │
│  • Producer sends message to queue                                  │
│  • Queue stores message durably                                     │
│  • Consumer processes message when ready                            │
│  • If consumer fails, message stays in queue (retry)                │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Benefits

| Benefit | Description |
|---------|-------------|
| **Decoupling** | Producer doesn't need to know about consumers |
| **Async processing** | User gets instant response |
| **Reliability** | Messages persist until processed |
| **Scalability** | Add more consumers to handle load |
| **Retry** | Failed messages can be retried |
| **Load leveling** | Handle traffic spikes gracefully |

---

## Chapter 18: Implementing with BullMQ (Redis-based Queue)

### Setup

```bash
npm install bullmq
```

```typescript
// src/queues/config.ts

import { Queue, Worker, QueueEvents } from 'bullmq';

const connection = {
  host: process.env.REDIS_HOST || 'localhost',
  port: parseInt(process.env.REDIS_PORT || '6379'),
  password: process.env.REDIS_PASSWORD
};

export { connection };
```

### Creating Queues

```typescript
// src/queues/emailQueue.ts

import { Queue, Worker } from 'bullmq';
import { connection } from './config';

// Create the queue
export const emailQueue = new Queue('email', { connection });

// Define job types
interface SendEmailJob {
  type: 'order_confirmation' | 'shipping_update' | 'password_reset';
  to: string;
  data: Record<string, any>;
}

// Add job to queue
export async function queueEmail(job: SendEmailJob): Promise<void> {
  await emailQueue.add(job.type, job, {
    attempts: 3,                    // Retry 3 times on failure
    backoff: {
      type: 'exponential',
      delay: 1000                   // 1s, 2s, 4s between retries
    },
    removeOnComplete: 100,          // Keep last 100 completed jobs
    removeOnFail: 1000              // Keep last 1000 failed jobs
  });
}
```

### Creating Workers (Consumers)

```typescript
// src/workers/emailWorker.ts

import { Worker, Job } from 'bullmq';
import { connection } from '../queues/config';
import { emailService } from '../services/EmailService';

const emailWorker = new Worker(
  'email',
  async (job: Job) => {
    console.log(`Processing email job ${job.id}: ${job.name}`);

    const { type, to, data } = job.data;

    switch (type) {
      case 'order_confirmation':
        await emailService.sendOrderConfirmation(to, data.order);
        break;

      case 'shipping_update':
        await emailService.sendShippingUpdate(to, data.order, data.tracking);
        break;

      case 'password_reset':
        await emailService.sendPasswordReset(to, data.resetToken);
        break;

      default:
        throw new Error(`Unknown email type: ${type}`);
    }

    console.log(`Email job ${job.id} completed`);
  },
  {
    connection,
    concurrency: 5,  // Process 5 emails concurrently
  }
);

// Event handlers
emailWorker.on('completed', (job) => {
  console.log(`Job ${job.id} completed successfully`);
});

emailWorker.on('failed', (job, err) => {
  console.error(`Job ${job?.id} failed:`, err);
});

export { emailWorker };
```

### Multiple Queues for Different Tasks

```typescript
// src/queues/index.ts

import { Queue } from 'bullmq';
import { connection } from './config';

// Different queues for different types of work
export const queues = {
  email: new Queue('email', { connection }),
  sms: new Queue('sms', { connection }),
  notification: new Queue('notification', { connection }),
  analytics: new Queue('analytics', { connection }),
  inventory: new Queue('inventory', { connection }),
  webhook: new Queue('webhook', { connection })
};

// Priority queues - some tasks are more important
export const priorityQueues = {
  payment: new Queue('payment', {
    connection,
    defaultJobOptions: {
      priority: 1  // Highest priority
    }
  }),
  critical: new Queue('critical', {
    connection,
    defaultJobOptions: {
      priority: 1,
      attempts: 5
    }
  })
};
```

---

## Chapter 19: The New Order Flow

### Before (Synchronous)

```
User clicks "Place Order"
         │
         ▼
┌─────────────────────────────────────────────────────┐
│                 OrderService                         │
│                                                      │
│  await validateInventory()       100ms               │
│  await processPayment()          500ms               │
│  await createOrder()             100ms               │
│  await updateInventory()         100ms               │
│  await sendEmail()               300ms  ◄─ User      │
│  await sendSMS()                 200ms     waits     │
│  await notifyWarehouse()         150ms     for ALL   │
│  await updateAnalytics()         100ms               │
│                                 ──────               │
│  return order                   1.55s total         │
│                                                      │
└─────────────────────────────────────────────────────┘
         │
         ▼
User sees "Order Placed" after 1.55 seconds 😫
```

### After (Asynchronous with Queues)

```
User clicks "Place Order"
         │
         ▼
┌─────────────────────────────────────────────────────┐
│                 OrderService                         │
│                                                      │
│  await validateInventory()       100ms               │
│  await processPayment()          500ms               │
│  await createOrder()             100ms               │
│                                                      │
│  // Queue background tasks (non-blocking)           │
│  queue.add('update-inventory', order)     1ms       │
│  queue.add('send-email', order)           1ms       │
│  queue.add('send-sms', order)             1ms       │
│  queue.add('notify-warehouse', order)     1ms       │
│  queue.add('update-analytics', order)     1ms       │
│                                         ──────      │
│  return order                           705ms       │
│                                                      │
└─────────────────────────────────────────────────────┘
         │
         ▼
User sees "Order Placed" after 0.7 seconds 🎉

         │
         ▼ (Background - user doesn't wait)
┌─────────────────────────────────────────────────────┐
│                    Workers                           │
│                                                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │
│  │   Email     │  │    SMS      │  │  Inventory  │ │
│  │   Worker    │  │   Worker    │  │   Worker    │ │
│  │             │  │             │  │             │ │
│  │ Processes   │  │ Processes   │  │ Processes   │ │
│  │ in parallel │  │ in parallel │  │ in parallel │ │
│  └─────────────┘  └─────────────┘  └─────────────┘ │
│                                                      │
└─────────────────────────────────────────────────────┘
```

### Implementation

```typescript
// src/services/OrderService.ts

class OrderService {
  async createOrder(orderData: CreateOrderData): Promise<Order> {
    // Critical path - user waits for these
    await this.inventoryService.validate(orderData.items);
    const payment = await this.paymentService.charge(orderData);
    const order = await this.orderRepository.create({
      ...orderData,
      paymentId: payment.id,
      status: 'confirmed'
    });

    // Non-critical path - queue for background processing
    await this.queueBackgroundTasks(order);

    // Return immediately - user doesn't wait for background tasks
    return order;
  }

  private async queueBackgroundTasks(order: Order): Promise<void> {
    // All these are added to queues in parallel (< 10ms total)
    await Promise.all([
      // Update inventory
      queues.inventory.add('decrement', {
        orderId: order.id,
        items: order.items
      }),

      // Send confirmation email
      queues.email.add('order_confirmation', {
        to: order.user.email,
        order
      }),

      // Send SMS
      queues.sms.add('order_confirmation', {
        to: order.user.phone,
        orderId: order.id,
        total: order.total
      }),

      // Notify warehouse
      queues.notification.add('warehouse', {
        type: 'new_order',
        orderId: order.id,
        items: order.items,
        shippingAddress: order.shippingAddress
      }),

      // Track analytics
      queues.analytics.add('purchase', {
        orderId: order.id,
        userId: order.userId,
        total: order.total,
        items: order.items
      }),

      // Trigger recommendation update
      queues.analytics.add('update_recommendations', {
        userId: order.userId,
        purchasedProducts: order.items.map(i => i.productId)
      })
    ]);
  }
}
```

---

## Chapter 20: Advanced Queue Patterns

### Delayed Jobs

```typescript
// Send review request 7 days after delivery
await queues.email.add(
  'review_request',
  { orderId: order.id, userId: order.userId },
  { delay: 7 * 24 * 60 * 60 * 1000 } // 7 days in ms
);

// Send cart abandonment email after 2 hours
await queues.email.add(
  'cart_abandonment',
  { userId, cartItems },
  { delay: 2 * 60 * 60 * 1000 } // 2 hours
);
```

### Scheduled/Recurring Jobs

```typescript
// src/jobs/scheduledJobs.ts

import { Queue, QueueScheduler } from 'bullmq';

const schedulerQueue = new Queue('scheduler', { connection });

// Daily report at 9 AM
await schedulerQueue.add(
  'daily-sales-report',
  {},
  {
    repeat: {
      cron: '0 9 * * *' // Every day at 9:00 AM
    }
  }
);

// Hourly cache warm
await schedulerQueue.add(
  'warm-cache',
  {},
  {
    repeat: {
      cron: '0 * * * *' // Every hour
    }
  }
);

// Weekly cleanup
await schedulerQueue.add(
  'cleanup-old-sessions',
  {},
  {
    repeat: {
      cron: '0 3 * * 0' // Every Sunday at 3 AM
    }
  }
);
```

### Dead Letter Queue (Failed Jobs)

```typescript
// Jobs that fail repeatedly go to DLQ for investigation
const deadLetterQueue = new Queue('dead-letter', { connection });

const emailWorker = new Worker(
  'email',
  async (job) => {
    // Process job...
  },
  {
    connection,
    settings: {
      backoffStrategies: {
        custom: (attemptsMade) => {
          return attemptsMade * 1000; // Linear backoff
        }
      }
    }
  }
);

emailWorker.on('failed', async (job, err) => {
  if (job && job.attemptsMade >= job.opts.attempts!) {
    // Move to dead letter queue for manual investigation
    await deadLetterQueue.add('failed-email', {
      originalJob: job.data,
      error: err.message,
      failedAt: new Date().toISOString()
    });

    // Alert ops team
    await alertService.notify({
      severity: 'warning',
      message: `Email job ${job.id} moved to DLQ after ${job.attemptsMade} attempts`,
      error: err.message
    });
  }
});
```

### Job Progress Tracking

```typescript
// Long-running job with progress updates
const exportWorker = new Worker(
  'export',
  async (job) => {
    const { userId, exportType } = job.data;
    const totalRecords = await getRecordCount(userId, exportType);

    let processed = 0;
    const batchSize = 100;

    while (processed < totalRecords) {
      const batch = await fetchBatch(userId, exportType, processed, batchSize);
      await processExportBatch(batch);

      processed += batch.length;

      // Update progress
      await job.updateProgress({
        processed,
        total: totalRecords,
        percentage: Math.round((processed / totalRecords) * 100)
      });
    }

    return { fileUrl: await generateExportFile() };
  },
  { connection }
);

// Client can check progress
const job = await queues.export.getJob(jobId);
const progress = job.progress; // { processed: 500, total: 1000, percentage: 50 }
```

---

## Chapter 21: System Design Summary

```
┌─────────────────────────────────────────────────────────────────────┐
│                    SYSTEM DESIGN CHEAT SHEET                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  API DESIGN                                                         │
│  ──────────                                                         │
│  • RESTful: resources as nouns, HTTP verbs as actions               │
│  • Consistent response format (success, error, meta)                │
│  • Proper HTTP status codes                                         │
│  • API versioning (URL path recommended: /api/v1/...)               │
│  • Authentication (JWT) & Authorization (roles)                     │
│  • Rate limiting to prevent abuse                                   │
│                                                                      │
│  DATABASE DESIGN                                                    │
│  ───────────────                                                    │
│  • Normalize by default (reduce redundancy)                         │
│  • Index columns used in WHERE, JOIN, ORDER BY                      │
│  • Denormalize strategically for read-heavy data                    │
│  • Use EXPLAIN to analyze query performance                         │
│                                                                      │
│  CACHING                                                            │
│  ───────                                                            │
│  • Cache-aside pattern for most use cases                           │
│  • Different TTLs for different data freshness needs                │
│  • Invalidate on write (don't update cache)                         │
│  • Warm cache for frequently accessed data                          │
│  • Use Redis for session, cart, and computed data                   │
│                                                                      │
│  MESSAGE QUEUES                                                     │
│  ──────────────                                                     │
│  • Async processing for non-critical tasks                          │
│  • Decouple services for reliability                                │
│  • Retry failed jobs with backoff                                   │
│  • Dead letter queue for investigation                              │
│  • Delayed jobs for scheduled tasks                                 │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Epilogue: The Scalable System

### Month 14 at ShopEasy

After implementing proper system design:

```
BEFORE                          AFTER
──────                          ─────
API Response: 2-5 seconds       API Response: 100-300ms
Database CPU: 95%               Database CPU: 30%
Cache Hit Rate: 0%              Cache Hit Rate: 92%
Failed Orders: 5%               Failed Orders: 0.1%
Max Users: 1,000 concurrent     Max Users: 50,000 concurrent
```

Raj's code didn't just work anymore. It scaled.

> **Arjun:** "You've learned to think beyond single functions and classes. You now think in systems. That's what separates senior engineers from the rest."

---

*Next: Part 5 - DevOps & Deployment (Git, CI/CD, Docker, Cloud)...*
