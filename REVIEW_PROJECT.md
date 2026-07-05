# 📋 REVIEW DỰ ÁN - HỆ THỐNG THI CHỨNG CHỈ GIAO THÔNG

## 🏗️ TỔNG QUAN DỰ ÁN

Đây là một ứng dụng **full-stack** để thi và quản lý chứng chỉ giao thông, bao gồm:
- **Backend**: Node.js + Express + SQL Server
- **Frontend**: React + React Router
- **Chức năng chính**: Thi thử, thi thật, quản lý chứng chỉ, quản trị hệ thống

---

## 📁 CẤU TRÚC DỰ ÁN

```
thi thu/
├── backend/              # Server Node.js
│   ├── config/          # Cấu hình database
│   ├── controllers/     # Logic xử lý business
│   ├── middleware/      # Authentication & Authorization
│   ├── routes/          # Định nghĩa API routes
│   ├── uploads/         # Lưu trữ file upload (avatars)
│   └── server.js        # Entry point
│
└── frontend/            # Client React
    ├── src/
    │   ├── components/  # React components tái sử dụng
    │   ├── pages/       # Các trang chính
    │   ├── styles/      # CSS files
    │   └── utils/       # Utilities (auth helpers)
    └── public/          # Static files
```

---

## 🛠️ CÔNG NGHỆ SỬ DỤNG

### Backend
- **Express.js** (v5.1.0) - Web framework
- **MSSQL** (v11.0.1) - SQL Server driver
- **JWT** (jsonwebtoken) - Authentication
- **bcryptjs** - Password hashing (⚠️ **LƯU Ý**: Code hiện tại KHÔNG dùng bcrypt, mật khẩu lưu plaintext!)
- **Multer** - File upload handling
- **dotenv** - Environment variables
- **Nodemon** - Development auto-reload

### Frontend
- **React** (v18.2.0) - UI framework
- **React Router DOM** (v7.8.2) - Routing
- **Axios** - HTTP client (có trong dependencies nhưng code dùng fetch)
- **GSAP** - Animation library
- **html2canvas + jspdf** - Export certificate to PDF
- **lucide-react** - Icons
- **react-icons** - Icons

---

## 🔄 LUỒNG HOẠT ĐỘNG

### 1. **LUỒNG XÁC THỰC (Authentication)**

```
User → Register/Login → Backend kiểm tra → JWT Token → Lưu localStorage
```

**Chi tiết:**
- **Đăng ký** (`POST /api/auth/register`):
  - Nhận: `email`, `password`, `fullName`
  - Kiểm tra email đã tồn tại
  - Tạo user mới với role `'user'`
  - Trả về JWT token (expires: 7 days)

- **Đăng nhập** (`POST /api/auth/login`):
  - Nhận: `email`, `password`
  - So sánh password trực tiếp (⚠️ **KHÔNG hash**)
  - Trả về JWT token

- **Middleware `authenticateToken`**:
  - Kiểm tra header `Authorization: Bearer <token>`
  - Verify JWT và gắn `req.user` (userId, email, role)

- **Middleware `authenticateAdmin`**:
  - Kiểm tra token hợp lệ
  - Verify user có role `'admin'` và `IsActive = 1`
  - Gắn `req.adminUser`

### 2. **LUỒNG THI THỬ (Practice Exam)**

```
User → /quiz → PracticeExam component → GET /api/questions/random?count=25
→ Hiển thị 25 câu hỏi random → User làm bài → Xem kết quả + giải thích
```

**API:**
- `GET /api/questions/random?count=25&shuffleOptions=true`
  - Lấy câu hỏi random từ database
  - Có thể shuffle thứ tự đáp án A/B/C/D
  - Không cần authentication

### 3. **LUỒNG THI THẬT (Official Exam)**

```
User đăng nhập → Kiểm tra profile đầy đủ → /exam → OfficialExam component
→ GET /api/questions/official (20 câu) → Làm bài → Submit
→ POST /api/certificate/eligibility → Đánh giá đậu/rớt
→ Nếu đậu: POST /api/certificate/issue-name → Tạo chứng chỉ
```

**Điều kiện thi thật:**
- ✅ Phải đăng nhập
- ✅ Profile phải đầy đủ: `fullName`, `phone`, `dateOfBirth`, `gender`, `address`, `idCard`
- ✅ Làm 20 câu hỏi
- ✅ Quy tắc đậu: **Sai ≤ 3 câu** (tức đúng ≥ 17/20)

**API Certificate:**
- `POST /api/certificate/eligibility`: Đánh giá kết quả thi
  - Body: `{ correct: number, total: number }`
  - Tạo/update bản ghi `Certificates` và `Results`
  - Trả về `isPassed: boolean`

