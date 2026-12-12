# Báo cáo cá nhân — NguyenTuanDiep-2A202603057

## 1. Thông tin thành viên

- **Họ tên:** Nguyễn Tuấn Điệp
- **MSSV:** `2A202603057`
- **GitHub / Email:** `@diepnguyentuan` (`diepnguyentuan@users.noreply.github.com`)
- **STT trong nhóm (khớp `<số>.json`):** `4` (`4.json`)
- **Khúc phụ trách (frame):** `15–24` (frame gối đầu vào: frame `15` với STT 3)
- **Vai trò trong nhóm:** QC (kiêm viết báo cáo nhóm & kiểm hướng/kích thước)

## 2. Phần việc phụ trách

- Quản lý biên bản kiểm chéo `KIEM_CHEO.md`: tổng hợp lỗi và theo dõi trạng thái sửa của cả vòng tròn kiểm chéo (`1→2`, `2→3`, `3→4`, `4→1`) cho Phase 1 và Phase 2.
- Kiêm kiểm hướng & kích thước: rà lệch kích thước (> 15%) và hướng (> 15°) tại các frame gối (`4`, `9`, `15`) và trong `khac_biet_p1.csv`, `khac_biet_p2.csv`.
- Kiêm viết báo cáo nhóm `report/team/group_report.md`: ghi số liệu bất đồng trước/sau xử lý, tóm tắt buổi hiệu chỉnh, 3 ca khó nhất và đề xuất bổ sung guideline.
- Gán cuboid (Phase 1) và gộp Track + điền `gid` (Phase 2) cho khúc frame `15–24`.
- Kiểm chéo khúc của STT 1 (Nguyễn Văn Bảo, frame `0–4`) và phối hợp xử lý bất đồng tại frame gối `15` với STT 3.
- Ở Phase 2: nhận `gid` tại frame `15` từ STT 3, cấp `gid` mới liên tiếp cho vật mới ở frame `16–24`, báo `gid` mới và `frame_cuoi` về STT 3 để hoàn thiện `SO_ID.csv`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Đối chiếu kỹ `GUIDELINE.md` để thống nhất phạm vi gán (chỉ gán vật thấy trên ảnh 2D, `≤ 40 m`, `≥ 10 điểm LiDAR`, bỏ xe đạp dựng không người và hình người trên biển quảng cáo), đồng thời tổng hợp 4 điểm cần chốt chung cho nhóm.
- **Phase 1 (cuboid khúc `15–24`):** Tự gán tay toàn bộ trên CVAT 2.81.0 (`source = manual`), gồm 67 cuboid trải trên 10 frame từ 15 đến 24 (18 Car, 10 Van, 39 Pedestrian), điền đủ `occlusion`, `truncated`, `uncertain` và để trống `gid`. Các hộp được căn bám theo độ dốc mặt đường thực tế của chuỗi điểm từ `z ≈ -1.02 m` (frame 15) lên `z ≈ +0.55 m` (frame 24). Trước khi lưu bản gốc `nop_bai/p1/goc/4.json`, mình đã tự rà lại và sửa sớm 3 lỗi: chỉnh lại đầu chiếc Car ở `(39.0, 6.6)` bị lật 180° ở frame 24, cắt `Outside` cho xe buýt ở frame 17 khi vượt quá `40 m`, và đổi `truncated = có` cho người đi bộ sát mép phải ảnh ở frame 15.
- **Kiểm chéo khúc STT 1 (`0–4`), quản lý `KIEM_CHEO.md` & rà hướng/kích thước:** Đã rà soát bản Phase 1 của STT 1 cùng hai bản còn lại và chạy thử `tools/ghep.py`, thu được 67 dòng bất đồng ban đầu trong `khac_biet_p1.csv` (`1-2`: 25 dòng, `2-3`: 30 dòng, `3-4`: 12 dòng). Mình đã ghi chi tiết các lỗi cụ thể vào `KIEM_CHEO.md` (vật `x < 0`, vật `> 40 m`, lệch hướng >15°, lệch kích thước >15° và lưu ý phần `source: "auto"` ở `3.json`) để cả nhóm cùng sửa.
- **Phase 2 (tracking, `gid` khúc `15–24` & tổng hợp `group_report.md`):** Đã dựng sẵn khung Track xuyên suốt cho 11 vật trong khúc `15–24` và điền trước phần số liệu Phase 1 trong `report/team/group_report.md`. Hiện mình đang chờ nhóm sửa xong vòng kiểm chéo Phase 1, chốt commit `Phase 1` và nhận danh sách `gid` frame 15 từ STT 3 để hoàn tất Phase 2.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json` *(đã lưu bản gốc)*, `nop_bai/p2/goc/4.json` *(chờ Phase 2)*
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json` *(chờ Phase 2)*
- Ghi nhận khác: `KIEM_CHEO.md`, `report/team/group_report.md`, `QUYET_DINH.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- Lúc gán tay trên 10 frame liên tiếp rất dễ bị sót những lỗi nhỏ như một hộp bị quay ngược đầu ở frame cuối hoặc quên dừng gán khi xe đi quá mốc `40 m`. Nhờ rà lại tọa độ, khoảng cách và góc quay trước khi chép vào `goc/4.json`, mình phát hiện và sửa kịp ngay từ bản đầu.
- Ở frame gối 15 hiện vẫn còn lệch hướng ở 3 người đi bộ trên vỉa hè phải và lệch kích thước một vài vật so với bản của STT 3. Vòng tới mình sẽ trao đổi trực tiếp với STT 3 để thống nhất kích thước và hướng trước khi sang Phase 2 nối Track, giúp chỗ nối mượt và không bị nhảy ID.
