# The Journey of Raj: From Junior to Senior Developer

*A story-based guide to understanding software engineering principles*

---

## Prologue: Meet Raj

Raj just landed his first job at **ShopEasy**, a growing e-commerce startup in Bangalore. He knows React, Node.js, and can build features. But soon, he'll discover that building features and building *maintainable software* are two very different things.

This is his story. And through his mistakes and learnings, you'll understand why senior developers think the way they do.

---

# Part 1: The Chaos Begins

## Chapter 1: The God Function

### Day 15 at ShopEasy

Raj is assigned his first real task: **Build the checkout system.**

Excited, he opens his editor and writes:

```typescript
// checkout.ts - Raj's first attempt

async function checkout(userId: string, cartItems: CartItem[], couponCode?: string) {
  // Get user
  const user = await db.users.findById(userId);
  if (!user) {
    throw new Error('User not found');
  }

  // Validate cart
  if (cartItems.length === 0) {
    throw new Error('Cart is empty');
  }

  // Check stock for each item
  for (const item of cartItems) {
    const product = await db.products.findById(item.productId);
    if (!product) {
      throw new Error(`Product ${item.productId} not found`);
    }
    if (product.stock < item.quantity) {
      throw new Error(`Not enough stock for ${product.name}`);
    }
  }

  // Calculate subtotal
  let subtotal = 0;
  for (const item of cartItems) {
    const product = await db.products.findById(item.productId);
    subtotal += product.price * item.quantity;
  }

  // Apply coupon if provided
  let discount = 0;
  if (couponCode) {
    const coupon = await db.coupons.findByCode(couponCode);
    if (coupon) {
      if (coupon.expiresAt < new Date()) {
        throw new Error('Coupon expired');
      }
      if (coupon.minPurchase && subtotal < coupon.minPurchase) {
        throw new Error(`Minimum purchase of ${coupon.minPurchase} required`);
      }
      if (coupon.type === 'percentage') {
        discount = subtotal * (coupon.value / 100);
      } else {
        discount = coupon.value;
      }
    }
  }

  // Calculate tax (18% GST)
  const tax = (subtotal - discount) * 0.18;

  // Calculate shipping
  let shipping = 50;
  if (subtotal > 500) {
    shipping = 0; // Free shipping above 500
  }

  // Final total
  const total = subtotal - discount + tax + shipping;

  // Create order
  const order = await db.orders.create({
    userId,
    items: cartItems,
    subtotal,
    discount,
    tax,
    shipping,
    total,
    status: 'pending'
  });

  // Reduce stock
  for (const item of cartItems) {
    await db.products.updateStock(item.productId, -item.quantity);
  }

  // Process payment
  const paymentResult = await paymentGateway.charge({
    amount: total,
    currency: 'INR',
    customerId: user.paymentCustomerId
  });

  if (!paymentResult.success) {
    // Restore stock
    for (const item of cartItems) {
      await db.products.updateStock(item.productId, item.quantity);
    }
    await db.orders.updateStatus(order.id, 'payment_failed');
    throw new Error('Payment failed: ' + paymentResult.error);
  }

  // Update order status
  await db.orders.updateStatus(order.id, 'paid');

  // Send confirmation email
  const emailHtml = `
    <h1>Order Confirmed!</h1>
    <p>Hi ${user.name},</p>
    <p>Your order #${order.id} has been confirmed.</p>
    <p>Total: ₹${total}</p>
    <h3>Items:</h3>
    <ul>
      ${cartItems.map(item => `<li>${item.name} x ${item.quantity}</li>`).join('')}
    </ul>
    <p>Thank you for shopping with ShopEasy!</p>
  `;

  await emailService.send({
    to: user.email,
    subject: 'Order Confirmed - ShopEasy',
    html: emailHtml
  });

  // Send SMS
  await smsService.send({
    to: user.phone,
    message: `Your ShopEasy order #${order.id} is confirmed! Total: ₹${total}`
  });

  // Update user's purchase history
  await db.users.addToPurchaseHistory(userId, order.id);

  // Mark coupon as used
  if (couponCode) {
    await db.coupons.markAsUsed(couponCode, userId);
  }

  // Clear cart
  await db.carts.clear(userId);

  // Log analytics
  await analytics.track('purchase_completed', {
    userId,
    orderId: order.id,
    total,
    itemCount: cartItems.length
  });

  return {
    orderId: order.id,
    total,
    message: 'Order placed successfully!'
  };
}
```

Raj pushes the code. **It works!** He feels proud.

### Day 16: The First Problem

Product Manager Priya walks in: *"Raj, can you add a feature where we send a WhatsApp notification too?"*

Raj thinks: *"Easy, I'll just add it to the checkout function."*

He adds 10 more lines to the already 150-line function.

### Day 18: More Problems

- QA Tester: *"The checkout test is failing randomly."*
- Finance Team: *"We need to change the tax calculation for some states."*
- Marketing: *"Can we add different email templates for premium users?"*

Raj realizes: **Every change requires modifying the same massive function.** And every change risks breaking something else.

### Day 20: The Breaking Point

A bug appears in production: **Customers are being charged but stock isn't reducing.**

Raj spends 4 hours debugging. The function is so long, he keeps scrolling up and down trying to understand the flow. Finally, he finds it - he accidentally broke the stock reduction when adding WhatsApp notifications.

**Raj's manager, Arjun, calls him for a chat.**

---

## Chapter 2: The Senior Developer's Wisdom

Arjun has been coding for 12 years. He looks at Raj's code and smiles.

> **Arjun:** "Raj, I've written code like this too. Every developer does at first. Let me show you why this is hard to maintain, and how to fix it."

### The Problem with Raj's Code

Arjun draws on the whiteboard:

```
┌─────────────────────────────────────────────────────┐
│                  checkout()                          │
│                                                      │
│  • Validates user         • Processes payment        │
│  • Validates cart         • Sends email             │
│  • Checks stock           • Sends SMS               │
│  • Calculates prices      • Sends WhatsApp          │
│  • Applies coupons        • Updates purchase history│
│  • Calculates tax         • Marks coupon used       │
│  • Calculates shipping    • Clears cart             │
│  • Creates order          • Logs analytics          │
│  • Updates stock                                     │
│                                                      │
└─────────────────────────────────────────────────────┘
               ONE FUNCTION DOING 15+ THINGS
