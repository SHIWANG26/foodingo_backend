# Foodingo Developer Quick Start Guide

## 🚀 Getting Started

### Prerequisites
- **Java**: JDK 17 or higher
- **Maven**: 3.8.0 or higher
- **MongoDB**: Local or cloud instance
- **Git**: For version control
- **IDE**: IntelliJ IDEA or VS Code recommended

### Environment Setup

1. **Clone/Open the Project**
```bash
cd c:\Users\shiwa\OneDrive\Desktop\web dev\java course\foodingo
```

2. **Set Environment Variables** (Windows PowerShell)
```powershell
$env:MONGODB_URI="mongodb+srv://username:password@cluster.mongodb.net/foodingo"
$env:JWT_SECRET="your-secret-key-min-32-chars"
$env:RAZORPAY_KEY="your-razorpay-key"
$env:RAZORPAY_SECRET="your-razorpay-secret"
$env:AWS_ACCESS_KEY="your-aws-access-key"
$env:AWS_SECRET_KEY="your-aws-secret-key"
$env:AWS_S3_BUCKET="your-bucket-name"
$env:AWS_REGION="ap-south-1"
```

3. **Build the Project**
```bash
mvn clean install
```

4. **Run the Application**
```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

---

## 📁 Project Structure Overview

```
foodingo/
├── src/
│   ├── main/
│   │   ├── java/com/food/
│   │   │   ├── FoodingoApplication.java        (Main entry point)
│   │   │   ├── config/                         (Configuration classes)
│   │   │   │   ├── AWSConfig.java              (AWS S3 configuration)
│   │   │   │   ├── CorsConfig.java             (CORS setup)
│   │   │   │   └── SecurityConfig.java         (Spring Security setup)
│   │   │   ├── controller/                     (REST API endpoints)
│   │   │   │   ├── AuthController.java         (Login endpoint)
│   │   │   │   ├── FoodController.java         (Food operations)
│   │   │   │   ├── CartController.java         (Cart operations)
│   │   │   │   ├── OrderController.java        (Order operations)
│   │   │   │   └── UserController.java         (User profile)
│   │   │   ├── entity/                         (MongoDB document models)
│   │   │   │   ├── UserEntity.java
│   │   │   │   ├── FoodEntity.java
│   │   │   │   ├── CartEntity.java
│   │   │   │   └── OrderEntity.java
│   │   │   ├── repository/                     (Data access layer)
│   │   │   │   ├── UserRepository.java
│   │   │   │   ├── FoodRepository.java
│   │   │   │   ├── CartRepository.java
│   │   │   │   └── OrderRepository.java
│   │   │   ├── service/                        (Business logic interfaces)
│   │   │   │   ├── AuthenticationFacade.java   (Current user getter)
│   │   │   │   ├── CartService.java
│   │   │   │   ├── FoodService.java
│   │   │   │   ├── OrderService.java
│   │   │   │   ├── UserService.java
│   │   │   │   └── impl/                       (Service implementations)
│   │   │   │       ├── CartServiceImpl.java
│   │   │   │       ├── FoodServiceImpl.java
│   │   │   │       ├── OrderServiceImpl.java
│   │   │   │       └── UserServiceImpl.java
│   │   │   ├── filters/                        (Security filters)
│   │   │   │   └── JwtAuthenticationFilter.java (JWT validation filter)
│   │   │   ├── io/                             (DTOs for requests/responses)
│   │   │   │   ├── AuthenticationRequest.java
│   │   │   │   ├── AuthenticationResponse.java
│   │   │   │   ├── CartRequest.java
│   │   │   │   ├── CartResponse.java
│   │   │   │   ├── FoodRequest.java
│   │   │   │   ├── FoodResponse.java
│   │   │   │   ├── OrderRequest.java
│   │   │   │   ├── OrderResponse.java
│   │   │   │   ├── UserRequest.java
│   │   │   │   └── UserResponse.java
│   │   │   └── util/                           (Utility classes)
│   │   │       └── JwtUtil.java                (JWT token generation/validation)
│   │   └── resources/
│   │       └── application.properties          (Configuration file)
│   └── test/
│       └── java/com/food/
│           └── FoodingoApplicationTests.java   (Unit tests)
├── pom.xml                                     (Maven dependencies)
├── Dockerfile                                  (Docker configuration)
├── mvnw & mvnw.cmd                             (Maven wrapper)
└── target/                                     (Compiled classes)
```

---

## 🔄 Development Workflow

### 1. **Creating a New Feature** (Recipe)

#### Step 1: Create Entity
```java
// Create src/main/java/com/food/entity/ReviewEntity.java
@Document(collection = "reviews")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ReviewEntity {
    @Id
    private String id;
    private String foodId;
    private String userId;
    private int rating;
    private String comment;
    private LocalDateTime createdDate;
}
```

#### Step 2: Create Repository
```java
// Create src/main/java/com/food/repository/ReviewRepository.java
public interface ReviewRepository extends MongoRepository<ReviewEntity, String> {
    List<ReviewEntity> findByFoodId(String foodId);
    List<ReviewEntity> findByUserId(String userId);
}
```

#### Step 3: Create DTOs
```java
// Create src/main/java/com/food/io/ReviewRequest.java
@Data
public class ReviewRequest {
    private String foodId;
    private int rating;
    private String comment;
}

