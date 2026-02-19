# Foodingo - Quick Reference Guide

## 📌 Project Summary

**Foodingo** is a full-stack food ordering platform with:
- **Backend**: Spring Boot 3.4.4 with Java 17
- **Database**: MongoDB (NoSQL)
- **Authentication**: JWT with 10-hour expiry
- **Payment**: Razorpay integration
- **Storage**: AWS S3 for images
- **Port**: 8080

---

## 🗂️ File Navigation

| Document | Purpose |
|----------|---------|
| [APPLICATION_ARCHITECTURE.md](APPLICATION_ARCHITECTURE.md) | Complete app flow, tech stack, architecture diagram, developer guide for adding features |
| [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) | ER diagram, MongoDB schema, collections structure, relationships, indexes, sample queries |
| [API_ENDPOINTS.md](API_ENDPOINTS.md) | All REST endpoints, request/response formats, examples, error codes |
| [DEVELOPER_GUIDE.md](DEVELOPER_GUIDE.md) | Setup instructions, project structure, coding patterns, debugging tips, Docker deployment |
| [USER_JOURNEY_AND_DATA_FLOW.md](USER_JOURNEY_AND_DATA_FLOW.md) | Complete user flows, registration to checkout, security flow, visual diagrams |

---

## 🏗️ Database Collections Quick View

```
┌─────────────────────────────────────────────────────────────┐
│                 MONGODB COLLECTIONS                          │
└─────────────────────────────────────────────────────────────┘

USERS COLLECTION
├─ _id: ObjectId
├─ name: String
├─ email: String (unique)
└─ password: String (hashed)

FOOD COLLECTION
├─ _id: ObjectId
├─ name: String
├─ description: String
├─ price: Double
├─ category: String
└─ imageUrl: String (AWS S3)

CARTS COLLECTION
├─ _id: ObjectId
├─ userId: String (reference to users)
└─ items: {foodId: quantity, ...}

ORDERS COLLECTION
├─ _id: ObjectId
├─ userId: String (reference to users)
├─ userAddress: String
├─ phoneNumber: String
├─ email: String
├─ orderedItems: Array (with foodName, qty, price)
├─ amount: Double
├─ paymentStatus: String (pending/paid/failed)
├─ razorpayOrderId: String
├─ razorpayPaymentId: String
├─ orderStatus: String (pending/processing/delivered)
├─ createdDate: ISODate
└─ updatedDate: ISODate
```

---

## 🔑 Key API Endpoints

### Authentication (No JWT Needed)
```
POST /api/user/register          → Create account
POST /api/user/login             → Get JWT token
```

### Food Catalog (No JWT Needed)
```
GET  /api/foods                  → List all foods
GET  /api/foods/{id}             → Get food details
POST /api/foods/add              → Add food (Admin)
DELETE /api/foods/delete/{id}    → Delete food (Admin)
```

### Shopping Cart (JWT Required)
```
POST /api/cart                   → Add to cart
GET  /api/cart                   → View cart
POST /api/cart/remove            → Decrease quantity
DELETE /api/cart/delete-cart     → Remove item
DELETE /api/cart/delete          → Clear cart
```

### Orders & Payment (JWT Required)
```
POST /api/orders/create          → Create order + Razorpay
POST /api/orders/verify          → Verify payment
GET  /api/orders                 → Get user's orders
GET  /api/orders/{id}            → Get order details
DELETE /api/orders/{id}          → Delete order
GET  /api/orders/all             → All orders (Admin)
PATCH /api/orders/status/{id}    → Update status (Admin)
```

---

## 🔐 Authentication Pattern

### Getting JWT Token
```bash
curl -X POST http://localhost:8080/api/user/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"pass123"}'

Response:
{
  "email": "user@example.com",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Using JWT Token
```bash
curl -X GET http://localhost:8080/api/cart \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

### Token Details
- **Algorithm**: HS256 (HMAC with SHA-256)
- **Secret**: Stored in environment variable `JWT_SECRET`
- **Expiration**: 10 hours from issue
- **Subject**: User email address

---

## 📋 Request/Response Templates

### Add to Cart
```
REQUEST:
POST /api/cart
Authorization: Bearer <token>
Content-Type: application/json
{
  "foodId": "507f1f77bcf86cd799439012"
}

RESPONSE (200 OK):
{
  "id": "507f1f77bcf86cd799439016",
  "userId": "507f1f77bcf86cd799439011",
  "items": {
    "507f1f77bcf86cd799439012": 2
  }
}
```

