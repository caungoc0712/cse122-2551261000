# Bài 26: Form đăng ký Câu lạc bộ Lập trình Web (Bootstrap 6)

## Giới thiệu

Biểu mẫu đăng ký CLB Lập trình Web đặt trong thẻ `.card.club-card` có header màu xanh, dựng bằng các thành phần và tiện ích biểu mẫu của Bootstrap 6.0.0-alpha.2, kèm JavaScript kiểm tra dữ liệu và hiển thị thông báo đăng ký thành công.

## Chức năng chính

- Thẻ `card club-card shadow-sm mx-auto` (rộng tối đa 720px), header `bg-success fg-contrast-success` với tiêu đề `h1.fs-lg.fw-bold` "Đăng ký Câu lạc bộ Lập trình Web".
- Biểu mẫu `form.row.g-5` gồm: Họ và tên, Mã sinh viên, Email (mỗi trường `md:col-6 form-field`), Lớp (`select.form-control` với 4 lớp 64KTPM1, 64KTPM2, 64CNTT1, 64HTTT1), Kỹ năng yêu thích (nhóm `role="radiogroup"` gồm 3 nút `radio`: HTML5 / CSS3, JavaScript, Bootstrap 6), Mục tiêu tham gia (`textarea`), ô `check` cam kết tham gia đầy đủ các buổi sinh hoạt CLB (bắt buộc).
- Nút "Nhập lại" (`btn-solid theme-secondary`) và "Đăng ký ngay" (`btn-solid theme-success`).
- `js/script.js`: khi gửi biểu mẫu, cắt khoảng trắng thừa và kiểm tra `checkValidity()`; nếu hợp lệ thì hiển thị `#ketQua` (`.alert.theme-success`, `aria-live="polite"`) dòng "Đăng ký thành công: …"; nút Nhập lại thì ẩn thông báo.
- Responsive (màn hình ≤ 480px) và hỗ trợ giao diện tối (`prefers-color-scheme: dark`).

## Cấu trúc thư mục

```text
ex26/
├── index.html
├── README.md
├── css/
│   └── style.css
└── js/
    └── script.js
```

## Cách chạy

Mở trực tiếp tệp `index.html` bằng trình duyệt, hoặc dùng Live Server trong Visual Studio Code.

## Công nghệ sử dụng

- **HTML5**: Semantic HTML (`main`, `header`, `form`, `label`, `select`, `textarea`), thuộc tính `required`, `aria-*`.
- **Bootstrap 6.0.0-alpha.2**: Card, `row g-5`, `md:col-6`, `.form-field`, `.radio` / `.check`, `btn-solid theme-*`, `.alert.theme-success`.
- **JavaScript**: DOM API, `checkValidity()`, `reportValidity()`, `classList`.
- **CSS3**: biến CSS (`:root`), responsive `@media`, `@media (prefers-color-scheme: dark)`, `@media (prefers-reduced-motion: reduce)`.

## Tác giả

- Mã sinh viên: `2551261000`
- Họ tên: Phạm Hải Đăng
