# Thần Giới — Phase 1: Terrain Foundation

## Mục tiêu

Nâng cấp lớp nền địa hình Canvas 2D theo phong cách WorldBox-inspired pixel art, đồng thời giữ nguyên logic mô phỏng, dữ liệu quốc gia, chiến tranh, ngoại giao và lưu/tải.

## Thay đổi trong lượt triển khai đầu tiên

- Thay các đường viền trắng liền mạch quanh bờ biển bằng dải nước nông và bọt sóng rời, có biến thiên theo seed.
- Tạo dải cát ẩm ở phía tiếp giáp mặt nước để bờ biển có chiều sâu hơn.
- Mở rộng bảng màu và chi tiết bề mặt cho đồng cỏ, rừng, rừng rậm, rừng mùa thu, sa mạc, đầm lầy, tuyết, đất đá, đồi và núi.
- Vẽ lòng sông theo hướng nối các ô sông lân cận, có màu nước sáng và bờ tối.
- Thêm các lớp texture phụ có tính xác định (deterministic) theo chỉ số ô, không dùng random mới ở mỗi lần vẽ.
- Giữ nguyên pipeline render theo từng chunk và các lớp cây cối/động vật hiện có.

## Phạm vi không thay đổi

- Không thay đổi thuật toán mô phỏng dân số, kinh tế, công nghệ, ngoại giao hoặc quân sự.
- Không thay đổi cấu trúc save/load.
- Không chuyển engine trong Phase 1. Đây là bước nâng renderer hiện tại trước khi quyết định tích hợp Rust/Bevy.
- Không thêm icon mặc định vào các nút điều khiển.

## Kiểm tra

- Đã kiểm tra cú pháp JavaScript của toàn bộ script trong `index.html` bằng bước parse/compile.
- Cần kiểm tra trực quan trên trình duyệt và Android: bờ biển, sông, từng biome, bản đồ lớn 176×176 / 256×256 / 384×384, zoom 1×–5×.
- Cần kiểm tra thời gian sinh bản đồ và FPS sau khi bản đồ render hoàn tất.

## Việc tiếp theo trong Phase 1

1. Chụp/so sánh ảnh bản đồ ở các kích thước và mức zoom khác nhau.
2. Điều chỉnh mật độ và bảng màu terrain dựa trên kết quả hiển thị thực tế.
3. Tối ưu vùng render bị thay đổi để không phải vẽ lại toàn bộ bản đồ khi chỉnh sửa địa hình.
4. Bổ sung bộ kiểm thử hình ảnh cho các kiểu địa hình và bố cục lục địa.
