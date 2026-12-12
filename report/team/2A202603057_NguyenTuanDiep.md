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

- **Hiệu chỉnh (frame 0 và 12):** Đối chiếu kỹ `GUIDELINE.md` về phạm vi gán (vật thấy trên ảnh 2D, `≤ 40 m`, `≥ 10 điểm LiDAR`, bỏ xe đạp dựng không người và hình trên quảng cáo), đồng thời tổng hợp các điểm cần nhóm chốt vào `QUYET_DINH.md`.
- **Phase 1 (cuboid khúc `15–24`):** Tự gán tay toàn bộ trên CVAT 2.81.0 (`source = manual`), gồm 67 cuboid trải trên 10 frame từ 15 đến 24 (18 Car, 10 Van, 39 Pedestrian), điền đủ `occlusion`, `truncated`, `uncertain` và để trống `gid`. Các hộp được căn bám theo độ dốc mặt đường thực tế của chuỗi điểm từ `z ≈ -1.02 m` (frame 15) lên `z ≈ +0.55 m` (frame 24). Trước khi lưu bản gốc `nop_bai/p1/goc/4.json`, mình đã tự rà lại và sửa sớm lỗi đầu xe `Car` bị lật 180° ở frame 24 cùng thuộc tính `truncated = có` cho người đi bộ sát mép phải ở frame 15.
- **Kiểm chéo khúc STT 1 (`0–4`), quản lý `KIEM_CHEO.md` & rà hướng/kích thước:** Đã rà soát các bản Phase 1 của nhóm và chạy `tools/ghep.py`, ghi nhận 67 dòng bất đồng ban đầu (sau đó là 68 dòng khi STT 3 thêm 2 hộp F14–15) trong `khac_biet_p1.csv`. Mình đã tổng hợp đầy đủ cả lỗi kiểm chéo `4 → 1`, lỗi 3 frame gối và phản hồi 6 góp ý `3 → 4` từ STT 3 vào `KIEM_CHEO.md`.
- **Phase 2 (tracking, `gid` khúc `15–24` & tổng hợp `group_report.md`):** Tiếp thu kết quả kiểm chéo `3 → 4` của STT 3 về hệ tọa độ cố định, mình đã bổ sung đủ 8 frame F17–24 cho xe đỏ-trắng (`gid=14`), bổ sung thêm 2 Track người đi bộ xa bên phải (`gid=25, 26`) từ F15–24, chuyển đoạn bị che F17–20 của xe sẫm (`gid=20`) sang cờ `Occluded (Q)` thay cho `Outside`, và điền đủ 13 `gid` (`10, 12, 14, 15, 16, 17, 18, 20, 21, 22, 25, 26, 27`) cho toàn bộ 99 lượt khối trong khúc `15–24` (100% `manual`, 0 lỗi thiếu/trùng/sai `gid`, khớp đủ 12/12 vật và 12/12 `gid` tại frame gối 15 với `nop_bai/p2/3.json`). Đồng thời đã bàn giao thông tin cập nhật `frame_cuoi = 24` cho `gid=14, 25, 26` về STT 3 và cập nhật `report/team/group_report.md`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md`, `report/team/group_report.md`, `QUYET_DINH.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- Bài học lớn nhất ở bài lab này là kiểm tra kỹ hệ tọa độ trước khi áp ngưỡng khoảng cách: vì LiDAR dùng hệ cố định nên ở các frame cuối xe ghi hình đã tiến lên thêm 12–20 m. Nhờ vòng kiểm chéo với STT 3, mình kịp phát hiện và bổ sung lại 8 frame của xe đỏ-trắng (`gid=14`) và hai người đi bộ xa (`gid=25, 26`) ở Phase 2 thay vì cắt sớm ở frame 16.
- Ở Phase 2, việc nối Track bằng cờ `Occluded (Q)` cho xe bị che hẳn ở frame 17–20 (`gid=20`) và chạy kiểm tra lại `gid` trước khi niêm phong `nop_bai/p2/goc/4.json` giúp bắt kịp lỗi quên điền `gid=27` cho chiếc xe mới ở frame 18, đảm bảo khớp 100% ID tại chỗ nối với STT 3.