```

> **Arjun:** "This is called a **God Function**. It knows everything and does everything. When marketing wants to change the email, they have to come to the checkout function. When finance wants to change tax, same place. When a bug happens anywhere, you have to search through 150+ lines."

> **Raj:** "But it works, doesn't it?"

> **Arjun:** "Today it works. But software is never 'done'. It grows. In 6 months, this function will be 500 lines. In a year, nobody will want to touch it because they're scared of breaking something. We call this **technical debt** - it's like borrowing money. Easy now, painful later."

---

## Chapter 3: Single Responsibility Principle (SRP) - The First Lesson

> **Arjun:** "Let me teach you the first rule of writing maintainable code. It's called the **Single Responsibility Principle**."

### The Rule

> "Every module, class, or function should have **one reason to change**."

### What This Means

> **Arjun:** "Ask yourself - if I need to change this code, **who** is asking for the change? If the answer is more than one person (or team), the code is doing too much."

Let's analyze Raj's function:

| Change Request | Who Asks? |
|---------------|-----------|
| Change email template | Marketing Team |
| Change tax calculation | Finance Team |
| Change payment gateway | Payments Team |
| Fix stock bug | Warehouse Team |
| Add new notification | Product Team |

**Five different teams can ask for changes to ONE function.** That's five reasons to change.

### The Fix: Separate Responsibilities

> **Arjun:** "Let's break this down into pieces, each with ONE job."

```typescript
// validators/cartValidator.ts
// ONE JOB: Validate cart data

export class CartValidator {
  validate(cartItems: CartItem[]): void {
    if (cartItems.length === 0) {
      throw new ValidationError('Cart is empty');
    }
  }
}
```

```typescript
// validators/stockValidator.ts
// ONE JOB: Check if items are in stock

export class StockValidator {
  constructor(private productRepository: ProductRepository) {}

  async validateStock(cartItems: CartItem[]): Promise<void> {
    for (const item of cartItems) {
      const product = await this.productRepository.findById(item.productId);

      if (!product) {
        throw new NotFoundError(`Product ${item.productId} not found`);
      }

      if (product.stock < item.quantity) {
        throw new InsufficientStockError(product.name, product.stock, item.quantity);
      }
    }
  }
}
```

```typescript
// calculators/priceCalculator.ts
// ONE JOB: Calculate prices

export class PriceCalculator {
  calculateSubtotal(items: CartItemWithPrice[]): number {
    return items.reduce((sum, item) => sum + (item.price * item.quantity), 0);
  }
}
```

```typescript
// calculators/discountCalculator.ts
// ONE JOB: Apply discounts

export class DiscountCalculator {
  constructor(private couponRepository: CouponRepository) {}

  async calculateDiscount(couponCode: string | undefined, subtotal: number): Promise<number> {
    if (!couponCode) return 0;

    const coupon = await this.couponRepository.findByCode(couponCode);
    if (!coupon) return 0;

    this.validateCoupon(coupon, subtotal);

    return coupon.type === 'percentage'
      ? subtotal * (coupon.value / 100)
      : coupon.value;
  }

  private validateCoupon(coupon: Coupon, subtotal: number): void {
    if (coupon.expiresAt < new Date()) {
      throw new ExpiredCouponError(coupon.code);
    }
    if (coupon.minPurchase && subtotal < coupon.minPurchase) {
      throw new MinPurchaseError(coupon.minPurchase, subtotal);
    }
  }
}
```

```typescript
// calculators/taxCalculator.ts
// ONE JOB: Calculate tax

export class TaxCalculator {
  private readonly GST_RATE = 0.18;

  calculate(amount: number): number {
    return amount * this.GST_RATE;
  }
}
```

```typescript
// calculators/shippingCalculator.ts
// ONE JOB: Calculate shipping

export class ShippingCalculator {
  private readonly BASE_SHIPPING = 50;
  private readonly FREE_SHIPPING_THRESHOLD = 500;

  calculate(subtotal: number): number {
    return subtotal > this.FREE_SHIPPING_THRESHOLD ? 0 : this.BASE_SHIPPING;
  }
}
```

```typescript
// notifications/notificationService.ts
// ONE JOB: Send notifications (coordinates different channels)

export class NotificationService {
  constructor(
    private emailSender: EmailSender,
    private smsSender: SmsSender,
    private whatsappSender: WhatsAppSender
  ) {}

  async sendOrderConfirmation(user: User, order: Order): Promise<void> {
    // All notification methods run in parallel
    await Promise.all([
      this.emailSender.sendOrderConfirmation(user, order),
      this.smsSender.sendOrderConfirmation(user, order),
      this.whatsappSender.sendOrderConfirmation(user, order)
    ]);
  }
}
```

```typescript
// notifications/emailSender.ts
// ONE JOB: Send emails

export class EmailSender {
  constructor(private emailService: EmailService) {}

  async sendOrderConfirmation(user: User, order: Order): Promise<void> {
    const html = this.buildConfirmationEmail(user, order);

    await this.emailService.send({
      to: user.email,
      subject: 'Order Confirmed - ShopEasy',
      html
    });
  }

  private buildConfirmationEmail(user: User, order: Order): string {
    return `
      <h1>Order Confirmed!</h1>
      <p>Hi ${user.name},</p>
      <p>Your order #${order.id} has been confirmed.</p>
      <p>Total: ₹${order.total}</p>
    `;
  }
}
```

### The New Checkout Function

Now the checkout becomes an **orchestrator** - it coordinates the pieces but doesn't do the actual work:

```typescript
// checkout/checkoutService.ts

export class CheckoutService {
  constructor(
    private cartValidator: CartValidator,
    private stockValidator: StockValidator,
    private priceCalculator: PriceCalculator,
    private discountCalculator: DiscountCalculator,
    private taxCalculator: TaxCalculator,
    private shippingCalculator: ShippingCalculator,
    private orderRepository: OrderRepository,
    private paymentService: PaymentService,
    private stockService: StockService,
    private notificationService: NotificationService,
    private analyticsService: AnalyticsService
  ) {}

