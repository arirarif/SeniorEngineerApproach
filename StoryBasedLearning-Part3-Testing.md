# The Journey of Raj: Part 3 - Testing

*Continuing Raj's journey from Junior to Senior Developer*

---

## Previously...

Raj has learned SOLID principles and Design Patterns. His code is clean, organized, and follows best practices. But one Friday evening, everything changes...

---

# Prologue: The Friday Night Disaster

## Month 8 at ShopEasy - 11:47 PM

Raj's phone buzzes. It's his manager Arjun.

> **Arjun:** "Production is down. Customers can't checkout. Get online NOW."

Raj rushes to his laptop. The error logs show:

```
TypeError: Cannot read property 'price' of undefined
  at PriceCalculator.calculateSubtotal (priceCalculator.ts:45)
  at CheckoutService.checkout (checkoutService.ts:78)
```

**What happened?**

Earlier that day, Raj had pushed a "small fix" to the discount calculator. He didn't realize it would break the price calculator when a coupon was invalid.

```typescript
// Raj's "small fix" from earlier
async calculateDiscount(couponCode: string): Promise<DiscountResult> {
  const coupon = await this.couponRepository.findByCode(couponCode);

  // Raj added this check
  if (!coupon || coupon.expiresAt < new Date()) {
    return null;  // ← THIS BREAKS THINGS! Previously returned { amount: 0 }
  }

  // ... rest of the code
}
```

The checkout service expected `DiscountResult`, but got `null`. Everything crashed.

**3 hours later**, Raj fixes the bug. But the damage is done:
- 847 failed checkout attempts
- ₹12 lakhs in lost revenue
- Angry customers on Twitter
- A very unhappy CEO

## Monday Morning - The Postmortem

> **Arjun:** "Raj, your code change was 5 lines. How did it break the entire checkout flow?"

> **Raj:** "I... I tested it manually. It worked on my machine."

> **Arjun:** "Manual testing isn't enough. One person can't think of every scenario. We need **automated tests** - code that tests our code."

> **Raj:** "But writing tests takes time. It slows down development."

> **Arjun:** "You know what slows down development? 3 AM production fixes. Customer complaints. Regression bugs. Tests aren't a luxury - they're insurance."

---

# Part 1: Unit Testing Fundamentals

*"Testing individual pieces in isolation"*

---

## Chapter 1: What is a Unit Test?

> **Arjun:** "A unit test checks ONE small piece of code - a function, a method, a class - in complete isolation from everything else."

### Characteristics of a Good Unit Test

| Property | Description |
|----------|-------------|
| **Fast** | Runs in milliseconds |
| **Isolated** | Doesn't depend on database, network, file system |
| **Repeatable** | Same result every time |
| **Self-checking** | Pass/fail automatically, no manual inspection |
| **Timely** | Written close to the time of the code |

### The AAA Pattern

Every unit test follows three steps:

```typescript
test('should calculate discount correctly', () => {
  // ARRANGE - Set up the test data
  const calculator = new DiscountCalculator();
  const subtotal = 1000;
  const discountPercent = 10;

  // ACT - Execute the code being tested
  const result = calculator.calculate(subtotal, discountPercent);

  // ASSERT - Verify the result
  expect(result).toBe(100);
});
```

---

## Chapter 2: Setting Up Jest

Raj sets up Jest in the ShopEasy project:

```bash
npm install --save-dev jest ts-jest @types/jest
```

```javascript
// jest.config.js
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  roots: ['<rootDir>/src'],
  testMatch: ['**/*.test.ts'],
  collectCoverageFrom: [
    'src/**/*.ts',
    '!src/**/*.d.ts',
    '!src/**/index.ts'
  ]
};
```

```json
// package.json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  }
}
```

---

## Chapter 3: Writing Your First Unit Tests

### The PriceCalculator

Let's test the code that broke production:

```typescript
// src/calculators/PriceCalculator.ts

export class PriceCalculator {
  calculateSubtotal(items: CartItem[]): number {
    if (!items || items.length === 0) {
      return 0;
    }

    return items.reduce((sum, item) => {
      return sum + (item.price * item.quantity);
    }, 0);
  }

  calculateTax(amount: number, taxRate: number = 0.18): number {
    if (amount < 0) {
      throw new Error('Amount cannot be negative');
    }
    return Math.round(amount * taxRate * 100) / 100;
  }

  calculateTotal(subtotal: number, discount: number, tax: number, shipping: number): number {
    const total = subtotal - discount + tax + shipping;
    return Math.max(0, total); // Total can't be negative
  }
}
```

### The Test File

```typescript
// src/calculators/PriceCalculator.test.ts

import { PriceCalculator } from './PriceCalculator';

describe('PriceCalculator', () => {
  let calculator: PriceCalculator;

  // Runs before each test
  beforeEach(() => {
    calculator = new PriceCalculator();
  });

  describe('calculateSubtotal', () => {
    test('should return 0 for empty cart', () => {
      // Arrange
      const items: CartItem[] = [];

      // Act
      const result = calculator.calculateSubtotal(items);

      // Assert
      expect(result).toBe(0);
    });

    test('should return 0 for null/undefined items', () => {
      expect(calculator.calculateSubtotal(null as any)).toBe(0);
      expect(calculator.calculateSubtotal(undefined as any)).toBe(0);
    });

    test('should calculate subtotal for single item', () => {
      const items: CartItem[] = [
        { productId: 'p1', name: 'Laptop', price: 50000, quantity: 1 }
      ];

      const result = calculator.calculateSubtotal(items);

      expect(result).toBe(50000);
    });

    test('should calculate subtotal for multiple items', () => {
      const items: CartItem[] = [
        { productId: 'p1', name: 'Laptop', price: 50000, quantity: 1 },
        { productId: 'p2', name: 'Mouse', price: 500, quantity: 2 },
        { productId: 'p3', name: 'Keyboard', price: 1500, quantity: 1 }
      ];

      const result = calculator.calculateSubtotal(items);

      // 50000 + (500 * 2) + 1500 = 53000
      expect(result).toBe(53000);
    });

    test('should handle items with quantity > 1', () => {
      const items: CartItem[] = [
        { productId: 'p1', name: 'Book', price: 299, quantity: 5 }
      ];

      const result = calculator.calculateSubtotal(items);

      expect(result).toBe(1495);
    });

    test('should handle decimal prices', () => {
      const items: CartItem[] = [
        { productId: 'p1', name: 'Item', price: 99.99, quantity: 3 }
      ];

      const result = calculator.calculateSubtotal(items);

      expect(result).toBeCloseTo(299.97, 2);
    });
  });

  describe('calculateTax', () => {
    test('should calculate 18% tax by default', () => {
      const result = calculator.calculateTax(1000);

      expect(result).toBe(180);
    });

    test('should calculate custom tax rate', () => {
      const result = calculator.calculateTax(1000, 0.05);

      expect(result).toBe(50);
    });

    test('should return 0 for zero amount', () => {
      const result = calculator.calculateTax(0);

      expect(result).toBe(0);
    });

    test('should round to 2 decimal places', () => {
      // 333 * 0.18 = 59.94
      const result = calculator.calculateTax(333);

      expect(result).toBe(59.94);
    });

    test('should throw error for negative amount', () => {
      expect(() => calculator.calculateTax(-100)).toThrow('Amount cannot be negative');
    });
  });

  describe('calculateTotal', () => {
    test('should calculate total correctly', () => {
      const result = calculator.calculateTotal(1000, 100, 162, 50);

      // 1000 - 100 + 162 + 50 = 1112
      expect(result).toBe(1112);
    });

    test('should return 0 when discount exceeds subtotal', () => {
      const result = calculator.calculateTotal(100, 200, 0, 0);

      // Would be -100, but minimum is 0
      expect(result).toBe(0);
    });

    test('should handle zero discount', () => {
      const result = calculator.calculateTotal(1000, 0, 180, 50);

      expect(result).toBe(1230);
    });

    test('should handle free shipping', () => {
      const result = calculator.calculateTotal(1000, 100, 162, 0);

      expect(result).toBe(1062);
    });
  });
});
```

