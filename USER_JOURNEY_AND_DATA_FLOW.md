# Foodingo Complete User Journey & Data Flow Diagrams

## 📊 User Registration & Login Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        USER REGISTRATION FLOW                            │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────┐
│  CLIENT  │
│  (Web)   │
└────┬─────┘
     │
     │ POST /api/user/register
     │ {"name": "John", "email": "john@ex.com", "password": "pass123"}
     │
     ▼
┌──────────────────────────────────────────┐
│   UserController.register()              │
│   - Receives user data                   │
└────┬─────────────────────────────────────┘
     │
     │ Calls
     │
     ▼
┌──────────────────────────────────────────┐
│   UserServiceImpl.registerUser()          │
│   - Validate input data                  │
│   - Check if email exists                │
│   - Hash password with BCrypt            │
└────┬─────────────────────────────────────┘
     │
     │ Saves
     │
     ▼
┌──────────────────────────────────────────┐
│    UserRepository.save()                 │
│    (MongoRepository)                     │
└────┬─────────────────────────────────────┘
     │
     │ Inserts
     │
     ▼
┌──────────────────────────────────────────┐
│    MongoDB: users collection             │
│    {                                     │
│      _id: ObjectId(...),                │
│      name: "John",                      │
│      email: "john@ex.com",              │
│      password: "$2a$10$...(hashed)"     │
│    }                                     │
└────┬─────────────────────────────────────┘
     │
     │ Returns UserEntity
     │
     ▼
┌──────────────────────────────────────────┐
│   UserServiceImpl converts to             │
│   UserResponse DTO                       │
└────┬─────────────────────────────────────┘
     │
     │ HTTP 200 OK
     │
     ▼
┌──────────┐
│  CLIENT  │
│  Receives│
│  Success │
└──────────┘


┌─────────────────────────────────────────────────────────────────────────┐
│                         USER LOGIN FLOW                                  │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────┐
│  CLIENT  │
│  (Web)   │
└────┬─────┘
     │
     │ POST /api/user/login
     │ {"email": "john@ex.com", "password": "pass123"}
     │
     ▼
┌──────────────────────────────────────────┐
│   AuthController.login()                 │
└────┬─────────────────────────────────────┘
     │
     │ 1. Create UsernamePasswordAuthenticationToken
     │ 2. Call AuthenticationManager.authenticate()
     │
     ▼
┌──────────────────────────────────────────┐
│   Spring Security:                       │
│   AuthenticationManager                  │
└────┬─────────────────────────────────────┘
     │
     │ Calls
     │
     ▼
┌──────────────────────────────────────────┐
│   AppUserDetailsService                  │
│   .loadUserByUsername(email)             │
└────┬─────────────────────────────────────┘
     │
     │ Loads user by email
     │
     ▼
┌──────────────────────────────────────────┐
│    UserRepository.findByEmail()          │
└────┬─────────────────────────────────────┘
     │
     │ Queries
     │
     ▼
┌──────────────────────────────────────────┐
│    MongoDB: Find user by email           │
└────┬─────────────────────────────────────┘
     │
     │ Returns UserEntity
     │
     ▼
┌──────────────────────────────────────────┐
│   Spring Security                        │
│   Compares hashed passwords              │
│   ✓ If match: Continue                   │
│   ✗ If no match: Throw exception        │
└────┬─────────────────────────────────────┘
     │
     │ ✓ Password valid
     │
     ▼
┌──────────────────────────────────────────┐
│   JwtUtil.generateToken()                │
│   Creates JWT with:                      │
│   - Header: {alg: "HS256", typ: "JWT"}  │
│   - Payload: {sub: email, iat, exp}     │
│   - Signature: HMACSHA256(secret)       │
│   - Expiration: 10 hours                 │
└────┬─────────────────────────────────────┘
     │
     │ Returns JWT token
     │
     ▼
┌──────────────────────────────────────────┐
│   AuthenticationResponse                 │
│   {                                      │
│     email: "john@ex.com",               │
│     token: "eyJhbGci..."                │
│   }                                      │
└────┬─────────────────────────────────────┘
     │
     │ HTTP 200 OK
     │
     ▼
