# The Journey of Raj: Part 6 - Architecture Patterns

*The final chapter of Raj's journey from Junior to Senior Developer*

---

## Previously...

Raj has mastered code quality, design patterns, testing, system design, and DevOps. ShopEasy has grown from a small startup to a company with 50 engineers. The codebase has grown too. And with growth comes new challenges.

---

# Prologue: The Scaling Crisis

## Month 20 at ShopEasy

ShopEasy now has:
- 50 developers across 5 teams
- 2 million lines of code in one repository
- 500,000 daily active users
- 50,000 orders per day

**The problems are mounting:**

> **Team A:** "We can't deploy! Team B's changes broke our tests."
> **Team B:** "We need to update the user service, but Team C is also working on it."
> **Team C:** "Deployment takes 45 minutes because we have to deploy everything."
> **Team D:** "The checkout is slow because the product recommendation service is slow."
> **Team E:** "We can't scale the order service independently - it's tied to everything else."

The CTO calls an architecture meeting.

> **CTO:** "Our monolith has served us well, but we're hitting its limits. We need to discuss our architecture options. Raj, you've grown a lot. I want you to lead this discussion."

Raj realizes: knowing how to write good code is one thing. Knowing how to structure an entire system is another level entirely.

---

# Part 1: Monolith vs Microservices

*"How should we structure our system?"*

---

## Chapter 1: Understanding the Monolith

### What ShopEasy Currently Has

```
┌─────────────────────────────────────────────────────────────────────┐
│                     SHOPEASY MONOLITH                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    Single Application                        │   │
│  │                                                              │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │   │
│  │  │   User   │ │  Order   │ │ Product  │ │ Payment  │       │   │
│  │  │  Module  │ │  Module  │ │  Module  │ │  Module  │       │   │
│  │  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘       │   │
│  │       │            │            │            │              │   │
│  │  ┌────┴────────────┴────────────┴────────────┴────┐        │   │
│  │  │              Shared Database                    │        │   │
│  │  │                                                 │        │   │
│  │  │  users │ orders │ products │ payments │ ...    │        │   │
│  │  └─────────────────────────────────────────────────┘        │   │
│  │                                                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  • One codebase                                                     │
│  • One deployment                                                   │
│  • One database                                                     │
│  • All teams work in same repo                                      │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Monolith Advantages

```
┌─────────────────────────────────────────────────────────────────────┐
│                    MONOLITH ADVANTAGES                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ✓ SIMPLE TO DEVELOP                                                │
│    One codebase, one IDE, easy to understand                        │
│                                                                      │
│  ✓ SIMPLE TO DEPLOY                                                 │
│    One application to deploy                                        │
│                                                                      │
│  ✓ SIMPLE TO TEST                                                   │
│    End-to-end tests are straightforward                             │
│                                                                      │
│  ✓ SIMPLE TO DEBUG                                                  │
│    One log file, one debugger session                               │
│                                                                      │
│  ✓ NO NETWORK LATENCY                                               │
│    Function calls, not HTTP calls                                   │
│                                                                      │
│  ✓ EASY DATA CONSISTENCY                                            │
│    One database, ACID transactions                                  │
│                                                                      │
│  ✓ GREAT FOR SMALL TEAMS                                            │
│    Less coordination overhead                                       │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Monolith Disadvantages (At Scale)

```
┌─────────────────────────────────────────────────────────────────────┐
│                 MONOLITH DISADVANTAGES (AT SCALE)                    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ✗ DEPLOYMENT COUPLING                                              │
│    Change one line → deploy entire application                      │
│    Risk increases with size                                         │
│                                                                      │
│  ✗ SCALING LIMITATIONS                                              │
│    Can't scale parts independently                                  │
│    Order service needs more CPU? Scale everything.                  │
│                                                                      │
│  ✗ TECHNOLOGY LOCK-IN                                               │
│    One language, one framework for everything                       │
│    Can't use best tool for each job                                 │
│                                                                      │
│  ✗ TEAM COORDINATION                                                │
│    50 developers in one codebase = merge conflicts                  │
│    Stepping on each other's toes                                    │
│                                                                      │
│  ✗ LONG BUILD/TEST TIMES                                            │
│    Build takes 20 minutes                                           │
│    Tests take 45 minutes                                            │
│                                                                      │
│  ✗ RELIABILITY                                                      │
│    Bug in recommendations can crash checkout                        │
│    No isolation between components                                  │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Chapter 2: Understanding Microservices

### What Microservices Would Look Like

```
┌─────────────────────────────────────────────────────────────────────┐
│                   MICROSERVICES ARCHITECTURE                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ User Service │  │Order Service │  │Product Svc   │              │
│  │              │  │              │  │              │              │
│  │  Team Alpha  │  │  Team Beta   │  │  Team Gamma  │              │
│  │  Node.js     │  │  Node.js     │  │  Python      │              │
│  │              │  │              │  │              │              │
│  │  ┌────────┐  │  │  ┌────────┐  │  │  ┌────────┐  │              │
│  │  │users DB│  │  │  │orders  │  │  │  │products│  │              │
│  │  │        │  │  │  │   DB   │  │  │  │   DB   │  │              │
│  │  └────────┘  │  │  └────────┘  │  │  └────────┘  │              │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘              │
│         │                 │                 │                       │
│         └─────────────────┼─────────────────┘                       │
│                           │                                         │
│                    ┌──────┴──────┐                                  │
│                    │ API Gateway │                                  │
│                    └──────┬──────┘                                  │
│                           │                                         │
│  ┌──────────────┐  ┌──────┴───────┐  ┌──────────────┐              │
│  │Payment Svc   │  │ Notification │  │Recommendation│              │
│  │              │  │   Service    │  │   Service    │              │
│  │  Team Delta  │  │              │  │              │              │
│  │  Go          │  │  Team Epsilon│  │  Team Zeta   │              │
│  │              │  │  Node.js     │  │  Python/ML   │              │
│  │  ┌────────┐  │  │              │  │              │              │
│  │  │payments│  │  │  (stateless) │  │  ┌────────┐  │              │
│  │  │   DB   │  │  │              │  │  │ML model│  │              │
│  │  └────────┘  │  │              │  │  └────────┘  │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
│                                                                      │
│  • Each service: own codebase, own deployment, own database         │
│  • Teams own their services end-to-end                              │
│  • Services communicate via APIs or messages                        │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Microservices Advantages

