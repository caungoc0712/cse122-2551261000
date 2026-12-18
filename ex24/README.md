# Bài 24: Bảng giá dịch vụ 3 gói chuyên nghiệp (Pricing Table)

## Giới thiệu

Trang bảng giá khoá học gồm 3 gói Starter, Pro, Team xếp trên lưới 3 cột; gói Pro ở giữa được làm nổi bật bằng viền màu chàm, nhấc cao và bóng đổ màu.

## Chức năng chính

- Lưới 3 cột bằng nhau `repeat(3, 1fr)`, ba thẻ cao bằng nhau nhờ `align-items: stretch`.
- Mỗi thẻ `.plan` dùng Flexbox dọc; danh sách quyền lợi `.features` có `flex: 1` nên nút hành động của cả ba thẻ luôn thẳng hàng ở đáy.
- Gói Pro (`.plan.hot`) nổi bật: viền chàm `2px solid #4f46e5`, nhấc lên `transform: translateY(-10px)`, bóng đổ `rgba(79, 70, 229, 0.22)`; giá và nút "Đăng ký ngay" màu chàm chữ trắng.
- Rê chuột vào thẻ thì thẻ nhấc nhẹ `translateY(-4px)` (gói Pro nhấc `-14px`).
- Ba gói: Starter (CƠ BẢN, 0 đ), Pro (PHỔ BIẾN NHẤT, 499 k/tháng), Team (NÂNG CAO, 1.2 tr/tháng).
- Responsive: dưới 768px lưới chuyển thành 1 cột và bỏ hiệu ứng nhấc của gói Pro; hỗ trợ giao diện tối (`prefers-color-scheme: dark`).

## Cấu trúc thư mục

```text
ex24/
├── index.html
├── README.md
└── css/
    └── style.css
```

## Cách chạy

Mở trực tiếp tệp `index.html` bằng trình duyệt, hoặc dùng Live Server trong Visual Studio Code.

## Công nghệ sử dụng

- **HTML5**: Semantic HTML (`main`, `header`, `section`, `article`, `ul`, `li`), `aria-label`.
- **CSS3**: CSS Grid, Flexbox, `transform: translateY`, `transition`, `box-shadow`, `::before`, biến CSS (`:root`), responsive `@media`, `@media (prefers-color-scheme: dark)`.

## Tác giả

- Mã sinh viên: `2551261000`
- Họ tên: Phạm Hải Đăng
