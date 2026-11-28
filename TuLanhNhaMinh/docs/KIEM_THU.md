# Kiểm tra Tủ Lạnh Nhà Mình

## Kết quả trong Chromium
HTML, CSS và SVG được nạp trực tiếp vào Chromium để kiểm tra, vì môi trường kiểm thử chặn điều hướng đến file:// và địa chỉ thử nghiệm. Đây không phải kiểm thử mở file thật trên máy người dùng.

| Hạng mục | Kết quả |
|---|---|
| 12 bản ghi, 4 nhóm, 4 vị trí | Đủ |
| Kết hợp bộ lọc | Đạt 25/25 tổ hợp, gồm trạng thái không có kết quả |
| Chọn ngăn mát trên sơ đồ | Đạt, hiển thị đúng 5 mục nếu không lọc nhóm |
| Mở/đóng chi tiết | Đạt với FB001; 12 liên kết đối chiếu ID trong source |
| Responsive | Không tràn ngang tại 1440, 1024, 768, 390, 320 px |
| Form thiếu thông tin | HTML validation không cho gửi |
| Form hợp lệ | Phát sinh sự kiện submit, đầy đủ tên trường, method GET, action đúng |
| Trang xác nhận | Hiển thị đúng khi nạp riêng |
| In khi đang lọc | Chế độ print hiện đủ 12 dòng |

## Cần kiểm tra khi mở trên máy
1. Giải nén ZIP, mở index.html bằng trình duyệt.
2. Thử bộ lọc, sơ đồ tủ, chi tiết, form trống và hợp lệ.
3. Gửi form hợp lệ: phải chuyển đến form-result.html; quay lại vẫn có 12 bản ghi.
4. Ctrl+P: kiểm tra bản in không có thanh điều hướng và đủ 12 dòng.
5. Dùng DevTools xem mobile và chụp screenshot thật cho report (S4–S7).

Chưa xác nhận luồng điều hướng GET khi mở bằng file://, chưa có GitHub hoặc report nộp bài.

## Rà soát phiên bản mới

Bỏ sidebar, dùng thanh điều hướng ngang và bàn quản lý dạng hai vùng: giới thiệu kèm ảnh thực phẩm và cụm thống kê 2×2. Sơ đồ tủ lạnh hiển thị ảnh minh họa trên các ngăn. 12 hình thực phẩm được lưu cục bộ, là hình minh họa phong cách ảnh chụp chứ không phải ảnh chụp thực tế. Đổi thuật ngữ thành Hạn sử dụng / Còn hạn / Sắp hết hạn / Đã hết hạn; giữ mốc dữ liệu minh họa 28/11/2026.

| Mở rộng | Kiểm tra phiên bản mới |
|---|---|
| Fridge Map | 4 ngăn; nhấn ngăn mát lọc đúng 5 mục. |
| Eat First | 3 món sắp hết hạn, 1 món đã hết hạn, có nhãn màu và lưu ý không ưu tiên ăn món quá hạn. |
| Smart Filter | 25/25 tổ hợp, gồm cả thông báo không có kết quả. |
| Print List | @media print hiện đủ 12 dòng kể cả khi đang lọc. |
| Dataset, chi tiết | 12 thực phẩm, 4 nhóm, 4 vị trí, 12 cửa sổ chi tiết kiểm thử được. |
| Responsive | Chromium nạp trực tiếp, không tràn ngang ở 1440, 1024, 768, 390, 320px. |
| Form | Form trống không hợp lệ, dữ liệu hợp lệ vượt qua validation, trang xác nhận nạp riêng đúng. |

Chưa xác nhận điều hướng submit qua file:// trên máy người dùng. Các ảnh preview màn hình là từ Chromium với tài nguyên nạp trực tiếp, không thay thế việc chụp minh chứng theo môi trường nộp bài.
