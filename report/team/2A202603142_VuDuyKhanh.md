# Báo cáo cá nhân — Vũ Duy Khanh · 2A202603142

## 1. Thành viên và phạm vi

| Thành viên | GitHub | STT | Khúc phụ trách | Kiểm chéo | Vai trò |
| --- | --- | ---: | --- | --- | --- |
| Vũ Duy Khanh | @o0DzeroK0o | 3 | 9–15 | Nguyễn Tuấn Điệp, 15–24 | Giữ [sổ ID](../../SO_ID.csv) |

Email Git dùng cho bài nộp là `o0DzeroK0o@users.noreply.github.com`. Frame 9 gối với Hồ Trung Kiên và frame 15 gối với Nguyễn Tuấn Điệp.

## 2. Kết quả trong khúc 9–15

| Bản | 9 | 10 | 11 | 12 | 13 | 14 | 15 | Tổng |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [P1 gốc](../../nop_bai/p1/goc/3.json) | 14 | 15 | 15 | 15 | 13 | 11 | 11 | 94 |
| [P1 sau QC](../../nop_bai/p1/3.json) | 14 | 15 | 15 | 15 | 13 | 12 | 12 | 96 |
| [P2 gốc](../../nop_bai/p2/goc/3.json) và [P2 nộp](../../nop_bai/p2/3.json) | 15 | 15 | 15 | 15 | 13 | 12 | 12 | 97 |

P2 có **18 vật mang 18 `gid`**, gồm 17 Track và một Shape đơn ở frame 9. Có 19 lượt Car, 14 Van, 59 Pedestrian và 5 Cyclist. P2 giữ nguyên tọa độ và kích thước của 96 hộp đã kiểm ở P1. Sau khi loại các điểm trong lớp dày 0,18 m sát đáy để giảm nhiễu từ mặt đất, mỗi hộp còn ít nhất 10 điểm LiDAR. Lượt tăng thêm ở P2 là vị trí ước lượng của người bị che mang ID 10.

