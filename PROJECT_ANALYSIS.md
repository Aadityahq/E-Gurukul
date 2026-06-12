# E-Gurukul: Comprehensive Technical Analysis

## 1. Main Purpose
**E-gurukul** is a modern **full-stack e-learning platform** (Client + Server architecture) that enables instructors to create and sell courses, and allows students to enroll, learn, and provide feedback. The platform facilitates educational content delivery with course management, student progress tracking, payment processing, and community engagement features.

---

## 2. Technology Stack

### **Frontend (Client-Side)**
- **Framework**: React 18.2.0 with React Router DOM v6
- **State Management**: Redux Toolkit 1.9.5
- **Styling**: Tailwind CSS
- **Form Management**: React Hook Form 7.43.9
- **HTTP Client**: Axios 1.3.5
- **UI Components**:
  - React Icons (icons)
  - React Hot Toast (notifications)
  - React Rating Stars Component (ratings)
  - Swiper (carousels/sliders)
  - React Super Responsive Table (data tables)
  - React Markdown (content rendering)
  - React OTP Input (OTP verification UI)
  - React Type Animation (animated text)
  - Video React (video player)
  - React Dropzone (file uploads)
- **Data Visualization**: Chart.js with react-chartjs-2
- **Progress Tracking**: @ramonak/react-progress-bar
- **Other**: Showdown (markdown converter), copy-to-clipboard

### **Backend (Server-Side)**
- **Runtime**: Node.js
- **Framework**: Express.js 4.18.2
- **Database**: MongoDB 7.0.3 with Mongoose ODM
- **Authentication**: JWT (jsonwebtoken 9.0.0)
- **Password Security**: bcrypt 5.1.1, bcryptjs 2.4.3
- **Email Service**: Nodemailer 6.9.1
- **Image Storage**: Cloudinary SDK 1.36.4
- **Payment Gateway**: Razorpay 2.8.6
- **File Upload**: express-fileupload 1.4.0
- **Utilities**:
  - dotenv (environment variables)
  - cookie-parser (cookie handling)
  - cors (cross-origin requests)
  - otp-generator (OTP creation)
  - node-schedule (scheduled tasks)
  - crypto-random-string (secure random strings)
- **Development**: Nodemon 2.0.22 (auto-reload)

### **Infrastructure**
- **Database**: MongoDB (cloud or local)
- **Image CDN**: Cloudinary
- **Payment Processing**: Razorpay (India-focused)
- **Email Delivery**: Nodemailer with SMTP
- **File Storage**: Temporary files on server before Cloudinary upload

---

## 3. Main Features and Modules

### **Authentication & User Management**
- **Signup/Login**: Email-based registration with password hashing
- **OTP Verification**: Email-based OTP (5-minute expiration) for account verification
- **Password Reset**: Forgot password with email-based reset token
- **Change Password**: Authenticated users can update passwords
- **User Roles**: Three account types with distinct features

### **Course Management**
- **Course Creation**: Instructors create courses with details (name, description, price, tags, category)
- **Course Structure**: Hierarchical structure (Course → Sections → SubSections/Lectures)
- **Course Publishing**: Draft and Published status
- **Course Editing**: Instructors can modify course details, sections, and subsections
- **Course Deletion**: Delete entire courses with cleanup
- **Course Catalog**: Browse all courses by category
- **Course Search & Filter**: By category and tags

### **Student Features**
- **Course Enrollment**: Purchase and enroll in courses
- **Course Progress Tracking**: Mark lectures as completed
- **Video Learning**: Watch course videos with progress tracking
- **Course Dashboard**: View enrolled courses and progress
- **Course Completion**: Track completion percentage

### **Payments & Payments**
- **Razorpay Integration**: Complete payment flow with order creation
- **Payment Verification**: HMAC-SHA256 signature verification
- **Auto-Enrollment**: Automatic course enrollment after successful payment
- **Payment Success Email**: Confirmation emails with payment details

### **Community Features**
- **Ratings & Reviews**: Students can rate and review courses
- **Average Rating Calculation**: Aggregate ratings display
- **Contact Form**: Contact support with email notifications

### **Instructor Dashboard**
- **Course Analytics**: View course statistics and student enrollment
- **Student Management**: See enrolled students per course
- **Course Performance**: Track ratings and reviews

### **Profile Management**
- **User Details**: First name, last name, email, contact number
- **Profile Information**: Gender, date of birth, about me, contact
- **Display Picture**: Upload and update profile picture via Cloudinary
- **Account Deletion**: Delete account with cascading cleanup

