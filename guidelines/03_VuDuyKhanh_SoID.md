# Guideline cá nhân — STT 3: Vũ Duy Khanh (Giữ sổ ID)

## 1. Hồ sơ & phạm vi công việc

- **Họ tên:** Vũ Duy Khanh (`@o0DzeroK0o` · `2A202603142`)
- **STT:** `3`
- **Vai trò:** Giữ sổ ID (quản lý `SO_ID.csv`)
- **Khúc phụ trách:** Frame `9–15` (gối **frame `9`** với STT 2 — Hồ Trung Kiên; gối **frame `15`** với STT 4 — Nguyễn Tuấn Điệp)
- **Kiểm chéo khúc của:** STT 4 — Nguyễn Tuấn Điệp (frame `15–24`)
- **SEED chuẩn nhóm:** `004` *(lưu làm quy ước chung nếu có bước setup cần seed)*
- **Tên task CVAT phải tạo:** `P1` (Phase 1), `P2` (Phase 2)
- **Các tệp bạn trực tiếp tạo / cập nhật:**
  - `SO_ID.csv` *(chỉ bạn sửa tệp này để tránh Git conflict)*
  - `nop_bai/p1/3.json` và `nop_bai/p1/goc/3.json`
  - `nop_bai/p2/3.json` và `nop_bai/p2/goc/3.json`
  - `report/team/2A202603142_VuDuyKhanh.md`

---

## 2. Tóm tắt phụ thuộc (Đợi ai / Ai đợi mình)

- **Bạn phải đợi ai:**
  - CP1: Đợi **STT 1 (Bảo)** push khung repo ban đầu rồi mới clone/`git pull`.
  - CP2: Đợi **STT 2 (Kiên)** chốt `QUYET_DINH.md` rồi mới bắt đầu Phase 1.
  - CP3 (phút 110): Đợi **STT 4 (Điệp)** push `nop_bai/p1/4.json` để kiểm chéo khúc `15–24`; đợi **STT 1** chạy `ghep.py` gửi `khac_biet_p1.csv` để xử lý 2 frame gối `9` và `15`.
  - CP4 (phút 140): Đợi **STT 1** push commit `Phase 1` rồi mới `git pull` tạo `nhom_p1.zip` mở task `P2`.
  - CP4 (phút 175): **Điền `gid` phải đợi danh sách `gid` frame `9` từ STT 2 (Kiên)** *(LƯU Ý: trong lúc đợi `gid`, bạn vẫn **làm song song ngay** bước gộp Track phím `M` cho khúc `9–15` và bắt đầu nhập các `gid` của STT 1 vào `SO_ID.csv` ngay khi STT 1 gửi!)*.
  - CP4 (phút 195): Đợi **STT 4 (Điệp)** gửi danh sách `gid` mới (frame `16–24`) và `frame_cuoi` để hoàn thiện `SO_ID.csv`.
- **Ai đang đợi bạn:**
  - CP3 (phút 110): **STT 2** đợi `nop_bai/p1/3.json` để kiểm chéo; **STT 1** đợi đủ 4 file để chạy `ghep.py`.
  - CP4 (phút 185): **STT 4 (Điệp) đợi danh sách `gid` frame `15` của bạn** để điền tiếp khúc `15–24`.
  - CP5 (phút 232): **STT 1** đợi bạn push xong `SO_ID.csv` (khớp 100% với `nop_bai/p2/nhom.json`) và `report/team/2A202603142_VuDuyKhanh.md` để chạy `kiem_tra.py`.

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
   - Đọc kỹ `GUIDELINE.md` và `PHOI_HOP.md`.
2. **Clone repo nhóm (ĐỢI STT 1 mời collaborator & push khung ban đầu):**
   ```powershell
   git clone https://github.com/baobao201/K5-L2L3-Lab-Day26-NguyenVanBao-2A202603104-Sequence-Tracking-ID.git
   cd K5-L2L3-Lab-Day26-NguyenVanBao-2A202603104-Sequence-Tracking-ID
   git config user.email "o0DzeroK0o@users.noreply.github.com"
   ```
