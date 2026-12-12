# Guidelines phân công & phối hợp — Day 26 (Nhóm 4 người)

Thư mục này chứa hướng dẫn chi tiết từng bước (tên task CVAT, tên tệp, lệnh cần chạy, thứ tự song song/phụ thuộc) cho từng thành viên trong nhóm.

## 1. Bảng phân công nhanh

- **Repo nhóm (public):** `https://github.com/baobao201/K5-L2L3-Lab-Day26-NguyenVanBao-2A202603104-Sequence-Tracking-ID`
- **SEED chuẩn nhóm:** `004` *(ghi nhận làm quy ước chung nếu có bước setup/reproducibility cần seed; `tools/ghep.py` và `tools/kiem_tra.py` của Day 26 không dùng tham số `--seed`)*

| STT | Thành viên | MSSV | GitHub | Khúc frame | Frame gối | Kiểm chéo | Vai trò & tệp phụ trách | Guideline riêng |
| --: | --- | --- | --- | --- | --- | --- | --- | --- |
| **1** | **Nguyễn Văn Bảo** | `2A202603104` | `@baobao201` | `0–4` | `4` (với STT 2) | STT 2 (`4–9`) | **Lead:** `TEAM.md`, `ghep.py`, `kiem_tra.py`, `nhom.json`, cấp `gid` đầu tiên | [01_NguyenVanBao_Lead.md](01_NguyenVanBao_Lead.md) |
| **2** | **Hồ Trung Kiên** | `2A202603090` | `@TrungKien0905` | `4–9` | `4` (STT 1), `9` (STT 3) | STT 3 (`9–15`) | **Giữ guideline:** `QUYET_DINH.md` | [02_HoTrungKien_Guideline.md](02_HoTrungKien_Guideline.md) |
| **3** | **Vũ Duy Khanh** | `2A202603142` | `@o0DzeroK0o` | `9–15` | `9` (STT 2), `15` (STT 4) | STT 4 (`15–24`) | **Giữ sổ ID:** `SO_ID.csv` | [03_VuDuyKhanh_SoID.md](03_VuDuyKhanh_SoID.md) |
| **4** | **Nguyễn Tuấn Điệp** | `2A202603057` | `@diepnguyentuan` | `15–24` | `15` (với STT 3) | STT 1 (`0–4`) | **QC + Báo cáo nhóm + Kiểm hướng/kích thước:** `KIEM_CHEO.md`, `report/team/group_report.md` | [04_NguyenTuanDiep_QC_Report.md](04_NguyenTuanDiep_QC_Report.md) |

---

## 2. Sơ đồ luồng công việc: Song song vs Phụ thuộc (Critical Path)