---

## 4. Authentication & Authorization Mechanisms

### **Authentication Layers**
```
JWT-Based Authentication:
├── Token Generation (on login/signup)
├── Token Storage (localStorage on client)
├── Token Verification (auth middleware on each protected request)
└── Token Refresh (stored in cookies or headers)
```

### **Token Extraction Points**
- Request Cookies: `req.cookies.token`
- Request Body: `req.body.token`
- Authorization Header: `req.header("Authorization").replace("Bearer ", "")`

### **Authorization (Role-Based Access Control)**

**Three User Roles:**

| Role | Permissions | Access |
|------|-----------|--------|
| **Student** | Enroll courses, provide ratings, view progress, purchase courses | Protected student routes |
| **Instructor** | Create/edit/delete courses, manage sections, view analytics, create content | Instructor-only routes |
| **Admin** | Full platform control, manage categories, approve content (implied) | Admin-only routes |

### **Middleware Architecture**
```
exports.auth()          → Validates JWT token for all authenticated users
exports.isStudent()     → Verifies accountType === "Student"
exports.isInstructor()  → Verifies accountType === "Instructor"
exports.isAdmin()       → Verifies accountType === "Admin"
```

### **Protected Routes Pattern**
```javascript
// Middleware chain example
router.post("/enrollCourse", 
  auth,        // First: verify token
  isStudent,   // Second: verify user is a student
  enrollCourse // Then: execute controller
)
```

---

## 5. Third-Party Service Integrations

### **Cloudinary (Image Management)**
```
Configuration: /server/config/cloudinary.js
├── Cloud Name: process.env.CLOUD_NAME
├── API Key: process.env.API_KEY
└── API Secret: process.env.API_SECRET
```
**Uses:**
- Course thumbnail upload
- User profile picture upload
- Content images
- Automatic image optimization and CDN delivery

### **Razorpay (Payment Gateway)**
```
Configuration: /server/config/razorpay.js
├── Key ID: process.env.REACT_APP_RAZORPAY_KEY
└── Key Secret: process.env.RAZORPAY_SECRET
```
**Features:**
- Create payment orders
- Verify payment signatures using HMAC-SHA256
- Support for INR currency
- Order receipt generation
- Integration with student payment flow

### **Nodemailer (Email Service)**
```
SMTP Configuration:
├── Host: process.env.MAIL_HOST
├── User: process.env.MAIL_USER
└── Password: process.env.MAIL_PASS
```
**Email Templates:**
- Email verification (OTP)
- Password update confirmation
- Course enrollment confirmation
- Payment success receipt
- Contact form responses

### **MongoDB (Database)**
```
Connection: process.env.MONGODB_URL
├── Direct connection string
├── No deprecated options
└── Error handling on connection failure
```

---

## 6. Data Models & Relationships

### **Core Data Models**

#### **User Model**
```
User {
  firstName: String (required)
  lastName: String (required)
  email: String (required, unique)
  password: String (hashed, required)
  accountType: Enum["Admin", "Student", "Instructor"] (required)
  active: Boolean (default: true)
  approved: Boolean (default: true, false for Instructor until approved)
  additionalDetails: ObjectId → Profile (required)
  courses: [ObjectId] → Course[] (instructor's courses or enrolled courses)
  token: String (password reset token)
  resetPasswordExpires: Date
  image: String (profile picture URL)
  courseProgress: [ObjectId] → CourseProgress[]
  timestamps: true
}
```

#### **Profile Model**
```
Profile {
  gender: String
  dateOfBirth: String
  about: String
  contactNumber: Number
}
```

#### **Course Model**
```
Course {
  courseName: String
  courseDescription: String
  instructor: ObjectId → User (required)
  whatYouWillLearn: String
  courseContent: [ObjectId] → Section[]
  ratingAndReviews: [ObjectId] → RatingAndReview[]
  price: Number
  thumbnail: String (Cloudinary URL)
  tag: [String] (required)
  category: ObjectId → Category
  studentsEnroled: [ObjectId] → User[]
  instructions: [String]
  status: Enum["Draft", "Published"]
  createdAt: Date (default: now)
}
```

#### **Section Model**
```
Section {
  sectionName: String
  subSection: [ObjectId] → SubSection[] (required)
}
```

#### **SubSection Model (Lectures)**
```
SubSection {
  title: String
  timeDuration: String
  description: String
  videoUrl: String (Cloudinary video URL)
}
```

#### **Category Model**
```
Category {
  name: String (required)
  description: String
  courses: [ObjectId] → Course[]
}
```

