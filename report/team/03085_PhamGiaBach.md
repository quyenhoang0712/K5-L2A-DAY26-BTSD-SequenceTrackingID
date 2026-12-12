# Báo cáo cá nhân — Phạm Gia Bách

## 1. Thông tin thành viên

- Họ tên: Phạm Gia Bách
- MSSV: 202603085
- Email: Chưa cung cấp
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): 15–24
- Vai trò trong nhóm: QC, báo cáo, kiểm hướng và kích thước
- Nhóm / Level: BTSD / L2A

## 2. Phần việc phụ trách

Theo phân công ban đầu trong `TEAM.md`, em phụ trách khúc frame 15–24 và giữ vai trò qc, báo cáo, kiểm hướng và kích thước. Rà hình học Cuboid trên Top, Side và Front View; kiểm tra hướng, kích thước, vị trí đáy và độ khít. Tổng hợp kết quả QC và các trường hợp khó; phối hợp kiểm tra Track ở cuối sequence và frame gối 15.

Theo kế hoạch kiểm chéo vòng tròn, em kiểm tra khúc của Hoàng Quang Quyền (frame 0–4); người được phân công kiểm tra khúc của em là Hồ Đăng Mạnh. Đây là phân công, chưa phải xác nhận đã hoàn thành kiểm chéo độc lập.

## 3. Đóng góp cụ thể

### Hiệu chỉnh (frame 0 và 12)

Nhiệm vụ hiệu chỉnh là thống nhất cách đặt Cuboid theo kích thước thật và hướng vật thể tại frame 0 và 12. Chưa có kết quả gán độc lập của em để tính chênh lệch kích thước và yaw tại hai frame này.

### Phase 1 (cuboid)

Khúc 15–24 có 63 Cuboid ở cả bản trước và sau QC ưu tiên. Không thay đổi số lượng không có nghĩa là toàn bộ hình học đã đúng. Các cờ Position và Elevation vẫn phải được đối chiếu trực quan, đặc biệt khi nhiều người đứng gần nhau.

### Kiểm chéo & sửa lỗi

Nhiệm vụ kiểm chéo là rà khúc của Quyền và hỗ trợ tổng hợp trường hợp Van gần ngưỡng phạm vi, Cyclist có kích thước nhỏ. QC nhóm trước sửa có 164 cờ, trong đó 112 Position và 47 Elevation; chưa có kết quả xác minh toàn bộ hoặc nhật ký kiểm chéo cá nhân của em.

### Phase 2 (tracking & `gid`)

Khúc 15–24 có 10 Track và 63 Cuboid hiện diện. Tại frame 18–22, Van và Car từng trùng GID 16; bản cuối giữ Van GID 16 và Car GID 18. Cần kiểm tra độ nhất quán kích thước, yaw và trạng thái Outside. Chưa có nhật ký riêng về thao tác Merge hoặc chỉnh Track của em.

| Hạng mục trong khúc phụ trách | Số liệu |
|---|---:|
| Cuboid Phase 1 trước QC | 63 |
| Cuboid Phase 1 sau QC | 63 |
| Thay đổi ròng | +0 |
| Cuboid Phase 2 trước sửa GID | 63 |
| Cuboid Phase 2 sau sửa GID | 63 |
| Track Phase 2 trước sửa GID | 10 |
| Track Phase 2 sau sửa GID | 10 |

Số liệu là kết quả trích từ task chung theo khúc được giao, bao gồm frame gối nếu có; không đại diện cho số nhãn hoặc Track em tự tạo độc lập. Kết quả QC chung được dùng để tham khảo, không quy thành thành tích cá nhân khi thiếu nhật ký.

## 4. Bằng chứng

- Bản trước QC: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`.
- Bản sau QC: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`.
- Nhãn nhóm: `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`.
- Hồ sơ: `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`.
- Báo cáo kiểm tra ghép: `khac_biet_p1_before.csv`, `khac_biet_p1.csv`, `khac_biet_p2_before.csv`, `khac_biet_p2.csv`.
- Commit Phase 1: `d1e7463`.

Các file trước/sau QC được tách từ task CVAT chung. Bản Phase 1 trước QC đã được chuyển đổi từ Datumaro; không coi là bản gán độc lập của cá nhân.

## 5. Tự đánh giá và bài học rút ra

Cảnh báo hình học là đầu mối để rà soát, không phải kết luận nhãn sai. Cần đối chiếu ảnh camera và ba góc nhìn Point Cloud, tránh nới Cuboid để đạt số điểm hoặc sửa kích thước chỉ để giảm cờ. Em cần xác nhận phần QC và báo cáo thực tế trước khi nộp.

Phần tự đánh giá trên là nội dung dự thảo theo vai trò và kết quả của nhóm. Thành viên cần xác nhận lại, bổ sung email và những thao tác thực tế đã thực hiện trước khi nộp báo cáo cá nhân.
