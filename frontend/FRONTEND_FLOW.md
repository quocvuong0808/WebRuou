# Luồng Hoạt Động Chi Tiết Của Frontend

## 📋 Mục Lục
1. [Tổng Quan Kiến Trúc](#tổng-quan-kiến-trúc)
2. [Khởi Tạo Ứng Dụng](#khởi-tạo-ứng-dụng)
3. [Context Providers & State Management](#context-providers--state-management)
4. [Routing & Navigation](#routing--navigation)
5. [Luồng Xử Lý Dữ Liệu](#luồng-xử-lý-dữ-liệu)
6. [Các Trang Chính & Luồng Người Dùng](#các-trang-chính--luồng-người-dùng)
7. [Hệ Thống API & Services](#hệ-thống-api--services)
8. [Hooks & Utilities](#hooks--utilities)

---

## 🏗️ Tổng Quan Kiến Trúc

Frontend được xây dựng bằng **React 18** với các công nghệ chính:
- **React Router DOM v7**: Điều hướng và routing
- **Axios**: HTTP client cho API calls
- **Context API**: Quản lý state toàn cục
- **Custom Hooks**: Tái sử dụng logic
- **React Helmet Async**: SEO và meta tags

### Cấu Trúc Thư Mục
```
frontend/src/
├── index.js              # Entry point
├── App.js                # Root component với routing
├── components/           # Các component tái sử dụng
├── pages/                # Các trang chính
├── context/              # Context providers (Auth, Cart, Notification)
├── services/             # API services
├── hooks/                # Custom hooks
└── utils/                # Utility functions
```

---

## 🚀 Khởi Tạo Ứng Dụng

### 1. Entry Point (`src/index.js`)

```javascript
// Bước 1: Render React app vào DOM
ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <HelmetProvider>
      <App />
    </HelmetProvider>
  </React.StrictMode>
);

// Bước 2: Khởi tạo authentication
authService.initializeAuth();
```

**Luồng khởi tạo:**
1. React render component `App` vào DOM element `#root`
2. Bọc trong `HelmetProvider` để hỗ trợ SEO
3. Gọi `authService.initializeAuth()` để:
   - Kiểm tra token trong localStorage/sessionStorage
   - Nếu có token, set Authorization header cho axios
   - Nếu có user data, khôi phục trạng thái đăng nhập
   - Nếu token hết hạn, thử refresh token

### 2. Root Component (`App.js`)

**Cấu trúc Provider Hierarchy:**
```
AuthProvider (ngoài cùng)
  └── CartProvider
      └── NotificationProvider
          └── Router
              └── Header + Routes + Footer + Chatbot
```

**Luồng:**
1. **AuthProvider** bao bọc toàn bộ app → quản lý authentication state
2. **CartProvider** → quản lý giỏ hàng (đọc từ localStorage khi mount)
3. **NotificationProvider** → quản lý thông báo toast
4. **Router** → xử lý routing và navigation
5. Các component chung: Header, Footer, FloatContact, Chatbot

---

## 🔐 Context Providers & State Management

### 1. AuthContext (`context/AuthContext.js`)

**Chức năng:**
- Quản lý trạng thái đăng nhập/đăng xuất
- Lưu user info và token vào localStorage
- Cung cấp methods: `login()`, `register()`, `logout()`, `isAuthenticated()`, `isAdmin()`

**Luồng hoạt động:**

#### Đăng Nhập:
```
User nhập credentials
  ↓
AuthContext.login() được gọi
  ↓
Gọi authService.login() → API POST /auth/login
  ↓
Nhận response: { token, user, refreshToken }
  ↓
Lưu vào localStorage: token, user
  ↓
Set user state → UI cập nhật (Header hiển thị username)
```

#### Khởi Động Lại App:
```
App mount
  ↓
AuthContext useEffect chạy
  ↓
Đọc localStorage: user, token
  ↓
Nếu có → setUser() → UI hiển thị trạng thái đã đăng nhập
```

### 2. CartContext (`context/CartContext.js`)

**Chức năng:**
- Quản lý giỏ hàng (thêm, xóa, cập nhật số lượng)
- Tự động sync với localStorage
- Tính toán tổng tiền, số lượng items

**Luồng hoạt động:**

#### Thêm Vào Giỏ Hàng:
```
User click "Thêm vào giỏ"
  ↓
ProductDetail/Card gọi addToCart(product, quantity)
  ↓
CartContext.addToCart():
  - Kiểm tra sản phẩm đã có trong cart chưa
  - Nếu có → tăng quantity
  - Nếu chưa → thêm mới
  - Kiểm tra stock availability
  ↓
setCart() → state update
  ↓
useEffect tự động lưu vào localStorage
  ↓
UI cập nhật (badge số lượng, cart page)
```

#### Đồng Bộ Với LocalStorage:
```
App mount → useEffect đọc localStorage['cart']
  ↓
Parse JSON → setCart()
  ↓
Mỗi khi cart thay đổi → useEffect lưu lại localStorage
```

### 3. NotificationContext (`context/NotificationContext.js`)

**Chức năng:**
- Hiển thị thông báo toast (success, error, warning, info)
- Tự động dismiss sau thời gian nhất định
- Quản lý danh sách notifications

**Luồng:**
```
Component gọi showSuccess/showError/showWarning/showInfo()
  ↓
NotificationContext tạo notification object với id unique
  ↓
Thêm vào notifications array
  ↓
NotificationContainer render notification
  ↓
Sau duration (3-5s) → tự động remove
```

---

## 🧭 Routing & Navigation

### Cấu Trúc Routes (`App.js`)

**User Routes:**
- `/` → HomePage
- `/products` → ProductList (có query params: ?category=1&type=sinh-nhat&search=...)
- `/products/:id` → ProductDetail
- `/cart` → CartPage
- `/checkout` → CheckoutPage
- `/login`, `/register` → LoginPage
- `/about`, `/contact`, `/faq`, `/shipping`, `/returns`, `/privacy`, `/terms` → Static pages

**Admin Routes (nested):**
- `/admin` → AdminLayout
  - `/admin` → DashboardAdminPage
  - `/admin/products` → ProductListAdminPage
  - `/admin/products/new` → ProductEditAdminPage (create)
  - `/admin/products/:id/edit` → ProductEditAdminPage (edit)
  - `/admin/orders` → OrderListAdminPage
  - `/admin/customers` → CustomerListAdminPage

### Luồng Navigation

#### Từ Header Search:
```
User gõ vào search box
  ↓
onChange → setSearch() + scheduleUpdateUrl() (debounce 350ms)
  ↓
dispatchEvent('header:search') → ProductList lắng nghe
  ↓
User nhấn Enter → handleSearch()
  ↓
navigate('/products?search=...')
  ↓
ProductList nhận searchParams → filter products
```

#### Từ Menu Category:
```
User hover/click category link
  ↓
dispatchEvent('header:hoverCategory') → ProductList cập nhật ngay
  ↓
navigate('/products?category=1')
  ↓
ProductList sync với URL params → filter products
```

---

## 📊 Luồng Xử Lý Dữ Liệu

### 1. API Service Layer (`services/api.js`)

**Axios Instance:**
- Base URL: `process.env.REACT_APP_API_URL || 'http://localhost:5000/api'`
- Timeout: 10s
- Default headers: `Content-Type: application/json`

**Request Interceptor:**
```
Mỗi request trước khi gửi:
  ↓
Đọc token từ localStorage/sessionStorage
  ↓
Nếu có → thêm header: Authorization: Bearer {token}
  ↓
Log request (method, URL)
  ↓
Gửi request
```

**Response Interceptor:**
```
Nhận response:
  ↓
Log response (method, URL, duration)
  ↓
Return response.data
```

**Error Handling:**
```
Lỗi 401 (Unauthorized):
  ↓
Xóa token, user khỏi localStorage
  ↓
Redirect đến /login (nếu chưa ở trang login)

Lỗi 403 (Forbidden):
  ↓
Log "Access denied"

Lỗi 404, 422, 429, 500:
  ↓
Log error message
  ↓
Return enhanced error object với userMessage
```

### 2. Product Service (`services/productService.js`)

**Luồng Lấy Danh Sách Sản Phẩm:**
```
Component gọi getAllProducts(params)
  ↓
Build query string từ params (page, limit, search, category, sortBy...)
  ↓
GET /products?page=1&limit=12&category=1
  ↓
API response → normalize product data:
  - Map các field sub_category variants → sub_category_name
  - Đảm bảo có field 'type'
  - Merge client-side overrides từ localStorage (nếu có)
  ↓
Return { products: [...], pagination: {...}, total: number }
```

**Luồng Lấy Chi Tiết Sản Phẩm:**
```
ProductDetail mount với id từ URL
  ↓
useEffect gọi getProductById(id)
  ↓
GET /products/:id
  ↓
Normalize product data (tương tự getAllProducts)
  ↓
setProduct() → render ProductDetailView
```

### 3. Custom Hook: useProducts (`hooks/useProducts.js`)

**Luồng xử lý:**
```
useProducts() được gọi
  ↓
useApi(getAllProducts) → fetch tất cả products từ API
  ↓
Lưu vào allProducts state
  ↓
Khi filters thay đổi (search, category, type, sort):
  ↓
filteredProducts() chạy:
  1. Filter theo searchTerm (tìm trong name, description)
  2. Filter theo categoryFilter (category_id)
  3. Filter theo typeFilter (type, sub_category_name...)
  4. Sort theo sortBy và sortOrder
  ↓
usePagination() → chia thành pages (12 items/page)
  ↓
Return paginatedProducts cho component
```

**Debouncing:**
- Search term được debounce 300ms để tránh quá nhiều API calls
- URL params được debounce 350ms khi typing

---

## 📄 Các Trang Chính & Luồng Người Dùng

### 1. HomePage (`pages/HomePage.new.js`)

**Luồng:**
```
HomePage mount
  ↓
useEffect:
  - Scroll to top
  - Gọi loadFeaturedProducts()
  ↓
getFeaturedProducts(8) → API GET /products/featured?limit=8
  ↓
setProducts() → render ProductCard grid
```

**Features:**
- Hero banner với CTA "Mua sắm ngay"
- Section "Sản Phẩm Nổi Bật" (8 sản phẩm)
- Link "Xem tất cả sản phẩm" → navigate('/products')

### 2. ProductList (`pages/ProductList.js`)

**Luồng phức tạp với nhiều tương tác:**

#### Khi Mount:
```
ProductList mount
  ↓
Đọc URL searchParams: ?category=1&type=sinh-nhat&search=...
  ↓
Sync state: selectedCategory, selectedType, searchTerm
  ↓
useProducts() hook:
  - Fetch all products từ API
  - Apply filters từ URL params
  - Paginate results
  ↓
Render products grid
```

#### Khi User Tìm Kiếm:
```
User gõ vào search box (trong Header hoặc ProductList)
  ↓
setSearchTerm() → debounce 500ms
  ↓
debouncedSearch thay đổi → handleSearch() trong useProducts
  ↓
Filter products theo searchTerm
  ↓
URL params update: ?search=...
  ↓
Products re-render với kết quả filtered
```

#### Khi User Chọn Category:
```
User click category link trong Header
  ↓
navigate('/products?category=1')
  ↓
ProductList nhận searchParams change
  ↓
setSelectedCategory('1')
  ↓
handleCategoryFilter('1') trong useProducts
  ↓
Filter products theo category_id
  ↓
Reset selectedType về '' (vì đổi category)
  ↓
Products re-render
```

#### Khi User Chọn Type (Sub-category):
```
User chọn type từ dropdown
  ↓
handleTypeChange() → setSelectedType('sinh-nhat')
  ↓
Update URL: ?category=1&type=sinh-nhat
  ↓
handleTypeFilter('sinh-nhat') trong useProducts
  ↓
Filter products theo type/sub_category_name
  ↓
Nếu không có kết quả → fuzzy matching fallback
  ↓
Products re-render
```

#### Pagination:
```
User click page number
  ↓
handlePageChange(page)
  ↓
goToPage(page) trong usePagination
  ↓
Update URL: ?page=2
  ↓
Products re-render với page mới
  ↓
Scroll to top
```

### 3. ProductDetail (`pages/ProductDetail.js`)

**Luồng:**
```
User click vào ProductCard
  ↓
navigate('/products/:id')
  ↓
ProductDetail mount với id từ URL params
  ↓
useEffect:
  - Gọi getProductById(id)
  - Set loading = true
  ↓
API GET /products/:id
  ↓
Nhận product data → setProduct()
  ↓
setLoading(false) → render ProductDetailView
```

**Thêm Vào Giỏ Hàng:**
```
User click "Thêm vào giỏ"
  ↓
handleAddToCart():
  - Kiểm tra stock > 0
  - Kiểm tra quantity <= stock
  ↓
addToCart(product, quantity) từ CartContext
  ↓
showSuccess() notification
  ↓
Cart badge cập nhật số lượng
```

### 4. CartPage (`pages/CartPage.js`)

**Luồng:**
```
CartPage mount
  ↓
Đọc cart từ CartContext
  ↓
Nếu cart.length === 0 → render empty state
  ↓
Nếu có items:
  - Render cart items list
  - Hiển thị quantity controls
  - Tính tổng tiền: getCartTotal()
  ↓
User có thể:
  - Thay đổi quantity → updateQuantity()
  - Xóa item → removeFromCart()
  - Xóa toàn bộ → clearCart()
  - Click "Thanh toán" → navigate('/checkout')
```

### 5. CheckoutPage (`pages/CheckoutPage.js`)

**Luồng Đặt Hàng:**

#### Bước 1: Nhập Thông Tin
```
CheckoutPage mount
  ↓
Đọc cart từ CartContext
  ↓
Nếu cart empty → redirect('/cart')
  ↓
Pre-fill form với user data (nếu đã đăng nhập)
  ↓
User nhập:
  - Thông tin khách hàng (fullName, phone)
  - Địa chỉ giao hàng (address, district, city)
  - Thông tin người nhận (receiverName, receiverPhone)
  - Ngày giờ nhận hàng (DatePicker)
  - Ghi chú
  - Phương thức thanh toán (COD)
```

#### Bước 2: Validate & Submit
```
User click "Đặt hàng"
  ↓
handleSubmitOrder():
  - validateForm() → kiểm tra tất cả fields required
  - Nếu có lỗi → showError() → return
  ↓
setLoading(true)
  ↓
Build payload:
  {
    items: cart.map(item => ({ product_id, quantity, price })),
    customer_info: { fullName, phone, address, ... },
    payment_method: 'cod',
    total_amount: getCartTotal(),
    customer_id: user?.user_id (nếu đã đăng nhập)
  }
  ↓
API POST /orders với payload
```

#### Bước 3: Xử Lý Response
```
Nhận response từ API:
  ↓
Nếu có order_id:
  - setCreatedOrderId(order_id)
  - setShowOrderModal(true) → hiển thị OrderModal
  ↓
dispatchEvent('orders:refresh') → Header refresh orders list
  ↓
User đóng modal:
  - setOrderSuccess(true)
  - clearCart()
  - Render success page
```

**OrderModal:**
- Hiển thị thông tin đơn hàng (ID, tổng tiền, ngày đặt)
- Link Zalo để liên hệ
- Button "Đóng" → closeOrderModal()

### 6. LoginPage (`pages/LoginPage.js`)

**Luồng Đăng Nhập:**
```
User nhập email/username + password
  ↓
Click "Đăng nhập"
  ↓
handleLogin():
  - Validate form
  - Gọi AuthContext.login(credentials)
  ↓
authService.login() → API POST /auth/login
  ↓
Nhận { token, user, refreshToken }
  ↓
Lưu vào localStorage
  ↓
Set user state → Header hiển thị username
  ↓
Redirect về trang trước đó hoặc '/'
```

**Luồng Đăng Ký:**
```
User điền form đăng ký
  ↓
handleRegister():
  - Validate form
  - Gọi AuthContext.register(userData)
  ↓
authService.register() → API POST /auth/register
  ↓
Nhận { token, user } → auto-login
  ↓
Lưu vào localStorage
  ↓
Redirect về '/'
```

---

## 🔌 Hệ Thống API & Services

### Service Pattern

Mỗi service là một **singleton class** với các methods:

```javascript
class ProductService {
  async getAllProducts(params) { ... }
  async getProductById(id) { ... }
  async createProduct(data) { ... }
  // ...
}

const productService = new ProductService();
export default productService;
```

### Services Available:

1. **authService** (`services/authService.js`):
   - `login()`, `register()`, `logout()`
   - `refreshToken()`, `getCurrentUser()`
   - `updateProfile()`, `changePassword()`
   - `forgotPassword()`, `resetPassword()`

2. **productService** (`services/productService.js`):
   - `getAllProducts()`, `getProductById()`
   - `searchProducts()`, `getProductsByCategory()`
   - `getFeaturedProducts()`, `getRelatedProducts()`
   - Admin: `createProduct()`, `updateProduct()`, `deleteProduct()`

3. **orderService** (`services/orderService.js`):
   - `createOrder()`, `getUserOrders()`
   - `getOrderById()`, `updateOrderStatus()`

4. **categoryService** (`services/categoryService.js`):
   - `getCategories()`, `getCategoryById()`

5. **customerService** (`services/customerService.js`):
   - `getCustomers()`, `getCustomerById()`

---

## 🎣 Hooks & Utilities

### Custom Hooks:

1. **useProducts** (`hooks/useProducts.js`):
   - Quản lý products state, filters, pagination
   - Tự động fetch từ API
   - Filter và sort client-side

2. **useAuth** (`hooks/useAuth.js`):
   - Wrapper cho AuthContext
   - Cung cấp: `user`, `login()`, `logout()`, `isAuthenticated()`, `isAdmin()`

3. **useCart** (`hooks/useCart.js`):
   - Wrapper cho CartContext
   - Cung cấp: `cart`, `addToCart()`, `removeFromCart()`, `getTotalItems()`, `getTotalPrice()`

4. **useDebounce** (`hooks/useDebounce.js`):
   - Debounce value để tránh quá nhiều re-renders/API calls

5. **usePagination** (`hooks/usePagination.js`):
   - Chia array thành pages
   - Cung cấp: `currentData`, `currentPage`, `totalPages`, `goToPage()`

6. **useApi** (`hooks/useApi.js`):
   - Generic hook để fetch data từ API
   - Quản lý loading, error states
   - Auto refetch khi dependencies thay đổi

### Utilities:

1. **formatPrice** (`utils/formatPrice.js`):
   - Format số thành VND currency: `1,000,000 ₫`

2. **normalizeString** (`utils/normalizeString.js`):
   - Normalize string để search (remove accents, lowercase)

3. **normalizeType** (`utils/normalizeType.js`):
   - Normalize type param từ URL

4. **dateUtils** (`utils/dateUtils.js`):
   - Format dates cho display

5. **validationUtils** (`utils/validationUtils.js`):
   - Validate email, phone, etc.

---

## 🔄 Luồng Tổng Quan: Từ Trang Chủ Đến Đặt Hàng

```
1. User truy cập trang chủ (/)
   ↓
2. HomePage hiển thị featured products
   ↓
3. User click "Xem tất cả" hoặc search → navigate('/products')
   ↓
4. ProductList fetch all products, filter theo URL params
   ↓
5. User click vào sản phẩm → navigate('/products/:id')
   ↓
6. ProductDetail fetch product details
   ↓
7. User click "Thêm vào giỏ" → addToCart() → CartContext update
   ↓
8. User click cart icon → navigate('/cart')
   ↓
9. CartPage hiển thị items, user có thể chỉnh sửa
   ↓
10. User click "Thanh toán" → navigate('/checkout')
    ↓
11. CheckoutPage: User điền form thông tin
    ↓
12. User click "Đặt hàng" → API POST /orders
    ↓
13. Nhận order_id → hiển thị OrderModal
    ↓
14. User đóng modal → clearCart() → hiển thị success page
    ↓
15. User có thể quay về trang chủ hoặc tiếp tục mua sắm
```

---

## 🎨 Component Architecture

### Header Component (`components/Header.js`)

**Chức năng:**
- Navigation menu (desktop + mobile overlay)
- Search bar với real-time search
- Cart icon với badge số lượng
- User menu (nếu đã đăng nhập) với orders dropdown
- Hotline link (Zalo)

**Luồng Search:**
```
User gõ vào search box
  ↓
onChange → setSearch() + scheduleUpdateUrl() (debounce 350ms)
  ↓
dispatchEvent('header:search') → ProductList lắng nghe và update ngay
  ↓
User nhấn Enter → handleSearch()
  ↓
navigate('/products?search=...')
```

**Luồng Orders Dropdown:**
```
User click username (nếu đã đăng nhập)
  ↓
toggleOrdersMenu() → setOrdersMenuOpen(true)
  ↓
Nếu chưa có orders → fetch getUserOrders({ limit: 5 })
  ↓
Hiển thị dropdown với 5 đơn hàng gần nhất
  ↓
User click đơn hàng → navigate('/orders/:id')
```

### ProductCard Component (`components/ProductCard.js`)

**Luồng:**
```
Render product info (image, name, price)
  ↓
User click card → navigate('/products/:id')
  ↓
User click "Thêm vào giỏ" → addToCart(product, 1)
  ↓
showSuccess() notification
```

### Notification Component (`components/Notification.js`)

**Luồng:**
```
Component nào đó gọi showSuccess/showError()
  ↓
NotificationContext thêm notification vào array
  ↓
NotificationContainer render notification toast
  ↓
Sau duration (3-5s) → tự động remove
  ↓
User có thể click X để đóng sớm
```

---

## 🔒 Authentication Flow

### Protected Routes

Hiện tại không có route protection middleware, nhưng có thể thêm:

```javascript
// Ví dụ: ProtectedRoute component
const ProtectedRoute = ({ children }) => {
  const { isAuthenticated } = useAuth();
  if (!isAuthenticated()) {
    return <Navigate to="/login" />;
  }
  return children;
};
```

### Token Management

**Lưu trữ:**
- `localStorage['token']` hoặc `localStorage['accessToken']`
- `localStorage['refreshToken']`
- `localStorage['user']` (JSON string)

**Refresh Token:**
- Khi token hết hạn → `authService.refreshToken()`
- Nếu refresh thành công → update token
- Nếu refresh thất bại → logout và redirect login

---

## 📱 Responsive & Mobile

### Mobile Menu

```
Window width <= 768px
  ↓
Header hiển thị mobile menu button
  ↓
User click → toggleOverlay() → setOverlayOpen(true)
  ↓
MobileOverlay render với:
  - Search box
  - Menu items (accordion cho sub-menus)
  - Cart link
  - Auth links
  ↓
User click item → navigate() + closeOverlay()
```

---

## 🐛 Error Handling

### API Errors

```
API call thất bại
  ↓
Response interceptor catch error
  ↓
Xử lý theo status code:
  - 401 → clear auth → redirect login
  - 403 → log "Access denied"
  - 404 → log "Not found"
  - 422 → log validation errors
  - 500 → log "Server error"
  ↓
Return enhanced error với userMessage
  ↓
Component catch error → showError(userMessage)
```

### Network Errors

```
Network request thất bại (timeout, no connection)
  ↓
Catch trong response interceptor
  ↓
Return networkError với userMessage: "Không thể kết nối đến server..."
  ↓
Component showError()
```

---

## 🎯 Performance Optimizations

1. **Debouncing**: Search và URL updates được debounce để tránh quá nhiều re-renders
2. **LocalStorage Caching**: Cart và user data được cache trong localStorage
3. **Lazy Loading**: Có thể implement React.lazy() cho code splitting
4. **Memoization**: useCallback, useMemo được sử dụng trong hooks
5. **Pagination**: Products được paginate (12 items/page) để giảm DOM nodes

---

## 📝 Kết Luận

Frontend được xây dựng với kiến trúc rõ ràng, tách biệt concerns:
- **Context API** cho global state
- **Services** cho API calls
- **Custom Hooks** cho reusable logic
- **Components** cho UI
- **Utils** cho helper functions

Luồng dữ liệu một chiều (unidirectional):
```
User Action → Component → Context/Service → API → Backend
  ↓
Backend Response → Service → Context → Component → UI Update
```

Điều này giúp code dễ maintain, test và scale.



