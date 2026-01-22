# The Journey of Raj: Part 2 - Design Patterns

*Continuing Raj's journey from Junior to Senior Developer*

---

## Previously...

Raj learned SOLID principles and transformed his chaotic checkout system into clean, maintainable code. He's been at ShopEasy for 4 months now. His manager Arjun notices his growth and assigns him to a bigger project: **rebuilding the entire order management system**.

This is where Raj discovers Design Patterns - proven solutions to common problems that developers have faced for decades.

---

# Part 1: Creational Patterns

*"How should I create objects?"*

These patterns deal with object creation - making it flexible, reusable, and controlled.

---

## Chapter 1: The Database Connection Disaster

### Month 5 at ShopEasy - The Problem

Raj is building multiple services that need database access:

```typescript
// orderService.ts
class OrderService {
  private db: Database;

  constructor() {
    this.db = new Database({
      host: 'localhost',
      port: 5432,
      username: 'admin',
      password: 'secret123',
      database: 'shopeasy'
    });
  }

  async getOrders() {
    return this.db.query('SELECT * FROM orders');
  }
}

// userService.ts
class UserService {
  private db: Database;

  constructor() {
    this.db = new Database({
      host: 'localhost',
      port: 5432,
      username: 'admin',
      password: 'secret123',
      database: 'shopeasy'
    });
  }

  async getUsers() {
    return this.db.query('SELECT * FROM users');
  }
}

// inventoryService.ts
class InventoryService {
  private db: Database;

  constructor() {
    this.db = new Database({
      host: 'localhost',
      port: 5432,
      username: 'admin',
      password: 'secret123',
      database: 'shopeasy'
    });
  }

  async getInventory() {
    return this.db.query('SELECT * FROM inventory');
  }
}
```

### The Problems Raj Discovers

**Monday morning:** The app crashes.

```
Error: Too many database connections (limit: 100)
```

Each service creates its OWN database connection. With 50 services running, that's 50+ connections. Under load, this explodes.

**Other problems:**
- Credentials are duplicated everywhere
- If database host changes, modify 50 files
- No connection pooling or reuse
- Testing requires 50 mock database setups

> **Arjun:** "You need exactly ONE database connection shared across the entire application. This is called the **Singleton Pattern**."

---

## Chapter 2: Singleton Pattern - One Instance to Rule Them All

### The Concept

> **Singleton**: Ensure a class has only ONE instance, and provide a global point of access to it.

### When to Use It

- Database connections
- Configuration managers
- Logging services
- Cache managers
- Thread pools

Basically: **resources that are expensive to create and should be shared**.

### The Implementation

```typescript
// database/DatabaseConnection.ts

class DatabaseConnection {
  private static instance: DatabaseConnection | null = null;
  private connection: Database;
  private isConnected: boolean = false;

  // Private constructor - nobody can call 'new DatabaseConnection()'
  private constructor() {
    this.connection = new Database({
      host: process.env.DB_HOST,
      port: parseInt(process.env.DB_PORT || '5432'),
      username: process.env.DB_USER,
      password: process.env.DB_PASSWORD,
      database: process.env.DB_NAME,
      pool: {
        min: 5,
        max: 20  // Connection pooling!
      }
    });
  }

  // The only way to get the instance
  public static getInstance(): DatabaseConnection {
    if (!DatabaseConnection.instance) {
      DatabaseConnection.instance = new DatabaseConnection();
    }
    return DatabaseConnection.instance;
  }

  public async connect(): Promise<void> {
    if (!this.isConnected) {
      await this.connection.connect();
      this.isConnected = true;
      console.log('Database connected');
    }
  }

  public async query<T>(sql: string, params?: any[]): Promise<T[]> {
    if (!this.isConnected) {
      await this.connect();
    }
    return this.connection.query(sql, params);
  }

  public async disconnect(): Promise<void> {
    if (this.isConnected) {
      await this.connection.end();
      this.isConnected = false;
      DatabaseConnection.instance = null;
    }
  }
}

export default DatabaseConnection;
```

### Using the Singleton

```typescript
// orderService.ts
import DatabaseConnection from './database/DatabaseConnection';

class OrderService {
  private db = DatabaseConnection.getInstance();  // Gets the SAME instance

  async getOrders() {
    return this.db.query('SELECT * FROM orders');
  }
}

// userService.ts
import DatabaseConnection from './database/DatabaseConnection';

class UserService {
  private db = DatabaseConnection.getInstance();  // SAME instance as OrderService!

  async getUsers() {
    return this.db.query('SELECT * FROM users');
  }
}

// inventoryService.ts
import DatabaseConnection from './database/DatabaseConnection';

class InventoryService {
  private db = DatabaseConnection.getInstance();  // Still the SAME instance!

  async getInventory() {
    return this.db.query('SELECT * FROM inventory');
  }
}
```

### What Happens Now

```typescript
// All three services share ONE connection

const orderService = new OrderService();
const userService = new UserService();
const inventoryService = new InventoryService();

// Internally, they all use the same DatabaseConnection.instance
// Total connections: 1 (with a pool of 5-20)
// Before: 50+ connections causing crashes
```

### The Visualization

```
BEFORE (Multiple Instances):
════════════════════════════

┌──────────────┐     ┌──────────────┐
│ OrderService │     │  UserService │
│              │     │              │
│ new Database │     │ new Database │
└──────┬───────┘     └──────┬───────┘
       │                    │
       ▼                    ▼
  ┌─────────┐          ┌─────────┐
  │ Conn #1 │          │ Conn #2 │
  └─────────┘          └─────────┘
                                      ... x50 services = 50 connections!


AFTER (Singleton):
══════════════════

┌──────────────┐     ┌──────────────┐     ┌─────────────────┐
│ OrderService │     │  UserService │     │InventoryService │
│              │     │              │     │                 │
│ getInstance()│     │ getInstance()│     │  getInstance()  │
└──────┬───────┘     └──────┬───────┘     └────────┬────────┘
       │                    │                      │
       └────────────────────┼──────────────────────┘
                            │
                            ▼
              ┌─────────────────────────┐
              │   DatabaseConnection    │
              │      (Singleton)        │
              │                         │
              │  One instance shared    │
              │  Connection pool: 5-20  │
              └─────────────────────────┘
                            │
                            ▼
                     ┌──────────┐
                     │ Database │
                     └──────────┘
```

### Real-World Analogy

> **Arjun:** "Think of the company's CEO. There's only ONE CEO at a time. Multiple departments don't each hire their own CEO. Everyone refers to THE CEO. If you need to talk to leadership, you go to that one person."

### Singleton Gotchas

| Issue | Solution |
|-------|----------|
| Hard to test (global state) | Allow resetting instance in tests |
| Thread safety (in multi-threaded languages) | Use double-checked locking or eager initialization |
| Hidden dependencies | Consider Dependency Injection instead for business logic |

```typescript
// For testing - add a reset method
class DatabaseConnection {
  // ... existing code ...

  // Only for testing!
  public static resetInstance(): void {
    if (process.env.NODE_ENV === 'test') {
      DatabaseConnection.instance = null;
    }
  }
}
```

---

## Chapter 3: The Notification Nightmare

### Month 5, Week 2 - A New Problem

ShopEasy sends notifications through multiple channels:
- Email (SendGrid)
- SMS (Twilio)
- Push (Firebase)
- WhatsApp (WhatsApp Business API)

Raj starts writing:

```typescript
// WRONG APPROACH - Creating notifications directly

class OrderService {
  async notifyOrderShipped(order: Order, user: User) {
    const channel = user.preferredChannel;

    if (channel === 'email') {
      const notification = new EmailNotification(
        new SendGridClient(process.env.SENDGRID_KEY),
        user.email,
        'Order Shipped!',
        `Your order ${order.id} has been shipped.`
      );
      await notification.send();

    } else if (channel === 'sms') {
      const notification = new SMSNotification(
        new TwilioClient(process.env.TWILIO_SID, process.env.TWILIO_TOKEN),
        user.phone,
        `ShopEasy: Order ${order.id} shipped!`
      );
      await notification.send();

    } else if (channel === 'push') {
      const notification = new PushNotification(
        new FirebaseClient(process.env.FIREBASE_KEY),
        user.deviceToken,
        'Order Shipped!',
        `Your order ${order.id} has been shipped.`
      );
      await notification.send();

    } else if (channel === 'whatsapp') {
      const notification = new WhatsAppNotification(
        new WhatsAppClient(process.env.WA_TOKEN),
        user.phone,
        `Your ShopEasy order ${order.id} has been shipped! Track it here: ${order.trackingUrl}`
      );
      await notification.send();
    }
  }
}
```

### The Problems

1. **OrderService knows too much** - It knows about SendGrid, Twilio, Firebase, WhatsApp APIs
2. **Duplicate if-else everywhere** - Every service that sends notifications has this same logic
3. **Adding new channels** - Must modify every file that sends notifications
4. **Violates Open-Closed** - Can't add new channels without changing existing code

> **Arjun:** "The creation logic should be centralized. You need a **Factory**."

---

## Chapter 4: Factory Pattern - Let Someone Else Create Objects

### The Concept

> **Factory Pattern**: Define an interface for creating objects, but let subclasses/factory methods decide which class to instantiate.

Instead of: `new EmailNotification(...)` scattered everywhere
Use: `NotificationFactory.create('email')` in one place

### Simple Factory Implementation

```typescript
// notifications/Notification.ts - The common interface

interface Notification {
  send(): Promise<NotificationResult>;
}

interface NotificationResult {
  success: boolean;
  messageId?: string;
  error?: string;
}
```

```typescript
// notifications/types/EmailNotification.ts

class EmailNotification implements Notification {
  constructor(
    private to: string,
    private subject: string,
    private body: string,
    private emailClient: EmailClient
  ) {}

  async send(): Promise<NotificationResult> {
    try {
      const result = await this.emailClient.send({
        to: this.to,
        subject: this.subject,
        html: this.body
      });
      return { success: true, messageId: result.id };
    } catch (error) {
      return { success: false, error: error.message };
    }
  }
}
```

```typescript
// notifications/types/SMSNotification.ts

class SMSNotification implements Notification {
  constructor(
    private to: string,
    private message: string,
    private smsClient: SMSClient
  ) {}

  async send(): Promise<NotificationResult> {
    try {
      const result = await this.smsClient.send({
        to: this.to,
        body: this.message
      });
      return { success: true, messageId: result.sid };
    } catch (error) {
      return { success: false, error: error.message };
    }
  }
}
```

```typescript
// notifications/types/PushNotification.ts

class PushNotification implements Notification {
  constructor(
    private deviceToken: string,
    private title: string,
    private body: string,
    private pushClient: PushClient
  ) {}

  async send(): Promise<NotificationResult> {
    try {
      const result = await this.pushClient.send({
        token: this.deviceToken,
        notification: { title: this.title, body: this.body }
      });
      return { success: true, messageId: result.messageId };
    } catch (error) {
      return { success: false, error: error.message };
    }
  }
}
```

```typescript
// notifications/types/WhatsAppNotification.ts

class WhatsAppNotification implements Notification {
  constructor(
    private to: string,
    private message: string,
    private waClient: WhatsAppClient
  ) {}

  async send(): Promise<NotificationResult> {
    try {
      const result = await this.waClient.sendMessage({
        to: this.to,
        text: this.message
      });
      return { success: true, messageId: result.id };
    } catch (error) {
      return { success: false, error: error.message };
    }
  }
}
```

### The Factory

