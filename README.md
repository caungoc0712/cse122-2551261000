# CSE122 – Bài tập HTML5 & CSS

Repo bài tập môn CSE122, mỗi bài là một thư mục `exNN/` gồm `index.html`, `css/style.css` và `images/`.

| Bài | Nội dung | Kỹ thuật chính |
| --- | --- | --- |
| [ex01](ex01/) | Bài thơ "Bốn mùa" trong khung | Flexbox căn giữa trang, `<hr>` chia khổ thơ, biến CSS |
| [ex02](ex02/) | Giới thiệu tour "Bất đảo Trường Thành" | Gradient nền, ảnh viền trắng, bố cục 2 cột |
| [ex03](ex03/) | Vịnh Hạ Long – kỳ quan thiên nhiên | Drop cap, khối trích dẫn, ảnh bo góc, nền gradient biển |
| [ex04](ex04/) | Đà Nẵng – thành phố đáng sống | Banner ảnh lớn, thanh tiêu đề phụ, drop cap, hover zoom ảnh |
| [ex05](ex05/) | Công ty Hoa tươi Nhân Ái | Danh sách vuông/tròn, nhãn mục nền hồng, bố cục 2 cột |
| [ex06](ex06/) | Các món ngon Hà Nội | Bảng dữ liệu ngữ nghĩa (`thead`/`tbody`), hàng kẻ sọc |
| [ex07](ex07/) | Khuyến mãi dầu gội Double Rich | Banner kép `<header>` + `.dai-phu`, CSS Grid `1fr 1px 1fr`, ảnh float góc phải |
| [ex08](ex08/) | Cổng thông tin chuyên mục "Ai? Cái gì? Ở đâu? ..." | CSS Grid `210px 1fr`, menu liên kết neo, `scroll-behavior: smooth`, ảnh bài viết 140px |
| [ex09](ex09/) | Hồ sơ cá nhân trực tuyến (CV Online) | CSS Grid `280px 1fr`, avatar vẽ bằng CSS, thẻ kỹ năng dạng viên thuốc, responsive |
| [ex10](ex10/) | Biểu mẫu liên hệ "Liên hệ với chúng tôi" | Thẻ form, lưới 2 cột cho ô nhập, ô đồng ý căn lưới 4 cột, responsive |
| [ex11](ex11/) | Thư viện ảnh Việt Nam | Thẻ `figure`/`figcaption`, CSS Grid 3 cột, ảnh cao 170px `object-fit: cover`, responsive |
| [ex12](ex12/) | In lịch tờ theo Ngày – Tháng – Năm | Form JavaScript, kiểm tra ngày hợp lệ, `Intl.DateTimeFormat` lấy thứ trong tuần, lời chào theo buổi, chuyển chế độ Sáng/Tối |
| [ex13](ex13/) | Đồng hồ số điện tử thời gian thực | Ảnh GIF chữ số LED 7 thanh, `setInterval` cập nhật mỗi giây, lời chào theo buổi, responsive |
| [ex14](ex14/) | 6 kỳ quan thiên nhiên Việt Nam | Dữ liệu tách riêng `js/data.js`, dựng thẻ bằng `DocumentFragment`, CSS Grid 3 cột, ảnh `object-fit: cover`, responsive |
| [ex15](ex15/) | Máy tính bỏ túi đơn giản | Bàn phím lưới 4 cột, module `calculator.js` phân tích biểu thức không dùng `eval()`, hỗ trợ bàn phím vật lý |
| [ex16](ex16/) | Danh sách việc cần làm (To-do List) | Thêm, đánh dấu hoàn thành, xoá công việc bằng JavaScript, `DocumentFragment`, đếm việc chưa xong theo thời gian thực, responsive |
| [ex17](ex17/) | Kiểm tra dữ liệu biểu mẫu bằng JavaScript | Kiểm tra họ tên, email (`RegEx`), mật khẩu, xác nhận mật khẩu theo thời gian thực, báo lỗi/hợp lệ kèm `aria-invalid` |
| [ex18](ex18/) | Bài viết "Bông điên điển" & danh sách món ăn 2 cột | Bố cục 2 cột `2fr 1fr`, chữ cái đầu rơi (`::first-letter`) cho đoạn đầu, hộp `<aside>` chia danh sách 2 cột bằng `columns: 2`, responsive |
| [ex19](ex19/) | Mũi Né – Huyền bí và quyến rũ | Bố cục 2 cột `300px 1fr`, tiêu đề vàng đồng `#C9A227` có bóng đổ kép, khung nội dung viền nét đứt `#E07B00`, tô nổi bật từ khóa địa danh, responsive |
| [ex20](ex20/) | Phòng thí nghiệm hiệu ứng ảnh với CSS3 & SVG Filter | 13 hiệu ứng `filter`/`transform` (grayscale, invert, flip, drop-shadow, blur, wave…), SVG `<filter id="song">`, chữ ánh kim `background-clip: text` |
| [ex21](ex21/) | Hệ thống bài tập Lập trình Web 4 vùng | CSS Grid `grid-template-areas` cho banner, menu 200px, nội dung và cột quảng cáo, `@media` gộp 1 cột |
| [ex22](ex22/) | Chuyển đổi giao diện Sáng / Tối | Biến CSS trong `:root` và `body.toi`, nút gạt 64×32px bằng JavaScript, `transition` chuyển màu mượt |
| [ex23](ex23/) | Thư viện ảnh nghệ thuật với hiệu ứng Hover Zoom | Lưới 3 cột, ảnh `object-fit: cover` cao 180px, rê chuột phóng to `transform: scale(1.12)`, lớp phủ tên địa danh nền gradient bằng `position: absolute`, responsive |
| [ex24](ex24/) | Bảng giá dịch vụ 3 gói chuyên nghiệp (Pricing Table) | Lưới 3 cột `repeat(3, 1fr)`, thẻ Flexbox dọc với `.features { flex: 1 }` để nút thẳng hàng đáy, gói Pro nổi bật viền chàm `#4f46e5` + `translateY(-10px)`, responsive |
| [ex25](ex25/) | Trang du lịch CSE.TLU Travel với Navbar & Grid | Bootstrap 5.3: navbar `navbar-expand-lg navbar-dark bg-primary` có menu thu gọn, khối hero và lưới 12 cột `row g-4` + `col-md-4` cho 3 thẻ card điểm đến, ảnh `card-img-top` cao 180px `object-fit: cover` |
| [ex26](ex26/) | Form đăng ký CLB Lập trình Web (Bootstrap 6) | Card `club-card` header xanh, form `row g-5` + `md:col-6`, `select.form-control`, `.radio` / `.check`, JavaScript kiểm tra `checkValidity()` và hiện `.alert.theme-success` |
| [ex27](ex27/) | Danh lam thắng cảnh – Card, Dialog & Accordion (Bootstrap 6) | Lưới `sm:col-6 lg:col-4` 3 thẻ card, nút `data-bs-toggle="dialog"` mở `<dialog>` nhờ sự kiện `show.bs.dialog`, Accordion `<details name="ac">` chỉ mở một mục |
| [ex28](ex28/) | Trình chiếu ảnh Carousel & Tabs (Bootstrap 6) | Carousel `carousel-overlay` 3 ảnh cao 360px kèm lớp phủ chú thích, điều khiển Trước / Tiếp và chỉ mục, Nav Pills `data-bs-toggle="tab"` chuyển 3 khung nội dung |
| [ex29](ex29/) | Bảng kết quả học tập & Phân trang (Bootstrap 6) | Card chứa `table table-striped table-hover` với `thead data-bs-theme="dark"`, nhãn `badge theme-success` / `theme-warning`, phân trang 1–3 đổi trang bằng JavaScript |
| [ex30](ex30/) | Bảng điều khiển quản trị Admin Dashboard (Bootstrap 6) | Sidebar 230px `bg-inverse` + `main.col`, 4 thẻ thống kê `md:col-3` có `.progress` cao 6px, danh sách `list-group` tiến độ theo chương kèm badge |