  async checkout(request: CheckoutRequest): Promise<CheckoutResponse> {
    // Step 1: Validate
    this.cartValidator.validate(request.cartItems);
    await this.stockValidator.validateStock(request.cartItems);

    // Step 2: Calculate totals
    const pricing = await this.calculatePricing(request);

    // Step 3: Create order
    const order = await this.orderRepository.create({
      userId: request.userId,
      items: request.cartItems,
      ...pricing,
      status: 'pending'
    });

    // Step 4: Process payment
    await this.processPayment(request.userId, order, pricing.total);

    // Step 5: Post-payment actions (can run in parallel)
    await this.handlePostPayment(request, order);

    return {
      orderId: order.id,
      total: pricing.total,
      message: 'Order placed successfully!'
    };
  }

  private async calculatePricing(request: CheckoutRequest): Promise<Pricing> {
    const subtotal = this.priceCalculator.calculateSubtotal(request.cartItems);
    const discount = await this.discountCalculator.calculateDiscount(request.couponCode, subtotal);
    const tax = this.taxCalculator.calculate(subtotal - discount);
    const shipping = this.shippingCalculator.calculate(subtotal);
    const total = subtotal - discount + tax + shipping;

    return { subtotal, discount, tax, shipping, total };
  }

  private async processPayment(userId: string, order: Order, amount: number): Promise<void> {
    try {
      await this.paymentService.charge(userId, amount);
      await this.orderRepository.updateStatus(order.id, 'paid');
    } catch (error) {
      await this.orderRepository.updateStatus(order.id, 'payment_failed');
      throw error;
    }
  }

  private async handlePostPayment(request: CheckoutRequest, order: Order): Promise<void> {
    await Promise.all([
      this.stockService.reduceStock(request.cartItems),
      this.notificationService.sendOrderConfirmation(request.user, order),
      this.analyticsService.trackPurchase(order)
    ]);
  }
}
```

### The Benefits Raj Now Understands

> **Raj:** "Okay, so now if marketing wants to change the email template...?"

> **Arjun:** "They come to `emailSender.ts`. Only 30 lines. Easy to find, easy to change, impossible to break payment logic."

> **Raj:** "And if finance needs to change tax?"

> **Arjun:** "`taxCalculator.ts`. 10 lines. In and out in 5 minutes."

> **Raj:** "And for testing?"

> **Arjun:** "Now you can test each piece separately. Want to test discount calculation? You don't need a database, payment gateway, or email service. Just test the `DiscountCalculator` with mock data."

```typescript
// discountCalculator.test.ts

describe('DiscountCalculator', () => {
  it('should apply percentage discount correctly', async () => {
    const mockCouponRepo = {
      findByCode: jest.fn().mockResolvedValue({
        code: 'SAVE10',
        type: 'percentage',
        value: 10,
        expiresAt: new Date('2030-01-01')
      })
    };

    const calculator = new DiscountCalculator(mockCouponRepo);
    const discount = await calculator.calculateDiscount('SAVE10', 1000);

    expect(discount).toBe(100); // 10% of 1000
  });
});
```

---

## Chapter 4: The Visualization

Raj creates a mental map of his new architecture:

```
BEFORE (God Function):
═══════════════════════

┌──────────────────────────────────────────────┐
│              checkout()                       │
│   Everything is here. Change anything,        │
│   risk breaking everything.                   │
│                                               │
│   150+ lines of tangled code                  │
│   15+ responsibilities                        │
│   Impossible to test in isolation             │
└──────────────────────────────────────────────┘


AFTER (Single Responsibility):
══════════════════════════════

┌─────────────────────────────────────────────────────────────────┐
│                         CheckoutService                          │
│            (Orchestrator - coordinates the flow)                 │
└─────────────────────────────────────────────────────────────────┘
          │            │              │             │
          ▼            ▼              ▼             ▼
    ┌──────────┐ ┌──────────┐ ┌──────────────┐ ┌──────────────┐
    │Validators│ │Calculators│ │   Payment    │ │Notifications │
    └──────────┘ └──────────┘ └──────────────┘ └──────────────┘
         │            │              │               │
         ▼            ▼              ▼               ▼
    ┌────────┐  ┌────────────┐ ┌──────────┐   ┌─────────┐
    │  Cart  │  │   Price    │ │ Payment  │   │  Email  │
    │Validator│  │ Calculator │ │ Service  │   │ Sender  │
    └────────┘  └────────────┘ └──────────┘   └─────────┘
    ┌────────┐  ┌────────────┐                ┌─────────┐
    │ Stock  │  │  Discount  │                │   SMS   │
    │Validator│  │ Calculator │                │ Sender  │
    └────────┘  └────────────┘                └─────────┘
                ┌────────────┐                ┌─────────┐
                │    Tax     │                │WhatsApp │
                │ Calculator │                │ Sender  │
                └────────────┘                └─────────┘
                ┌────────────┐
                │  Shipping  │
                │ Calculator │
                └────────────┘

Each box: ~10-50 lines, ONE job, easy to test, easy to change
```

---

# Part 2: The Open-Closed Principle

## Chapter 5: The Discount Disaster

### Week 3 at ShopEasy

Raj's discount calculator is working great. Then the requests start:

**Monday:** "Add support for 'Buy 2 Get 1 Free' deals"
**Wednesday:** "Add first-time customer 20% off"
**Friday:** "Add festival special - flat ₹200 off on orders above ₹1000"

Raj keeps modifying the `DiscountCalculator`:

```typescript
// What Raj's code becomes...

class DiscountCalculator {
  async calculateDiscount(
    couponCode: string | undefined,
    subtotal: number,
    userId: string,
    cartItems: CartItem[],
    currentDate: Date
  ): Promise<number> {

    let discount = 0;

    // Coupon discount
    if (couponCode) {
      const coupon = await this.couponRepository.findByCode(couponCode);
      if (coupon && coupon.expiresAt > currentDate) {
        if (coupon.type === 'percentage') {
          discount += subtotal * (coupon.value / 100);
        } else if (coupon.type === 'flat') {
          discount += coupon.value;
        }
      }
    }

    // First-time customer discount
    const user = await this.userRepository.findById(userId);
    if (user.orderCount === 0) {
      discount += subtotal * 0.20; // 20% off
    }

    // Buy 2 Get 1 Free
    for (const item of cartItems) {
      if (item.quantity >= 3) {
        const freeItems = Math.floor(item.quantity / 3);
        discount += item.price * freeItems;
      }
    }

    // Festival discount (Diwali)
    if (this.isFestivalSeason(currentDate)) {
      if (subtotal > 1000) {
        discount += 200;
      }
    }

    // Summer sale
    if (this.isSummerSale(currentDate)) {
      discount += subtotal * 0.15;
    }

    // Weekend discount
    if (this.isWeekend(currentDate)) {
      discount += 50;
    }

    return discount;
  }

