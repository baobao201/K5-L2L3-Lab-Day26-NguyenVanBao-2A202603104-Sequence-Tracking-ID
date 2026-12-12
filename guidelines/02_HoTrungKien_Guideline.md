# Guideline cá nhân — STT 2: Hồ Trung Kiên (Giữ guideline)

## 1. Hồ sơ & phạm vi công việc

- **Họ tên:** Hồ Trung Kiên (`@TrungKien0905` · `2A202603090`)
- **STT:** `2`
- **Vai trò:** Giữ guideline (quản lý sổ quyết định `QUYET_DINH.md`)
- **Khúc phụ trách:** Frame `4–9` (gối **frame `4`** với STT 1 — Nguyễn Văn Bảo; gối **frame `9`** với STT 3 — Vũ Duy Khanh)
- **Kiểm chéo khúc của:** STT 3 — Vũ Duy Khanh (frame `9–15`)
- **SEED chuẩn nhóm:** `004` *(lưu làm quy ước chung nếu có bước setup cần seed)*
- **Tên task CVAT phải tạo:** `P1` (Phase 1), `P2` (Phase 2)
- **Các tệp bạn trực tiếp tạo / cập nhật:**
  - `QUYET_DINH.md` *(chỉ bạn sửa tệp này để tránh Git conflict)*
  - `nop_bai/p1/2.json` và `nop_bai/p1/goc/2.json`
  - `nop_bai/p2/2.json` và `nop_bai/p2/goc/2.json`
  - `report/team/2A202603090_HoTrungKien.md`

---

## 2. Tóm tắt phụ thuộc (Đợi ai / Ai đợi mình)

- **Bạn phải đợi ai:**
  - CP1: Đợi **STT 1 (Bảo)** push khung repo ban đầu rồi mới clone/`git pull`.
  - CP3 (phút 110): Đợi **STT 3 (Khanh)** push `nop_bai/p1/3.json` để kiểm chéo khúc `9–15`; đợi **STT 1** chạy `ghep.py` gửi `khac_biet_p1.csv` để xử lý 2 frame gối `4` và `9`.
  - CP4 (phút 140): Đợi **STT 1** push commit `Phase 1` rồi mới `git pull` tạo `nhom_p1.zip` mở task `P2`.
  - CP4 (phút 165): **Điền `gid` phải đợi danh sách `gid` frame `4` từ STT 1 (Bảo)** *(LƯU Ý: trong lúc đợi `gid`, bạn vẫn **làm song song ngay** bước gộp Track phím `M` cho khúc `4–9`!)*.
- **Ai đang đợi bạn:**
  - CP2 (phút 30–40): **Cả nhóm đợi bạn chốt và push `QUYET_DINH.md`** rồi mới vào Phase 1.
  - CP3 (phút 110): **STT 1** đợi `nop_bai/p1/2.json` của bạn để kiểm chéo & chạy `ghep.py`.
  - CP4 (phút 175): **STT 3 (Khanh) đợi danh sách `gid` frame `9` của bạn** để điền tiếp khúc `9–15` và cập nhật `SO_ID.csv`.
  - CP5 (phút 232): **STT 1** đợi bạn push xong `QUYET_DINH.md` và `report/team/2A202603090_HoTrungKien.md` để chạy `kiem_tra.py`.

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
   - Đọc kỹ `GUIDELINE.md` và `PHOI_HOP.md` (vì bạn là người giữ guideline).
2. **Clone repo nhóm (ĐỢI STT 1 mời collaborator & push khung ban đầu):**
   ```powershell
   git clone https://github.com/baobao201/K5-L2L3-Lab-Day26-NguyenVanBao-2A202603104-Sequence-Tracking-ID.git
   cd K5-L2L3-Lab-Day26-NguyenVanBao-2A202603104-Sequence-Tracking-ID
   git config user.email "TrungKien0905@users.noreply.github.com"
   ```