┌──────────┐
│  CLIENT  │
│  Stores  │
│  JWT     │
│  Token   │
└──────────┘
```

---

## 🛒 Shopping Cart Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    ADD TO CART FLOW                                      │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────┐
│  CLIENT  │
│ Clicks   │
│"Add to   │
│ Cart"    │
└────┬─────┘
     │
     │ POST /api/cart
     │ Authorization: Bearer <jwt_token>
     │ {"foodId": "507f1f77bcf86cd799439012"}
     │
     ▼
┌───────────────────────────────────────────────────┐
│ HTTP Request Intercepted                          │
│ JwtAuthenticationFilter                           │
│ 1. Extract "Bearer <token>" from Authorization   │
│ 2. Validate signature using JWT_SECRET           │
│ 3. Check token expiration                        │
│ 4. Extract email (subject) from token            │
│ 5. Load UserDetails from database                │
│ 6. Set SecurityContextHolder                     │
│ 7. Allow request to proceed ✓                    │
└────┬───────────────────────────────────────────┘
     │
     │ Request passes to controller
     │
     ▼
┌──────────────────────────────────────────┐
│   CartController.addToCart()             │
│   (JWT User is now available)            │
└────┬─────────────────────────────────────┘
     │
     │ Calls
     │
     ▼
┌──────────────────────────────────────────┐
│   CartServiceImpl.addToCart(foodId)       │
│                                          │
│   1. Get current user ID from JWT:       │
│      userId = userService.findByUserId() │
│      (Uses SecurityContext)              │
│                                          │
│   2. Find existing cart for user:        │
│      Optional<CartEntity> cart =         │
│      cartRepository.findByUserId(userId) │
│                                          │
│   3. If cart doesn't exist:              │
│      Create new cart with user ID        │
│      items = new HashMap<>               │
│                                          │
│   4. Get items map from cart             │
│                                          │
│   5. Increment food quantity:            │
│      if (items has foodId)               │
│        quantity++                        │
│      else                                │
│        add foodId with quantity=1        │
└────┬─────────────────────────────────────┘
     │
     │ Saves cart
     │
     ▼
┌──────────────────────────────────────────┐
│    CartRepository.save(cartEntity)       │
└────┬─────────────────────────────────────┘
     │
     │ Insert/Update
     │
     ▼
┌──────────────────────────────────────────┐
│    MongoDB: carts collection             │
│    {                                     │
│      _id: ObjectId("..."),              │
│      userId: "507f...",                 │
│      items: {                            │
│        "507f1f77bcf86cd799439012": 2   │
│      }                                   │
│    }                                     │
└────┬─────────────────────────────────────┘
     │
     │ Returns CartEntity
     │
     ▼
┌──────────────────────────────────────────┐
│   CartServiceImpl                         │
│   Converts CartEntity to CartResponse    │
│ (DTO)                                    │
└────┬─────────────────────────────────────┘
     │
     │ Returns CartResponse
     │
     ▼
┌──────────────────────────────────────────┐
│   CartController                         │
│   Returns ResponseEntity<CartResponse>   │
│   HTTP 200 OK                            │
└────┬─────────────────────────────────────┘
     │
     ▼
┌──────────┐
│  CLIENT  │
│  Updates │
│  Cart UI │
└──────────┘
```

---