  // ... more and more methods
}
```

### The Problem

Every time a new discount type is needed:
1. Raj has to modify the `DiscountCalculator`
2. The class keeps growing
3. Risk of breaking existing discount logic
4. All discount types are tangled together
5. Testing becomes harder

> **Arjun:** "You're violating the **Open-Closed Principle**."

---

## Chapter 6: Open-Closed Principle (OCP) - The Second Lesson

### The Rule

> "Software entities should be **open for extension** but **closed for modification**."

### What This Means

> **Arjun:** "You should be able to add new behavior WITHOUT changing existing code."

> **Raj:** "But how can I add discount types without changing the discount calculator?"

> **Arjun:** "By designing for extension from the start. Let me show you."

### The Fix: Strategy Pattern

```typescript
// discounts/discountStrategy.ts

// Define what a discount "looks like"
export interface DiscountStrategy {
  readonly name: string;

  // Can this discount be applied?
  isApplicable(context: DiscountContext): Promise<boolean>;

  // Calculate the discount amount
  calculate(context: DiscountContext): Promise<number>;
}

// All the information a discount might need
export interface DiscountContext {
  userId: string;
  cartItems: CartItem[];
  subtotal: number;
  couponCode?: string;
  currentDate: Date;
  user?: User;
}
```

Now, each discount type is its own class:

```typescript
// discounts/strategies/couponDiscount.ts

export class CouponDiscount implements DiscountStrategy {
  readonly name = 'Coupon Discount';

  constructor(private couponRepository: CouponRepository) {}

  async isApplicable(context: DiscountContext): Promise<boolean> {
    if (!context.couponCode) return false;
    const coupon = await this.couponRepository.findByCode(context.couponCode);
    return coupon !== null && coupon.expiresAt > context.currentDate;
  }

  async calculate(context: DiscountContext): Promise<number> {
    const coupon = await this.couponRepository.findByCode(context.couponCode!);

    return coupon.type === 'percentage'
      ? context.subtotal * (coupon.value / 100)
      : coupon.value;
  }
}
```

```typescript
// discounts/strategies/firstTimeCustomerDiscount.ts

export class FirstTimeCustomerDiscount implements DiscountStrategy {
  readonly name = 'First-Time Customer Discount';
  private readonly DISCOUNT_PERCENTAGE = 0.20;

  constructor(private userRepository: UserRepository) {}

  async isApplicable(context: DiscountContext): Promise<boolean> {
    const user = await this.userRepository.findById(context.userId);
    return user.orderCount === 0;
  }

  async calculate(context: DiscountContext): Promise<number> {
    return context.subtotal * this.DISCOUNT_PERCENTAGE;
  }
}
```

```typescript
// discounts/strategies/buy2Get1FreeDiscount.ts

export class Buy2Get1FreeDiscount implements DiscountStrategy {
  readonly name = 'Buy 2 Get 1 Free';

  async isApplicable(context: DiscountContext): Promise<boolean> {
    return context.cartItems.some(item => item.quantity >= 3);
  }

  async calculate(context: DiscountContext): Promise<number> {
    let discount = 0;

    for (const item of context.cartItems) {
      if (item.quantity >= 3) {
        const freeItems = Math.floor(item.quantity / 3);
        discount += item.price * freeItems;
      }
    }

    return discount;
  }
}
```

```typescript
// discounts/strategies/festivalDiscount.ts

export class FestivalDiscount implements DiscountStrategy {
  readonly name = 'Festival Discount';

  constructor(private readonly festivalDates: FestivalConfig[]) {}

  async isApplicable(context: DiscountContext): Promise<boolean> {
    const isValidDate = this.festivalDates.some(festival =>
      context.currentDate >= festival.startDate &&
      context.currentDate <= festival.endDate
    );
    return isValidDate && context.subtotal > 1000;
  }

  async calculate(context: DiscountContext): Promise<number> {
    return 200; // Flat ₹200 off
  }
}
```

### The New DiscountCalculator

```typescript
// discounts/discountCalculator.ts

export class DiscountCalculator {
  private strategies: DiscountStrategy[] = [];

  // Add new discount types without modifying this class
  registerStrategy(strategy: DiscountStrategy): void {
    this.strategies.push(strategy);
  }

  async calculateTotalDiscount(context: DiscountContext): Promise<DiscountResult> {
    const appliedDiscounts: AppliedDiscount[] = [];
    let totalDiscount = 0;

    for (const strategy of this.strategies) {
      if (await strategy.isApplicable(context)) {
        const amount = await strategy.calculate(context);
        appliedDiscounts.push({ name: strategy.name, amount });
        totalDiscount += amount;
      }
    }

    return {
      totalDiscount,
      appliedDiscounts
    };
  }
}
```

### Setting It Up

```typescript
// discounts/setupDiscounts.ts

export function createDiscountCalculator(
  couponRepo: CouponRepository,
  userRepo: UserRepository,
  config: AppConfig
): DiscountCalculator {
  const calculator = new DiscountCalculator();

  // Register all discount strategies
  calculator.registerStrategy(new CouponDiscount(couponRepo));
  calculator.registerStrategy(new FirstTimeCustomerDiscount(userRepo));
  calculator.registerStrategy(new Buy2Get1FreeDiscount());
  calculator.registerStrategy(new FestivalDiscount(config.festivalDates));

  return calculator;
}
```

### Adding New Discounts Now

**Monday:** "Add weekend discount"

```typescript
// discounts/strategies/weekendDiscount.ts

export class WeekendDiscount implements DiscountStrategy {
  readonly name = 'Weekend Special';

  async isApplicable(context: DiscountContext): Promise<boolean> {
    const day = context.currentDate.getDay();
    return day === 0 || day === 6; // Sunday or Saturday
  }

  async calculate(context: DiscountContext): Promise<number> {
    return 50;
  }
}

