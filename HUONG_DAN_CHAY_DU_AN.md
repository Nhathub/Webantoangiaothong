# 🚀 HƯỚNG DẪN CHẠY DỰ ÁN

## ⚡ QUICK START

### **1. Backend Setup**

```bash
# Di chuyển vào thư mục backend
cd backend

# Cài đặt dependencies
npm install

# Tạo file .env
# (Xem mẫu bên dưới)

# Chạy server
npm start
```

**File `.env` mẫu (`backend/.env`):**
```env
DB_USER=sa
DB_PASSWORD=YourPassword123
DB_SERVER=localhost
DB_DATABASE=TrafficLicenseDB
JWT_SECRET=your-super-secret-key-change-this-in-production-min-32-chars
PORT=5000
```

### **2. Frontend Setup**

```bash
# Mở terminal mới, di chuyển vào thư mục frontend
cd frontend

# Cài đặt dependencies
npm install

# Chạy development server
npm start
```

Frontend sẽ tự động mở tại: `http://localhost:3000`

---

## 🗄️ SETUP DATABASE

### **Tạo Database trong SQL Server:**

```sql
-- 1. Tạo database
CREATE DATABASE TrafficLicenseDB;
GO

USE TrafficLicenseDB;
GO

-- 2. Tạo bảng Users
CREATE TABLE [dbo].[Users] (
    [Id] INT IDENTITY(1,1) PRIMARY KEY,
    [Username] NVARCHAR(100),
    [Email] NVARCHAR(255) UNIQUE NOT NULL,
    [Password] NVARCHAR(255) NOT NULL,
    [FullName] NVARCHAR(255),
    [Phone] NVARCHAR(20),
    [DateOfBirth] DATE,
    [Gender] NVARCHAR(10),
    [Address] NVARCHAR(500),
    [IDCard] NVARCHAR(20),
    [ProfileImage] NVARCHAR(500),
    [Role] NVARCHAR(20) DEFAULT 'user',
    [IsActive] BIT DEFAULT 1,
    [HasLicense] BIT DEFAULT 0,
    [LicenseScore] INT,
    [LicenseClass] NVARCHAR(10),
    [LicenseDate] DATE,
    [ResetToken] NVARCHAR(500),
    [ResetTokenExpires] DATETIME,
    [CreatedAt] DATETIME DEFAULT GETDATE(),
    [UpdatedAt] DATETIME DEFAULT GETDATE()
);
GO

-- 3. Tạo bảng Questions
CREATE TABLE [dbo].[Questions] (
    [Id] INT IDENTITY(1,1) PRIMARY KEY,
    [QuestionText] NVARCHAR(MAX) NOT NULL,
    [OptionA] NVARCHAR(MAX),
    [OptionB] NVARCHAR(MAX),
    [OptionC] NVARCHAR(MAX),
    [OptionD] NVARCHAR(MAX),
    [CorrectAnswer] VARCHAR(1) NOT NULL, -- 'A', 'B', 'C', hoặc 'D'
    [IsCritical] BIT DEFAULT 0,
    [Category] NVARCHAR(100),
    [Explanation] NVARCHAR(MAX)
);
GO

-- 4. Tạo bảng Results
CREATE TABLE [dbo].[Results] (
    [Id] INT IDENTITY(1,1) PRIMARY KEY,
    [UserId] INT NOT NULL,
    [Score] INT,
    [Passed] BIT DEFAULT 0,
    [AttemptDate] DATETIME DEFAULT GETDATE(),
    FOREIGN KEY ([UserId]) REFERENCES [dbo].[Users]([Id])
);
GO

-- 5. Tạo bảng Certificates
CREATE TABLE [dbo].[Certificates] (
    [Id] INT IDENTITY(1,1) PRIMARY KEY,
    [userId] INT NOT NULL,
    [certificateName] NVARCHAR(255),
    [isPassed] BIT DEFAULT 0,
    [isLocked] BIT DEFAULT 0,
    [score] INT,
    [criticalCorrect] BIT,
    [CorrectAnswers] INT,
    [TotalQuestions] INT,
    [ResultId] INT,
    [CertPath] NVARCHAR(500),
    [issuedAt] DATETIME,
    [UpdatedAt] DATETIME DEFAULT GETDATE(),
    FOREIGN KEY ([userId]) REFERENCES [dbo].[Users]([Id]),
    FOREIGN KEY ([ResultId]) REFERENCES [dbo].[Results]([Id])
);
GO

-- 6. Tạo admin user mẫu (password: admin123)
-- ⚠️ LƯU Ý: Trong production, cần hash password!
INSERT INTO [dbo].[Users] ([Username], [Email], [Password], [FullName], [Role], [IsActive])
VALUES ('admin', 'admin@example.com', 'admin123', 'Administrator', 'admin', 1);
GO

-- 7. Thêm một số câu hỏi mẫu
INSERT INTO [dbo].[Questions] ([QuestionText], [OptionA], [OptionB], [OptionC], [OptionD], [CorrectAnswer], [IsCritical], [Category], [Explanation])
VALUES 
    (N'Khi tham gia giao thông, người điều khiển xe phải đi bên nào?', 
     N'Đi bên phải', N'Đi bên trái', N'Đi giữa đường', N'Tùy ý', 
     'A', 1, N'Luật giao thông', N'Người điều khiển xe phải đi bên phải theo chiều đi của mình.'),
    
    (N'Khi gặp đèn đỏ, người điều khiển xe phải làm gì?', 
     N'Dừng lại', N'Tiếp tục đi', N'Đi chậm lại', N'Vượt qua', 
     'A', 1, N'Biển báo', N'Khi gặp đèn đỏ, bắt buộc phải dừng lại.'),
    
    (N'Tốc độ tối đa trong khu vực đông dân cư là bao nhiêu?', 
     N'50 km/h', N'60 km/h', N'70 km/h', N'80 km/h', 
     'A', 0, N'Tốc độ', N'Tốc độ tối đa trong khu vực đông dân cư là 50 km/h.');
GO
```

