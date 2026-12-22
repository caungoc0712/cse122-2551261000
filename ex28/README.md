# Bài 28: Trình chiếu ảnh Carousel & Tabs (Bootstrap 6)

## Giới thiệu

Trang khám phá điểm đến kết hợp trình chiếu ảnh Carousel có lớp phủ chú thích với thanh Nav Pills chuyển 3 khung Tab nội dung, dựng bằng Bootstrap 6.0.0-alpha.2.

## Chức năng chính

- Tiêu đề `h1.text-center.fg-primary.fw-bold` "Khám phá điểm đến" trong `.container` rộng tối đa 900px.
- Carousel `carousel carousel-overlay slide#trinh` (`data-bs-autoplay="true"`) trượt 3 ảnh cao 360px `object-fit: cover`: Vịnh Hạ Long, Hang Sơn Đoòng, Thác Bản Giốc.
- Chú thích mỗi ảnh là lớp phủ `position-absolute bottom-0 start-50 translate-middle-x` nền `bg-black bg-opacity-50` chữ trắng bo góc; nút Trước / Tiếp `.carousel-overlay-controls` và 3 chấm chỉ mục `.carousel-indicators`.
- Nav Pills `ul.nav.nav-pills` căn giữa gồm 3 nút `data-bs-toggle="tab"`: Giới thiệu, Lịch trình, Chi phí; mỗi nút điều khiển một `.tab-pane` tương ứng (#t1, #t2, #t3) nằm trong khung `tab-content bg-body border rounded shadow-sm`.
- Responsive: ảnh thấp 240px trên màn hình nhỏ (≤ 480px); hỗ trợ giao diện tối (`prefers-color-scheme: dark`).

## Cấu trúc thư mục

```text
ex28/
├── index.html
├── README.md
├── css/
│   └── style.css
└── images/
    ├── 1-vinh-ha-long.jpg
    ├── 2-son-doong.jpg
    └── 3-thac-ban-gioc.jpg
```

## Cách chạy

Mở trực tiếp tệp `index.html` bằng trình duyệt, hoặc dùng Live Server trong Visual Studio Code.

## Công nghệ sử dụng

- **HTML5**: Semantic HTML (`main`, `header`, `section`), `role="tablist"`, `role="tab"`, `role="tabpanel"`, `aria-*`.
- **Bootstrap 6.0.0-alpha.2**: Carousel, Nav Pills, Tab Content, các lớp tiện ích (`bg-black`, `bg-opacity-50`, `translate-middle-x`, `p-7`, `mb-12`…).
- **CSS3**: biến CSS (`:root`), `object-fit: cover`, responsive `@media`, `@media (prefers-color-scheme: dark)`, `@media (prefers-reduced-motion: reduce)`.

## Tác giả

- Mã sinh viên: `2551261000`
- Họ tên: Phạm Hải Đăng
