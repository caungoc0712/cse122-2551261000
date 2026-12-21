# Bài 25: Trang du lịch với Navbar & Grid

## Giới thiệu

Trang chủ giới thiệu các điểm du lịch của CSE.TLU Travel, dựng bằng các lớp tiện ích của Bootstrap 5.3: thanh điều hướng, khối hero và lưới 3 thẻ điểm đến trên hệ thống 12 cột.

## Chức năng chính

- Thanh điều hướng `navbar navbar-expand-lg navbar-dark bg-primary`: thương hiệu `CSE.TLU Travel` bên trái, 3 mục Trang chủ / Điểm đến / Liên hệ bên phải; màn hình nhỏ thu gọn vào nút hamburger (`data-bs-toggle="collapse"` → `#menu-chinh`).
- Khối hero `p-4 mb-4 bg-white rounded-3 shadow-sm` với tiêu đề `h1.display-6.fw-bold.text-primary` "Khám phá Việt Nam", đoạn mô tả màu `text-muted` và nút "Đặt tour ngay".
- Lưới `row g-4` chia 12 cột thành 3 thẻ `col-md-4` (dưới 768px tự xuống 1 cột): Vịnh Hạ Long, Thác Bản Giốc, Đỉnh Fansipan.
- Mỗi thẻ `card h-100 shadow-sm`: ảnh `card-img-top` cao 180px `object-fit: cover` (đặt trong `css/style.css`), tiêu đề `h5.card-title`, mô tả `card-text text-muted small`, nút `btn btn-outline-primary btn-sm` "Xem thêm".
- Chân trang `bg-dark text-white text-center py-3` ghi "© 2026 CSE.TLU – Bootstrap 5."
- `html { scroll-behavior: smooth; }` cho liên kết neo giữa các phần.

## Cấu trúc thư mục

```text
ex25/
├── index.html
├── README.md
├── css/
│   └── style.css
└── images/
    ├── 1-vinh-ha-long.jpg
    ├── 3-thac-ban-gioc.jpg
    └── 4-fansipan.jpg
```

## Cách chạy

Mở trực tiếp tệp `index.html` bằng trình duyệt, hoặc dùng Live Server trong Visual Studio Code.

## Công nghệ sử dụng

- **HTML5**: Semantic HTML (`nav`, `main`, `footer`), thuộc tính `alt`, `loading="lazy"`, `aria-*`.
- **Bootstrap 5.3**: Navbar, Grid 12 cột (`row`, `col-md-4`, `g-4`), Card, các lớp tiện ích (`bg-primary`, `shadow-sm`, `rounded-3`…), JS bundle cho nút thu gọn menu.
- **CSS3**: tùy chỉnh kích thước ảnh `card-img-top`, `scroll-behavior: smooth`.

## Tác giả

- Mã sinh viên: `2551261000`
- Họ tên: Phạm Hải Đăng
