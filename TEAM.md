# Team

## Thông tin nhóm

- **Tên nhóm:** Nhóm Nguyễn Văn Bảo (4 thành viên)
- **Lớp / Level:** K5 · L2L3 · Day 26
- **Repo nhóm:** `K5-L2L3-Lab-Day26-NguyenVanBao-2A202603104-Sequence-Tracking-ID` (`https://github.com/baobao201/K5-L2L3-Lab-Day26-NguyenVanBao-2A202603104-Sequence-Tracking-ID`)
- **SEED chuẩn nhóm (nếu có bước setup cần seed):** `004` *(Lưu ý: `tools/ghep.py` và `tools/kiem_tra.py` của Day 26 không nhận tham số `--seed`, ghi nhận `SEED = 004` làm quy ước chung của nhóm).*

## Thành viên

Số thứ tự (`STT`) trong bảng này khớp với tên tệp cá nhân `1.json`, `2.json`, `3.json`, `4.json` và khúc frame nhóm 4 theo [PHOI_HOP.md](PHOI_HOP.md).

| STT | Họ tên | MSSV | GitHub / Email (noreply) | Khúc (frame) | Frame gối | Kiểm chéo khúc của | Vai trò |
| --: | ------ | ---- | ------------------------ | ------------ | --------- | ------------------ | ------- |
|   1 | Nguyễn Văn Bảo | 2A202603104 | `@baobao201` (`baobao201@users.noreply.github.com`) | 0–4 | Frame `4` (với STT 2) | STT 2 (`4–9`) | **Trưởng nhóm (Lead):** quản lý repo & `TEAM.md`, chạy `tools/ghep.py` & `tools/kiem_tra.py`, chốt commit `Phase 1` & nộp cuối, cấp `gid` đầu tiên |
|   2 | Hồ Trung Kiên | 2A202603090 | `@TrungKien0905` (`TrungKien0905@users.noreply.github.com`) | 4–9 | Frame `4` (STT 1), Frame `9` (STT 3) | STT 3 (`9–15`) | **Giữ guideline:** quản lý `QUYET_DINH.md`, ghi mọi ca khó & quy ước chốt ở hiệu chỉnh frame 0 & 12 và 2 phase |
|   3 | Vũ Duy Khanh | 2A202603142 | `@o0DzeroK0o` (`o0DzeroK0o@users.noreply.github.com`) | 9–15 | Frame `9` (STT 2), Frame `15` (STT 4) | STT 4 (`15–24`) | **Giữ sổ ID:** quản lý `SO_ID.csv`, điều phối dãy `gid` liên tiếp và đối khớp 100% với `nop_bai/p2/nhom.json` |
|   4 | Nguyễn Tuấn Điệp | 2A202603057 | `@diepnguyentuan` (`diepnguyentuan@users.noreply.github.com`) | 15–24 | Frame `15` (với STT 3) | STT 1 (`0–4`) | **QC (kiêm viết báo cáo nhóm & kiểm hướng/kích thước):** quản lý `KIEM_CHEO.md`, rà `khac_biet_p1/p2.csv`, viết `report/team/group_report.md` |

## Điều phối công việc: Song song vs Phụ thuộc

Chi tiết hướng dẫn từng bước cho từng thành viên nằm trong thư mục [`guidelines/`](guidelines/README.md).

| Giai đoạn | Việc làm **SONG SONG** (cả 4 người làm cùng lúc) | Việc **PHỤ THUỘC** (phải đợi người khác) |
| --- | --- | --- |
| **CP1 (0–20p)** | Bật Docker + CVAT `v2.81.0`, đọc `GUIDELINE.md` & `PHOI_HOP.md`; sau khi clone, cả 4 người tạo task `P1` từ `cvat/d26_nhom_backup.zip` | STT 2, 3, 4 **đợi STT 1** push khung repo ban đầu (`TEAM.md` + 3 sổ) rồi mới clone/`git pull` |
| **CP2 (20–40p)** | Cả 4 người gán độc lập **frame 0 và frame 12** trong `P1` (phút 20–30) | Họp so sánh cả 4 người (phút 30–40) → **STT 2** chốt & push `QUYET_DINH.md` → **cả nhóm đợi chốt xong mới vào Phase 1** |
| **CP3 (40–110p)** | Cả 4 người gán cuboid **Shape** khúc của mình, xuất `nop_bai/p1/<STT>.json` và giữ nguyên bản gốc `nop_bai/p1/goc/<STT>.json` | Không có (4 khúc chạy độc lập hoàn toàn) |
| **CP3 (110–130p)** | Kiểm chéo vòng tròn (`1→2`, `2→3`, `3→4`, `4→1`) và sửa bất đồng theo từng cặp frame gối (`4`, `9`, `15`) | - Mỗi người kiểm chéo **đợi chủ khúc** push `nop_bai/p1/<STT>.json`<br>- **STT 1** ghép `tools/ghep.py` **đợi đủ 4 file** `nop_bai/p1/1..4.json`<br>- Các cặp sửa lỗi **đợi `khac_biet_p1.csv`** từ STT 1<br>- **STT 1** chạy `kiem_tra.py` & push commit `Phase 1` **đợi cả 4 người** push bản sửa |
| **CP4 (140–200p)** | - Cả 4 người tự chạy `ghep.py` tạo `nhom_p1.zip` và mở task `P2`<br>- **Gộp Track (`M`) trong khúc của mình làm SONG SONG NGAY** (chưa cần đợi `gid`) | - Mở `P2` **đợi commit `Phase 1`** của STT 1<br>- **Điền `gid` chạy TUẦN TỰ 1 → 2 → 3 → 4:** STT 2 đợi `gid` frame `4` của STT 1; STT 3 đợi `gid` frame `9` của STT 2; STT 4 đợi `gid` frame `15` của STT 3 |
| **CP4 (200–225p)** | Sửa lỗi theo từng cặp/cá nhân khi có `khac_biet_p2.csv` | - **STT 1** ghép `--track` **đợi đủ 4 file** `nop_bai/p2/1..4.json`<br>- **STT 3** chốt `SO_ID.csv` **đợi `gid` mới & `frame_cuoi`** từ STT 4<br>- **STT 1** tạo `nop_bai/p2/nhom.json` **đợi sửa sạch `khac_biet_p2.csv`** |
| **CP5 (225–240p)** | Cả 4 người tự viết báo cáo cá nhân trong `report/team/` (theo dạng `MSSV_HoTen.md`); STT 4 viết `group_report.md`; **cả 4 người tự nộp link lên LMS** | **STT 1** chạy `kiem_tra.py --phase 2 --so-nguoi 4` & push cuối **đợi đủ 4 báo cáo cá nhân, `group_report.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`** |

