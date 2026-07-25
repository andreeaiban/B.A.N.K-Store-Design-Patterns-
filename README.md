# B.A.N.K.A Clothing Store — Rewards Program

A team project for CSCI 370 (Software Design), simulating an e-commerce rewards system for a fictional clothing brand. Built by a 5-person team — **B**enjamin, **A**malia, **N**ick, Jaskiran ("**K**iran"), and **A**ndreea — whose initials literally spell out the store's name, B.A.N.K.A.

**Purpose:** customers earn reward points on purchases (10 points per dollar), which accumulate toward redeemable rewards and premium status — a loyalty system meant to encourage repeat purchases and engagement (referrals, social media, reviews, special occasions were all considered as point-earning actions in the design, even though the implementation focuses on the core purchase flow).

The project deliverables (documented in `Project 370 GROUP 4.pdf`, included in this repo) walk through the full design process: UML diagrams per pattern → Java implementation → unit tests → component tests → context/process-flow diagrams.

---

## Design patterns implemented

This implements **five** patterns working together on one cohesive domain, not five isolated toy examples:

### Singleton — `PurchaseInfo.java`
A private constructor paired with a static `getPurchaseInfo()` accessor is the only way to create an instance. A private static `_currentID` counter increments on every call, guaranteeing every purchase gets a unique, sequential ID and an automatic `LocalDateTime` timestamp at creation — the "instantiation control" a Singleton is meant to provide, applied to something that needs a guaranteed-unique ID generator rather than a single global instance.

### Decorator — `Purchase.java`, `PurchaseDecorator.java`, `DiscountDecorator.java`, `PremiumCustomerDecorator.java`
- `Purchase` is the base interface (`getPurchaseAmount()`, `getTimeOfPurchase()`, `getPurchaseID()`); `BasicPurchase` is the plain implementation.
- `PurchaseDecorator` is an abstract decorator that wraps a `Purchase` and delegates all three methods by default.
- `DiscountDecorator` extends it to subtract a `discountAmount` from the wrapped purchase's total — decorators can be stacked to layer multiple modifications without touching `BasicPurchase` itself.
- `PremiumCustomerDecorator` applies the same idea to a `Customer` instead: it wraps a customer and adds premium-only behavior (a 100:1 point redemption rate, premium-status detection above a 10,000-point threshold) without modifying the base `Customer` class.

### Observer — `Customer.java`, `Observer.java`, `Main.java`
`Customer` is the subject: it holds a `List<Observer>`, and every `addPoints()` call ends with `notifyObservers()`. `Observer` is a one-method interface (`update(Customer)`); `Main` implements it to print a congratulatory message whenever a customer's points change. `Main` also runs the interactive demo — prompts for a name, then loops a menu (Make a Purchase / Redeem Points / Exit), converting purchase dollars to points at a fixed 10-points-per-dollar rate.

### Factory — `Reward.java`, `RewardFactory.java`, `PointsReward.java`
`Reward` is a one-method interface (`processReward(double purchaseAmount)`). `RewardFactory.getReward(String rewardType)` does a case-insensitive match against `"POINTS"` and returns a new `PointsReward`, or `null` for anything else — intentionally built as a single-branch factory that's structured to grow (cashback, promotions, etc.) without changing its calling code. `PointsReward` itself validates that purchase amounts and point balances never go negative.

### Strategy — `PaymentTypeStrategy.java`, `PayCashStrategy.java`, `PayCreditStrategy.java`, `PayMobileStrategy.java`
`PaymentTypeStrategy` defines a common contract (`pay(amount)`, `payType()`, `tax()`, `cashbackAmount()`) that three independent, mutually-unaware strategies implement:
- **Credit** — stores card number/expiration/CVV, validates format (16-digit number, 5-char expiration, 3-char CVV) before paying, applies tax, gives 3% cashback
- **Cash** — bill-based, no card validation needed
- **Mobile** — phone-number based ("Mobile Tap-to-Pay")

New payment types can be added as new classes without ever touching the `PaymentTypeStrategy` interface or the other strategies — the open/closed principle applied directly, and the actual design rationale documented in the team's own report.

---

## Testing

Seven test classes cover every pattern, not just the happy path:

| Test file | Pattern | What it checks |
|---|---|---|
| `PurchaseInfoTest` | Singleton | Purchase IDs increment sequentially (1, 2, ...) and timestamps match the actual creation day |
| `PremiumCustomerDecoratorTest` | Decorator | A customer above the 10,000-point threshold becomes premium; one below does not |
| `CustomerTest1` | Observer | Basic `addPoints()` / `redeemPoints()` correctness |
| `CustomerTest2` | Observer | A longer scenario — 11 purchases should leave the customer with exactly 1,500 points |
| `PointsRewardTest` | Factory | Points awarded match the defined rate; resets to 0 correctly after use |
| `PointsRewardComponentTest` | Factory | Integration test: a `Customer` purchase flows correctly through `processReward()` |
| `PayStrategyTest` | Strategy | Invalid credit card data is rejected, mobile pay reports the right type string, cashback amount is calculated correctly |
| `CustomerComponentTest` | — | Cross-component integration test tying multiple patterns together |

---

## System design documentation

Included in `Project 370 GROUP 4.pdf`:
- UML class diagrams for all five patterns
- A **context diagram** showing how the rewards system interfaces with the Customer, Point of Sale, Inventory Management, and Customer Management systems
- A **process flow diagram** walking through the purchase → points-earned → redemption decision path
- A linked requirements document

---

## What this repo demonstrates

- Five classic design patterns (Singleton, Decorator, Observer, Factory, Strategy) applied together to one cohesive system rather than shown in isolation
- Real automated test coverage — seven JUnit test classes validating pattern *behavior*, including edge cases (invalid card data, sub-threshold customers, zero-amount purchases)
- End-to-end software design process as a team: requirements → UML → implementation → unit/component testing → system-level diagrams
- Practical application of the open/closed principle (Strategy) and controlled instantiation (Singleton)
- Collaborative, version-controlled group development for a 5-person CSCI 370 team
