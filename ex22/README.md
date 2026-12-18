# Bài 22: Chế độ Tối / Sáng với CSS Variables & JavaScript

## Giới thiệu

Trang minh họa chuyển đổi giao diện Sáng / Tối bằng nút gạt: toàn bộ màu sắc khai báo bằng biến CSS (`:root`) và được ghi đè khi `<body>` có lớp `.toi`.

## Chức năng chính

- Nút gạt `role="switch"` với `aria-checked` cập nhật theo trạng thái; bấm để thêm/bỏ lớp `.toi` trên `<body>`.
- Màu nền, màu chữ, màu thẻ, viền và màu nhấn đổi đồng loạt nhờ biến CSS, chuyển màu mượt bằng `transition`.
- Ba thẻ giới thiệu kỹ thuật: Biến CSS, Chuyển đổi bằng JavaScript, Chuyển màu mượt.
- Dòng trạng thái dưới cùng báo “Đây là giao diện ở chế độ SÁNG/TỐI (đang bật).”
- Responsive: dưới 760px lưới thẻ thu thành 1 cột.

## Cấu trúc thư mục

```text
ex22/
├── index.html
├── css/
│   └── style.css
└── js/
    └── script.js
```

## Cách chạy

Mở trực tiếp tệp `index.html` bằng trình duyệt, hoặc dùng Live Server trong Visual Studio Code.

## Công nghệ sử dụng

- **HTML5**: Semantic HTML (`main`, `header`, `section`, `article`, `footer`), nút `role="switch"` kèm `aria-checked`, `aria-label`.
- **CSS3**: CSS Variables, `transition`, CSS Grid, Flexbox, responsive `@media`.
- **JavaScript**: `classList.toggle`, `setAttribute`, `textContent` để đổi giao diện và cập nhật trạng thái.

## Tác giả

- Mã sinh viên: `2551261000`
- Họ tên: Phạm Hải Đăng
