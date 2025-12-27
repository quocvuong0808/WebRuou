# 🔍 Hướng Dẫn Debug - Sản Phẩm Không Hiển Thị

## ✅ Đã Sửa Lỗi

**Lỗi đã được sửa:** Trong `HomePage.new.js`, key của ProductCard đã được sửa từ `product._id` sang `product.product_id || product.id || product._id` để tương thích với dữ liệu từ backend.

---

## 🔍 Các Nguyên Nhân Có Thể Gây Lỗi

### 1. Backend Chưa Chạy

**Kiểm tra:**
- Mở terminal và kiểm tra backend có đang chạy không
- Truy cập `http://localhost:5000` - nếu thấy "Fruit Shop API running..." thì backend đã chạy

**Giải pháp:**
```bash
cd backend
npm start
```

### 2. API URL Không Đúng

**Kiểm tra:**
- Mở file `frontend/.env` và kiểm tra:
  ```env
  REACT_APP_API_URL=http://localhost:5000/api
  ```

**Giải pháp:**
- Đảm bảo file `.env` tồn tại trong thư mục `frontend/`
- Nếu chưa có, tạo file `.env` với nội dung trên
- **Quan trọng:** Sau khi tạo/sửa file `.env`, phải **restart lại frontend server**

### 3. Database Chưa Có Dữ Liệu

**Kiểm tra:**
- Mở MySQL và kiểm tra bảng `products` có dữ liệu không:
  ```sql
  SELECT COUNT(*) FROM products;
  ```

**Giải pháp:**
- Nếu bảng trống, import dữ liệu mẫu:
  ```bash
  mysql -u root -p pub < backend/fruitshop_export.sql
  ```
- Hoặc thêm sản phẩm thủ công qua admin panel

### 4. CORS Error

**Kiểm tra:**
- Mở Developer Tools (F12) → Console tab
- Tìm lỗi: "Access to XMLHttpRequest blocked by CORS policy"

**Giải pháp:**
- Đảm bảo backend có cấu hình CORS:
  ```javascript
  // backend/server.js
  app.use(cors());
  ```
- Restart backend server

### 5. API Endpoint Không Tồn Tại

**Kiểm tra:**
- Mở Developer Tools (F12) → Network tab
- Reload trang và tìm request đến `/api/products/featured`
- Kiểm tra status code:
  - **404**: Endpoint không tồn tại
  - **500**: Server error
  - **Network Error**: Backend chưa chạy hoặc URL sai

**Giải pháp:**
- Kiểm tra backend route `/api/products/featured` có tồn tại không
- Kiểm tra `backend/routes/productRoute.js` có route `getFeatured` không

### 6. Lỗi Parse JSON

**Kiểm tra:**
- Console có lỗi: "Unexpected token", "JSON.parse error"

**Giải pháp:**
- Kiểm tra backend controller `getFeatured` trả về đúng format JSON
- Kiểm tra response có phải là array không

---

## 🛠️ Các Bước Debug Chi Tiết

### Bước 1: Kiểm Tra Backend

```bash
# Terminal 1 - Backend
cd backend
npm start

# Kiểm tra output:
# Server is running on port 5000
```

**Test API trực tiếp:**
```bash
# Mở trình duyệt hoặc dùng curl:
curl http://localhost:5000/api/products/featured?limit=8

# Hoặc mở trong browser:
http://localhost:5000/api/products/featured?limit=8
```

**Kết quả mong đợi:**
```json
[
  {
    "product_id": 1,
    "name": "Tên sản phẩm",
    "price": 100000,
    "image_url": "/uploads/xxx.jpg",
    ...
  },
  ...
]
```

### Bước 2: Kiểm Tra Frontend

```bash
# Terminal 2 - Frontend
cd frontend
npm start
```

**Mở Developer Tools (F12):**

1. **Console Tab:**
   - Tìm lỗi màu đỏ
   - Kiểm tra có log: `🚀 API Request: GET /products/featured` không
   - Kiểm tra có log: `✅ API Response: GET /products/featured` không

2. **Network Tab:**
   - Reload trang (F5)
   - Tìm request `featured?limit=8`
   - Kiểm tra:
     - **Status:** 200 (OK) hoặc 404/500 (Error)
     - **Response:** Xem dữ liệu trả về

### Bước 3: Kiểm Tra Dữ Liệu

**Trong Console của Browser, chạy:**
```javascript
// Kiểm tra API URL
console.log('API URL:', process.env.REACT_APP_API_URL);

// Test API call
fetch('http://localhost:5000/api/products/featured?limit=8')
  .then(res => res.json())
  .then(data => console.log('Products:', data))
  .catch(err => console.error('Error:', err));
```

---

## 🔧 Sửa Lỗi Cụ Thể

