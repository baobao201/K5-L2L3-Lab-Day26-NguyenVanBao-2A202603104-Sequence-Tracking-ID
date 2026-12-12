# Guideline cá nhân — STT 1: Nguyễn Văn Bảo (Trưởng nhóm / Lead)

## 1. Hồ sơ & phạm vi công việc

- **Họ tên:** Nguyễn Văn Bảo (`@baobao201` · `2A202603104`)
- **STT:** `1`
- **Vai trò:** Trưởng nhóm (Lead)
- **Khúc phụ trách:** Frame `0–4` (gối **frame `4`** với STT 2 — Hồ Trung Kiên)
- **Kiểm chéo khúc của:** STT 2 — Hồ Trung Kiên (frame `4–9`)
- **SEED chuẩn nhóm:** `004` *(lưu làm quy ước chung nếu có bước setup cần seed)*
- **Tên task CVAT phải tạo:** `P1` (Phase 1), `P2` (Phase 2)
- **Các tệp bạn trực tiếp tạo / cập nhật:**
  - `TEAM.md` (đã khởi tạo), 3 tệp sổ ở gốc: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` (đã sao chép từ `mau/`)
  - `nop_bai/p1/1.json` và `nop_bai/p1/goc/1.json`
  - `nop_bai/p1/nhom.json` (copy từ `nhom_p1.json`)
  - `nop_bai/p2/1.json` và `nop_bai/p2/goc/1.json`
  - `nop_bai/p2/nhom.json` (copy từ `nhom_p2.json`)
  - `report/team/2A202603104_NguyenVanBao.md`

---

## 2. Tóm tắt phụ thuộc (Đợi ai / Ai đợi mình)

- **Ai đang đợi bạn:**
  - CP1: STT 2, 3, 4 đợi bạn mời collaborator và push khung repo ban đầu.
  - CP3 (phút 110): STT 4 đợi bạn push `nop_bai/p1/1.json` để kiểm chéo; cả nhóm đợi bạn chạy `tools/ghep.py` tạo `khac_biet_p1.csv`; cả nhóm đợi commit `Phase 1` của bạn để sang Phase 2.
  - CP4 (phút 150–165): **STT 2 và STT 3 đợi danh sách `gid` của bạn** (đặc biệt tại frame gối `4`) để nối tiếp dãy `gid`.
  - CP4 (phút 200): Cả nhóm đợi bạn chạy `tools/ghep.py ... --track` tạo `khac_biet_p2.csv`.
  - CP5 (phút 235): Cả nhóm đợi bạn push lần cuối sau khi `kiem_tra.py` báo `0 lỗi` để nộp link lên LMS.
- **Bạn phải đợi ai:**
  - CP2: Đợi STT 2 chốt `QUYET_DINH.md` rồi mới bắt đầu Phase 1.
  - CP3: Đợi đủ `nop_bai/p1/2.json`, `3.json`, `4.json` trước khi chạy `tools/ghep.py` Phase 1; đợi bản sửa của các thành viên trước khi ghép chốt `nop_bai/p1/nhom.json`.
  - CP4: Đợi đủ `nop_bai/p2/2.json`, `3.json`, `4.json` trước khi chạy `tools/ghep.py --track`; đợi STT 3 chốt `SO_ID.csv`.
  - CP5: Đợi đủ 3 báo cáo cá nhân còn lại, `group_report.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` trước khi chạy `kiem_tra.py --phase 2 --so-nguoi 4`.

---

## 3. Hướng dẫn chi tiết từng giai đoạn

### CP1 — Chuẩn bị & dựng khung nhóm (Phút 0–20)

1. **Kiểm tra repo & quyền truy cập (làm đầu tiên vì cả nhóm đợi):**
   - Xác nhận repo `K5-L2L3-Lab-Day26-NguyenVanBao-2A202603104-Sequence-Tracking-ID` đang ở chế độ **Public**.
   - Vào **Settings → Collaborators** mời đủ 3 thành viên: `@TrungKien0905`, `@o0DzeroK0o`, `@diepnguyentuan`.
   - Cấu hình email `noreply` nếu chưa đặt:
     ```powershell
     git config user.email "baobao201@users.noreply.github.com"
     ```
   - Kiểm tra `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`, `report/team/` và `guidelines/` rồi commit & push khung ban đầu:
     ```powershell
     git status --short
     git add TEAM.md QUYET_DINH.md SO_ID.csv KIEM_CHEO.md report/team/ guidelines/
     git commit -m "Setup team assignment, ledgers, and guidelines (SEED=004)"
     git push origin main
     ```
   - Nhắn link HTTPS repo cho STT 2, 3, 4 clone.
2. **Bật CVAT 2.81.0 (SONG SONG với cả nhóm):**
   - Mở Docker Desktop. Tại thư mục cài `cvat` trên máy:
     ```powershell
     git checkout v2.81.0
     docker compose up -d
     ```
   - Mở `http://localhost:8080`, bấm tên tài khoản (góc phải) → **About** → xác nhận `2.81.0`.