## 💳 Order & Payment Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                   ORDER CREATION & PAYMENT FLOW                          │
└─────────────────────────────────────────────────────────────────────────┘

         STEP 1: USER INITIATES CHECKOUT
         │
         ▼
    ┌─────────────┐
    │   CLIENT    │ Gathers order details from cart
    │   (Web)     │ - shipping address
    └──────┬──────┘ - phone number
           │        - email
           │        - order items
           │
           │ POST /api/orders/create
           │ Authorization: Bearer <jwt_token>
           │ {
           │   userAddress: "123 Main St...",
           │   phoneNumber: "9876543210",
           │   email: "john@ex.com",
           │   orderedItems: [
           │     {
           │       foodId: "507f...",
           │       foodName: "Pizza",
           │       quantity: 2,
           │       price: 299.99,
           │       subtotal: 599.98
           │     }
           │   ],
           │   amount: 599.98
           │ }
           │
           ▼
    ┌────────────────────────────────────────────┐
    │  JwtAuthenticationFilter                   │
    │  Validates JWT token (same as add to cart) │
    │  ✓ Token valid → Proceed                   │
    │  ✗ Token invalid → 401 Unauthorized        │
    └────┬───────────────────────────────────────┘
         │
         ▼
    ┌────────────────────────────────────────────┐
    │  OrderController.createOrderWithPayment()  │
    └────┬───────────────────────────────────────┘
         │
         ▼
    ┌────────────────────────────────────────────────────────┐
    │  OrderServiceImpl.createOrderPayment()                  │
    │                                                        │
    │  STEP 1: Create OrderEntity with initial data        │
    │  - userId (from JWT via userService)                 │
    │  - userAddress, phoneNumber, email                   │
    │  - orderedItems array                                │
    │  - amount (total)                                    │
    │  - paymentStatus = "pending"                         │
    │  - orderStatus = "pending"                           │
    └────┬───────────────────────────────────────────────────┘
         │
         ▼
    ┌────────────────────────────────────────────┐
    │  OrderRepository.save(orderEntity)         │
    │  (Saves to MongoDB with status pending)    │
    └────┬───────────────────────────────────────┘
         │
         ▼
    ┌─────────────────────────────────────────────────────┐
    │  MongoDB: orders collection                         │
    │  {                                                  │
    │    _id: ObjectId("507f..."),                       │
    │    userId: "507f...",                              │
    │    paymentStatus: "pending",                        │
    │    razorpayOrderId: null,                          │
    │    ...                                              │
    │  }                                                  │
    └────┬───────────────────────────────────────────────┘
         │
         │ Returns new order
         │
         ▼
    ┌──────────────────────────────────────────────────────────┐
    │  STEP 2: Create Razorpay Order via API                  │
    │  OrderServiceImpl continues                              │
    │                                                         │
    │  1. Initialize RazorpayClient with:                    │
    │     - RAZORPAY_KEY                                     │
    │     - RAZORPAY_SECRET                                  │
    │                                                         │
    │  2. Create JSON object:                                │
    │     {                                                  │
    │       "amount": 599.98,   (in smallest unit)           │
    │       "currency": "INR",                               │
    │       "payment_capture": 1                             │
    │     }                                                  │
    │                                                         │
    │  3. Call: razorpayClient.orders.create(jsonObject)    │
    └────┬──────────────────────────────────────────────────┘
         │
         ▼
    ┌──────────────────────────────────────────┐
    │  Razorpay API Server                    │
    │                                          │
    │  Creates order in Razorpay system:      │
    │  - Generates order_id                    │
    │  - Sets amount                           │
    │  - Stores currency                       │
    │  - Returns order details                 │
    └────┬───────────────────────────────────────┘
         │
         │ Response with razorpay order ID
         │ {
         │   "id": "order_1234567890",
         │   "amount": 59998,
         │   ...
         │ }
         │
         ▼
    ┌───────────────────────────────────────────────┐
    │  STEP 3: Store Razorpay Order ID             │
    │  OrderServiceImpl                              │
    │                                               │
    │  1. Extract razorpayOrderId from response    │
    │  2. Update OrderEntity:                       │
    │     orderEntity.setRazorpayOrderId(id)       │
    │  3. Update userId from JWT                   │
    │  4. Save updated entity to MongoDB           │
    └────┬────────────────────────────────────────┘
         │
         ▼
    ┌──────────────────────────────────────────┐
    │  OrderRepository.save()                  │
    │  Updates same MongoDB document           │
    └────┬───────────────────────────────────────┘
         │
         ▼
    ┌───────────────────────────────────────────────────────┐
    │  STEP 4: Return OrderResponse to Client              │
    │  Contains:                                            │
    │  - Razorpay Order ID                                 │
    │  - Amount                                             │
    │  - Order details                                      │
    │  HTTP 201 CREATED                                     │
    └────┬──────────────────────────────────────────────────┘
         │
         ▼
    ┌──────────────┐
    │   CLIENT     │
    │   (Web)      │
    │              │
    │ STEP 5:      │
    │ Open         │
    │ Razorpay     │
    │ Payment      │
    │ Modal with   │
    │ Order ID     │
    └──────┬───────┘
           │
           │ (Payment Modal shown in iframe)
           │ User enters:
           │ - Card details OR
           │ - UPI details OR
           │ - Other payment method
           │
           ├─► Razorpay processes payment
           │   (external service)
           │
           │ ✓ Payment successful
           │ ✗ Payment failed
           │ etc.
           │
           ▼
    ┌──────────────────────────┐
    │  STEP 6: Payment Callback  │
    │  Razorpay returns:        │
    │  - razorpay_order_id      │
    │  - razorpay_payment_id    │
    │  - razorpay_signature     │
    │  - Payment status         │
    └──────┬───────────────────┘
           │
           │ Frontend stores these values
           │ Calls POST /api/orders/verify
           │ Authorization: Bearer <jwt>
           │ {
           │   "razorpay_order_id": "order_123...",
           │   "razorpay_payment_id": "pay_456...",
           │   "razorpay_signature": "hash..."
           │ }
           │
           ▼
    ┌───────────────────────────────────────────────────┐
    │  JwtAuthenticationFilter (validation)            │
    │  ✓ Token valid → Proceed                         │
    └────┬────────────────────────────────────────────┘
         │
         ▼
    ┌──────────────────────────────────────────────┐
    │  OrderController.verifyPayment()             │
    └────┬───────────────────────────────────────────┘
         │
         ▼
    ┌──────────────────────────────────────────────────────┐
    │  STEP 7: Verify Payment Signature                   │
    │  OrderServiceImpl.verifyPayment()                    │
    │                                                    │
    │  1. Extract values from request:                  │
    │     - order_id, payment_id, signature             │
    │                                                    │
    │  2. Reconstruct expected signature:               │
    │     expected = HMACSHA256(                        │
    │       order_id + "|" + payment_id,               │
    │       RAZORPAY_SECRET                            │
    │     )                                             │
    │                                                    │
    │  3. Compare: signature == expected                │
    │     ✓ Match: Proceed                             │
    │     ✗ No match: Throw exception                  │
    └────┬────────────────────────────────────────┘
         │
         ▼
    ┌──────────────────────────────────────────────────────┐
    │  STEP 8: Update OrderEntity in MongoDB              │
    │                                                     │
    │  1. Find order by razorpayOrderId                  │
    │  2. Update fields:                                 │
    │     - razorpayPaymentId                           │
    │     - razorpaySignature                           │
    │     - paymentStatus = "paid"                      │
    │     - orderStatus = "pending"                     │
    │  3. Save to MongoDB                               │
    └────┬────────────────────────────────────────┘
         │
         ▼
    ┌──────────────────────────────────────────┐
    │  STEP 9: Clear User's Cart               │
    │  (Order confirmed, clear shopping cart)  │
    │                                          │
    │  cartRepository.deleteByUserId(userId)  │
    └────┬───────────────────────────────────────┘
         │
         ▼
    ┌──────────────────────────────────────┐
    │  HTTP 200 OK Response                │
    │  (Empty body, but order is created   │
    │   and payment verified)               │
    └────┬───────────────────────────────────┘
         │
         ▼
    ┌──────────────┐
    │   CLIENT     │
    │   Shows      │
    │   Success    │
    │   Message    │
    │   &          │
    │   Order      │
    │   Details    │
    └──────────────┘
