# MongoDB ER Diagram - Visual Reference

## 📊 Entity-Relationship Diagram

```
                              ┌────────────────────────┐
                              │    UserEntity          │
                              ├────────────────────────┤
                              │ + _id: ObjectId        │
                              │ + name: String         │
                              │ + email: String (U)    │
                              │ + password: String     │
                              └────────┬───────────────┘
                                       │
                    ┌──────────────────┼──────────────────┐
                    │                  │                  │
              ONE-TO-ONE          ONE-TO-MANY      ONE-TO-MANY
                    │                  │                  │
                    ▼                  ▼                  ▼
        ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
        │   CartEntity     │  │  OrderEntity     │  │  ReviewEntity*   │
        ├──────────────────┤  ├──────────────────┤  ├──────────────────┤
        │ + _id: ObjectId  │  │ + _id: ObjectId  │  │ + _id: ObjectId  │
        │ + userId: Str(FK)│  │ + userId: Str(FK)│  │ + userId: Str(FK)│
        │ + items: Map     │  │ + userAddress: S │  │ + foodId: Str(FK)│
        │                  │  │ + phoneNumber: S │  │ + rating: Int    │
        │ (Foreign Key)    │  │ + email: String  │  │ + comment: Str   │
        │ userId →         │  │ + orderedItems[] │  │ + createdDate: D │
        │ users._id        │  │ + amount: Double │  │                  │
        │                  │  │ + paymentStatus: │  │ * Future feature │
        │ Max items per    │  │   String         │  │                  │
        │ user: Unique     │  │ + razorpayOrderId│  └──────────────────┘
        │                  │  │ + razorpayPayId: │          │
        │ Qty stored as    │  │ + razorpaySignat │          │
        │ integer values   │  │ + orderStatus: S │          │  MANY-TO-ONE
        │                  │  │ + createdDate: D │          │
        └────────┬─────────┘  │ + updatedDate: D │          │
                 │            └────────┬─────────┘          │
                 │                     │                     │
          MANY-TO-MANY           MANY-TO-ONE                │
                 │                     │                     │
                 └─────────────┬───────┴─────────────────────┘
                               │
                               ▼
                ┌──────────────────────────┐
                │    FoodEntity            │
                ├──────────────────────────┤
                │ + _id: ObjectId          │
                │ + name: String           │
                │ + description: String    │
                │ + price: Double          │
                │ + category: String       │
                │ + imageUrl: String       │
                │ + isAvailable: Boolean   │
                │ + createdDate: ISODate   │
                │ + updatedDate: ISODate   │
                └──────────────────────────┘


Legend:
- _id     = Primary Key (MongoDB generates)
- (U)     = Unique index
- (FK)    = Foreign Key (stores reference)
- (D)     = DateTime
- (S)     = String
- []      = Array
- +       = Document field
- *       = Future feature
- U       = Unique constraint
```

---

## 🔗 Relationship Details

### 1. User → Cart (One-to-One)
```
One user can have AT MOST one active cart

Schema:
users._id = "507f1f77bcf86cd799439011"
         ↓ (reference)
carts.userId = "507f1f77bcf86cd799439011"

Index:
db.carts.createIndex({ userId: 1 }, { unique: true })
```

### 2. User → Orders (One-to-Many)
```
One user can have many orders

Schema:
users._id = "507f1f77bcf86cd799439011"
         ↓ (can have multiple)
orders[0].userId = "507f1f77bcf86cd799439011"  (Order 1)
orders[1].userId = "507f1f77bcf86cd799439011"  (Order 2)
...

Index:
db.orders.createIndex({ userId: 1 })
```

### 3. Food → Cart Items (Many-to-Many)
```
One food can be in many carts
One cart can contain many foods

Schema:
carts {
  userId: "user123",
  items: {
    "food_id_1": 2,      (Food 1 appears in this cart)
    "food_id_2": 3,      (Food 2 appears in this cart)
    ...
  }
}

Multiple carts may reference same food:
carts[0].items = {"food_id_1": 2}    (Cart 1)
carts[1].items = {"food_id_1": 1}    (Cart 2) - Same food!
```

### 4. Food → Orders (Many-to-Many)
```
One food can be in many orders
One order can have many foods

Schema:
orders {
  userId: "user123",
  orderedItems: [
    {
      foodId: "food_id_1",
      foodName: "Pizza",
      quantity: 2,
      price: 299.99
    },
    {
      foodId: "food_id_2",
      foodName: "Burger",
      quantity: 1,
      price: 199.99
    }
  ]
}

Denormalization note:
- We store foodName in orderItem (not just foodId)
- This preserves historical data even if food name changes
- Price stored is the price at time of order
```

