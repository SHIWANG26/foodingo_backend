# Foodingo Database Schema & ER Diagram

## 📊 Entity-Relationship Diagram

```
                                    ┌────────────────┐
                                    │   UserEntity   │
                                    └────────────────┘
                                           │
                            ┌──────────────┼──────────────┐
                            │              │              │
                            ▼              ▼              ▼
                      ┌──────────┐   ┌──────────┐   ┌──────────────┐
                      │CartEntity│   │OrderEntity│   │ReviewEntity*│
                      └──────────┘   └──────────┘   └──────────────┘
                            │              │              │
                            │              │              │
                            └──────┬───────┴──────────────┘
                                   │
                                   ▼
                            ┌────────────────┐
                            │  FoodEntity    │
                            └────────────────┘

* Review Entity is added as a new feature example


DETAILED RELATIONSHIPS:

User (1) ─────────────────── (Many) Cart
  - One user has at most one active cart
  - userId in CartEntity references User.id

User (1) ─────────────────── (Many) Order
  - One user can place multiple orders
  - userId in OrderEntity references User.id

Food (1) ─────────────────── (Many) CartItem
  - One food can be in many carts
  - foodId in Cart.items map references Food.id

Food (1) ─────────────────── (Many) OrderItem
  - One food can be in many orders
  - foodId in OrderEntity.orderedItems references Food.id

User (1) ─────────────────── (Many) Review (Example Feature)
  - One user can write many reviews
  - userId in ReviewEntity references User.id

Food (1) ─────────────────── (Many) Review (Example Feature)
  - One food can have many reviews
  - foodId in ReviewEntity references Food.id
```

---

## 🗄️ Database Collections Schema

### 1. **users Collection**
```json
{
  _id: ObjectId("..."),
  name: String,
  email: String (unique, indexed),
  password: String (bcrypt hashed),
  createdDate: ISODate (optional),
  updatedDate: ISODate (optional)
}
```

**Documents Example:**
```json
{
  "_id": ObjectId("507f1f77bcf86cd799439011"),
  "name": "John Doe",
  "email": "john@example.com",
  "password": "$2a$10$...(bcrypted password)..."
}
```

**Indexes:**
```
db.users.createIndex({ "email": 1 }, { unique: true })
```

**Field Descriptions:**
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| _id | ObjectId | Unique document identifier | Auto-generated |
| name | String | User's full name | Required |
| email | String | User's email address | Required, Unique |
| password | String | Hashed password (BCrypt) | Required |

---

### 2. **food Collection**
```json
{
  _id: ObjectId("..."),
  name: String,
  description: String,
  price: Double,
  category: String,
  imageUrl: String,
  isAvailable: Boolean (optional),
  createdDate: ISODate (optional),
  updatedDate: ISODate (optional)
}
```

**Documents Example:**
```json
{
  "_id": ObjectId("507f1f77bcf86cd799439012"),
  "name": "Margherita Pizza",
  "description": "Fresh tomato, mozzarella, and basil pizza",
  "price": 299.99,
  "category": "Pizza",
  "imageUrl": "https://foodingo-bucket.s3.amazonaws.com/uuid.jpg",
  "isAvailable": true
}
```

**Indexes:**
```
db.food.createIndex({ "category": 1 })
db.food.createIndex({ "name": "text" }) // for search
```

**Field Descriptions:**
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| _id | ObjectId | Unique food identifier | Auto-generated |
| name | String | Food item name | Required |
| description | String | Detailed description | Required |
| price | Double | Price in INR | Required, > 0 |
| category | String | Food category | Required (Pizza, Burger, etc.) |
| imageUrl | String | AWS S3 image URL | Required |
| isAvailable | Boolean | Availability status | Optional, default: true |

---

### 3. **carts Collection**
```json
{
  _id: ObjectId("..."),
  userId: String (reference to users._id),
  items: {
    foodId1: Integer (quantity),
    foodId2: Integer (quantity),
    ...
  },
  createdDate: ISODate (optional),
  updatedDate: ISODate (optional)
}
```

**Documents Example:**
```json
{
  "_id": ObjectId("507f1f77bcf86cd799439013"),
  "userId": "507f1f77bcf86cd799439011",
  "items": {
    "507f1f77bcf86cd799439012": 2,
    "507f1f77bcf86cd799439014": 1,
    "507f1f77bcf86cd799439015": 3
  }
}
```