// Just add one line to setup:
calculator.registerStrategy(new WeekendDiscount());
```

**No existing code was modified.** The `DiscountCalculator` class never changes. Each discount strategy is isolated and testable.

### The Visualization

```
BEFORE (Closed for Extension):
══════════════════════════════

┌─────────────────────────────────────────────────┐
│              DiscountCalculator                  │
│                                                  │
│  if (coupon) { ... }                            │
│  if (firstTimeCustomer) { ... }                 │
│  if (buy2Get1) { ... }                          │
│  if (festival) { ... }                          │
│  if (weekend) { ... }       ◄── Must modify     │
│  if (newDiscount) { ... }   ◄── this class     │
│                                for every new    │
│                                discount type    │
└─────────────────────────────────────────────────┘


AFTER (Open for Extension, Closed for Modification):
═══════════════════════════════════════════════════

┌─────────────────────────────────────────────────┐
│              DiscountCalculator                  │
│                                                  │
│  for (strategy of strategies) {                 │
│    if (strategy.isApplicable()) {              │
│      discount += strategy.calculate();          │
│    }                                            │
│  }                                              │
│                                                  │
│  ✓ NEVER CHANGES                                │
└─────────────────────────────────────────────────┘
          │
          │ strategies[]
          ▼
┌──────────────┐ ┌───────────────┐ ┌─────────────┐
│   Coupon     │ │  First-Time   │ │  Buy2Get1   │
│  Discount    │ │   Customer    │ │   Free      │
└──────────────┘ └───────────────┘ └─────────────┘
┌──────────────┐ ┌───────────────┐ ┌─────────────┐
│  Festival    │ │   Weekend     │ │  NEW TYPE   │
│  Discount    │ │   Discount    │ │  (just add) │
└──────────────┘ └───────────────┘ └─────────────┘
```

---

# Part 3: Liskov Substitution Principle

## Chapter 7: The Payment Predicament

### Week 5 at ShopEasy

ShopEasy supports Razorpay for payments. Now they want to add:
- PayTM
- UPI direct
- Cash on Delivery

Raj creates a base class:

```typescript
// WRONG APPROACH

class PaymentProcessor {
  async processPayment(amount: number, customerId: string): Promise<PaymentResult> {
    // Process online payment
    const result = await this.chargeCard(amount, customerId);
    return result;
  }

  async refund(transactionId: string, amount: number): Promise<RefundResult> {
    return await this.processRefund(transactionId, amount);
  }
}
```

Then he extends it:

```typescript
class CashOnDeliveryProcessor extends PaymentProcessor {
  async processPayment(amount: number, customerId: string): Promise<PaymentResult> {
    // COD doesn't actually charge anything!
    // We just mark the order as "payment pending"
    throw new Error('COD does not process payments upfront');
  }

  async refund(transactionId: string, amount: number): Promise<RefundResult> {
    // Can't refund what was never charged
    throw new Error('Cannot refund COD - payment was never made');
  }
}
```

### The Problem

```typescript
// This code breaks!

async function handleCheckout(processor: PaymentProcessor, amount: number, customerId: string) {
  // This expects ALL payment processors to work the same way
  const result = await processor.processPayment(amount, customerId);

  if (!result.success) {
    throw new Error('Payment failed');
  }

  return result.transactionId;
}

// Works fine
handleCheckout(new RazorpayProcessor(), 1000, 'cust_123');

// CRASHES!
handleCheckout(new CashOnDeliveryProcessor(), 1000, 'cust_123');
```

The code **assumes** it can substitute any `PaymentProcessor`, but `CashOnDeliveryProcessor` doesn't actually process payments - it throws errors instead.

---

## Chapter 8: Liskov Substitution Principle (LSP) - The Third Lesson

### The Rule

> "If S is a subtype of T, then objects of type T can be replaced with objects of type S without breaking the program."

### In Simple Terms

> **Arjun:** "If your code works with a parent class, it should work with ANY child class without surprises. If a child class throws errors where the parent doesn't, or behaves completely differently, you've violated LSP."

### The Fix: Design Better Abstractions

The problem is that `CashOnDelivery` isn't really a "payment processor" - it's a different concept entirely.

```typescript
// Better design: separate concepts

// What ALL payment methods have in common
interface PaymentMethod {
  readonly name: string;
  readonly type: 'instant' | 'deferred';

  initiatePayment(order: Order): Promise<PaymentInitiation>;
  getStatus(orderId: string): Promise<PaymentStatus>;
}

// For payments that charge immediately
interface InstantPaymentMethod extends PaymentMethod {
  readonly type: 'instant';
  refund(transactionId: string, amount: number): Promise<RefundResult>;
}

// For payments that happen later
interface DeferredPaymentMethod extends PaymentMethod {
  readonly type: 'deferred';
  confirmReceived(orderId: string): Promise<void>;
  markFailed(orderId: string, reason: string): Promise<void>;
}
```

Now the implementations make sense:

```typescript
// Razorpay is an instant payment
class RazorpayPayment implements InstantPaymentMethod {
  readonly name = 'Razorpay';
  readonly type = 'instant' as const;

  async initiatePayment(order: Order): Promise<PaymentInitiation> {
    const result = await razorpay.createPayment({
      amount: order.total,
      currency: 'INR',
      orderId: order.id
    });

    return {
      success: result.status === 'captured',
      transactionId: result.id,
      status: result.status === 'captured' ? 'completed' : 'failed'
    };
  }

  async getStatus(orderId: string): Promise<PaymentStatus> {
    const payment = await razorpay.getPaymentByOrderId(orderId);
    return { status: payment.status, transactionId: payment.id };
  }

  async refund(transactionId: string, amount: number): Promise<RefundResult> {
    return await razorpay.refund(transactionId, amount);
  }
}
```

```typescript
// COD is a deferred payment - DIFFERENT interface, DIFFERENT behavior
class CashOnDeliveryPayment implements DeferredPaymentMethod {
  readonly name = 'Cash on Delivery';
  readonly type = 'deferred' as const;

  async initiatePayment(order: Order): Promise<PaymentInitiation> {
    // COD is always "initiated" successfully - payment happens at delivery
    return {
      success: true,
      transactionId: `COD_${order.id}`,
      status: 'pending_delivery'
    };
  }

