# Bài 21: Trang tổng hợp “Hệ thống bài tập Lập trình Web”

## Giới thiệu

Trang bài tập bố cục 4 vùng bằng CSS Grid Areas: banner đầu trang, menu dọc bên trái, nội dung chính ở giữa và cột quảng cáo bên phải.

## Chức năng chính

- Banner đầu trang nền đỏ ảnh `Nen_banner.jpg` kèm logo `LogoTT.gif` và tiêu đề “Hệ thống bài tập Lập trình Web”.
- Menu dọc bên trái gồm 4 mục liên kết neo; mục đang chọn có nền sáng hơn (`.active`).
- Vùng nội dung chính: tiêu đề “Bài tập HTML cơ bản”, thanh chủ đề nền vàng và khung bài tập mẫu.
- Cột quảng cáo bên phải hiển thị 2 ảnh `Qcao01.gif`, `Qcao02.gif`.
- Responsive: dưới 768px thu gọn thành 1 cột; hỗ trợ giao diện tối (`prefers-color-scheme: dark`).

## Cấu trúc thư mục

```text
ex21/
├── index.html
├── css/
│   └── style.css
└── images/
    ├── LogoTT.gif
    ├── Nen_banner.jpg
    ├── Qcao01.gif
    └── Qcao02.gif
```

## Cách chạy

Mở trực tiếp tệp `index.html` bằng trình duyệt, hoặc dùng Live Server trong Visual Studio Code.

## Công nghệ sử dụng

- **HTML5**: Semantic HTML (`header`, `nav`, `main`, `aside`, `section`), `aria-label`.
- **CSS3**: CSS Grid `grid-template-areas`, Flexbox, biến CSS (`:root`), `background-image`, responsive `@media`, `@media (prefers-color-scheme: dark)`.

## Tác giả

- Mã sinh viên: `2551261000`
- Họ tên: Phạm Hải Đăng