### 5. User → Reviews (One-to-Many)
```
One user can write many reviews

reviews {
  userId: "user123",
  foodId: "food456"
}

db.reviews.createIndex({ userId: 1 })
```

### 6. Food → Reviews (One-to-Many)
```
One food can have many reviews

reviews {
  userId: "user123",
  foodId: "food456"
}

db.reviews.createIndex({ foodId: 1 })
```

---

## 📋 Collection Relationships Summary

| Relationship | Type | How Implemented |
|---|---|---|
| User ↔ Cart | 1:1 | userId in cart (unique index) |
| User ↔ Order | 1:N | userId in order (regular index) |
| User ↔ Review | 1:N | userId in review (index) |
| Food ↔ Cart Item | N:M | foodId as key in items Map |
| Food ↔ Order Item | N:M | foodId in orderedItems array |
| Food ↔ Review | 1:N | foodId in review (index) |

---

## 🗄️ Data Denormalization Details

MongoDB allows (and sometimes encourages) **denormalization** to reduce lookups:

### CartItem Storage
```js
// Items are stored as Map (not normalized references only)
carts {
  items: {
    "507f1f77bcf86cd799439012": 2
    // We ONLY store the quantity here
    // To get food details, we JOIN with food collection
  }
}
```

### OrderItem Storage
```js
// Items are denormalized (full data stored)
orders {
  orderedItems: [
    {
      foodId: "507f1f77bcf86cd799439012",
      foodName: "Margherita Pizza",        // Denormalized!
      quantity: 2,
      price: 299.99,                       // Denormalized!
      subtotal: 599.98
    }
  ]
}
// Benefits:
// - Order data is complete even if food is deleted
// - Historical price preserved
// - No N+1 query problem
// - Food name changes don't affect past orders
```

---

## 🔄 Referential Integrity

### Soft Referential Integrity (MongoDB approach)
MongoDB doesn't enforce foreign keys like SQL databases. Instead:

```javascript
// We manually ensure referential integrity in code:

// When saving an order:
1. Verify foodId exists in food collection
2. Store it in orderedItems
3. If we delete food later, order still works (has data)

// When deleting a user:
Option 1: Delete associated orders, carts, reviews (CASCADE)
Option 2: Keep orders/reviews but mark user as deleted
Option 3: Just delete user, keep orphaned documents

// Current implementation doesn't explicitly handle this
// Should add in production:
```

```java
// Example: Verify food exists before adding to cart
Food food = foodRepository.findById(foodId)
    .orElseThrow(() -> new NotFoundException("Food not found"));
// Then proceed with adding to cart
```

---

## 📊 Cardinality Visualization

```
USERS to CARTS
      1 : 1
    ┌─────┐
    │ U 1 │─────────────────────┐ UNIQUE
    └─────┘                     │
                            C 1 │
                            ┌───┴──┐
                            │      │
                        ┌───┴──────┴────┐
                        │ User has       │
                        │ at most        │
                        │ one cart       │
                        └────────────────┘


USERS to ORDERS
      1 : N
    ┌─────┐
    │ U 1 │─────────┐
    └─────┘         │
                    │ (indexed)
                ┌───┴───────────────────┐
                │ O 1, O 2, O 3, ...    │
                │ Many orders per user  │
                └───────────────────────┘


FOODS to CART ITEMS (MANY-TO-MANY)
      N : M
    ┌─────────────────────────┐
    │ F1, F2, F3, ... Fn      │
    └──────────────┬──────────┘
                   │ (in items map)
                   │
    ┌──────────────┴──────────────────┐
    │ C1 has F1, F2, F3              │
    │ C2 has F1, F4                  │
    │ C3 has F2, F3, F4              │
    │ Same food in different carts   │
    └────────────────────────────────┘


FOODS to ORDER ITEMS (MANY-TO-MANY)
      N : M
    ┌─────────────────────────┐
    │ F1, F2, F3, ... Fn      │
    └──────────────┬──────────┘
                   │ (in orderedItems array)
                   │
    ┌──────────────┴──────────────────┐
    │ O1 has F1, F2 (with data stored)│
    │ O2 has F1, F3                   │
    │ Different orders, same food     │
    │ But different prices (history)  │
    └────────────────────────────────┘
```

---

## 🔍 Index Strategy

