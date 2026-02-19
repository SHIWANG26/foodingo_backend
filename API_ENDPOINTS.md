# Foodingo API Endpoints Documentation

## 🔑 Authentication Header

All protected endpoints require:
```
Authorization: Bearer <jwt_token>
```

Obtain JWT token by logging in via `/api/user/login`

---

## 🔐 Authentication Endpoints

### 1. User Registration
**Endpoint:** `POST /api/user/register`

**Protection:** ❌ Not Protected (Public)

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "securePassword123"
}
```

**Response:** `200 OK`
```json
{
  "userId": "507f1f77bcf86cd799439011",
  "message": "User registered successfully",
  "userResponse": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

**Error Responses:**
- `400 Bad Request`: Invalid email format or missing fields
- `409 Conflict`: Email already registered

---

### 2. User Login
**Endpoint:** `POST /api/user/login`

**Protection:** ❌ Not Protected (Public)

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "securePassword123"
}
```

**Response:** `200 OK`
```json
{
  "email": "john@example.com",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Token Details:**
- **Type**: JWT (JSON Web Token)
- **Algorithm**: HS256
- **Expiration**: 10 hours from issue time
- **Payload**: Contains user email (subject)

**Error Responses:**
- `400 Bad Request`: Invalid credentials
- `401 Unauthorized`: Email or password incorrect

---

## 🍜 Food Endpoints

### 1. Get All Foods
**Endpoint:** `GET /api/foods`

**Protection:** ❌ Not Protected

**Query Parameters:** None

**Response:** `200 OK`
```json
[
  {
    "id": "507f1f77bcf86cd799439012",
    "name": "Margherita Pizza",
    "description": "Fresh tomato, mozzarella, and basil pizza",
    "price": 299.99,
    "category": "Pizza",
    "imageUrl": "https://foodingo-bucket.s3.amazonaws.com/uuid.jpg"
  },
  {
    "id": "507f1f77bcf86cd799439013",
    "name": "Cheese Burger",
    "description": "Juicy beef patty with melted cheese",
    "price": 199.99,
    "category": "Burger",
    "imageUrl": "https://foodingo-bucket.s3.amazonaws.com/uuid2.jpg"
  }
]
```

**Error Responses:**
- `500 Internal Server Error`: Database connection issue

---

### 2. Get Food by ID
**Endpoint:** `GET /api/foods/{id}`

**Protection:** ❌ Not Protected

**Path Parameters:**
- `id` (String, required): Unique food identifier

**Response:** `200 OK`
```json
{
  "id": "507f1f77bcf86cd799439012",
  "name": "Margherita Pizza",
  "description": "Fresh tomato, mozzarella, and basil pizza",
  "price": 299.99,
  "category": "Pizza",
  "imageUrl": "https://foodingo-bucket.s3.amazonaws.com/uuid.jpg"
}
```

**Error Responses:**
- `400 Bad Request`: Invalid food ID
- `404 Not Found`: Food not found

---

### 3. Add Food (Admin Only)
**Endpoint:** `POST /api/foods/add`

**Protection:** ✅ Protected (JWT Required)

**Content-Type:** `multipart/form-data`

**Request Parameters:**
- `food` (String, required): JSON string of FoodRequest
- `file` (File, required): Image file to upload

**FoodRequest JSON Structure:**
```json
{
  "name": "Tandoori Chicken",
  "description": "Spiced marinated chicken",
  "price": 349.99,
  "category": "Indian"
}
```

**Example cURL:**
```bash
curl -X POST http://localhost:8080/api/foods/add \
  -H "Authorization: Bearer <jwt_token>" \
  -F "food={\"name\":\"Pizza\",\"description\":\"Test\",\"price\":299,\"category\":\"Pizza\"}" \
  -F "file=@image.jpg"
```

**Response:** `201 Created`
```json
{
  "id": "507f1f77bcf86cd799439014",
  "name": "Tandoori Chicken",
  "description": "Spiced marinated chicken",
  "price": 349.99,
  "category": "Indian",
  "imageUrl": "https://foodingo-bucket.s3.amazonaws.com/uuid3.jpg"
}
```

**Error Responses:**
- `400 Bad Request`: Invalid JSON format
- `401 Unauthorized`: Invalid or missing JWT token
- `500 Internal Server Error`: File upload failed

---

### 4. Delete Food (Admin Only)
**Endpoint:** `DELETE /api/foods/delete/{id}`

**Protection:** ✅ Protected (JWT Required)

**Path Parameters:**
- `id` (String, required): Unique food identifier

**Response:** `200 OK`
```json
{
  "id": "507f1f77bcf86cd799439014",
  "name": "Tandoori Chicken",
  "message": "Food deleted successfully"
}
```

**Error Responses:**
- `401 Unauthorized`: Missing JWT token
- `404 Not Found`: Food not found

---

## 🛒 Cart Endpoints

### 1. Add Item to Cart
**Endpoint:** `POST /api/cart`

**Protection:** ✅ Protected (JWT Required)

**Request Body:**
```json
{
  "foodId": "507f1f77bcf86cd799439012"
}
```

**Response:** `200 OK`
```json
{
  "id": "507f1f77bcf86cd799439016",
  "userId": "507f1f77bcf86cd799439011",
  "items": {
    "507f1f77bcf86cd799439012": 2,
    "507f1f77bcf86cd799439013": 1
  }
}
```

**Behavior:**
- If food already in cart, increment quantity
- If cart doesn't exist, create new cart
- Auto-extracts userId from JWT token

**Error Responses:**
- `400 Bad Request`: Missing foodId
- `401 Unauthorized`: Missing JWT token
- `404 Not Found`: Food ID not found

---

### 2. Get User's Cart
**Endpoint:** `GET /api/cart`

**Protection:** ✅ Protected (JWT Required)

**Response:** `200 OK`
```json
{
  "id": "507f1f77bcf86cd799439016",
  "userId": "507f1f77bcf86cd799439011",
  "items": {
    "507f1f77bcf86cd799439012": 2,
    "507f1f77bcf86cd799439013": 1
  }
}
```

**Note:** Returns empty cart if user has no cart yet

**Error Responses:**
- `401 Unauthorized`: Missing JWT token

---

### 3. Remove Item from Cart (Decrement Quantity)
**Endpoint:** `POST /api/cart/remove`

**Protection:** ✅ Protected (JWT Required)

**Request Body:**
```json
{
  "foodId": "507f1f77bcf86cd799439012"
}
```

**Behavior:**
- If quantity > 1: Decrements by 1
- If quantity = 1: Removes item from cart
- Cart object remains even if empty

**Response:** `200 OK`
```json
{
  "id": "507f1f77bcf86cd799439016",
  "userId": "507f1f77bcf86cd799439011",
  "items": {
    "507f1f77bcf86cd799439012": 1,
    "507f1f77bcf86cd799439013": 1
  }
}
```

**Error Responses:**
- `400 Bad Request`: Missing foodId
- `401 Unauthorized`: Missing JWT token
- `404 Not Found`: Cart not found

---

### 4. Delete Item from Cart (Complete Removal)
**Endpoint:** `DELETE /api/cart/delete-cart`

**Protection:** ✅ Protected (JWT Required)

**Request Body:**
```json
{
  "foodId": "507f1f77bcf86cd799439012"
}
```

**Behavior:**
- Completely removes item from cart regardless of quantity
- Different from `/remove` which decrements by 1

**Response:** `200 OK`
```json
{
  "message": "Cart is Deleted"
}
```

**Error Responses:**
- `401 Unauthorized`: Missing JWT token
- `404 Not Found`: Cart not found

---

### 5. Clear Entire Cart
**Endpoint:** `DELETE /api/cart/delete`

**Protection:** ✅ Protected (JWT Required)

**Response:** `200 OK`
```json
{
  "message": "Cart is Deleted"
}
```

**Behavior:**
- Deletes entire cart document
- User must recreate cart next time they add items

**Error Responses:**
- `401 Unauthorized`: Missing JWT token

---

## 📦 Order Endpoints

### 1. Create Order & Initiate Payment
**Endpoint:** `POST /api/orders/create`

**Protection:** ✅ Protected (JWT Required)

**Request Body:**
```json
{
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
  "amount": 599.98
}
```

**Response:** `201 Created`
```json
{
  "id": "507f1f77bcf86cd799439017",
  "userId": "507f1f77bcf86cd799439011",
  "userAddress": "123 Main St, City, State 12345",
  "phoneNumber": "9876543210",
  "email": "john@example.com",
  "orderedItems": [...],
  "amount": 599.98,
  "paymentStatus": "pending",
  "razorpayOrderId": "order_1234567890",
  "orderStatus": "pending",
  "createdDate": "2024-02-19T10:00:00Z"
}
```

**Process Flow:**
1. Saves order with status "pending"
2. Creates Razorpay order via Razorpay API
3. Returns Razorpay order ID to frontend
4. Frontend opens Razorpay payment modal
5. User completes payment in modal

**Error Responses:**
- `400 Bad Request`: Invalid request data
- `401 Unauthorized`: Missing JWT token
- `500 Internal Server Error`: Razorpay API error

---

### 2. Verify Payment
**Endpoint:** `POST /api/orders/verify`

**Protection:** ✅ Protected (JWT Required)

**Request Body:**
```json
{
  "razorpay_order_id": "order_1234567890",
  "razorpay_payment_id": "pay_1234567890",
  "razorpay_signature": "9ef4dffbfd84f1318f6739a3ce19f9d85851857ae648f114332d8401e0949a3d"
}
```

**Response:** `200 OK` (Empty body)

**Process Flow:**
1. Validates payment signature using Razorpay secret
2. If valid: Updates order status to "paid"
3. If valid: Clears user's cart
4. If invalid: Throws exception

**Error Responses:**
- `400 Bad Request`: Invalid payment data
- `401 Unauthorized`: Missing JWT token
- `500 Internal Server Error`: Payment verification failed

---

### 3. Get User's Orders
**Endpoint:** `GET /api/orders`

**Protection:** ✅ Protected (JWT Required)

**Query Parameters:** None

**Response:** `200 OK`
```json
[
  {
    "id": "507f1f77bcf86cd799439017",
    "userId": "507f1f77bcf86cd799439011",
    "userAddress": "123 Main St, City, State 12345",
    "phoneNumber": "9876543210",
    "email": "john@example.com",
    "orderedItems": [...],
    "amount": 599.98,
    "paymentStatus": "paid",
    "orderStatus": "processing",
    "createdDate": "2024-02-19T10:00:00Z"
  }
]
```

**Note:** Returns only orders of authenticated user

**Error Responses:**
- `401 Unauthorized`: Missing JWT token

---

### 4. Get Order by ID
**Endpoint:** `GET /api/orders/{orderId}`

**Protection:** ✅ Protected (JWT Required)

**Path Parameters:**
- `orderId` (String, required): Unique order identifier

**Response:** `200 OK`
```json
{
  "id": "507f1f77bcf86cd799439017",
  "userId": "507f1f77bcf86cd799439011",
  "userAddress": "123 Main St, City, State 12345",
  "phoneNumber": "9876543210",
  "email": "john@example.com",
  "orderedItems": [...],
  "amount": 599.98,
  "paymentStatus": "paid",
  "orderStatus": "processing",
  "createdDate": "2024-02-19T10:00:00Z"
}
```

**Error Responses:**
- `401 Unauthorized`: Missing JWT token
- `404 Not Found`: Order not found

---

### 5. Delete Order
**Endpoint:** `DELETE /api/orders/{orderId}`

**Protection:** ✅ Protected (JWT Required)

**Path Parameters:**
- `orderId` (String, required): Unique order identifier

**Response:** `204 No Content`

**Error Responses:**
- `401 Unauthorized`: Missing JWT token
- `404 Not Found`: Order not found

---

## 👨‍💼 Admin-Only Endpoints

### 1. Get All Orders (All Users)
**Endpoint:** `GET /api/orders/all`

**Protection:** ✅ Protected (JWT Required)

**Note:** No authorization check implemented (should be added for production)

**Response:** `200 OK`
```json
[
  {
    "id": "507f1f77bcf86cd799439017",
    "userId": "507f1f77bcf86cd799439011",
    ...
  },
  {
    "id": "507f1f77bcf86cd799439018",
    "userId": "507f1f77bcf86cd799439012",
    ...
  }
]
```

---

### 2. Update Order Status
**Endpoint:** `PATCH /api/orders/status/{orderId}`

**Protection:** ✅ Protected (JWT Required)

**Path Parameters:**
- `orderId` (String, required): Unique order identifier

**Query Parameters:**
- `status` (String, required): New order status
  - Valid values: `pending`, `processing`, `delivered`, `cancelled`

**Example:** `PATCH /api/orders/status/507f1f77bcf86cd799439017?status=delivered`

**Response:** `200 OK` (Empty body)

**Error Responses:**
- `401 Unauthorized`: Missing JWT token
- `404 Not Found`: Order not found
- `400 Bad Request`: Invalid status value

---

## 📊 Status Values Reference

### Payment Status (paymentStatus)
| Status | Meaning |
|--------|---------|
| `pending` | Order created, awaiting payment |
| `paid` | Payment completed successfully |
| `failed` | Payment failed or cancelled |

### Order Status (orderStatus)
| Status | Meaning |
|--------|---------|
| `pending` | Order received, awaiting processing |
| `processing` | Order being prepared |
| `delivered` | Order delivered to customer |
| `cancelled` | Order cancelled |

---

## 🧪 Testing with cURL Examples

### Login and Get Token
```bash
curl -X POST http://localhost:8080/api/user/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'
```

### Add Item to Cart
```bash
curl -X POST http://localhost:8080/api/cart \
  -H "Authorization: Bearer eyJhbGci..." \
  -H "Content-Type: application/json" \
  -d '{
    "foodId": "507f1f77bcf86cd799439012"
  }'
```

### Get All Foods
```bash
curl -X GET http://localhost:8080/api/foods \
  -H "Content-Type: application/json"
```

### Create Order
```bash
curl -X POST http://localhost:8080/api/orders/create \
  -H "Authorization: Bearer eyJhbGci..." \
  -H "Content-Type: application/json" \
  -d '{
    "userAddress": "123 Main St",
    "phoneNumber": "9876543210",
    "email": "john@example.com",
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
  }'
```

### Verify Payment
```bash
curl -X POST http://localhost:8080/api/orders/verify \
  -H "Authorization: Bearer eyJhbGci..." \
  -H "Content-Type: application/json" \
  -d '{
    "razorpay_order_id": "order_1234567890",
    "razorpay_payment_id": "pay_1234567890",
    "razorpay_signature": "9ef4dffbfd84f1318f6739a3ce19f9d85851857ae648f114332d8401e0949a3d"
  }'
```

---

## 📝 Common Error Status Codes

| Code | Meaning | Common Causes |
|------|---------|---------------|
| `200` | OK | Successful request |
| `201` | Created | Resource successfully created |
| `204` | No Content | Successful request with no response body |
| `400` | Bad Request | Invalid request format or missing fields |
| `401` | Unauthorized | Missing or invalid JWT token |
| `403` | Forbidden | Insufficient permissions |
| `404` | Not Found | Resource not found |
| `409` | Conflict | Resource already exists (e.g., duplicate email) |
| `500` | Server Error | Unexpected server error |

