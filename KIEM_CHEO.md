# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | 4 → 1 | 0–4 | Toàn bộ 19 vật (`1.json`) | File đang lưu ở dạng 19 Track thay vì Shape; 2 chiếc Car ở `(15.6, 6.2)` và `(23.7, 6.1)` chỉ đặt 1 keyframe ở frame 0 nên sang frame 1–4 hộp bị đứng yên một chỗ | Chưa sửa |
| P1 | 4 → 1 | 0–4 | 5 Pedestrian ở `x < 0`: `(-6.5,-4.7)`, `(-6.6,-5.5)`, `(-17.0,-5.0)`, `(-17.1,-4.2)`, `(-11.2,20.2)` | Các cụm này nằm sau lưng xe ghi hình, không thấy trong ảnh camera 2D nên cần bỏ theo guideline | Chưa sửa |
| P1 | 4 → 1 | 0–1 | Van tại `(41.2, 3.2)` | Khoảng cách đang vượt mức 40 m (`41.3 m` ở frame 0 và `40.4 m` ở frame 1) | Chưa sửa |
| P1 | 4 → 1 | 0–4 | 11 Pedestrian và Van tại `(25.8, 0.2)` | Kích thước hơi bị rộng/dài: 11 Pedestrian dài `1.10 m` (tham khảo khoảng `0.60 m`), còn Van rộng tới `2.58 m` | Chưa sửa |
| P1 | 4 (QC) → 1–2 | 4 | 25 dòng lệch ở frame gối 4 (`khac_biet_p1.csv`) | Có 3 chỗ khác lớp (`Van/Car` tại `(28.7, 0.3)` và `(37.7, 3.5)`; `Pedestrian/Cyclist` tại `(25.5, 4.2)`), 16 chỗ lệch kích thước >15%, 3 chỗ lệch hướng >15°, 3 vật chỉ STT 2 gán; trong `2.json` có một Car ở `(30.0, 0.4)` dài tới `8.55 m` cần xem lại | Chưa sửa |
| P1 | 4 (QC) → 2–3 | 9 | 30 dòng lệch ở frame gối 9 (`khac_biet_p1.csv`) | Có 19 vật chỉ STT 2 gán (tọa độ frame 9 trông khá giống frame 0, nghi bị lệch frame) và 11 vật chỉ STT 3 gán | Chưa sửa |
| P1 | 4 (QC) → 3 | 9–15 | 110 shape (`3.json`) và Pedestrian tại `(50.1, -6.1)` | Toàn bộ 110 shape đang để `source: "auto"`, Khanh kiểm tra lại giúp để đảm bảo đúng quy định gán tay của bài lab; ngoài ra có 10 lượt Pedestrian xa hơn 40 m (ở frame 15 là `50.5 m`) nên bỏ bớt | Chưa sửa |
| P1 | 4 (QC) → 3–4 | 15 | 11 dòng lệch khớp vật ở frame gối 15 (`khac_biet_p1.csv`) | 3 Pedestrian ở `(30.9..31.2, -3.5..-5.0)` lệch hướng >15° (`-156.2°` so với `177.6°`); 8 vật lệch kích thước >15% gồm 6 Pedestrian, Car `(31.8, 6.6)` và Van `(38.3, 0.3)` — hai bên sẽ chốt lại cho khớp | Chưa sửa |