## Cá nhân

Mỗi thành viên hoàn thiện báo cáo riêng đã tạo sẵn trong `report/team/` (dạng `MSSV_HoTen.md`).

### NguyenVanBao-2A202603104

- **STT & khúc phụ trách:** STT `1` — Frame `0–4` (frame gối `4` với STT 2).
- **Vai trò & phần việc cụ thể:** Trưởng nhóm (Lead); thiết lập repo & `TEAM.md`; gán cuboid & tracking frame `0–4`; kiểm chéo khúc STT 2 (`4–9`); cấp dãy `gid` đầu tiên ở Phase 2; chạy `tools/ghep.py` và `tools/kiem_tra.py` cho cả 2 phase; chốt commit `Phase 1` và push cuối.
- **Guideline cá nhân:** [guidelines/01_NguyenVanBao_Lead.md](guidelines/01_NguyenVanBao_Lead.md)
- **Bằng chứng:** `nop_bai/p1/goc/1.json`, `nop_bai/p1/1.json`, `nop_bai/p1/nhom.json`, `nop_bai/p2/goc/1.json`, `nop_bai/p2/1.json`, `nop_bai/p2/nhom.json`, `TEAM.md`, `report/team/2A202603104_NguyenVanBao.md`.

### HoTrungKien-2A202603090

- **STT & khúc phụ trách:** STT `2` — Frame `4–9` (frame gối `4` với STT 1, frame gối `9` với STT 3).
- **Vai trò & phần việc cụ thể:** Giữ guideline; điều phối đồng thuận và ghi chép đầy đủ `QUYET_DINH.md` từ bước hiệu chỉnh frame 0 & 12 đến hết Phase 2; gán cuboid & tracking frame `4–9`; kiểm chéo khúc STT 3 (`9–15`); nhận `gid` từ STT 1 và bàn giao `gid` frame `9` cho STT 3.
- **Guideline cá nhân:** [guidelines/02_HoTrungKien_Guideline.md](guidelines/02_HoTrungKien_Guideline.md)
- **Bằng chứng:** `nop_bai/p1/goc/2.json`, `nop_bai/p1/2.json`, `nop_bai/p2/goc/2.json`, `nop_bai/p2/2.json`, `QUYET_DINH.md`, `report/team/2A202603090_HoTrungKien.md`.

### VuDuyKhanh-2A202603142

- **STT & khúc phụ trách:** STT `3` — Frame `9–15` (frame gối `9` với STT 2, frame gối `15` với STT 4).
- **Vai trò & phần việc cụ thể:** Giữ sổ ID; quản lý và cập nhật `SO_ID.csv` cho toàn bộ vật xuyên suốt 25 frame; gán cuboid & tracking frame `9–15`; kiểm chéo khúc STT 4 (`15–24`); nhận `gid` từ STT 2 và bàn giao `gid` frame `15` cho STT 4.
- **Guideline cá nhân:** [guidelines/03_VuDuyKhanh_SoID.md](guidelines/03_VuDuyKhanh_SoID.md)
- **Bằng chứng:** `nop_bai/p1/goc/3.json`, `nop_bai/p1/3.json`, `nop_bai/p2/goc/3.json`, `nop_bai/p2/3.json`, `SO_ID.csv`, `report/team/2A202603142_VuDuyKhanh.md`.

### NguyenTuanDiep-2A202603057

- **STT & khúc phụ trách:** STT `4` — Frame `15–24` (frame gối `15` với STT 3).
- **Vai trò & phần việc cụ thể:** QC (kiêm viết báo cáo nhóm & kiểm hướng/kích thước); quản lý biên bản kiểm chéo `KIEM_CHEO.md`; rà lệch kích thước/hướng trên frame gối và `khac_biet_p1/p2.csv`; gán cuboid & tracking frame `15–24`; kiểm chéo khúc STT 1 (`0–4`); nhận `gid` từ STT 3 và báo `gid` mới/`frame_cuoi` về `SO_ID.csv`; tổng hợp `report/team/group_report.md`.
- **Guideline cá nhân:** [guidelines/04_NguyenTuanDiep_QC_Report.md](guidelines/04_NguyenTuanDiep_QC_Report.md)
- **Bằng chứng:** `nop_bai/p1/goc/4.json`, `nop_bai/p1/4.json`, `nop_bai/p2/goc/4.json`, `nop_bai/p2/4.json`, `KIEM_CHEO.md`, `report/team/group_report.md`, `report/team/2A202603057_NguyenTuanDiep.md`.
