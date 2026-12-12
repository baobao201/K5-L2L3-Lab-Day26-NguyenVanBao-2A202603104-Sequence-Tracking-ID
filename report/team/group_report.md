# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- **Tên nhóm:** Nhóm Nguyễn Văn Bảo (K5 · L2L3 · Day 26)
- **Số thành viên:** 4
- **SEED chuẩn nhóm:** `004`
- **Thành viên, MSSV, khúc frame và vai trò:** xem [TEAM.md](../../TEAM.md)
  - **STT 1:** Nguyễn Văn Bảo (`2A202603104`, `@baobao201`) — Khúc `0–4` — Trưởng nhóm (Lead)
  - **STT 2:** Hồ Trung Kiên (`2A202603090`, `@TrungKien0905`) — Khúc `4–9` — Giữ guideline (`QUYET_DINH.md`)
  - **STT 3:** Vũ Duy Khanh (`2A202603142`, `@o0DzeroK0o`) — Khúc `9–15` — Giữ sổ ID (`SO_ID.csv`)
  - **STT 4:** Nguyễn Tuấn Điệp (`2A202603057`, `@diepnguyentuan`) — Khúc `15–24` — QC (kiêm viết báo cáo nhóm & kiểm hướng/kích thước, `KIEM_CHEO.md`)

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm 4 người chia chuỗi 25 frame thành 4 khúc gối nhau 1 frame (`0–4`, `4–9`, `9–15`, `15–24`). Mỗi thành viên giữ nguyên bản gốc trước kiểm chéo tại `nop_bai/p1/goc/1..4.json` và `nop_bai/p2/goc/1..4.json` để phục vụ chấm điểm cá nhân.

Sau vòng hiệu chỉnh và kiểm chéo Phase 1, STT 2 đã tổng hợp đầy đủ **8 quy ước thống nhất** trong [QUYET_DINH.md](../../QUYET_DINH.md), tập trung vào các điểm chính:
1. Chỉ gán vật nhìn thấy trong ảnh camera 2D (`x > 0`), xóa 5 cụm `Pedestrian` sau lưng xe (`gid` giữ chỗ `1–4, 19`).
2. Đo ngưỡng `40 m` theo vị trí xe ghi hình tại từng frame trong hệ tọa độ cố định (và đủ `≥ 10 điểm LiDAR` trên thân), nhờ đó bỏ đúng `Van` vượt `40 m` ở F0–1 và giữ lại đúng xe đỏ-trắng (`gid=14`) cùng hai người đi bộ xa (`gid=25, 26`) ở khúc 15–24.
3. Thống nhất lớp `Van` cho xe đỏ-trắng (`gid=14`) và xe xanh ngược chiều (`gid=15`), `Cyclist` cho người đang đạp xe (`gid=13`), bỏ qua xe đạp dựng không người.
4. Căn kích thước `Pedestrian` gần mức tham khảo (`0.6 × 0.6 × 1.75 m`), xác định hướng mũi theo chiều di chuyển; ở Phase 2 giữ thống nhất dãy `gid 1–27` theo `SO_ID.csv` và chỉ bật cờ `Occluded (Q)` cho các frame bị che hoàn toàn (như `gid=10` ở F9 và `gid=20` ở F17–20).

## 3. Số liệu bất đồng trước và sau xử lý

Ở Phase 1, lần ghép đầu tiên của 4 bản gốc bằng `tools/ghep.py` cho ra 342 khối ghép và 67 dòng bất đồng trong `khac_biet_p1.csv` (`1-2`: 25, `2-3`: 30, `3-4`: 12). Sau khi STT 1 sửa xong `p1/1.json` (xóa 5 vật sau xe, chuyển sang `Shape`, chỉnh kích thước và lớp `Cyclist`) và STT 3 bổ sung 2 hộp ở F14–15, bản chốt commit `Phase 1` (`nop_bai/p1/nhom.json`) có **317 khối ghép** và giảm còn **63 dòng** (`1-2`: 20, `2-3`: 30, `3-4`: 13). Ở Phase 2, hiện STT 1, STT 3 và STT 4 đã nộp đủ `p2/{1,3,4}.json` (riêng cặp `3-4` tại frame gối 15 đã khớp 12/12 vật và 12/12 `gid`, 0 lỗi thiếu/trùng/sai `gid`); số liệu ghép cuối `khac_biet_p2.csv` sẽ chốt ngay sau khi STT 2 nộp `p2/2.json` và STT 1 chạy `tools/ghep.py --track`.

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 67 | 63 (tại mốc chốt `Phase 1`) | Chỉ 1 người gán (34–35 dòng) và lệch kích thước quá 15% (24 dòng) |
| Phase 2 (`khac_biet_p2.csv`) | Chờ `p2/2.json` để ghép đủ 4 tệp (cặp 3–4 đã 0 lỗi `gid`, còn 12 dòng kích thước/hướng) | Chờ ghép `nop_bai/p2/nhom.json` | Lệch kích thước/hướng tại chỗ nối (chờ chốt sau khi đủ 4 tệp) |