  async getStatus(orderId: string): Promise<PaymentStatus> {
    const order = await orderRepository.findById(orderId);
    return {
      status: order.deliveryStatus === 'delivered' ? 'completed' : 'pending',
      transactionId: `COD_${orderId}`
    };
  }

  async confirmReceived(orderId: string): Promise<void> {
    await orderRepository.updatePaymentStatus(orderId, 'completed');
  }

  async markFailed(orderId: string, reason: string): Promise<void> {
    await orderRepository.updatePaymentStatus(orderId, 'failed', reason);
  }
}
```

### Using the Correct Type

```typescript
// checkout/paymentHandler.ts

class PaymentHandler {
  async handlePayment(order: Order, method: PaymentMethod): Promise<PaymentInitiation> {
    // This works for ALL payment methods
    const initiation = await method.initiatePayment(order);

    if (method.type === 'instant') {
      // Instant payments complete checkout immediately
      if (initiation.success) {
        await this.completeOrder(order);
      }
    } else {
      // Deferred payments wait for delivery
      await this.markOrderPendingPayment(order);
    }

    return initiation;
  }

  async handleRefund(method: PaymentMethod, transactionId: string, amount: number): Promise<RefundResult> {
    // Only instant payments can be refunded
    if (method.type !== 'instant') {
      throw new InvalidOperationError('This payment method does not support refunds');
    }

    // TypeScript now knows this is InstantPaymentMethod
    return await (method as InstantPaymentMethod).refund(transactionId, amount);
  }
}
```

### The Key Insight

> **Raj:** "So the problem was that I tried to make COD pretend to be something it's not?"

> **Arjun:** "Exactly. LSP says: don't force things into hierarchies where they don't fit. If a 'child' can't do what the 'parent' promises, they shouldn't have that relationship. Find the right abstraction."

### Common LSP Violations

| Violation | Example |
|-----------|---------|
| Child throws where parent doesn't | `CashOnDeliveryProcessor.refund()` throws but `PaymentProcessor.refund()` doesn't |
| Child ignores parent's parameters | A method that takes parameters but ignores them |
| Child returns different types | Parent returns `number`, child returns `null` |
| Child has different preconditions | Parent works with any input, child requires specific format |

---

# Part 4: Interface Segregation Principle

## Chapter 9: The Interface Explosion

### Week 7 at ShopEasy

Raj is building a reporting system. He creates one big interface:

```typescript
// WRONG APPROACH

interface ReportGenerator {
  generateSalesReport(): Promise<SalesReport>;
  generateInventoryReport(): Promise<InventoryReport>;
  generateUserReport(): Promise<UserReport>;
  generateFinancialReport(): Promise<FinancialReport>;
  exportToPDF(report: Report): Promise<Buffer>;
  exportToExcel(report: Report): Promise<Buffer>;
  exportToCSV(report: Report): Promise<Buffer>;
  scheduleReport(type: string, cron: string): Promise<void>;
  emailReport(report: Report, recipients: string[]): Promise<void>;
}
```

Now different parts of the system need to implement this:

```typescript
// Sales team only needs sales reports
class SalesReporter implements ReportGenerator {
  async generateSalesReport() { /* actual implementation */ }
  async generateInventoryReport() { throw new Error('Not supported'); }
  async generateUserReport() { throw new Error('Not supported'); }
  async generateFinancialReport() { throw new Error('Not supported'); }
  async exportToPDF() { /* implementation */ }
  async exportToExcel() { throw new Error('Not supported'); }
  async exportToCSV() { throw new Error('Not supported'); }
  async scheduleReport() { throw new Error('Not supported'); }
  async emailReport() { throw new Error('Not supported'); }
}
```

This is terrible. `SalesReporter` is forced to "implement" methods it doesn't support.

---

## Chapter 10: Interface Segregation Principle (ISP) - The Fourth Lesson

### The Rule

> "Clients should not be forced to depend on interfaces they do not use."

### In Simple Terms

> **Arjun:** "Don't create fat interfaces. Split them into smaller, focused ones."

### The Fix: Split the Interface

```typescript
// Each interface has ONE cohesive purpose

interface SalesReportGenerator {
  generateSalesReport(): Promise<SalesReport>;
}

interface InventoryReportGenerator {
  generateInventoryReport(): Promise<InventoryReport>;
}

interface UserReportGenerator {
  generateUserReport(): Promise<UserReport>;
}

interface FinancialReportGenerator {
  generateFinancialReport(): Promise<FinancialReport>;
}

interface PDFExporter {
  exportToPDF(report: Report): Promise<Buffer>;
}

interface ExcelExporter {
  exportToExcel(report: Report): Promise<Buffer>;
}

interface ReportScheduler {
  scheduleReport(type: string, cron: string): Promise<void>;
}

interface ReportEmailer {
  emailReport(report: Report, recipients: string[]): Promise<void>;
}
```

Now classes implement ONLY what they need:

```typescript
// Sales reporter only implements what it needs
class SalesReporter implements SalesReportGenerator, PDFExporter {
  async generateSalesReport(): Promise<SalesReport> {
    const data = await this.fetchSalesData();
    return this.formatReport(data);
  }

  async exportToPDF(report: Report): Promise<Buffer> {
    return this.pdfService.generate(report);
  }
}

// Full-featured reporter implements multiple interfaces
class FullReporter implements
  SalesReportGenerator,
  InventoryReportGenerator,
  PDFExporter,
  ExcelExporter,
  ReportScheduler {
  // Implements all these methods...
}
```

### The Benefits

```typescript
// Functions can ask for EXACTLY what they need

async function generateMonthlySalesEmail(
  generator: SalesReportGenerator,  // Only needs this
  exporter: PDFExporter,             // And this
  emailer: ReportEmailer             // And this
) {
  const report = await generator.generateSalesReport();
  const pdf = await exporter.exportToPDF(report);
  await emailer.emailReport(report, ['cfo@shopeasy.com']);
}

// This function works with ANY class that implements these 3 interfaces
// It doesn't care about inventory reports, Excel export, or scheduling
```

### Real-World Analogy

> **Arjun:** "Think of a restaurant. A customer should only see the menu, not the kitchen operations manual. A chef should only see recipes, not accounting spreadsheets. Each role has an interface appropriate to their needs."

```
Fat Interface (Bad):
══════════════════