```
┌─────────────────────────────────────────────────────────────────────┐
│                  MICROSERVICES ADVANTAGES                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ✓ INDEPENDENT DEPLOYMENT                                           │
│    Deploy order service without touching user service               │
│    Faster, safer deployments                                        │
│                                                                      │
│  ✓ INDEPENDENT SCALING                                              │
│    Order service needs 10 instances? Scale just that.               │
│    Pay for what you need                                            │
│                                                                      │
│  ✓ TECHNOLOGY FREEDOM                                               │
│    User service: Node.js                                            │
│    ML recommendations: Python                                       │
│    High-performance payment: Go                                     │
│                                                                      │
│  ✓ TEAM AUTONOMY                                                    │
│    Each team owns their service                                     │
│    No coordination for deployments                                  │
│                                                                      │
│  ✓ FAULT ISOLATION                                                  │
│    Recommendation service down? Checkout still works.               │
│    Graceful degradation                                             │
│                                                                      │
│  ✓ EASIER TO UNDERSTAND                                             │
│    Each service is small and focused                                │
│    New developer can learn one service quickly                      │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Microservices Disadvantages

```
┌─────────────────────────────────────────────────────────────────────┐
│                 MICROSERVICES DISADVANTAGES                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ✗ DISTRIBUTED SYSTEM COMPLEXITY                                    │
│    Network failures, latency, partial failures                      │
│    "Fallacies of distributed computing"                             │
│                                                                      │
│  ✗ DATA CONSISTENCY                                                 │
│    No ACID across services                                          │
│    Eventual consistency, sagas, compensation                        │
│                                                                      │
│  ✗ OPERATIONAL OVERHEAD                                             │
│    50 services = 50 deployments, 50 monitoring setups               │
│    Need sophisticated DevOps                                        │
│                                                                      │
│  ✗ DEBUGGING COMPLEXITY                                             │
│    Request spans multiple services                                  │
│    Need distributed tracing                                         │
│                                                                      │
│  ✗ TESTING COMPLEXITY                                               │
│    Integration testing across services is hard                      │
│    Contract testing, service virtualization                         │
│                                                                      │
│  ✗ LATENCY                                                          │
│    HTTP calls instead of function calls                             │
│    Network adds milliseconds                                        │
│                                                                      │
│  ✗ REQUIRES MATURE DEVOPS                                           │
│    CI/CD, containerization, orchestration                           │
│    Not for teams without DevOps experience                          │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Chapter 3: The Decision Framework

### When to Use What

```
┌─────────────────────────────────────────────────────────────────────┐
│                   WHEN TO USE WHAT                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  START WITH MONOLITH WHEN:                                          │
│  ─────────────────────────                                          │
│  • Small team (< 10 developers)                                     │
│  • New product, uncertain requirements                              │
│  • Simple domain                                                    │
│  • Need to move fast and iterate                                    │
│  • Limited DevOps expertise                                         │
│                                                                      │
│                                                                      │
│  CONSIDER MICROSERVICES WHEN:                                       │
│  ────────────────────────────                                       │
│  • Large team (> 20 developers)                                     │
│  • Well-understood, stable domain                                   │
│  • Clear service boundaries                                         │
│  • Need independent scaling                                         │
│  • Multiple teams need autonomy                                     │
│  • Strong DevOps practices in place                                 │
│  • Can afford the complexity                                        │
│                                                                      │
│                                                                      │
│  THE MIDDLE GROUND: MODULAR MONOLITH                                │
│  ────────────────────────────────────                               │
│  • Monolith with clear internal boundaries                          │
│  • Easier to split later if needed                                  │
│  • Best of both worlds for medium teams                             │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### ShopEasy's Decision

> **Raj:** "We have 50 developers and clear domain boundaries. But jumping to full microservices is risky. I propose we start with a **Modular Monolith**, then extract services gradually."

> **CTO:** "Explain more."

> **Raj:** "We restructure our monolith into clear modules with defined boundaries. Each module could become a service later. We get the organizational benefits without the distributed complexity - yet."

---

## Chapter 4: The Modular Monolith

### Structure

```
┌─────────────────────────────────────────────────────────────────────┐
│                    MODULAR MONOLITH                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  shopeasy/                                                          │
│  ├── src/                                                           │
│  │   ├── modules/                                                   │
│  │   │   ├── user/              ◄── User Module (Team Alpha)        │
│  │   │   │   ├── api/               Public API                      │
│  │   │   │   ├── application/       Use cases                       │
│  │   │   │   ├── domain/            Business logic                  │
│  │   │   │   ├── infrastructure/    DB, external services           │
│  │   │   │   └── index.ts           Module public interface         │
│  │   │   │                                                          │
│  │   │   ├── order/             ◄── Order Module (Team Beta)        │
│  │   │   │   ├── api/                                               │
│  │   │   │   ├── application/                                       │
│  │   │   │   ├── domain/                                            │
│  │   │   │   ├── infrastructure/                                    │
│  │   │   │   └── index.ts                                           │
│  │   │   │                                                          │
│  │   │   ├── product/           ◄── Product Module (Team Gamma)     │
│  │   │   ├── payment/           ◄── Payment Module (Team Delta)     │
│  │   │   ├── notification/      ◄── Notification Module             │
│  │   │   └── recommendation/    ◄── Recommendation Module           │
│  │   │                                                              │
│  │   ├── shared/                ◄── Shared kernel                   │
│  │   │   ├── types/                 Common types                    │
│  │   │   ├── utils/                 Common utilities                │
│  │   │   └── events/                Event definitions               │
│  │   │                                                              │
│  │   └── main.ts                ◄── Application entry point         │
│  │                                                                  │
│  └── package.json                                                   │
│                                                                      │
│  RULES:                                                             │
│  1. Modules can only import from other modules via public API       │
│  2. No direct database access across modules                        │
│  3. Communication via events or public interfaces                   │
│  4. Each module owns its database tables                            │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Module Public Interface

```typescript
// src/modules/user/index.ts - Public API of User Module

// Only these are exported - internal implementation is hidden
export { UserModule } from './user.module';

// Public interfaces
export { UserService } from './application/user.service';
export type { User, CreateUserDTO, UpdateUserDTO } from './domain/user.types';

// Events this module emits
export {
  UserCreatedEvent,
  UserUpdatedEvent,
  UserDeletedEvent
} from './domain/events';

// DO NOT export:
// - Internal repositories
// - Internal services
// - Database entities
// - Internal types
```

### Module Communication

```typescript
// src/modules/order/application/order.service.ts

import { UserService } from '../../user';  // Import via public API only
import { ProductService } from '../../product';
import { PaymentService } from '../../payment';
import { EventBus } from '../../../shared/events';

export class OrderService {
  constructor(
    private userService: UserService,       // Injected, not imported directly
    private productService: ProductService,
    private paymentService: PaymentService,
    private eventBus: EventBus
  ) {}

  async createOrder(userId: string, items: OrderItem[]): Promise<Order> {
    // Get user via public interface
    const user = await this.userService.getUser(userId);
    if (!user) throw new UserNotFoundError(userId);

    // Check products via public interface
    const products = await this.productService.getProducts(
      items.map(i => i.productId)
    );

    // Create order (internal logic)
    const order = await this.orderRepository.create({
      userId,
      items,
      total: this.calculateTotal(items, products)
    });

    // Process payment via public interface
    await this.paymentService.charge(order.id, order.total);

    // Emit event for other modules to react
    await this.eventBus.emit(new OrderCreatedEvent(order));

    return order;
  }
}
```

### Module Boundaries Enforcement

```typescript
// eslint-plugin-module-boundaries (or custom lint rule)

// .eslintrc.js
module.exports = {
  rules: {
    'module-boundaries': [
      'error',
      {
        // Define allowed imports
        'modules/user': {
          allow: ['shared/*'],
          deny: ['modules/order/*', 'modules/product/*']
        },
        'modules/order': {
          allow: [
            'shared/*',
            'modules/user/index',     // Only public API
            'modules/product/index',
            'modules/payment/index'
          ],
          deny: [
            'modules/user/infrastructure/*',  // No internals!
            'modules/user/domain/*'
          ]
        }
      }
    ]
  }
};
```

---

## Chapter 5: Service Communication Patterns

When modules become services (or even within a modular monolith), they need to communicate.

### Synchronous Communication (HTTP/gRPC)