```typescript
// notifications/NotificationFactory.ts

type NotificationChannel = 'email' | 'sms' | 'push' | 'whatsapp';

interface NotificationData {
  channel: NotificationChannel;
  recipient: string;        // email, phone, or device token
  subject?: string;         // for email
  message: string;
}

class NotificationFactory {
  private emailClient: EmailClient;
  private smsClient: SMSClient;
  private pushClient: PushClient;
  private waClient: WhatsAppClient;

  constructor() {
    // Initialize clients once
    this.emailClient = new SendGridClient(process.env.SENDGRID_KEY!);
    this.smsClient = new TwilioClient(process.env.TWILIO_SID!, process.env.TWILIO_TOKEN!);
    this.pushClient = new FirebaseClient(process.env.FIREBASE_KEY!);
    this.waClient = new WhatsAppClient(process.env.WA_TOKEN!);
  }

  create(data: NotificationData): Notification {
    switch (data.channel) {
      case 'email':
        return new EmailNotification(
          data.recipient,
          data.subject || 'ShopEasy Notification',
          data.message,
          this.emailClient
        );

      case 'sms':
        return new SMSNotification(
          data.recipient,
          data.message,
          this.smsClient
        );

      case 'push':
        return new PushNotification(
          data.recipient,
          data.subject || 'ShopEasy',
          data.message,
          this.pushClient
        );

      case 'whatsapp':
        return new WhatsAppNotification(
          data.recipient,
          data.message,
          this.waClient
        );

      default:
        throw new Error(`Unknown notification channel: ${data.channel}`);
    }
  }
}

// Export a singleton factory
export const notificationFactory = new NotificationFactory();
```

### Using the Factory

```typescript
// orderService.ts - Now clean and simple!

import { notificationFactory } from './notifications/NotificationFactory';

class OrderService {
  async notifyOrderShipped(order: Order, user: User) {
    // Factory handles ALL the creation complexity
    const notification = notificationFactory.create({
      channel: user.preferredChannel,
      recipient: this.getRecipient(user),
      subject: 'Order Shipped!',
      message: `Your order ${order.id} has been shipped. Track it: ${order.trackingUrl}`
    });

    await notification.send();
  }

  private getRecipient(user: User): string {
    switch (user.preferredChannel) {
      case 'email': return user.email;
      case 'sms':
      case 'whatsapp': return user.phone;
      case 'push': return user.deviceToken;
    }
  }
}
```

### Adding a New Channel

**Friday:** "We need to add Telegram notifications!"

```typescript
// 1. Create the new notification type
// notifications/types/TelegramNotification.ts

class TelegramNotification implements Notification {
  constructor(
    private chatId: string,
    private message: string,
    private telegramClient: TelegramClient
  ) {}

  async send(): Promise<NotificationResult> {
    try {
      const result = await this.telegramClient.sendMessage({
        chatId: this.chatId,
        text: this.message
      });
      return { success: true, messageId: result.messageId };
    } catch (error) {
      return { success: false, error: error.message };
    }
  }
}

// 2. Add ONE case to the factory
// NotificationFactory.ts

case 'telegram':
  return new TelegramNotification(
    data.recipient,
    data.message,
    this.telegramClient
  );

// 3. That's it! All services automatically support Telegram.
```

**OrderService, PaymentService, InventoryService** - none of them need to change!

### The Visualization

```
BEFORE (Direct Creation):
═════════════════════════

┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ OrderService │    │PaymentService│    │ UserService  │
│              │    │              │    │              │
│ if email...  │    │ if email...  │    │ if email...  │
│ if sms...    │    │ if sms...    │    │ if sms...    │
│ if push...   │    │ if push...   │    │ if push...   │
│ if whatsapp..│    │ if whatsapp..│    │ if whatsapp..│
└──────────────┘    └──────────────┘    └──────────────┘
       │                   │                   │
       ▼                   ▼                   ▼
  ┌─────────┐         ┌─────────┐         ┌─────────┐
  │ Creates │         │ Creates │         │ Creates │
  │ objects │         │ objects │         │ objects │
  │ directly│         │ directly│         │ directly│
  └─────────┘         └─────────┘         └─────────┘

Problem: Same if-else logic duplicated everywhere


AFTER (Factory):
════════════════

┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ OrderService │    │PaymentService│    │ UserService  │
│              │    │              │    │              │
│ factory      │    │ factory      │    │ factory      │
│  .create()   │    │  .create()   │    │  .create()   │
└──────┬───────┘    └──────┬───────┘    └──────┬───────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │  NotificationFactory   │
              │                        │
              │  create(channel) {     │
              │    switch(channel)     │
              │    → Email             │
              │    → SMS               │
              │    → Push              │
              │    → WhatsApp          │
              │  }                     │
              └────────────────────────┘
                           │
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
      ┌─────────┐    ┌─────────┐    ┌─────────┐
      │  Email  │    │   SMS   │    │  Push   │ ...
      └─────────┘    └─────────┘    └─────────┘

Creation logic in ONE place!
```

### Real-World Analogy

> **Arjun:** "Think of a car dealership. You don't build your own car - you go to the dealership and say 'I want an SUV'. The factory (manufacturer) handles all the complexity of building it. You just specify what you want."

---

## Chapter 5: The Complex Order Creation

### Month 5, Week 3 - Another Challenge

Orders in ShopEasy have become complex:

```typescript
interface Order {
  // Required fields
  id: string;
  userId: string;
  items: OrderItem[];
  total: number;

  // Optional fields
  couponCode?: string;
  discount?: number;
  giftWrap?: boolean;
  giftMessage?: string;
  deliveryInstructions?: string;
  scheduledDeliveryDate?: Date;
  isExpress?: boolean;
  insuranceAmount?: number;

  // Calculated fields
  subtotal: number;
  tax: number;
  shippingCost: number;

  // Metadata
  createdAt: Date;
  status: OrderStatus;
  paymentMethod: PaymentMethod;
  shippingAddress: Address;
  billingAddress?: Address;
}
```

Raj tries to create orders:

```typescript
// WRONG APPROACH - Constructor with too many parameters

const order = new Order(
  'order_123',           // id
  'user_456',            // userId
  items,                 // items
  1500,                  // total
  'SAVE10',              // couponCode
  150,                   // discount
  true,                  // giftWrap
  'Happy Birthday!',     // giftMessage
  'Leave at door',       // deliveryInstructions
  new Date('2024-12-25'), // scheduledDeliveryDate
  true,                  // isExpress
  50,                    // insuranceAmount
  1350,                  // subtotal
  243,                   // tax (18%)
  0,                     // shippingCost (free)
  new Date(),            // createdAt
  'pending',             // status
  'card',                // paymentMethod
  shippingAddr,          // shippingAddress
  billingAddr            // billingAddress - wait, which parameter is this?
);
```

### The Problems

1. **20 parameters!** - Impossible to remember the order
2. **Easy to mix up** - Is `true` for giftWrap or isExpress?
3. **What if I don't want gift wrap?** - Still need to pass `false, null, null...`
4. **Creating test orders** - Need to specify everything even for simple tests

> **Arjun:** "When object creation becomes complex, use the **Builder Pattern**."

---

## Chapter 6: Builder Pattern - Step-by-Step Object Construction

### The Concept

> **Builder Pattern**: Separate the construction of a complex object from its representation, allowing the same construction process to create different representations.

In simple terms: **Build objects step by step, setting only what you need.**

### The Implementation

```typescript
// orders/Order.ts - The product we're building

class Order {
  readonly id: string;
  readonly userId: string;
  readonly items: OrderItem[];
  readonly subtotal: number;
  readonly discount: number;
  readonly tax: number;
  readonly shippingCost: number;
  readonly total: number;
  readonly status: OrderStatus;
  readonly createdAt: Date;

  // Optional properties
  readonly couponCode?: string;
  readonly giftWrap: boolean;
  readonly giftMessage?: string;
  readonly deliveryInstructions?: string;
  readonly scheduledDeliveryDate?: Date;
  readonly isExpress: boolean;
  readonly insuranceAmount: number;
  readonly paymentMethod: PaymentMethod;
  readonly shippingAddress: Address;
  readonly billingAddress?: Address;

  // Private constructor - only Builder can create orders
  constructor(builder: OrderBuilder) {
    this.id = builder.id;
    this.userId = builder.userId;
    this.items = builder.items;
    this.subtotal = builder.subtotal;
    this.discount = builder.discount;
    this.tax = builder.tax;
    this.shippingCost = builder.shippingCost;
    this.total = builder.total;
    this.status = builder.status;
    this.createdAt = builder.createdAt;
    this.couponCode = builder.couponCode;
    this.giftWrap = builder.giftWrap;
    this.giftMessage = builder.giftMessage;
    this.deliveryInstructions = builder.deliveryInstructions;
    this.scheduledDeliveryDate = builder.scheduledDeliveryDate;
    this.isExpress = builder.isExpress;
    this.insuranceAmount = builder.insuranceAmount;
    this.paymentMethod = builder.paymentMethod;
    this.shippingAddress = builder.shippingAddress;
    this.billingAddress = builder.billingAddress;
  }
}
```

```typescript
// orders/OrderBuilder.ts - The builder

class OrderBuilder {
  // Required fields
  id: string;
  userId: string;
  items: OrderItem[] = [];
  shippingAddress: Address;
  paymentMethod: PaymentMethod;

  // Calculated fields
  subtotal: number = 0;
  discount: number = 0;
  tax: number = 0;
  shippingCost: number = 0;
  total: number = 0;

  // Optional fields with defaults
  couponCode?: string;
  giftWrap: boolean = false;
  giftMessage?: string;
  deliveryInstructions?: string;
  scheduledDeliveryDate?: Date;
  isExpress: boolean = false;
  insuranceAmount: number = 0;
  billingAddress?: Address;

  // Auto-generated
  status: OrderStatus = 'pending';
  createdAt: Date = new Date();

  // Start with required fields
  constructor(userId: string, shippingAddress: Address, paymentMethod: PaymentMethod) {
    this.id = this.generateOrderId();
    this.userId = userId;
    this.shippingAddress = shippingAddress;
    this.paymentMethod = paymentMethod;
  }

  private generateOrderId(): string {
    return `ORD_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }

  // Fluent methods - each returns 'this' for chaining
  addItem(item: OrderItem): OrderBuilder {
    this.items.push(item);
    return this;
  }

  addItems(items: OrderItem[]): OrderBuilder {
    this.items.push(...items);
    return this;
  }

  withCoupon(couponCode: string, discountAmount: number): OrderBuilder {
    this.couponCode = couponCode;
    this.discount = discountAmount;
    return this;
  }

  withGiftWrap(message?: string): OrderBuilder {
    this.giftWrap = true;
    this.giftMessage = message;
    return this;
  }

  withDeliveryInstructions(instructions: string): OrderBuilder {
    this.deliveryInstructions = instructions;
    return this;
  }

  withScheduledDelivery(date: Date): OrderBuilder {
    this.scheduledDeliveryDate = date;
    return this;
  }

  asExpress(): OrderBuilder {
    this.isExpress = true;
    return this;
  }

  withInsurance(amount: number): OrderBuilder {
    this.insuranceAmount = amount;
    return this;
  }

  withBillingAddress(address: Address): OrderBuilder {
    this.billingAddress = address;
    return this;
  }

  // Build the final order
  build(): Order {
    // Validate required fields
    if (this.items.length === 0) {
      throw new Error('Order must have at least one item');
    }

    // Calculate totals
    this.calculateTotals();

    // Create and return the immutable order
    return new Order(this);
  }

  private calculateTotals(): void {
    // Subtotal
    this.subtotal = this.items.reduce(
      (sum, item) => sum + (item.price * item.quantity),
      0
    );

    // Tax (18% GST)
    this.tax = (this.subtotal - this.discount) * 0.18;

    // Shipping
    this.shippingCost = this.calculateShipping();

    // Total
    this.total = this.subtotal - this.discount + this.tax + this.shippingCost + this.insuranceAmount;
  }

  private calculateShipping(): number {
    if (this.subtotal > 500) return 0;  // Free shipping above ₹500
    if (this.isExpress) return 100;      // Express shipping
    return 50;                            // Standard shipping
  }
}
```

### Using the Builder

```typescript
// Simple order - just the basics
const simpleOrder = new OrderBuilder(userId, shippingAddress, 'card')
  .addItems(cartItems)
  .build();