#### **RatingAndReview Model**
```
RatingAndReview {
  user: ObjectId → User (required)
  rating: Number (required, 1-5)
  review: String (required)
  course: ObjectId → Course (required, indexed)
}
```

#### **CourseProgress Model**
```
CourseProgress {
  courseID: ObjectId → Course
  userId: ObjectId → User
  completedVideos: [ObjectId] → SubSection[]
}
```

#### **OTP Model (Auto-Expiring)**
```
OTP {
  email: String (required)
  otp: String (required)
  createdAt: Date (expires after 5 minutes automatically)
}
```

### **Data Relationships Diagram**
```
User (Instructor)
  ├── 1 → many: Course (created courses)
  ├── 1 → 1: Profile (additionalDetails)
  └── 1 → many: RatingAndReview (written reviews)

User (Student)
  ├── many → many: Course (enrolled courses via studentsEnroled)
  ├── 1 → 1: Profile (additionalDetails)
  ├── 1 → many: CourseProgress (progress tracking)
  └── 1 → many: RatingAndReview (written reviews)

Course
  ├── 1 → many: Section (courseContent)
  ├── many → 1: User (instructor)
  ├── many → 1: Category
  ├── many → many: User (studentsEnroled)
  └── 1 → many: RatingAndReview

Section
  └── 1 → many: SubSection (subSection)

RatingAndReview
  ├── many → 1: User
  └── many → 1: Course
```

---

## 7. API Endpoints & Routes

### **Authentication Endpoints** (`/api/v1/auth`)
| Method | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| POST | `/sendotp` | Send OTP to email | No |
| POST | `/signup` | Register new user | No |
| POST | `/login` | User login | No |
| POST | `/changepassword` | Change password | Yes (auth) |
| POST | `/reset-password-token` | Generate reset token | No |
| POST | `/reset-password` | Reset password with token | No |

### **Course Endpoints** (`/api/v1/course`)
| Method | Endpoint | Purpose | Auth | Role |
|--------|----------|---------|------|------|
| POST | `/createCourse` | Create new course | Yes | Instructor |
| POST | `/editCourse` | Update course details | Yes | Instructor |
| POST | `/addSection` | Add section to course | Yes | Instructor |
| POST | `/updateSection` | Update section | Yes | Instructor |
| POST | `/deleteSection` | Remove section | Yes | Instructor |
| POST | `/addSubSection` | Add lecture/subsection | Yes | Instructor |
| POST | `/updateSubSection` | Update lecture | Yes | Instructor |
| POST | `/deleteSubSection` | Remove lecture | Yes | Instructor |
| GET | `/getInstructorCourses` | Get all instructor's courses | Yes | Instructor |
| GET | `/getAllCourses` | Get all published courses | No | Public |
| POST | `/getCourseDetails` | Get course full details | No | Public |
| POST | `/getFullCourseDetails` | Get detailed course (authenticated) | Yes | Student |
| POST | `/createRating` | Add course rating/review | Yes | Student |
| GET | `/getReviews` | Get all course reviews | No | Public |
| POST | `/updateCourseProgress` | Mark lecture as completed | Yes | Student |
| GET | `/showAllCategories` | Get all categories | No | Public |
| POST | `/getCategoryPageDetails` | Get category page data | No | Public |

### **Payment Endpoints** (`/api/v1/payment`)
| Method | Endpoint | Purpose | Auth | Role |
|--------|----------|---------|------|------|
| POST | `/capturePayment` | Create Razorpay order | Yes | Student |
| POST | `/verifyPayment` | Verify payment & enroll | Yes | Student |
| POST | `/sendPaymentSuccessEmail` | Send confirmation email | Yes | Student |

### **Profile Endpoints** (`/api/v1/profile`)
| Method | Endpoint | Purpose | Auth | Role |
|--------|----------|---------|------|------|
| GET | `/getUserDetails` | Get user profile details | Yes | All |
| PUT | `/updateProfile` | Update profile information | Yes | All |
| DELETE | `/deleteProfile` | Delete account | Yes | All |
| PUT | `/updateDisplayPicture` | Update profile picture | Yes | All |
| GET | `/getEnrolledCourses` | Get enrolled courses | Yes | Student |
| GET | `/instructorDashboard` | Get instructor analytics | Yes | Instructor |

### **Contact Endpoints** (`/api/v1/reach`)
| Method | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| POST | `/contact` | Submit contact form | No |

---

## 8. Payment System Implementation

### **Payment Flow Architecture**