### Create Order
```
REQUEST:
POST /api/orders/create
Authorization: Bearer <token>
Content-Type: application/json
{
  "userAddress": "123 Main St, City",
  "phoneNumber": "9876543210",
  "email": "user@example.com",
  "orderedItems": [
    {
      "foodId": "507f1f77bcf86cd799439012",
      "foodName": "Pizza",
      "quantity": 2,
      "price": 299.99,
      "subtotal": 599.98
    }
  ],
  "amount": 599.98
}

RESPONSE (201 CREATED):
{
  "id": "507f1f77bcf86cd799439017",
  "razorpayOrderId": "order_1234567890",
  "paymentStatus": "pending",
  "amount": 599.98
}
```

### Verify Payment
```
REQUEST:
POST /api/orders/verify
Authorization: Bearer <token>
Content-Type: application/json
{
  "razorpay_order_id": "order_1234567890",
  "razorpay_payment_id": "pay_1234567890",
  "razorpay_signature": "9ef4dffbfd84f1318f6739a3ce19f9d85851857ae648f114332d8401e0949a3d"
}

RESPONSE (200 OK):
(Empty body - order status updated to paid)
```

---

## 🛠️ Environment Variables Required

```bash
# Database
MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/foodingo

# Security
JWT_SECRET=your-secret-key-must-be-at-least-32-characters-long

# Payment Gateway
RAZORPAY_KEY=rzp_test_xxxxx
RAZORPAY_SECRET=zzzzzzzzzzzzzzzzzzzzzzz

# File Storage
AWS_ACCESS_KEY=AKIAIOSFODNN7EXAMPLE
AWS_SECRET_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
AWS_S3_BUCKET=my-foodingo-bucket
AWS_REGION=ap-south-1

# Server
SERVER_PORT=8080 (optional, default 8080)
```

---

## 📊 Key Relationships

```
User (1) ──╌─ (Many) Order
   │       └─ Each user can have multiple orders
   │
   ├─ (1) Cart ──╌─ (Many) Food items
   │       └─ One user, one active cart
   │
   └─ (Many) Reviews (optional feature)
       └─ User can write reviews for foods


Food (1) ──╌─ (Many) Orders
   └─ One food can appear in many orders

Food (1) ──╌─ (Many) Cart Items
   └─ One food can be in many carts
```

---

## 🔄 Payment Status Workflow

```
Order Created
    ↓
paymentStatus = "pending"
orderStatus = "pending"
    ↓
User Opens Razorpay Modal
    ↓
        ┌─────────────────┬──────────────────┐
        │                 │                  │
    SUCCESS           PENDING           FAILED
        │                 │                  │
        ▼                 ▼                  ▼
 User verifies      (Timeout)      Order stays pending
 /verify endpoint       │           User can retry OR
        │               ▼           DELETE order
    paymentStatus   (Expires)
    = "paid"            │
    orderStatus         ▼
    = "pending"    Order abandoned
    (Admin can         Payment not
     update)          verified
```

---

## 📈 Order Status Workflow

```
Order Created (paymentStatus = paid)
    ↓
orderStatus = "pending"    (Awaiting processing)
    ↓
    ▼
orderStatus = "processing" (Preparing food)
    ↓
    ▼
orderStatus = "delivered"  (Delivered to customer)

OR at any point ↓
orderStatus = "cancelled"  (Order cancelled)
```

---

## 💻 Project Setup Checklist

- [ ] JDK 17 installed
- [ ] Maven installed
- [ ] MongoDB connection available
- [ ] Environment variables set
- [ ] AWS S3 bucket created
- [ ] Razorpay account configured
- [ ] JWT_SECRET generated (32+ characters)
- [ ] Project built: `mvn clean install`
- [ ] Server running: `mvn spring-boot:run`
- [ ] Test endpoint: `curl http://localhost:8080/api/foods`

---

## 🚀 Common Developer Tasks

### Add a New Food Item
```bash
curl -X POST http://localhost:8080/api/foods/add \
  -H "Authorization: Bearer <admin-token>" \
  -F "food={\"name\":\"Burger\",\"description\":\"Beef burger\",\"price\":199,\"category\":\"Burger\"}" \
  -F "file=@image.jpg"
```