// Create src/main/java/com/food/io/ReviewResponse.java
@Data
public class ReviewResponse {
    private String id;
    private String foodId;
    private String userName;
    private int rating;
    private String comment;
    private LocalDateTime createdDate;
}
```

#### Step 4: Create Service Interface
```java
// Create src/main/java/com/food/service/ReviewService.java
public interface ReviewService {
    ReviewResponse addReview(ReviewRequest request);
    List<ReviewResponse> getReviewsByFood(String foodId);
    void deleteReview(String reviewId);
}
```

#### Step 5: Implement Service
```java
// Create src/main/java/com/food/service/impl/ReviewServiceImpl.java
@Service
public class ReviewServiceImpl implements ReviewService {
    @Autowired
    private ReviewRepository reviewRepository;
    @Autowired
    private UserService userService;
    
    @Override
    public ReviewResponse addReview(ReviewRequest request) {
        String userId = userService.findByUserId();
        ReviewEntity entity = ReviewEntity.builder()
            .foodId(request.getFoodId())
            .userId(userId)
            .rating(request.getRating())
            .comment(request.getComment())
            .createdDate(LocalDateTime.now())
            .build();
        entity = reviewRepository.save(entity);
        return convertToResponse(entity);
    }
    
    private ReviewResponse convertToResponse(ReviewEntity entity) {
        return ReviewResponse.builder()
            .id(entity.getId())
            .foodId(entity.getFoodId())
            .rating(entity.getRating())
            .comment(entity.getComment())
            .createdDate(entity.getCreatedDate())
            .build();
    }
    
    // Implement other methods...
}
```

#### Step 6: Create Controller
```java
// Create src/main/java/com/food/controller/ReviewController.java
@RestController
@RequestMapping("/api/reviews")
public class ReviewController {
    @Autowired
    private ReviewService reviewService;
    
    @PostMapping
    public ResponseEntity<ReviewResponse> addReview(@RequestBody ReviewRequest request) {
        return new ResponseEntity<>(reviewService.addReview(request), HttpStatus.CREATED);
    }
    
    @GetMapping("/food/{foodId}")
    public ResponseEntity<List<ReviewResponse>> getReviewsByFood(@PathVariable String foodId) {
        return new ResponseEntity<>(reviewService.getReviewsByFood(foodId), HttpStatus.OK);
    }
    
    @DeleteMapping("/{reviewId}")
    public ResponseEntity<?> deleteReview(@PathVariable String reviewId) {
        reviewService.deleteReview(reviewId);
        return new ResponseEntity<>(HttpStatus.NO_CONTENT);
    }
}
```

#### Step 7: Test with cURL
```bash
curl -X POST http://localhost:8080/api/reviews \
  -H "Authorization: Bearer <jwt_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "foodId": "507f1f77bcf86cd799439012",
    "rating": 5,
    "comment": "Delicious!"
  }'
```

---

## 💡 Best Practices & Patterns Used

### 1. **Dependency Injection**
```java
@Service
public class MyService {
    @Autowired
    private MyRepository repository;
    
    // Use: repository.save(), repository.findById(), etc.
}
```

### 2. **Getting Current User**
```java
String userId = userService.findByUserId();
// Returns the logged-in user's ID from JWT token
```

### 3. **Error Handling**
```java
if (entity == null) {
    throw new ResponseStatusException(
        HttpStatus.NOT_FOUND, 
        "Entity not found with id: " + id
    );
}
```

### 4. **Converting Entity to DTO**
```java
private ReviewResponse convertToResponse(ReviewEntity entity) {
    return ReviewResponse.builder()
        .id(entity.getId())
        .foodId(entity.foodId)
        .rating(entity.getRating())
        .comment(entity.getComment())
        .build();
}
```

### 5. **Handling Optional Results**
```java
// Find and throw if not exists
ReviewEntity entity = repository.findById(id)
    .orElseThrow(() -> new ResponseStatusException(
        HttpStatus.NOT_FOUND, 
        "Not found"
    ));

// Find with default value
ReviewEntity entity = repository.findById(id)
    .orElse(new ReviewEntity());
