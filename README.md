# 📊 Recipe Admin Dashboard

Đây là **giao diện quản trị (Admin Dashboard)** dành cho **Recipe Website** – nơi Admin quản lý công thức, thể loại, người dùng và các chức năng liên quan.

Dashboard được xây dựng bằng **Angular**, kết nối với backend `RecipeBackendService` để thực hiện các tác vụ CRUD, quản lý người dùng và kiểm soát hệ thống.

---

## 🧠 Mục tiêu dự án

Mục tiêu của Dashboard là:

- Cung cấp giao diện quản trị trực quan cho Admin.
- Hiển thị danh sách công thức, thống kê dữ liệu.
- Quản lý người dùng và quyền truy cập.
- Tìm kiếm, lọc và sắp xếp dữ liệu nhanh chóng.
- Bảo mật bằng xác thực JWT.
- Tăng cường trải nghiệm quản trị dự án Recipe Website.

---

## 🚀 Công nghệ sử dụng

Frontend Admin sử dụng:

- **Angular**  
- **TypeScript**  
- **HTML & SCSS**  
- **NPM / Angular CLI**  
- RESTful API để kết nối backend  

---

## 🗂 Cấu trúc chính

```
src/
├── app/
│ ├── components/ # UI component tái sử dụng
│ ├── pages/ # Page/dashboard views
│ ├── services/ # Các service gọi API
│ ├── models/ # Interfaces / Types
│ ├── guards/ # Route guards & auth
│ ├── layout/ # Sidenav / Navbar
│ └── app.module.ts
├── assets/ # Hình ảnh và style
├── environments/ # Config môi trường
├── index.html
├── styles.scss
```

---

## 🧩 Tính năng chính

Giao diện Admin cung cấp các chức năng:

- Đăng nhập (Admin)
- Quản lý công thức (Recipe)
- Phân loại công thức (Category)
- Quản lý người dùng (User)
- Tìm kiếm và lọc dữ liệu
- Phân trang
- Giao diện dashboard tổng quan
- Bảo mật route với AuthGuard

---

## 🚀 Cài đặt & Chạy

### 1. Cài dependencies

 ```
 npm install
```
### 2. Chạy môi trường dev
```
ng serve
```

Ứng dụng sẽ chạy tại:
```
http://localhost:4200
```
## ⛓ Kết nối Backend

Frontend này cần kết nối với backend RecipeBackendService để hoạt động đầy đủ:

📍 Backend repo:
https://github.com/Harrywenq/RecipeBackendService

API từ backend bao gồm:

- Xác thực JWT

- API quản lý Recipe

- API User/Admin

- API Category

## 📦 Build & Deploy
Build cho production
```
ng build --prod
```
Sau khi build, mã tĩnh sẽ nằm trong thư mục dist/ và có thể deploy bằng NGINX hoặc bất cứ server tĩnh nào.

<!--🐳 Docker (nếu có)

Nếu bạn dùng Docker, file Dockerfile đã được cấu hình sẵn để build image Admin và serve bằng NGINX.

Ví dụ:

docker build -t recipe-admin-dashboard .
docker run -p 80:80 recipe-admin-dashboard-->
## 📌 Mục đích dự án

Đây là Dashboard quản trị dành cho Admin để quản lý toàn bộ hệ thống Recipe Website.

Front-end được tách riêng, dễ bảo trì và mở rộng cho các tính năng tương lai.