### Running the Tests

```bash
npm test

# Output:
 PASS  src/calculators/PriceCalculator.test.ts
  PriceCalculator
    calculateSubtotal
      ✓ should return 0 for empty cart (2 ms)
      ✓ should return 0 for null/undefined items (1 ms)
      ✓ should calculate subtotal for single item
      ✓ should calculate subtotal for multiple items (1 ms)
      ✓ should handle items with quantity > 1
      ✓ should handle decimal prices (1 ms)
    calculateTax
      ✓ should calculate 18% tax by default
      ✓ should calculate custom tax rate
      ✓ should return 0 for zero amount
      ✓ should round to 2 decimal places (1 ms)
      ✓ should throw error for negative amount
    calculateTotal
      ✓ should calculate total correctly
      ✓ should return 0 when discount exceeds subtotal
      ✓ should handle zero discount
      ✓ should handle free shipping (1 ms)

Test Suites: 1 passed, 1 total
Tests:       15 passed, 15 total
Time:        1.245 s
```

---

## Chapter 4: Test Naming and Organization

> **Arjun:** "Good test names explain WHAT is being tested and WHAT the expected behavior is. Someone reading the test name should understand the requirement."

### Bad Test Names

```typescript
// What does this even test?
test('test1', () => { ... });
test('discount', () => { ... });
test('it works', () => { ... });
```

### Good Test Names

```typescript
// Clear, descriptive names
test('should return 0 when cart is empty', () => { ... });
test('should apply 10% discount for premium members', () => { ... });
test('should throw error when payment amount is negative', () => { ... });
test('should send email notification when order is shipped', () => { ... });
```

### Organizing with describe()

```typescript
describe('DiscountCalculator', () => {
  describe('percentage discounts', () => {
    test('should apply 10% discount correctly', () => { ... });
    test('should apply 50% discount correctly', () => { ... });
    test('should cap discount at 100%', () => { ... });
  });

  describe('flat discounts', () => {
    test('should subtract flat amount from total', () => { ... });
    test('should not allow negative total after discount', () => { ... });
  });

  describe('coupon validation', () => {
    test('should reject expired coupons', () => { ... });
    test('should reject invalid coupon codes', () => { ... });
    test('should accept valid coupons', () => { ... });
  });
});
```

---

## Chapter 5: Testing Edge Cases

> **Arjun:** "Most bugs live at the edges - empty inputs, nulls, zeros, negative numbers, extremely large numbers, special characters. Always test these."

### The Edge Case Checklist

```typescript
describe('Edge Cases Checklist', () => {
  describe('Empty/Null/Undefined', () => {
    test('empty array', () => { ... });
    test('null input', () => { ... });
    test('undefined input', () => { ... });
    test('empty string', () => { ... });
  });

  describe('Boundaries', () => {
    test('zero value', () => { ... });
    test('negative value', () => { ... });
    test('maximum value', () => { ... });
    test('minimum value', () => { ... });
    test('just below threshold', () => { ... });
    test('exactly at threshold', () => { ... });
    test('just above threshold', () => { ... });
  });

  describe('Special Cases', () => {
    test('single item', () => { ... });
    test('very large number of items', () => { ... });
    test('duplicate items', () => { ... });
    test('special characters in input', () => { ... });
    test('unicode characters', () => { ... });
  });
});
```

### Real Example: Testing Shipping Calculator

```typescript
// src/calculators/ShippingCalculator.ts

export class ShippingCalculator {
  private readonly FREE_SHIPPING_THRESHOLD = 500;
  private readonly BASE_RATE = 50;
  private readonly EXPRESS_RATE = 150;
  private readonly WEIGHT_RATE = 10; // per kg

  calculate(subtotal: number, weightKg: number, isExpress: boolean): number {
    // Free shipping for orders above threshold
    if (subtotal >= this.FREE_SHIPPING_THRESHOLD && !isExpress) {
      return 0;
    }

    const baseRate = isExpress ? this.EXPRESS_RATE : this.BASE_RATE;
    const weightCharge = weightKg * this.WEIGHT_RATE;

    return baseRate + weightCharge;
  }
}
```

```typescript
// src/calculators/ShippingCalculator.test.ts

describe('ShippingCalculator', () => {
  let calculator: ShippingCalculator;

  beforeEach(() => {
    calculator = new ShippingCalculator();
  });

  describe('free shipping threshold', () => {
    test('should charge shipping when subtotal is below ₹500', () => {
      const result = calculator.calculate(499, 1, false);
      expect(result).toBeGreaterThan(0);
    });

    test('should provide free shipping when subtotal is exactly ₹500', () => {
      const result = calculator.calculate(500, 1, false);
      expect(result).toBe(0);
    });

    test('should provide free shipping when subtotal is above ₹500', () => {
      const result = calculator.calculate(501, 1, false);
      expect(result).toBe(0);
    });

    test('should still charge for express shipping above threshold', () => {
      const result = calculator.calculate(1000, 1, true);
      expect(result).toBeGreaterThan(0);
    });
  });

  describe('standard shipping', () => {
    test('should charge base rate of ₹50', () => {
      const result = calculator.calculate(100, 0, false);
      expect(result).toBe(50);
    });

    test('should add ₹10 per kg', () => {
      const result = calculator.calculate(100, 5, false);
      // 50 base + (5 kg * 10) = 100
      expect(result).toBe(100);
    });
  });

  describe('express shipping', () => {
    test('should charge express rate of ₹150', () => {
      const result = calculator.calculate(100, 0, true);
      expect(result).toBe(150);
    });

    test('should add weight charges to express rate', () => {
      const result = calculator.calculate(100, 3, true);
      // 150 express + (3 kg * 10) = 180
      expect(result).toBe(180);
    });
  });

  describe('edge cases', () => {
    test('should handle zero weight', () => {
      const result = calculator.calculate(100, 0, false);
      expect(result).toBe(50);
    });

    test('should handle zero subtotal', () => {
      const result = calculator.calculate(0, 1, false);
      expect(result).toBe(60); // 50 + 10
    });

    test('should handle very heavy items', () => {
      const result = calculator.calculate(100, 100, false);
      // 50 + (100 * 10) = 1050
      expect(result).toBe(1050);
    });

    test('should handle decimal weights', () => {
      const result = calculator.calculate(100, 2.5, false);
      // 50 + (2.5 * 10) = 75
      expect(result).toBe(75);
    });
  });
});
```

---

# Part 2: Mocking and Test Doubles

*"Isolating the code you're testing"*

---

## Chapter 6: The Dependency Problem

Raj tries to test the `DiscountCalculator`:

```typescript
// src/calculators/DiscountCalculator.ts

export class DiscountCalculator {
  constructor(private couponRepository: CouponRepository) {}

  async calculateDiscount(couponCode: string, subtotal: number): Promise<number> {
    const coupon = await this.couponRepository.findByCode(couponCode);

    if (!coupon) {
      return 0;
    }

    if (coupon.expiresAt < new Date()) {
      return 0;
    }

    if (coupon.minPurchase && subtotal < coupon.minPurchase) {
      return 0;
    }

    if (coupon.type === 'percentage') {
      return subtotal * (coupon.value / 100);
    } else {
      return Math.min(coupon.value, subtotal);
    }
  }
}
```

**Problem:** This class depends on `CouponRepository`, which talks to the database!

```typescript
// This won't work - it needs a real database!
test('should calculate percentage discount', async () => {
  const repository = new CouponRepository(); // ← Needs database connection
  const calculator = new DiscountCalculator(repository);

  const result = await calculator.calculateDiscount('SAVE10', 1000);

  expect(result).toBe(100);
});
```

> **Arjun:** "Unit tests should be ISOLATED. They shouldn't need databases, APIs, or file systems. We use **mocks** to replace real dependencies with fake ones."

---

## Chapter 7: Types of Test Doubles