```text
[CP1: 0-20p]
  (SONG SONG) Cả 4 bật Docker + CVAT 2.81.0, đọc GUIDELINE.md & PHOI_HOP.md
  (CHẶN)      STT 1 push khung repo (TEAM.md + 3 sổ) ──► STT 2, 3, 4 clone / git pull
  (SONG SONG) Cả 4 mở cvat/d26_nhom_backup.zip ──► đổi tên task thành P1

[CP2: 20-40p]
  (SONG SONG) Cả 4 gán độc lập frame 0 & 12 trong P1 (phút 20-30)
  (ĐỒNG BỘ)   Cả 4 họp so sánh ──► STT 2 chốt & push QUYET_DINH.md (phút 30-40)
                                          │
                                          ▼ (Bắt buộc xong mới vào Phase 1)
[CP3: Phase 1 — 40-130p]
  (SONG SONG) 4 người gán Shape khúc của mình (phút 40-110):
              STT 1 (0-4) | STT 2 (4-9) | STT 3 (9-15) | STT 4 (15-24)
              Xuất nop_bai/p1/<STT>.json + nop_bai/p1/goc/<STT>.json ──► push
                                          │
              ┌───────────────────────────┴───────────────────────────┐
              ▼ (Song song theo cặp ngay khi có file)                 ▼ (Đợi đủ 4 file)
  Kiểm chéo vòng tròn: 1→2, 2→3, 3→4, 4→1                  STT 1 chạy ghep.py tạo khac_biet_p1.csv
  Gửi lỗi cho STT 4 ghi vào KIEM_CHEO.md                   STT 4 ghi nhận số dòng bất đồng ban đầu
              └───────────────────────────┬───────────────────────────┘
                                          ▼ (Đợi khac_biet_p1.csv)
  (SONG SONG 3 CẶP) Xử lý frame gối: Cặp 1-2 (f4) | Cặp 2-3 (f9) | Cặp 3-4 (f15)
                    Chủ khúc sửa P1 ──► ghi đè nop_bai/p1/<STT>.json (GIỮ NGUYÊN goc/) ──► push
                                          │
                                          ▼ (Đợi đủ 4 bản sửa)
  (CHẶN TRƯỚC 130p) STT 1 ghép lại ──► copy nhom_p1.json -> nop_bai/p1/nhom.json
                    ──► kiem_tra.py --phase 1 --so-nguoi 4 (0 lỗi) ──► commit "Phase 1" & push

[Nghỉ: 130-140p]

[CP4: Phase 2 — 140-225p]
  (ĐỢI commit Phase 1) Cả 4 git pull ──► tự chạy ghep.py Phase 1 tạo nhom_p1.zip ──► mở task P2
                                          │
  ┌───────────────────────────────────────┴───────────────────────────────────────┐
  ▼ (PHẦN A: LÀM SONG SONG NGAY, KHÔNG CHỜ GID)                                   ▼ (PHẦN B: CẤP GID TUẦN TỰ)
  Cả 4 gộp Track (phím M) trong khúc của mình,                         STT 1 cấp gid (0-4) ──► gửi frame 4
  xử lý Occluded (Q) / Outside (O), kiểm màu Instance                          │
                                                                               ▼
                                                                       STT 2 nhận f4, cấp mới (5-9) ──► gửi f9
                                                                               │
                                                                               ▼
                                                                       STT 3 nhận f9, cấp mới (10-15) ──► gửi f15
                                                                               │
                                                                               ▼
                                                                       STT 4 nhận f15, cấp mới (16-24) ──► báo STT 3
  └───────────────────────────────────────┬───────────────────────────────────────┘
                                          ▼ (Mỗi người điền xong gid là xuất ngay)
  Xuất nop_bai/p2/<STT>.json + nop_bai/p2/goc/<STT>.json ──► push
                                          │
                                          ▼ (Đợi đủ 4 file p2)
  STT 1 chạy ghep.py --track ──► khac_biet_p2.csv (STT 4 ghi số dòng ban đầu)
  Cả nhóm sửa lỗi trong khac_biet_p2.csv ──► ghi đè nop_bai/p2/<STT>.json (GIỮ NGUYÊN goc/) ──► push
  STT 3 đối khớp & chốt SO_ID.csv ──► push
  STT 1 ghép lại --track ──► mở nhom_p2.zip tua 25 frame (Color by Instance) ──► copy thành nop_bai/p2/nhom.json

[CP5: 225-240p]
  (SONG SONG) 4 người viết báo cáo cá nhân report/team/<MSSV>_<HoTen>.md
              STT 2 chốt QUYET_DINH.md | STT 3 chốt SO_ID.csv | STT 4 chốt KIEM_CHEO.md & group_report.md
                                          │
                                          ▼ (Đợi đủ mọi file)
  STT 1 chạy kiem_tra.py --phase 2 --so-nguoi 4 (0 lỗi) ──► git status --short ──► push cuối
  (SONG SONG — BẮT BUỘC) Cả 4 thành viên tự nộp link repo public lên LMS bằng tài khoản cá nhân!
```

---

## 3. Quy tắc vàng để không xung đột Git & không mất điểm

1. **Nguyên tắc phân quyền tệp chung (tránh Git merge conflict):**
   - `TEAM.md`, `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`: **chỉ STT 1** sửa.
   - `QUYET_DINH.md`: **chỉ STT 2** sửa (thành viên khác nhắn nội dung qua chat nhóm cho STT 2 ghi).
   - `SO_ID.csv`: **chỉ STT 3** sửa (thành viên khác gửi bảng `gid` cho STT 3 cập nhật).
   - `KIEM_CHEO.md`, `report/team/group_report.md`: **chỉ STT 4** sửa (thành viên khác gửi kết quả kiểm chéo cho STT 4 ghi).
   - Tệp cá nhân (`nop_bai/p1/<STT>.json`, `nop_bai/p1/goc/<STT>.json`, `nop_bai/p2/<STT>.json`, `nop_bai/p2/goc/<STT>.json`, `report/team/<MSSV>_<HoTen>.md`): **mỗi người chỉ sửa đúng tệp của mình**.
2. **Luôn kéo code trước khi đẩy:**
   ```powershell
   git pull --rebase origin main
   ```
3. **Tuyệt đối không sửa tệp trong `goc/`** (`nop_bai/p1/goc/` và `nop_bai/p2/goc/`) sau khi đã xuất bản gốc đầu tiên — đây là bằng chứng chấm 30 điểm cá nhân (C2 + C4).
4. **Tuyệt đối không sửa `nop_bai/p1/`** sau khi STT 1 đã push commit `Phase 1` trước phút 130.
5. **Không giải nén Backup Task `.zip` vào bên trong thư mục repo** (hãy giải nén ra thư mục tạm bên ngoài như `C:\Temp\cvat_extract` rồi chỉ copy đúng tệp `annotations.json` vào `nop_bai/...`).
6. **Cấu hình Git email `noreply`** (khuyến nghị vì repo `public`):
   ```powershell
   git config user.email "<GitHubUsername>@users.noreply.github.com"
   ```