// Order with coupon
const discountedOrder = new OrderBuilder(userId, shippingAddress, 'upi')
  .addItems(cartItems)
  .withCoupon('SAVE10', 150)
  .build();

// Gift order with everything
const giftOrder = new OrderBuilder(userId, shippingAddress, 'card')
  .addItems(cartItems)
  .withGiftWrap('Happy Birthday Mom!')
  .withCoupon('GIFT20', 200)
  .asExpress()
  .withScheduledDelivery(new Date('2024-12-25'))
  .withDeliveryInstructions('Please ring the bell twice')
  .withInsurance(100)
  .withBillingAddress(billingAddress)
  .build();

// Test order - minimal setup
const testOrder = new OrderBuilder('test_user', mockAddress, 'card')
  .addItem({ productId: 'prod_1', name: 'Test Item', price: 100, quantity: 1 })
  .build();
```

### The Beauty of the Builder

Look at this code:

```typescript
const order = new OrderBuilder(userId, shippingAddress, 'card')
  .addItems(cartItems)
  .withGiftWrap('Happy Birthday!')
  .asExpress()
  .build();
```

It reads like English! You can tell exactly what this order is:
- For a user
- With items from cart
- Gift wrapped with a message
- Express delivery

Compare to the original:
```typescript
new Order('id', userId, items, total, null, 0, true, 'Happy Birthday!', null, null, true, 0, ...);
// What does 'true' mean? What's the null? 😵
```

### The Visualization

```
CONSTRUCTOR APPROACH (Confusing):
═════════════════════════════════

new Order(
  'id',           ─┐
  'userId',        │
  items,           │
  1500,            │
  'SAVE10',        │
  150,             ├──► Which is which?
  true,            │    What does true mean?
  'Happy...',      │    What if I don't want gift wrap?
  'Leave at..',    │
  null,            │
  true,            │
  50,             ─┘
  ...20 more
)


BUILDER APPROACH (Clear):
═════════════════════════

new OrderBuilder(userId, address, payment)
    │
    ▼
  .addItems(cartItems)
    │
    ▼
  .withGiftWrap('Happy Birthday!')  ◄── Clear intent
    │
    ▼
  .asExpress()                       ◄── Obvious what it does
    │
    ▼
  .withCoupon('SAVE10', 150)         ◄── Name and value visible
    │
    ▼
  .build()  ──────────────────────────► Final Order object
```

### Real-World Analogy

> **Arjun:** "Think of ordering a custom burger at a restaurant:
>
> Constructor approach: 'I want a burger with bun, patty, no lettuce, yes tomato, no onion, yes cheese, american cheese specifically, no pickles, yes sauce, mayo not ketchup, toasted bun, medium rare...'
>
> Builder approach:
> - Start with: Burger
> - Add: Extra patty
> - Add: American cheese
> - Add: Mayo
> - Make it: Toasted bun
> - Done!
>
> The builder approach is how we naturally think about customization."

### When to Use Builder

| Situation | Use Builder? |
|-----------|-------------|
| Object has many optional parameters | Yes |
| Object creation has steps/order | Yes |
| You want immutable objects | Yes |
| Object has only 2-3 required params | No, simple constructor is fine |
| Object has no optional params | No |

---

## Chapter 7: Creational Patterns Summary

Raj now understands three ways to create objects:

```
┌─────────────────────────────────────────────────────────────────────┐
│                     CREATIONAL PATTERNS                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  SINGLETON                                                          │
│  ─────────                                                          │
│  "Only ONE instance should exist"                                   │
│                                                                      │
│  Use for: Database connections, Config, Logging, Cache              │
│                                                                      │
│  Pattern:  Class.getInstance() → always same instance               │
│                                                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  FACTORY                                                            │
│  ───────                                                            │
│  "Centralize object creation logic"                                 │
│                                                                      │
│  Use for: Multiple types sharing interface, complex creation logic  │
│                                                                      │
│  Pattern:  Factory.create(type) → creates correct implementation    │
│                                                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  BUILDER                                                            │
│  ───────                                                            │
│  "Build complex objects step by step"                               │
│                                                                      │
│  Use for: Many optional params, immutable objects, readable code    │
│                                                                      │
│  Pattern:  Builder.setA().setB().setC().build() → final object      │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

# Part 2: Structural Patterns

*"How should I compose objects?"*

These patterns deal with how classes and objects are composed to form larger structures.

---

## Chapter 8: The Third-Party Integration Headache

### Month 6 at ShopEasy - New Payment Gateway

ShopEasy has been using Razorpay. Now finance wants to add PayTM as a backup.

**The problem:** Each payment gateway has a DIFFERENT interface.

```typescript
// Razorpay's interface (what we've been using)
interface RazorpayClient {
  payments: {
    create(options: {
      amount: number;      // Amount in PAISE (100 = ₹1)
      currency: string;
      receipt: string;
      customer_id: string;
    }): Promise<RazorpayPayment>;
  };
  refunds: {
    create(paymentId: string, options: { amount: number }): Promise<RazorpayRefund>;
  };
}

// PayTM's interface (completely different!)
interface PayTMClient {
  initiateTransaction(params: {
    orderId: string;
    value: string;         // Amount as STRING in RUPEES
    currency: string;
    custId: string;
    channel: string;
  }): Promise<PayTMTransaction>;

  refundTransaction(refundRequest: {
    txnId: string;
    refundAmount: string;  // Again, string!
    orderId: string;
  }): Promise<PayTMRefund>;
}
```

Raj's first instinct:

```typescript
// WRONG APPROACH - if-else everywhere

class PaymentService {
  async charge(amount: number, customerId: string, gateway: string) {
    if (gateway === 'razorpay') {
      return await this.razorpay.payments.create({
        amount: amount * 100,  // Convert to paise
        currency: 'INR',
        receipt: `rcpt_${Date.now()}`,
        customer_id: customerId
      });
    } else if (gateway === 'paytm') {
      return await this.paytm.initiateTransaction({
        orderId: `order_${Date.now()}`,
        value: amount.toString(),  // Convert to string
        currency: 'INR',
        custId: customerId,
        channel: 'WEB'
      });
    }
    // More gateways = more if-else
  }
}
```

> **Arjun:** "You need to make incompatible interfaces work together. This is the **Adapter Pattern**."

---

## Chapter 9: Adapter Pattern - Making Incompatible Things Work Together

### The Concept

> **Adapter Pattern**: Convert the interface of a class into another interface that clients expect. Lets classes work together that couldn't otherwise because of incompatible interfaces.

Think of it like a power adapter: Indian plug → Adapter → European socket

### The Implementation

First, define YOUR interface (what you want to work with):

```typescript
// payments/PaymentGateway.ts - OUR interface

interface PaymentGateway {
  charge(request: ChargeRequest): Promise<ChargeResult>;
  refund(request: RefundRequest): Promise<RefundResult>;
}

interface ChargeRequest {
  amount: number;        // Always in RUPEES
  customerId: string;
  orderId: string;
}

interface ChargeResult {
  success: boolean;
  transactionId: string;
  gatewayResponse?: any;
}

interface RefundRequest {
  transactionId: string;
  amount: number;        // Always in RUPEES
  orderId: string;
}

interface RefundResult {
  success: boolean;
  refundId: string;
}
```

Now, create adapters that convert third-party interfaces to OUR interface:

```typescript
// payments/adapters/RazorpayAdapter.ts

class RazorpayAdapter implements PaymentGateway {
  constructor(private razorpay: RazorpayClient) {}

  async charge(request: ChargeRequest): Promise<ChargeResult> {
    try {
      // Convert OUR format to RAZORPAY's format
      const payment = await this.razorpay.payments.create({
        amount: request.amount * 100,              // Rupees → Paise
        currency: 'INR',
        receipt: `rcpt_${request.orderId}`,
        customer_id: request.customerId
      });

      // Convert RAZORPAY's response to OUR format
      return {
        success: payment.status === 'captured',
        transactionId: payment.id,
        gatewayResponse: payment
      };
    } catch (error) {
      return {
        success: false,
        transactionId: '',
        gatewayResponse: error
      };
    }
  }

  async refund(request: RefundRequest): Promise<RefundResult> {
    try {
      const refund = await this.razorpay.refunds.create(
        request.transactionId,
        { amount: request.amount * 100 }           // Rupees → Paise
      );

      return {
        success: refund.status === 'processed',
        refundId: refund.id
      };
    } catch (error) {
      return { success: false, refundId: '' };
    }
  }
}
```

```typescript
// payments/adapters/PayTMAdapter.ts

class PayTMAdapter implements PaymentGateway {
  constructor(private paytm: PayTMClient) {}

  async charge(request: ChargeRequest): Promise<ChargeResult> {
    try {
      // Convert OUR format to PAYTM's format
      const transaction = await this.paytm.initiateTransaction({
        orderId: request.orderId,
        value: request.amount.toString(),          // Number → String
        currency: 'INR',
        custId: request.customerId,
        channel: 'WEB'
      });

      // Convert PAYTM's response to OUR format
      return {
        success: transaction.resultInfo.resultStatus === 'TXN_SUCCESS',
        transactionId: transaction.txnId,
        gatewayResponse: transaction
      };
    } catch (error) {
      return {
        success: false,
        transactionId: '',
        gatewayResponse: error
      };
    }
  }

  async refund(request: RefundRequest): Promise<RefundResult> {
    try {
      const refund = await this.paytm.refundTransaction({
        txnId: request.transactionId,
        refundAmount: request.amount.toString(),   // Number → String
        orderId: request.orderId
      });

      return {
        success: refund.resultInfo.resultStatus === 'TXN_SUCCESS',
        refundId: refund.refundId
      };
    } catch (error) {
      return { success: false, refundId: '' };
    }
  }
}
```

### Using the Adapters

```typescript
// payments/PaymentService.ts - Clean and simple!

class PaymentService {
  private gateway: PaymentGateway;  // Works with ANY adapter

  constructor(gateway: PaymentGateway) {
    this.gateway = gateway;
  }

  async processPayment(amount: number, customerId: string, orderId: string): Promise<ChargeResult> {
    // Same code works for Razorpay, PayTM, or any future gateway!
    return this.gateway.charge({
      amount,      // Always rupees
      customerId,
      orderId
    });
  }

  async processRefund(transactionId: string, amount: number, orderId: string): Promise<RefundResult> {
    return this.gateway.refund({
      transactionId,
      amount,
      orderId
    });
  }
}

// Usage
const razorpayGateway = new RazorpayAdapter(razorpayClient);
const paytmGateway = new PayTMAdapter(paytmClient);

// Switch gateways with ONE line change!
const paymentService = new PaymentService(razorpayGateway);
// or
const paymentService = new PaymentService(paytmGateway);
```

