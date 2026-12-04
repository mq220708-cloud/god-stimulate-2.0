# Thần Giới — Phase 1: Terrain Foundation

## Mục tiêu

Nâng cấp lớp nền địa hình Canvas 2D theo phong cách WorldBox-inspired pixel art, đồng thời giữ nguyên logic mô phỏng, dữ liệu quốc gia, chiến tranh, ngoại giao và lưu/tải.

## Thay đổi đã triển khai

### Lượt 1 — Nâng cấp bề mặt địa hình


- Thay các đường viền trắng liền mạch quanh bờ biển bằng dải nước nông và bọt sóng rời, có biến thiên theo seed.
- Tạo dải cát ẩm ở phía tiếp giáp mặt nước để bờ biển có chiều sâu hơn.
- Mở rộng bảng màu và chi tiết bề mặt cho đồng cỏ, rừng, rừng rậm, rừng mùa thu, sa mạc, đầm lầy, tuyết, đất đá, đồi và núi.
- Vẽ lòng sông theo hướng nối các ô sông lân cận, có màu nước sáng và bờ tối.
- Thêm các lớp texture phụ có tính xác định (deterministic) theo chỉ số ô, không dùng random mới ở mỗi lần vẽ.
- Giữ nguyên pipeline render theo từng chunk và các lớp cây cối/động vật hiện có.

### Lượt 3 — Thảm thực vật mặt đất

- Bổ sung cây đơn lẻ kích thước nhỏ trên đồng cỏ để tạo vùng chuyển tiếp tự nhiên giữa rừng và đồng bằng; mật độ thấp và có seed ổn định.

- Bổ sung lớp cỏ bụi, hoa dại, lau sậy, cây non và đá vụn theo từng nhóm địa hình.
- Phân biệt thảm thực vật đồng cỏ, rừng, đầm lầy, vùng khô hạn, đất đá và tuyết.
- Dùng seed xác định theo thế giới và chỉ số ô để vị trí, màu sắc không thay đổi giữa các lần render.
- Vẽ lớp phủ mặt đất trước cây lớn để không che thân và tán cây.
- Bỏ qua mặt nước, lòng sông và đỉnh núi cao; số lượng chi tiết được giới hạn theo xác suất để tránh phủ kín bản đồ.

### Lượt 4 — Núi, đồi, mép nước và tán rừng

- Bổ sung các lớp đỉnh nhọn, gờ đá, mặt khuất và vết nứt cho ô núi; vùng núi tuyết có thêm tuyết phủ và sắc xanh băng.
- Tạo thêm đường địa tầng đứt đoạn và sỏi đá trên đồi, phân biệt đồi cỏ, đồi khô, đồi tuyết và đồi đá.
- Phân biệt vân nước nông với nước sâu bằng các vệt phản sáng; bổ sung các dấu bọt và cát ẩm rời ở cạnh bãi cát giáp nước.
- Vẽ lại tán cây theo nhiều cụm pixel chồng lớp, biến thể hình dáng theo seed; bổ sung mảng sáng/tối và cành/thân cây để giảm cảm giác cây bị đóng dấu giống hệt nhau.
- Giữ cách chọn vị trí cây và mật độ hiện có, không tăng số cây hàng loạt để tránh che kín địa hình hoặc tăng tải render không cần thiết.

### Lượt 2 — Chuyển tiếp giữa biome

- Phân loại nhóm bề mặt cho nước, bãi cát, đồng cỏ, sa mạc, tuyết, đầm lầy, rừng mùa thu, đất đá, rừng ôn đới, rừng rậm, đồi và núi.
- Thêm lớp dither pixel nhỏ ở ranh giới các biome liền kề, pha màu giữa hai nhóm địa hình thay vì tạo đường viền cứng.
- Dựa trên seed/chỉ số ô để ranh giới luôn ổn định, không nhấp nháy mỗi lần vẽ.
- Chỉ xử lý các ô đất liền kề; không làm thay đổi dữ liệu địa hình gốc hay thuật toán sinh thế giới.

## Phạm vi không thay đổi

- Không thay đổi thuật toán mô phỏng dân số, kinh tế, công nghệ, ngoại giao hoặc quân sự.
- Không thay đổi cấu trúc save/load.
- Không chuyển engine trong Phase 1. Đây là bước nâng renderer hiện tại trước khi quyết định tích hợp Rust/Bevy.
- Không thêm icon mặc định vào các nút điều khiển.

## Kiểm tra

- Đã parse/compile toàn bộ JavaScript trong `index.html` thành công sau lượt nâng cấp địa hình mới.
- Đã chạy smoke test các hàm vẽ địa hình, chi tiết địa hình và lớp thiên nhiên trên bản đồ mẫu 24×24 có đủ nhóm nước, bãi cát, đồng cỏ, rừng, đồi và núi.
- Các lệnh vẽ của `tileDetail()` và `drawNature()` trong smoke test trả về tọa độ hữu hạn; không phát hiện kích thước hoặc tọa độ NaN/Infinity.
- Chưa có xác nhận trực quan trên trình duyệt/Android. Cần kiểm tra bờ biển, sông, từng biome, bản đồ 176×176 / 256×256 / 384×384 và zoom 1×–5× trên thiết bị thật.
- Cần đo thời gian sinh bản đồ và FPS sau khi bản đồ render hoàn tất.

## Việc tiếp theo trong Phase 1

1. Chụp/so sánh ảnh bản đồ ở các kích thước và mức zoom khác nhau.
2. Điều chỉnh mật độ và bảng màu terrain dựa trên kết quả hiển thị thực tế.
3. Tối ưu vùng render bị thay đổi để không phải vẽ lại toàn bộ bản đồ khi chỉnh sửa địa hình.
4. Bổ sung bộ kiểm thử hình ảnh cho các kiểu địa hình và bố cục lục địa.


### Lượt 3 — Điểm nhấn tự nhiên theo biome

- Thêm cụm hoa dại nhỏ ở đồng cỏ, lau sậy ở vùng ẩm/đầm lầy, cành cây mục phủ rêu trong rừng, đá lộ thiên trên sườn đồi và vỏ sò/sỏi nhỏ ở bãi biển.
- Mọi chi tiết dùng seed của ô địa hình để giữ vị trí ổn định giữa các lần vẽ; mật độ thấp nhằm tạo điểm nhấn mà không biến mặt đất thành nhiễu.
- Không thay đổi mật độ cây, dữ liệu biome, thuật toán sinh bản đồ hoặc logic mô phỏng.
- Tắt nội suy ảnh trên canvas hiển thị và bổ sung `image-rendering: pixelated` để giữ cạnh pixel khi canvas được scale.
- Kiểm tra parse/compile JavaScript sau cập nhật: PASS. Chưa thay thế kiểm thử trực quan trên thiết bị thật.