```
┌─────────────────────────────────────────────────────────────────────┐
│                  SYNCHRONOUS COMMUNICATION                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Order Service                          User Service                 │
│  ─────────────                          ────────────                 │
│                                                                      │
│  createOrder() {                                                    │
│    // Synchronous HTTP call                                         │
│    const user = await fetch('/users/123') ──────────▶ getUser()    │
│                         ◀────────────────────────────  return user  │
│    // Wait for response                                             │
│    // Then continue                                                 │
│  }                                                                   │
│                                                                      │
│  PROS:                          CONS:                               │
│  • Simple to understand         • Coupling (caller waits)           │
│  • Immediate response           • Cascading failures                │
│  • Easy error handling          • Higher latency                    │
│                                 • Both services must be up          │
│                                                                      │
│  USE WHEN:                                                          │
│  • Need immediate response                                          │
│  • Query operations (GET)                                           │
│  • Simple request-response                                          │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Asynchronous Communication (Events/Messages)

```
┌─────────────────────────────────────────────────────────────────────┐
│                 ASYNCHRONOUS COMMUNICATION                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Order Service          Message Queue         Other Services        │
│  ─────────────          ─────────────         ──────────────        │
│                                                                      │
│  createOrder() {                                                    │
│    // Save order                                                    │
│    order = saveOrder()                                              │
│                                                                      │
│    // Publish event (fire and forget)                               │
│    emit(OrderCreated) ──────────▶ [Queue] ──────▶ Inventory Svc    │
│                                      │                              │
│    // Don't wait                     └──────────▶ Notification Svc  │
│    return order                      │                              │
│  }                                   └──────────▶ Analytics Svc     │
│                                                                      │
│                                                                      │
│  PROS:                          CONS:                               │
│  • Loose coupling               • Eventual consistency              │
│  • Better resilience            • Harder to debug                   │
│  • Services independent         • Need message broker               │
│  • Easy to add consumers        • Complex error handling            │
│                                                                      │
│  USE WHEN:                                                          │
│  • Don't need immediate response                                    │
│  • Multiple services need to react                                  │
│  • Want decoupling                                                  │
│  • Write operations that trigger side effects                       │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Implementation: Event-Based Communication

```typescript
// src/shared/events/event-bus.ts

export interface DomainEvent {
  eventId: string;
  eventType: string;
  timestamp: Date;
  payload: unknown;
}

export interface EventBus {
  emit(event: DomainEvent): Promise<void>;
  subscribe(eventType: string, handler: EventHandler): void;
}

// In-memory implementation (for modular monolith)
export class InMemoryEventBus implements EventBus {
  private handlers: Map<string, EventHandler[]> = new Map();

  async emit(event: DomainEvent): Promise<void> {
    const eventHandlers = this.handlers.get(event.eventType) || [];
    await Promise.all(eventHandlers.map(handler => handler(event)));
  }

  subscribe(eventType: string, handler: EventHandler): void {
    const handlers = this.handlers.get(eventType) || [];
    handlers.push(handler);
    this.handlers.set(eventType, handlers);
  }
}

// Message broker implementation (for microservices)
export class RabbitMQEventBus implements EventBus {
  constructor(private channel: Channel) {}

  async emit(event: DomainEvent): Promise<void> {
    this.channel.publish(
      'events',
      event.eventType,
      Buffer.from(JSON.stringify(event))
    );
  }

  subscribe(eventType: string, handler: EventHandler): void {
    this.channel.consume(eventType, async (msg) => {
      if (msg) {
        const event = JSON.parse(msg.content.toString());
        await handler(event);
        this.channel.ack(msg);
      }
    });
  }
}
```

```typescript
// src/modules/order/domain/events/order-created.event.ts

export class OrderCreatedEvent implements DomainEvent {
  readonly eventId = generateId();
  readonly eventType = 'order.created';
  readonly timestamp = new Date();

  constructor(public readonly payload: {
    orderId: string;
    userId: string;
    items: OrderItem[];
    total: number;
  }) {}
}
```

```typescript
// src/modules/notification/notification.module.ts

export class NotificationModule {
  constructor(
    private eventBus: EventBus,
    private emailService: EmailService
  ) {
    this.subscribeToEvents();
  }

  private subscribeToEvents(): void {
    // React to order events
    this.eventBus.subscribe('order.created', async (event: OrderCreatedEvent) => {
      await this.emailService.sendOrderConfirmation(
        event.payload.userId,
        event.payload.orderId
      );
    });

    this.eventBus.subscribe('order.shipped', async (event: OrderShippedEvent) => {
      await this.emailService.sendShippingNotification(
        event.payload.userId,
        event.payload.trackingNumber
      );
    });
  }
}
```

---

# Part 2: Clean Architecture

*"Separating what matters from how it's done"*

---

## Chapter 6: The Framework Trap

### The Problem

Raj notices that ShopEasy's code is tightly coupled to Express and Prisma:

```typescript
// Everything is tied to Express and Prisma

import { Request, Response } from 'express';
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

// Controller knows about HTTP, database, AND business logic
export async function createOrder(req: Request, res: Response) {
  try {
    // Validation mixed with HTTP
    if (!req.body.items || req.body.items.length === 0) {
      return res.status(400).json({ error: 'Items required' });
    }

    // Business logic mixed with database
    const user = await prisma.user.findUnique({
      where: { id: req.user.id }
    });

    if (!user) {
      return res.status(404).json({ error: 'User not found' });
    }

    // More business logic with database
    let total = 0;
    for (const item of req.body.items) {
      const product = await prisma.product.findUnique({
        where: { id: item.productId }
      });
      if (!product) {
        return res.status(404).json({ error: `Product ${item.productId} not found` });
      }
      if (product.stock < item.quantity) {
        return res.status(400).json({ error: `Insufficient stock for ${product.name}` });
      }
      total += product.price * item.quantity;
    }

    // Create order in database
    const order = await prisma.order.create({
      data: {
        userId: user.id,
        items: { create: req.body.items },
        total
      }
    });

    // HTTP response
    res.status(201).json(order);
  } catch (error) {
    res.status(500).json({ error: 'Internal error' });
  }
}
```

**Problems:**
- Can't test business logic without HTTP
- Can't change database without changing everything
- Can't switch from Express to Fastify
- Framework dictates code structure

> **Arjun:** "Your business logic should not know about Express or Prisma. It should be pure. This is **Clean Architecture**."

---

## Chapter 7: Clean Architecture Principles

### The Dependency Rule

> **"Source code dependencies must point only inward, toward higher-level policies."**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CLEAN ARCHITECTURE                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│                    ┌─────────────────────┐                          │
│                    │                     │                          │
│                    │      DOMAIN         │  ◄── Business entities   │
│                    │     (Entities)      │      Pure logic          │
│                    │                     │      No dependencies     │
│                    └──────────┬──────────┘                          │
│                               │                                      │
│               ┌───────────────┼───────────────┐                     │
│               │               │               │                     │
│               ▼               ▼               ▼                     │
│    ┌──────────────────────────────────────────────────┐            │
│    │                                                   │            │
│    │              APPLICATION                          │            │
│    │             (Use Cases)                           │  ◄── App   │
│    │                                                   │     logic  │
│    │   "Create Order"  "Process Payment"  "Ship Order" │            │
│    │                                                   │            │
│    └──────────────────────┬───────────────────────────┘            │
│                           │                                         │
│          ┌────────────────┼────────────────┐                       │
│          │                │                │                       │
│          ▼                ▼                ▼                       │
│    ┌───────────────────────────────────────────────────────┐       │
│    │                                                        │       │
│    │                 INFRASTRUCTURE                         │ ◄──   │
│    │                                                        │       │
│    │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  │ Frame- │
│    │  │ Express │  │ Prisma  │  │  Redis  │  │ Razorpay│  │ works  │
│    │  │   API   │  │   DB    │  │  Cache  │  │ Payment │  │ & libs │
│    │  └─────────┘  └─────────┘  └─────────┘  └─────────┘  │       │
│    │                                                        │       │
│    └────────────────────────────────────────────────────────┘       │
│                                                                      │
│  DEPENDENCY DIRECTION: Infrastructure → Application → Domain        │
│  Domain knows NOTHING about infrastructure!                         │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### The Layers

