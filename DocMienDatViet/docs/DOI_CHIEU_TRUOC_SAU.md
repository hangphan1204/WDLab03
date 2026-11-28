# ĐỐI CHIẾU CÁ NHÂN HÓA – PhotoNest → Dọc Miền Đất Việt

Dùng PhotoNest gốc do giảng viên cung cấp và `DocMienDatViet/index.html` để chụp **screenshot chạy thật** cùng vùng khi viết báo cáo. Mô tả dưới đây **không thay thế screenshot Before/After bắt buộc**.

| # | Vùng | PhotoNest gốc | Dọc Miền Đất Việt | HTML/CSS chính |
|---|---|---|---|---|
| 1 | Thương hiệu / điều hướng | PhotoNest & sidebar cơ bản | Tên thuần Việt, cờ Việt Nam, menu ngang 5 khu vực | Flexbox, nav, semantic HTML |
| 2 | Hero | Lưu giữ khoảnh khắc đẹp, minh họa trừu tượng | Câu chuyện du lịch với ảnh Vịnh Hạ Long lớn và caption | CSS Grid, object-fit, linear-gradient |
| 3 | Thống kê | 12 ảnh / 4 chủ đề / 4 bộ sưu tập | Dải thống kê 4 Bắc / 5 Trung / 3 Nam | Flexbox, spacing, typography |
| 4 | Gallery | 12 ảnh SVG mẫu và 1 thanh chủ đề | 12 ảnh chụp Việt Nam, ảnh hiển thị JPG; thẻ có địa điểm, khu vực | Grid, object-fit, hover |
| 5 | Lọc nâng cao | Chỉ lọc theo nhóm ảnh | Lọc đồng thời chủ đề và vùng miền | radio :checked, general sibling ~, :not |
| 6 | Xem chi tiết | Modal chỉ ảnh & tên chủ đề | 12 Travel Guide: tỉnh/thành, thời điểm, hoạt động, lưu ý | :target, position:fixed, z-index |
| 7 | Tải hình | Tải SVG mẫu một loại | Tải JPG nhẹ / JPG gốc | HTML download, relative paths |
| 8 | Bổ sung lịch trình | Không có mục hành trình | 3 mục Trip Inspiration nối tới chi tiết ảnh | article, ol, fragment #photo-id |
| 9 | Form | Form thêm ảnh cơ bản | Thêm vùng miền, tác giả/nguồn, ngày chụp, xác thực đầy đủ | label/id/name, required, select, GET |
| 10 | Mobile | Sidebar đổi dạng, gallery đáp ứng | Menu ngang xuống dòng, hero và form đổi bố cục | media query 1080/780/560 px |

**Lưu ý:** Để thầy chấm đúng, cần chụp ít nhất 2 cặp ảnh Before/After cùng một vị trí, có tổng cộng ≥6 thay đổi thật sự; thêm một ảnh màn chi tiết hoặc form trong bản mới.


### Cập nhật phiên bản nâu pastel
- Nhận diện: chuyển sang nâu đất, kem và be; giữ cờ Việt Nam, chữ tiếng Việt Arial, thanh điều hướng ngang.
- Lịch trình: bổ sung hoạt động cụ thể từng chặng và liên kết cẩm nang; không gán thời gian di chuyển thiếu căn cứ.
- Thư viện: thêm thông báo khi kết hợp bộ lọc không có ảnh; giữ khung 4:3, giảm kích thước bản xem theo chất lượng ảnh gốc, bảo toàn bản tải.
