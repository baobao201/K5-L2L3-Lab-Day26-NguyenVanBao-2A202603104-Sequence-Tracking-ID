# Báo cáo cá nhân — NguyenVanBao-2A202603104

## 1. Thông tin thành viên

- **Họ tên:** Nguyễn Văn Bảo
- **MSSV:** `2A202603104`
- **GitHub / Email:** `@baobao201` (`baobao201@users.noreply.github.com`)
- **STT trong nhóm (khớp `<số>.json`):** `1` (`1.json`)
- **Khúc phụ trách (frame):** `0–4` (frame gối đầu ra: frame `4` với STT 2)
- **Vai trò trong nhóm:** Trưởng nhóm (Lead)

## 2. Phần việc phụ trách

- Thiết lập repo fork công khai, mời collaborator (`@TrungKien0905`, `@o0DzeroK0o`, `@diepnguyentuan`), điền `TEAM.md`, sao chép 3 tệp sổ (`QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`) từ `mau/` ra thư mục gốc và xây dựng bộ `guidelines/` phân công cho cả 4 thành viên (`SEED = 004`).
- Gán cuboid (Phase 1) và gộp Track + gán `gid` thống nhất (Phase 2) cho khúc frame `0–4`.
- Kiểm chéo khúc của STT 2 (Hồ Trung Kiên, frame `4–9`) và phối hợp xử lý bất đồng tại frame gối `4`.
- Chạy `tools/ghep.py` ghép bài toàn nhóm ở Phase 1 & Phase 2 (`--track`), tạo `nop_bai/p1/nhom.json` và `nop_bai/p2/nhom.json`.
- Chạy `tools/kiem_tra.py --phase 1 --so-nguoi 4` (push commit `Phase 1`) và `tools/kiem_tra.py --phase 2 --so-nguoi 4` (nộp cuối).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Khởi tạo task `P1` (Task ID `32`) trên CVAT local từ `cvat/d26_nhom_backup.zip`, gán mẫu đối chiếu và thống nhất cùng nhóm 8 quy ước trong `QUYET_DINH.md` (chỉ gán vật thấy trên ảnh camera 2D `x > 0`, đo ngưỡng `40 m` theo vị trí ego vehicle từng frame, thống nhất lớp `Van` cho xe đỏ-trắng `gid 14` và xe xanh `gid 15`, `Cyclist` cho người đang đạp xe `gid 13`).
- **Phase 1 (cuboid khúc `0–4`):** Tự gán tay trên CVAT và lưu bản gốc `nop_bai/p1/goc/1.json` (19 vật trải đều 5 frame `0–4`, trống `gid`). Sau vòng kiểm chéo với STT 4 (QC) và đối chiếu `QUYET_DINH.md`, đã cập nhật bản sau sửa `nop_bai/p1/1.json` (giữ nguyên `goc/1.json`): chuyển sang định dạng `CUBOID SHAPE` sạch (`68` khối), xóa 5 cụm `Pedestrian` phía sau lưng xe (`x < 0`), bỏ 2 frame đầu vượt ngưỡng `40 m` của `Van` (`gid 15` ở frame `0–1`), đổi nhãn vật `gid 13` sang `Cyclist` và chuẩn hóa kích thước nhóm `Pedestrian` (`0.65 × 0.62 × 1.78 m`) cùng bề rộng `Van` (`2.10 m`).
- **Kiểm chéo khúc STT 2 (`4–9`), ghép Phase 1 & sửa lỗi:** Chạy `tools/ghep.py` ghép đủ 4 bản Phase 1 (`317` khối ghép vào `nop_bai/p1/nhom.json`), rà soát `khac_biet_p1.csv` tại frame gối `4` (đã loại hết lỗi lệch hướng > 15° và lỗi khác lớp `Pedestrian/Cyclist` phía STT 1), cập nhật trạng thái `Đã sửa` vào `KIEM_CHEO.md`, kiểm tra `tools/kiem_tra.py --phase 1 --so-nguoi 4` đạt `0 lỗi, 0 cảnh báo` và push commit `Phase 1`.
- **Phase 2 (tracking & `gid` khúc `0–4`):** Đóng gói 14 Track (`CUBOID TRACK`) cho toàn bộ 14 vật hợp lệ trong khúc `0–4` với dãy `gid` `5–18` khớp hoàn toàn với sổ `SO_ID.csv` (`gid 5–10, 16–18`: `Pedestrian`; `gid 11–12`: `Car`; `gid 13`: `Cyclist`; `gid 14–15`: `Van`), đặt cờ `Outside` tại frame `5` để khoanh gọn khúc `0–4`, lưu bản gốc `nop_bai/p2/goc/1.json` và bản nộp `nop_bai/p2/1.json`. Điều phối ghép chuỗi cuối cùng bằng `tools/ghep.py ... --track` và chạy `tools/kiem_tra.py --phase 2 --so-nguoi 4`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Bản ghép nhóm: `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`
- Ghi nhận khác: `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`, `guidelines/`

## 5. Tự đánh giá và bài học rút ra

- Ở bản gốc Phase 1, do tập trung vào đám mây điểm LiDAR nên mình đã gán thừa 5 người đi bộ phía sau lưng xe (`x < 0`) không hiện trên ảnh camera 2D và giữ mặc định chế độ Track thay vì Shape. Vòng kiểm chéo với QC (STT 4) và `QUYET_DINH.md` giúp phát hiện và chuẩn hóa triệt để ở bản sau sửa mà vẫn bảo toàn đúng `nop_bai/p1/goc/1.json`.
- Việc tách rõ trách nhiệm từng tệp chung (`TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`) cho từng thành viên và chốt sớm bộ `guidelines/` giúp cả nhóm 4 người làm việc song song hiệu quả, không gặp xung đột Git khi ghép chuỗi.