```
┌─────────────────────────────────────────────────────────────────────┐
│                      LAYER RESPONSIBILITIES                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  DOMAIN (Innermost)                                                 │
│  ──────────────────                                                 │
│  • Entities (User, Order, Product)                                  │
│  • Value Objects (Money, Email, Address)                            │
│  • Domain Services (business logic that doesn't fit in entities)    │
│  • Domain Events (OrderCreated, PaymentCompleted)                   │
│  • Repository Interfaces (NOT implementations)                      │
│                                                                      │
│  NO: HTTP, database, frameworks, external libraries                 │
│                                                                      │
│                                                                      │
│  APPLICATION (Use Cases)                                            │
│  ───────────────────────                                            │
│  • Use Cases / Application Services                                 │
│  • Input/Output DTOs                                                │
│  • Application-level validation                                     │
│  • Orchestration of domain objects                                  │
│                                                                      │
│  NO: HTTP, database implementations                                 │
│  YES: Repository interfaces, domain objects                         │
│                                                                      │
│                                                                      │
│  INFRASTRUCTURE (Outermost)                                         │
│  ──────────────────────────                                         │
│  • Controllers (Express, Fastify)                                   │
│  • Repository implementations (Prisma, MongoDB)                     │
│  • External service clients (Razorpay, SendGrid)                    │
│  • Database, cache, message queue                                   │
│                                                                      │
│  YES: All frameworks and libraries                                  │
│  IMPLEMENTS: Interfaces from domain/application                     │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Chapter 8: Clean Architecture Implementation

### Folder Structure

```
src/
├── modules/
│   └── order/
│       │
│       ├── domain/                      # Inner layer - Pure business logic
│       │   ├── entities/
│       │   │   └── order.entity.ts      # Order entity
│       │   ├── value-objects/
│       │   │   ├── money.vo.ts          # Money value object
│       │   │   └── order-status.vo.ts   # Order status
│       │   ├── events/
│       │   │   └── order-created.event.ts
│       │   ├── repositories/
│       │   │   └── order.repository.ts  # Interface only!
│       │   └── services/
│       │       └── order-pricing.service.ts
│       │
│       ├── application/                  # Middle layer - Use cases
│       │   ├── use-cases/
│       │   │   ├── create-order.use-case.ts
│       │   │   ├── cancel-order.use-case.ts
│       │   │   └── get-order.use-case.ts
│       │   ├── dtos/
│       │   │   ├── create-order.dto.ts
│       │   │   └── order-response.dto.ts
│       │   └── ports/                    # Interfaces for external services
│       │       ├── payment-gateway.port.ts
│       │       └── notification.port.ts
│       │
│       └── infrastructure/               # Outer layer - Frameworks & tools
│           ├── http/
│           │   ├── order.controller.ts   # Express controller
│           │   └── order.routes.ts
│           ├── persistence/
│           │   └── prisma-order.repository.ts  # Implements interface
│           └── adapters/
│               ├── razorpay-payment.adapter.ts
│               └── sendgrid-notification.adapter.ts
```

### Domain Layer

```typescript
// src/modules/order/domain/entities/order.entity.ts

import { Money } from '../value-objects/money.vo';
import { OrderStatus } from '../value-objects/order-status.vo';
import { OrderItem } from './order-item.entity';

export class Order {
  private _id: string;
  private _userId: string;
  private _items: OrderItem[];
  private _status: OrderStatus;
  private _total: Money;
  private _createdAt: Date;

  private constructor(props: OrderProps) {
    this._id = props.id;
    this._userId = props.userId;
    this._items = props.items;
    this._status = props.status;
    this._total = props.total;
    this._createdAt = props.createdAt;
  }

  // Factory method
  static create(userId: string, items: OrderItem[]): Order {
    if (items.length === 0) {
      throw new EmptyOrderError();
    }

    const total = items.reduce(
      (sum, item) => sum.add(item.totalPrice),
      Money.zero()
    );

    return new Order({
      id: generateId(),
      userId,
      items,
      status: OrderStatus.PENDING,
      total,
      createdAt: new Date()
    });
  }

  // Business logic lives in the entity
  confirm(): void {
    if (!this._status.canTransitionTo(OrderStatus.CONFIRMED)) {
      throw new InvalidOrderTransitionError(this._status, OrderStatus.CONFIRMED);
    }
    this._status = OrderStatus.CONFIRMED;
  }

  cancel(): void {
    if (!this._status.canCancel()) {
      throw new OrderCannotBeCancelledError(this._id);
    }
    this._status = OrderStatus.CANCELLED;
  }

  ship(trackingNumber: string): void {
    if (!this._status.equals(OrderStatus.CONFIRMED)) {
      throw new InvalidOrderTransitionError(this._status, OrderStatus.SHIPPED);
    }
    this._status = OrderStatus.SHIPPED;
    // Could add tracking number to a value object
  }

  // Getters (immutable access)
  get id(): string { return this._id; }
  get userId(): string { return this._userId; }
  get items(): ReadonlyArray<OrderItem> { return [...this._items]; }
  get status(): OrderStatus { return this._status; }
  get total(): Money { return this._total; }
  get createdAt(): Date { return this._createdAt; }
}
```

```typescript
// src/modules/order/domain/value-objects/money.vo.ts

export class Money {
  private constructor(
    private readonly _amount: number,
    private readonly _currency: string = 'INR'
  ) {
    if (_amount < 0) {
      throw new InvalidMoneyError('Amount cannot be negative');
    }
  }

  static of(amount: number, currency: string = 'INR'): Money {
    return new Money(amount, currency);
  }

  static zero(currency: string = 'INR'): Money {
    return new Money(0, currency);
  }

  add(other: Money): Money {
    this.ensureSameCurrency(other);
    return new Money(this._amount + other._amount, this._currency);
  }

  subtract(other: Money): Money {
    this.ensureSameCurrency(other);
    return new Money(this._amount - other._amount, this._currency);
  }

  multiply(factor: number): Money {
    return new Money(this._amount * factor, this._currency);
  }

  equals(other: Money): boolean {
    return this._amount === other._amount && this._currency === other._currency;
  }

  private ensureSameCurrency(other: Money): void {
    if (this._currency !== other._currency) {
      throw new CurrencyMismatchError(this._currency, other._currency);
    }
  }

  get amount(): number { return this._amount; }
  get currency(): string { return this._currency; }

  toString(): string {
    return `${this._currency} ${this._amount.toFixed(2)}`;
  }
}
```

```typescript
// src/modules/order/domain/repositories/order.repository.ts

// This is just an INTERFACE - no implementation details!
export interface OrderRepository {
  save(order: Order): Promise<void>;
  findById(id: string): Promise<Order | null>;
  findByUserId(userId: string): Promise<Order[]>;
  delete(id: string): Promise<void>;
}
```

### Application Layer

```typescript
// src/modules/order/application/use-cases/create-order.use-case.ts

