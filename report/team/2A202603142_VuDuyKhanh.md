# Báo cáo cá nhân — VuDuyKhanh-2A202603142

## 1. Thông tin thành viên

- **Họ tên:** Vũ Duy Khanh
- **MSSV:** `2A202603142`
- **GitHub / Email:** `@o0DzeroK0o` (`o0DzeroK0o@users.noreply.github.com`)
- **STT trong nhóm (khớp `<số>.json`):** `3` (`3.json`)
- **Khúc phụ trách (frame):** `9–15` (frame gối đầu vào: frame `9` với STT 2; frame gối đầu ra: frame `15` với STT 4)
- **Vai trò trong nhóm:** Giữ sổ ID (`SO_ID.csv`)

## 2. Phần việc phụ trách

- Giữ và quản lý `SO_ID.csv`: ghi nhận đầy đủ `gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap` cho toàn bộ vật xuyên suốt 25 frame, bảo đảm `gid` là số nguyên dương liên tiếp, không trùng, không sai lớp và khớp 100% với `nop_bai/p2/nhom.json`.
- Gán cuboid (Phase 1) và gộp Track + điền `gid` (Phase 2) cho khúc frame `9–15`.
- Kiểm chéo khúc của STT 4 (Nguyễn Tuấn Điệp, frame `15–24`) và phối hợp xử lý bất đồng tại hai frame gối `9` (với STT 2) và `15` (với STT 4).
- Ở Phase 2: nhận `gid` tại frame `9` từ STT 2, cấp `gid` mới liên tiếp cho vật mới xuất hiện trong frame `10–15`, bàn giao danh sách `gid` frame `15` cho STT 4.

## 3. Cuboid Phase 1 và phản hồi QC

Bản gốc từ **Backup Task** của CVAT có 110 Shape, gồm 16 Shape hiệu chỉnh ở frame 0 và 94 Shape trong khúc 9–15. Khanh đã xác nhận Coach cho phép AI pre-label bài này. Các nhãn giữ `source = auto` và để trống `gid`.

| Frame | 9 (gối Kiên) | 10 | 11 | 12 | 13 | 14 | 15 (gối Điệp) | Tổng trong khúc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Bản gốc | 14 | 15 | 15 | 15 | 13 | 11 | 11 | 94 |
| Sau QC của Khanh | 14 | 15 | 15 | 15 | 13 | 12 | 12 | 96 |

Bản sau QC gồm 19 Car, 14 Van, 58 Pedestrian và 5 Cyclist trong khúc. Người ngồi trên xe đạp có một hộp chung với xe ở frame 9–13. Xe đạp dựng cạnh cây bên phải để ngoài danh sách.

**Frame 14–15.** Trên vỉa hè phải, phía sau nhóm ba người gần camera, hai người đi cạnh nhau và tạo hai cụm điểm riêng. Đã thêm người thứ hai tại `(50,76; −7,03)` ở frame 14 và `(50,31; −6,78)` ở frame 15. Hộp có lần lượt 17 và 19 điểm cao hơn đáy ít nhất 0,18 m. Khoảng cách tâm ước lượng là 39,8 m và 38,7 m. Giữ `uncertain = có` vì ít điểm và frame 14 sát ngưỡng.

**Mười lượt Pedestrian bị nêu là quá 40 m.** Bộ dữ liệu dùng hệ tọa độ cố định. Mình ước lượng vị trí xe từng frame bằng cách khớp các cụm điểm phản hồi cố định trên thân xe với frame 0, rồi tính khoảng cách 3D từ gốc LiDAR ước lượng đến tâm hộp. Trong frame 9–15, phép khớp dùng 4–5 cụm, sai lệch lớn nhất giữa các tâm cụm sau khớp khoảng 0,10 m. Đây là sai lệch khớp mốc, chưa bao gồm sai số đặt tâm hộp và độ lệch giữa LiDAR với camera. Mười lượt trong bản gốc cách xe 36,7–39,5 m và có 10–22 điểm trong phần thân hộp. Giữ cả mười. Riêng người tại `(50,10; −6,08)` ở frame 15 cách xe khoảng 38,4 m.

**Frame 9, bàn giao cho Kiên.** Hộp Cyclist của Kiên tại `(29,88; 4,11)` chứa 35 điểm thân khi đặt lên PCD frame 0 và 0 điểm trên PCD frame 9. Trên ảnh frame 9, người đi xe đạp đã tới gần xe ghi hình. Hộp của Khanh tại `(20,18; 4,07)` chứa 188 điểm thân. Hộp Car của Kiên tại `(41,06; 3,24)` cũng cho 77 điểm thân trên frame 0 và 0 trên frame 9. Kiên cần đối chiếu trình tự xuất khúc 4–9 trước khi bàn giao ID.