```
┌─────────────────────────────────────────────────────────────────────┐
│                        TEST DOUBLES                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  DUMMY                                                              │
│  ─────                                                              │
│  Objects passed around but never used.                              │
│  Just to fill parameter lists.                                      │
│                                                                      │
│  Example: new DiscountCalculator(dummyRepo) // repo never called    │
│                                                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  STUB                                                               │
│  ────                                                               │
│  Returns pre-configured responses.                                  │
│  Doesn't care how it's called, just returns fixed data.             │
│                                                                      │
│  Example: couponRepo.findByCode = () => ({ value: 10 })             │
│                                                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  MOCK                                                               │
│  ────                                                               │
│  Records how it was called.                                         │
│  Can verify it was called with correct arguments.                   │
│                                                                      │
│  Example: expect(emailService.send).toHaveBeenCalledWith(...)       │
│                                                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  SPY                                                                │
│  ───                                                                │
│  Wraps real object, records calls, but still executes real code.    │
│                                                                      │
│  Example: jest.spyOn(calculator, 'calculate')                       │
│                                                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  FAKE                                                               │
│  ────                                                               │
│  Working implementation, but simplified.                            │
│  In-memory database instead of real database.                       │
│                                                                      │
│  Example: class InMemoryCouponRepository implements CouponRepository│
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Chapter 8: Mocking with Jest

### Manual Mocks

```typescript
// src/calculators/DiscountCalculator.test.ts