┌────────────────────────────────────────┐
│           RestaurantOperations          │
│                                         │
│  viewMenu()                            │
│  placeOrder()                          │
│  cookDish()                            │
│  cleanKitchen()                        │
│  calculateRevenue()                    │
│  manageSalaries()                      │
│  orderSupplies()                       │
│  handleComplaints()                    │
└────────────────────────────────────────┘

Customer must implement calculateRevenue()?
Chef must implement handleComplaints()?

Segregated Interfaces (Good):
═════════════════════════════

┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ CustomerActions │  │   ChefActions   │  │  ManagerActions │
│                 │  │                 │  │                 │
│ viewMenu()      │  │ cookDish()      │  │ calculateRev()  │
│ placeOrder()    │  │ prepIngredients │  │ manageSalaries()│
│ makePayment()   │  │ cleanStation()  │  │ orderSupplies() │
└─────────────────┘  └─────────────────┘  └─────────────────┘

Each role implements ONLY what's relevant to them.
```

---

# Part 5: Dependency Inversion Principle

## Chapter 11: The Tight Coupling Trap

### Week 9 at ShopEasy

Raj's `CheckoutService` directly creates its dependencies:

```typescript
// WRONG APPROACH

class CheckoutService {
  private cartValidator = new CartValidator();
  private razorpay = new RazorpayClient('sk_live_123');
  private emailService = new SendGridEmailService('sg_api_key');
  private smsService = new TwilioSMSService('twilio_sid', 'twilio_token');

  async checkout(request: CheckoutRequest) {
    this.cartValidator.validate(request.cartItems);
    await this.razorpay.charge(request.amount);
    await this.emailService.send(/* ... */);
    await this.smsService.send(/* ... */);
  }
}
```

### The Problems

1. **Testing is hard** - Can't test without calling real Razorpay, SendGrid, Twilio
2. **Changing services is painful** - Want to switch from SendGrid to AWS SES? Modify `CheckoutService`
3. **Different environments** - Can't use different services in dev vs production

> **Arjun:** "Your high-level business logic (`CheckoutService`) depends directly on low-level details (Razorpay, SendGrid, Twilio). If any of those change, your business logic must change. That's backwards."

---

## Chapter 12: Dependency Inversion Principle (DIP) - The Fifth Lesson

### The Rule

> "High-level modules should not depend on low-level modules. Both should depend on abstractions."

### In Simple Terms

> **Arjun:** "Your business logic should depend on interfaces (abstractions), not concrete implementations. The implementations should be 'injected' from outside."

### The Fix: Depend on Abstractions

First, define what you NEED (not HOW it's done):

```typescript
// Define abstractions (interfaces)

interface PaymentGateway {
  charge(amount: number, customerId: string): Promise<ChargeResult>;
  refund(transactionId: string, amount: number): Promise<RefundResult>;
}

interface EmailService {
  send(to: string, subject: string, body: string): Promise<void>;
}

interface SMSService {
  send(to: string, message: string): Promise<void>;
}
```

Now `CheckoutService` depends on abstractions:

```typescript
class CheckoutService {
  constructor(
    private paymentGateway: PaymentGateway,      // Abstraction!
    private emailService: EmailService,           // Abstraction!
    private smsService: SMSService                // Abstraction!
  ) {}

  async checkout(request: CheckoutRequest) {
    // Business logic doesn't know or care which implementations are used
    await this.paymentGateway.charge(request.amount, request.customerId);
    await this.emailService.send(/* ... */);
    await this.smsService.send(/* ... */);
  }
}
```

Implementations implement the interfaces:

```typescript
// Razorpay implements PaymentGateway
class RazorpayGateway implements PaymentGateway {
  constructor(private apiKey: string) {}

  async charge(amount: number, customerId: string): Promise<ChargeResult> {
    const result = await razorpay.payments.create({
      amount: amount * 100, // Razorpay uses paise
      currency: 'INR',
      customer_id: customerId
    });
    return { success: result.status === 'captured', transactionId: result.id };
  }

  async refund(transactionId: string, amount: number): Promise<RefundResult> {
    // Razorpay-specific implementation
  }
}

// PayTM implements PaymentGateway
class PayTMGateway implements PaymentGateway {
  constructor(private merchantId: string, private merchantKey: string) {}

  async charge(amount: number, customerId: string): Promise<ChargeResult> {
    // PayTM-specific implementation
  }

  async refund(transactionId: string, amount: number): Promise<RefundResult> {
    // PayTM-specific implementation
  }
}
```

### Wiring It Together (Dependency Injection)

```typescript
// production.ts - Production configuration

const paymentGateway = new RazorpayGateway(process.env.RAZORPAY_KEY!);
const emailService = new SendGridEmailService(process.env.SENDGRID_KEY!);
const smsService = new TwilioSMSService(process.env.TWILIO_SID!, process.env.TWILIO_TOKEN!);

const checkoutService = new CheckoutService(paymentGateway, emailService, smsService);
```

```typescript
// test.ts - Test configuration

const mockPaymentGateway: PaymentGateway = {
  charge: jest.fn().mockResolvedValue({ success: true, transactionId: 'test_123' }),
  refund: jest.fn().mockResolvedValue({ success: true })
};

const mockEmailService: EmailService = {
  send: jest.fn().mockResolvedValue(undefined)
};

const mockSMSService: SMSService = {
  send: jest.fn().mockResolvedValue(undefined)
};

const checkoutService = new CheckoutService(mockPaymentGateway, mockEmailService, mockSMSService);

// Now you can test WITHOUT hitting real APIs!
test('checkout should process payment', async () => {
  await checkoutService.checkout({ amount: 1000, customerId: 'cust_123' });

  expect(mockPaymentGateway.charge).toHaveBeenCalledWith(1000, 'cust_123');
  expect(mockEmailService.send).toHaveBeenCalled();
});
```

### The Visualization

```
BEFORE (High-level depends on Low-level):
═════════════════════════════════════════

┌─────────────────────────────────────────────────────────────┐
│                    CheckoutService                           │
│                   (High-level Policy)                        │
│                                                              │
│    new RazorpayClient()                                      │
│    new SendGridService()    ◄── Direct dependencies on      │
│    new TwilioService()          concrete implementations     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
         │                │                │
         ▼                ▼                ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   Razorpay   │  │   SendGrid   │  │    Twilio    │
