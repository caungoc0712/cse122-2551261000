# Bài 08: Cổng thông tin chuyên mục "Ai? Cái gì? Ở đâu? ..."

## Giới thiệu

Trang cổng thông tin chuyên mục "Ai? Cái gì? Ở đâu? ..." được xây dựng bằng HTML5 và CSS3 thuần, bố cục hai cột gồm menu dọc bên trái và vùng nội dung chính bên phải theo mẫu bài 08.

## Chức năng chính

- Thanh tiêu đề `header.page-header` có tiêu đề `h1` "Ai? Cái gì? Ở đâu? ..." màu xanh `#1668C1` và đường viền dưới cùng màu.
- Menu dọc bên trái `<nav class="sidebar">` gồm 5 liên kết neo nhảy tới từng chuyên mục: Tình yêu và gia đình (`#tinh-yeu`), Sức khỏe (`#suc-khoe`), Du lịch (`#du-lich`), Ẩm thực (`#am-thuc`), Âm nhạc (`#am-nhac`).
- Vùng nội dung chính `<main class="content">` gồm 4 chuyên mục, mỗi chuyên mục có thanh tiêu đề nền xanh `#1668C1` chữ trắng và danh sách bài viết ngắn (tiêu đề xanh + đoạn tóm tắt bên trái, ảnh minh họa rộng 140px bên phải):
  - Tình yêu và gia đình: "Trầu cau" (`traucau.jpg`), "Xây dựng hạnh phúc gia đình qua những bữa cơm hàng ngày" (`comtrua.jpg`).
  - Sức khỏe: "10 lời khuyên trong dinh dưỡng" (`Suc_khoe_03.jpg`), "Làm sao để bỏ thuốc lá?" (`nosmoke.jpg`).
  - Ẩm thực: "Các món ăn dân dã" (`Am_thuc.jpg`).
  - Âm nhạc: "Nhạc thiếu nhi" (`nhac_thieu_nhi.jpg`), "Dân ca" (`Nhac_dan_ca.jpg`).
- Cuối mỗi chuyên mục có liên kết "Về đầu trang" (`href="#top"`) quay lại đầu cổng thông tin.
- Cuộn trang mượt bằng `scroll-behavior: smooth` (tự tắt khi người dùng bật `prefers-reduced-motion`).
- Bố cục CSS Grid `210px 1fr`; màn hình ≤ 640px chuyển thành một cột, menu chuyên mục xếp ngang và ảnh thu nhỏ theo màn hình.

## Cấu trúc thư mục

```text
ex08/
├── index.html
├── README.md
├── css/
│   └── style.css
└── images/
    ├── traucau.jpg
    ├── comtrua.jpg
    ├── Suc_khoe_03.jpg
    ├── nosmoke.jpg
    ├── Am_thuc.jpg
    ├── nhac_thieu_nhi.jpg
    └── Nhac_dan_ca.jpg
```

## Cách chạy

Mở trực tiếp tệp `index.html` bằng trình duyệt, hoặc dùng Live Server trong Visual Studio Code.

## Công nghệ sử dụng

- **HTML5**: Semantic HTML (`header`, `nav`, `main`, `section`, `article`, `h1`–`h3`), liên kết neo, thuộc tính `alt`, `aria-labelledby`, `width`/`height`.
- **CSS3**: CSS Grid, Flexbox, `scroll-behavior: smooth`, `scroll-margin-top`, media query responsive, `prefers-reduced-motion`.

## Tác giả

- Mã sinh viên: `2551261000`
- Họ tên: Phạm Hải Đăng