### Lỗi: "Network Error" hoặc "Failed to fetch"

**Nguyên nhân:** Backend chưa chạy hoặc URL sai

**Giải pháp:**
1. Kiểm tra backend đang chạy: `http://localhost:5000`
2. Kiểm tra file `frontend/.env`:
   ```env
   REACT_APP_API_URL=http://localhost:5000/api
   ```
3. Restart frontend server

### Lỗi: "404 Not Found" cho `/api/products/featured`

**Nguyên nhân:** Endpoint không tồn tại

**Giải pháp:**
1. Kiểm tra `backend/routes/productRoute.js` có:
   ```javascript
   router.get('/featured', productController.getFeatured);
   ```

2. Kiểm tra `backend/controllers/productController.js` có function `getFeatured`:
   ```javascript
   exports.getFeatured = async (req, res) => {
     // ...
   };
   ```

3. Nếu không có, backend sẽ fallback về `getAllProducts` (đã được xử lý trong `productService.js`)

### Lỗi: "Cannot read property 'map' of undefined"

**Nguyên nhân:** API trả về data không phải array

**Giải pháp:**
- Kiểm tra `getFeaturedProducts` trong `productService.js` có xử lý đúng không
- Đảm bảo luôn trả về array, ngay cả khi lỗi:
  ```javascript
  return response.data || [];
  ```

### Lỗi: "Products is not defined" hoặc "[object Object]"

**Nguyên nhân:** Error object được render trực tiếp

**Giải pháp:**
- Đã được xử lý trong `HomePage.new.js` với error handling
- Kiểm tra error message được hiển thị đúng

---

## 📋 Checklist Debug

- [ ] Backend đang chạy tại `http://localhost:5000`
- [ ] Frontend đang chạy tại `http://localhost:3000`
- [ ] File `frontend/.env` tồn tại và có `REACT_APP_API_URL=http://localhost:5000/api`
- [ ] Database `pub` đã được tạo và có dữ liệu trong bảng `products`
- [ ] API endpoint `/api/products/featured` trả về dữ liệu (test bằng browser)
- [ ] Console không có lỗi CORS
- [ ] Network tab không có request failed (màu đỏ)
- [ ] Response từ API là array JSON hợp lệ

---

## 🧪 Test Thủ Công

### Test 1: Kiểm Tra API Trực Tiếp

```bash
# Mở terminal
curl http://localhost:5000/api/products/featured?limit=8
```

**Kết quả mong đợi:** JSON array với các sản phẩm

### Test 2: Kiểm Tra Trong Browser Console

```javascript
// Mở Console (F12) và chạy:
fetch('http://localhost:5000/api/products')
  .then(res => res.json())
  .then(data => {
    console.log('Total products:', data.length || data.products?.length);
    console.log('First product:', data[0] || data.products?.[0]);
  });
```

### Test 3: Kiểm Tra Component State

Thêm vào `HomePage.new.js` tạm thời để debug:

```javascript
useEffect(() => {
  console.log('Products state:', products);
  console.log('Loading:', loading);
  console.log('Error:', error);
}, [products, loading, error]);
```

---

## 🎯 Giải Pháp Nhanh

Nếu vẫn không hiển thị sản phẩm sau khi đã kiểm tra tất cả:

1. **Restart cả Backend và Frontend:**
   ```bash
   # Terminal 1
   cd backend
   npm start
   
   # Terminal 2
   cd frontend
   npm start
   ```

2. **Clear Browser Cache:**
   - Ctrl + Shift + Delete
   - Chọn "Cached images and files"
   - Clear data

3. **Kiểm Tra Database:**
   ```sql
   -- Kiểm tra có sản phẩm không
   SELECT COUNT(*) FROM products;
   
   -- Xem một vài sản phẩm
   SELECT product_id, name, price FROM products LIMIT 5;
   ```

4. **Kiểm Tra Logs:**
   - Backend console: Xem có lỗi không
   - Frontend console (F12): Xem có lỗi JavaScript không
   - Network tab: Xem request có thành công không

---

## 📞 Nếu Vẫn Không Được

Kiểm tra và cung cấp thông tin sau:

1. **Backend console output** (copy toàn bộ)
2. **Frontend console errors** (F12 → Console → copy lỗi)
3. **Network tab** - Screenshot request đến `/api/products/featured`
4. **File `.env`** của cả backend và frontend (ẩn password)

---

## ✅ Kết Luận

Sau khi sửa lỗi key trong `HomePage.new.js`, nếu vẫn không hiển thị sản phẩm, nguyên nhân thường là:

1. **Backend chưa chạy** (80% trường hợp)
2. **API URL sai** trong `.env`
3. **Database chưa có dữ liệu**
4. **CORS error**

Hãy làm theo checklist trên để tìm và sửa lỗi!

