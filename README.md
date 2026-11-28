# WDLab03 – HTML5 & CSS Management Applications

Bài thực hành thiết kế web gồm hai ứng dụng quản lý thông tin sử dụng HTML5, CSS thuần và tài nguyên cục bộ. Mỗi ứng dụng có giao diện riêng, hỗ trợ máy tính và điện thoại.

## 1. Dọc Miền Đất Việt

Thư viện ảnh du lịch Việt Nam được cá nhân hóa từ ứng dụng PhotoNest. Giao diện nâu pastel, lấy cảm hứng từ nhật ký du lịch, với 12 ảnh chụp tại các điểm đến thuộc ba miền Bắc, Trung, Nam.

**[Mở trang Dọc Miền Đất Việt](DocMienDatViet/index.html)**

Chức năng chính: thư viện ảnh, xem chi tiết, bộ lọc CSS, biểu mẫu gửi thông tin ảnh và trang xác nhận tĩnh.

| Tính năng mở rộng | Nội dung |
| --- | --- |
| Travel Guide | Cẩm nang cho 12 điểm đến: địa danh, tỉnh/thành, thời gian tham quan, hoạt động và lưu ý. |
| Trip Inspiration | Ba lịch trình tham khảo theo miền Bắc, Trung, Nam, có thứ tự điểm đến và hoạt động từng chặng. |
| Advanced Gallery | Kết hợp lọc vùng miền và chủ đề bằng CSS `:checked`. |
| Photo Download | Ảnh tối ưu để xem và tệp ảnh gốc để tải xuống, kèm thông tin nguồn ảnh hiện có. |

Thông tin nguồn ảnh và giấy phép được ghi trong thư mục `docs/` của ứng dụng. Cần kiểm tra quyền sử dụng từng ảnh trước khi công khai; việc ghi nguồn không thay thế giấy phép.

## 2. Tủ Lạnh Nhà Mình

**Tủ lạnh gọn gàng – Bữa ăn an tâm.**

Ứng dụng tự thiết kế nhằm hỗ trợ sinh viên, người sống một mình và gia đình theo dõi thực phẩm, số lượng, hạn sử dụng và vị trí bảo quản. Có 12 bản ghi thuộc 4 nhóm thực phẩm, với dữ liệu minh họa tại ngày 28/11/2026.

**[Mở trang Tủ Lạnh Nhà Mình](TuLanhNhaMinh/index.html)**

Chức năng chính: dashboard, danh sách thực phẩm, xem chi tiết, biểu mẫu thêm thực phẩm có trường chọn ảnh không bắt buộc và trang xác nhận tĩnh.

| Tính năng mở rộng | Nội dung |
| --- | --- |
| Fridge Map | Chọn một trong bốn khu vực tủ lạnh để lọc theo vị trí bảo quản. |
| Eat First | Phân biệt thực phẩm sắp hết hạn và đã hết hạn; không gợi ý sử dụng thực phẩm đã hết hạn. |
| Smart Filter | Kết hợp lọc nhóm thực phẩm và vị trí bằng CSS `:checked`. |
| Print List | Định dạng in bằng `@media print`, in hoặc lưu PDF đủ 12 bản ghi. |

Hình thực phẩm là hình minh họa theo phong cách ảnh chụp, không phải ảnh chụp thực tế.

## Công nghệ sử dụng

- HTML5: cấu trúc ngữ nghĩa, biểu mẫu và kiểm tra dữ liệu nhập bằng thuộc tính HTML.
- CSS3: biến CSS, bộ chọn, pseudo-class, Flexbox, Grid, responsive và định dạng in.
- Tài nguyên cục bộ: hình ảnh và SVG.
- Không sử dụng JavaScript, framework, backend hoặc cơ sở dữ liệu.

## Cấu trúc thư mục

```text
WDLab03/
├── DocMienDatViet/
│   ├── index.html
│   ├── styles.css
│   ├── form-result.html
│   ├── assets/
│   ├── docs/
│   └── README.md
├── TuLanhNhaMinh/
│   ├── index.html
│   ├── styles.css
│   ├── form-result.html
│   ├── assets/
│   ├── docs/
│   └── README.md
└── README.md
```

## Hướng dẫn sử dụng

1. Tải hoặc clone repository, giữ nguyên cấu trúc thư mục.
2. Mở thư mục `WDLab03` bằng Visual Studio Code.
3. Mở `DocMienDatViet/index.html` hoặc `TuLanhNhaMinh/index.html` bằng trình duyệt Chrome/Edge. Có thể sử dụng Live Server nếu đã cài đặt.
4. Thử bộ lọc, xem chi tiết và nhập biểu mẫu. Với Tủ Lạnh Nhà Mình, nhấn `Ctrl + P` (Windows) hoặc `Command + P` (macOS) để in danh sách.

## Phạm vi bài thực hành

Hai website mô phỏng giao diện và thao tác quản lý bằng HTML/CSS. Biểu mẫu kiểm tra dữ liệu bắt buộc rồi chuyển đến trang xác nhận tĩnh; không lưu dữ liệu, không thực hiện CRUD và không tải ảnh do người dùng chọn lên máy chủ. Thống kê và tình trạng hạn sử dụng là dữ liệu minh họa, không tự cập nhật.