## Cấu trúc thư mục

```
cse122-2551261000/
├── ex01/
│   ├── index.html
│   └── css/style.css
├── ex02/
│   ├── index.html
│   ├── css/style.css
│   └── images/greatwall.jpg
├── ex03/
│   ├── index.html
│   ├── css/style.css
│   └── images/vinh-ha-long.jpg
├── ex04/
│   ├── index.html
│   ├── css/style.css
│   └── images/da-nang.jpg
├── ex05/
│   ├── index.html
│   ├── css/style.css
│   └── images/Rose.gif
├── ex06/
│   ├── index.html
│   ├── css/style.css
│   └── images/Bat.gif
├── ex07/
│   ├── index.html
│   ├── css/style.css
│   └── images/DoubleRich.jpg
├── ex08/
│   ├── index.html
│   ├── README.md
│   ├── css/style.css
│   └── images/           # traucau.jpg, comtrua.jpg, ...
├── ex09/
│   ├── index.html
│   └── css/style.css
├── ex10/
│   ├── index.html
│   └── css/style.css
├── ex11/
│   ├── index.html
│   ├── css/style.css
│   └── images/           # 1-vinh-ha-long.jpg, 2-son-doong.jpg, ...
├── ex12/
│   ├── index.html
│   ├── package.json
│   ├── .gitignore
│   ├── README.md
│   ├── css/style.css
│   ├── js/script.js
│   └── images/           # Nen.gif, screenshot.png
├── ex13/
│   ├── index.html
│   ├── package.json
│   ├── README.md
│   ├── css/style.css
│   ├── js/script.js
│   └── images/           # 00.gif … 09.gif, haicham.gif
├── ex14/
│   ├── index.html
│   ├── package.json
│   ├── .gitignore
│   ├── README.md
│   ├── css/style.css
│   ├── js/               # data.js, script.js
│   └── images/           # 1-vinh-ha-long.jpg, 2-son-doong.jpg, ...
├── ex15/
│   ├── index.html
│   ├── package.json
│   ├── .gitignore
│   ├── README.md
│   ├── css/style.css
│   └── js/               # calculator.js, script.js
├── ex16/
│   ├── index.html
│   ├── package.json
│   ├── .gitignore
│   ├── README.md
│   ├── css/style.css
│   └── js/script.js
├── ex17/
│   ├── index.html
│   ├── package.json
│   ├── .gitignore
│   ├── README.md
│   ├── css/style.css
│   └── js/script.js
├── ex18/
│   ├── index.html
│   ├── README.md
│   ├── css/style.css
│   └── images/           # Diendien.jpg
├── ex19/
│   ├── index.html
│   ├── README.md
│   ├── css/style.css
│   └── images/           # muine.jpg
├── ex20/
│   ├── index.html
│   ├── README.md
│   ├── css/style.css
│   └── images/           # hoahong.gif
├── ex21/
│   ├── index.html
│   ├── README.md
│   ├── css/style.css
│   └── images/           # LogoTT.gif, Nen_banner.jpg, Qcao01.gif, Qcao02.gif
├── ex22/
│   ├── index.html
│   ├── README.md
│   ├── css/style.css
│   └── js/script.js
├── ex23/
│   ├── index.html
│   ├── README.md
│   ├── css/style.css
│   └── images/           # 1-vinh-ha-long.jpg … 6-phong-nha.jpg
├── ex24/
│   ├── index.html
│   ├── README.md
│   └── css/style.css
├── ex25/
│   ├── index.html
│   ├── README.md
│   ├── css/style.css
│   └── images/           # 1-vinh-ha-long.jpg, 3-thac-ban-gioc.jpg, 4-fansipan.jpg
├── ex26/
│   ├── index.html
│   ├── README.md
│   ├── css/style.css
│   └── js/script.js
├── ex27/
│   ├── index.html
│   ├── README.md
│   ├── css/style.css
│   └── images/           # 2-son-doong.jpg, 5-mekong.jpg, 6-phong-nha.jpg
├── ex28/
│   ├── index.html
│   ├── README.md
│   ├── css/style.css
│   └── images/           # 1-vinh-ha-long.jpg, 2-son-doong.jpg, 3-thac-ban-gioc.jpg
├── ex29/
│   ├── index.html
│   ├── README.md
│   └── css/style.css
├── ex30/
│   ├── index.html
│   ├── README.md
│   └── css/style.css
├── docs/screenshots/     # ảnh chụp giao diện từng bài
├── package.json
├── README.md
└── .gitignore
```