import { Order } from '../../domain/entities/order.entity';
import { OrderRepository } from '../../domain/repositories/order.repository';
import { ProductRepository } from '../../../product/domain/repositories/product.repository';
import { PaymentGateway } from '../ports/payment-gateway.port';
import { EventBus } from '../../../../shared/events';
import { CreateOrderDTO } from '../dtos/create-order.dto';
import { OrderResponseDTO } from '../dtos/order-response.dto';

export class CreateOrderUseCase {
  constructor(
    private orderRepository: OrderRepository,     // Interface!
    private productRepository: ProductRepository, // Interface!
    private paymentGateway: PaymentGateway,       // Interface!
    private eventBus: EventBus                    // Interface!
  ) {}

  async execute(dto: CreateOrderDTO): Promise<OrderResponseDTO> {
    // 1. Validate and get products
    const orderItems = await this.buildOrderItems(dto.items);

    // 2. Create order (domain logic)
    const order = Order.create(dto.userId, orderItems);

    // 3. Process payment (via interface)
    const paymentResult = await this.paymentGateway.charge({
      amount: order.total.amount,
      currency: order.total.currency,
      customerId: dto.userId
    });

    if (!paymentResult.success) {
      throw new PaymentFailedError(paymentResult.error);
    }

    // 4. Confirm order (domain logic)
    order.confirm();

    // 5. Persist (via interface)
    await this.orderRepository.save(order);

    // 6. Emit event
    await this.eventBus.emit(new OrderCreatedEvent({
      orderId: order.id,
      userId: order.userId,
      total: order.total.amount
    }));

    // 7. Return DTO (not domain entity)
    return OrderResponseDTO.fromEntity(order);
  }

  private async buildOrderItems(items: CreateOrderDTO['items']): Promise<OrderItem[]> {
    const orderItems: OrderItem[] = [];

    for (const item of items) {
      const product = await this.productRepository.findById(item.productId);

      if (!product) {
        throw new ProductNotFoundError(item.productId);
      }

      if (!product.hasStock(item.quantity)) {
        throw new InsufficientStockError(product.id, item.quantity);
      }

      orderItems.push(OrderItem.create(product, item.quantity));
    }

    return orderItems;
  }
}
```

```typescript
// src/modules/order/application/ports/payment-gateway.port.ts

// This is the interface that infrastructure must implement
export interface PaymentGateway {
  charge(request: ChargeRequest): Promise<ChargeResult>;
  refund(request: RefundRequest): Promise<RefundResult>;
}

export interface ChargeRequest {
  amount: number;
  currency: string;
  customerId: string;
}

export interface ChargeResult {
  success: boolean;
  transactionId?: string;
  error?: string;
}
```

### Infrastructure Layer

```typescript
// src/modules/order/infrastructure/persistence/prisma-order.repository.ts

import { PrismaClient } from '@prisma/client';
import { Order } from '../../domain/entities/order.entity';
import { OrderRepository } from '../../domain/repositories/order.repository';

// Implements the domain interface using Prisma
export class PrismaOrderRepository implements OrderRepository {
  constructor(private prisma: PrismaClient) {}

  async save(order: Order): Promise<void> {
    await this.prisma.order.upsert({
      where: { id: order.id },
      update: this.toDatabase(order),
      create: this.toDatabase(order)
    });
  }

  async findById(id: string): Promise<Order | null> {
    const data = await this.prisma.order.findUnique({
      where: { id },
      include: { items: true }
    });

    if (!data) return null;
    return this.toDomain(data);
  }

  async findByUserId(userId: string): Promise<Order[]> {
    const data = await this.prisma.order.findMany({
      where: { userId },
      include: { items: true },
      orderBy: { createdAt: 'desc' }
    });

    return data.map(d => this.toDomain(d));
  }

  async delete(id: string): Promise<void> {
    await this.prisma.order.delete({ where: { id } });
  }

  // Map domain entity to database format
  private toDatabase(order: Order): any {
    return {
      id: order.id,
      userId: order.userId,
      status: order.status.value,
      totalAmount: order.total.amount,
      totalCurrency: order.total.currency,
      createdAt: order.createdAt,
      items: {
        create: order.items.map(item => ({
          productId: item.productId,
          quantity: item.quantity,
          unitPrice: item.unitPrice.amount
        }))
      }
    };
  }

  // Map database format to domain entity
  private toDomain(data: any): Order {
    return Order.reconstitute({
      id: data.id,
      userId: data.userId,
      status: OrderStatus.fromString(data.status),
      total: Money.of(data.totalAmount, data.totalCurrency),
      createdAt: data.createdAt,
      items: data.items.map((item: any) => OrderItem.reconstitute({
        productId: item.productId,
        quantity: item.quantity,
        unitPrice: Money.of(item.unitPrice)
      }))
    });
  }
}
```

```typescript
// src/modules/order/infrastructure/adapters/razorpay-payment.adapter.ts

import Razorpay from 'razorpay';
import { PaymentGateway, ChargeRequest, ChargeResult } from '../../application/ports/payment-gateway.port';

// Implements the application port using Razorpay
export class RazorpayPaymentAdapter implements PaymentGateway {
  private client: Razorpay;

  constructor(keyId: string, keySecret: string) {
    this.client = new Razorpay({ key_id: keyId, key_secret: keySecret });
  }

  async charge(request: ChargeRequest): Promise<ChargeResult> {
    try {
      const payment = await this.client.payments.create({
        amount: request.amount * 100, // Razorpay uses paise
        currency: request.currency,
        customer_id: request.customerId
      });

      return {
        success: payment.status === 'captured',
        transactionId: payment.id
      };
    } catch (error) {
      return {
        success: false,
        error: error.message
      };
    }
  }

  async refund(request: RefundRequest): Promise<RefundResult> {
    // Implementation
  }
}
```

```typescript
// src/modules/order/infrastructure/http/order.controller.ts

import { Request, Response } from 'express';
import { CreateOrderUseCase } from '../../application/use-cases/create-order.use-case';
import { CreateOrderDTO } from '../../application/dtos/create-order.dto';

// Controller is thin - just handles HTTP concerns
export class OrderController {
  constructor(private createOrderUseCase: CreateOrderUseCase) {}

  async create(req: Request, res: Response): Promise<void> {
    try {
      // Map HTTP request to DTO
      const dto: CreateOrderDTO = {
        userId: req.user.id,
        items: req.body.items
      };

      // Execute use case
      const result = await this.createOrderUseCase.execute(dto);

      // Return HTTP response
      res.status(201).json(result);
    } catch (error) {
      this.handleError(error, res);
    }
  }

  private handleError(error: Error, res: Response): void {
    if (error instanceof ProductNotFoundError) {
      res.status(404).json({ error: error.message });
    } else if (error instanceof InsufficientStockError) {
      res.status(400).json({ error: error.message });
    } else if (error instanceof PaymentFailedError) {
      res.status(402).json({ error: error.message });
    } else {
      res.status(500).json({ error: 'Internal server error' });
    }
  }
}
```

### Dependency Injection (Wiring It Together)

```typescript
// src/modules/order/order.module.ts

import { PrismaClient } from '@prisma/client';
import { CreateOrderUseCase } from './application/use-cases/create-order.use-case';
import { PrismaOrderRepository } from './infrastructure/persistence/prisma-order.repository';
import { RazorpayPaymentAdapter } from './infrastructure/adapters/razorpay-payment.adapter';
import { OrderController } from './infrastructure/http/order.controller';

