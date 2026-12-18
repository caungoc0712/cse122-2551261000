# Bài 18: Bài viết “Bông điên điển” – Món ngon mùa nước nổi

## Giới thiệu

Trang trình bày bài viết về món bông điên điển mùa nước nổi với bố cục hai cột (nội dung bên trái, ảnh bên phải), chữ cái đầu rơi và hộp phụ “Hương vị miền Nam” chia danh sách thành 2 cột.

## Chức năng chính

- Tiêu đề chính 2 dòng: dòng trên “Bông điên điển” cỡ 30px in đậm, dòng dưới “Món ngon mùa nước nổi” cỡ `0.6em` nét thường, cùng màu cam `#E65100`.
- Bố cục bài báo 2 cột `2fr 1fr`: cột trái gồm 2 đoạn văn với chữ cái đầu rơi chỉ áp dụng cho đoạn đầu tiên; cột phải là ảnh bông điên điển bo góc 8px.
- Hộp phụ `<aside>` “Hương vị miền Nam”: viền xanh lá `2px solid #2E7D32`, nền xanh nhạt `#f4fbf4`, danh sách 7 món chia 2 cột bằng `columns: 2`.
- Responsive: dưới 720px chuyển thành 1 cột, danh sách về 1 cột; hỗ trợ giao diện tối (`prefers-color-scheme: dark`).

## Cấu trúc thư mục

```text
ex18/
├── index.html
├── css/
│   └── style.css
└── images/
    └── Diendien.jpg
```

## Cách chạy

Mở trực tiếp tệp `index.html` bằng trình duyệt, hoặc dùng Live Server trong Visual Studio Code.

## Công nghệ sử dụng

- **HTML5**: Thẻ ngữ nghĩa (`main`, `article`, `header`, `figure`, `aside`), `aria-labelledby`.
- **CSS3**: CSS Grid (`grid-template-columns: 2fr 1fr`), chữ cái đầu rơi (`::first-letter`), `columns: 2`, biến CSS (`:root`), responsive `@media`, `@media (prefers-color-scheme: dark)`.

## Tác giả

- Mã sinh viên: `2551261000`
- Họ tên: Phạm Hải Đăng