│   (Detail)   │  │   (Detail)   │  │   (Detail)   │
└──────────────┘  └──────────────┘  └──────────────┘

Problems:
- Can't test without real services
- Can't swap implementations
- High-level logic knows low-level details


AFTER (Both depend on Abstractions):
═══════════════════════════════════

┌─────────────────────────────────────────────────────────────┐
│                    CheckoutService                           │
│                   (High-level Policy)                        │
│                                                              │
│    PaymentGateway       (interface)                          │
│    EmailService         (interface)  ◄── Depends only on    │
│    SMSService           (interface)      abstractions        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
         │                │                │
         ▼                ▼                ▼
┌──────────────────────────────────────────────────────────────┐
│                     Abstractions Layer                        │
│  ┌────────────────┐ ┌────────────────┐ ┌─────────────────┐  │
│  │ PaymentGateway │ │  EmailService  │ │   SMSService    │  │
│  │   interface    │ │   interface    │ │   interface     │  │
│  └────────────────┘ └────────────────┘ └─────────────────┘  │
└──────────────────────────────────────────────────────────────┘
         ▲                ▲                ▲
         │                │                │
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   Razorpay   │  │   SendGrid   │  │    Twilio    │
│   Gateway    │  │   Service    │  │   Service    │
│  (implements)│  │  (implements)│  │  (implements)│
└──────────────┘  └──────────────┘  └──────────────┘
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│    PayTM     │  │     AWS      │  │     Mock     │
│   Gateway    │  │     SES      │  │   Service    │
│  (implements)│  │  (implements)│  │  (for tests) │
└──────────────┘  └──────────────┘  └──────────────┘

Benefits:
- Easy to test (inject mocks)
- Easy to swap (change one line in config)
- High-level doesn't know low-level details
```

---

# Part 6: Putting It All Together

## Chapter 13: Raj's Transformation

### Month 3 at ShopEasy

Raj looks at his original 150-line `checkout()` function. He rewrites it:

```
BEFORE:
- 1 function, 150+ lines
- 15+ responsibilities
- Impossible to test
- Every change is risky
- Bug hunting takes hours

AFTER:
- 15+ focused classes
- Each class: 20-50 lines
- Each has ONE job
- Easy to test individually
- Changes are isolated
- Bugs are easy to find
```

### The SOLID Summary

| Principle | One-Line Rule | Raj's Learning |
|-----------|---------------|----------------|
| **S**ingle Responsibility | One class = One job | Split the god function |
| **O**pen-Closed | Add new features without changing old code | Use strategy pattern for discounts |
| **L**iskov Substitution | Subclasses must be substitutable | Don't force COD to act like card payments |
| **I**nterface Segregation | Don't force clients to implement unused methods | Split fat interfaces |
| **D**ependency Inversion | Depend on abstractions, not concretes | Inject dependencies |

---

## Chapter 14: The Code Review

### Month 4 at ShopEasy

A new intern, Priya, joins the team. Raj is asked to review her code.

She writes:

```typescript
async function processOrder(orderId: string) {
  const order = await db.orders.findById(orderId);
  const user = await db.users.findById(order.userId);

  // Send invoice
  const invoiceHtml = generateInvoiceHtml(order);
  await sendEmail(user.email, 'Invoice', invoiceHtml);

  // Update inventory
  for (const item of order.items) {
    await db.inventory.decrement(item.productId, item.quantity);
  }

  // Notify warehouse
  await sendToWarehouse(order);

  // Update analytics
  await analytics.track('order_processed', { orderId, total: order.total });
}
```

Raj smiles. He's been here before.

He writes in the review:

> "This works, but let's think about Single Responsibility. This function has 4 jobs:
> 1. Send invoice
> 2. Update inventory
> 3. Notify warehouse
> 4. Track analytics
>
> What happens when marketing wants to change the invoice template? They modify this file. What if warehouse integration changes? Same file.
>
> Let's create: `InvoiceService`, `InventoryService`, `WarehouseNotifier`, `AnalyticsService`. Then `OrderProcessor` just orchestrates them.
>
> Also, consider: What if warehouse notification fails? Should that prevent the invoice from sending? Maybe these should run independently?"

Priya learns. The cycle continues.

---

## Epilogue: Signs of Growth

Raj notices he's changed:

- [ ] ✅ Before writing code, he asks "What are the responsibilities here?"
- [ ] ✅ He draws diagrams before implementing complex features
- [ ] ✅ He writes tests because now his code IS testable
- [ ] ✅ He uses interfaces to define contracts between modules
- [ ] ✅ He thinks about "what if this changes?" before hardcoding
- [ ] ✅ He reviews others' code with empathy and actionable feedback

He's no longer just a coder. He's becoming an engineer.

---

# Appendix: Quick Reference

## SOLID At A Glance

```
S - Single Responsibility
    └── "A class should have only one reason to change"
    └── Split big classes/functions into focused ones

O - Open/Closed
    └── "Open for extension, closed for modification"
    └── Add new behavior without changing existing code

L - Liskov Substitution
    └── "Subtypes must be substitutable for their base types"
    └── If it looks like a duck but can't quack, it's not a duck

I - Interface Segregation
    └── "No client should depend on methods it doesn't use"
    └── Split fat interfaces into smaller, focused ones

D - Dependency Inversion
    └── "Depend on abstractions, not concretions"
    └── Inject dependencies, don't create them
```

## Code Smells That Violate SOLID

| Smell | Likely Violation |
|-------|------------------|
| God class (does everything) | S - Single Responsibility |
| Lots of if/else for types | O - Open/Closed |
| Child class throws "Not implemented" | L - Liskov Substitution |
| Implementing unused interface methods | I - Interface Segregation |
| `new ConcreteClass()` in business logic | D - Dependency Inversion |

## Questions to Ask Yourself

Before writing code:
1. "What is the ONE thing this class/function does?"
2. "If requirements change, how much code will I need to modify?"
3. "Can I test this without external services?"
4. "Would a new team member understand this in 5 minutes?"

---

*To be continued in Part 2: Design Patterns - When Raj learns Factory, Observer, and Strategy patterns...*