describe('DiscountCalculator', () => {
  let calculator: DiscountCalculator;
  let mockCouponRepository: jest.Mocked<CouponRepository>;

  beforeEach(() => {
    // Create a mock with all methods as jest functions
    mockCouponRepository = {
      findByCode: jest.fn(),
      create: jest.fn(),
      markAsUsed: jest.fn(),
    } as jest.Mocked<CouponRepository>;

    calculator = new DiscountCalculator(mockCouponRepository);
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  describe('valid coupons', () => {
    test('should calculate percentage discount', async () => {
      // Arrange - Set up the mock to return a specific coupon
      mockCouponRepository.findByCode.mockResolvedValue({
        code: 'SAVE10',
        type: 'percentage',
        value: 10,
        expiresAt: new Date('2030-12-31'),
        minPurchase: 0
      });

      // Act
      const result = await calculator.calculateDiscount('SAVE10', 1000);

      // Assert
      expect(result).toBe(100);
      expect(mockCouponRepository.findByCode).toHaveBeenCalledWith('SAVE10');
      expect(mockCouponRepository.findByCode).toHaveBeenCalledTimes(1);
    });

    test('should calculate flat discount', async () => {
      mockCouponRepository.findByCode.mockResolvedValue({
        code: 'FLAT50',
        type: 'flat',
        value: 50,
        expiresAt: new Date('2030-12-31'),
        minPurchase: 0
      });

      const result = await calculator.calculateDiscount('FLAT50', 1000);

      expect(result).toBe(50);
    });

    test('should cap flat discount at subtotal', async () => {
      mockCouponRepository.findByCode.mockResolvedValue({
        code: 'FLAT500',
        type: 'flat',
        value: 500,
        expiresAt: new Date('2030-12-31'),
        minPurchase: 0
      });

      // Subtotal is only 200, so discount should be capped at 200
      const result = await calculator.calculateDiscount('FLAT500', 200);

      expect(result).toBe(200);
    });
  });

  describe('invalid coupons', () => {
    test('should return 0 for non-existent coupon', async () => {
      mockCouponRepository.findByCode.mockResolvedValue(null);

      const result = await calculator.calculateDiscount('INVALID', 1000);

      expect(result).toBe(0);
    });

    test('should return 0 for expired coupon', async () => {
      mockCouponRepository.findByCode.mockResolvedValue({
        code: 'EXPIRED',
        type: 'percentage',
        value: 10,
        expiresAt: new Date('2020-01-01'), // Already expired
        minPurchase: 0
      });

      const result = await calculator.calculateDiscount('EXPIRED', 1000);

      expect(result).toBe(0);
    });

    test('should return 0 when subtotal below minimum purchase', async () => {
      mockCouponRepository.findByCode.mockResolvedValue({
        code: 'MIN500',
        type: 'percentage',
        value: 10,
        expiresAt: new Date('2030-12-31'),
        minPurchase: 500
      });

      const result = await calculator.calculateDiscount('MIN500', 300);

      expect(result).toBe(0);
    });
  });

  describe('edge cases', () => {
    test('should handle 100% discount', async () => {
      mockCouponRepository.findByCode.mockResolvedValue({
        code: 'FREE',
        type: 'percentage',
        value: 100,
        expiresAt: new Date('2030-12-31'),
        minPurchase: 0
      });

      const result = await calculator.calculateDiscount('FREE', 1000);

      expect(result).toBe(1000);
    });

    test('should handle zero subtotal', async () => {
      mockCouponRepository.findByCode.mockResolvedValue({
        code: 'SAVE10',
        type: 'percentage',
        value: 10,
        expiresAt: new Date('2030-12-31'),
        minPurchase: 0
      });

      const result = await calculator.calculateDiscount('SAVE10', 0);

      expect(result).toBe(0);
    });

    test('should handle repository error', async () => {
      mockCouponRepository.findByCode.mockRejectedValue(new Error('Database error'));

      await expect(calculator.calculateDiscount('CODE', 1000))
        .rejects.toThrow('Database error');
    });
  });
});
```

---

## Chapter 9: Testing Async Code

### Testing Promises

```typescript
// Method 1: async/await (preferred)
test('should fetch coupon from repository', async () => {
  mockRepo.findByCode.mockResolvedValue(validCoupon);

  const result = await calculator.calculateDiscount('CODE', 1000);

  expect(result).toBe(100);
});

// Method 2: Return the promise
test('should fetch coupon from repository', () => {
  mockRepo.findByCode.mockResolvedValue(validCoupon);

  return calculator.calculateDiscount('CODE', 1000).then(result => {
    expect(result).toBe(100);
  });
});

// Method 3: Using resolves/rejects matchers
test('should reject for invalid input', async () => {
  await expect(calculator.calculateDiscount('', 1000))
    .rejects.toThrow('Coupon code is required');
});

test('should resolve with discount amount', async () => {
  mockRepo.findByCode.mockResolvedValue(validCoupon);

  await expect(calculator.calculateDiscount('CODE', 1000))
    .resolves.toBe(100);
});
```

### Testing Callbacks and Timers

```typescript
// Testing code with setTimeout
class RateLimiter {
  private lastCall: number = 0;
  private readonly minInterval: number;

  constructor(minIntervalMs: number) {
    this.minInterval = minIntervalMs;
  }

  async execute<T>(fn: () => Promise<T>): Promise<T> {
    const now = Date.now();
    const timeSinceLastCall = now - this.lastCall;

    if (timeSinceLastCall < this.minInterval) {
      await new Promise(resolve =>
        setTimeout(resolve, this.minInterval - timeSinceLastCall)
      );
    }

    this.lastCall = Date.now();
    return fn();
  }
}

// Testing with fake timers
describe('RateLimiter', () => {
  beforeEach(() => {
    jest.useFakeTimers();
  });

  afterEach(() => {
    jest.useRealTimers();
  });

  test('should delay execution when called too quickly', async () => {
    const rateLimiter = new RateLimiter(1000);
    const mockFn = jest.fn().mockResolvedValue('result');

    // First call - immediate
    const promise1 = rateLimiter.execute(mockFn);
    jest.advanceTimersByTime(0);
    await promise1;
    expect(mockFn).toHaveBeenCalledTimes(1);

    // Second call - should wait
    const promise2 = rateLimiter.execute(mockFn);

    // Fast-forward 500ms - still waiting
    jest.advanceTimersByTime(500);
    expect(mockFn).toHaveBeenCalledTimes(1);

    // Fast-forward another 500ms - now it should execute
    jest.advanceTimersByTime(500);
    await promise2;
    expect(mockFn).toHaveBeenCalledTimes(2);
  });
});
```

---

## Chapter 10: Testing Services with Multiple Dependencies

Let's test a more complex service:

```typescript
// src/services/OrderService.ts

export class OrderService {
  constructor(
    private orderRepository: OrderRepository,
    private inventoryService: InventoryService,
    private paymentService: PaymentService,
    private notificationService: NotificationService,
    private eventBus: EventBus
  ) {}

  async createOrder(orderData: CreateOrderData): Promise<Order> {
    // Validate inventory
    const inventoryCheck = await this.inventoryService.checkAvailability(orderData.items);
    if (!inventoryCheck.available) {
      throw new InsufficientInventoryError(inventoryCheck.unavailableItems);
    }

    // Create order
    const order = await this.orderRepository.create({
      ...orderData,
      status: 'pending',
      createdAt: new Date()
    });

    // Process payment
    try {
      await this.paymentService.charge(order.id, order.total);
      await this.orderRepository.updateStatus(order.id, 'paid');
    } catch (error) {
      await this.orderRepository.updateStatus(order.id, 'payment_failed');
      throw new PaymentFailedError(error.message);
    }

    // Reserve inventory
    await this.inventoryService.reserve(order.items);

    // Send notifications (don't fail order if this fails)
    this.notificationService.sendOrderConfirmation(order).catch(console.error);

    // Emit event
    await this.eventBus.emit('order.created', { order });

    return order;
  }
}
```

### The Test File

```typescript
// src/services/OrderService.test.ts

describe('OrderService', () => {
  let orderService: OrderService;
  let mockOrderRepository: jest.Mocked<OrderRepository>;
  let mockInventoryService: jest.Mocked<InventoryService>;
  let mockPaymentService: jest.Mocked<PaymentService>;
  let mockNotificationService: jest.Mocked<NotificationService>;
  let mockEventBus: jest.Mocked<EventBus>;

  const validOrderData: CreateOrderData = {
    userId: 'user_123',
    items: [
      { productId: 'prod_1', quantity: 2, price: 500 },
      { productId: 'prod_2', quantity: 1, price: 1000 }
    ],
    shippingAddress: {
      street: '123 Main St',
      city: 'Mumbai',
      pincode: '400001'
    },
    total: 2000
  };

  const mockOrder: Order = {
    id: 'order_123',
    ...validOrderData,
    status: 'pending',
    createdAt: new Date()
  };

  beforeEach(() => {
    // Create all mocks
    mockOrderRepository = {
      create: jest.fn(),
      updateStatus: jest.fn(),
      findById: jest.fn()
    } as jest.Mocked<OrderRepository>;

    mockInventoryService = {
      checkAvailability: jest.fn(),
      reserve: jest.fn(),
      release: jest.fn()
    } as jest.Mocked<InventoryService>;

    mockPaymentService = {
      charge: jest.fn(),
      refund: jest.fn()
    } as jest.Mocked<PaymentService>;

    mockNotificationService = {
      sendOrderConfirmation: jest.fn()
    } as jest.Mocked<NotificationService>;

    mockEventBus = {
      emit: jest.fn()
    } as jest.Mocked<EventBus>;

    // Create service with mocks
    orderService = new OrderService(
      mockOrderRepository,
      mockInventoryService,
      mockPaymentService,
      mockNotificationService,
      mockEventBus
    );

    // Default successful responses
    mockInventoryService.checkAvailability.mockResolvedValue({ available: true });
    mockOrderRepository.create.mockResolvedValue(mockOrder);
    mockPaymentService.charge.mockResolvedValue({ success: true, transactionId: 'txn_123' });
    mockInventoryService.reserve.mockResolvedValue(undefined);
    mockNotificationService.sendOrderConfirmation.mockResolvedValue(undefined);
    mockEventBus.emit.mockResolvedValue(undefined);
  });

  describe('successful order creation', () => {
    test('should create order with correct data', async () => {
      const result = await orderService.createOrder(validOrderData);

      expect(result).toEqual(mockOrder);
      expect(mockOrderRepository.create).toHaveBeenCalledWith(
        expect.objectContaining({
          userId: 'user_123',
          status: 'pending'
        })
      );
    });

    test('should check inventory before creating order', async () => {
      await orderService.createOrder(validOrderData);

      expect(mockInventoryService.checkAvailability).toHaveBeenCalledWith(validOrderData.items);
      expect(mockInventoryService.checkAvailability).toHaveBeenCalledBefore(
        mockOrderRepository.create
      );
    });

    test('should charge payment after creating order', async () => {
      await orderService.createOrder(validOrderData);

      expect(mockPaymentService.charge).toHaveBeenCalledWith('order_123', 2000);
    });

    test('should update order status to paid after successful payment', async () => {
      await orderService.createOrder(validOrderData);

      expect(mockOrderRepository.updateStatus).toHaveBeenCalledWith('order_123', 'paid');
    });

    test('should reserve inventory after payment', async () => {
      await orderService.createOrder(validOrderData);

      expect(mockInventoryService.reserve).toHaveBeenCalledWith(validOrderData.items);
    });

    test('should send notification', async () => {
      await orderService.createOrder(validOrderData);

      expect(mockNotificationService.sendOrderConfirmation).toHaveBeenCalledWith(mockOrder);
    });

    test('should emit order.created event', async () => {
      await orderService.createOrder(validOrderData);

      expect(mockEventBus.emit).toHaveBeenCalledWith('order.created', { order: mockOrder });
    });
  });

  describe('inventory failure', () => {
    test('should throw error when items are unavailable', async () => {
      mockInventoryService.checkAvailability.mockResolvedValue({
        available: false,
        unavailableItems: [{ productId: 'prod_1', requested: 2, available: 0 }]
      });

      await expect(orderService.createOrder(validOrderData))
        .rejects.toThrow(InsufficientInventoryError);
    });

    test('should not create order when inventory check fails', async () => {
      mockInventoryService.checkAvailability.mockResolvedValue({
        available: false,
        unavailableItems: []
      });

      await expect(orderService.createOrder(validOrderData)).rejects.toThrow();

      expect(mockOrderRepository.create).not.toHaveBeenCalled();
    });
  });

  describe('payment failure', () => {
    test('should throw PaymentFailedError when payment fails', async () => {
      mockPaymentService.charge.mockRejectedValue(new Error('Card declined'));

      await expect(orderService.createOrder(validOrderData))
        .rejects.toThrow(PaymentFailedError);
    });

    test('should update order status to payment_failed', async () => {
      mockPaymentService.charge.mockRejectedValue(new Error('Card declined'));

      await expect(orderService.createOrder(validOrderData)).rejects.toThrow();

      expect(mockOrderRepository.updateStatus).toHaveBeenCalledWith('order_123', 'payment_failed');
    });

    test('should not reserve inventory when payment fails', async () => {
      mockPaymentService.charge.mockRejectedValue(new Error('Card declined'));

      await expect(orderService.createOrder(validOrderData)).rejects.toThrow();

      expect(mockInventoryService.reserve).not.toHaveBeenCalled();
    });
  });

  describe('notification failure', () => {
    test('should not fail order when notification fails', async () => {
      mockNotificationService.sendOrderConfirmation.mockRejectedValue(
        new Error('Email service down')
      );

      // Order should still succeed
      const result = await orderService.createOrder(validOrderData);

      expect(result).toEqual(mockOrder);
    });
  });

  describe('call order verification', () => {
    test('should execute steps in correct order', async () => {
      await orderService.createOrder(validOrderData);

      const callOrder = [
        mockInventoryService.checkAvailability,
        mockOrderRepository.create,
        mockPaymentService.charge,
        mockOrderRepository.updateStatus,
        mockInventoryService.reserve
      ];

      for (let i = 0; i < callOrder.length - 1; i++) {
        expect(callOrder[i]).toHaveBeenCalledBefore(callOrder[i + 1]);
      }
    });
  });
});
```

---

# Part 3: Integration Testing

*"Testing how components work together"*

---

## Chapter 11: Unit vs Integration Tests

> **Arjun:** "Unit tests check pieces in isolation. Integration tests check that pieces work TOGETHER correctly."

```
┌─────────────────────────────────────────────────────────────────────┐
│                         TEST PYRAMID                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│                           /\                                        │
│                          /  \         E2E Tests                     │
│                         /    \        (Few, Slow, Expensive)        │
│                        /──────\                                     │
│                       /        \                                    │
│                      /          \     Integration Tests             │
│                     /            \    (Some, Medium Speed)          │
│                    /──────────────\                                 │
│                   /                \                                │
│                  /                  \   Unit Tests                  │
│                 /                    \  (Many, Fast, Cheap)         │
│                /────────────────────────\                           │
│                                                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Unit Test:        Test PriceCalculator.calculateTax()              │
│  Integration Test: Test Checkout flow (multiple services + DB)      │
│  E2E Test:         Test user clicking "Buy" in browser              │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Chapter 12: Integration Testing with a Real Database

```typescript
// src/integration/order.integration.test.ts

import { PrismaClient } from '@prisma/client';
import { OrderService } from '../services/OrderService';
import { OrderRepository } from '../repositories/OrderRepository';
import { InventoryService } from '../services/InventoryService';
// ... other imports

describe('Order Integration Tests', () => {
  let prisma: PrismaClient;
  let orderService: OrderService;

  // Setup - runs once before all tests
  beforeAll(async () => {
    // Use test database
    prisma = new PrismaClient({
      datasources: {
        db: { url: process.env.TEST_DATABASE_URL }
      }
    });

    await prisma.$connect();

    // Create real services with real database
    const orderRepository = new OrderRepository(prisma);
    const inventoryRepository = new InventoryRepository(prisma);
    const inventoryService = new InventoryService(inventoryRepository);
    // ... create other real services

    orderService = new OrderService(
      orderRepository,
      inventoryService,
      paymentService, // Could be mock or test payment gateway
      notificationService, // Usually mocked
      eventBus
    );
  });

  // Cleanup - runs once after all tests
  afterAll(async () => {
    await prisma.$disconnect();
  });

  // Reset database before each test
  beforeEach(async () => {
    // Clear test data
    await prisma.orderItem.deleteMany();
    await prisma.order.deleteMany();
    await prisma.product.deleteMany();
    await prisma.user.deleteMany();

    // Seed test data
    await seedTestData(prisma);
  });

  describe('createOrder', () => {
    test('should create order and update inventory in database', async () => {
      // Arrange
      const orderData = {
        userId: 'test_user_1',
        items: [
          { productId: 'test_product_1', quantity: 2, price: 500 }
        ],
        shippingAddress: testAddress,
        total: 1000
      };

      // Get initial inventory
      const initialInventory = await prisma.product.findUnique({
        where: { id: 'test_product_1' }
      });

      // Act
      const order = await orderService.createOrder(orderData);

      // Assert - Check order was created in database
      const savedOrder = await prisma.order.findUnique({
        where: { id: order.id },
        include: { items: true }
      });

      expect(savedOrder).not.toBeNull();
      expect(savedOrder!.status).toBe('paid');
      expect(savedOrder!.items).toHaveLength(1);
      expect(savedOrder!.items[0].quantity).toBe(2);

      // Assert - Check inventory was reduced
      const updatedInventory = await prisma.product.findUnique({
        where: { id: 'test_product_1' }
      });

      expect(updatedInventory!.stock).toBe(initialInventory!.stock - 2);
    });

    test('should rollback on payment failure', async () => {
      // Arrange - Mock payment to fail
      mockPaymentService.charge.mockRejectedValue(new Error('Payment failed'));

      const orderData = {
        userId: 'test_user_1',
        items: [
          { productId: 'test_product_1', quantity: 2, price: 500 }
        ],
        shippingAddress: testAddress,
        total: 1000
      };

      const initialOrderCount = await prisma.order.count();

      // Act & Assert
      await expect(orderService.createOrder(orderData)).rejects.toThrow();

      // Order should be created but marked as failed
      const orders = await prisma.order.findMany({
        where: { userId: 'test_user_1' }
      });

      expect(orders).toHaveLength(1);
      expect(orders[0].status).toBe('payment_failed');

      // Inventory should NOT be reduced
      const product = await prisma.product.findUnique({
        where: { id: 'test_product_1' }
      });

      expect(product!.stock).toBe(100); // Original seeded amount
    });
  });
});

// Helper function to seed test data
async function seedTestData(prisma: PrismaClient) {
  await prisma.user.create({
    data: {
      id: 'test_user_1',
      email: 'test@example.com',
      name: 'Test User'
    }
  });

  await prisma.product.create({
    data: {
      id: 'test_product_1',
      name: 'Test Product',
      price: 500,
      stock: 100
    }
  });
}
```

---

## Chapter 13: Testing API Endpoints

```typescript
// src/integration/api/checkout.api.test.ts

import request from 'supertest';
import { app } from '../../app';
import { prisma } from '../../database';

describe('Checkout API', () => {
  let authToken: string;

  beforeAll(async () => {
    // Get authentication token
    const loginResponse = await request(app)
      .post('/api/auth/login')
      .send({ email: 'test@example.com', password: 'password123' });

    authToken = loginResponse.body.token;
  });

  beforeEach(async () => {
    await cleanupTestData();
    await seedTestData();
  });

  describe('POST /api/checkout', () => {
    test('should complete checkout successfully', async () => {
      const response = await request(app)
        .post('/api/checkout')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          items: [
            { productId: 'prod_1', quantity: 2 }
          ],
          shippingAddressId: 'addr_1',
          paymentMethodId: 'pm_test'
        });

      expect(response.status).toBe(200);
      expect(response.body).toMatchObject({
        success: true,
        orderId: expect.any(String),
        total: expect.any(Number)
      });
    });

    test('should return 400 for empty cart', async () => {
      const response = await request(app)
        .post('/api/checkout')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          items: [],
          shippingAddressId: 'addr_1',
          paymentMethodId: 'pm_test'
        });

      expect(response.status).toBe(400);
      expect(response.body.error).toBe('Cart cannot be empty');
    });

    test('should return 401 without authentication', async () => {
      const response = await request(app)
        .post('/api/checkout')
        .send({
          items: [{ productId: 'prod_1', quantity: 1 }],
          shippingAddressId: 'addr_1',
          paymentMethodId: 'pm_test'
        });

      expect(response.status).toBe(401);
    });

    test('should return 409 for out-of-stock items', async () => {
      // Try to order more than available
      const response = await request(app)
        .post('/api/checkout')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          items: [
            { productId: 'prod_1', quantity: 1000 } // More than stock
          ],
          shippingAddressId: 'addr_1',
          paymentMethodId: 'pm_test'
        });

      expect(response.status).toBe(409);
      expect(response.body.error).toContain('insufficient stock');
    });

    test('should return 402 for payment failure', async () => {
      // Use a test card that will fail
      const response = await request(app)
        .post('/api/checkout')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          items: [{ productId: 'prod_1', quantity: 1 }],
          shippingAddressId: 'addr_1',
          paymentMethodId: 'pm_test_decline' // Test payment method that declines
        });

      expect(response.status).toBe(402);
      expect(response.body.error).toContain('payment');
    });
  });

  describe('GET /api/orders/:id', () => {
    test('should return order details', async () => {
      // First create an order
      const checkoutResponse = await request(app)
        .post('/api/checkout')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          items: [{ productId: 'prod_1', quantity: 1 }],
          shippingAddressId: 'addr_1',
          paymentMethodId: 'pm_test'
        });

      const orderId = checkoutResponse.body.orderId;

      // Then fetch it
      const response = await request(app)
        .get(`/api/orders/${orderId}`)
        .set('Authorization', `Bearer ${authToken}`);

      expect(response.status).toBe(200);
      expect(response.body).toMatchObject({
        id: orderId,
        status: 'paid',
        items: expect.any(Array)
      });
    });

    test('should return 404 for non-existent order', async () => {
      const response = await request(app)
        .get('/api/orders/non_existent_order')
        .set('Authorization', `Bearer ${authToken}`);

      expect(response.status).toBe(404);
    });

    test('should return 403 for other user\'s order', async () => {
      // Create order as test user
      const checkoutResponse = await request(app)
        .post('/api/checkout')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          items: [{ productId: 'prod_1', quantity: 1 }],
          shippingAddressId: 'addr_1',
          paymentMethodId: 'pm_test'
        });

      const orderId = checkoutResponse.body.orderId;

      // Try to access as different user
      const otherUserToken = await getTokenForUser('other@example.com');

      const response = await request(app)
        .get(`/api/orders/${orderId}`)
        .set('Authorization', `Bearer ${otherUserToken}`);

      expect(response.status).toBe(403);
    });
  });
});
```

---

# Part 4: End-to-End (E2E) Testing

*"Testing the complete user journey"*

---

## Chapter 14: Introduction to E2E Testing

> **Arjun:** "E2E tests simulate real user behavior. They open a browser, click buttons, fill forms, and verify the user sees the right things. They test everything together - frontend, backend, database."

### When to Use E2E Tests

| Use Case | E2E Appropriate? |
|----------|------------------|
| Critical user flows (checkout, login) | Yes |
| Happy path scenarios | Yes |
| Every edge case | No (too slow) |
| Unit logic | No (use unit tests) |
| API responses | No (use integration tests) |

---

## Chapter 15: E2E Testing with Playwright

```bash
npm install --save-dev @playwright/test
npx playwright install
```

```typescript
// playwright.config.ts

import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  timeout: 30000,
  retries: 2,

  use: {
    baseURL: 'http://localhost:3000',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    trace: 'retain-on-failure',
  },

  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'mobile',
      use: { ...devices['iPhone 13'] },
    },
  ],

  webServer: {
    command: 'npm run dev',
    port: 3000,
    reuseExistingServer: !process.env.CI,
  },
});
```

### Writing E2E Tests

```typescript
// e2e/checkout.spec.ts

import { test, expect } from '@playwright/test';

test.describe('Checkout Flow', () => {
  test.beforeEach(async ({ page }) => {
    // Login before each test
    await page.goto('/login');
    await page.fill('[data-testid="email-input"]', 'test@example.com');
    await page.fill('[data-testid="password-input"]', 'password123');
    await page.click('[data-testid="login-button"]');

    // Wait for redirect to home
    await expect(page).toHaveURL('/');
  });

  test('should complete checkout successfully', async ({ page }) => {
    // Step 1: Add item to cart
    await page.goto('/products/laptop-pro');
    await page.click('[data-testid="add-to-cart-button"]');

    // Verify cart updated
    await expect(page.locator('[data-testid="cart-count"]')).toHaveText('1');

    // Step 2: Go to cart
    await page.click('[data-testid="cart-icon"]');
    await expect(page).toHaveURL('/cart');

    // Verify item in cart
    await expect(page.locator('[data-testid="cart-item"]')).toHaveCount(1);
    await expect(page.locator('[data-testid="cart-item-name"]')).toContainText('Laptop Pro');

    // Step 3: Proceed to checkout
    await page.click('[data-testid="checkout-button"]');
    await expect(page).toHaveURL('/checkout');

    // Step 4: Fill shipping address
    await page.fill('[data-testid="address-street"]', '123 Main Street');
    await page.fill('[data-testid="address-city"]', 'Mumbai');
    await page.fill('[data-testid="address-pincode"]', '400001');
    await page.click('[data-testid="continue-to-payment"]');

    // Step 5: Fill payment details (test card)
    await page.fill('[data-testid="card-number"]', '4242424242424242');
    await page.fill('[data-testid="card-expiry"]', '12/25');
    await page.fill('[data-testid="card-cvc"]', '123');

    // Step 6: Place order
    await page.click('[data-testid="place-order-button"]');

    // Step 7: Verify success
    await expect(page).toHaveURL(/\/order-confirmation\/.+/);
    await expect(page.locator('[data-testid="order-success-message"]'))
      .toContainText('Order placed successfully');
    await expect(page.locator('[data-testid="order-id"]')).toBeVisible();
  });

  test('should show error for invalid card', async ({ page }) => {
    // Add item and go to checkout
    await page.goto('/products/laptop-pro');
    await page.click('[data-testid="add-to-cart-button"]');
    await page.click('[data-testid="cart-icon"]');
    await page.click('[data-testid="checkout-button"]');

    // Fill shipping
    await page.fill('[data-testid="address-street"]', '123 Main Street');
    await page.fill('[data-testid="address-city"]', 'Mumbai');
    await page.fill('[data-testid="address-pincode"]', '400001');
    await page.click('[data-testid="continue-to-payment"]');

    // Use card that will be declined
    await page.fill('[data-testid="card-number"]', '4000000000000002'); // Decline card
    await page.fill('[data-testid="card-expiry"]', '12/25');
    await page.fill('[data-testid="card-cvc"]', '123');

    await page.click('[data-testid="place-order-button"]');

    // Verify error message
    await expect(page.locator('[data-testid="payment-error"]'))
      .toContainText('Your card was declined');

    // Should stay on checkout page
    await expect(page).toHaveURL('/checkout');
  });

  test('should prevent checkout with empty cart', async ({ page }) => {
    await page.goto('/checkout');

    // Should redirect to cart with message
    await expect(page).toHaveURL('/cart');
    await expect(page.locator('[data-testid="empty-cart-message"]'))
      .toContainText('Your cart is empty');
  });
});

test.describe('Product Search', () => {
  test('should find products by search', async ({ page }) => {
    await page.goto('/');

    // Search for laptop
    await page.fill('[data-testid="search-input"]', 'laptop');
    await page.press('[data-testid="search-input"]', 'Enter');

    // Verify results
    await expect(page).toHaveURL(/\/search\?q=laptop/);
    await expect(page.locator('[data-testid="search-result"]')).toHaveCount.greaterThan(0);
    await expect(page.locator('[data-testid="search-result"]').first())
      .toContainText(/laptop/i);
  });

  test('should show no results message', async ({ page }) => {
    await page.goto('/');

    await page.fill('[data-testid="search-input"]', 'xyznonexistent123');
    await page.press('[data-testid="search-input"]', 'Enter');

    await expect(page.locator('[data-testid="no-results-message"]'))
      .toContainText('No products found');
  });
});

test.describe('User Authentication', () => {
  test('should login successfully', async ({ page }) => {
    await page.goto('/login');

    await page.fill('[data-testid="email-input"]', 'test@example.com');
    await page.fill('[data-testid="password-input"]', 'password123');
    await page.click('[data-testid="login-button"]');

    await expect(page).toHaveURL('/');
    await expect(page.locator('[data-testid="user-menu"]')).toBeVisible();
  });

  test('should show error for wrong credentials', async ({ page }) => {
    await page.goto('/login');

    await page.fill('[data-testid="email-input"]', 'test@example.com');
    await page.fill('[data-testid="password-input"]', 'wrongpassword');
    await page.click('[data-testid="login-button"]');

    await expect(page.locator('[data-testid="login-error"]'))
      .toContainText('Invalid email or password');
  });

  test('should logout successfully', async ({ page }) => {
    // Login first
    await page.goto('/login');
    await page.fill('[data-testid="email-input"]', 'test@example.com');
    await page.fill('[data-testid="password-input"]', 'password123');
    await page.click('[data-testid="login-button"]');
    await expect(page).toHaveURL('/');

    // Logout
    await page.click('[data-testid="user-menu"]');
    await page.click('[data-testid="logout-button"]');

    // Verify logged out
    await expect(page.locator('[data-testid="login-link"]')).toBeVisible();
    await expect(page.locator('[data-testid="user-menu"]')).not.toBeVisible();
  });
});
```

### Page Object Model (Better Organization)

```typescript
// e2e/pages/LoginPage.ts

import { Page, Locator } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly loginButton: Locator;
  readonly errorMessage: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.locator('[data-testid="email-input"]');
    this.passwordInput = page.locator('[data-testid="password-input"]');
    this.loginButton = page.locator('[data-testid="login-button"]');
    this.errorMessage = page.locator('[data-testid="login-error"]');
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }
}
```

```typescript
// e2e/pages/CheckoutPage.ts

import { Page, Locator, expect } from '@playwright/test';

export class CheckoutPage {
  readonly page: Page;
  readonly streetInput: Locator;
  readonly cityInput: Locator;
  readonly pincodeInput: Locator;
  readonly continueButton: Locator;
  readonly cardNumberInput: Locator;
  readonly cardExpiryInput: Locator;
  readonly cardCvcInput: Locator;
  readonly placeOrderButton: Locator;

  constructor(page: Page) {
    this.page = page;
    this.streetInput = page.locator('[data-testid="address-street"]');
    this.cityInput = page.locator('[data-testid="address-city"]');
    this.pincodeInput = page.locator('[data-testid="address-pincode"]');
    this.continueButton = page.locator('[data-testid="continue-to-payment"]');
    this.cardNumberInput = page.locator('[data-testid="card-number"]');
    this.cardExpiryInput = page.locator('[data-testid="card-expiry"]');
    this.cardCvcInput = page.locator('[data-testid="card-cvc"]');
    this.placeOrderButton = page.locator('[data-testid="place-order-button"]');
  }

  async fillShippingAddress(address: { street: string; city: string; pincode: string }) {
    await this.streetInput.fill(address.street);
    await this.cityInput.fill(address.city);
    await this.pincodeInput.fill(address.pincode);
    await this.continueButton.click();
  }

  async fillPaymentDetails(card: { number: string; expiry: string; cvc: string }) {
    await this.cardNumberInput.fill(card.number);
    await this.cardExpiryInput.fill(card.expiry);
    await this.cardCvcInput.fill(card.cvc);
  }

  async placeOrder() {
    await this.placeOrderButton.click();
  }

  async completeCheckout(address: any, card: any) {
    await this.fillShippingAddress(address);
    await this.fillPaymentDetails(card);
    await this.placeOrder();
  }
}
```

```typescript
// e2e/checkout-with-pom.spec.ts

import { test, expect } from '@playwright/test';
import { LoginPage } from './pages/LoginPage';
import { CheckoutPage } from './pages/CheckoutPage';
import { ProductPage } from './pages/ProductPage';
import { CartPage } from './pages/CartPage';

test.describe('Checkout with Page Objects', () => {
  test('should complete checkout', async ({ page }) => {
    const loginPage = new LoginPage(page);
    const productPage = new ProductPage(page);
    const cartPage = new CartPage(page);
    const checkoutPage = new CheckoutPage(page);

    // Login
    await loginPage.goto();
    await loginPage.login('test@example.com', 'password123');

    // Add product
    await productPage.goto('laptop-pro');
    await productPage.addToCart();

    // Go to cart and checkout
    await cartPage.goto();
    await cartPage.proceedToCheckout();

    // Complete checkout
    await checkoutPage.completeCheckout(
      { street: '123 Main St', city: 'Mumbai', pincode: '400001' },
      { number: '4242424242424242', expiry: '12/25', cvc: '123' }
    );

    // Verify success
    await expect(page).toHaveURL(/\/order-confirmation/);
  });
});
```

---

# Part 5: Test-Driven Development (TDD)

*"Write tests first, then code"*

---

## Chapter 16: The TDD Cycle

> **Arjun:** "In TDD, you write the test BEFORE the code. It seems backwards, but it forces you to think about what the code should do before you think about how to do it."

### The Red-Green-Refactor Cycle

```
┌─────────────────────────────────────────────────────────────────────┐
│                          TDD CYCLE                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│            ┌──────────────────┐                                     │
│            │   1. RED         │                                     │
│            │   Write a test   │                                     │
│            │   that fails     │                                     │
│            └────────┬─────────┘                                     │
│                     │                                                │
│                     ▼                                                │
│            ┌──────────────────┐                                     │
│            │   2. GREEN       │                                     │
│            │   Write minimal  │                                     │
│            │   code to pass   │                                     │
│            └────────┬─────────┘                                     │
│                     │                                                │
│                     ▼                                                │
│            ┌──────────────────┐                                     │
│            │   3. REFACTOR    │                                     │
│            │   Improve code   │                                     │
│            │   (tests pass)   │                                     │
│            └────────┬─────────┘                                     │
│                     │                                                │
│                     └──────────────────────┐                        │
│                                            │                        │
│                     ┌──────────────────────┘                        │
│                     │                                                │
│                     ▼                                                │
│                  REPEAT                                             │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Chapter 17: TDD in Practice - Building a Password Validator

Let's build a password validator using TDD.

### Step 1: RED - Write the First Failing Test

```typescript
// src/validators/PasswordValidator.test.ts

import { PasswordValidator } from './PasswordValidator';

describe('PasswordValidator', () => {
  let validator: PasswordValidator;

  beforeEach(() => {
    validator = new PasswordValidator();
  });

  test('should reject password shorter than 8 characters', () => {
    const result = validator.validate('short');

    expect(result.isValid).toBe(false);
    expect(result.errors).toContain('Password must be at least 8 characters');
  });
});
```

Run the test - it fails because `PasswordValidator` doesn't exist:

```bash
npm test

# FAIL: Cannot find module './PasswordValidator'
```

### Step 2: GREEN - Write Minimal Code to Pass

```typescript
// src/validators/PasswordValidator.ts

export interface ValidationResult {
  isValid: boolean;
  errors: string[];
}

export class PasswordValidator {
  validate(password: string): ValidationResult {
    const errors: string[] = [];

    if (password.length < 8) {
      errors.push('Password must be at least 8 characters');
    }

    return {
      isValid: errors.length === 0,
      errors
    };
  }
}
```

Run the test - it passes:

```bash
npm test

# PASS
```

### Step 3: RED - Add Another Test

```typescript
test('should accept password with 8 or more characters', () => {
  const result = validator.validate('validpass');

  expect(result.isValid).toBe(true);
  expect(result.errors).toHaveLength(0);
});

test('should require at least one uppercase letter', () => {
  const result = validator.validate('lowercase');

  expect(result.isValid).toBe(false);
  expect(result.errors).toContain('Password must contain at least one uppercase letter');
});
```

Run tests - first passes, second fails.

### Step 4: GREEN - Add Code for Uppercase Check

```typescript
export class PasswordValidator {
  validate(password: string): ValidationResult {
    const errors: string[] = [];

    if (password.length < 8) {
      errors.push('Password must be at least 8 characters');
    }

    if (!/[A-Z]/.test(password)) {
      errors.push('Password must contain at least one uppercase letter');
    }

    return {
      isValid: errors.length === 0,
      errors
    };
  }
}
```

### Continue the Cycle...

```typescript
// Complete test file after full TDD cycle

describe('PasswordValidator', () => {
  let validator: PasswordValidator;

  beforeEach(() => {
    validator = new PasswordValidator();
  });

  describe('length validation', () => {
    test('should reject password shorter than 8 characters', () => {
      const result = validator.validate('short');
      expect(result.isValid).toBe(false);
      expect(result.errors).toContain('Password must be at least 8 characters');
    });

    test('should accept password with exactly 8 characters', () => {
      const result = validator.validate('Abcdefg1');
      expect(result.isValid).toBe(true);
    });
  });

  describe('uppercase validation', () => {
    test('should require at least one uppercase letter', () => {
      const result = validator.validate('lowercase1');
      expect(result.isValid).toBe(false);
      expect(result.errors).toContain('Password must contain at least one uppercase letter');
    });

    test('should accept password with uppercase letter', () => {
      const result = validator.validate('Uppercase1');
      expect(result.isValid).toBe(true);
    });
  });

  describe('lowercase validation', () => {
    test('should require at least one lowercase letter', () => {
      const result = validator.validate('UPPERCASE1');
      expect(result.isValid).toBe(false);
      expect(result.errors).toContain('Password must contain at least one lowercase letter');
    });
  });

  describe('number validation', () => {
    test('should require at least one number', () => {
      const result = validator.validate('NoNumbers');
      expect(result.isValid).toBe(false);
      expect(result.errors).toContain('Password must contain at least one number');
    });
  });

  describe('special character validation', () => {
    test('should require at least one special character', () => {
      const result = validator.validate('NoSpecial1');
      expect(result.isValid).toBe(false);
      expect(result.errors).toContain('Password must contain at least one special character');
    });

    test('should accept password with special character', () => {
      const result = validator.validate('Valid@Pass1');
      expect(result.isValid).toBe(true);
    });
  });

  describe('multiple validations', () => {
    test('should return all errors for completely invalid password', () => {
      const result = validator.validate('bad');

      expect(result.isValid).toBe(false);
      expect(result.errors).toContain('Password must be at least 8 characters');
      expect(result.errors).toContain('Password must contain at least one uppercase letter');
      expect(result.errors).toContain('Password must contain at least one number');
      expect(result.errors).toContain('Password must contain at least one special character');
    });

    test('should accept valid password meeting all criteria', () => {
      const result = validator.validate('ValidP@ss1');

      expect(result.isValid).toBe(true);
      expect(result.errors).toHaveLength(0);
    });
  });

  describe('edge cases', () => {
    test('should handle empty password', () => {
      const result = validator.validate('');
      expect(result.isValid).toBe(false);
    });

    test('should handle password with only special characters', () => {
      const result = validator.validate('!@#$%^&*');
      expect(result.isValid).toBe(false);
    });
  });
});
```

### Final Implementation

```typescript
// src/validators/PasswordValidator.ts

export interface ValidationResult {
  isValid: boolean;
  errors: string[];
}

export class PasswordValidator {
  private readonly MIN_LENGTH = 8;

  validate(password: string): ValidationResult {
    const errors: string[] = [];

    if (password.length < this.MIN_LENGTH) {
      errors.push(`Password must be at least ${this.MIN_LENGTH} characters`);
    }

    if (!/[A-Z]/.test(password)) {
      errors.push('Password must contain at least one uppercase letter');
    }

    if (!/[a-z]/.test(password)) {
      errors.push('Password must contain at least one lowercase letter');
    }

    if (!/[0-9]/.test(password)) {
      errors.push('Password must contain at least one number');
    }

    if (!/[!@#$%^&*(),.?":{}|<>]/.test(password)) {
      errors.push('Password must contain at least one special character');
    }

    return {
      isValid: errors.length === 0,
      errors
    };
  }
}
```

---

## Chapter 18: Benefits of TDD

> **Arjun:** "TDD isn't just about testing. It's about design. When you write tests first, you design better APIs because you're the first user of your code."

### TDD Benefits

| Benefit | Description |
|---------|-------------|
| **Better Design** | You think about how code will be used before writing it |
| **Complete Coverage** | Every line of code has a test (you wrote test first!) |
| **Documentation** | Tests describe what the code should do |
| **Confidence** | Refactor without fear - tests catch regressions |
| **Simpler Code** | You only write what's needed to pass tests |

### When to Use TDD

| Situation | Use TDD? |
|-----------|----------|
| New feature with clear requirements | Yes |
| Bug fix | Yes (write test that reproduces bug first) |
| Exploring/prototyping | Maybe (can be slower) |
| Simple CRUD operations | Optional |
| Complex business logic | Definitely yes |

---

# Part 6: Testing Best Practices

## Chapter 19: What Raj Learned

After 3 months of testing practice, Raj has internalized these principles:

### The Testing Mindset

```
┌─────────────────────────────────────────────────────────────────────┐
│                    TESTING BEST PRACTICES                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1. TEST BEHAVIOR, NOT IMPLEMENTATION                               │
│     Bad:  expect(calculator.internalState).toBe(...)                │
│     Good: expect(calculator.calculate(5, 3)).toBe(8)                │
│                                                                      │
│  2. ONE ASSERTION CONCEPT PER TEST                                  │
│     Bad:  Test "should calculate and validate and save"             │
│     Good: Separate tests for calculate, validate, save              │
│                                                                      │
│  3. TESTS SHOULD BE INDEPENDENT                                     │
│     Each test should set up its own state                           │
│     Never depend on test execution order                            │
│                                                                      │
│  4. USE DESCRIPTIVE NAMES                                           │
│     Bad:  test('test1')                                             │
│     Good: test('should return 0 when cart is empty')                │
│                                                                      │
│  5. KEEP TESTS FAST                                                 │
│     Unit tests: < 100ms                                             │
│     Integration tests: < 5s                                         │
│     E2E tests: < 30s                                                │
│                                                                      │
│  6. DON'T TEST THIRD-PARTY CODE                                     │
│     Don't test that Array.push works                                │
│     Test YOUR code that uses Array.push                             │
│                                                                      │
│  7. AVOID TEST DUPLICATION                                          │
│     Use beforeEach, helper functions, fixtures                      │
│                                                                      │
│  8. TEST THE PYRAMID                                                │
│     Many unit tests, some integration, few E2E                      │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Code Coverage Guidelines

```
┌─────────────────────────────────────────────────────────────────────┐
│                       CODE COVERAGE                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Coverage measures what percentage of your code is executed         │
│  by tests. But high coverage ≠ good tests!                          │
│                                                                      │
│  REALISTIC TARGETS:                                                 │
│  • Overall: 70-80%                                                  │
│  • Critical paths (payment, auth): 90%+                             │
│  • UI components: 60-70%                                            │
│                                                                      │
│  WHAT COVERAGE DOESN'T TELL YOU:                                    │
│  • Whether tests check the RIGHT things                             │
│  • Whether edge cases are covered                                   │
│  • Whether tests are maintainable                                   │
│                                                                      │
│  100% COVERAGE IS NOT THE GOAL                                      │
│  A test that just calls code without assertions                     │
│  gives you coverage but no confidence!                              │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Epilogue: The Friday That Didn't Break

### Month 12 at ShopEasy

Raj pushes a code change on Friday afternoon. This time:

1. **Unit tests** catch a bug in the discount calculation before he commits
2. **Integration tests** verify the database operations work correctly
3. **E2E tests** in CI ensure the checkout flow still works
4. **All tests pass** - code is deployed with confidence

That night, Raj sleeps peacefully. No 3 AM phone calls. No production disasters.

> **Arjun:** "This is why we test. Not because it's fun or required. But because it lets us ship with confidence and sleep at night."

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────────────┐
│                      TESTING CHEAT SHEET                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  UNIT TEST                                                          │
│  • Test single function/class in isolation                          │
│  • Mock all dependencies                                            │
│  • Fast (milliseconds)                                              │
│  • Many of these                                                    │
│                                                                      │
│  INTEGRATION TEST                                                   │
│  • Test multiple components together                                │
│  • May use real database (test DB)                                  │
│  • Medium speed (seconds)                                           │
│  • Some of these                                                    │
│                                                                      │
│  E2E TEST                                                           │
│  • Test complete user flows                                         │
│  • Real browser, real server                                        │
│  • Slow (10-30 seconds)                                             │
│  • Few of these (critical paths only)                               │
│                                                                      │
│  TDD CYCLE                                                          │
│  • RED: Write failing test                                          │
│  • GREEN: Write minimal code to pass                                │
│  • REFACTOR: Improve code, keep tests passing                       │
│                                                                      │
│  MOCKING                                                            │
│  • jest.fn() - create mock function                                 │
│  • mockResolvedValue() - mock async return                          │
│  • mockRejectedValue() - mock async error                           │
│  • toHaveBeenCalledWith() - verify call                             │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

*Next: Part 4 - System Design (API Design, Database Design, Caching, Message Queues)...*