```

---

## 🔄 Complete User Journey: From Registration to Order

```
        COMPLETE FOODINGO USER JOURNEY

        ┌─────────────────────────────────────┐
        │   1. NEW USER ARRIVES                │
        │   Opens mobile/web app              │
        └──────────────┬──────────────────────┘
                       │
                       ▼
        ┌──────────────────────────────────────┐
        │   2. REGISTRATION                    │
        │   Fills: name, email, password      │
        │   POST /api/user/register           │
        │   Stored in MongoDB (users)         │
        └──────────────┬──────────────────────┘
                       │
                       ▼
        ┌──────────────────────────────────────┐
        │   3. LOGIN                           │
        │   Enters: email, password           │
        │   POST /api/user/login              │
        │   Receives JWT token                │
        │   (10-hour expiry)                  │
        └──────────────┬──────────────────────┘
                       │
                       ▼
        ┌──────────────────────────────────────┐
        │   4. BROWSE FOOD CATALOG             │
        │   GET /api/foods                     │
        │   (No JWT needed)                    │
        │   Reads from MongoDB (food)         │
        │   Views: name, price, image, desc   │
        └──────────────┬──────────────────────┘
                       │
                       ▼
        ┌──────────────────────────────────────┐
        │   5. Add Items to Cart               │
        │   (Multiple times)                   │
        │   POST /api/cart                     │
        │   Sends: foodId                      │
        │   Creates/Updates MongoDB (carts)   │
        │   Increments quantity                │
        └──────────────┬──────────────────────┘
                       │
                       ▼
        ┌──────────────────────────────────────┐
        │   6. VIEW CART (Optional)            │
        │   GET /api/cart                      │
        │   Reads from MongoDB (carts)        │
        │   Shows: items & quantities         │
        └──────────────┬──────────────────────┘
                       │
                       ▼
        ┌──────────────────────────────────────┐
        │   7. CHECKOUT                        │
        │   Fills: address, phone, email      │
        │   Reviews: order items & total      │
        └──────────────┬──────────────────────┘
                       │
                       ▼
        ┌──────────────────────────────────────┐
        │   8. CREATE ORDER                    │
        │   POST /api/orders/create           │
        │   Creates Razorpay order            │
        │   Saves to MongoDB (orders)         │
        │   Returns Razorpay order ID         │
        └──────────────┬──────────────────────┘
                       │
                       ▼
        ┌──────────────────────────────────────┐
        │   9. PAYMENT                         │
        │   Opens Razorpay modal              │
        │   User enters payment info           │
        │   (Card/UPI/etc)                     │
        │   Razorpay processes                 │
        └──────────────┬──────────────────────┘
                       │
        ┌──────────────┴──────────────────┐
        │                                 │
        ▼                                 ▼
    SUCCESS                            FAILED
        │                                 │
        ▼                                 ▼
    Payment Verified                 Order Cancelled
    POST /api/orders/verify         Cart retained
        │                           User can retry
        ▼                                 │
    Update MongoDB:                      ▼
    - paymentStatus = "paid"         Customer tries again
    - Clear cart
        │
        ▼
    10. ORDER CONFIRMATION
        Order saved & payment verified
        Email sent (optional feature)
        Order ID provided to user

        ┌──────────────────────────────────────┐
        │   11. TRACK ORDER (Optional)         │
        │   GET /api/orders/{orderId}         │
        │   User views order status:          │
        │   - pending, processing, delivered  │
        └──────────────┬──────────────────────┘
                       │
                       ▼
        ┌──────────────────────────────────────┐
        │   12. ADMIN UPDATES ORDER            │
        │   PATCH /api/orders/status/{id}    │
        │   Sets status to "delivered"        │
        │   Updates MongoDB                   │
        │   Notification to user (optional)   │
        └──────────────┬──────────────────────┘
                       │
                       ▼
        ┌──────────────────────────────────────┐
        │   13. ORDER COMPLETE                 │
        │   User receives delivery            │
        │   Order journey ends                │
        │   (Can place another order)         │
        └──────────────────────────────────────┘