export function createOrderModule(prisma: PrismaClient, config: Config) {
  // Create infrastructure implementations
  const orderRepository = new PrismaOrderRepository(prisma);
  const paymentGateway = new RazorpayPaymentAdapter(
    config.razorpayKeyId,
    config.razorpayKeySecret
  );

  // Create use cases with dependencies injected
  const createOrderUseCase = new CreateOrderUseCase(
    orderRepository,
    productRepository,
    paymentGateway,
    eventBus
  );

  // Create controller with use cases
  const controller = new OrderController(createOrderUseCase);

  return { controller };
}
```

### Benefits of Clean Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│              CLEAN ARCHITECTURE BENEFITS                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1. TESTABILITY                                                     │
│     Domain and application layers can be tested without DB/HTTP     │
│     Just mock the interfaces                                        │
│                                                                      │
│  2. FLEXIBILITY                                                     │
│     Switch from Prisma to TypeORM? Just new repository impl         │
│     Switch from Express to Fastify? Just new controller             │
│     Switch from Razorpay to Stripe? Just new adapter                │
│                                                                      │
│  3. BUSINESS LOGIC PROTECTION                                       │
│     Core business rules don't change when frameworks change         │
│     Domain is framework-agnostic                                    │
│                                                                      │
│  4. CLEAR BOUNDARIES                                                │
│     Easy to understand what each layer does                         │
│     New developers learn faster                                     │
│                                                                      │
│  5. MAINTAINABILITY                                                 │
│     Changes are localized to specific layers                        │
│     Less risk of breaking unrelated code                            │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

# Part 3: Event-Driven Architecture

*"Systems that react to what happens"*

---

## Chapter 9: Beyond Request-Response

### The Limitation of Request-Response

```
Traditional Request-Response:
─────────────────────────────

Client ──Request──▶ Service A ──Request──▶ Service B ──Request──▶ Service C
       ◀─Response──          ◀─Response──          ◀─Response──

Problems:
• Client waits for entire chain
• Service A must know about B, B must know about C
• If C is slow/down, everything is slow/down
• Adding new steps requires changing A or B
```

### Event-Driven Approach

```
Event-Driven:
─────────────

Client ──Request──▶ Service A
       ◀─Response── (immediate)
                    │
                    │ emit(OrderCreated)
                    ▼
              ┌─────────────┐
              │ Event Bus   │
              └─────┬───────┘
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
    Service B   Service C   Service D
    (inventory) (email)     (analytics)

Benefits:
• Client gets immediate response
• Service A doesn't know about B, C, D
• Services are decoupled
• Easy to add new consumers
```

---

## Chapter 10: Event Types

```
┌─────────────────────────────────────────────────────────────────────┐
│                      EVENT TYPES                                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  DOMAIN EVENTS                                                      │
│  ─────────────                                                      │
│  Something that happened in the business domain                     │
│  Past tense: OrderCreated, PaymentCompleted, UserRegistered         │
│                                                                      │
│  Examples:                                                          │
│  • OrderCreated { orderId, userId, items, total }                   │
│  • PaymentCompleted { paymentId, orderId, amount }                  │
│  • ProductOutOfStock { productId, lastOrderId }                     │
│                                                                      │
│                                                                      │
│  INTEGRATION EVENTS                                                 │
│  ──────────────────                                                 │
│  Events for communication between services/modules                  │
│  May be different from domain events (filtered, enriched)           │
│                                                                      │
│  Examples:                                                          │
│  • OrderReadyForShipment { orderId, warehouseId, items }            │
│  • InventoryLow { productId, currentStock, threshold }              │
│                                                                      │
│                                                                      │
│  COMMANDS vs EVENTS                                                 │
│  ─────────────────                                                  │
│  Command: "Do this" (imperative) - CreateOrder, SendEmail           │
│  Event: "This happened" (past tense) - OrderCreated, EmailSent      │
│                                                                      │
│  Commands have one handler                                          │
│  Events can have many handlers                                      │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Chapter 11: Implementing Event-Driven Architecture

### Event Definitions

```typescript
// src/shared/events/base.event.ts

export abstract class DomainEvent {
  readonly eventId: string;
  readonly occurredAt: Date;
  readonly eventType: string;

  constructor() {
    this.eventId = generateUUID();
    this.occurredAt = new Date();
    this.eventType = this.constructor.name;
  }

  abstract toJSON(): Record<string, unknown>;
}
```

```typescript
// src/modules/order/domain/events/order-events.ts

export class OrderCreatedEvent extends DomainEvent {
  constructor(
    public readonly orderId: string,
    public readonly userId: string,
    public readonly items: Array<{ productId: string; quantity: number }>,
    public readonly total: number
  ) {
    super();
  }

  toJSON() {
    return {
      eventId: this.eventId,
      eventType: this.eventType,
      occurredAt: this.occurredAt,
      orderId: this.orderId,
      userId: this.userId,
      items: this.items,
      total: this.total
    };
  }
}

export class OrderShippedEvent extends DomainEvent {
  constructor(
    public readonly orderId: string,
    public readonly trackingNumber: string,
    public readonly carrier: string,
    public readonly estimatedDelivery: Date
  ) {
    super();
  }

  toJSON() { /* ... */ }
}

export class OrderCancelledEvent extends DomainEvent {
  constructor(
    public readonly orderId: string,
    public readonly reason: string,
    public readonly refundAmount: number
  ) {
    super();
  }

  toJSON() { /* ... */ }
}
```

### Event Handlers

```typescript
// src/modules/inventory/application/event-handlers/order-created.handler.ts

export class OrderCreatedHandler implements EventHandler<OrderCreatedEvent> {
  constructor(private inventoryService: InventoryService) {}

  async handle(event: OrderCreatedEvent): Promise<void> {
    // Reserve inventory for each item
    for (const item of event.items) {
      await this.inventoryService.reserve(
        item.productId,
        item.quantity,
        event.orderId
      );
    }

    console.log(`Inventory reserved for order ${event.orderId}`);
  }
}
```

```typescript
// src/modules/notification/application/event-handlers/order-events.handler.ts

export class OrderNotificationHandler {
  constructor(
    private emailService: EmailService,
    private smsService: SMSService,
    private userRepository: UserRepository
  ) {}

  async handleOrderCreated(event: OrderCreatedEvent): Promise<void> {
    const user = await this.userRepository.findById(event.userId);
    if (!user) return;

    await Promise.all([
      this.emailService.send({
        to: user.email,
        template: 'order-confirmation',
        data: { orderId: event.orderId, total: event.total }
      }),
      this.smsService.send({
        to: user.phone,
        message: `Your order ${event.orderId} is confirmed! Total: ₹${event.total}`
      })
    ]);
  }

  async handleOrderShipped(event: OrderShippedEvent): Promise<void> {
    // Send shipping notification
  }

  async handleOrderCancelled(event: OrderCancelledEvent): Promise<void> {
    // Send cancellation notification
  }
}
```

```typescript
// src/modules/analytics/application/event-handlers/order-analytics.handler.ts

export class OrderAnalyticsHandler {
  constructor(private analyticsService: AnalyticsService) {}

  async handleOrderCreated(event: OrderCreatedEvent): Promise<void> {
    await this.analyticsService.track('order_created', {
      orderId: event.orderId,
      userId: event.userId,
      total: event.total,
      itemCount: event.items.length,
      timestamp: event.occurredAt
    });
  }

  async handleOrderCancelled(event: OrderCancelledEvent): Promise<void> {
    await this.analyticsService.track('order_cancelled', {
      orderId: event.orderId,
      reason: event.reason,
      refundAmount: event.refundAmount
    });
  }
}
```