**Indexes:**
```
db.carts.createIndex({ "userId": 1 }, { unique: true })
```

**Field Descriptions:**
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| _id | ObjectId | Unique cart identifier | Auto-generated |
| userId | String | Reference to user | Required, Unique |
| items | Object | Map of foodId → quantity | foodId: integer pairs |

**Cart Items Structure:**
```
items: {
  "foodId": quantity,
  "507f1f77bcf86cd799439012": 2,  // 2 units of this food
  "507f1f77bcf86cd799439014": 1   // 1 unit of this food
}
```

---

### 4. **orders Collection**
```json
{
  _id: ObjectId("..."),
  userId: String (reference to users._id),
  userAddress: String,
  phoneNumber: String,
  email: String,
  orderedItems: [
    {
      foodId: String,
      foodName: String,
      quantity: Integer,
      price: Double,
      subtotal: Double
    }
  ],
  amount: Double (total amount in INR),
  paymentStatus: String (pending, paid, failed),
  razorpayOrderId: String,
  razorpayPaymentId: String (after successful payment),
  razorpaySignature: String (for verification),
  orderStatus: String (pending, processing, delivered, cancelled),
  createdDate: ISODate,
  updatedDate: ISODate
}
```

**Documents Example:**
```json
{
  "_id": ObjectId("507f1f77bcf86cd799439016"),
  "userId": "507f1f77bcf86cd799439011",
  "userAddress": "123 Main St, City, State 12345",
  "phoneNumber": "9876543210",
  "email": "john@example.com",
  "orderedItems": [
    {
      "foodId": "507f1f77bcf86cd799439012",
      "foodName": "Margherita Pizza",
      "quantity": 2,
      "price": 299.99,
      "subtotal": 599.98
    }
  ],
  "amount": 599.98,
  "paymentStatus": "paid",
  "razorpayOrderId": "order_1234567890",
  "razorpayPaymentId": "pay_1234567890",
  "razorpaySignature": "signature_hash",
  "orderStatus": "processing",
  "createdDate": ISODate("2024-02-19T10:00:00Z"),
  "updatedDate": ISODate("2024-02-19T10:05:00Z")
}
```

**Indexes:**
```
db.orders.createIndex({ "userId": 1 })
db.orders.createIndex({ "createdDate": -1 })
db.orders.createIndex({ "paymentStatus": 1 })
db.orders.createIndex({ "orderStatus": 1 })
```

**Field Descriptions:**
| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| _id | ObjectId | Unique order identifier | Auto-generated |
| userId | String | Reference to user | Required, Indexed |
| userAddress | String | Delivery address | Required |
| phoneNumber | String | Contact phone | Required |
| email | String | User email | Required |
| orderedItems | Array | List of ordered food items | Required, non-empty |
| amount | Double | Total order amount | Required, > 0 |
| paymentStatus | String | Payment status | "pending", "paid", "failed" |
| razorpayOrderId | String | Razorpay order ID | Auto-generated |
| razorpayPaymentId | String | Razorpay payment ID | Generated after payment |
| razorpaySignature | String | Payment signature | For verification |
| orderStatus | String | Order fulfillment status | "pending", "processing", "delivered", "cancelled" |
| createdDate | ISODate | Order creation time | Auto-generated |
| updatedDate | ISODate | Last update time | Auto-generated |

**OrderItem Structure:**
```
orderedItems: [
  {
    foodId: String,      // Reference to food
    foodName: String,    // Denormalized for display
    quantity: Integer,   // Units ordered
    price: Double,       // Unit price at time of order
    subtotal: Double     // quantity × price
  }
]
```

---

### 5. **reviews Collection** (Example - Future Feature)
```json
{
  _id: ObjectId("..."),
  foodId: String (reference to food._id),
  userId: String (reference to users._id),
  rating: Integer (1-5),
  comment: String,
  createdDate: ISODate,
  updatedDate: ISODate
}
```

**Indexes:**
```
db.reviews.createIndex({ "foodId": 1 })
db.reviews.createIndex({ "userId": 1 })
db.reviews.createIndex({ "createdDate": -1 })
```

---

## 📋 Data Type Reference

| MongoDB Type | Java Type | Usage |
|-------------|-----------|-------|
| ObjectId | String | Unique identifiers |
| String | String | Text data |
| Int32/Int64 | Integer/Long | Numbers |
| Double | Double | Decimal numbers (prices) |
| Boolean | Boolean | True/False values |
| ISODate | LocalDateTime | Timestamps |
| Array | List | Collections of items |
| Document | Object | Nested objects |