```

---

## 🔐 Security Flow

```
REQUEST WITH JWT TOKEN
│
│ GET /api/cart
│ Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
│
▼
Spring Security Filter Chain
│
├─► CorsFilter
│   └─► Allow cross-origin requests
│
├─► JwtAuthenticationFilter (Our custom filter)
│   │
│   ├─► 1. Check if Authorization header exists
│   │       - Extract "Bearer <token>" part
│   │       - If "Bearer " prefix missing → skip to next filter
│   │
│   ├─► 2. Validate JWT Token
│   │       ├─► JwtUtil.extractUsername(token)
│   │       │   └─► Parse token, verify signature
│   │       │       ✓ Valid signature → Extract email
│   │       │       ✗ Invalid signature → Exception
│   │       │
│   │       └─► Load UserDetails via email
│   │           └─► UserRepository.findByEmail(email)
│   │               └─► MongoDB query
│   │
│   ├─► 3. Check token expiration
│   │       ├─► JwtUtil.isTokenExpired(token)
│   │       ├─► Current time > exp time?
│   │       │   ✓ Not expired → Continue
│   │       │   ✗ Expired → Reject
│   │
│   └─► 4. Set SecurityContext
│        └─► SecurityContextHolder.setAuthentication()
│            └─► Now user is authenticated
│
├─► AuthenticationFilter
│   └─► (Checks if user authenticated)
│
└─► Authorization Filter
    └─► (Checks user permissions)

▼
Controller Method Executes
│
├─► User is available via SecurityContext
├─► UserService.findByUserId() returns current user
└─► Can access user's data safely

▼
Response Returned
│
└─► 200 OK / 401 Unauthorized / 403 Forbidden
```

---

## 📡 Data Flow Through Layers

```
REQUEST LAYER
    │
    │ HTTP Request
    ▼
FILTER LAYER (JwtAuthenticationFilter)
    │ - Validates JWT
    │ - Sets SecurityContext
    ▼
CONTROLLER LAYER (FoodController, etc)
    │ - Validates request body
    │ - Extracts user from SecurityContext
    │ - Calls service layer
    ▼
SERVICE LAYER (FoodServiceImpl, etc)
    │ - Business logic
    │ - Data transformation
    │ - Calls repository
    ▼
REPOSITORY LAYER
    │ - Queries MongoDB
    │ - CRUD operations
    ▼
DATABASE LAYER (MongoDB)
    │ - Stores data in collections
    │ - Returns documents
    ▼
REPOSITORY LAYER
    │ - Returns Entity objects
    ▼
SERVICE LAYER
    │ - Converts Entity → DTO
    │ - Formats response
    ▼
CONTROLLER LAYER
    │ - Wraps in ResponseEntity
    │ - Sets HTTP status
    ▼
RESPONSE LAYER
    │
    │ HTTP Response (JSON)
    ▼
CLIENT (Web/Mobile)
```

This comprehensive documentation provides developers with a complete understanding of how your Foodingo application works!