```

### 6. **File Upload to AWS S3**
```java
private String uploadFile(MultipartFile file) {
    String fileName = UUID.randomUUID().toString() + 
        "." + getFileExtension(file.getOriginalFilename());
    
    PutObjectRequest request = PutObjectRequest.builder()
        .bucket(bucketName)
        .key(fileName)
        .acl(ObjectCannedACL.PUBLIC_READ)
        .build();
    
    s3Client.putObject(request, RequestBody.fromBytes(file.getBytes()));
    
    return "https://" + bucketName + ".s3.amazonaws.com/" + fileName;
}
```

---

## 🧪 Testing Locally

### 1. **Using Postman**
1. Import API collection
2. Set variable `{{base_url}}` = `http://localhost:8080`
3. Login to get JWT token
4. Add header: `Authorization: Bearer {{token}}`
5. Test endpoints

### 2. **Using cURL**
```bash
# Login
TOKEN=$(curl -s -X POST http://localhost:8080/api/user/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"password123"}' \
  | jq -r '.token')

# Use token
curl -X GET http://localhost:8080/api/cart \
  -H "Authorization: Bearer $TOKEN"
```

### 3. **Using IDE Debugging**
1. Set breakpoints in service methods
2. Run application in debug mode: `mvn spring-boot:run -Dspring-boot.run.jvmArguments="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5005"`
3. Debug client requests

---

## 🐳 Docker Deployment

### Build Docker Image
```bash
docker build -t foodingo:latest .
```

### Run in Docker
```bash
docker run -p 8080:8080 \
  -e MONGODB_URI="mongodb+srv://..." \
  -e JWT_SECRET="your-secret" \
  -e RAZORPAY_KEY="your-key" \
  -e RAZORPAY_SECRET="your-secret" \
  -e AWS_ACCESS_KEY="your-key" \
  -e AWS_SECRET_KEY="your-secret" \
  -e AWS_S3_BUCKET="your-bucket" \
  foodingo:latest
```

---

## 📚 Key Classes Overview

### JwtUtil.java
```java
// Generate token for user
String token = jwtUtil.generateToken(userDetails);

// Extract email from token
String email = jwtUtil.extractUsername(token);

// Validate token
boolean valid = jwtUtil.validateToken(token, userDetails);
```

### JwtAuthenticationFilter.java
- Runs on every request
- Extracts Bearer token from Authorization header
- Validates signature and expiration
- Sets SecurityContext if valid
- Allows request to proceed to controller

### UserService.findByUserId()
```java
// Gets currently authenticated user ID from JWT
String userId = userService.findByUserId();
```

---

## 🔍 Debugging Tips

### 1. **Check JWT Token**
```java
String token = "eyJhbGciFakeToken...";
// Decode at https://jwt.io
```

### 2. **MongoDB Queries**
```bash
# Connect to MongoDB
mongo "mongodb+srv://..."

# List databases
show databases

# Use database
use foodingo

# Check collections
show collections

# Find user
db.users.findOne({ email: "john@example.com" })

# Check indexes
db.users.getIndexes()
```

### 3. **Check AWS S3**
```bash
# List S3 buckets
aws s3 ls

# List files in bucket
aws s3 ls s3://your-bucket-name/
```

### 4. **Spring Boot Logs**
Look for:
- `JwtAuthenticationFilter`: JWT validation logs
- `UserServiceImpl`: User loading logs
- `FoodServiceImpl`: Food upload/retrieval logs
- `OrderServiceImpl`: Razorpay integration logs

---

## ⚠️ Common Issues & Solutions

### Issue: "JWT token expired"
**Solution:** Token expires after 10 hours. User needs to login again.

### Issue: "Invalid Authorization header"
**Solution:** Make sure header format is `Authorization: Bearer <token>` (with space)

### Issue: "MongoDB connection refused"
**Solution:** Check `MONGODB_URI` environment variable and MongoDB instance is running

### Issue: "AWS S3 upload failed"
**Solution:** Verify AWS credentials and bucket name are correct

### Issue: "Razorpay order creation failed"
**Solution:** Check Razorpay key/secret and they match your Razorpay account

---

## 📖 Learning Resources

- **Spring Boot**: https://spring.io/projects/spring-boot
- **MongoDB**: https://docs.mongodb.com/
- **JWT**: https://jwt.io/introduction
- **Spring Security**: https://spring.io/projects/spring-security
- **AWS SDK Java**: https://docs.aws.amazon.com/sdk-for-java/

---

## 🚀 Next Steps

1. **Review** [APPLICATION_ARCHITECTURE.md](APPLICATION_ARCHITECTURE.md) for complete flow
2. **Check** [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) for database structure
3. **Explore** [API_ENDPOINTS.md](API_ENDPOINTS.md) for all available endpoints
4. **Start Coding**: Follow the feature creation recipe above
5. **Test Thoroughly**: Use provided cURL examples