### The Visualization

```
WITHOUT ADAPTER:
════════════════

┌─────────────────┐
│ PaymentService  │
│                 │
│ if razorpay:    │───────► Razorpay (amount in paise, specific API)
│   amount * 100  │
│   specific call │
│                 │
│ if paytm:       │───────► PayTM (amount as string, different API)
│   amount.str()  │
│   different call│
│                 │
│ if stripe:      │───────► Stripe (another format, another API)
│   ...           │
└─────────────────┘

PaymentService knows about ALL gateways. Messy!


WITH ADAPTER:
═════════════

┌─────────────────┐
│ PaymentService  │
│                 │
│ gateway.charge({│
│   amount,       │─── Uses OUR interface only
│   customerId    │
│ })              │
└────────┬────────┘
         │
         │ PaymentGateway interface
         │
         ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ RazorpayAdapter │     │   PayTMAdapter  │     │  StripeAdapter  │
│                 │     │                 │     │                 │
│ Converts:       │     │ Converts:       │     │ Converts:       │
│ rupees → paise  │     │ number → string │     │ rupees → cents  │
│ our format →    │     │ our format →    │     │ our format →    │
│ razorpay format │     │ paytm format    │     │ stripe format   │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         ▼                       ▼                       ▼
    ┌─────────┐            ┌─────────┐            ┌─────────┐
    │Razorpay │            │  PayTM  │            │ Stripe  │
    │   API   │            │   API   │            │   API   │
    └─────────┘            └─────────┘            └─────────┘

PaymentService is CLEAN. Adapters handle all the messy conversions.
```

### Real-World Analogy

> **Arjun:** "You're traveling from India to Europe. Your phone charger has Indian pins. European sockets have different holes. Do you:
>
> A) Buy a new charger for every country?
> B) Carry one adapter that converts Indian pins to European sockets?
>
> The adapter doesn't change your charger or the socket. It just makes them compatible. That's exactly what the Adapter Pattern does for incompatible interfaces."

---

## Chapter 10: The Feature Enhancement Nightmare

### Month 6, Week 2 - Adding Features to Notifications

ShopEasy wants to enhance their notification system:

1. **Log all notifications** - For audit trail
2. **Retry failed notifications** - Auto-retry 3 times
3. **Rate limit** - Max 100 notifications per minute per user
4. **Add analytics** - Track open rates

Raj thinks about modifying the `EmailNotification` class:

```typescript
// WRONG APPROACH - Modifying the original class

class EmailNotification implements Notification {
  private logger: Logger;
  private rateLimiter: RateLimiter;
  private analytics: Analytics;
  private maxRetries = 3;

  async send(): Promise<NotificationResult> {
    // Rate limiting
    if (!await this.rateLimiter.canSend(this.userId)) {
      return { success: false, error: 'Rate limited' };
    }

    // Retry logic
    let attempts = 0;
    let lastError: Error;

    while (attempts < this.maxRetries) {
      try {
        // Logging
        this.logger.info(`Sending email to ${this.to}`);

        // Actual send
        const result = await this.emailClient.send({...});

        // Analytics
        await this.analytics.track('email_sent', { ... });

        // Logging
        this.logger.info(`Email sent successfully`);

        return { success: true, messageId: result.id };
      } catch (error) {
        lastError = error;
        attempts++;
        // Logging
        this.logger.warn(`Attempt ${attempts} failed: ${error.message}`);
        await this.sleep(1000 * attempts); // Exponential backoff
      }
    }

    // Logging
    this.logger.error(`All ${this.maxRetries} attempts failed`);

    return { success: false, error: lastError.message };
  }
}
```

### The Problems

1. **Original class bloated** - Simple email sender now has logging, retry, rate limiting, analytics
2. **Can't mix and match** - What if SMS needs retry but not rate limiting?
3. **Testing is hard** - Can't test just the email sending
4. **Violates Single Responsibility** - One class doing 5 things

> **Arjun:** "You want to ADD behavior without MODIFYING the original. Use the **Decorator Pattern**."

---

## Chapter 11: Decorator Pattern - Adding Features Like Layers

### The Concept

> **Decorator Pattern**: Attach additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.

Think of it like wrapping gifts: Gift → Wrapping paper → Ribbon → Bow. Each layer adds something without changing what's inside.

### The Implementation

First, keep the original class SIMPLE:

```typescript
// notifications/types/EmailNotification.ts - ONLY sends email, nothing else

class EmailNotification implements Notification {
  constructor(
    private to: string,
    private subject: string,
    private body: string,
    private emailClient: EmailClient
  ) {}

  async send(): Promise<NotificationResult> {
    const result = await this.emailClient.send({
      to: this.to,
      subject: this.subject,
      html: this.body
    });
    return { success: true, messageId: result.id };
  }
}
```

Now, create decorators that WRAP the notification:

```typescript
// notifications/decorators/LoggingDecorator.ts

class LoggingDecorator implements Notification {
  constructor(
    private wrapped: Notification,  // The notification we're decorating
    private logger: Logger
  ) {}

  async send(): Promise<NotificationResult> {
    this.logger.info(`Sending notification...`);

    const result = await this.wrapped.send();  // Call the wrapped notification

    if (result.success) {
      this.logger.info(`Notification sent successfully: ${result.messageId}`);
    } else {
      this.logger.error(`Notification failed: ${result.error}`);
    }

    return result;
  }
}
```

```typescript
// notifications/decorators/RetryDecorator.ts

class RetryDecorator implements Notification {
  constructor(
    private wrapped: Notification,
    private maxRetries: number = 3,
    private delayMs: number = 1000
  ) {}

  async send(): Promise<NotificationResult> {
    let lastError: string = '';

    for (let attempt = 1; attempt <= this.maxRetries; attempt++) {
      const result = await this.wrapped.send();

      if (result.success) {
        return result;
      }

      lastError = result.error || 'Unknown error';

      if (attempt < this.maxRetries) {
        await this.sleep(this.delayMs * attempt);  // Exponential backoff
      }
    }

    return { success: false, error: `Failed after ${this.maxRetries} attempts: ${lastError}` };
  }

  private sleep(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}
```

```typescript
// notifications/decorators/RateLimitDecorator.ts

class RateLimitDecorator implements Notification {
  constructor(
    private wrapped: Notification,
    private rateLimiter: RateLimiter,
    private userId: string
  ) {}

  async send(): Promise<NotificationResult> {
    const canSend = await this.rateLimiter.checkLimit(this.userId, 'notification', 100, 60);

    if (!canSend) {
      return {
        success: false,
        error: 'Rate limit exceeded. Please try again later.'
      };
    }

    return this.wrapped.send();
  }
}
```

```typescript
// notifications/decorators/AnalyticsDecorator.ts

class AnalyticsDecorator implements Notification {
  constructor(
    private wrapped: Notification,
    private analytics: Analytics,
    private eventData: Record<string, any>
  ) {}

  async send(): Promise<NotificationResult> {
    const startTime = Date.now();
    const result = await this.wrapped.send();
    const duration = Date.now() - startTime;

    await this.analytics.track('notification_sent', {
      ...this.eventData,
      success: result.success,
      duration,
      messageId: result.messageId
    });

    return result;
  }
}
```

### Composing Decorators

```typescript
// The magic: Stack decorators like layers!

// Basic email notification
let notification: Notification = new EmailNotification(
  'user@example.com',
  'Order Shipped!',
  '<h1>Your order is on the way!</h1>',
  emailClient
);

// Add logging
notification = new LoggingDecorator(notification, logger);

// Add retry (wraps the logged notification)
notification = new RetryDecorator(notification, 3, 1000);

// Add rate limiting
notification = new RateLimitDecorator(notification, rateLimiter, userId);

// Add analytics (outermost layer)
notification = new AnalyticsDecorator(notification, analytics, { type: 'order_shipped' });

// Send! (goes through all layers)
await notification.send();
```

### What Happens When You Call send()

```
notification.send() called
         │
         ▼
┌─────────────────────────┐
│   AnalyticsDecorator    │  ← Starts timer
│                         │
│   wrapped.send()  ──────┼───┐
└─────────────────────────┘   │
                              ▼
              ┌─────────────────────────┐
              │   RateLimitDecorator    │  ← Checks rate limit
              │                         │
              │   wrapped.send()  ──────┼───┐
              └─────────────────────────┘   │
                                            ▼
                            ┌─────────────────────────┐
                            │     RetryDecorator      │  ← Handles retries
                            │                         │
                            │   wrapped.send()  ──────┼───┐
                            └─────────────────────────┘   │
                                                          ▼
                                          ┌─────────────────────────┐
                                          │    LoggingDecorator     │  ← Logs start
                                          │                         │
                                          │   wrapped.send()  ──────┼───┐
                                          └─────────────────────────┘   │
                                                                        ▼
                                                        ┌─────────────────────────┐
                                                        │    EmailNotification    │
                                                        │                         │
                                                        │   Actually sends email  │
                                                        │                         │
                                                        │   returns result ───────┼───┐
                                                        └─────────────────────────┘   │
                                                                        ▲             │
                                          ┌─────────────────────────────┘             │
                                          │  LoggingDecorator logs result             │
                                          │  returns result ──────────────────────────┤
                                          │                                           │
                            ┌─────────────┘                                           │
                            │  RetryDecorator (success, no retry needed)              │
                            │  returns result ────────────────────────────────────────┤
                            │                                                         │
              ┌─────────────┘                                                         │
              │  RateLimitDecorator (already checked)                                 │
              │  returns result ──────────────────────────────────────────────────────┤
              │                                                                       │
┌─────────────┘                                                                       │
│  AnalyticsDecorator tracks event                                                    │
│  returns final result ◄─────────────────────────────────────────────────────────────┘
│
▼
Final result returned to caller
```

### Mixing and Matching

```typescript
// Email: logging + retry + analytics (no rate limit for important emails)
let emailNotification = new EmailNotification(...);
emailNotification = new LoggingDecorator(emailNotification, logger);
emailNotification = new RetryDecorator(emailNotification, 3);
emailNotification = new AnalyticsDecorator(emailNotification, analytics, {...});

// SMS: logging + rate limit (no retry - SMS is expensive)
let smsNotification = new SMSNotification(...);
smsNotification = new LoggingDecorator(smsNotification, logger);
smsNotification = new RateLimitDecorator(smsNotification, rateLimiter, userId);

// Push: just analytics (push is cheap and reliable)
let pushNotification = new PushNotification(...);
pushNotification = new AnalyticsDecorator(pushNotification, analytics, {...});
```

### Real-World Analogy

> **Arjun:** "Think of ordering coffee at a cafe:
>
> - Base: Espresso (₹80)
> - Add milk: Latte (₹100)
> - Add vanilla: Vanilla Latte (₹120)
> - Add whipped cream: Vanilla Latte with cream (₹140)
>
> Each addition is a 'decorator' that wraps the previous drink and adds something. The espresso machine doesn't know about vanilla or cream - those are added as layers on top."

---

## Chapter 12: The Complex Subsystem Problem

### Month 6, Week 3 - The Order Processing Jungle

ShopEasy's order processing involves many subsystems:

