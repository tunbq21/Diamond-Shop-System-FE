# 💎 Diamond Shop System - Frontend

## 📖 Giới thiệu
**Diamond Shop System - FE** là dự án **Frontend** cho hệ thống quản lý cửa hàng kim cương.  
Dự án được xây dựng trên **Laravel** kết hợp với **Blade Template** để quản lý giao diện, module và routing.  

Mục tiêu của dự án:
- Quản lý sản phẩm (kim cương, trang sức).
- Quản lý khách hàng và đơn hàng.
- Hỗ trợ quy trình bán hàng và chăm sóc khách hàng.
- Cung cấp giao diện trực quan, dễ sử dụng cho quản trị viên và người dùng.

---

## 🏗️ Công nghệ sử dụng
- **Laravel** (Framework PHP)
- **Blade Template** (View Engine)
- **CSS** / **Bootstrap** (Giao diện)
- **JavaScript** (Xử lý phía client)
- **MySQL / MariaDB** (CSDL - kết nối qua Laravel Eloquent ORM)

---

## 📂 Cấu trúc thư mục chính
```bash
Diamond-Shop-System-FE/
├── app/               # Code logic chính (Models, Controllers, Services)
├── bootstrap/         # Bootstrap file Laravel
├── config/            # File cấu hình
├── database/          # Migration, seeders
├── Modules/           # Các module theo domain (Admin, User, ...)
├── public/            # File public (CSS, JS, hình ảnh)
├── resources/         # View (Blade), file CSS/JS gốc
├── routes/            # Định nghĩa route (web.php, api.php)
├── storage/           # Cache, logs, uploads
├── tests/             # Unit test
└── composer.json      # Thông tin package PHP