3. **Tạo task `P1` trên CVAT (SONG SONG):**
   - Mở CVAT → **Tasks → + → Create from backup** → chọn `cvat/d26_nhom_backup.zip`.
   - Đổi tên task từ `d26v2-nhom-25` thành **`P1`**.
   - Mở job xác nhận thấy point cloud, ảnh camera, 5 lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`), frame `0–24`, 0 khối.

---

### CP2 — Hiệu chỉnh đồng thuận frame 0 & 12 (Phút 20–40)

1. **Phút 20–30 (SONG SONG):** Trong task `P1`, gán độc lập **frame 0** và **frame 12** (chế độ **Shape**, để trống `gid`).
2. **Phút 30–40 (ĐỒNG BỘ CẢ NHÓM):** Họp so sánh số vật, lớp, kích thước, hướng với cả nhóm để **STT 2** chốt `QUYET_DINH.md`.
3. Chốt xong, xóa khối ở frame 0 (giữ lại frame 12 vì frame 12 nằm trong khúc `9–15` của bạn!). Kéo `QUYET_DINH.md` về máy (`git pull --rebase origin main`).

---

### CP3 — Phase 1: Gán Cuboid khúc `9–15` & kiểm chéo (Phút 40–130)

1. **Phút 40–110 (SONG SONG):**
   - Trong task `P1`, gán cuboid chế độ **Shape** cho toàn bộ vật đủ điều kiện (thấy trong camera, ≤ 40 m, ≥ 10 điểm LiDAR) trên **frame `9`, `10`, `11`, `12`, `13`, `14`, `15`** (đặc biệt cẩn thận ở **2 frame gối `9` và `15`**).
   - Soi đủ 3 hình chiếu (Top, Side, Front), đáy chạm đất, đúng hướng mũi khối, điền `occlusion`, `truncated`, `uncertain`. **Để trống `gid`**.
   - Bấm `Ctrl+S` thường xuyên.
2. **Xuất bản gốc & bản nộp Phase 1:**
   - Ở trang **Tasks**, menu task `P1` → **Backup Task** → tải file `.zip` ở **Requests**.
   - Giải nén ở **thư mục NGOÀI repo** (ví dụ `C:\Temp\p1_khanh\`).
   - Copy `annotations.json` vào **CẢ HAI VỊ TRÍ**:
     - `nop_bai/p1/3.json`
     - `nop_bai/p1/goc/3.json` *(**CẤM SỬA LẠI FILE NÀY!**)*
   - Commit & push:
     ```powershell
     git pull --rebase origin main
     git add nop_bai/p1/3.json nop_bai/p1/goc/3.json
     git commit -m "Phase 1: submit STT 3 (frames 9-15) and original backup"
     git push origin main
     ```
3. **Phút 110–120 — Kiểm chéo khúc STT 4 (`15–24`) (ĐỢI STT 4 push `nop_bai/p1/4.json`):**
   - Kiểm tra khúc `15–24` của STT 4 (Điệp) về đủ vật, đúng lớp, độ khít, cao độ, hướng. Gửi các lỗi tìm thấy cho **STT 4 (QC)** ghi vào `KIEM_CHEO.md`.
4. **Phút 120–125 — Sửa lỗi kiểm chéo & 2 frame gối `9`, `15` (ĐỢI `khac_biet_p1.csv` từ STT 1):**
   - Trao đổi với **STT 2 (Kiên)** chốt frame `9`, và với **STT 4 (Điệp)** chốt frame `15`.
   - Sửa trên task `P1` → `Ctrl+S` → Backup Task → giải nén ngoài repo → **CHỈ ghi đè `nop_bai/p1/3.json`** (giữ nguyên `nop_bai/p1/goc/3.json`).
   - Commit & push bản sửa **trước phút 125**:
     ```powershell
     git pull --rebase origin main
     git add nop_bai/p1/3.json
     git commit -m "Phase 1: fix cross-check and overlap frames 9 & 15 (STT 3)"
     git push origin main
     ```
   - **CẤM sửa `nop_bai/p1/` sau khi STT 1 đã push commit `Phase 1`!**

---

### Nghỉ giải lao (Phút 130–140)

---

### CP4 — Phase 2: Tracking khúc `9–15`, nối `gid` & quản lý `SO_ID.csv` (Phút 140–225)

1. **Phút 140–150 — Tạo task `P2` (ĐỢI commit `Phase 1` của STT 1, sau đó làm SONG SONG):**
   - Kéo code và tự chạy lệnh ghép Phase 1 để sinh `nhom_p1.zip` trên máy bạn:
     ```powershell
     git pull --rebase origin main
     python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
     ```
   - Mở CVAT → **Tasks → + → Create from backup** → chọn `nhom_p1.zip` → **đổi tên ngay thành `P2`**.
2. **Phút 150–175 — PHẦN A: Gộp Track (`M`) trong khúc `9–15` & khởi tạo `SO_ID.csv` (LÀM SONG SONG NGAY, KHÔNG CHỜ `gid`!):**
   - Với từng vật xuất hiện ≥ 2 frame trong frame `9–15`: bấm `M` → click khối của vật ở từng frame (`F` sang frame sau) → bấm `M` để gộp thành `CUBOID TRACK` (không dùng `Group (G)`).
   - Vật khuất hẳn rồi hiện lại: gộp chung 1 Track, bật **Occluded (`Q`)** ở frame nội suy; ra khỏi vùng gán bật **Outside (`O`)**.
   - Vật chỉ xuất hiện ở 1 frame (ví dụ mới vào tại frame `15` hoặc vừa rời tại frame `9`): giữ nguyên `CUBOID SHAPE`.
   - Bật **Color by → Instance** kiểm tra độ mượt của các Track trong khúc `9–15`.
   - **Song song khi STT 1 (phút 165) gửi bảng `gid` khúc `0–4`:** nhập ngay các dòng đầu tiên vào `SO_ID.csv` (giữ nguyên dòng tiêu đề chuẩn `gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap`).
3. **Phút 175–185 — PHẦN B: Điền `gid` khúc `9–15` (ĐỢI bảng `gid` frame `9` từ STT 2):**
   - Nhận danh sách `gid` tại **frame gối `9`** và các `gid` mới từ **STT 2 (Kiên)** → nhập vào `SO_ID.csv`.
   - Mở `DETAILS` của từng Track (và cả `CUBOID SHAPE` 1-frame) trong khúc `9–15`:
     - Vật đã có mặt ở **frame `9`**: điền **chính xác `gid` cũ** từ STT 2.
     - Vật **mới xuất hiện từ frame `10–15`**: cấp `gid` mới là số nguyên dương liên tiếp tiếp theo (không thêm số `0` ở đầu).
   - Cập nhật các `gid` mới vào `SO_ID.csv`.
   - **NGAY KHI ĐIỀN XONG (chậm nhất phút 185):** gửi bảng **toàn bộ `gid` xuất hiện ở frame gối `15`** + số `gid` lớn nhất hiện tại cho **STT 4 (Điệp)** để Điệp điền khúc `15–24`.
4. **Xuất bản gốc & bản nộp Phase 2:**
   - `Ctrl+S` → Backup Task `P2` → tải `.zip` → giải nén **ngoài repo** (ví dụ `C:\Temp\p2_khanh\`).
   - Copy `annotations.json` vào **CẢ HAI VỊ TRÍ**:
     - `nop_bai/p2/3.json`
     - `nop_bai/p2/goc/3.json` *(**CẤM SỬA LẠI FILE NÀY!**)*
   - Commit & push:
     ```powershell
     git pull --rebase origin main
     git add nop_bai/p2/3.json nop_bai/p2/goc/3.json SO_ID.csv
     git commit -m "Phase 2: submit STT 3 (frames 9-15), original backup, and partial SO_ID.csv"
     git push origin main
     ```
5. **Phút 195–225 — Hoàn thiện `SO_ID.csv` & sửa lỗi `khac_biet_p2.csv` (ĐỢI STT 4 gửi `gid` mới/`frame_cuoi` & STT 1 gửi `khac_biet_p2.csv`):**
   - Cập nhật đầy đủ các `gid` mới từ STT 4 và cột `frame_cuoi` chính xác cho mọi `gid` trong `SO_ID.csv`:
     ```csv
     gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap
     1,Car,sedan trang ben trai gan xe ghi hinh,0,24,1
     ```
   - Kiểm tra định dạng `SO_ID.csv`: đúng 6 cột tiêu đề, không có dòng trống/sai lớp/trùng `gid`, khớp 100% với `nop_bai/p2/nhom.json`.
   - Nếu `khac_biet_p2.csv` có lỗi ở khúc `9–15` hoặc frame gối `9`, `15`: sửa trên `P2` → xuất lại **chỉ ghi đè `nop_bai/p2/3.json`** (giữ nguyên `goc/`).
   - Commit & push:
     ```powershell
     git pull --rebase origin main
     git add nop_bai/p2/3.json SO_ID.csv
     git commit -m "Phase 2: finalize SO_ID.csv and fix overlap issues (STT 3)"
     git push origin main
     ```

---

### CP5 — Báo cáo & nộp bài trên LMS (Phút 225–240)

1. **Phút 225–232 (SONG SONG):**
   - Đối chiếu lần cuối `SO_ID.csv` với `nop_bai/p2/nhom.json`.
   - Hoàn thiện báo cáo cá nhân `report/team/2A202603142_VuDuyKhanh.md` (điền mục 3 và mục 5, xóa hết dấu `...`).
   - Commit & push:
     ```powershell
     git pull --rebase origin main
     git add SO_ID.csv report/team/2A202603142_VuDuyKhanh.md
     git commit -m "CP5: finalize SO_ID.csv and STT 3 individual report"
     git push origin main
     ```
2. **Phút 237–240 — Nộp bài trên LMS (BẮT BUỘC TỰ NỘP):**
   - Sau khi STT 1 xác nhận `kiem_tra.py --phase 2 --so-nguoi 4` đạt `0 lỗi` và đã push cuối, mở link repo trong cửa sổ ẩn danh để kiểm tra.
   - **Tự dán link repo public của nhóm lên LMS bằng tài khoản cá nhân** trước deadline.