## 4. Ba ca khó nhất

1. **Xe buýt đỏ-trắng chạy giữa đường (`gid=14`, frame 0–24):** Vì đề bài không có lớp `Bus` nên ban đầu bị lệch nhãn (`Car` ở STT 2 vs `Van` ở STT 1, 3, 4) và lệch chiều dài (`5.80 m` vs `7.66 m` vs `8.55 m`). Ngoài ra do hệ tọa độ LiDAR cố định nên ban đầu STT 4 tưởng xe vượt 40 m từ frame 17; sau khi đối chiếu vị trí xe ghi hình (`x ≈ 13,8–19,8 m`), khoảng cách thực chỉ còn `23–25 m` tới mặt sau nên nhóm chốt nhãn `Van` trong `QUYET_DINH.md` mục 3 và STT 4 bổ sung đủ đến frame 24 ở Phase 2.
2. **Nhóm `Pedestrian` phía sau lưng xe (`x < 0`) và hai người đi xa bên phải (`gid=25, 26`, frame 14–24):** STT 1 và STT 2 ban đầu gán 5 cụm phía sau xe không hiện trên ảnh 2D (đã chốt bỏ ở `QUYET_DINH.md` mục 1 và STT 1 đã xóa sạch ở `p1/1.json`, `p2/1.json`). Ngược lại, hai người ở `(50,1; -6,1)` và `(50,3; -6,8)` tính theo vị trí xe ghi hình ở frame 15 chỉ cách `~38,4–38,7 m` nên đã được bổ sung xuyên suốt đến frame 24.
3. **Xe con màu đen đỗ khuất phía sau chiếc Mercedes bên lề trái (`gid=20`, frame 4–24) và người đi bộ bị che ở frame 9 (`gid=10`):** Ở frame 15–16 xe `gid=20` chỉ lộ phần đầu (`occlusion = 2`), sang frame 17–20 bị che khuất hẳn rồi tới frame 21–24 mới lộ ra lại; tương tự `gid=10` chỉ còn 3 điểm ở frame 9. Theo `QUYET_DINH.md` mục 7, ở Phase 2 cả hai đều được nối chung một Track, giữ nguyên `gid` và bật cờ `Occluded (Q)` cho đúng các frame bị che hẳn để không bị đứt ID.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp:
- [2A202603104_NguyenVanBao.md](2A202603104_NguyenVanBao.md)
- [2A202603090_HoTrungKien.md](2A202603090_HoTrungKien.md)
- [2A202603142_VuDuyKhanh.md](2A202603142_VuDuyKhanh.md)
- [2A202603057_NguyenTuanDiep.md](2A202603057_NguyenTuanDiep.md)

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Nên ghi chú sớm ngay đầu buổi rằng tọa độ đám mây điểm nằm trong hệ cố định (xe ghi hình di chuyển theo trục `+X`), để khi kiểm tra ngưỡng `40 m` mọi người đo từ vị trí xe tại frame đang xem thay vì đo từ gốc tọa độ frame 0.
- Ngay lúc hiệu chỉnh frame 0 và frame 12, nhóm nên chốt trước cách đặt lớp cho các xe nằm giữa ranh giới nhãn (như xe buýt nhỏ/trung `gid=14`) và kiểm tra nhanh vùng nhìn ảnh 2D (`x > 0`), cờ `Occluded (Q)` cùng hướng mũi khối trước khi xuất tệp.
