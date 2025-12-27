# Tech Stack - Dự Án Web Bán Rượu

## 📱 Frontend

### Framework & Library Chính
- **React 18.2.0** - JavaScript framework cho UI
- **React Router DOM 7.9.3** - Routing và navigation
- **Create React App (react-scripts 5.0.1)** - Build tool và development server

### Thư Viện Hỗ Trợ
- **Axios 1.12.2** - HTTP client cho API calls
- **React Helmet Async 2.0.5** - Quản lý SEO và meta tags
- **React DatePicker 8.7.0** - Date picker component
- **React Icons 5.5.0** - Icon library
- **Chart.js 4.5.1** - Charts và graphs (cho admin dashboard)

### State Management
- **React Context API** - Quản lý global state (không dùng Redux)
  - AuthContext: Authentication state
  - CartContext: Shopping cart state
  - NotificationContext: Toast notifications

### Build & Deploy
- **React Scripts** - Build tool (Webpack, Babel)
- **npm scripts**:
  - `npm start` - Development server
  - `npm build` - Production build
  - `npm test` - Run tests

---

## 🔧 Backend

### Framework & Runtime
- **Node.js** - JavaScript runtime
- **Express.js 5.1.0** - Web framework cho REST API

### Database
- **MySQL** - Relational database
- **mysql2 3.15.0** - MySQL driver cho Node.js (Promise-based)

### Authentication & Security
- **jsonwebtoken 9.0.2** - JWT (JSON Web Tokens) cho authentication
- **bcryptjs 3.0.2** - Password hashing
- **cors 2.8.5** - Cross-Origin Resource Sharing middleware

### File Upload
- **multer 2.0.2** - Middleware xử lý multipart/form-data (upload images)

### Email Service
- **nodemailer 6.10.1** - Gửi email (order confirmations, notifications)

### Environment & Config
- **dotenv 17.2.2** - Quản lý environment variables

### Development
- **nodemon 3.1.10** - Auto-restart server khi code thay đổi (dev dependency)

---

## 🗄️ Database

### Hệ Thống Quản Trị Cơ Sở Dữ Liệu
- **MySQL** - Relational Database Management System (RDBMS)

### Cấu Hình Kết Nối
```javascript
// backend/config/db.js
const pool = mysql.createPool({
  host: process.env.DB_HOST || '127.0.0.1',
  user: process.env.DB_USER || 'root',
  password: process.env.DB_PASS || '',
  database: process.env.DB_NAME || 'pub',
  connectionLimit: 10,
  waitForConnections: true
});
```

### Connection Pool
- Sử dụng connection pool để tối ưu hiệu suất
- Giới hạn 10 connections đồng thời
- Tự động quản lý connections

---

## 📊 Kiến Trúc Tổng Quan

```
┌─────────────────────────────────────────┐
│         Frontend (React)                │
│  - React 18 + React Router             │
│  - Axios (API calls)                   │
│  - Context API (State Management)      │
│  - Port: 3000 (dev)                    │
└──────────────┬─────────────────────────┘
               │ HTTP/REST API
               │ (JSON)
┌──────────────▼─────────────────────────┐
│      Backend (Node.js + Express)        │
│  - Express 5.1.0                       │
│  - JWT Authentication                   │
│  - Multer (File Upload)                 │
│  - Port: 5000                          │
└──────────────┬─────────────────────────┘
               │ SQL Queries
               │ (mysql2)
┌──────────────▼─────────────────────────┐
│         Database (MySQL)                │
│  - Tables: users, products, orders,    │
│    customers, categories                │
│  - Connection Pool (10 connections)     │
└─────────────────────────────────────────┘
```

---

## 🔌 API Communication

### Protocol
- **REST API** - Representational State Transfer
- **JSON** - Data format cho request/response

### Endpoints Structure
```
/api/auth          - Authentication (login, register)
/api/products      - Products CRUD
/api/orders         - Orders management
/api/customers      - Customers management
/api/categories     - Categories management
/api/upload         - File upload
/api/chatbot        - Chatbot AI
```

### Authentication
- **JWT (JSON Web Tokens)** - Stateless authentication
- Token được lưu trong localStorage (frontend)
- Token được gửi trong header: `Authorization: Bearer <token>`

---

## 📦 Package Managers

- **npm** - Node Package Manager (mặc định)
- **package.json** - Quản lý dependencies

---

## 🛠️ Development Tools

### Frontend
- **ESLint** - Code linting
- **React Testing Library** - Unit testing
- **Web Vitals** - Performance monitoring

### Backend
- **nodemon** - Auto-reload trong development
- **dotenv** - Environment variables management

---

## 📁 Project Structure

```
webruou/
├── frontend/              # React application
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── pages/         # Page components
│   │   ├── context/       # Context providers
│   │   ├── services/      # API services
│   │   ├── hooks/         # Custom hooks
│   │   └── utils/          # Utility functions
│   └── package.json
│
├── backend/               # Node.js + Express API
│   ├── config/            # Configuration (db.js)
│   ├── controllers/       # Route controllers
│   ├── models/            # Database models
│   ├── routes/            # API routes
│   ├── middleware/        # Express middleware
│   ├── utils/             # Utilities
│   └── package.json
│
└── deploy/                # Deployment configs
    └── nginx/             # Nginx configuration
```

---

## 🌐 Deployment

### Frontend
- Build static files: `npm run build`
- Serve với Nginx hoặc static hosting

### Backend
- Node.js server: `node server.js`
- Có thể deploy trên Railway, Heroku, VPS, etc.

### Database
- MySQL server (có thể dùng MySQL trên server hoặc cloud database như AWS RDS, PlanetScale, etc.)

---

## 📝 Tóm Tắt

| Layer | Technology | Version |
|-------|-----------|---------|
| **Frontend** | React | 18.2.0 |
| **Frontend Router** | React Router DOM | 7.9.3 |
| **Frontend HTTP Client** | Axios | 1.12.2 |
| **Backend Runtime** | Node.js | - |
| **Backend Framework** | Express.js | 5.1.0 |
| **Database** | MySQL | - |
| **Database Driver** | mysql2 | 3.15.0 |
| **Authentication** | JWT | 9.0.2 |
| **Password Hashing** | bcryptjs | 3.0.2 |
| **File Upload** | Multer | 2.0.2 |
| **Email Service** | Nodemailer | 6.10.1 |

---

## 🔗 Communication Flow

1. **User tương tác với Frontend (React)**
2. **Frontend gọi API qua Axios** → `http://localhost:5000/api/...`
3. **Backend (Express) nhận request**
4. **Express xử lý qua Controllers**
5. **Controllers query Database (MySQL) qua mysql2**
6. **Database trả về kết quả**
7. **Backend trả JSON response**
8. **Frontend cập nhật UI**

---

## ✅ Kết Luận

Dự án sử dụng **MERN-like stack** nhưng thay MongoDB bằng MySQL:
- **M**ySQL (thay vì MongoDB)
- **E**xpress.js
- **R**eact
- **N**ode.js

Đây là một stack phổ biến và ổn định cho các ứng dụng web e-commerce.