## Cài đặt

Không cần cài thêm thư viện, chỉ cần trình duyệt hiện đại (Chrome, Edge, Firefox).
Khuyến nghị dùng [VS Code](https://code.visualstudio.com/) kèm extension **Live Server** khi chỉnh sửa.

## Sử dụng

Chạy server tĩnh tại thư mục gốc của repo:

```bash
python -m http.server 8000
```

Sau đó mở `http://localhost:8000/ex01/` … `http://localhost:8000/ex30/`.
Có thể dùng `npm start` (script tương đương `python -m http.server 8000`).

## Ảnh demo

| ex01 | ex02 |
| --- | --- |
| ![Bài 01 – Bốn mùa](docs/screenshots/ex01.png) | ![Bài 02 – Bất đảo Trường Thành](docs/screenshots/ex02.png) |

| ex03 | ex04 |
| --- | --- |
| ![Bài 03 – Vịnh Hạ Long](docs/screenshots/ex03.png) | ![Bài 04 – Đà Nẵng](docs/screenshots/ex04.png) |

| ex05 | ex06 |
| --- | --- |
| ![Bài 05 – Hoa tươi Nhân Ái](docs/screenshots/ex05.png) | ![Bài 06 – Món ngon Hà Nội](docs/screenshots/ex06.png) |

**ex07 – Trang chương trình khuyến mãi dầu gội Double Rich**

![Bài 07 – Double Rich](docs/screenshots/ex07.png)

**ex08 – Cổng thông tin chuyên mục "Ai? Cái gì? Ở đâu? ..."**

![Bài 08 – Cổng thông tin chuyên mục](docs/screenshots/ex08.png)

**ex09 – Hồ sơ cá nhân trực tuyến (CV Online)**

![Bài 09 – Hồ sơ cá nhân trực tuyến](docs/screenshots/ex09.png)

**ex10 – Biểu mẫu liên hệ "Liên hệ với chúng tôi"**

![Bài 10 – Biểu mẫu liên hệ](docs/screenshots/ex10.png)

**ex11 – Thư viện ảnh Việt Nam**

![Bài 11 – Thư viện ảnh Việt Nam](docs/screenshots/ex11.png)

**ex12 – In lịch tờ theo Ngày – Tháng – Năm**

![Bài 12 – In lịch tờ](docs/screenshots/ex12.png)

**ex13 – Đồng hồ số điện tử**

![Bài 13 – Đồng hồ số](docs/screenshots/ex13.png)

**ex14 – 6 kỳ quan thiên nhiên Việt Nam**

![Bài 14 – 6 kỳ quan thiên nhiên Việt Nam](docs/screenshots/ex14.png)

**ex15 – Máy tính bỏ túi đơn giản**

![Bài 15 – Máy tính bỏ túi](docs/screenshots/ex15.png)

**ex16 – Danh sách việc cần làm (To-do List)**

![Bài 16 – Danh sách việc cần làm](docs/screenshots/ex16.png)

**ex17 – Kiểm tra dữ liệu biểu mẫu**

![Bài 17 – Kiểm tra dữ liệu biểu mẫu](docs/screenshots/ex17.png)

**ex18 – Bông điên điển – Món ngon mùa nước nổi**

![Bài 18 – Bông điên điển](docs/screenshots/ex18.png)

**ex19 – Mũi Né – Huyền bí và quyến rũ**

![Bài 19 – Mũi Né – Huyền bí và quyến rũ](docs/screenshots/ex19.png)

**ex20 – Phòng thí nghiệm hiệu ứng ảnh CSS3 & SVG Filter**

![Bài 20 – Phòng thí nghiệm hiệu ứng ảnh](docs/screenshots/ex20.png)

**ex21 – Hệ thống bài tập Lập trình Web**

![Bài 21 – Hệ thống bài tập Lập trình Web](docs/screenshots/ex21.png)

**ex22 – Chuyển đổi giao diện Sáng / Tối**

![Bài 22 – Chuyển đổi giao diện Sáng / Tối](docs/screenshots/ex22.png)

**ex23 – Thư viện ảnh nghệ thuật với hiệu ứng Hover Zoom**

![Bài 23 – Thư viện ảnh nghệ thuật với hiệu ứng Hover Zoom](docs/screenshots/ex23.png)

**ex24 – Bảng giá dịch vụ 3 gói chuyên nghiệp (Pricing Table)**

![Bài 24 – Bảng giá dịch vụ 3 gói chuyên nghiệp](docs/screenshots/ex24.png)

**ex25 – Trang du lịch với Navbar & Grid**

![Bài 25 – Trang du lịch CSE.TLU Travel](docs/screenshots/ex25.png)

**ex26 – Form đăng ký Câu lạc bộ Lập trình Web**

![Bài 26 – Form đăng ký Câu lạc bộ Lập trình Web](docs/screenshots/ex26.png)

**ex27 – Danh lam thắng cảnh – Card, Dialog & Accordion**

![Bài 27 – Danh lam thắng cảnh – Card, Dialog & Accordion](docs/screenshots/ex27.png)

**ex28 – Trình chiếu ảnh Carousel & Tabs**

![Bài 28 – Trình chiếu ảnh Carousel & Tabs](docs/screenshots/ex28.png)

**ex29 – Bảng kết quả học tập & Phân trang**

![Bài 29 – Bảng kết quả học tập & Phân trang](docs/screenshots/ex29.png)

**ex30 – Bảng điều khiển quản trị Admin Dashboard**

![Bài 30 – Bảng điều khiển quản trị Admin Dashboard](docs/screenshots/ex30.png)

## Tác giả

- **PHẠM HẢI ĐĂNG** – MSSV 2551261000
- Email: [2551261000@e.tlu.edu.vn](mailto:2551261000@e.tlu.edu.vn)
- GitHub: [caungoc0712](https://github.com/caungoc0712)