**Nguồn dữ liệu.** Dùng ảnh và LiDAR trong `cvat/d26_nhom_backup.zip` cùng bốn bản P1 ở commit [bc5a430](https://github.com/baobao201/K5-L2L3-Lab-Day26-NguyenVanBao-2A202603104-Sequence-Tracking-ID/commit/bc5a430e5b1af1ac7b9e0e9351eddd3698ffda6d). Khanh xác nhận Coach cho phép AI pre-label. Phần STT 3 có AI hỗ trợ gán nhãn, nối Track, đối chiếu ID và soạn báo cáo. Các Track được dựng bằng Python, nhập lại vào CVAT cục bộ 2.83.0 và giữ `source = auto`.

## 3. Hiệu chỉnh, kiểm chéo và sửa lỗi

**Frame 0 và 12.** Frame 0 có 16 Shape, gồm 3 Car, 1 Van, 11 Pedestrian và 1 Cyclist. Frame 12 có 15 Shape, gồm 3 Car, 2 Van, 9 Pedestrian và 1 Cyclist. Hai bản P1 giữ cả frame 0 để đối chiếu, nên tổng số Shape trong tệp lần lượt là 110 và 112. Công cụ ghép chỉ lấy phần được phân công. Người đang đạp xe và xe dùng chung một hộp. Xe đạp dựng cạnh cây bên phải được bỏ qua.

**Phản hồi về ngưỡng 40 m.** Tọa độ đám mây điểm nằm trong hệ cố định. Để ước lượng vị trí xe ghi hình từng frame, mình khớp 4–5 cụm điểm trên thân xe với frame 0. Sai lệch tâm mốc lớn nhất khoảng 0,10 m, chưa tính sai số đặt tâm hộp. Mười lượt Pedestrian bị nghi quá xa trong bản gốc cách xe ước tính 36,7–39,5 m, có 10–22 điểm phía trên đáy ít nhất 0,18 m. Mình giữ cả mười.

**Sửa frame 14–15.** Hai cụm người đi cạnh nhau ở xa bên phải tách rõ. Mình bổ sung người thứ hai tại (50,76 / −7,03) và (50,31 / −6,78). Hai hộp có 17 và 19 điểm thân, cách xe khoảng 39,8 m và 38,7 m. Cả hai giữ `uncertain = có`. Sau khi mở lại task 58 và xuất Backup Task, 112/112 Shape khớp bản sau QC khi bỏ qua thứ tự lưu.

**Kiểm chéo Điệp.** Mình rà ảnh và PCD cả 10 frame 15–24, gồm 11 Track với lần lượt 10, 9, 7, 8, 6, 5, 6, 6, 5, 5 hộp hiện diện. Sáu dòng **3 → 4** trong [biên bản](../../KIEM_CHEO.md) ghi cụ thể xe đỏ-trắng bị cắt sớm, hai người đi xa, người ở mép phải, xe sẫm bị che, hướng và cao độ nhóm ba người, cùng định dạng Track trong P1. Các nhận xét này còn mở trong bản Điệp ở mốc trên.

**Đối chiếu bằng `tools/ghep.py`.** Bốn bản P1 gốc cho 342 hộp và 67 dòng bất đồng ở ba frame gối 4, 9, 15 (25 / 30 / 12). Sau khi thêm hai hộp, kết quả là 344 hộp và 68 dòng (25 / 30 / 13). Dòng tăng ở frame 15 thuộc người thứ hai còn thiếu ở bản Điệp. JSON ghép khớp nội dung trong ZIP ghép.

## 4. Tracking và bàn giao ID

### Cách lập sổ

Khi lập sổ, cả bốn tệp P1 đều trống `gid`. Repo chưa có bảng bàn giao hoặc tệp P2 của STT 1, 2, 4. STT 3 khởi tạo dãy **1–27** từ các vật có trong bài nộp và ghi `nguoi_cap = 3` để phân biệt người cấp số với người gán hộp. Đây là dãy tham chiếu do Khanh lập, chưa có xác nhận độc lập từ các thành viên khác.

- **1–19** theo thứ tự Track của STT 1 trong tệp P1, đếm từ 1. **20–22** là xe sẫm và cặp người bên trái ở frame 4 của STT 2. Sổ dùng Cyclist cho ID 13 và Van cho 14, 15 xuyên suốt vì ba vật này có lớp khác nhau giữa các tệp.
- **23** bắt đầu ở frame 9, **24** ở frame 10, **25–26** ở frame 14. **27** dành cho Car xuất hiện ở (39,01 / 6,49) tại frame 18 của Điệp.
- Mỗi dòng ghi frame đầu và cuối có hộp trong các khúc cá nhân, tính cả hai phía frame gối. Mình chạy thử hàm `ghep` trong `tools/ghep.py` với `track=True`, dùng P2 của Khanh và bản ánh xạ ID trong bộ nhớ cho ba khúc P1 còn lại. Kết quả có 27 Track. Do công cụ ưu tiên người trước, ID 20–22 bắt đầu ở 5 thay vì 4 trong bản thử, ID 23 bắt đầu ở 10 thay vì 9. Cần đối chiếu bốn mốc này với bản ghép P2 chính thức khi có đủ tệp.
- ID **1–4 và 19** giữ chỗ cho năm nhãn sau xe đang có trong P1 và đã được QC đánh dấu ngoài ảnh. Ở frame 7–9, các hộp của STT 2 lặp tọa độ, nên frame cuối của nhóm ID 7–9 cũng cần kiểm tra lại. Sổ phản ánh các tệp hiện có, chưa xác nhận các hộp này đạt điều kiện camera.

### Hai frame gối

Tâm hộp ghi theo cặp (x / y), đơn vị mét. Dấu — nghĩa là vật không có hộp trong frame đó ở bản STT 3.

| gid | Vật | Frame 9 | Frame 15 |
| ---: | --- | --- | --- |
| 5 | Áo trắng đi sát đường | (15,04 / −5,18) | — |
| 6 | Áo tối ở mép phải | (14,78 / −6,03) | — |
| 10 | Áo sáng đi riêng | (22,08 / −9,11) | (23,39 / −8,87) |
| 11 | Hatchback gần nhất | (15,95 / 6,08) | — |
| 12 | Mercedes bên trái | (23,95 / 6,17) | (23,76 / 6,39) |
| 13 | Người đang đạp xe | (20,18 / 4,07) | — |
| 14 | Van đỏ-trắng | (32,85 / 0,26) | (38,31 / 0,27) |
| 15 | Van xanh ngược chiều | (33,26 / 3,50) | (27,43 / 3,63) |
| 16 | Nhóm ba, phía đường | (33,04 / −3,77) | (30,85 / −3,52) |
| 17 | Nhóm ba, ở giữa | (33,33 / −4,64) | (31,17 / −4,31) |
| 18 | Nhóm ba, phía ngoài | (33,23 / −5,36) | (31,12 / −4,96) |
| 20 | Car sẫm sau Mercedes | (32,05 / 6,38) | (31,83 / 6,63) |
| 21 | Cặp bên trái, phía nhà | (23,15 / 8,56) | (24,52 / 8,79) |
| 22 | Cặp bên trái, phía đường | (23,19 / 7,97) | (24,50 / 8,41) |
| 23 | Người xa bên trái, phía đường | (45,33 / 8,69) | — |
| 24 | Người xa bên trái, phía nhà | — | — |
| 25 | Cặp xa bên phải, phía đường | — | (50,10 / −6,08) |
| 26 | Cặp xa bên phải, phía hàng rào | — | (50,31 / −6,78) |

**Frame 9 cho Kiên.** Cả 22 hộp ở frame 7 và cả 22 hộp ở frame 8 có lớp và toàn bộ tọa độ giống hệt frame 9 trong `p1/2.json`. Frame 6 cũng trùng 9 hộp. Hộp Cyclist (29,88 / 4,11) chứa 35 điểm thân trên PCD frame 0 và 0 điểm ở frame 9. Tại (20,18 / 4,07) ở frame 9 có 188 điểm. Hộp xe (41,06 / 3,24) cũng giảm từ 77 điểm xuống 0. Đề nghị kiểm tra thứ tự xuất và đối chiếu bảng trên trước khi ghép. Chưa xác định nguyên nhân lặp.

**ID 10 qua đoạn bị che.** Người áo sáng đi riêng ở vỉa hè phải có cụm điểm gần (21,91 / −9,06) ở frame 8 và hộp ở (22,32 / −9,15) tại frame 10. Ở frame 9, hộp ước lượng tại (22,08 / −9,11) chỉ chứa 3 điểm, dưới ngưỡng 10 điểm để gán hộp P1. Mình chỉ thêm mốc này ở P2 để nối quỹ đạo qua đoạn bị che, bật `occluded` và đặt `uncertain = có`. Bản xuất lưu `occlusion = 2` ở mốc này. Đây là trường hợp cần rà khi ghép vì [hướng dẫn](../../GUIDELINE.md) mô tả thuộc tính đó cho vật còn hiện ít nhất 10 điểm. ID 6 chỉ có ở frame 9 trong khúc nên giữ Shape đơn.

**Frame 15 cho Điệp.** Dùng lại **10, 12, 14, 15, 16, 17, 18, 20, 21, 22, 25, 26**. Số lớn nhất đến hết frame 15 là **26**. Mười Track có sẵn tại frame 15 của Điệp đều ghép được theo tâm. Thứ tự 11 Track trong `p1/4.json` tương ứng **12, 15, 20, 14, 27, 16, 17, 18, 22, 21, 10**, gồm cả Car mới ở frame 18. Nếu phát hiện thêm vật mới, số tiếp theo còn trống trong sổ là **28**.

- ID 14 giữ Van, dài 5,80 m và `uncertain = có` vì ảnh chủ yếu cho thấy đuôi xe. Bản Điệp kết thúc ở 16 dù ảnh còn thấy xe đến 24. ID 25–26 mới có hộp đến 15 trong tệp nộp. Khi bổ sung các hộp đủ điều kiện sau 15, dùng lại hai số này. ID 10 cần rà thêm mép ảnh frame 16.
- Hướng của 16–18 khoảng 177,6°, gần hướng dịch chuyển trung bình 175° từ frame 9 đến 13. ID 20 rộng 1,78 m, gần mức 1,84 m khi xe lộ rõ ở frame 24. Giữ cùng ID khi xe bị che trong khoảng 17–20.

## 5. Kiểm chứng và tự đánh giá

Ở task 59, mình kiểm tra 96 lượt hộp trước khi điền ID. Task **P2 số 60, job 59** dùng dữ liệu ghép P1, giữ 240 Shape của nhóm ngoài khúc 9–15. Trong khúc, mình thay phần gối 9 bằng các hộp đã đối chiếu trên ảnh và PCD của Khanh. CVAT hiển thị tổng cộng 241 Shape và 17 Track trên 25 frame, tương ứng 337 lượt hộp. Chỉ 97 lượt trong khúc STT 3 cần có ID.

Sau khi duyệt frame 9–15 với **Color by Instance** và xuất **Backup Task**, mình đối chiếu lại đủ 97/97 lượt theo frame, lớp, tâm, góc, kích thước, ID và thuộc tính. Không có ID trùng trong cùng frame. Khi thử gán ID 25 cho cả hai người ở xa trên bản sao trong bộ nhớ, công cụ ghép phát hiện lỗi trùng ID. Mỗi Track giữ nguyên kích thước và có keyframe tại từng frame hiện diện. Có 2 mốc Outside ở frame 13, 3 ở frame 14 và 12 ở frame 16. Mốc 16 chỉ giới hạn khúc cá nhân. Những vật còn hiện ở khúc Điệp tiếp tục dùng cùng ID. Hai bản P2 lưu nguyên cùng một `annotations.json` của lần xuất đầu.

Điểm quan trọng nhất khi nối Track là xác định đúng vật qua ảnh liên tiếp. Chỉ so tâm gần nhất sẽ bỏ sót Cyclist ở frame 9, còn đếm mọi mục trong thanh Objects sẽ tính cả mốc Outside. Phần cần kiểm tiếp ở cấp nhóm là đối chiếu [sổ ID](../../SO_ID.csv) với `nop_bai/p2/nhom.json` sau khi các chủ khúc hoàn tất phần P2.