```
Student Initiates Purchase
    ↓
Frontend: "Capture Payment" Request
    ↓
Backend: createPayment() 
    ├── Validate courses exist
    ├── Check if already enrolled
    ├── Calculate total amount
    └── Create Razorpay order
    ↓
Frontend: Display Razorpay Payment Modal
    ├── User enters payment details
    └── Razorpay processes payment
    ↓
Frontend: "Verify Payment" Request
    ├── razorpay_order_id
    ├── razorpay_payment_id
    └── razorpay_signature
    ↓
Backend: verifyPayment()
    ├── Verify signature: HMAC-SHA256
    ├── If valid: enrollStudents()
    │   ├── Add student to course.studentsEnroled
    │   ├── Add course to user.courses
    │   └── Create CourseProgress record
    └── If invalid: Reject payment
    ↓
Frontend: "Send Success Email" Request
    ↓
Backend: sendPaymentSuccessEmail()
    └── Email confirmation to student
    ↓
Student Enrolled in Course ✓
```

### **Key Features**
- **Order Creation**: Razorpay generates unique order ID with receipt
- **Amount in Paise**: Converted (amount * 100) for Razorpay API
- **Signature Verification**: HMAC-SHA256 using `RAZORPAY_SECRET`
- **Multi-Course Checkout**: Students can purchase multiple courses at once
- **Automatic Enrollment**: Enrollment happens after verification, before email
- **Duplicate Prevention**: Check if student already enrolled before processing
- **Email Confirmation**: Payment details sent to student's email

### **Razorpay Integration Config**
```javascript
// server/config/razorpay.js
{
  key_id: process.env.REACT_APP_RAZORPAY_KEY,
  key_secret: process.env.RAZORPAY_SECRET
}
```

---

## 9. Role-Based Access Control (RBAC)

### **Permission Matrix**

| Feature | Student | Instructor | Admin | Public |
|---------|---------|-----------|-------|--------|
| **Auth** | signup, login, OTP | signup, login, OTP | signup, login, OTP | sendOTP |
| **Course Creation** | ❌ | ✅ | ✅ | ❌ |
| **Course Editing** | ❌ | ✅ (own) | ✅ (all) | ❌ |
| **Course Deletion** | ❌ | ✅ (own) | ✅ (all) | ❌ |
| **Add Sections** | ❌ | ✅ (own) | ✅ | ❌ |
| **View Courses** | ✅ | ✅ | ✅ | ✅ |
| **Enroll Course** | ✅ | ❌ | ❌ | ❌ |
| **Proceed Payment** | ✅ | ❌ | ❌ | ❌ |
| **Watch Videos** | ✅ (enrolled) | ❌ | ❌ | ❌ |
| **Track Progress** | ✅ (own) | ❌ | ❌ | ❌ |
| **Rate/Review** | ✅ (enrolled) | ❌ | ❌ | ❌ |
| **View Dashboard** | ✅ | ✅ | ✅ | ❌ |
| **Delete Account** | ✅ (own) | ✅ (own) | ✅ (all) | ❌ |

### **Middleware Implementation**
```javascript
// Protecting instructor routes
router.post("/createCourse", auth, isInstructor, createCourse)
// auth: checks JWT
// isInstructor: checks accountType === "Instructor"
```

---

## 10. Architecture Pattern

### **Architectural Design**
**E-gurukul** follows a **three-tier architecture pattern**:

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                       │
│                      (React Frontend)                       │
├─────────────────────────────────────────────────────────────┤
│  Pages │ Components │ Redux Store │ Services (API Calls)   │
└─────────────────────────────────────────────────────────────┘
                            ↕ HTTP/HTTPS
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                        │
│                   (Express.js Backend)                      │
├─────────────────────────────────────────────────────────────┤
│  Routes │ Controllers │ Middleware │ Business Logic        │
└─────────────────────────────────────────────────────────────┘
                            ↕ Database Queries