```
USERS Collection
├─ _id (automatic index, required for queries by ID)
└─ email (UNIQUE index - for login, prevent duplicates)
   └─ db.users.createIndex({ email: 1 }, { unique: true })

FOOD Collection
├─ _id (automatic)
├─ category (regular index - for filtering by category)
│  └─ db.food.createIndex({ category: 1 })
└─ name (text index - for search functionality)
   └─ db.food.createIndex({ name: "text" })

CARTS Collection
├─ _id (automatic)
└─ userId (UNIQUE index - one cart per user, fast lookup)
   └─ db.carts.createIndex({ userId: 1 }, { unique: true })

ORDERS Collection
├─ _id (automatic)
├─ userId (regular index - find user's orders)
│  └─ db.orders.createIndex({ userId: 1 })
├─ createdDate (index - sort by most recent)
│  └─ db.orders.createIndex({ createdDate: -1 })
├─ paymentStatus (index - filter by payment status)
│  └─ db.orders.createIndex({ paymentStatus: 1 })
└─ orderStatus (index - filter by order status)
   └─ db.orders.createIndex({ orderStatus: 1 })

REVIEWS Collection (Future)
├─ _id (automatic)
├─ foodId (index - find reviews for food)
│  └─ db.reviews.createIndex({ foodId: 1 })
├─ userId (index - find reviews by user)
│  └─ db.reviews.createIndex({ userId: 1 })
└─ createdDate (index - sort by newest)
   └─ db.reviews.createIndex({ createdDate: -1 })
```

---

## 📈 Query Performance Patterns

### Efficient Queries

```javascript
// ✓ GOOD - Uses index
db.orders.find({ userId: "507f..." }).sort({ createdDate: -1 })

// ✓ GOOD - Uses index
db.carts.findOne({ userId: "507f..." })

// ✓ GOOD - Uses index directly
db.food.find({ category: "Pizza" })
```

### Inefficient Queries

```javascript
// ✗ BAD - No index on orderedItems[].foodId
db.orders.find({ "orderedItems.foodId": "507f..." })

// ✗ BAD - No index (might need compound index)
db.orders.find({ 
  userId: "507f...",
  createdDate: { $gte: new Date("2024-01-01") }
})

// ✗ BAD - Regex without index
db.food.find({ name: /pizza/i })
```

---

## 🔐 Data Validation Rules

```
USERS Collection
├─ email: Required, Unique, Valid email format
├─ password: Required, Hashed (BCrypt), min 8 chars
├─ name: Required, String, max 100 chars
└─ Created/Updated: Auto-generated timestamps

FOOD Collection
├─ name: Required, String
├─ description: Required, String
├─ price: Required, Number > 0
├─ category: Required, String from predefined list
├─ imageUrl: Required, Valid S3 URL
└─ isAvailable: Optional, Boolean, default true

CARTS Collection
├─ userId: Required, Reference to valid user
├─ items: Map of {foodId: quantity}
│  ├─ foodId: Must reference existing food
│  └─ quantity: Must be positive integer
└─ One cart per userId (enforced by unique index)

ORDERS Collection
├─ userId: Required, Reference to valid user
├─ userAddress: Required, String
├─ phoneNumber: Required, Valid format
├─ email: Required, Valid email
├─ orderedItems: Required array, non-empty
│  ├─ foodId: Reference (historical)
│  ├─ foodName: Denormalized, historical
│  ├─ quantity: Required, > 0
│  └─ price: Required, > 0
├─ amount: Required, > 0, matches sum of items
├─ paymentStatus: "pending" | "paid" | "failed"
├─ razorpayOrderId: Required for razorpay orders
├─ razorpayPaymentId: Set only after successful payment
└─ orderStatus: "pending" | "processing" | "delivered" | "cancelled"
```

---

## 💡 Design Considerations

### Why MongoDB for This Project?

1. **Flexible Schema**: Food items can have different attributes
2. **Embedded Documents**: Cart items and order items are embedded (denormalized)
3. **Horizontal Scaling**: Can shard on userId for growth
4. **Developer Friendly**: JSON/BSON matches Java objects naturally

### Trade-offs

| Aspect | Advantage | Disadvantage |
|--------|-----------|--------------|
| Denormalization | Less joins, faster reads | Data inconsistency risk |
| Embedded docs | Atomic updates | Data duplication |
| No ACID transactions (lite) | Simple | Complex multi-doc updates |
| Flexible schema | Easy changes | Validation needed in app |

---

## 🚀 Scalability Considerations

### Current Design (Single MongoDB)
```
Max Users: ~1 million
Max Orders: ~100 million
Estimated Storage: ~10-50 GB
Performance: Good with proper indexing
```

### Future Scaling Strategies

1. **Add Caching Layer** (Redis)
   - Cache food catalog
   - Cache recent orders
   - Session storage

2. **Add Read Replicas**
   - Separate read/write nodes
   - Geographic distribution

3. **Shard the Database**
   - Shard key: userId
   - Distribute load across servers

4. **Separate Collections**
   - Archive old orders
   - Separate read collection for analytics

---

This completes the comprehensive database documentation for Foodingo! 🎉

