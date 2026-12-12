# Báo cáo cá nhân — HoTrungKien-2A202603090

## 1. Thông tin thành viên

- **Họ tên:** Hồ Trung Kiên
- **MSSV:** `2A202603090`
- **GitHub / Email:** `@TrungKien0905` (`TrungKien0905@users.noreply.github.com`)
- **STT trong nhóm (khớp `<số>.json`):** `2` (`2.json`)
- **Khúc phụ trách (frame):** `4–9` (frame gối đầu vào: frame `4` với STT 1; frame gối đầu ra: frame `9` với STT 3)
- **Vai trò trong nhóm:** Giữ guideline (`QUYET_DINH.md`)

## 2. Phần việc phụ trách

- Giữ và cập nhật `QUYET_DINH.md`: ghi chép đầy đủ các ca khó, bất đồng và quy ước chốt từ buổi hiệu chỉnh frame 0 & 12 cũng như trong suốt Phase 1 và Phase 2.
- Gán cuboid (Phase 1) và gộp Track + điền `gid` (Phase 2) cho khúc frame `4–9`.
- Kiểm chéo khúc của STT 3 (Vũ Duy Khanh, frame `9–15`) và phối hợp xử lý bất đồng tại hai frame gối `4` (với STT 1) và `9` (với STT 3).
- Ở Phase 2: nhận `gid` tại frame `4` từ STT 1, cấp `gid` mới liên tiếp cho vật mới xuất hiện trong frame `5–9`, bàn giao danh sách `gid` frame `9` cho STT 3.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12) & cập nhật `QUYET_DINH.md`:** Gán độc lập frame 0 và 12 để hiệu chỉnh với nhóm, sau đó tổng hợp và chốt 8 quy ước cho cả hai phase vào `QUYET_DINH.md`: bỏ 5 vật sau lưng xe (`x < 0`) không hiện trên ảnh 2D; đo ngưỡng 40 m theo vị trí ego vehicle từng frame; thống nhất nhãn `Van` cho xe đỏ-trắng (`gid 14`) và xe xanh (`gid 15`), nhãn `Cyclist` cho người đang đạp xe (`gid 13`); chuẩn hóa kích thước/hướng `Pedestrian` (gần `0.6 × 0.6 × 1.75 m`, hướng theo vector chuyển động); xử lý vật che khuất (`gid 10`, `gid 20`) và phân biệt cờ `Occluded (Q)` với thuộc tính `occlusion = 0/1/2`; quy chuẩn xuất `Shape` P1, giữ nguyên `goc/` và dùng dãy `gid` `1–27` ở P2.
- **Phase 1 (cuboid khúc `4–9`):** Gán tay trên CVAT và nộp bản gốc `nop_bai/p1/goc/2.json` cùng `nop_bai/p1/2.json` (136 `Shape`, 22 khối/frame trên 6 frame `4–9`, trống `gid`, push với email Git noreply `TrungKien0905@users.noreply.github.com`). Tiếp nhận phản hồi QC trong `KIEM_CHEO.md` (5 vật `x < 0`, khác lớp `Car/Van` ở `gid 14, 15`, chiều dài `gid 14` đang `8.55 m`, và lỗi lặp tọa độ ở frame `6–9` khi dùng `Propagate`) để chỉnh sửa lại trên CVAT và ghi đè `nop_bai/p1/2.json` (giữ nguyên `goc/2.json`).
- **Kiểm chéo khúc STT 3 (`9–15`) & sửa lỗi:** Kiểm chéo `nop_bai/p1/3.json` (112 `Shape`) và `nop_bai/p2/3.json` (17 Track + 1 `Shape` đơn), bổ sung 3 dòng nhận xét `2 → 3` vào `KIEM_CHEO.md`: lưu ý `source = "auto"`, xác minh ngưỡng 40 m theo vị trí xe cho `gid 23–26` (còn 36,7–39,8 m thực tế), thống nhất nối `gid 10` bị che ở frame 9 qua P2, và nhắc STT 3 rà lại cờ `Occluded (Q)` ở các frame còn `occlusion = 1/2`.
- **Phase 2 (tracking & `gid` khúc `4–9`):** Đối chiếu bảng bàn giao frame `9` và dãy `gid` `1–27` trong `SO_ID.csv` (các vật đi qua khúc `4–9` gồm `gid 5–18, 20–23`); chuẩn bị hoàn tất gộp Track (`M`), điền `gid` trên CVAT cho task `P2` và xuất `nop_bai/p2/2.json`, `nop_bai/p2/goc/2.json` ngay sau khi chốt bản sửa Phase 1.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json` *(đã nộp)*, `nop_bai/p2/goc/2.json` *(đang chờ hoàn tất trên CVAT sau khi chốt sửa P1)*
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json` *(đang chờ hoàn tất trên CVAT)*
- Ghi nhận khác: `QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- Khi dùng `Propagate` (`Ctrl+B`) để tăng tốc gán cuboid liên tiếp trong Phase 1, bắt buộc phải kiểm tra và kéo lại vị trí khối khớp với point cloud ở từng frame `6–9` để tránh kẹt hoặc lặp tọa độ sang frame gối `9`.
- Luôn đối chiếu ảnh camera 2D để loại bỏ các cụm điểm phía sau lưng xe (`x < 0`) trước khi lưu bản gốc vào `nop_bai/p1/goc/2.json`.
- Việc chốt sớm quy ước cho các lớp dễ nhầm (`Van`/`Car`/`Cyclist`) và thống nhất ý nghĩa `Occluded (Q)` vs `occlusion` ngay trong `QUYET_DINH.md` giúp giảm đáng kể bất đồng tại các frame gối `4`, `9` khi ghép sang Phase 2.
