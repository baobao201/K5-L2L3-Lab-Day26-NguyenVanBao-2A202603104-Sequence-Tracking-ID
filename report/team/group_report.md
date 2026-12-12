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

*(Bản cập nhật sau lần ghép Phase 1 đầu tiên; phần chốt cuối sẽ bổ sung thêm sau khi STT 2 cập nhật đầy đủ `QUYET_DINH.md` và cả nhóm hoàn tất vòng sửa kiểm chéo.)*

Nhóm mình có 4 người nên chia chuỗi 25 frame thành 4 khúc gối nhau 1 frame (`0–4`, `4–9`, `9–15`, `15–24`). Mỗi bạn sau khi gán xong bản đầu tiên đều giữ nguyên một bản gốc trong `nop_bai/p1/goc/1..4.json` trước khi sửa theo kiểm chéo.

Sau khi chạy ghép thử lần đầu bằng `tools/ghep.py`, nhóm rút ra 4 điểm cần thống nhất rõ với nhau trong `QUYET_DINH.md` để giảm lệch giữa các khúc:
1. Chỉ gán những vật nhìn thấy được trên ảnh camera 2D (`x > 0`), bỏ các cụm người đi bộ ở phía sau lưng xe (`x < 0`).
2. Giữ chặt ngưỡng khoảng cách tối đa `40 m`: chiếc xe buýt trắng-đỏ và mấy bóng người đi bộ phía xa vượt quá `40 m` thì dừng gán.
3. Thống nhất chung một nhãn (`Van` hoặc `Truck`) cho chiếc xe buýt cỡ vừa chạy giữa đường ở vùng `(25..39, 0.3)` vì bộ nhãn của bài không có lớp `Bus`.
4. Căn kích thước `Pedestrian` gần mức tham khảo (`0.6 × 0.6 × 1.75 m`) và thống nhất hướng đi dọc vỉa hè tại 3 frame gối `4`, `9`, `15` để không bị báo lệch quá 15% hay quá 15°.

## 3. Số liệu bất đồng trước và sau xử lý

Lần ghép Phase 1 đầu tiên bằng `tools/ghep.py` cho ra 342 khối ghép và 67 dòng cần xem trong `khac_biet_p1.csv` (trong đó cặp `1-2` có 25 dòng, cặp `2-3` có 30 dòng, cặp `3-4` có 12 dòng). Số liệu sau khi nhóm sửa xong Phase 1 và phần Phase 2 sẽ được điền tiếp ngay khi có kết quả chạy thật.

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 67 | Chờ sau vòng sửa Phase 1 | Chỉ 1 người gán (34 dòng) và lệch kích thước quá 15% (24 dòng) |
| Phase 2 (`khac_biet_p2.csv`) | Chờ Phase 2 | Chờ Phase 2 | Chờ Phase 2 |

## 4. Ba ca khó nhất

*(Tổng hợp từ lần rà QC Phase 1; sẽ bổ sung thêm `gid` và phương án chốt cuối của nhóm ở bước nộp cuối.)*

1. **Xe buýt trắng-đỏ chạy giữa đường (frame 0–16, ở frame 15 nằm quanh tọa độ `(38.3..39.1, 0.3)`):** Vì đề bài chỉ có `Car`, `Van`, `Truck` mà không có `Bus`, nên giữa các bạn bị lệch nhau cả nhãn (`Car` ở STT 2 vs `Van` ở STT 1, 3, 4) lẫn chiều dài hộp (`5.80 m`, `7.66 m`, `8.55 m`). Ngoài ra xe này tiến sát mốc `40 m` đúng khúc chuyển giao frame 16–17 nên cần thống nhất rõ frame nào dừng gán.
2. **Người đi bộ phía sau lưng xe (`x < 0`) và người ở quá xa (`> 40 m`) trong frame 0–15:** STT 1 và STT 2 có gán thêm các cụm điểm LiDAR phía sau xe dù không hiện trên ảnh 2D, còn STT 3 và STT 4 thì bỏ theo vùng nhìn camera. Riêng ở đoạn frame 9–15, STT 3 còn gán một số bóng người ở khoảng `46–51 m` vượt ngưỡng `40 m`.
3. **Xe con màu đen đỗ khuất phía sau chiếc Mercedes đen bên lề trái (frame 15–24, tọa độ `(31.5, 6.8)`):** Ở frame 15–16 xe chỉ lộ phần đầu (`occlusion = 2`), sang frame 17–20 bị che khuất hẳn rồi tới frame 21–24 mới lộ ra lại. Khi vẽ ở Phase 1 phải giữ nguyên kích thước thật thay vì thu nhỏ hộp theo phần đầu lộ ra, và sang Phase 2 cần nối chung một Track kèm bật `Occluded (Q)` ở các frame bị che.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp:
- [2A202603104_NguyenVanBao.md](2A202603104_NguyenVanBao.md)
- [2A202603090_HoTrungKien.md](2A202603090_HoTrungKien.md)
- [2A202603142_VuDuyKhanh.md](2A202603142_VuDuyKhanh.md)
- [2A202603057_NguyenTuanDiep.md](2A202603057_NguyenTuanDiep.md)

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Ngay lúc hiệu chỉnh frame 0 và frame 12, nhóm nên chốt trước cách gán các loại xe nằm giữa ranh giới các lớp (như xe buýt nhỏ/trung) và ghi ngay vào `QUYET_DINH.md` để 4 người đỡ bị lệch nhãn từ đầu.
- Trước khi xuất `annotations.json` đẩy lên repo, mỗi bạn nên tự rà nhanh 3 việc: đảm bảo mọi vật đều thấy trên ảnh 2D (`x > 0`), kiểm tra khoảng cách `≤ 40 m` và tua lại khúc của mình xem có hộp nào bị quay ngược đầu ở frame cuối không.