- `POST /api/certificate/issue-name`: Khóa tên trên chứng chỉ
  - Body: `{ certificateName: string }`
  - Set `isLocked = 1` (không thể sửa sau)

- `GET /api/certificate/status`: Kiểm tra trạng thái chứng chỉ

### 4. **LUỒNG QUẢN TRỊ (Admin Dashboard)**

```
Admin đăng nhập → /admin → AdminDashboard
→ Tất cả routes yêu cầu authenticateAdmin middleware
```

**Admin APIs:**
- **User Management**: CRUD users, toggle status, update role
- **Question Management**: CRUD questions
- **Dashboard Stats**: Thống kê tổng quan
- **Exam Management**: Quản lý kỳ thi
- **Practice Exam Management**: Quản lý đề thi thử

### 5. **LUỒNG QUẢN LÝ HỒ SƠ**

```
User → /profile → GET /api/auth/profile → Hiển thị thông tin
→ Cập nhật → PUT /api/auth/profile
→ Upload avatar → POST /api/auth/avatar (multipart/form-data)
```

**Upload Avatar:**
- Multer lưu vào `backend/uploads/avatars/`
- Filename: `{userId}-{timestamp}.{ext}`
- Update `ProfileImage` trong database

---

## 🚀 CÁCH CHẠY DỰ ÁN

### **YÊU CẦU HỆ THỐNG:**
- Node.js (v14+)
- SQL Server (hoặc SQL Server Express)
- npm hoặc yarn

### **BƯỚC 1: Cấu hình Backend**

1. **Tạo file `.env` trong thư mục `backend/`:**

```env
# Database Configuration
DB_USER=your_sql_server_username
DB_PASSWORD=your_sql_server_password
DB_SERVER=localhost  # hoặc IP/instance name
DB_DATABASE=your_database_name

# JWT Secret
JWT_SECRET=your-secret-key-change-this-in-production

# Server Port (optional, default: 5000)
PORT=5000
```

2. **Cài đặt dependencies:**

```bash
cd backend
npm install
```

3. **Chạy server:**

```bash
npm start
# hoặc
nodemon server.js
```

Server sẽ chạy tại: `http://localhost:5000`

### **BƯỚC 2: Cấu hình Frontend**

1. **Cài đặt dependencies:**

```bash
cd frontend
npm install
```

2. **Kiểm tra API endpoint:**

Mở file `frontend/src/utils/auth.js` và đảm bảo:
```javascript
export const API_BASE = 'http://localhost:5000';
```

3. **Chạy development server:**

```bash
npm start
```

Frontend sẽ chạy tại: `http://localhost:3000` (hoặc port khác nếu 3000 bị chiếm)

### **BƯỚC 3: Cấu hình Database**

**Cần tạo các bảng sau trong SQL Server:**

1. **Users** (Người dùng):
   - `Id` (INT, PK, Identity)
   - `Username` (VARCHAR)
   - `Email` (VARCHAR, UNIQUE)
   - `Password` (VARCHAR) ⚠️ **Lưu plaintext**
   - `FullName` (VARCHAR)
   - `Phone` (VARCHAR)
   - `DateOfBirth` (DATE)
   - `Gender` (VARCHAR)
   - `Address` (VARCHAR)
   - `IDCard` (VARCHAR)
   - `ProfileImage` (VARCHAR)
   - `Role` (VARCHAR) - 'user' hoặc 'admin'
   - `IsActive` (BIT)
   - `HasLicense` (BIT)
   - `LicenseScore`, `LicenseClass`, `LicenseDate`
   - `ResetToken`, `ResetTokenExpires`
   - `CreatedAt`, `UpdatedAt` (DATETIME)

2. **Questions** (Câu hỏi):
   - `Id` (INT, PK, Identity)
   - `QuestionText` (NVARCHAR)
   - `OptionA`, `OptionB`, `OptionC`, `OptionD` (NVARCHAR)
   - `CorrectAnswer` (VARCHAR) - 'A', 'B', 'C', hoặc 'D'
   - `IsCritical` (BIT) - Câu hỏi điểm liệt
   - `Category` (VARCHAR)
   - `Explanation` (NVARCHAR) - Giải thích đáp án