3. **Tạo task `P1` trên CVAT (SONG SONG):**
   - Vào **Tasks → + → Create from backup** → chọn tệp `cvat/d26_nhom_backup.zip`.
   - CVAT tạo task mặc định `d26v2-nhom-25` → **đổi tên ngay thành `P1`**.
   - Mở job kiểm tra: đủ point cloud + ảnh camera, 5 lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`), frame `0–24`, chưa có khối nào.

---

### CP2 — Hiệu chỉnh đồng thuận frame 0 & 12 (Phút 20–40)

1. **Phút 20–30 (SONG SONG):** Trong task `P1`, gán độc lập **frame 0** và **frame 12** (chế độ **Shape**, để trống `gid`).
2. **Phút 30–40 (ĐỒNG BỘ CẢ NHÓM):** Họp so sánh số vật, lớp, kích thước, hướng với 3 bạn còn lại. Thống nhất các ca khó để **STT 2 (Hồ Trung Kiên)** ghi vào `QUYET_DINH.md`.
3. Chốt xong, xóa khối ở frame 12 (giữ lại frame 0 vì frame 0 thuộc khúc `0–4` của bạn). Kéo `QUYET_DINH.md` về máy (`git pull --rebase origin main`).

---

### CP3 — Phase 1: Gán Cuboid, kiểm chéo, ghép & push mốc `Phase 1` (Phút 40–130)

1. **Phút 40–110 (SONG SONG):**
   - Trong task `P1`, gán cuboid chế độ **Shape** cho toàn bộ vật đủ điều kiện (thấy trong camera, ≤ 40 m, ≥ 10 điểm LiDAR) trên **frame `0`, `1`, `2`, `3`, `4`** (nhớ gán đủ cả **frame gối `4`**).
   - Soi đủ 3 hình chiếu (Top, Side, Front), đáy chạm mặt đường, đúng hướng mũi khối, điền `occlusion`, `truncated`, `uncertain`. **Để trống `gid`**.
   - Bấm `Ctrl+S` thường xuyên.
2. **Xuất bản gốc & bản nộp Phase 1 (xong khúc là làm ngay):**
   - Ở trang **Tasks**, menu task `P1` → **Backup Task** → tải file `.zip` ở trang **Requests**.
   - Giải nén file `.zip` ở **thư mục NGOÀI repo** (ví dụ `C:\Temp\p1_bao\`).
   - Copy tệp `annotations.json` vừa giải nén vào **CẢ HAI VỊ TRÍ**:
     - `nop_bai/p1/1.json`
     - `nop_bai/p1/goc/1.json` *(**CẤM SỬA LẠI FILE NÀY!**)*
   - Commit và push:
     ```powershell
     git pull --rebase origin main
     git add nop_bai/p1/1.json nop_bai/p1/goc/1.json
     git commit -m "Phase 1: submit STT 1 (frames 0-4) and original backup"
     git push origin main
     ```
3. **Phút 110–120 — Kiểm chéo khúc STT 2 (`4–9`) (ĐỢI STT 2 push `nop_bai/p1/2.json`):**
   - Soi khúc `4–9` của STT 2 (có thể xem trực tiếp trên `nhom_p1.zip` sau khi ghép lần 1) và gửi danh sách lỗi (frame, vật, vấn đề) cho **STT 4 (QC)** ghi vào `KIEM_CHEO.md`.
4. **Phút 110–120 — Ghép Phase 1 lần 1 (ĐỢI đủ 4 file `nop_bai/p1/1.json..4.json`):**
   - Kéo code và chạy lệnh ghép tại thư mục gốc repo:
     ```powershell
     git pull --rebase origin main
     python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
     ```
   - Gửi tệp `khac_biet_p1.csv` (qua chat nhóm, **không commit**) cho cả nhóm và **STT 4 (QC)** ghi nhận số dòng bất đồng ban đầu.
5. **Phút 120–125 — Sửa lỗi kiểm chéo & frame gối `4`:**
   - Trao đổi trực tiếp với **STT 2 (Hồ Trung Kiên)** xử lý mọi dòng bất đồng ở **frame `4`** trong `khac_biet_p1.csv` và sửa lỗi do **STT 4** góp ý khi kiểm chéo khúc `0–4` của bạn.
   - Sửa trên task `P1` → `Ctrl+S` → Backup Task → giải nén ngoài repo → **CHỈ ghi đè `nop_bai/p1/1.json`** (tuyệt đối không đụng `nop_bai/p1/goc/1.json`).
6. **Phút 125–130 — Ghép chốt & push commit `Phase 1` (ĐỢI STT 2, 3, 4 push bản sửa, BẮT BUỘC TRƯỚC PHÚT 130):**
   ```powershell
   git pull --rebase origin main
   python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
   ```
   - Kiểm tra `khac_biet_p1.csv` đã sạch lỗi (báo số dòng sau xử lý cho STT 4).
   - Copy `nhom_p1.json` thành `nop_bai/p1/nhom.json` (đúng tên `nhom.json`):
     ```powershell
     Copy-Item nhom_p1.json nop_bai/p1/nhom.json -Force
     ```
   - Chạy tự kiểm Phase 1:
     ```powershell
     python tools/kiem_tra.py --phase 1 --so-nguoi 4
     ```
   - Khi báo **`ĐẠT Phase 1: 0 lỗi`**, kiểm tra `git status --short` (không có `.zip`, `nhom_p1.json`, `khac_biet_p1.csv`) rồi commit **đúng lời nhắn `Phase 1`** và push:
     ```powershell
     git add nop_bai/p1/ TEAM.md QUYET_DINH.md KIEM_CHEO.md
     git commit -m "Phase 1"
     git push origin main
     ```
   - **LƯU Ý QUAN TRỌNG:** Sau commit này, **KHÔNG BAO GIỜ sửa thư mục `nop_bai/p1/` nữa!**

---

### Nghỉ giải lao (Phút 130–140)

---

### CP4 — Phase 2: Tracking, cấp `gid` đầu tiên & ghép `--track` (Phút 140–225)

1. **Phút 140–145 — Tạo task `P2` (SONG SONG):**
   - Bạn đã có sẵn `nhom_p1.zip` từ bước chốt Phase 1 (nếu cần tạo lại thì chạy lại lệnh `ghep.py` Phase 1).
   - Mở CVAT → **Tasks → + → Create from backup** → chọn `nhom_p1.zip` → **đổi tên ngay thành `P2`**.
2. **Phút 145–165 — Gộp Track & CẤP `gid` ĐẦU TIÊN cho khúc `0–4` (ƯU TIÊN LÀM NHANH VÌ STT 2 & 3 ĐANG ĐỢI):**
   - Với mỗi vật xuất hiện ≥ 2 frame trong khúc `0–4`: bấm `M` → click khối của vật đó qua lần lượt các frame (`F` sang frame sau) → bấm `M` để gộp thành `CUBOID TRACK` (không dùng `Group (G)`).
   - Vật khuất hẳn rồi hiện lại: gộp chung 1 Track, đặt **Occluded (`Q`)** ở frame nội suy; ra khỏi vùng gán đặt **Outside (`O`)**.
   - Vật chỉ xuất hiện ở đúng 1 frame: giữ nguyên `CUBOID SHAPE`, vẫn mở `DETAILS` điền `gid`.
   - Mở `DETAILS` của từng vật trong khúc `0–4`, điền `gid` là số nguyên dương liên tiếp **`1`, `2`, `3`, ...** (không thêm số `0` ở đầu).
   - Bật **Color by → Instance**, tua frame `0–4` kiểm tra không đổi màu bất thường.
   - **NGAY KHI GÁN XONG `gid` CHO KHÚC `0–4` (chậm nhất phút 165):** gửi bảng danh sách toàn bộ `gid` bạn vừa cấp (ghi rõ `gid`, lớp, mô tả ngắn, `frame_dau`, **đánh dấu rõ các vật có mặt tại frame gối `4`**) vào chat nhóm cho **STT 2 (Kiên)** tiếp nhận và **STT 3 (Khanh)** nhập vào `SO_ID.csv`.
3. **Xuất bản gốc & bản nộp Phase 2:**
   - `Ctrl+S` → Backup Task `P2` → tải `.zip` → giải nén **ngoài repo** (ví dụ `C:\Temp\p2_bao\`).
   - Copy `annotations.json` vào **CẢ HAI VỊ TRÍ**:
     - `nop_bai/p2/1.json`
     - `nop_bai/p2/goc/1.json` *(**CẤM SỬA LẠI FILE NÀY!**)*
   - Commit & push:
     ```powershell
     git pull --rebase origin main
     git add nop_bai/p2/1.json nop_bai/p2/goc/1.json
     git commit -m "Phase 2: submit STT 1 (frames 0-4) and original backup"
     git push origin main
     ```
4. **Phút 200–225 — Ghép Phase 2 (`--track`), sửa chỗ nối & chốt `nop_bai/p2/nhom.json` (ĐỢI đủ 4 file `nop_bai/p2/1..4.json`):**
   - Kéo code và chạy lệnh ghép `--track`:
     ```powershell
     git pull --rebase origin main
     python tools/ghep.py nop_bai/p2/1.json nop_bai/p2/2.json nop_bai/p2/3.json nop_bai/p2/4.json --goc cvat/d26_nhom_backup.zip --ra nhom_p2.zip --bao-cao khac_biet_p2.csv --track
     ```
   - Gửi `khac_biet_p2.csv` cho cả nhóm và **STT 4 (QC)** ghi nhận số dòng bất đồng ban đầu.
   - Sửa mọi lỗi liên quan đến khúc `0–4` hoặc frame gối `4` (nếu có) trên `P2` → xuất lại **chỉ ghi đè `nop_bai/p2/1.json`** (giữ nguyên `goc/`) → commit & push.
   - Khi cả nhóm đã sửa xong và push:
     ```powershell
     git pull --rebase origin main
     python tools/ghep.py nop_bai/p2/1.json nop_bai/p2/2.json nop_bai/p2/3.json nop_bai/p2/4.json --goc cvat/d26_nhom_backup.zip --ra nhom_p2.zip --bao-cao khac_biet_p2.csv --track
     ```
   - Xác nhận `khac_biet_p2.csv` sạch các lỗi `thiếu gid`, `khác gid`, `một gid cho hai khối`, `một gid có nhiều lớp`.
   - Mở `nhom_p2.zip` trong CVAT (**Create from backup**), bật **Color by → Instance**, tua đủ 25 frame (đặc biệt soi kỹ frame nối **`4`**, **`9`**, **`15`**) để chắc chắn mỗi vật giữ đúng 1 màu xuyên suốt.
   - Copy `nhom_p2.json` thành `nop_bai/p2/nhom.json`:
     ```powershell
     Copy-Item nhom_p2.json nop_bai/p2/nhom.json -Force
     ```
   - Commit & push `nop_bai/p2/nhom.json`.

---

### CP5 — Báo cáo, tự kiểm & nộp bài trên LMS (Phút 225–240)

1. **Phút 225–232 (SONG SONG):** Hoàn thiện báo cáo cá nhân `report/team/2A202603104_NguyenVanBao.md` (điền mục 3 và mục 5, xóa hết dấu `...`), commit & push.
2. **Phút 232–237 — Tự kiểm cuối cùng (ĐỢI STT 2, 3, 4 push xong báo cáo & sổ):**
   ```powershell
   git pull --rebase origin main
   python tools/kiem_tra.py --phase 2 --so-nguoi 4
   ```
   - Phải đạt **`ĐẠT Phase 2: 0 lỗi`**. Nếu còn `[FAIL]`, báo ngay thành viên phụ trách sửa và push lại.
   - Kiểm tra vệ sinh Git:
     ```powershell
     git status --short
     ```
     Đảm bảo không có tệp `.zip` ngoài `cvat/`, không có `data/pointcloud/`, `annotations.json`, `nhom_p*.json`, `khac_biet*.csv`.
   - Push lần cuối nếu có thay đổi.
3. **Phút 237–240 — Kiểm tra public & nộp LMS:**
   - Mở URL repo `https://github.com/baobao201/K5-L2L3-Lab-Day26-NguyenVanBao-2A202603104-Sequence-Tracking-ID` trong **cửa sổ ẩn danh** để chắc chắn đang `public` và đủ tệp.
   - **Tự nộp link repo lên LMS bằng tài khoản cá nhân** và nhắc STT 2, 3, 4 cùng nộp trước deadline.
