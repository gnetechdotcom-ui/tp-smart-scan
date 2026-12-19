# TP Smart Scan — MVP

Bản thử nghiệm web app quét camera trực tiếp cho kiểm tra áo/quần.

## Chạy thử
- Mở `index.html` qua localhost hoặc deploy lên GitHub Pages (HTTPS).
- Trên điện thoại, mở link bằng Chrome (Android) hoặc Safari (iPhone).
- Cho phép quyền Camera, chọn camera sau, lia chậm qua sản phẩm.
- Nút “Đánh dấu vùng nghi vấn” lưu ảnh khung hình hiện tại vào danh sách trong phiên đang mở.

## GitHub Pages
1. Tạo repository mới, ví dụ `tp-smart-scan`.
2. Upload `index.html` và `README.md` lên nhánh `main`.
3. Vào Settings → Pages.
4. Chọn Deploy from a branch → `main` → `/ (root)` → Save.
5. Mở URL GitHub Pages được cấp trên điện thoại.

## Giới hạn quan trọng của MVP
Đây là bản camera scanner và luồng lưu khung hình. **Chưa có AI tự nhận diện lỗ thủng/rách**. Không được xem trạng thái quét là kết quả kiểm định chất lượng. Bước tiếp theo là thu thập bộ ảnh lỗi vải có nhãn và tích hợp mô hình detection/segmentation chạy on-device (ví dụ TensorFlow.js hoặc ONNX Runtime Web).

## Quyền riêng tư
Camera được xử lý trong trình duyệt. MVP không gửi video hoặc ảnh lên máy chủ. Ảnh nghi vấn chỉ nằm trong bộ nhớ trang và mất khi tải lại/đóng tab.
