# Bài 27: Trang sản phẩm du lịch với Card, Modal & Accordion (Bootstrap 6)

## Giới thiệu

Trang giới thiệu danh lam thắng cảnh dựng bằng các thành phần tương tác của Bootstrap 6.0.0-alpha.2: lưới thẻ Card, hộp thoại `<dialog>` hiển thị chi tiết và Accordion dựng trên `<details>`.

## Chức năng chính

- Tiêu đề `h2.text-center.fg-danger` "Danh lam thắng cảnh".
- Lưới `row g-7` gồm 3 thẻ `sm:col-6 lg:col-4` (2 cột ở màn hình nhỏ, 3 cột từ 992px): Hang Sơn Đoòng, Đồng bằng sông Cửu Long, Động Phong Nha; mỗi thẻ `article.card.h-100.shadow-sm` có ảnh `card-img-top` cao 175px `object-fit: cover`, tiêu đề `h5.card-title`, mô tả `card-text fg-3` và nút `btn-solid theme-danger` "Chi tiết".
- Nút "Chi tiết" mang `data-bs-toggle="dialog" data-bs-target="#md"` kèm `data-title`, `data-info`; khi hộp thoại `dialog.dialog#md` mở, sự kiện `show.bs.dialog` đổ tiêu đề và nội dung vào `#mdTitle`, `#mdBody`.
- Accordion `div.accordion.theme-primary#ac` gồm 2 mục `<details class="accordion-item" name="ac">`: "Kinh nghiệm du lịch" (mở sẵn) và "Chi phí dự kiến"; chỉ mở một mục tại một thời điểm nhờ thuộc tính `name`.
- Responsive (≤ 480px ảnh cao 160px) và hỗ trợ giao diện tối (`prefers-color-scheme: dark`).

## Cấu trúc thư mục

```text
ex27/
├── index.html
├── README.md
├── css/
│   └── style.css
└── images/
    ├── 2-son-doong.jpg
    ├── 5-mekong.jpg
    └── 6-phong-nha.jpg
```

## Cách chạy

Mở trực tiếp tệp `index.html` bằng trình duyệt, hoặc dùng Live Server trong Visual Studio Code.

## Công nghệ sử dụng

- **HTML5**: Semantic HTML (`article`, `dialog`, `details`, `summary`, `svg`), `aria-*`.
- **Bootstrap 6.0.0-alpha.2**: Card, Dialog (`data-bs-toggle="dialog"`), Accordion trên `<details>`, các lớp tiện ích `row g-7`, `sm:col-6`, `lg:col-4`.
- **JavaScript**: module, sự kiện `show.bs.dialog`, `textContent`.
- **CSS3**: biến CSS (`:root`), `object-fit: cover`, responsive `@media`, `@media (prefers-color-scheme: dark)`, `@media (prefers-reduced-motion: reduce)`.

## Tác giả

- Mã sinh viên: `2551261000`
- Họ tên: Phạm Hải Đăng
