# Foodingo Application - Complete Architecture & Flow Guide

## 📋 Table of Contents
1. [Application Overview](#application-overview)
2. [Technology Stack](#technology-stack)
3. [Application Flow](#application-flow)
4. [Architecture Diagram](#architecture-diagram)
5. [Database Schema](#database-schema)
6. [API Endpoints](#api-endpoints)
7. [Authentication & Security](#authentication--security)
8. [Developer Guide](#developer-guide)

---

## 🎯 Application Overview

**Foodingo** is a modern food ordering platform built with Spring Boot REST API. It provides a complete food ordering system with:
- User authentication via JWT tokens
- Food catalog management with image storage (AWS S3)
- Shopping cart functionality
- Order management with payment processing (Razorpay)
- Admin features for order and food management

---

## 🛠️ Technology Stack

### Backend
- **Framework**: Spring Boot 3.4.4
- **Language**: Java 17
- **Build Tool**: Maven
- **Database**: MongoDB (NoSQL)

### Authentication & Security
- **JWT**: JJWT 0.11.5 (JSON Web Tokens)
- **Spring Security**: Built-in security framework
- **Password Encoding**: Spring Security's default BCrypt

### File Storage
- **AWS S3**: Image upload and storage

### Payment Gateway
- **Razorpay**: Payment processing

### Additional Libraries
- **Lombok**: Reduce boilerplate code
- **Jackson**: JSON processing
- **CORS**: Cross-Origin Resource Sharing support

---

## 📊 Application Flow

### 1. **User Registration & Login Flow**
```
User Registration (UI) 
    ↓
POST /api/user/register (UserController)
    ↓
UserService → Save User (Hashed Password)
    ↓
MongoDB: users collection
```

### 2. **Authentication Flow**
```
User Login Credentials (email, password)
    ↓
POST /api/user/login (AuthController)
    ↓
AuthenticationManager validates credentials
    ↓
AppUserDetailsService loads user details from DB
    ↓
JwtUtil generates JWT token (10-hour expiration)
    ↓
Return: AuthenticationResponse with JWT token
```

### 3. **JWT Token Usage**
```
Every Protected Request
    ↓
Send: Authorization: Bearer <jwt_token>
    ↓
JwtAuthenticationFilter intercepts request
    ↓
Extract email from token
    ↓
Validate token signature & expiration
    ↓
Set SecurityContext with authenticated user
    ↓
Proceed to controller
```

### 4. **Food Catalog Flow**
```
Admin adds new food:
POST /api/foods/add (FoodController)
    ├─ Receives: food data + image file
    ├─ Uploads image to AWS S3
    ├─ Saves imageUrl to MongoDB
    └─ Returns FoodResponse

User views foods:
GET /api/foods (FoodController)
    ├─ FoodServiceImpl queries all foods
    ├─ Fetches from MongoDB: food collection
    ├─ Converts entities to DTOs
    └─ Returns list of FoodResponse

Get specific food:
GET /api/foods/{id} (FoodController)
    └─ Returns single FoodResponse
```

### 5. **Shopping Cart Flow**
```
User adds to cart:
POST /api/cart (CartController)
    ├─ Extract user ID from JWT token
    ├─ CartServiceImpl.addToCart(foodId)
    ├─ Check if cart exists for user
    ├─ Create new cart if not exists
    ├─ Add/increment food item quantity
    ├─ Save to MongoDB: carts collection
    └─ Return CartResponse

View cart:
GET /api/cart (CartController)
    ├─ Extract user ID from JWT
    ├─ Fetch cart from MongoDB
    └─ Return CartResponse with items

Remove item from cart:
POST /api/cart/remove (CartController)
    ├─ Request body: {foodId: "xxx"}
    ├─ If quantity > 1: decrement
    ├─ If quantity = 1: remove item
    └─ Update MongoDB

Delete entire item:
DELETE /api/cart/delete-cart (CartController)
    └─ Remove foodId completely from cart

Clear cart:
DELETE /api/cart/delete (CartController)
    └─ Delete entire cart object
```

### 6. **Order & Payment Flow**
```
User creates order:
POST /api/orders/create (OrderController)
    ├─ Request: {userId, userAddress, phoneNumber, email, orderedItems, amount}
    ├─ OrderServiceImpl.createOrderPayment()
    ├─ Save OrderEntity to MongoDB (initial status)
    ├─ Create Razorpay order via Razorpay API
    ├─ Store Razorpay order ID in OrderEntity
    ├─ Extract user ID from JWT
    ├─ Return: OrderResponse with Razorpay order details
    └─ Frontend opens Razorpay payment modal

User completes payment:
Payment Modal (Razorpay) → Success callback

Verify payment:
POST /api/orders/verify (OrderController)
    ├─ Request: {razorpay_order_id, razorpay_payment_id, razorpay_signature}
    ├─ Validate signature against Razorpay Secret
    ├─ Update OrderEntity: paymentStatus = "paid"
    ├─ Clear user's cart
    ├─ Update MongoDB
    └─ Send success response

Get user orders:
GET /api/orders (OrderController)
    ├─ Extract user ID from JWT
    ├─ OrderServiceImpl.getUserOrders()
    ├─ Query MongoDB: orders collection (filtered by userId)
    └─ Return list of OrderResponse

Get specific order:
GET /api/orders/{orderId} (OrderController)
    └─ Return single OrderResponse

Admin features:
GET /api/orders/all (OrderController)
    └─ Return all orders from all users

PATCH /api/orders/status/{orderId}
    ├─ Update orderStatus: "pending", "processing", "delivered", etc.
    └─ Update MongoDB

DELETE /api/orders/{orderId} (OrderController)
    └─ Delete order from MongoDB
```

---

## 🏗️ Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                            │
│                  (Web & Mobile Applications)                     │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTP/REST API
┌─────────────────────────────────────────────────────────────────┐
│                      API GATEWAY / CORS                          │
│                   (CorsConfig, CrossOrigin)                      │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────────────┐
│                  SPRING SECURITY LAYER                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ JwtAuthenticationFilter                                   │  │
│  │ - Extracts Bearer token from Authorization header        │  │
│  │ - Validates token & expiration                           │  │
│  │ - Sets SecurityContext with authenticated principal      │  │
│  └──────────────────────────────────────────────────────────┘  │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────────────┐
│                     CONTROLLER LAYER                             │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐            │
│  │ AuthController│ │FoodController│ │CartController│            │
│  └──────────────┘ └──────────────┘ └──────────────┘            │
│  ┌──────────────┐                                              │
│  │OrderController│                                              │
│  │UserController │                                              │
│  └──────────────┘                                              │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────────────┐
│                      SERVICE LAYER                               │
│  ┌──────────────┐ ┌──────────────┐                             │
│  │AuthService   │ │FoodService   │                             │
│  │(Auth Logic)  │ │(Food Mgmt)   │                             │
│  └──────────────┘ └──────────────┘                             │
│  ┌──────────────┐ ┌──────────────┐                             │
│  │CartService   │ │OrderService  │                             │
│  │(Cart Logic)  │ │(Order & Pay) │                             │
│  └──────────────┘ └──────────────┘                             │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────────────┐
│                  REPOSITORY LAYER (Data Access)                 │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐            │
│  │UserRepository│ │FoodRepository│ │CartRepository│            │
│  └──────────────┘ └──────────────┘ └──────────────┘            │
│  ┌──────────────┐                                              │
│  │OrderRepository│                                              │
│  └──────────────┘                                              │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────────────┐
│                     DATABASE LAYER                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              MongoDB (NoSQL Database)                    │   │
│  │  Collections: users, food, carts, orders               │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                   EXTERNAL SERVICES                              │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐           │
│  │   AWS S3     │  │  Razorpay    │  │  JWT Secret │           │
│  │(Image Store) │  │  (Payments)  │  │ (Generated) │           │
│  └──────────────┘  └──────────────┘  └─────────────┘           │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📦 Request/Response Flow Components

### Key Utility Classes

**JwtUtil.java**
- `generateToken(UserDetails)`: Creates JWT with 10-hour expiration
- `extractUsername(token)`: Extracts email from token
- `validateToken(token, userDetails)`: Validates token signature and expiration
- Token format: `Header.Payload.Signature` using HS256 algorithm

**AuthenticationFacade/AuthenticationFacadeImpl**
- Gets currently authenticated user from SecurityContext
- Used to extract user ID across all services

**Converters (in each Service)**
- Convert Entity objects to Response DTOs
- Handle data transformation and serialization

---

## 🔐 Authentication & Security

### JWT Token Structure
```
Header: {
  "alg": "HS256",
  "typ": "JWT"
}

Payload: {
  "sub": "user@email.com",
  "iat": 1708353600,
  "exp": 1708389600
}

Signature: HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  SECRET_KEY
)
```

### Security Configuration (SecurityConfig.java)
- Spring Security bean configuration
- Password encoding with BCrypt
- HTTP security and endpoint protection
- CORS configuration

### CORS Configuration
```
Allows requests from configured origins:
- Frontend domain(s)
- Mobile app domains
- Localhost (for development)
```

### Protected Endpoints
All endpoints except `/api/user/login` and `/api/user/register` require:
```
Headers: Authorization: Bearer <jwt_token>
```

---

## 🚀 Developer Guide

### Adding a New Feature

#### Example: Add Product Reviews Feature

1. **Create Entity** (`ReviewEntity.java`)
```java
@Document(collection = "reviews")
public class ReviewEntity {
    @Id private String id;
    private String foodId;      // Reference to Food
    private String userId;      // Reference to User
    private int rating;         // 1-5
    private String comment;
    private LocalDateTime timestamp;
}
```

2. **Create Repository** (Extend MongoRepository)
```java
public interface ReviewRepository extends MongoRepository<ReviewEntity, String> {
    List<ReviewEntity> findByFoodId(String foodId);
    List<ReviewEntity> findByUserId(String userId);
}
```

3. **Create DTOs** (Request/Response)
```java
@Data
public class ReviewRequest {
    private String foodId;
    private int rating;
    private String comment;
}

@Data
public class ReviewResponse {
    private String id;
    private String foodId;
    private String userName;
    private int rating;
    private String comment;
    private LocalDateTime timestamp;
}
```

4. **Create Service Interface & Implementation**
```java
// ReviewService.java (interface)
public interface ReviewService {
    ReviewResponse addReview(ReviewRequest request);
    List<ReviewResponse> getReviewsByFood(String foodId);
    ReviewResponse updateReview(String reviewId, ReviewRequest request);
    void deleteReview(String reviewId);
}

// ReviewServiceImpl.java
@Service
public class ReviewServiceImpl implements ReviewService {
    @Autowired private ReviewRepository reviewRepository;
    @Autowired private UserService userService;
    
    @Override
    public ReviewResponse addReview(ReviewRequest request) {
        String userId = userService.findByUserId();
        ReviewEntity entity = ReviewEntity.builder()
            .foodId(request.getFoodId())
            .userId(userId)
            .rating(request.getRating())
            .comment(request.getComment())
            .timestamp(LocalDateTime.now())
            .build();
        entity = reviewRepository.save(entity);
        return convertToResponse(entity);
    }
    
    // Implement other methods...
}
```

5. **Create Controller**
```java
@RestController
@RequestMapping("/api/reviews")
public class ReviewController {
    @Autowired private ReviewService reviewService;
    
    @PostMapping
    public ResponseEntity<ReviewResponse> addReview(@RequestBody ReviewRequest request) {
        return new ResponseEntity<>(reviewService.addReview(request), HttpStatus.CREATED);
    }
    
    @GetMapping("/food/{foodId}")
    public ResponseEntity<List<ReviewResponse>> getReviewsByFood(@PathVariable String foodId) {
        return new ResponseEntity<>(reviewService.getReviewsByFood(foodId), HttpStatus.OK);
    }
    
    @PutMapping("/{reviewId}")
    public ResponseEntity<ReviewResponse> updateReview(
            @PathVariable String reviewId,
            @RequestBody ReviewRequest request) {
        return new ResponseEntity<>(reviewService.updateReview(reviewId, request), HttpStatus.OK);
    }
    
    @DeleteMapping("/{reviewId}")
    public ResponseEntity<?> deleteReview(@PathVariable String reviewId) {
        reviewService.deleteReview(reviewId);
        return new ResponseEntity<>(HttpStatus.NO_CONTENT);
    }
}
```

6. **Update SecurityConfig** (if needed)
- Add new endpoints to security rules
- Configure who can access which endpoints

7. **Test the Endpoints**
```
POST /api/reviews
{
  "foodId": "food123",
  "rating": 5,
  "comment": "Delicious!"
}

GET /api/reviews/food/food123

PUT /api/reviews/review123
{
  "rating": 4,
  "comment": "Updated comment"
}

DELETE /api/reviews/review123
```

### Best Practices for Development

1. **Consistent Naming**
   - Entities: `*Entity.java`
   - Services: `*Service.java` (interface), `*ServiceImpl.java` (implementation)
   - Controllers: `*Controller.java`
   - Repositories: `*Repository.java`
   - DTOs: `*Request.java`, `*Response.java`

2. **Error Handling**
```java
if (resource == null || !exists) {
    throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Resource not found");
}
```

3. **Get Current User**
```java
String userId = userService.findByUserId(); // Uses JWT to extract user
```

4. **Work with MongoDB**
   - Use `Optional<T>` for queries that might return null
   - Use `List<T>` for multiple results
   - Use `.orElse()` or `.orElseThrow()` to handle empty results

5. **API Response Format**
```java
new ResponseEntity<>(data, HttpStatus.OK)
new ResponseEntity<>(data, HttpStatus.CREATED)
new ResponseEntity<>(HttpStatus.NO_CONTENT)
```

6. **Environment Variables**
   - Store all sensitive data in environment variables
   - Use `${VARIABLE_NAME}` syntax in `application.properties`
   - Required: `MONGODB_URI`, `JWT_SECRET`, `RAZORPAY_KEY`, `RAZORPAY_SECRET`, `AWS_*`

### Running the Application

```bash
# Build the project
mvn clean build

# Run with environment variables
mvn spring-boot:run

# Or via Docker (see Dockerfile)
docker build -t foodingo:latest .
docker run -p 8080:8080 \
  -e MONGODB_URI=<your_mongodb_uri> \
  -e JWT_SECRET=<your_secret> \
  foodingo:latest
```

---

## 📝 Notes

- **Database**: MongoDB is document-based, so relationships are handled by storing IDs
- **Scalability**: Consider adding caching layer for frequently accessed data (food catalog)
- **Performance**: Index MongoDB collections on frequently queried fields (userId, foodId)
- **Security**: Update JWT expiration based on requirements
- **Image Storage**: AWS S3 URLs are public, consider adding digital signatures for sensitive operations