3. **Tạo task `P1` trên CVAT (SONG SONG):**
   - Mở CVAT → **Tasks → + → Create from backup** → chọn `cvat/d26_nhom_backup.zip`.
   - Đổi tên task từ `d26v2-nhom-25` thành **`P1`**.
   - Mở job xác nhận thấy point cloud, ảnh camera, 5 lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`), frame `0–24`, 0 khối.

---

### CP2 — Hiệu chỉnh frame 0 & 12 và chốt `QUYET_DINH.md` (Phút 20–40)

1. **Phút 20–30 (SONG SONG):** Trong task `P1`, gán độc lập **frame 0** và **frame 12** (chế độ **Shape**, để trống `gid`).
2. **Phút 30–40 (ĐỒNG BỘ CẢ NHÓM — VAI TRÒ CHÍNH CỦA BẠN):**
   - Cùng cả nhóm so số lượng vật, lớp, kích thước, hướng trên frame 0 & 12.
   - Ghi **mọi điểm bất đồng và quy ước nhóm đã chốt** vào tệp `QUYET_DINH.md` theo đúng bảng:
     ```markdown
     | 1 | Frame 0, xe SUV bên phải | Xếp lớp Car hay Van? | Chốt Car (xe chở người theo GUIDELINE) | Hồ Trung Kiên |
     ```
   - Commit & push `QUYET_DINH.md` để cả nhóm làm căn cứ cho Phase 1:
     ```powershell
     git pull --rebase origin main
     git add QUYET_DINH.md
     git commit -m "CP2: record calibration decisions for frames 0 and 12"
     git push origin main
     ```
   - Sau khi chốt xong, có thể xóa 2 frame hiệu chỉnh (0 và 12) trong `P1` cho gọn (vì khúc của bạn là `4–9`).

---

### CP3 — Phase 1: Gán Cuboid khúc `4–9` & kiểm chéo (Phút 40–130)

1. **Phút 40–110 (SONG SONG):**
   - Trong task `P1`, gán cuboid chế độ **Shape** cho toàn bộ vật đủ điều kiện (thấy trong camera, ≤ 40 m, ≥ 10 điểm LiDAR) trên **frame `4`, `5`, `6`, `7`, `8`, `9`** (đặc biệt cẩn thận ở **2 frame gối `4` và `9`**).
   - Soi đủ 3 hình chiếu (Top, Side, Front), đáy chạm đất, đúng hướng mũi khối, điền `occlusion`, `truncated`, `uncertain`. **Để trống `gid`**.
   - Nếu trong quá trình gán có thành viên hỏi ca khó ngoài `GUIDELINE.md`, điều phối nhóm chốt và ghi thêm dòng vào `QUYET_DINH.md`.
   - Bấm `Ctrl+S` thường xuyên.
2. **Xuất bản gốc & bản nộp Phase 1:**
   - Ở trang **Tasks**, menu task `P1` → **Backup Task** → tải file `.zip` ở **Requests**.
   - Giải nén ở **thư mục NGOÀI repo** (ví dụ `C:\Temp\p1_kien\`).
   - Copy `annotations.json` vào **CẢ HAI VỊ TRÍ**:
     - `nop_bai/p1/2.json`
     - `nop_bai/p1/goc/2.json` *(**CẤM SỬA LẠI FILE NÀY!**)*
   - Commit & push:
     ```powershell
     git pull --rebase origin main
     git add nop_bai/p1/2.json nop_bai/p1/goc/2.json QUYET_DINH.md
     git commit -m "Phase 1: submit STT 2 (frames 4-9) and original backup"
     git push origin main
     ```
3. **Phút 110–120 — Kiểm chéo khúc STT 3 (`9–15`) (ĐỢI STT 3 push `nop_bai/p1/3.json`):**
   - Kiểm tra khúc `9–15` của STT 3 (Khanh) về đủ vật, đúng lớp, độ khít, cao độ, hướng. Gửi các lỗi tìm thấy cho **STT 4 (QC)** ghi vào `KIEM_CHEO.md`.
4. **Phút 120–125 — Sửa lỗi kiểm chéo & 2 frame gối `4`, `9` (ĐỢI `khac_biet_p1.csv` từ STT 1):**
   - Trao đổi với **STT 1 (Bảo)** chốt frame `4`, và với **STT 3 (Khanh)** chốt frame `9`.
   - Sửa trên task `P1` → `Ctrl+S` → Backup Task → giải nén ngoài repo → **CHỈ ghi đè `nop_bai/p1/2.json`** (giữ nguyên `nop_bai/p1/goc/2.json`).
   - Commit & push bản sửa **trước phút 125** để STT 1 kịp ghép chốt Phase 1 trước phút 130:
     ```powershell
     git pull --rebase origin main
     git add nop_bai/p1/2.json QUYET_DINH.md
     git commit -m "Phase 1: fix cross-check and overlap frames 4 & 9 (STT 2)"
     git push origin main
     ```
   - **CẤM sửa `nop_bai/p1/` sau khi STT 1 đã push commit `Phase 1`!**

---

### Nghỉ giải lao (Phút 130–140)

---

### CP4 — Phase 2: Tracking khúc `4–9` & nối `gid` (Phút 140–225)

1. **Phút 140–150 — Tạo task `P2` (ĐỢI commit `Phase 1` của STT 1, sau đó làm SONG SONG):**
   - Kéo code và tự chạy lệnh ghép Phase 1 để sinh `nhom_p1.zip` trên máy bạn:
     ```powershell
     git pull --rebase origin main
     python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
     ```
   - Mở CVAT → **Tasks → + → Create from backup** → chọn `nhom_p1.zip` → **đổi tên ngay thành `P2`**.
2. **Phút 150–165 — PHẦN A: Gộp Track (`M`) trong khúc `4–9` (LÀM SONG SONG NGAY, KHÔNG CẦN ĐỢI `gid` CỦA STT 1!):**
   - Với từng vật xuất hiện ≥ 2 frame trong frame `4–9`: bấm `M` → click khối của vật ở từng frame (`F` sang frame sau) → bấm `M` để gộp thành `CUBOID TRACK` (không dùng `Group (G)`).
   - Vật khuất hẳn rồi hiện lại: gộp chung 1 Track, bật **Occluded (`Q`)** ở frame nội suy; ra khỏi vùng gán bật **Outside (`O`)**.
   - Vật chỉ xuất hiện ở 1 frame (ví dụ mới vào tại frame `9` hoặc vừa rời tại frame `4`): giữ nguyên `CUBOID SHAPE`.
   - Bật **Color by → Instance** kiểm tra độ mượt của các Track trong khúc `4–9`.
3. **Phút 165–175 — PHẦN B: Điền `gid` (ĐỢI bảng `gid` frame `4` từ STT 1):**
   - Nhận danh sách `gid` tại **frame gối `4`** từ **STT 1 (Bảo)** (và số `gid` lớn nhất STT 1 đã dùng).
   - Mở `DETAILS` của từng Track (và cả `CUBOID SHAPE` 1-frame):
     - Vật đã có mặt ở **frame `4`**: điền **chính xác `gid` cũ** từ STT 1.
     - Vật **mới xuất hiện từ frame `5–9`**: cấp `gid` mới là số nguyên dương liên tiếp tiếp theo (không thêm số `0` ở đầu).
   - **NGAY KHI ĐIỀN XONG (chậm nhất phút 175):** gửi bảng các `gid` mới bạn cấp + **toàn bộ `gid` xuất hiện ở frame gối `9`** (kèm lớp, mô tả ngắn, `frame_dau`) cho **STT 3 (Khanh)** để Khanh điền khúc `9–15` và cập nhật `SO_ID.csv`.
4. **Xuất bản gốc & bản nộp Phase 2:**
   - `Ctrl+S` → Backup Task `P2` → tải `.zip` → giải nén **ngoài repo** (ví dụ `C:\Temp\p2_kien\`).
   - Copy `annotations.json` vào **CẢ HAI VỊ TRÍ**:
     - `nop_bai/p2/2.json`
     - `nop_bai/p2/goc/2.json` *(**CẤM SỬA LẠI FILE NÀY!**)*
   - Commit & push:
     ```powershell
     git pull --rebase origin main
     git add nop_bai/p2/2.json nop_bai/p2/goc/2.json
     git commit -m "Phase 2: submit STT 2 (frames 4-9) and original backup"
     git push origin main
     ```
5. **Phút 200–225 — Xử lý lỗi `khac_biet_p2.csv` (ĐỢI STT 1 chạy `ghep.py --track`):**
   - Nếu `khac_biet_p2.csv` có lỗi liên quan khúc `4–9` hoặc frame gối `4`, `9` (`khác gid`, `thiếu gid`, `một gid cho hai khối`, `một gid có nhiều lớp`), sửa trên `P2` → xuất lại **chỉ ghi đè `nop_bai/p2/2.json`** (giữ nguyên `goc/`) → commit & push.
   - Ghi thêm các quyết định xử lý ca khó Phase 2 (nếu có, ví dụ vật ra khỏi vùng rồi quay lại) vào `QUYET_DINH.md`.

---

### CP5 — Báo cáo & nộp bài trên LMS (Phút 225–240)

1. **Phút 225–232 (SONG SONG):**
   - Rà soát lần cuối `QUYET_DINH.md` (đảm bảo ghi đủ ca khó của cả 2 phase; phối hợp gửi 3 ca khó nhất cho STT 4 đưa vào `group_report.md`).
   - Hoàn thiện báo cáo cá nhân `report/team/2A202603090_HoTrungKien.md` (điền mục 3 và mục 5, xóa hết dấu `...`).
   - Commit & push:
     ```powershell
     git pull --rebase origin main
     git add QUYET_DINH.md report/team/2A202603090_HoTrungKien.md
     git commit -m "CP5: finalize QUYET_DINH.md and STT 2 individual report"
     git push origin main
     ```
2. **Phút 237–240 — Nộp bài trên LMS (BẮT BUỘC TỰ NỘP):**
   - Sau khi STT 1 xác nhận `kiem_tra.py --phase 2 --so-nguoi 4` đạt `0 lỗi` và đã push cuối, mở link repo trong cửa sổ ẩn danh để kiểm tra.
   - **Tự dán link repo public của nhóm lên LMS bằng tài khoản cá nhân** trước deadline.