┌─────────────────────────────────────────────────────────────┐
│                      DATA LAYER                             │
│                   (MongoDB + Models)                        │
├─────────────────────────────────────────────────────────────┤
│  Collections │ Schemas │ Indexes │ Relationships           │
└─────────────────────────────────────────────────────────────┘
```

### **Design Patterns Used**

#### **1. MVC Pattern (Backend)**
- **Models**: Mongoose schemas (`/server/models/`)
- **Views**: JSON API responses
- **Controllers**: Business logic (`/server/controllers/`)

#### **2. Redux Pattern (Frontend)**
- **Actions**: Redux slices with `createSlice` (auth, cart, course, profile, viewCourse)
- **Reducers**: Handled by Redux Toolkit
- **Store**: Centralized state management
- **Selectors**: `useSelector` hooks to access state

#### **3. Route Protection Pattern**
- **OpenRoute**: For unauthenticated users (login, signup)
- **PrivateRoute**: Requires authentication
- **Role-based Routes**: Conditional rendering based on accountType

#### **4. Service Layer Pattern**
```
API Layer:
├── src/services/apiConnector.js (Axios instance)
├── src/services/apis.js (Endpoint definitions)
└── src/services/operations/ (Feature-specific API calls)
    ├── authAPI.js
    ├── courseDetailsAPI.js
    ├── profileAPI.js
    ├── SettingsAPI.js
    └── studentFeaturesAPI.js
```

#### **5. Middleware Pattern**
```
Backend Middleware Stack:
├── express.json() → Parse JSON body
├── cookieParser() → Parse cookies
├── cors() → Handle cross-origin
├── fileUpload() → Handle file uploads
├── auth → Verify JWT token
├── isStudent/isInstructor/isAdmin → Check role
└── Controllers → Execute business logic
```

#### **6. Folder Structure Organization**
```
Server (Backend):
├── config/ → External service configuration
├── controllers/ → Request handlers (business logic)
├── middleware/ → Request interceptors
├── models/ → Database schemas
├── routes/ → API endpoint definitions
├── utils/ → Helper functions
└── mail/templates/ → Email templates

Client (Frontend):
├── pages/ → Full-page components (route-level)
├── components/ → Reusable UI components
├── services/ → API integration
├── slices/ → Redux state management
├── hooks/ → Custom React hooks
├── utils/ → Helper functions
├── data/ → Static data & constants
└── assets/ → Images, logos, fonts
```

### **Communication Pattern**
```
Frontend Request Flow:
  1. Component calls API function from services/
  2. Service uses apiConnector (Axios) to send HTTP request
  3. Request includes JWT token in header or cookies
  4. Backend receives, verifies auth middleware
  5. Controller executes business logic
  6. Database query via Mongoose
  7. Response sent back to client
  8. Redux slice updates application state
  9. Component re-renders with new data
```

### **State Management Strategy**
```
Redux Slices:
├── authSlice → token, signup data, loading
├── cartSlice → courses in cart, total price
├── courseSlice → course catalog, filtered courses
├── profileSlice → user details, enrolled courses
└── viewCourseSlice → current course viewing, progress
```

### **Data Flow Summary**
```
User Action
    ↓
Event Handler (onClick, onSubmit)
    ↓
Dispatch Redux Action
    ↓
Call API Service Function
    ↓
Send HTTP Request to Backend
    ↓
Backend Middleware & Controller Processing
    ↓
Database Operation (MongoDB via Mongoose)
    ↓
Send HTTP Response
    ↓
Redux Reducer Updates State
    ↓
Component Re-renders with New State
```

---

## Summary Table

| Aspect | Implementation |
|--------|-----------------|
| **Architecture** | Three-tier (Client-Server-Database) |
| **Frontend Pattern** | MVC with Redux state management |
| **Backend Pattern** | MVC with middleware chain |
| **Authentication** | JWT-based with token in cookies/headers |
| **Authorization** | Role-based access control (3 roles) |
| **Database** | MongoDB with Mongoose ODM |
| **Payments** | Razorpay with HMAC-SHA256 verification |
| **File Storage** | Cloudinary CDN for images |
| **Email Service** | Nodemailer with SMTP |
| **API Style** | RESTful with JSON responses |
| **Security** | Password hashing (bcrypt), JWT, CORS, OTP verification |
| **Deployment Strategy** | Separate frontend (Netlify/Vercel) & backend (Heroku/Railway) |

---

## Key Interview Talking Points

✅ **Full-stack MERN (minus React Native) implementation**
✅ **Complex payment integration with signature verification**
✅ **Role-based authorization with middleware pattern**
✅ **Hierarchical course structure (Course > Sections > SubSections)**
✅ **Student progress tracking with CourseProgress model**
✅ **Email-based OTP for secure registration**
✅ **Cloudinary integration for media management**
✅ **Redux state management for complex application state**
✅ **RESTful API design with proper HTTP methods**
✅ **MongoDB relationships and referencing**
✅ **Scalable architecture with service layer pattern**
✅ **Auto-expiring OTP records with MongoDB TTL**
✅ **Multi-course enrollment and batch payment processing**
✅ **Instructor dashboard with analytics capabilities**
✅ **Community features (ratings, reviews, contact form)**