**Frame 15, bàn giao cho Điệp.** Hướng ba người đi bộ trong bản Khanh là khoảng 177,6°. Từ frame 9 đến 13, tâm trung bình của nhóm dịch từ `(33,20; −4,59)` đến `(31,95; −4,49)`, tương ứng khoảng 175°. Mình giữ hướng này. Xe sẫm sau Mercedes rộng 1,78 m trong bản Khanh. Bản Điệp đo được 1,84 m ở frame 24 khi xe lộ rõ hơn. Với xe đỏ-trắng, ảnh cho thấy phần đuôi, LiDAR tập trung trên mặt sau. Khanh giữ `Van`, chiều dài ước lượng 5,80 m và `uncertain = có` để Kiên ghi nhận khi nhóm chốt lớp và kích thước. Các lệch kích thước người đi bộ còn mở để đối chiếu theo từng người.

## 4. Kiểm chéo khúc Điệp và kiểm chứng

Đã đối chiếu ảnh camera và PCD **cả 10 frame 15–24** với 11 Track trong bản Điệp. Dùng `tools/ghep.py` để tính các cuboid đang hiện, kể cả nội suy và cờ `outside`. Theo thứ tự frame, số hộp là **10, 9, 7, 8, 6, 5, 6, 6, 5, 5**, tổng 67. Cả 67 hộp đều chứa ít nhất 32 điểm khi bỏ lớp sát đáy 0,18 m. Số đếm thể hiện điểm nằm trong hộp và có thể bao gồm nền hoặc vật che. Mình kiểm thêm ảnh để phân biệt các trường hợp đó. Các ca thiếu vật, nghi thấp đáy, lệch hướng, kích thước và thuộc tính đã ghi ở các dòng **3 → 4** trong [biên bản kiểm chéo](../../KIEM_CHEO.md).

Chạy `tools/ghep.py` trên bốn bản gốc cho 342 khối và 67 dòng bất đồng (25 / 30 / 12 tại frame 4 / 9 / 15). Thay bằng bốn bản nộp sau khi Khanh bổ sung hai hộp cho 344 khối và 68 dòng (25 / 30 / 13). Dòng tăng ở frame 15 là người đi bộ thứ hai đang thiếu ở bản Điệp. Đã đọc lại cả JSON và `annotations.json` trong ZIP ghép để đối chiếu kết quả. Đây là lần ghép kiểm tra của Khanh; Bảo phụ trách mốc chốt của nhóm.

- [Bản CVAT gốc trước QC](../../nop_bai/p1/goc/3.json) đã được mở lại job và đối chiếu 110 Shape ở lần xuất đầu.
- [Bản cá nhân sau QC](../../nop_bai/p1/3.json) có 112 Shape tính cả frame hiệu chỉnh. Hai Shape mới đã được kiểm trên ảnh, PCD và bản ghép. Chưa xác minh hai Shape mới bằng một lần mở lại job và Backup Task sau sửa.

## 5. Chuẩn bị nối Track và bàn giao ID

Bảng dưới giúp đối chiếu 12 vật có mặt ở frame 15 trên bản Khanh. Tọa độ là tâm `(x; y)` theo mét, làm tròn một chữ số. Kiên có thể dùng cột frame 9 để đối chiếu sau khi sửa khúc gối.

| Vật | Tâm frame 9 trong bản Khanh | Tâm frame 15 |
| --- | --- | --- |
| Car Mercedes bên trái | (23,9; 6,2) | (23,8; 6,4) |
| Car sẫm sau Mercedes | (32,0; 6,4) | (31,8; 6,6) |
| Van đỏ-trắng phía trước | (32,9; 0,3) | (38,3; 0,3) |
| Van xanh chạy ngược chiều | (33,3; 3,5) | (27,4; 3,6) |
| Hai người trên vỉa hè trái, từ phía nhà ra lòng đường | (23,1; 8,6) / (23,2; 8,0) | (24,5; 8,8) / (24,5; 8,4) |
| Ba người đi ngược chiều trên vỉa hè phải, từ xa lòng đường vào gần lòng đường | (33,2; −5,4) / (33,3; −4,6) / (33,0; −3,8) | (31,1; −5,0) / (31,2; −4,3) / (30,9; −3,5) |
| Người mặc sáng màu sát mép phải | Thấy trong bản Khanh từ frame 10 | (23,4; −8,9) |
| Hai người đi cạnh nhau ở xa trên vỉa hè phải | Đủ điều kiện trong bản Khanh từ frame 14 | (50,1; −6,1) / (50,3; −6,8) |

Tại lần kiểm tra này, repo có đủ bốn bản gốc P1. Mốc Phase 1 của Bảo, bản ghép chính thức và các `gid` frame 9 của Kiên còn thiếu. Sau khi Bảo chốt, Khanh có thể gộp Track trong P2. Khi Kiên bàn giao ID, Khanh mới cấp ID cho vật mới, điền [sổ ID](../../SO_ID.csv) và chuyển bảng frame 15 kèm số lớn nhất cho Điệp. Đối chiếu sổ lần cuối cần bản ghép P2 cùng các ID mới và frame cuối từ Điệp.

**Bài học sau QC.** Với chuỗi PCD đã chuyển sang hệ cố định, dùng vị trí xe theo từng frame làm thay đổi quyết định ở ngưỡng 40 m. Ảnh liên tiếp giúp tách hai người đi cạnh nhau mà một hộp đơn dễ che mất ở frame xa.
