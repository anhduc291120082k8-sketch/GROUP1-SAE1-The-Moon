# Cực Nam Mặt Trăng // Phân tích Chân trời & So sánh Bãi đáp (v5)
**NASA Space Apps Challenge · Theme D05**

## 1. Các tính năng hợp nhất (v4 + v2 + So sánh đối đầu)
1. **Giao diện bầu trời Dải Ngân Hà & Địa cầu Mặt Trăng tương tác (từ v4):**
   - Bấm **🌕 Xem địa cầu Mặt Trăng** để xoay quả cầu Mặt Trăng, chọn trực tiếp bãi đáp cực Nam và bấm **Trở về ảnh chụp**.
   - Biểu đồ **Chân trời tại điểm đáp** (đường màu cát 2 m LOLA DEM + nét đứt 0°) với 3 chế độ lọc (`Nhìn về Mặt Trời`, `Nhìn về Trái Đất`, `Cả Trái Đất & Mặt Trời`) và nút tự động chạy theo giờ UTC.
2. **Tham số tùy chỉnh UTC & Tọa độ Lat/Lon (từ v2):**
   - Bấm **⚙ Tùy chỉnh UTC / Tọa độ** để nhập khung thời gian bắt đầu/kết thúc UTC bất kỳ, chọn bước nhảy (1h, 2h, 4h, 6h) hoặc nhập tọa độ vĩ độ/kinh độ tùy ý trên Mặt Trăng.
3. **So sánh đối đầu 2 địa điểm (Head-to-Head Comparison):**
   - Chọn bất kỳ **Điểm đáp A** và **Điểm đáp B** để xem ngay thẻ chênh lệch (`Δ giờ`, `Δ %`, `chuỗi liên tục dài nhất`), biểu đồ chồng quỹ đạo độ cao A vs B và bảng đối chiếu từng thông số.
4. **Hệ thống biểu đồ phân tích chuyên sâu & Xuất dữ liệu (từ v2):**
   - Biểu đồ biến thiên độ cao Mặt Trời & Trái Đất theo thời gian, biểu đồ radar cực 360° (Polar Sky-Plot), dải trạng thái quan sát liên tục (Visibility Strip), bảng xếp hạng 10 bãi đáp NASA có thanh tỷ lệ trực quan và nút xuất `CSV` / `JSON`.

## 2. Hướng dẫn mở & chạy
- Giải nén `Lunar_Landing_Navigator_v5.zip` và bấm đúp mở trực tiếp `index.html` trên trình duyệt (hoặc chạy `python -m http.server 8000 --bind 127.0.0.1` trong thư mục vừa giải nén).