```typescript
// The complex reality of processing an order:

async function processOrder(orderData: OrderData) {
  // 1. Inventory system
  const inventoryService = new InventoryService();
  await inventoryService.reserveItems(orderData.items);

  // 2. Pricing system
  const pricingService = new PricingService();
  const prices = await pricingService.calculatePrices(orderData.items);
  const discounts = await pricingService.applyDiscounts(orderData.couponCode);
  const tax = await pricingService.calculateTax(prices, orderData.shippingAddress);
  const shipping = await pricingService.calculateShipping(orderData.items, orderData.shippingAddress);

  // 3. Payment system
  const paymentService = new PaymentService();
  const paymentMethod = await paymentService.getPaymentMethod(orderData.paymentMethodId);
  const authorization = await paymentService.authorize(paymentMethod, prices.total);

  // 4. Order management system
  const orderManagement = new OrderManagementService();
  const order = await orderManagement.createOrder(orderData, prices);
  await orderManagement.attachPayment(order.id, authorization);

  // 5. Fulfillment system
  const fulfillmentService = new FulfillmentService();
  await fulfillmentService.createShipment(order);
  await fulfillmentService.assignWarehouse(order);
  await fulfillmentService.schedulePickup(order);

  // 6. Notification system
  const notificationService = new NotificationService();
  await notificationService.sendOrderConfirmation(order);
  await notificationService.notifyWarehouse(order);

  // 7. Analytics
  const analyticsService = new AnalyticsService();
  await analyticsService.trackPurchase(order);

  return order;
}
```

### The Problems

1. **Checkout page needs to know about 7+ systems** - Too much coupling
2. **Change in any system** - Checkout needs to change
3. **Testing checkout** - Need to mock 7 systems
4. **Mobile app team** - Needs to understand all this to integrate

> **Arjun:** "The checkout shouldn't know about all these subsystems. Hide the complexity behind a **Facade**."

---

## Chapter 13: Facade Pattern - A Simple Front for Complex Systems

### The Concept

> **Facade Pattern**: Provide a unified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use.

Think of it like a hotel concierge: You say "I need dinner reservations, a taxi, and theater tickets." The concierge handles all the complex coordination - you just make one simple request.

### The Implementation

```typescript
// facades/OrderFacade.ts

class OrderFacade {
  constructor(
    private inventoryService: InventoryService,
    private pricingService: PricingService,
    private paymentService: PaymentService,
    private orderManagement: OrderManagementService,
    private fulfillmentService: FulfillmentService,
    private notificationService: NotificationService,
    private analyticsService: AnalyticsService
  ) {}

  /**
   * Process an order from start to finish.
   * Handles all the complex coordination internally.
   */
  async processOrder(orderData: OrderData): Promise<OrderResult> {
    try {
      // Step 1: Reserve inventory
      await this.reserveInventory(orderData.items);

      // Step 2: Calculate all prices
      const pricing = await this.calculatePricing(orderData);

      // Step 3: Process payment
      const payment = await this.processPayment(orderData, pricing.total);

      // Step 4: Create the order
      const order = await this.createOrder(orderData, pricing, payment);

      // Step 5: Setup fulfillment
      await this.setupFulfillment(order);

      // Step 6: Send notifications (async, don't wait)
      this.sendNotifications(order);

      // Step 7: Track analytics (async, don't wait)
      this.trackAnalytics(order);

      return {
        success: true,
        orderId: order.id,
        total: pricing.total,
        estimatedDelivery: order.estimatedDelivery
      };

    } catch (error) {
      await this.handleOrderFailure(orderData, error);
      throw error;
    }
  }

  private async reserveInventory(items: OrderItem[]): Promise<void> {
    const reservation = await this.inventoryService.reserveItems(items);
    if (!reservation.success) {
      throw new InsufficientInventoryError(reservation.unavailableItems);
    }
  }

  private async calculatePricing(orderData: OrderData): Promise<PricingResult> {
    const itemPrices = await this.pricingService.calculatePrices(orderData.items);
    const discount = await this.pricingService.applyDiscounts(orderData.couponCode);
    const tax = await this.pricingService.calculateTax(itemPrices, orderData.shippingAddress);
    const shipping = await this.pricingService.calculateShipping(orderData.items, orderData.shippingAddress);

    return {
      subtotal: itemPrices.total,
      discount: discount.amount,
      tax: tax.amount,
      shipping: shipping.cost,
      total: itemPrices.total - discount.amount + tax.amount + shipping.cost
    };
  }

  private async processPayment(orderData: OrderData, amount: number): Promise<PaymentResult> {
    const method = await this.paymentService.getPaymentMethod(orderData.paymentMethodId);
    const authorization = await this.paymentService.authorize(method, amount);

    if (!authorization.success) {
      throw new PaymentFailedError(authorization.error);
    }

    return authorization;
  }

  private async createOrder(orderData: OrderData, pricing: PricingResult, payment: PaymentResult): Promise<Order> {
    const order = await this.orderManagement.createOrder({
      ...orderData,
      ...pricing,
      paymentId: payment.transactionId
    });
    return order;
  }

  private async setupFulfillment(order: Order): Promise<void> {
    await this.fulfillmentService.createShipment(order);
    await this.fulfillmentService.assignWarehouse(order);
    await this.fulfillmentService.schedulePickup(order);
  }

  private sendNotifications(order: Order): void {
    // Fire and forget - don't block the order
    Promise.all([
      this.notificationService.sendOrderConfirmation(order),
      this.notificationService.notifyWarehouse(order)
    ]).catch(error => {
      console.error('Notification failed:', error);
      // Notifications failing shouldn't fail the order
    });
  }

  private trackAnalytics(order: Order): void {
    this.analyticsService.trackPurchase(order).catch(error => {
      console.error('Analytics failed:', error);
    });
  }

  private async handleOrderFailure(orderData: OrderData, error: Error): Promise<void> {
    // Release reserved inventory
    await this.inventoryService.releaseReservation(orderData.items).catch(() => {});
    // Log the failure
    console.error('Order processing failed:', error);
  }
}
```

### Using the Facade

```typescript
// Checkout page - Simple!

class CheckoutController {
  constructor(private orderFacade: OrderFacade) {}

  async checkout(req: Request, res: Response) {
    const orderData = this.extractOrderData(req);

    // One simple call!
    const result = await this.orderFacade.processOrder(orderData);

    res.json({
      success: true,
      orderId: result.orderId,
      total: result.total,
      estimatedDelivery: result.estimatedDelivery
    });
  }
}

// Mobile app - Same simple interface!

class MobileOrderService {
  constructor(private orderFacade: OrderFacade) {}

  async placeOrder(orderData: OrderData): Promise<OrderResult> {
    return this.orderFacade.processOrder(orderData);
  }
}

// Admin panel - Can also use it!

class AdminOrderService {
  constructor(private orderFacade: OrderFacade) {}

  async createOrderForCustomer(customerId: string, orderData: OrderData): Promise<OrderResult> {
    return this.orderFacade.processOrder({
      ...orderData,
      userId: customerId,
      isAdminCreated: true
    });
  }
}
```

### The Visualization

```
WITHOUT FACADE:
═══════════════

┌─────────────────┐
│  Checkout Page  │
│                 │
│  Must know:     │
│  - Inventory    │─────► InventoryService
│  - Pricing      │─────► PricingService (3 methods)
│  - Payment      │─────► PaymentService (2 methods)
│  - Order Mgmt   │─────► OrderManagementService
│  - Fulfillment  │─────► FulfillmentService (3 methods)
│  - Notification │─────► NotificationService (2 methods)
│  - Analytics    │─────► AnalyticsService
│                 │
│  15+ method     │
│  calls!         │
└─────────────────┘

Every client needs to know ALL systems!


WITH FACADE:
════════════

┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Checkout Page  │    │   Mobile App    │    │   Admin Panel   │
│                 │    │                 │    │                 │
│  orderFacade    │    │  orderFacade    │    │  orderFacade    │
│  .processOrder()│    │  .processOrder()│    │  .processOrder()│
└────────┬────────┘    └────────┬────────┘    └────────┬────────┘
         │                      │                      │
         └──────────────────────┼──────────────────────┘
                                │
                                ▼
                  ┌─────────────────────────┐
                  │       OrderFacade       │
                  │                         │
                  │  processOrder()         │
                  │  - Single entry point   │
                  │  - Coordinates all      │
                  │    subsystems           │
                  └───────────┬─────────────┘
                              │
       ┌──────────────────────┼──────────────────────┐
       │          │           │           │          │
       ▼          ▼           ▼           ▼          ▼
┌──────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
│Inventory │ │ Pricing │ │ Payment │ │ Order   │ │Notifica-│
│ Service  │ │ Service │ │ Service │ │ Mgmt    │ │  tion   │
└──────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘

Clients only know the Facade. Complexity is hidden!
```

### Real-World Analogy

> **Arjun:** "Think of booking a vacation package:
>
> Without facade: You book flight separately, hotel separately, car rental separately, activities separately. You coordinate everything yourself.
>
> With facade (travel agent): You say 'I want a beach vacation for 5 days.' The agent handles flights, hotels, cars, activities - you just get one package.
>
> The facade doesn't replace the subsystems - it just provides a simpler interface to them."

### Facade vs. Other Patterns

| Pattern | Purpose |
|---------|---------|
| **Adapter** | Makes incompatible interfaces compatible |
| **Decorator** | Adds behavior to existing objects |
| **Facade** | Simplifies access to complex subsystems |

---

## Chapter 14: Structural Patterns Summary

```
┌─────────────────────────────────────────────────────────────────────┐
│                     STRUCTURAL PATTERNS                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ADAPTER                                                            │
│  ───────                                                            │
│  "Make incompatible interfaces work together"                       │
│                                                                      │
│  Use for: Third-party libraries, legacy code, different APIs        │
│                                                                      │
│  Pattern:  Adapter wraps foreign interface, exposes expected one    │
│                                                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  DECORATOR                                                          │
│  ─────────                                                          │
│  "Add behavior without modifying original"                          │
│                                                                      │
│  Use for: Logging, caching, retries, rate limiting, analytics       │
│                                                                      │
│  Pattern:  Wrap objects in layers, each layer adds behavior         │
│                                                                      │
├─────────────────────────────────────────────���───────────────────────┤
│                                                                      │
│  FACADE                                                             │
│  ──────                                                             │
│  "Simple interface to complex subsystems"                           │
│                                                                      │
│  Use for: Complex workflows, multiple subsystem coordination        │
│                                                                      │
│  Pattern:  One class provides simplified methods, hides complexity  │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

# Part 3: Behavioral Patterns

*"How should objects communicate?"*

These patterns deal with communication between objects.

---

## Chapter 15: The Event Notification Problem

### Month 7 at ShopEasy - The Tight Coupling

When an order is placed, many things need to happen:
- Inventory needs to update
- Email needs to be sent
- Analytics needs to track
- Rewards points need to be added
- Warehouse needs to be notified

Raj's current approach:

```typescript
// WRONG APPROACH - OrderService knows about everyone

class OrderService {
  constructor(
    private inventoryService: InventoryService,
    private emailService: EmailService,
    private analyticsService: AnalyticsService,
    private rewardsService: RewardsService,
    private warehouseService: WarehouseService
    // More services as requirements grow...
  ) {}