3. **Certificates** (Chứng chỉ):
   - `Id` (INT, PK, Identity)
   - `userId` (INT, FK → Users.Id)
   - `certificateName` (NVARCHAR)
   - `isPassed` (BIT)
   - `isLocked` (BIT)
   - `score` (INT) - Điểm thang 10
   - `criticalCorrect` (BIT)
   - `CorrectAnswers` (INT)
   - `TotalQuestions` (INT)
   - `ResultId` (INT, FK → Results.Id)
   - `CertPath` (NVARCHAR) - Đường dẫn file PDF
   - `issuedAt` (DATETIME)
   - `UpdatedAt` (DATETIME)

4. **Results** (Kết quả thi):
   - `Id` (INT, PK, Identity)
   - `UserId` (INT, FK → Users.Id)
   - `Score` (INT)
   - `Passed` (BIT)
   - `AttemptDate` (DATETIME)

---

## 🔍 ĐIỂM MẠNH

✅ **Cấu trúc rõ ràng**: Tách biệt backend/frontend, routes/controllers  
✅ **JWT Authentication**: Bảo mật API với token  
✅ **Role-based Access**: Phân quyền admin/user  
✅ **File Upload**: Hỗ trợ upload avatar với Multer  
✅ **Responsive UI**: Sử dụng React với animations (GSAP)  
✅ **Error Handling**: Có try-catch và validation cơ bản  

---

## ⚠️ VẤN ĐỀ CẦN KHẮC PHỤC

### 🔴 **BẢO MẬT NGHIÊM TRỌNG:**

1. **Mật khẩu lưu plaintext:**
   - ❌ Code có `bcryptjs` nhưng KHÔNG sử dụng
   - ✅ **Cần**: Hash password trước khi lưu database
   ```javascript
   const bcrypt = require('bcryptjs');
   const hashedPassword = await bcrypt.hash(password, 10);
   ```

2. **JWT Secret mặc định:**
   - ❌ `JWT_SECRET = 'your-secret-key'` nếu không có env
   - ✅ **Cần**: Bắt buộc phải có `.env` với secret mạnh

3. **CORS quá mở:**
   - ❌ `Access-Control-Allow-Origin: '*'` cho phép mọi domain
   - ✅ **Cần**: Chỉ cho phép domain frontend cụ thể

4. **SQL Injection risk:**
   - ✅ Đã dùng parameterized queries (`input()`) - **TỐT**
   - ⚠️ Nhưng một số query có thể cần review thêm

### 🟡 **CHẤT LƯỢNG CODE:**

1. **Error handling chưa đầy đủ:**
   - Một số catch block chỉ log, không trả lỗi chi tiết
   - Thiếu validation input ở nhiều endpoint

2. **Console.log trong production:**
   - Nhiều `console.log` debug nên xóa hoặc dùng logger

3. **Hardcoded values:**
   - Một số magic numbers (7 days token, 2MB file size) nên đưa vào config

4. **Database connection:**
   - Không có retry logic nếu connection fail
   - Không có connection pooling config rõ ràng

### 🟢 **CẢI THIỆN UX:**

1. **Loading states:**
   - Một số component thiếu loading indicator

2. **Error messages:**
   - Một số lỗi trả về tiếng Việt, một số tiếng Anh - nên thống nhất

3. **Form validation:**
   - Frontend validation có thể cải thiện (email format, password strength)

---

## 📝 GỢI Ý CẢI THIỆN

### **Ngắn hạn:**
1. ✅ Hash password với bcryptjs
2. ✅ Thêm validation cho tất cả input
3. ✅ Cấu hình CORS đúng cách
4. ✅ Tạo file `.env.example` để hướng dẫn
5. ✅ Thêm README.md với hướng dẫn setup database

### **Dài hạn:**
1. ✅ Thêm unit tests (Jest)
2. ✅ Thêm API documentation (Swagger/OpenAPI)
3. ✅ Implement rate limiting
4. ✅ Thêm logging system (Winston)
5. ✅ Optimize database queries (indexes)
6. ✅ Implement caching (Redis)
7. ✅ Thêm email service cho forgot password
8. ✅ Implement file size limits và virus scanning cho uploads

---

## 🎯 KẾT LUẬN

Dự án có **cấu trúc tốt** và **logic rõ ràng**, phù hợp cho môi trường development. Tuy nhiên, cần **khắc phục các vấn đề bảo mật** trước khi deploy production, đặc biệt là:
- Hash password
- Cấu hình CORS
- JWT secret mạnh
- Validation đầy đủ

**Đánh giá tổng thể: 7/10** ⭐⭐⭐⭐⭐⭐⭐

---

## 📞 HỖ TRỢ

Nếu cần hỗ trợ thêm về:
- Setup database schema
- Fix security issues
- Implement features mới
- Optimize performance

Vui lòng liên hệ hoặc tạo issue trong repository.