### Get User's Cart
```bash
curl -X GET http://localhost:8080/api/cart \
  -H "Authorization: Bearer <user-token>"
```

### View All Orders (Admin)
```bash
curl -X GET http://localhost:8080/api/orders/all \
  -H "Authorization: Bearer <admin-token>"
```

### Update Order Status (Admin)
```bash
curl -X PATCH "http://localhost:8080/api/orders/507f.../status?status=delivered" \
  -H "Authorization: Bearer <admin-token>"
```

---

## 🐛 Debugging Checklist

- [ ] Check MongoDB connection: `show databases` in MongoDB shell
- [ ] Verify JWT token: Decode at https://jwt.io
- [ ] Check user exists: `db.users.findOne({email: "..."})`
- [ ] Verify cart: `db.carts.findOne({userId: "..."})`
- [ ] Check orders: `db.orders.find({userId: "..."})`
- [ ] Test endpoints: Use Postman or cURL
- [ ] Check logs: Maven console for error messages
- [ ] Verify AWS S3: Check bucket for uploaded images
- [ ] Test Razorpay: Use test credentials

---

## 📚 Documentation Structure

```
Root Directory
│
├─ APPLICATION_ARCHITECTURE.md  (Read this first!)
│  └─ Tech stack, app flow, adding features
│
├─ DATABASE_SCHEMA.md
│  └─ MongoDB structure, ER diagram, indexes
│
├─ API_ENDPOINTS.md
│  └─ All endpoints, request/response examples
│
├─ DEVELOPER_GUIDE.md
│  └─ Setup, project structure, debugging
│
└─ USER_JOURNEY_AND_DATA_FLOW.md
   └─ User flows, security flow, visual diagrams
```

---

## 🎓 Learning Path for New Developers

**Day 1: Setup & Understanding**
1. Read [APPLICATION_ARCHITECTURE.md](APPLICATION_ARCHITECTURE.md)
2. Follow setup in [DEVELOPER_GUIDE.md](DEVELOPER_GUIDE.md)
3. Run the application locally

**Day 2: Database & API**
1. Study [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md)
2. Explore MongoDB collections
3. Review [API_ENDPOINTS.md](API_ENDPOINTS.md)

**Day 3: User Flows & Security**
1. Read [USER_JOURNEY_AND_DATA_FLOW.md](USER_JOURNEY_AND_DATA_FLOW.md)
2. Test authentication flow
3. Understand JWT validation

**Day 4: Add a Feature**
1. Follow "Adding a New Feature" in [APPLICATION_ARCHITECTURE.md](APPLICATION_ARCHITECTURE.md)
2. Create a simple feature (e.g., reviews)
3. Test with cURL/Postman

---

## ⚡ Quick Commands

```bash
# Setup
mvn clean install

# Build only
mvn clean build

# Run locally
mvn spring-boot:run

# Build Docker image
docker build -t foodingo:latest .

# Run Docker container
docker run -p 8080:8080 \
  -e MONGODB_URI="..." \
  -e JWT_SECRET="..." \
  foodingo:latest

# Check if running
curl http://localhost:8080/api/foods

# View logs (if running in background)
docker logs <container-id>
```

---

## 🔗 External Resources

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [JWT Introduction](https://jwt.io/introduction)
- [AWS SDK for Java](https://docs.aws.amazon.com/sdk-for-java/)
- [Razorpay Documentation](https://razorpay.com/docs/)
- [Spring Security](https://spring.io/projects/spring-security)

---

## 📞 Support & Troubleshooting

### Common Issues

**Issue**: Can't connect to MongoDB
- Check `MONGODB_URI` is set correctly
- Verify MongoDB instance is running
- Check network access (if cloud MongoDB)

**Issue**: JWT token not working
- Ensure `Authorization: Bearer <token>` format
- Check token hasn't expired (10 hours)
- Verify `JWT_SECRET` is set

**Issue**: AWS S3 upload fails
- Verify credentials are correct
- Check bucket exists
- Ensure bucket is public for images

**Issue**: Razorpay integration fails
- Verify test credentials
- Check amount format (correct currency)
- Ensure payment webhook is configured

---

**Start with [APPLICATION_ARCHITECTURE.md](APPLICATION_ARCHITECTURE.md) for complete understanding!** 🚀