  async createOrder(orderData: OrderData): Promise<Order> {
    const order = await this.saveOrder(orderData);

    // Notify everyone directly
    await this.inventoryService.decrementStock(order.items);
    await this.emailService.sendOrderConfirmation(order);
    await this.analyticsService.trackPurchase(order);
    await this.rewardsService.addPoints(order.userId, order.total);
    await this.warehouseService.createPickList(order);

    return order;
  }
}
```

### The Problems

1. **OrderService has too many dependencies** - Knows about 5+ services
2. **Adding new listeners is painful** - Add fraud detection? Modify OrderService
3. **Tight coupling** - If email service changes, OrderService might break
4. **Hard to test** - Need to mock all services
5. **Order of operations** - What if one fails? What about others?

> **Arjun:** "These services don't need to know about each other. They just need to react to events. Use the **Observer Pattern**."

---

## Chapter 16: Observer Pattern - Publish and Subscribe

### The Concept

> **Observer Pattern**: Define a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.

Think of it like YouTube subscriptions: You subscribe to a channel. When a new video is uploaded (event), all subscribers get notified. The YouTuber doesn't need to know who the subscribers are.

### The Implementation

```typescript
// events/EventEmitter.ts - Simple event system

type EventHandler<T> = (data: T) => void | Promise<void>;

class EventEmitter {
  private handlers: Map<string, EventHandler<any>[]> = new Map();

  // Subscribe to an event
  on<T>(event: string, handler: EventHandler<T>): void {
    if (!this.handlers.has(event)) {
      this.handlers.set(event, []);
    }
    this.handlers.get(event)!.push(handler);
  }

  // Unsubscribe from an event
  off<T>(event: string, handler: EventHandler<T>): void {
    const eventHandlers = this.handlers.get(event);
    if (eventHandlers) {
      const index = eventHandlers.indexOf(handler);
      if (index > -1) {
        eventHandlers.splice(index, 1);
      }
    }
  }

  // Emit an event to all subscribers
  async emit<T>(event: string, data: T): Promise<void> {
    const eventHandlers = this.handlers.get(event);
    if (eventHandlers) {
      await Promise.all(
        eventHandlers.map(handler => handler(data))
      );
    }
  }
}

// Global event bus
export const eventBus = new EventEmitter();
```

```typescript
// events/OrderEvents.ts - Define event types

interface OrderCreatedEvent {
  order: Order;
  timestamp: Date;
}

interface OrderShippedEvent {
  order: Order;
  trackingNumber: string;
  carrier: string;
}

interface OrderDeliveredEvent {
  order: Order;
  deliveredAt: Date;
  signedBy?: string;
}

// Event names as constants
export const ORDER_EVENTS = {
  CREATED: 'order.created',
  SHIPPED: 'order.shipped',
  DELIVERED: 'order.delivered',
  CANCELLED: 'order.cancelled'
} as const;
```

### The New OrderService

```typescript
// services/OrderService.ts - Now clean and focused

class OrderService {
  constructor(private eventBus: EventEmitter) {}

  async createOrder(orderData: OrderData): Promise<Order> {
    // 1. Just create the order
    const order = await this.saveOrder(orderData);

    // 2. Emit event - let others react
    await this.eventBus.emit<OrderCreatedEvent>(ORDER_EVENTS.CREATED, {
      order,
      timestamp: new Date()
    });

    return order;
  }

  async shipOrder(orderId: string, trackingNumber: string, carrier: string): Promise<void> {
    const order = await this.updateOrderStatus(orderId, 'shipped');

    await this.eventBus.emit<OrderShippedEvent>(ORDER_EVENTS.SHIPPED, {
      order,
      trackingNumber,
      carrier
    });
  }
}
```

### Creating Observers (Listeners)

```typescript
// observers/InventoryObserver.ts

class InventoryObserver {
  constructor(
    private inventoryService: InventoryService,
    private eventBus: EventEmitter
  ) {
    this.subscribe();
  }

  private subscribe(): void {
    this.eventBus.on<OrderCreatedEvent>(
      ORDER_EVENTS.CREATED,
      this.handleOrderCreated.bind(this)
    );

    this.eventBus.on<OrderCancelledEvent>(
      ORDER_EVENTS.CANCELLED,
      this.handleOrderCancelled.bind(this)
    );
  }

  private async handleOrderCreated(event: OrderCreatedEvent): Promise<void> {
    await this.inventoryService.decrementStock(event.order.items);
    console.log(`Inventory updated for order ${event.order.id}`);
  }

  private async handleOrderCancelled(event: OrderCancelledEvent): Promise<void> {
    await this.inventoryService.restoreStock(event.order.items);
    console.log(`Inventory restored for cancelled order ${event.order.id}`);
  }
}
```

```typescript
// observers/EmailObserver.ts

class EmailObserver {
  constructor(
    private emailService: EmailService,
    private eventBus: EventEmitter
  ) {
    this.subscribe();
  }

  private subscribe(): void {
    this.eventBus.on<OrderCreatedEvent>(ORDER_EVENTS.CREATED, this.sendConfirmation.bind(this));
    this.eventBus.on<OrderShippedEvent>(ORDER_EVENTS.SHIPPED, this.sendShippingNotification.bind(this));
    this.eventBus.on<OrderDeliveredEvent>(ORDER_EVENTS.DELIVERED, this.sendDeliveryNotification.bind(this));
  }

  private async sendConfirmation(event: OrderCreatedEvent): Promise<void> {
    await this.emailService.sendOrderConfirmation(event.order);
  }

  private async sendShippingNotification(event: OrderShippedEvent): Promise<void> {
    await this.emailService.sendShippingUpdate(event.order, event.trackingNumber);
  }

  private async sendDeliveryNotification(event: OrderDeliveredEvent): Promise<void> {
    await this.emailService.sendDeliveryConfirmation(event.order);
  }
}
```

```typescript
// observers/RewardsObserver.ts

class RewardsObserver {
  constructor(
    private rewardsService: RewardsService,
    private eventBus: EventEmitter
  ) {
    this.subscribe();
  }

  private subscribe(): void {
    this.eventBus.on<OrderDeliveredEvent>(
      ORDER_EVENTS.DELIVERED,  // Only add points when delivered!
      this.addRewardsPoints.bind(this)
    );
  }

  private async addRewardsPoints(event: OrderDeliveredEvent): Promise<void> {
    const points = Math.floor(event.order.total / 10);  // 1 point per ₹10
    await this.rewardsService.addPoints(event.order.userId, points);
    console.log(`Added ${points} reward points for order ${event.order.id}`);
  }
}
```

### Setting Up the System

```typescript
// app.ts - Bootstrap

import { eventBus } from './events/EventEmitter';

// Create services
const inventoryService = new InventoryService();
const emailService = new EmailService();
const rewardsService = new RewardsService();
const analyticsService = new AnalyticsService();

// Register observers (they subscribe themselves)
new InventoryObserver(inventoryService, eventBus);
new EmailObserver(emailService, eventBus);
new RewardsObserver(rewardsService, eventBus);
new AnalyticsObserver(analyticsService, eventBus);

// Create order service
const orderService = new OrderService(eventBus);

// Now when an order is created:
await orderService.createOrder(orderData);
// → Inventory updates automatically
// → Email sends automatically
// → Analytics tracks automatically
// All without OrderService knowing about them!
```

### Adding New Observers - No Changes to Existing Code!

**Friday:** "We need fraud detection for orders!"

```typescript
// observers/FraudDetectionObserver.ts - Just add a new file!

class FraudDetectionObserver {
  constructor(
    private fraudService: FraudService,
    private eventBus: EventEmitter
  ) {
    this.subscribe();
  }

  private subscribe(): void {
    this.eventBus.on<OrderCreatedEvent>(
      ORDER_EVENTS.CREATED,
      this.checkForFraud.bind(this)
    );
  }

  private async checkForFraud(event: OrderCreatedEvent): Promise<void> {
    const riskScore = await this.fraudService.analyze(event.order);
    if (riskScore > 0.8) {
      await this.fraudService.flagForReview(event.order);
    }
  }
}

// Just register it in app.ts:
new FraudDetectionObserver(fraudService, eventBus);

// OrderService doesn't change. EmailObserver doesn't change.
// Existing code is UNTOUCHED!
```

### The Visualization

```
BEFORE (Direct Coupling):
═════════════════════════

┌─────────────────────────────────────────────────────────────┐
│                       OrderService                           │
│                                                              │
│  createOrder() {                                            │
│    save order                                                │
│    inventoryService.update()    ────► InventoryService      │
│    emailService.send()          ────► EmailService          │
│    analyticsService.track()     ────► AnalyticsService      │
│    rewardsService.addPoints()   ────► RewardsService        │
│    warehouseService.notify()    ────► WarehouseService      │
│    // Add fraud detection?      ────► FraudService (modify!)│
│  }                                                           │
└─────────────────────────────────────────────────────────────┘

OrderService knows EVERYONE. Adding features = modifying OrderService.


AFTER (Observer Pattern):
═════════════════════════

┌─────────────────┐
│  OrderService   │
│                 │
│  createOrder() {│
│    save order   │
│    emit(event) ─┼──────┐
│  }              │      │
└─────────────────┘      │
                         │
                         ▼
              ┌──────────────────┐
              │    Event Bus     │
              │                  │
              │  "order.created" │
              └────────┬─────────┘
                       │
       ┌───────────────┼───────────────┐───────────────┐
       │               │               │               │
       ▼               ▼               ▼               ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│  Inventory  │ │   Email     │ │  Analytics  │ │   Fraud     │
│  Observer   │ │  Observer   │ │  Observer   │ │  Observer   │
│             │ │             │ │             │ │             │
│ Subscribed! │ │ Subscribed! │ │ Subscribed! │ │ Subscribed! │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

OrderService doesn't know observers exist.
Add/remove observers without touching OrderService!
```

### Real-World Analogy

> **Arjun:** "Think of a newspaper subscription:
>
> **Without Observer:** The newspaper company calls each subscriber every morning: 'Hi, new paper is ready. Want it?' Then calls the next person. And the next. If they get a new subscriber, they add them to their call list.
>
> **With Observer:** Subscribers register once. When a new paper is printed, it's automatically delivered to all subscribers. The printing department doesn't know who the subscribers are - the subscription system handles it.
>
> The publisher and subscribers are decoupled. That's the Observer pattern."

---

## Chapter 17: The Pricing Strategy Problem

### Month 7, Week 2 - Different Pricing for Different Customers

ShopEasy has different pricing strategies:
- **Regular customers**: Standard price
- **Premium members**: 10% off everything
- **Wholesale customers**: Bulk pricing
- **Employees**: 25% off
- **Sale items**: Special sale price

Raj starts writing:

```typescript
// WRONG APPROACH - if-else explosion

class PricingService {
  calculatePrice(product: Product, customer: Customer, quantity: number): number {
    let price = product.basePrice;

    if (customer.type === 'premium') {
      price = price * 0.9;  // 10% off
    } else if (customer.type === 'wholesale') {
      if (quantity >= 100) {
        price = price * 0.5;  // 50% off for bulk
      } else if (quantity >= 50) {
        price = price * 0.7;  // 30% off
      } else if (quantity >= 20) {
        price = price * 0.85; // 15% off
      }
    } else if (customer.type === 'employee') {
      price = price * 0.75;  // 25% off
    }

    // Check if product is on sale
    if (product.isOnSale) {
      const salePrice = product.basePrice * (1 - product.saleDiscount);
      // Take the lower of sale price or customer price
      price = Math.min(price, salePrice);
    }

    // Holiday special
    if (this.isHolidaySeason()) {
      price = price * 0.95;  // Extra 5% off
    }

    return price * quantity;
  }
}
```

### The Problems

1. **Complex if-else logic** - Hard to read and maintain
2. **Adding new strategies** - Must modify this method
3. **Testing is hard** - Can't test each strategy independently
4. **Business rules scattered** - Wholesale rules mixed with employee rules

> **Arjun:** "Each pricing algorithm should be in its own class. Use the **Strategy Pattern**."

---

## Chapter 18: Strategy Pattern - Interchangeable Algorithms

### The Concept

> **Strategy Pattern**: Define a family of algorithms, encapsulate each one, and make them interchangeable. Strategy lets the algorithm vary independently from clients that use it.

### The Implementation

```typescript
// pricing/PricingStrategy.ts - The strategy interface