### Registering Event Handlers

```typescript
// src/shared/events/event-bus.ts

type EventHandler<T extends DomainEvent> = (event: T) => Promise<void>;

export class EventBus {
  private handlers: Map<string, EventHandler<any>[]> = new Map();

  subscribe<T extends DomainEvent>(
    eventType: new (...args: any[]) => T,
    handler: EventHandler<T>
  ): void {
    const eventName = eventType.name;
    const handlers = this.handlers.get(eventName) || [];
    handlers.push(handler);
    this.handlers.set(eventName, handlers);
  }

  async publish<T extends DomainEvent>(event: T): Promise<void> {
    const eventName = event.constructor.name;
    const handlers = this.handlers.get(eventName) || [];

    // Execute all handlers (could be parallel or sequential)
    await Promise.all(handlers.map(handler => handler(event)));
  }
}
```

```typescript
// src/bootstrap/event-subscriptions.ts

export function setupEventSubscriptions(
  eventBus: EventBus,
  handlers: {
    inventory: OrderCreatedHandler;
    notification: OrderNotificationHandler;
    analytics: OrderAnalyticsHandler;
  }
): void {
  // Order Created → Multiple handlers react
  eventBus.subscribe(OrderCreatedEvent, (event) =>
    handlers.inventory.handle(event)
  );

  eventBus.subscribe(OrderCreatedEvent, (event) =>
    handlers.notification.handleOrderCreated(event)
  );

  eventBus.subscribe(OrderCreatedEvent, (event) =>
    handlers.analytics.handleOrderCreated(event)
  );

  // Order Shipped
  eventBus.subscribe(OrderShippedEvent, (event) =>
    handlers.notification.handleOrderShipped(event)
  );

  // Order Cancelled
  eventBus.subscribe(OrderCancelledEvent, (event) =>
    handlers.notification.handleOrderCancelled(event)
  );

  eventBus.subscribe(OrderCancelledEvent, (event) =>
    handlers.inventory.handleOrderCancelled(event)
  );

  eventBus.subscribe(OrderCancelledEvent, (event) =>
    handlers.analytics.handleOrderCancelled(event)
  );
}
```

---

## Chapter 12: Event Sourcing (Introduction)

### Traditional State Storage vs Event Sourcing

```
┌─────────────────────────────────────────────────────────────────────┐
│               TRADITIONAL vs EVENT SOURCING                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  TRADITIONAL (Store Current State):                                 │
│  ──────────────────────────────────                                 │
│                                                                      │
│  orders table:                                                      │
│  ┌────────┬───────────┬────────┬──────────────┐                    │
│  │   id   │   status  │  total │  updated_at  │                    │
│  ├────────┼───────────┼────────┼──────────────┤                    │
│  │ ord_1  │ cancelled │  1000  │ 2024-01-15   │                    │
│  └────────┴───────────┴────────┴──────────────┘                    │
│                                                                      │
│  We only see the final state. History is lost.                      │
│  Why was it cancelled? When was it shipped? We don't know.          │
│                                                                      │
│                                                                      │
│  EVENT SOURCING (Store Events):                                     │
│  ──────────────────────────────                                     │
│                                                                      │
│  order_events table:                                                │
│  ┌─────────┬────────────────────┬───────────────────────────────┐  │
│  │order_id │     event_type     │            data               │  │
│  ├─────────┼────────────────────┼───────────────────────────────┤  │
│  │ ord_1   │ OrderCreated       │ {userId, items, total: 1000}  │  │
│  │ ord_1   │ PaymentCompleted   │ {paymentId, amount: 1000}     │  │
│  │ ord_1   │ OrderConfirmed     │ {}                            │  │
│  │ ord_1   │ OrderShipped       │ {trackingNumber, carrier}     │  │
│  │ ord_1   │ OrderCancelled     │ {reason: "customer request"}  │  │
│  │ ord_1   │ RefundIssued       │ {amount: 1000}                │  │
│  └─────────┴────────────────────┴───────────────────────────────┘  │
│                                                                      │
│  Current state = replay all events                                  │
│  Complete history preserved                                         │
│  Can answer: "What happened?" "When?" "Why?"                        │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Event Sourcing Benefits

```
┌─────────────────────────────────────────────────────────────────────┐
│                EVENT SOURCING BENEFITS                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1. COMPLETE AUDIT TRAIL                                            │
│     Every change is recorded                                        │
│     "Who did what, when, and why"                                   │
│     Required for financial systems, healthcare                      │
│                                                                      │
│  2. TIME TRAVEL                                                     │
│     Reconstruct state at any point in time                          │
│     "What was the order status on Jan 15?"                          │
│                                                                      │
│  3. DEBUGGING                                                       │
│     Replay events to understand bugs                                │
│     "What sequence of events caused this?"                          │
│                                                                      │
│  4. ANALYTICS                                                       │
│     Rich history for analysis                                       │
│     "How long do orders stay in pending?"                           │
│                                                                      │
│  5. FLEXIBILITY                                                     │
│     Build new read models from existing events                      │
│     Add new features without changing data model                    │
│                                                                      │
│                                                                      │
│  TRADE-OFFS:                                                        │
│  ───────────                                                        │
│  • More complex than CRUD                                           │
│  • Eventually consistent                                            │
│  • Event schema evolution challenges                                │
│  • Need event store infrastructure                                  │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Simple Event Sourcing Implementation

```typescript
// src/modules/order/domain/order.aggregate.ts

export class Order extends AggregateRoot {
  private _id: string;
  private _userId: string;
  private _items: OrderItem[] = [];
  private _status: OrderStatus;
  private _total: Money;

  // Private constructor - can only be created via events
  private constructor() {
    super();
  }

  // Factory method that creates order and records event
  static create(userId: string, items: OrderItem[]): Order {
    const order = new Order();

    // Raise event (this will also apply the event to update state)
    order.raise(new OrderCreatedEvent(
      generateId(),
      userId,
      items,
      items.reduce((sum, item) => sum + item.total, 0)
    ));

    return order;
  }

  // Reconstruct from events
  static fromHistory(events: DomainEvent[]): Order {
    const order = new Order();
    events.forEach(event => order.apply(event));
    return order;
  }

  // Commands that produce events
  confirm(): void {
    if (this._status !== OrderStatus.PENDING) {
      throw new InvalidOperationError('Can only confirm pending orders');
    }
    this.raise(new OrderConfirmedEvent(this._id));
  }

  ship(trackingNumber: string, carrier: string): void {
    if (this._status !== OrderStatus.CONFIRMED) {
      throw new InvalidOperationError('Can only ship confirmed orders');
    }
    this.raise(new OrderShippedEvent(this._id, trackingNumber, carrier));
  }

  cancel(reason: string): void {
    if (this._status === OrderStatus.DELIVERED) {
      throw new InvalidOperationError('Cannot cancel delivered orders');
    }
    this.raise(new OrderCancelledEvent(this._id, reason));
  }

  // Apply events to update state
  protected apply(event: DomainEvent): void {
    switch (event.constructor) {
      case OrderCreatedEvent:
        this.applyOrderCreated(event as OrderCreatedEvent);
        break;
      case OrderConfirmedEvent:
        this._status = OrderStatus.CONFIRMED;
        break;
      case OrderShippedEvent:
        this._status = OrderStatus.SHIPPED;
        break;
      case OrderCancelledEvent:
        this._status = OrderStatus.CANCELLED;
        break;
    }
  }

  private applyOrderCreated(event: OrderCreatedEvent): void {
    this._id = event.orderId;
    this._userId = event.userId;
    this._items = event.items;
    this._total = Money.of(event.total);
    this._status = OrderStatus.PENDING;
  }
}
```

