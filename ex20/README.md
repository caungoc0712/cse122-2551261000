# Bài 20: Phòng thí nghiệm hiệu ứng ảnh với CSS3 & SVG Filter

## Giới thiệu

Trang thử nghiệm 13 hiệu ứng ảnh trên ảnh hoa hồng: bấm một nút bên dưới để xem hiệu ứng thay đổi trực tiếp trên ảnh.

## Chức năng chính

- 13 hiệu ứng ảnh: Gray, Xray, Invert, FlipH, FlipV, Glow, Shadow, Bold Shadow, DropShadow, Blur, Wave, Mask, Alpha.
- Nút đang chọn được đánh dấu bằng lớp `.active`; dòng trạng thái “Hiệu ứng đang bật: …” cập nhật theo nút vừa bấm.
- Hiệu ứng Wave dùng bộ lọc SVG (`feTurbulence` + `feDisplacementMap`); hiệu ứng Mask dùng `mask-image` với `radial-gradient`.
- Chữ nghệ thuật “Special For You” dùng gradient vàng ánh kim cắt theo chữ.
- Responsive cho màn hình nhỏ (dưới 600px) và hỗ trợ giao diện tối (`prefers-color-scheme: dark`).

## Cấu trúc thư mục

```text
ex20/
├── index.html
├── css/
│   └── style.css
└── images/
    └── hoahong.gif
```

## Cách chạy

Mở trực tiếp tệp `index.html` bằng trình duyệt, hoặc dùng Live Server trong Visual Studio Code.

## Công nghệ sử dụng

- **HTML5**: Bộ lọc SVG ẩn (`<svg>`, `<filter>`, `<feTurbulence>`, `<feDisplacementMap>`), nút `type="button"` kèm `data-effect`.
- **CSS3**: `filter`, `transform`, `mask-image`, `background-clip: text`, biến CSS (`:root`), `transition`, responsive `@media`, `@media (prefers-color-scheme: dark)`.
- **JavaScript**: `querySelectorAll`, `dataset`, `classList`, `textContent` để chuyển hiệu ứng (đặt trong `index.html`).

## Tác giả

- Mã sinh viên: `2551261000`
- Họ tên: Phạm Hải Đăng