interface PricingStrategy {
  readonly name: string;
  calculatePrice(product: Product, quantity: number): number;
}
```

```typescript
// pricing/strategies/RegularPricing.ts

class RegularPricing implements PricingStrategy {
  readonly name = 'Regular Pricing';

  calculatePrice(product: Product, quantity: number): number {
    return product.basePrice * quantity;
  }
}
```

```typescript
// pricing/strategies/PremiumPricing.ts

class PremiumPricing implements PricingStrategy {
  readonly name = 'Premium Member Pricing';
  private readonly DISCOUNT = 0.10;  // 10% off

  calculatePrice(product: Product, quantity: number): number {
    const discountedPrice = product.basePrice * (1 - this.DISCOUNT);
    return discountedPrice * quantity;
  }
}
```

```typescript
// pricing/strategies/WholesalePricing.ts

class WholesalePricing implements PricingStrategy {
  readonly name = 'Wholesale Pricing';

  private readonly TIERS = [
    { minQuantity: 100, discount: 0.50 },
    { minQuantity: 50, discount: 0.30 },
    { minQuantity: 20, discount: 0.15 },
    { minQuantity: 0, discount: 0 }
  ];

  calculatePrice(product: Product, quantity: number): number {
    const tier = this.TIERS.find(t => quantity >= t.minQuantity)!;
    const discountedPrice = product.basePrice * (1 - tier.discount);
    return discountedPrice * quantity;
  }
}
```

```typescript
// pricing/strategies/EmployeePricing.ts

class EmployeePricing implements PricingStrategy {
  readonly name = 'Employee Pricing';
  private readonly DISCOUNT = 0.25;  // 25% off

  calculatePrice(product: Product, quantity: number): number {
    const discountedPrice = product.basePrice * (1 - this.DISCOUNT);
    return discountedPrice * quantity;
  }
}
```

```typescript
// pricing/strategies/SalePricing.ts

class SalePricing implements PricingStrategy {
  readonly name = 'Sale Pricing';

  constructor(private basePricing: PricingStrategy) {}

  calculatePrice(product: Product, quantity: number): number {
    // Calculate base price using the customer's normal strategy
    const regularPrice = this.basePricing.calculatePrice(product, quantity);

    if (!product.isOnSale) {
      return regularPrice;
    }

    // Calculate sale price
    const salePrice = product.basePrice * (1 - product.saleDiscount) * quantity;

    // Return the better deal
    return Math.min(regularPrice, salePrice);
  }
}
```

### The Pricing Service

```typescript
// pricing/PricingService.ts

class PricingService {
  private strategies: Map<string, PricingStrategy> = new Map();

  constructor() {
    // Register strategies
    this.strategies.set('regular', new RegularPricing());
    this.strategies.set('premium', new PremiumPricing());
    this.strategies.set('wholesale', new WholesalePricing());
    this.strategies.set('employee', new EmployeePricing());
  }

  calculatePrice(product: Product, customer: Customer, quantity: number): PriceResult {
    // Get the appropriate strategy for this customer
    let strategy = this.strategies.get(customer.type) || this.strategies.get('regular')!;

    // Wrap with sale pricing if product is on sale
    if (product.isOnSale) {
      strategy = new SalePricing(strategy);
    }

    const price = strategy.calculatePrice(product, quantity);

    return {
      unitPrice: price / quantity,
      totalPrice: price,
      strategyUsed: strategy.name
    };
  }
}
```

### Using the Strategy

```typescript
const pricingService = new PricingService();

// Regular customer buying 5 items
const regularPrice = pricingService.calculatePrice(laptop, regularCustomer, 5);
// → Uses RegularPricing strategy

// Premium customer buying same item
const premiumPrice = pricingService.calculatePrice(laptop, premiumCustomer, 5);
// → Uses PremiumPricing strategy (10% off)

// Wholesale customer buying 100 items
const wholesalePrice = pricingService.calculatePrice(laptop, wholesaleCustomer, 100);
// → Uses WholesalePricing strategy (50% off for bulk)

// Premium customer buying sale item
const premiumSalePrice = pricingService.calculatePrice(saleItem, premiumCustomer, 5);
// → Uses SalePricing(PremiumPricing) - takes better of the two discounts
```

### Adding New Strategies - Easy!

**Monday:** "We need a 'Friends and Family' discount - 30% off!"

```typescript
// pricing/strategies/FriendsAndFamilyPricing.ts

class FriendsAndFamilyPricing implements PricingStrategy {
  readonly name = 'Friends & Family Pricing';
  private readonly DISCOUNT = 0.30;

  calculatePrice(product: Product, quantity: number): number {
    return product.basePrice * (1 - this.DISCOUNT) * quantity;
  }
}

// Just register it:
this.strategies.set('friends_family', new FriendsAndFamilyPricing());

// Done! No existing code modified.
```

### The Visualization

```
BEFORE (If-Else Hell):
══════════════════════

┌─────────────────────────────────────────────┐
│             PricingService                   │
│                                              │
│  calculatePrice() {                         │
│    if (premium) { ... }                     │
│    else if (wholesale) {                    │
│      if (qty >= 100) { ... }                │
│      else if (qty >= 50) { ... }            │
│    }                                         │
│    else if (employee) { ... }               │
│    if (sale) { ... }                        │
│    if (holiday) { ... }                     │
│  }                                           │
│                                              │
│  All logic tangled together!                │
└─────────────────────────────────────────────┘


AFTER (Strategy Pattern):
═════════════════════════

┌─────────────────────────────────────────────┐
│             PricingService                   │
│                                              │
│  calculatePrice() {                         │
│    strategy = getStrategy(customer.type)    │
│    return strategy.calculatePrice()         │
│  }                                           │
│                                              │
│  Clean! Just picks a strategy and uses it.  │
└─────────────────────────────────────────────┘
                    │
                    │ PricingStrategy interface
                    │
    ┌───────────────┼───────────────┐
    │               │               │
    ▼               ▼               ▼
┌─────────┐   ┌──────────┐   ┌───────────┐
│ Regular │   │ Premium  │   │ Wholesale │
│ Pricing │   │ Pricing  │   │  Pricing  │
│         │   │          │   │           │
│ Simple  │   │ 10% off  │   │ Tiered    │
│ return  │   │ formula  │   │ discounts │
│ base *  │   │          │   │ based on  │
│ qty     │   │          │   │ quantity  │
└─────────┘   └──────────┘   └───────────┘
                              ┌───────────┐
                              │ Employee  │
                              │ Pricing   │
                              │           │
                              │ 25% off   │
                              │           │
                              └───────────┘

Each strategy: independent, testable, replaceable.
```

### Strategy vs. Factory

| Pattern | Purpose |
|---------|---------|
| **Factory** | Creates objects (decides WHICH object to create) |
| **Strategy** | Defines behavior (decides HOW to do something) |

Often used together: Factory creates the right Strategy!

---

## Chapter 19: The Undo/Redo Problem

### Month 7, Week 3 - The Admin Dashboard

ShopEasy's admin dashboard allows operations:
- Change product prices
- Update inventory
- Modify order status
- Apply bulk discounts

**The request:** "We need undo/redo for admin actions. If someone makes a mistake, they should be able to undo it."

Raj thinks:

```typescript
// How do you undo 'change price from ₹100 to ₹150'?
// You need to know:
// 1. What was the action?
// 2. What was the previous value?
// 3. How to reverse it?
```

> **Arjun:** "Encapsulate each action as an object. Use the **Command Pattern**."

---

## Chapter 20: Command Pattern - Actions as Objects

### The Concept

> **Command Pattern**: Encapsulate a request as an object, thereby letting you parameterize clients with different requests, queue or log requests, and support undoable operations.

Each action becomes an object that knows:
- What to do (execute)
- How to undo it (undo)
- All necessary information to perform both

### The Implementation

```typescript
// commands/Command.ts - The command interface

interface Command {
  readonly name: string;
  readonly timestamp: Date;

  execute(): Promise<void>;
  undo(): Promise<void>;

  // For logging/history
  describe(): string;
}
```

```typescript
// commands/ChangePriceCommand.ts

class ChangePriceCommand implements Command {
  readonly name = 'Change Product Price';
  readonly timestamp = new Date();

  private previousPrice: number | null = null;

  constructor(
    private productRepository: ProductRepository,
    private productId: string,
    private newPrice: number,
    private adminId: string
  ) {}

  async execute(): Promise<void> {
    // Store the previous price for undo
    const product = await this.productRepository.findById(this.productId);
    this.previousPrice = product.price;

    // Execute the change
    await this.productRepository.updatePrice(this.productId, this.newPrice);
  }

  async undo(): Promise<void> {
    if (this.previousPrice === null) {
      throw new Error('Cannot undo - command was never executed');
    }

    // Restore the previous price
    await this.productRepository.updatePrice(this.productId, this.previousPrice);
  }

  describe(): string {
    return `Changed price of product ${this.productId} from ₹${this.previousPrice} to ₹${this.newPrice}`;
  }
}
```

```typescript
// commands/UpdateInventoryCommand.ts

class UpdateInventoryCommand implements Command {
  readonly name = 'Update Inventory';
  readonly timestamp = new Date();

  private previousQuantity: number | null = null;

  constructor(
    private inventoryRepository: InventoryRepository,
    private productId: string,
    private newQuantity: number,
    private reason: string,
    private adminId: string
  ) {}

  async execute(): Promise<void> {
    const inventory = await this.inventoryRepository.findByProductId(this.productId);
    this.previousQuantity = inventory.quantity;

    await this.inventoryRepository.setQuantity(this.productId, this.newQuantity, this.reason);
  }

  async undo(): Promise<void> {
    if (this.previousQuantity === null) {
      throw new Error('Cannot undo - command was never executed');
    }

    await this.inventoryRepository.setQuantity(
      this.productId,
      this.previousQuantity,
      `UNDO: ${this.reason}`
    );
  }

  describe(): string {
    return `Updated inventory of ${this.productId} from ${this.previousQuantity} to ${this.newQuantity} (${this.reason})`;
  }
}
```

```typescript
// commands/BulkDiscountCommand.ts

class BulkDiscountCommand implements Command {
  readonly name = 'Bulk Discount';
  readonly timestamp = new Date();

  private previousPrices: Map<string, number> = new Map();

  constructor(
    private productRepository: ProductRepository,
    private productIds: string[],
    private discountPercent: number,
    private adminId: string
  ) {}

  async execute(): Promise<void> {
    for (const productId of this.productIds) {
      const product = await this.productRepository.findById(productId);

      // Store original price
      this.previousPrices.set(productId, product.price);

      // Apply discount
      const newPrice = product.price * (1 - this.discountPercent / 100);
      await this.productRepository.updatePrice(productId, newPrice);
    }
  }

  async undo(): Promise<void> {
    for (const [productId, originalPrice] of this.previousPrices) {
      await this.productRepository.updatePrice(productId, originalPrice);
    }
  }

  describe(): string {
    return `Applied ${this.discountPercent}% discount to ${this.productIds.length} products`;
  }
}
```

### The Command Manager (Invoker)

```typescript
// commands/CommandManager.ts