```typescript
// src/shared/domain/aggregate-root.ts

export abstract class AggregateRoot {
  private _uncommittedEvents: DomainEvent[] = [];

  protected raise(event: DomainEvent): void {
    // Apply the event to update state
    this.apply(event);
    // Store it for persistence
    this._uncommittedEvents.push(event);
  }

  protected abstract apply(event: DomainEvent): void;

  getUncommittedEvents(): DomainEvent[] {
    return [...this._uncommittedEvents];
  }

  clearUncommittedEvents(): void {
    this._uncommittedEvents = [];
  }
}
```

```typescript
// src/modules/order/infrastructure/event-store.ts

export class OrderEventStore {
  constructor(private db: Database) {}

  async save(orderId: string, events: DomainEvent[]): Promise<void> {
    const eventRecords = events.map((event, index) => ({
      aggregateId: orderId,
      eventType: event.constructor.name,
      eventData: JSON.stringify(event.toJSON()),
      version: index,
      occurredAt: event.occurredAt
    }));

    await this.db.orderEvents.createMany({ data: eventRecords });
  }

  async getEvents(orderId: string): Promise<DomainEvent[]> {
    const records = await this.db.orderEvents.findMany({
      where: { aggregateId: orderId },
      orderBy: { version: 'asc' }
    });

    return records.map(record => this.deserializeEvent(record));
  }

  private deserializeEvent(record: any): DomainEvent {
    const data = JSON.parse(record.eventData);
    // Use a factory to create the right event type
    return EventFactory.create(record.eventType, data);
  }
}
```

---

## Chapter 13: Architecture Patterns Summary

```
┌─────────────────────────────────────────────────────────────────────┐
│                  ARCHITECTURE CHEAT SHEET                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  MONOLITH vs MICROSERVICES                                          │
│  ─────────────────────────                                          │
│  • Start with modular monolith                                      │
│  • Split into services when you NEED to (not before)                │
│  • Microservices add complexity - earn that complexity              │
│                                                                      │
│  CLEAN ARCHITECTURE                                                 │
│  ──────────────────                                                 │
│  • Domain at center - pure business logic                           │
│  • Application orchestrates domain                                  │
│  • Infrastructure implements interfaces                             │
│  • Dependencies point inward                                        │
│                                                                      │
│  EVENT-DRIVEN ARCHITECTURE                                          │
│  ─────────────────────────                                          │
│  • Services communicate via events                                  │
│  • Loose coupling, high cohesion                                    │
│  • Producers don't know consumers                                   │
│  • Easy to add new reactions                                        │
│                                                                      │
│  EVENT SOURCING                                                     │
│  ──────────────                                                     │
│  • Store events, not state                                          │
│  • Complete audit trail                                             │
│  • Time travel debugging                                            │
│  • Use when audit/history is critical                               │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

# Epilogue: The Senior Engineer

## Month 24 at ShopEasy

Two years have passed. Raj reflects on his journey.

**Month 1:** He wrote 150-line functions with everything mixed together.

**Month 24:** He designs systems with clear boundaries, proper abstractions, and sustainable architectures.

The ShopEasy architecture now:

```
┌─────────────────────────────────────────────────────────────────────┐
│                   SHOPEASY FINAL ARCHITECTURE                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  MODULAR MONOLITH (Core Business)                                   │
│  ─────────────────────────────────                                  │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐           │   │
│  │  │  User   │ │  Order  │ │ Product │ │ Payment │           │   │
│  │  │ Module  │ │ Module  │ │ Module  │ │ Module  │           │   │
│  │  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘           │   │
│  │       └──────────┬┴───────────┴───────────┘                 │   │
│  │                  │                                           │   │
│  │            Event Bus (Internal)                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          │                                          │
│                    Message Queue                                    │
│                          │                                          │
│  ┌───────────────────────┼───────────────────────┐                 │
│  │                       │                       │                 │
│  │  EXTRACTED SERVICES   │   SPECIALIZED SERVICES│                 │
│  │  ──────────────────   │   ────────────────────│                 │
│  │                       │                       │                 │
│  │  ┌───────────────┐    │   ┌───────────────┐  │                 │
│  │  │ Notification  │    │   │ Recommendation│  │                 │
│  │  │   Service     │◀───┤   │   Service     │◀─┤                 │
│  │  │ (Node.js)     │    │   │   (Python)    │  │                 │
│  │  └───────────────┘    │   └───────────────┘  │                 │
│  │                       │                       │                 │
│  │  ┌───────────────┐    │   ┌───────────────┐  │                 │
│  │  │   Analytics   │    │   │    Search     │  │                 │
│  │  │   Service     │◀───┘   │   Service     │◀─┘                 │
│  │  │ (ClickHouse)  │        │ (Elasticsearch)│                    │
│  │  └───────────────┘        └───────────────┘                    │
│  │                                                                 │
│  └─────────────────────────────────────────────────────────────────┘
│                                                                      │
│  • Core business stays in modular monolith                          │
│  • Specialized concerns extracted as services                       │
│  • Clean architecture within each module                            │
│  • Event-driven communication between services                      │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

> **Raj:** "I used to think senior engineers just wrote more code. Now I understand - they design systems that can evolve, that teams can work on independently, that can handle growth."

> **Arjun:** "You've learned the most important lesson: architecture is not about the perfect design. It's about making the right trade-offs for your context. And those trade-offs change as you grow."

---

## The Complete Journey

```
┌─────────────────────────────────────────────────────────────────────┐
│            RAJ'S JOURNEY: JUNIOR TO SENIOR                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  PART 1: SOLID PRINCIPLES                                           │
│  Learned to write maintainable code at the function/class level     │
│                                                                      │
│  PART 2: DESIGN PATTERNS                                            │
│  Learned proven solutions to common problems                        │
│                                                                      │
│  PART 3: TESTING                                                    │
│  Learned to verify code works and protect against regressions       │
│                                                                      │
│  PART 4: SYSTEM DESIGN                                              │
│  Learned to design scalable systems (APIs, DB, caching, queues)     │
│                                                                      │
│  PART 5: DEVOPS                                                     │
│  Learned to ship code safely and automatically                      │
│                                                                      │
│  PART 6: ARCHITECTURE                                               │
│  Learned to structure entire systems for long-term success          │
│                                                                      │
│                                                                      │
│  THE SENIOR MINDSET:                                                │
│  ──────────────────                                                 │
│  • Think in trade-offs, not absolutes                               │
│  • Design for change, not perfection                                │
│  • Complexity is the enemy - earn it                                │
│  • Systems outlive the code - make them evolvable                   │
│  • Teams build systems - design for collaboration                   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Final Words

> **Raj to a new junior developer:**
>
> "When I started, I thought being senior meant knowing more frameworks and writing more code. I was wrong.
>
> Being senior means:
> - Knowing WHEN to use something, not just HOW
> - Making code others can understand and change
> - Thinking about the system, not just your feature
> - Asking 'what happens when this grows 10x?'
> - Knowing that the simplest solution is usually the best
>
> The code you write today, someone will maintain tomorrow. Maybe that someone is you. Write code you'd want to inherit."

---

*The End of Raj's Journey. The Beginning of Yours.*
