# Bài 23: Thư viện ảnh nghệ thuật với hiệu ứng Hover Zoom

## Giới thiệu

Trang thư viện ảnh gồm 6 danh thắng Việt Nam xếp trên lưới 3 cột; rê chuột vào ảnh sẽ thấy hiệu ứng phóng to (zoom) kèm lớp phủ gradient hiện tên địa danh ở chân ảnh.

## Chức năng chính

- Lưới 3 cột `grid-template-columns: repeat(3, 1fr)`; mỗi ô ảnh `.o-anh` bo góc 12px, đổ bóng mềm và cắt phần ảnh tràn bằng `overflow: hidden`.
- Ảnh `<img>` cao 180px, `object-fit: cover`; khi rê chuột vào ô ảnh, ảnh phóng to `transform: scale(1.12)` với `transition` 0.35s.
- Lớp phủ `.lop-phu` đặt `position: absolute` ở đáy ảnh, nền `linear-gradient` từ trong suốt sang đen mờ, hiện tên địa danh màu trắng.
- 6 ảnh danh thắng: Vịnh Hạ Long, Hang Sơn Đoòng, Thác Bản Giốc, Fansipan, Đồng bằng sông Cửu Long, Động Phong Nha.
- Responsive: dưới 860px thu còn 2 cột, dưới 560px còn 1 cột; hỗ trợ giao diện tối (`prefers-color-scheme: dark`).

## Cấu trúc thư mục

```text
ex23/
├── index.html
├── README.md
├── css/
│   └── style.css
└── images/
    ├── 1-vinh-ha-long.jpg
    ├── 2-son-doong.jpg
    ├── 3-thac-ban-gioc.jpg
    ├── 4-fansipan.jpg
    ├── 5-mekong.jpg
    └── 6-phong-nha.jpg
```

## Cách chạy

Mở trực tiếp tệp `index.html` bằng trình duyệt, hoặc dùng Live Server trong Visual Studio Code.

## Công nghệ sử dụng

- **HTML5**: Semantic HTML (`main`, `header`, `section`, `figure`, `figcaption`), `aria-label`.
- **CSS3**: CSS Grid, `overflow: hidden`, `position: absolute`, `linear-gradient`, `transform: scale`, `transition`, `object-fit: cover`, biến CSS (`:root`), responsive `@media`, `@media (prefers-color-scheme: dark)`.

## Tác giả

- Mã sinh viên: `2551261000`
- Họ tên: Phạm Hải Đăng
