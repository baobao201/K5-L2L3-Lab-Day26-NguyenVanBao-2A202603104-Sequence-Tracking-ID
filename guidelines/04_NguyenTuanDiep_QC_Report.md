# Guideline cá nhân — STT 4: Nguyễn Tuấn Điệp (QC, Kiểm hướng/kích thước & Báo cáo nhóm)

## 1. Hồ sơ & phạm vi công việc

- **Họ tên:** Nguyễn Tuấn Điệp (`@diepnguyentuan` · `2A202603057`)
- **STT:** `4`
- **Vai trò:** **QC** *(với nhóm 4 người, theo `PHOI_HOP.md`, bạn kiêm thêm **Kiểm hướng & kích thước** và **Viết báo cáo nhóm**)*
- **Khúc phụ trách:** Frame `15–24` (gối **frame `15`** với STT 3 — Vũ Duy Khanh)
- **Kiểm chéo khúc của:** STT 1 — Nguyễn Văn Bảo (frame `0–4`)
- **SEED chuẩn nhóm:** `004` *(lưu làm quy ước chung nếu có bước setup cần seed)*
- **Tên task CVAT phải tạo:** `P1` (Phase 1), `P2` (Phase 2)
- **Các tệp bạn trực tiếp tạo / cập nhật:**
  - `KIEM_CHEO.md` *(chỉ bạn sửa tệp này để tránh Git conflict)*
  - `report/team/group_report.md` *(chỉ bạn sửa tệp này để tránh Git conflict)*
  - `nop_bai/p1/4.json` và `nop_bai/p1/goc/4.json`
  - `nop_bai/p2/4.json` và `nop_bai/p2/goc/4.json`
  - `report/team/2A202603057_NguyenTuanDiep.md`

---

## 2. Tóm tắt phụ thuộc (Đợi ai / Ai đợi mình)

- **Bạn phải đợi ai:**
  - CP1: Đợi **STT 1 (Bảo)** push khung repo ban đầu rồi mới clone/`git pull`.
  - CP2: Đợi **STT 2 (Kiên)** chốt `QUYET_DINH.md` rồi mới bắt đầu Phase 1.
  - CP3 (phút 110): Đợi **STT 1** push `nop_bai/p1/1.json` để kiểm chéo khúc `0–4`; đợi **STT 1** chạy `ghep.py` gửi `khac_biet_p1.csv` để ghi số liệu bất đồng ban đầu và rà lỗi kích thước/hướng; đợi báo cáo lỗi kiểm chéo từ STT 1, 2, 3 để tổng hợp vào `KIEM_CHEO.md`.
  - CP4 (phút 140): Đợi **STT 1** push commit `Phase 1` rồi mới `git pull` tạo `nhom_p1.zip` mở task `P2`.
  - CP4 (phút 185): **Điền `gid` phải đợi danh sách `gid` frame `15` từ STT 3 (Khanh)** *(LƯU Ý: trong lúc đợi `gid`, bạn vẫn **làm song song ngay** bước gộp Track phím `M` cho toàn bộ khúc `15–24` và viết trước phần mở đầu/hiệu chỉnh của `report/team/group_report.md`!)*.
  - CP4 (phút 200): Đợi **STT 1** chạy `ghep.py --track` gửi `khac_biet_p2.csv` để ghi số liệu bất đồng ban đầu & sau xử lý.
- **Ai đang đợi bạn:**
  - CP3 (phút 110): **STT 3** đợi `nop_bai/p1/4.json` để kiểm chéo; **STT 1** đợi đủ 4 file để chạy `ghep.py`.
  - CP4 (phút 195): **STT 3 (Khanh) đợi danh sách `gid` mới & `frame_cuoi` của bạn** để hoàn thiện `SO_ID.csv`; **STT 1** đợi `nop_bai/p2/4.json` để chạy `ghep.py --track`.
  - CP5 (phút 232): **STT 1** đợi bạn push xong `KIEM_CHEO.md`, `report/team/group_report.md` và `report/team/2A202603057_NguyenTuanDiep.md` để chạy `kiem_tra.py --phase 2 --so-nguoi 4`.

---

## 3. Hướng dẫn chi tiết từng giai đoạn