---

## 🔗 Relationship Types in This Application

### 1. One-to-Many: User → Orders
- One user can have many orders
- Cannot have one order without a user
- Handle by storing `userId` in OrderEntity

### 2. One-to-Many: User → Cart (optional)
- One user has at most one active cart
- Store `userId` in CartEntity
- Use unique index on `userId`

### 3. Many-to-Many: Food ↔ Orders
- Many foods can be in one order
- One food can be in many orders
- Handle by storing orderedItems array with foodId references
- Denormalize foodName and price in OrderItem to maintain historical data

### 4. Many-to-Many: Food ↔ Carts
- Many foods can be in one cart
- One food can be in many carts
- Handle by storing items map {foodId → quantity}

---

## 💾 Collection Size & Performance Considerations

### Expected Document Sizes
- **users**: ~200 bytes per document
- **food**: ~400 bytes per document
- **carts**: ~300 bytes per document
- **orders**: ~800 bytes per document

### Growth Projections (Example)
```
Assuming 1 million users:
- users: 200 MB
- food: 200 items × 400 bytes = 80 KB
- carts: 500k active carts × 300 bytes = 150 MB
- orders: 10 million orders × 800 bytes = 8 GB
```

### Recommended Indexes
```javascript
// Create all necessary indexes
db.users.createIndex({ email: 1 }, { unique: true });
db.carts.createIndex({ userId: 1 }, { unique: true });
db.orders.createIndex({ userId: 1 });
db.orders.createIndex({ createdDate: -1 });
db.orders.createIndex({ paymentStatus: 1 });
db.food.createIndex({ category: 1 });
db.reviews.createIndex({ foodId: 1 });
db.reviews.createIndex({ userId: 1 });
```

---

## 🔍 MongoDB Query Examples

### User Queries
```javascript
// Find user by email
db.users.findOne({ email: "john@example.com" })

// Count total users
db.users.countDocuments()
```

### Food Queries
```javascript
// Find all foods in category
db.food.find({ category: "Pizza" })

// Find food by ID
db.food.findOne({ _id: ObjectId("...") })

// Find available foods
db.food.find({ isAvailable: true })
```

### Cart Queries
```javascript
// Find user's cart
db.carts.findOne({ userId: "507f1f77bcf86cd799439011" })

// Update cart items
db.carts.updateOne(
  { userId: "507f1f77bcf86cd799439011" },
  { $set: { "items.foodId": 2 } }
)
```

### Order Queries
```javascript
// Find user's orders
db.orders.find({ userId: "507f1f77bcf86cd799439011" }).sort({ createdDate: -1 })

// Find orders by payment status
db.orders.find({ paymentStatus: "paid" })

// Find orders by order status
db.orders.find({ orderStatus: "pending" })

// Count orders by user
db.orders.countDocuments({ userId: "507f1f77bcf86cd799439011" })

// Find recent orders (last 30 days)
db.orders.find({
  createdDate: {
    $gte: new Date(new Date().setDate(new Date().getDate() - 30))
  }
})

// Aggregate total revenue
db.orders.aggregate([
  { $match: { paymentStatus: "paid" } },
  { $group: { _id: null, totalRevenue: { $sum: "$amount" } } }
])
```

---

## 🛡️ Data Integrity Rules

1. **User Authentication**
   - Email must be unique and indexed
   - Password must always be hashed before storage

2. **Cart Management**
   - Should have unique userId (one active cart per user)
   - Items quantities must be positive integers
   - Clearing cart deletes entire document

3. **Order Management**
   - Cannot have empty orderedItems
   - Amount must match sum of item subtotals
   - Payment status and order status follow specific workflows

4. **Referential Integrity**
   - userId in orders/carts must reference valid user
   - foodId must reference valid food item
   - Deleting user should ideally delete/archive related orders

---

## 📝 Migration Scripts (if needed)

### Add new field to all orders
```javascript
db.orders.updateMany({}, { $set: { isArchived: false } })
```

### Convert DateTime format
```javascript
db.orders.updateMany({}, [
  { $set: { createdDate: new Date() } }
])
```

### Archive old orders
```javascript
db.orders.updateMany(
  { createdDate: { $lt: new Date("2023-01-01") } },
  { $set: { isArchived: true } }
)
```

