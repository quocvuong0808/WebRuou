# 🚀 Hướng Dẫn Chạy Project

## 📋 Yêu Cầu Hệ Thống

Trước khi bắt đầu, đảm bảo bạn đã cài đặt:

- **Node.js** (phiên bản 14.x trở lên) - [Download tại đây](https://nodejs.org/)
- **npm** (đi kèm với Node.js) hoặc **yarn**
- **MySQL** (phiên bản 5.7 trở lên) - [Download tại đây](https://dev.mysql.com/downloads/mysql/)
- **Git** (để clone project) - [Download tại đây](https://git-scm.com/)

---

## 📦 Bước 1: Clone Project (Nếu chưa có)

```bash
git clone <repository-url>
cd webruou
```

---

## 🗄️ Bước 2: Setup Database

### 2.1. Tạo Database MySQL

1. Mở MySQL Command Line hoặc MySQL Workbench
2. Tạo database mới:

```sql
CREATE DATABASE pub CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Hoặc nếu muốn đặt tên khác, bạn có thể đổi tên trong file `.env` sau.

### 2.2. Import Database Schema

Chạy file SQL để tạo các bảng:

```bash
# Vào thư mục backend
cd backend

# Import database (chọn một trong các file sau):
# - database_setup.sql (schema cơ bản)
# - fruitshop_export.sql (có dữ liệu mẫu)
# - railway_deploy.sql (cho production)

mysql -u root -p pub < database_setup.sql
```

Hoặc mở MySQL Workbench và import file SQL trực tiếp.

**Lưu ý:** Nếu file `database_setup.sql` trống, bạn có thể:
- Sử dụng file `fruitshop_export.sql` (có dữ liệu mẫu)
- Hoặc chạy các migration files trong thư mục `backend/migrations/`

---

## ⚙️ Bước 3: Cấu Hình Environment Variables

### 3.1. Backend Environment Variables

Tạo file `.env` trong thư mục `backend/`:

```bash
cd backend
touch .env
```

Nội dung file `.env`:

```env
# Database Configuration
DB_HOST=127.0.0.1
DB_USER=root
DB_PASS=your_mysql_password
DB_NAME=pub

# Server Configuration
PORT=5000

# JWT Secret (tạo một chuỗi ngẫu nhiên, ví dụ: openssl rand -base64 32)
JWT_SECRET=your_super_secret_jwt_key_here_change_this_in_production

# Email Configuration (Optional - chỉ cần nếu muốn gửi email)
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-app-password

# Zalo Service (Optional)
ZALO_OA_ID=your_zalo_oa_id
ZALO_ACCESS_TOKEN=your_zalo_access_token
```

**Lưu ý:**
- Thay `your_mysql_password` bằng mật khẩu MySQL của bạn
- Thay `your_super_secret_jwt_key_here_change_this_in_production` bằng một chuỗi bí mật ngẫu nhiên
- Email và Zalo là optional, chỉ cần nếu bạn muốn sử dụng tính năng gửi email/notify qua Zalo

### 3.2. Frontend Environment Variables

Tạo file `.env` trong thư mục `frontend/`:

```bash
cd frontend
touch .env
```

Nội dung file `.env`:

```env
# API URL
REACT_APP_API_URL=http://localhost:5000/api
```

**Lưu ý:** Nếu backend chạy ở port khác, thay đổi URL tương ứng.

---

## 📥 Bước 4: Cài Đặt Dependencies

### 4.1. Cài Đặt Backend Dependencies

```bash
# Vào thư mục backend
cd backend

# Cài đặt packages
npm install
```

### 4.2. Cài Đặt Frontend Dependencies

```bash
# Vào thư mục frontend
cd frontend

# Cài đặt packages
npm install
```

**Lưu ý:** Quá trình cài đặt có thể mất vài phút tùy vào tốc độ mạng.

---

## 🚀 Bước 5: Chạy Project

### 5.1. Chạy Backend Server

Mở terminal/command prompt thứ nhất:

```bash
# Vào thư mục backend
cd backend

# Chạy server
npm start
```

Hoặc nếu muốn auto-reload khi code thay đổi (development):

```bash
# Cài đặt nodemon (nếu chưa có)
npm install -g nodemon

# Chạy với nodemon
nodemon server.js
```

**Kết quả mong đợi:**
```
Server is running on port 5000
```

Backend sẽ chạy tại: `http://localhost:5000`

### 5.2. Chạy Frontend Development Server

Mở terminal/command prompt thứ hai:

```bash
# Vào thư mục frontend
cd frontend

# Chạy development server
npm start
```

**Kết quả mong đợi:**
```
Compiled successfully!

You can now view frontend-new in the browser.

  Local:            http://localhost:3000
  On Your Network:  http://192.168.x.x:3000
```

Frontend sẽ tự động mở trình duyệt tại: `http://localhost:3000`

---

## ✅ Bước 6: Kiểm Tra

1. **Kiểm tra Backend:**
   - Mở trình duyệt: `http://localhost:5000`
   - Nếu thấy "Fruit Shop API running..." → Backend hoạt động tốt

2. **Kiểm tra Frontend:**
   - Mở trình duyệt: `http://localhost:3000`
   - Nếu thấy trang web → Frontend hoạt động tốt

3. **Kiểm tra Database Connection:**
   - Backend sẽ tự động kết nối database khi start
   - Nếu có lỗi kết nối, kiểm tra lại:
     - MySQL đã chạy chưa?
     - Thông tin trong `.env` đúng chưa?
     - Database đã được tạo chưa?

---

## 🔧 Troubleshooting (Xử Lý Lỗi)

### Lỗi: "Cannot connect to database"

**Nguyên nhân:**
- MySQL chưa chạy
- Thông tin database trong `.env` sai
- Database chưa được tạo

**Giải pháp:**
1. Kiểm tra MySQL đã chạy:
   ```bash
   # Windows
   net start mysql
   
   # Linux/Mac
   sudo systemctl start mysql
   ```

2. Kiểm tra lại file `.env` trong `backend/`:
   ```env
   DB_HOST=127.0.0.1
   DB_USER=root
   DB_PASS=your_password_here
   DB_NAME=pub
   ```

3. Tạo database nếu chưa có:
   ```sql
   CREATE DATABASE pub;
   ```

### Lỗi: "Port 5000 already in use"

**Giải pháp:**
- Đổi port trong file `backend/.env`:
  ```env
  PORT=5001
  ```
- Hoặc tắt ứng dụng đang dùng port 5000

### Lỗi: "Port 3000 already in use"

**Giải pháp:**
- React sẽ tự động hỏi bạn có muốn dùng port khác không
- Hoặc đóng ứng dụng đang dùng port 3000

### Lỗi: "Module not found"

**Giải pháp:**
```bash
# Xóa node_modules và cài lại
rm -rf node_modules
npm install
```

### Lỗi: "JWT_SECRET is not defined"

**Giải pháp:**
- Đảm bảo file `.env` trong `backend/` có biến `JWT_SECRET`
- Tạo JWT secret mới:
  ```bash
  # Linux/Mac
  openssl rand -base64 32
  
  # Hoặc tạo thủ công một chuỗi ngẫu nhiên
  ```

### Lỗi: "Cannot find module 'dotenv'"

**Giải pháp:**
```bash
cd backend
npm install dotenv
```

---

## 📝 Tạo Tài Khoản Admin (Nếu cần)

Sau khi database đã được setup, bạn có thể tạo tài khoản admin:

1. **Cách 1: Qua SQL**
   ```sql
   INSERT INTO users (username, email, password, role) 
   VALUES ('admin', 'admin@example.com', '$2a$10$hashed_password', 'admin');
   ```
   (Lưu ý: password phải được hash bằng bcrypt)

2. **Cách 2: Qua API Register**
   - Đăng ký tài khoản thông thường qua frontend
   - Sau đó update role thành 'admin' trong database:
     ```sql
     UPDATE users SET role = 'admin' WHERE username = 'your_username';
     ```

---

## 🎯 Scripts Hữu Ích

### Backend Scripts

```bash
# Chạy server
npm start

# Chạy với nodemon (auto-reload)
nodemon server.js

# Test database connection
node test-db.js
```

### Frontend Scripts

```bash
# Development server
npm start

# Build production
npm run build

# Run tests
npm test

# Generate sitemap
npm run build-sitemap
```

---

## 🌐 Cấu Trúc Ports

- **Frontend:** `http://localhost:3000`
- **Backend API:** `http://localhost:5000`
- **Backend Uploads:** `http://localhost:5000/uploads`

---

## 📦 Production Build

### Build Frontend cho Production

```bash
cd frontend
npm run build
```

Sau khi build, thư mục `frontend/build/` sẽ chứa các file tĩnh để deploy.

### Chạy Backend Production

```bash
cd backend
NODE_ENV=production npm start
```

---

## 🔐 Security Notes

1. **Không commit file `.env`** vào Git
2. **Đổi JWT_SECRET** trong production
3. **Sử dụng HTTPS** trong production
4. **Cấu hình CORS** đúng domain trong production

---

## 📚 Tài Liệu Tham Khảo

- [React Documentation](https://reactjs.org/)
- [Express.js Documentation](https://expressjs.com/)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [Node.js Documentation](https://nodejs.org/docs/)

---

## ✅ Checklist Trước Khi Chạy

- [ ] Đã cài đặt Node.js và npm
- [ ] Đã cài đặt MySQL và MySQL đang chạy
- [ ] Đã tạo database `pub` (hoặc tên khác)
- [ ] Đã import database schema
- [ ] Đã tạo file `.env` cho backend với đầy đủ thông tin
- [ ] Đã tạo file `.env` cho frontend
- [ ] Đã cài đặt dependencies cho backend (`npm install` trong `backend/`)
- [ ] Đã cài đặt dependencies cho frontend (`npm install` trong `frontend/`)
- [ ] Backend đang chạy tại port 5000
- [ ] Frontend đang chạy tại port 3000

---

## 🎉 Hoàn Thành!

Nếu tất cả các bước trên đều thành công, bạn đã có thể:

1. ✅ Truy cập frontend tại `http://localhost:3000`
2. ✅ Backend API hoạt động tại `http://localhost:5000/api`
3. ✅ Đăng ký/Đăng nhập tài khoản
4. ✅ Xem danh sách sản phẩm
5. ✅ Thêm sản phẩm vào giỏ hàng
6. ✅ Đặt hàng

**Chúc bạn code vui vẻ! 🚀**