### CP1 — Chuẩn bị môi trường & task `P1` (Phút 0–20)

1. **Bật CVAT 2.81.0 (SONG SONG NGAY, không cần đợi STT 1):**
   - Mở Docker Desktop. Tại thư mục cài `cvat` trên máy:
     ```powershell
     git checkout v2.81.0
     docker compose up -d
     ```
   - Mở `http://localhost:8080`, kiểm tra **About** = `2.81.0`.
   - Đọc kỹ `GUIDELINE.md`, `PHOI_HOP.md` và `RUBRIC.md` (vì bạn phụ trách QC và báo cáo nhóm).
2. **Clone repo nhóm (ĐỢI STT 1 mời collaborator & push khung ban đầu):**
   ```powershell
   git clone https://github.com/baobao201/K5-L2L3-Lab-Day26-NguyenVanBao-2A202603104-Sequence-Tracking-ID.git
   cd K5-L2L3-Lab-Day26-NguyenVanBao-2A202603104-Sequence-Tracking-ID
   git config user.email "diepnguyentuan@users.noreply.github.com"
   ```
3. **Tạo task `P1` trên CVAT (SONG SONG):**
   - Mở CVAT → **Tasks → + → Create from backup** → chọn `cvat/d26_nhom_backup.zip`.
   - Đổi tên task từ `d26v2-nhom-25` thành **`P1`**.
   - Mở job xác nhận thấy point cloud, ảnh camera, 5 lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`), frame `0–24`, 0 khối.

---

### CP2 — Hiệu chỉnh đồng thuận frame 0 & 12 (Phút 20–40)

1. **Phút 20–30 (SONG SONG):** Trong task `P1`, gán độc lập **frame 0** và **frame 12** (chế độ **Shape**, để trống `gid`).
2. **Phút 30–40 (ĐỒNG BỘ CẢ NHÓM):** Họp so sánh số vật, lớp, kích thước, hướng với cả nhóm để **STT 2** chốt `QUYET_DINH.md`.
   - **Mẹo tiết kiệm thời gian cho vai trò viết báo cáo:** Ghi chú nhanh ngay số điểm bất đồng ban đầu ở frame 0 & 12 để lát nữa điền mục 2 của `report/team/group_report.md`.
3. Chốt xong, có thể xóa 2 frame hiệu chỉnh (0 và 12) trong `P1` cho gọn (vì khúc của bạn là `15–24`). Kéo `QUYET_DINH.md` về máy (`git pull --rebase origin main`).

---

### CP3 — Phase 1: Gán Cuboid khúc `15–24`, QC & kiểm chéo (Phút 40–130)

1. **Phút 40–110 (SONG SONG):**
   - Trong task `P1`, gán cuboid chế độ **Shape** cho toàn bộ vật đủ điều kiện (thấy trong camera, ≤ 40 m, ≥ 10 điểm LiDAR) trên **frame `15` đến `24`** (10 frame vì cuối đoạn thưa vật hơn; đặc biệt cẩn thận ở **frame gối `15`**).
   - Soi đủ 3 hình chiếu (Top, Side, Front), đáy chạm đất, đúng hướng mũi khối, điền `occlusion`, `truncated`, `uncertain`. **Để trống `gid`**.
   - Bấm `Ctrl+S` thường xuyên.
2. **Xuất bản gốc & bản nộp Phase 1:**
   - Ở trang **Tasks**, menu task `P1` → **Backup Task** → tải file `.zip` ở **Requests**.
   - Giải nén ở **thư mục NGOÀI repo** (ví dụ `C:\Temp\p1_diep\`).
   - Copy `annotations.json` vào **CẢ HAI VỊ TRÍ**:
     - `nop_bai/p1/4.json`
     - `nop_bai/p1/goc/4.json` *(**CẤM SỬA LẠI FILE NÀY!**)*
   - Commit & push:
     ```powershell
     git pull --rebase origin main
     git add nop_bai/p1/4.json nop_bai/p1/goc/4.json
     git commit -m "Phase 1: submit STT 4 (frames 15-24) and original backup"
     git push origin main
     ```
3. **Phút 110–125 — Kiểm chéo khúc STT 1 (`0–4`), tổng hợp `KIEM_CHEO.md` & rà hướng/kích thước (ĐỢI STT 1 push `1.json` & gửi `khac_biet_p1.csv`):**
   - Kiểm tra khúc `0–4` của STT 1 (Bảo).
   - Thu thập kết quả kiểm chéo từ cả 4 cặp (`1→2`, `2→3`, `3→4`, `4→1`) và ghi vào `KIEM_CHEO.md` theo đúng cột:
     ```markdown
     | P1 | 4 → 1 | 2 | Car bên phải | Lệch hướng ~20 độ | Đã sửa |
     ```
   - **Rà `khac_biet_p1.csv` (lần ghép 1):**
     - Ghi lại **số dòng bất đồng ban đầu** và **loại lỗi gặp nhiều nhất** để điền vào bảng mục 3 của `report/team/group_report.md`.
     - Chú ý đặc biệt các dòng `kích thước lệch quá 15%` và `hướng lệch quá 15 độ` tại 3 frame gối `4`, `9`, `15` để nhắc đúng cặp liên quan sửa.
   - Trao đổi trực tiếp với **STT 3 (Khanh)** xử lý bất đồng ở **frame gối `15`** và sửa lỗi kiểm chéo do STT 3 góp ý trên khúc `15–24`.
   - Sửa trên task `P1` → `Ctrl+S` → Backup Task → giải nén ngoài repo → **CHỈ ghi đè `nop_bai/p1/4.json`** (giữ nguyên `nop_bai/p1/goc/4.json`).
   - Cập nhật trạng thái `Đã sửa` trong `KIEM_CHEO.md`, commit & push **trước phút 125**:
     ```powershell
     git pull --rebase origin main
     git add nop_bai/p1/4.json KIEM_CHEO.md
     git commit -m "Phase 1: fix overlap frame 15 and update KIEM_CHEO.md (STT 4)"
     git push origin main
     ```
   - Sau khi STT 1 ghép lại Phase 1 lần cuối, ghi nhận **số dòng bất đồng sau xử lý** của `khac_biet_p1.csv`.
   - **CẤM sửa `nop_bai/p1/` sau khi STT 1 đã push commit `Phase 1`!**

---

### Nghỉ giải lao (Phút 130–140)

---

### CP4 — Phase 2: Tracking khúc `15–24`, nối `gid` & QC (Phút 140–225)

1. **Phút 140–150 — Tạo task `P2` (ĐỢI commit `Phase 1` của STT 1, sau đó làm SONG SONG):**
   - Kéo code và tự chạy lệnh ghép Phase 1 để sinh `nhom_p1.zip` trên máy bạn:
     ```powershell
     git pull --rebase origin main
     python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
     ```
   - Mở CVAT → **Tasks → + → Create from backup** → chọn `nhom_p1.zip` → **đổi tên ngay thành `P2`**.
2. **Phút 150–185 — PHẦN A: Gộp Track (`M`) khúc `15–24` & soạn nháp `group_report.md` (LÀM SONG SONG NGAY, KHÔNG CHỜ `gid`!):**
   - Với từng vật xuất hiện ≥ 2 frame trong frame `15–24`: bấm `M` → click khối của vật ở từng frame (`F` sang frame sau) → bấm `M` để gộp thành `CUBOID TRACK` (không dùng `Group (G)`).
   - Vật khuất hẳn rồi hiện lại: gộp chung 1 Track, bật **Occluded (`Q`)** ở frame nội suy; ra khỏi vùng gán bật **Outside (`O`)**.
   - Vật chỉ xuất hiện ở 1 frame (ví dụ mới vào tại frame `24` hoặc vừa rời tại frame `15`): giữ nguyên `CUBOID SHAPE`.
   - Bật **Color by → Instance** kiểm tra độ mượt của các Track trong khúc `15–24`.
   - Nếu xong sớm trước phút 185 (lúc STT 3 đang điền `gid`), tranh thủ viết trước mục 2 (hiệu chỉnh) và dòng Phase 1 của mục 3 trong `report/team/group_report.md`.
3. **Phút 185–195 — PHẦN B: Điền `gid` khúc `15–24` (ĐỢI bảng `gid` frame `15` từ STT 3):**
   - Nhận danh sách `gid` tại **frame gối `15`** và số `gid` lớn nhất từ **STT 3 (Khanh)**.
   - Mở `DETAILS` của từng Track (và cả `CUBOID SHAPE` 1-frame) trong khúc `15–24`:
     - Vật đã có mặt ở **frame `15`**: điền **chính xác `gid` cũ** từ STT 3.
     - Vật **mới xuất hiện từ frame `16–24`**: cấp `gid` mới là số nguyên dương liên tiếp tiếp theo (không thêm số `0` ở đầu).
   - **NGAY KHI ĐIỀN XONG (chậm nhất phút 195):** gửi cho **STT 3 (Khanh)** danh sách các `gid` mới bạn cấp + **`frame_cuoi` thực tế của mọi vật kết thúc trong khúc `15–24`** để Khanh hoàn thiện `SO_ID.csv`.
4. **Xuất bản gốc & bản nộp Phase 2:**
   - `Ctrl+S` → Backup Task `P2` → tải `.zip` → giải nén **ngoài repo** (ví dụ `C:\Temp\p2_diep\`).
   - Copy `annotations.json` vào **CẢ HAI VỊ TRÍ**:
     - `nop_bai/p2/4.json`
     - `nop_bai/p2/goc/4.json` *(**CẤM SỬA LẠI FILE NÀY!**)*
   - Commit & push:
     ```powershell
     git pull --rebase origin main
     git add nop_bai/p2/4.json nop_bai/p2/goc/4.json
     git commit -m "Phase 2: submit STT 4 (frames 15-24) and original backup"
     git push origin main
     ```
5. **Phút 200–225 — QC Phase 2 & xử lý `khac_biet_p2.csv` (ĐỢI STT 1 chạy `ghep.py --track`):**
   - Ghi nhận **số dòng bất đồng ban đầu** và **số dòng sau xử lý** của `khac_biet_p2.csv` cho bảng mục 3 của `report/team/group_report.md`.
   - Cập nhật các lỗi Phase 2 (đặc biệt lỗi chỗ nối, kích thước lệch theo Track, sai `gid`) vào `KIEM_CHEO.md`.
   - Nếu có lỗi ở khúc `15–24` hoặc frame gối `15`: sửa trên `P2` → xuất lại **chỉ ghi đè `nop_bai/p2/4.json`** (giữ nguyên `goc/`) → commit & push.

---

### CP5 — Hoàn thiện báo cáo nhóm, báo cáo cá nhân & nộp LMS (Phút 225–240)

1. **Phút 225–232 (SONG SONG):**
   - Chốt lần cuối `KIEM_CHEO.md` (đảm bảo mọi lỗi đã có trạng thái sửa).
   - Hoàn thiện **`report/team/group_report.md`**: điền đủ mục 2 (hiệu chỉnh), mục 3 (bảng số liệu bất đồng Phase 1 & Phase 2), mục 4 (3 ca khó nhất — tham khảo `QUYET_DINH.md` của STT 2), mục 6 (đề xuất bổ sung guideline). **Xóa sạch mọi dấu `...`** để qua `tools/kiem_tra.py`.
   - Hoàn thiện báo cáo cá nhân `report/team/2A202603057_NguyenTuanDiep.md` (điền mục 3 và mục 5, xóa sạch dấu `...`).
   - Commit & push:
     ```powershell
     git pull --rebase origin main
     git add KIEM_CHEO.md report/team/group_report.md report/team/2A202603057_NguyenTuanDiep.md
     git commit -m "CP5: finalize KIEM_CHEO.md, group_report.md, and STT 4 individual report"
     git push origin main
     ```
2. **Phút 237–240 — Nộp bài trên LMS (BẮT BUỘC TỰ NỘP):**
   - Sau khi STT 1 xác nhận `kiem_tra.py --phase 2 --so-nguoi 4` đạt `0 lỗi` và đã push cuối, mở link repo trong cửa sổ ẩn danh để kiểm tra.
   - **Tự dán link repo public của nhóm lên LMS bằng tài khoản cá nhân** trước deadline.
