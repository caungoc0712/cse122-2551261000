# Bài 19: Trang giới thiệu “Mũi Né – Huyền bí và quyến rũ”

## Giới thiệu

Trang giới thiệu điểm đến Mũi Né – Phan Thiết với bố cục hai cột: ảnh đồi cát bên trái, tiêu đề vàng đồng và khung nội dung viền nét đứt màu cam bên phải.

## Chức năng chính

- Bố cục lưới 2 cột `300px 1fr`: ảnh đồi cát bo góc, có bóng đổ ở cột trái; tiêu đề và nội dung bài viết ở cột phải.
- Tiêu đề màu vàng đồng (`#C9A227`) có bóng đổ kép; khung nội dung nền kem, viền nét đứt màu cam (`#E07B00`).
- Tô nổi bật các địa danh Phan Thiết, Hòn Rơm bằng chữ đậm màu đỏ cam.
- Responsive: dưới 720px chuyển thành 1 cột, tiêu đề căn giữa; hỗ trợ giao diện tối (`prefers-color-scheme: dark`).

## Cấu trúc thư mục

```text
ex19/
├── index.html
├── css/
│   └── style.css
└── images/
    └── muine.jpg
```

## Cách chạy

Mở trực tiếp tệp `index.html` bằng trình duyệt, hoặc dùng Live Server trong Visual Studio Code.

## Công nghệ sử dụng

- **HTML5**: Semantic HTML (`main`, `article`, `figure`, `section`), `aria-labelledby`.
- **CSS3**: CSS Grid, biến CSS (`:root`), `text-shadow` hai lớp, responsive `@media`, `@media (prefers-color-scheme: dark)`.

## Tác giả

- Mã sinh viên: `2551261000`
- Họ tên: Phạm Hải Đăng