---

## ✅ KIỂM TRA HOẠT ĐỘNG

### **1. Kiểm tra Backend:**

Mở browser và truy cập:
- `http://localhost:5000/api/questions` - Nên trả về danh sách câu hỏi (hoặc empty array nếu chưa có data)

### **2. Kiểm tra Frontend:**

- Mở `http://localhost:3000`
- Trang chủ sẽ hiển thị
- Click vào "Thi thử" để test không cần đăng nhập
- Click vào "Thi thật" sẽ yêu cầu đăng nhập

### **3. Test Authentication:**

**Đăng ký user mới:**
```bash
POST http://localhost:5000/api/auth/register
Content-Type: application/json

{
  "email": "test@example.com",
  "password": "123456",
  "fullName": "Nguyễn Văn A"
}
```

**Đăng nhập:**
```bash
POST http://localhost:5000/api/auth/login
Content-Type: application/json

{
  "email": "test@example.com",
  "password": "123456"
}
```

---

## 🔧 TROUBLESHOOTING

### **Lỗi kết nối database:**
- ✅ Kiểm tra SQL Server đang chạy
- ✅ Kiểm tra thông tin trong `.env` (user, password, server, database)
- ✅ Kiểm tra firewall cho phép port 1433
- ✅ Thử kết nối bằng SQL Server Management Studio

### **Lỗi CORS:**
- ✅ Đảm bảo backend đang chạy tại port 5000
- ✅ Kiểm tra `API_BASE` trong `frontend/src/utils/auth.js`

### **Lỗi "Cannot find module":**
- ✅ Chạy `npm install` lại trong cả backend và frontend
- ✅ Xóa `node_modules` và `package-lock.json`, sau đó `npm install` lại

### **Lỗi port đã được sử dụng:**
- ✅ Thay đổi PORT trong `.env` (backend)
- ✅ Hoặc kill process đang dùng port đó:
  ```bash
  # Windows
  netstat -ano | findstr :5000
  taskkill /PID <PID> /F
  ```

---

## 📝 GHI CHÚ

- ⚠️ **Mật khẩu hiện tại lưu plaintext** - Cần fix trước khi deploy production
- ⚠️ **JWT_SECRET** phải là chuỗi ngẫu nhiên dài và phức tạp
- ✅ Backend chạy với `nodemon` nên sẽ tự reload khi có thay đổi code
- ✅ Frontend dùng `react-scripts` với hot reload

---

## 🎯 NEXT STEPS

Sau khi chạy được dự án, bạn có thể:
1. Thêm nhiều câu hỏi vào database
2. Test các chức năng: thi thử, thi thật, tạo chứng chỉ
3. Đăng nhập với admin account để quản lý hệ thống
4. Fix các vấn đề bảo mật (xem `REVIEW_PROJECT.md`)




