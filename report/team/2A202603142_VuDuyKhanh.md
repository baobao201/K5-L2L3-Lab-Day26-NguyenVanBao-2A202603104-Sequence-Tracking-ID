# Báo cáo cá nhân — VuDuyKhanh-2A202603142

## 1. Thông tin thành viên

- **Họ tên:** Vũ Duy Khanh
- **MSSV:** `2A202603142`
- **GitHub / Email:** `@o0DzeroK0o` (`o0DzeroK0o@users.noreply.github.com`)
- **STT trong nhóm (khớp `<số>.json`):** `3` (`3.json`)
- **Khúc phụ trách (frame):** `9–15` (frame gối đầu vào: frame `9` với STT 2; frame gối đầu ra: frame `15` với STT 4)
- **Vai trò trong nhóm:** Giữ sổ ID (`SO_ID.csv`)

## 2. Phần việc phụ trách

- Giữ và quản lý `SO_ID.csv`: ghi nhận đầy đủ `gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap` cho toàn bộ vật xuyên suốt 25 frame, bảo đảm `gid` là số nguyên dương liên tiếp, không trùng, không sai lớp và khớp 100% với `nop_bai/p2/nhom.json`.
- Gán cuboid (Phase 1) và gộp Track + điền `gid` (Phase 2) cho khúc frame `9–15`.
- Kiểm chéo khúc của STT 4 (Nguyễn Tuấn Điệp, frame `15–24`) và phối hợp xử lý bất đồng tại hai frame gối `9` (với STT 2) và `15` (với STT 4).
- Ở Phase 2: nhận `gid` tại frame `9` từ STT 2, cấp `gid` mới liên tiếp cho vật mới xuất hiện trong frame `10–15`, bàn giao danh sách `gid` frame `15` cho STT 4.

## 3. Kết quả Phase 1 chờ kiểm chéo

Khúc 9–15 có **94 cuboid Shape** trong bản pre-label trước QC. Tất cả để trống `gid`. Bản sao lưu CVAT còn giữ 16 cuboid ở frame 0 để nhóm hiệu chỉnh. Frame 12 có 15 cuboid và đã nằm trong số 94 của khúc cá nhân.

| Frame | 9 (gối Kiên) | 10 | 11 | 12 | 13 | 14 | 15 (gối Điệp) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Số cuboid | 14 | 15 | 15 | 15 | 13 | 11 | 11 |

Theo lớp, khúc cá nhân gồm 19 Car, 14 Van, 56 Pedestrian và 5 Cyclist. Người ngồi trên xe đạp được gán một khối bao cả người và xe từ frame 9 đến 13. Xe đạp dựng cạnh cây bên phải không có người ngồi.

**Ca cần đối chiếu ở frame 9 và 15.** Xe đỏ-trắng phía trước được gán `Van` với `uncertain = có`. Ảnh chỉ cho thấy phần đuôi và các điểm LiDAR tập trung trên mặt sau, nên chiều dài là ước lượng. Bản STT 1 cũng dùng `Van` cho vật này ở frame 0. Xe con màu sẫm phía sau chiếc Mercedes có ít điểm do bị che, cần rà độ dài và hướng ở hai frame gối.

## 4. Bằng chứng và kiểm chứng

Hai tệp dưới đây đều lấy nguyên nội dung `annotations.json` từ cùng một bản **Backup Task** của CVAT trước khi sửa theo QC.

- [Bản gốc cá nhân](../../nop_bai/p1/goc/3.json)
- [Bản bàn giao cho Kiên kiểm chéo](../../nop_bai/p1/3.json)

Đã mở lại job sau khi nhập và đối chiếu đủ 110 Shape trong backup theo frame, lớp, tọa độ, kích thước và thuộc tính. Công cụ ghép của lab lọc đúng 94 Shape cho khúc 9–15. Khi ghép nhóm, frame 9 lấy từ STT 2 và frame 15 lấy từ STT 3.

## 5. Các phần còn chờ

- **QC khúc Điệp (15–24).** Chờ bản Phase 1 của STT 4 để đối chiếu từng vật, đặc biệt ở frame 15. Chưa ghi kết luận vào biên bản kiểm chéo.
- **Tracking và sổ ID.** Chờ bản ghép Phase 1 và các `gid` tại frame 9 từ Kiên. Sau khi nối track, Khanh bàn giao bảng `gid` frame 15 cho Điệp rồi đối chiếu sổ ID với bản ghép cuối.