class CommandManager {
  private history: Command[] = [];
  private undoneCommands: Command[] = [];
  private maxHistorySize = 50;

  async execute(command: Command): Promise<void> {
    await command.execute();

    // Add to history
    this.history.push(command);

    // Clear redo stack (new action invalidates redo)
    this.undoneCommands = [];

    // Limit history size
    if (this.history.length > this.maxHistorySize) {
      this.history.shift();
    }

    console.log(`Executed: ${command.describe()}`);
  }

  async undo(): Promise<void> {
    const command = this.history.pop();
    if (!command) {
      throw new Error('Nothing to undo');
    }

    await command.undo();
    this.undoneCommands.push(command);

    console.log(`Undone: ${command.describe()}`);
  }

  async redo(): Promise<void> {
    const command = this.undoneCommands.pop();
    if (!command) {
      throw new Error('Nothing to redo');
    }

    await command.execute();
    this.history.push(command);

    console.log(`Redone: ${command.describe()}`);
  }

  canUndo(): boolean {
    return this.history.length > 0;
  }

  canRedo(): boolean {
    return this.undoneCommands.length > 0;
  }

  getHistory(): CommandHistory[] {
    return this.history.map(cmd => ({
      name: cmd.name,
      description: cmd.describe(),
      timestamp: cmd.timestamp
    }));
  }
}
```

### Using Commands in the Admin Dashboard

```typescript
// admin/AdminService.ts

class AdminService {
  constructor(
    private commandManager: CommandManager,
    private productRepository: ProductRepository,
    private inventoryRepository: InventoryRepository
  ) {}

  async changePrice(productId: string, newPrice: number, adminId: string): Promise<void> {
    const command = new ChangePriceCommand(
      this.productRepository,
      productId,
      newPrice,
      adminId
    );
    await this.commandManager.execute(command);
  }

  async updateInventory(productId: string, quantity: number, reason: string, adminId: string): Promise<void> {
    const command = new UpdateInventoryCommand(
      this.inventoryRepository,
      productId,
      quantity,
      reason,
      adminId
    );
    await this.commandManager.execute(command);
  }

  async applyBulkDiscount(productIds: string[], discountPercent: number, adminId: string): Promise<void> {
    const command = new BulkDiscountCommand(
      this.productRepository,
      productIds,
      discountPercent,
      adminId
    );
    await this.commandManager.execute(command);
  }

  async undo(): Promise<void> {
    await this.commandManager.undo();
  }

  async redo(): Promise<void> {
    await this.commandManager.redo();
  }

  getActionHistory(): CommandHistory[] {
    return this.commandManager.getHistory();
  }
}
```

### In the Admin UI

```typescript
// Admin Dashboard Controller

class AdminDashboardController {
  constructor(private adminService: AdminService) {}

  async handlePriceChange(req: Request, res: Response) {
    await this.adminService.changePrice(
      req.body.productId,
      req.body.newPrice,
      req.user.id
    );

    res.json({
      success: true,
      canUndo: this.adminService.commandManager.canUndo()
    });
  }

  async handleUndo(req: Request, res: Response) {
    await this.adminService.undo();

    res.json({
      success: true,
      canUndo: this.adminService.commandManager.canUndo(),
      canRedo: this.adminService.commandManager.canRedo()
    });
  }

  async handleRedo(req: Request, res: Response) {
    await this.adminService.redo();

    res.json({
      success: true,
      canUndo: this.adminService.commandManager.canUndo(),
      canRedo: this.adminService.commandManager.canRedo()
    });
  }

  async getHistory(req: Request, res: Response) {
    const history = this.adminService.getActionHistory();
    res.json({ history });
  }
}
```

### The Visualization

```
COMMAND PATTERN FLOW:
═════════════════════

User clicks "Change price to ₹150"
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│  ChangePriceCommand                                      │
│                                                          │
│  productId: "prod_123"                                  │
│  newPrice: 150                                           │
│  previousPrice: null (will be filled on execute)        │
│                                                          │
│  execute() → saves old price, applies new price         │
│  undo()    → restores old price                         │
└─────────────────────────────────────────────────────────┘
         │
         │ commandManager.execute(command)
         ▼
┌─────────────────────────────────────────────────────────┐
│  CommandManager                                          │
│                                                          │
│  history: [cmd1, cmd2, cmd3, ChangePriceCommand]        │
│  undoneCommands: []                                      │
│                                                          │
└─────────────────────────────────────────────────────────┘
         │
         │ User clicks "Undo"
         ▼
┌─────────────────────────────────────────────────────────┐
│  CommandManager                                          │
│                                                          │
│  1. Pops ChangePriceCommand from history                │
│  2. Calls command.undo()                                │
│  3. Moves command to undoneCommands                     │
│                                                          │
│  history: [cmd1, cmd2, cmd3]                            │
│  undoneCommands: [ChangePriceCommand]                   │
│                                                          │
└─────────────────────────────────────────────────────────┘
         │
         │ User clicks "Redo"
         ▼
┌─────────────────────────────────────────────────────────┐
│  CommandManager                                          │
│                                                          │
│  1. Pops ChangePriceCommand from undoneCommands         │
│  2. Calls command.execute()                             │
│  3. Moves command back to history                       │
│                                                          │
│  history: [cmd1, cmd2, cmd3, ChangePriceCommand]        │
│  undoneCommands: []                                      │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### Other Uses of Command Pattern

| Use Case | How Command Helps |
|----------|-------------------|
| Undo/Redo | Store commands, call undo() |
| Macro recording | Store commands, replay them |
| Transaction logs | Log commands, replay for recovery |
| Job queues | Queue commands, execute later |
| Remote execution | Serialize command, send to server |

### Real-World Analogy

> **Arjun:** "Think of a restaurant order:
>
> When you order, the waiter writes it on a slip (Command object). The slip contains everything needed: table number, dishes, special requests.
>
> The slip goes to the kitchen (execute). If you change your mind, the waiter crosses it out (undo). The chef doesn't need to know who ordered - they just follow the slip.
>
> Commands decouple 'who requests' from 'who executes'."

---

## Chapter 21: Behavioral Patterns Summary

```
┌─────────────────────────────────────────────────────────────────────┐
│                     BEHAVIORAL PATTERNS                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  OBSERVER                                                           │
│  ────────                                                           │
│  "When something happens, notify interested parties"                │
│                                                                      │
│  Use for: Events, notifications, decoupled communication            │
│                                                                      │
│  Pattern:  Subject emits events → Observers react                   │
│                                                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  STRATEGY                                                           │
│  ────────                                                           │
│  "Same problem, different solutions"                                │
│                                                                      │
│  Use for: Pricing, sorting, validation, payment processing          │
│                                                                      │
│  Pattern:  Context holds Strategy → calls strategy.doSomething()    │
│                                                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  COMMAND                                                            │
│  ───────                                                            │
│  "Encapsulate actions as objects"                                   │
│                                                                      │
│  Use for: Undo/redo, queues, transactions, macros                   │
│                                                                      │
│  Pattern:  Command has execute() and undo() methods                 │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

# Part 4: Putting It All Together

## Chapter 22: Raj's Complete Toolkit

After 7 months at ShopEasy, Raj has internalized these patterns:

```
THE COMPLETE PATTERN TOOLKIT
════════════════════════════

WHEN YOU NEED TO...                    USE THIS PATTERN
───────────────────────────────────────────────────────

CREATE OBJECTS:
• One shared instance                  → Singleton
• Different types based on input       → Factory
• Complex object step-by-step          → Builder

COMPOSE STRUCTURES:
• Make incompatible things work        → Adapter
• Add features without modifying       → Decorator
• Simplify complex subsystems          → Facade

MANAGE BEHAVIOR:
• Notify many when something happens   → Observer
• Switch algorithms dynamically        → Strategy
• Make actions undoable/queueable      → Command
```

## Chapter 23: Pattern Combinations in Real Code

Real systems use multiple patterns together:

```typescript
// Real-world example: Processing a payment

// Factory creates the right payment processor
const processor = PaymentProcessorFactory.create(paymentMethod);

// Adapter makes it work with our interface
const adapted = new PaymentGatewayAdapter(processor);

// Decorator adds logging and retry
const withLogging = new LoggingDecorator(adapted);
const withRetry = new RetryDecorator(withLogging);

// Strategy determines the pricing
const pricing = pricingService.calculate(order, customer);

// Command makes it undoable (for refunds)
const command = new ChargeCommand(withRetry, pricing.total);
await commandManager.execute(command);

// Observer notifies interested parties
eventBus.emit('payment.completed', { order, payment });
```

## Chapter 24: When NOT to Use Patterns

> **Arjun:** "Patterns are tools, not rules. Using them unnecessarily makes code MORE complex."

### Anti-Pattern: Pattern Overuse

```typescript
// OVER-ENGINEERED - Simple boolean doesn't need Strategy pattern!

// Bad: Using Strategy for simple true/false
interface ValidationStrategy {
  validate(value: string): boolean;
}
class RequiredFieldStrategy implements ValidationStrategy { ... }
class OptionalFieldStrategy implements ValidationStrategy { ... }

// Good: Just use a boolean or simple function
function validateField(value: string, required: boolean): boolean {
  if (required && !value) return false;
  return true;
}
```

### Guidelines

| Code Characteristic | Pattern Needed? |
|---------------------|-----------------|
| 2-3 if-else branches | Probably not |
| 5+ if-else branches that keep growing | Yes - Strategy |
| Creating same object in 3+ places | Maybe - Factory |
| One notification recipient | No - just call it |
| 5+ notification recipients | Yes - Observer |
| Simple object with 3 properties | No - use constructor |
| Complex object with 10+ optional properties | Yes - Builder |

---

## Epilogue: The Senior Mindset

### Month 12 at ShopEasy

Raj is now reviewing code for the team. A junior developer shows him their code:

```typescript
async function processRefund(orderId: string, reason: string) {
  const order = await db.orders.findById(orderId);
  const payment = await paymentGateway.refund(order.paymentId, order.total);
  await db.orders.updateStatus(orderId, 'refunded');
  await emailService.sendRefundConfirmation(order);
  await inventoryService.restoreStock(order.items);
  await analyticsService.trackRefund(order);
}
```

Raj doesn't immediately say "Use patterns!" Instead, he asks:

1. "How many places call this function?" → If just one, keep it simple
2. "Will we need different refund types?" → If yes, consider Strategy
3. "Do other systems need to know about refunds?" → If yes, consider Observer
4. "Do we need to undo refunds?" → If yes, consider Command

**The senior mindset isn't about using patterns everywhere. It's about recognizing WHEN patterns solve real problems.**

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────────┐
│                    DESIGN PATTERNS CHEAT SHEET                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  "I need ONE shared instance"                    → SINGLETON    │
│  "I need to create different types"              → FACTORY      │
│  "I need to build complex objects"               → BUILDER      │
│                                                                  │
│  "I need to use incompatible code"               → ADAPTER      │
│  "I need to add behavior without modifying"      → DECORATOR    │
│  "I need to simplify a complex system"           → FACADE       │
│                                                                  │
│  "I need to notify when things happen"           → OBSERVER     │
│  "I need interchangeable algorithms"             → STRATEGY     │
│  "I need undoable/queueable actions"             → COMMAND      │
│                                                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Remember: Patterns are TOOLS, not RULES.                       │
│  Use them when they solve problems, not just because you can.   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

*Next: Part 3 - Testing (TDD, Unit Tests, Integration Tests, Mocking)...*
