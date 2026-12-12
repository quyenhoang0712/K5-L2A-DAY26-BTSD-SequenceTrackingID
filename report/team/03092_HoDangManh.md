# Báo cáo cá nhân — Hồ Đăng Mạnh

## 1. Thông tin thành viên

- Họ tên: Hồ Đăng Mạnh
- MSSV: 202603092
- Email: Chưa cung cấp
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): 9–15
- Vai trò trong nhóm: Giữ sổ ID
- Nhóm / Level: BTSD / L2A

## 2. Phần việc phụ trách

Theo phân công ban đầu trong `TEAM.md`, em phụ trách khúc frame 9–15 và giữ vai trò giữ sổ id. Theo dõi việc cấp và bàn giao GID, kiểm tra cùng vật thể giữ nguyên lớp và ID xuyên suốt sequence. Rà trạng thái Outside, liên kết các vật bị che khuất và đối chiếu frame gối 9, 15.

Theo kế hoạch kiểm chéo vòng tròn, em kiểm tra khúc của Phạm Gia Bách (frame 15–24); người được phân công kiểm tra khúc của em là Hoàng Kim Chi. Đây là phân công, chưa phải xác nhận đã hoàn thành kiểm chéo độc lập.

## 3. Đóng góp cụ thể

### Hiệu chỉnh (frame 0 và 12)

Nhiệm vụ tại frame 0 và 12 là thống nhất cách nhận biết vật thể để khi chuyển sang Tracking không cấp ID theo vị trí đơn thuần. Chưa có bản gán độc lập hoặc biên bản calibration riêng của em.

### Phase 1 (cuboid)

Khúc 9–15 có 75 Cuboid trước QC và 74 Cuboid sau QC. Đây là dữ liệu tách từ task chung. Cần xác nhận lớp, hướng và kích thước tại frame gối 9 và 15 trước khi bàn giao Track.

### Kiểm chéo & sửa lỗi

Nhiệm vụ kiểm chéo là rà khúc của Bách, đặc biệt tính nhất quán ID tại frame 15 và các vật xuất hiện tiếp về cuối sequence. Chưa có nhật ký kiểm chéo riêng của em. Kết quả nhóm cho thấy lỗi ghép Phase 2 giảm từ 6 xuống 0.

### Phase 2 (tracking & `gid`)

Khúc 9–15 có 13 Track và 74 Cuboid hiện diện. Sổ ID của nhóm có 18 dòng, tương ứng 18 GID duy nhất ở bản cuối. Ca cần ghi nhớ là Van và Car từng dùng chung GID 16; Car được đổi sang GID 18. Cột người cấp trong sổ ID cần điền theo người thực hiện thật, không tự quy cho người giữ sổ.

| Hạng mục trong khúc phụ trách | Số liệu |
|---|---:|
| Cuboid Phase 1 trước QC | 75 |
| Cuboid Phase 1 sau QC | 74 |
| Thay đổi ròng | -1 |
| Cuboid Phase 2 trước sửa GID | 74 |
| Cuboid Phase 2 sau sửa GID | 74 |
| Track Phase 2 trước sửa GID | 13 |
| Track Phase 2 sau sửa GID | 13 |

Số liệu là kết quả trích từ task chung theo khúc được giao, bao gồm frame gối nếu có; không đại diện cho số nhãn hoặc Track em tự tạo độc lập. Kết quả QC chung được dùng để tham khảo, không quy thành thành tích cá nhân khi thiếu nhật ký.

## 4. Bằng chứng

- Bản trước QC: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`.
- Bản sau QC: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`.
- Nhãn nhóm: `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`.
- Hồ sơ: `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`.
- Báo cáo kiểm tra ghép: `khac_biet_p1_before.csv`, `khac_biet_p1.csv`, `khac_biet_p2_before.csv`, `khac_biet_p2.csv`.
- Commit Phase 1: `d1e7463`.

Các file trước/sau QC được tách từ task CVAT chung. Bản Phase 1 trước QC đã được chuyển đổi từ Datumaro; không coi là bản gán độc lập của cá nhân.

## 5. Tự đánh giá và bài học rút ra

GID phải đại diện cho một vật thể vật lý, không phải một lớp hay một khối tại một frame. Cùng ID nhưng hai vật xuất hiện đồng thời là dấu hiệu lỗi nghiêm trọng. Em cần xác nhận các liên kết, mô tả nhận dạng vật thể và bổ sung thông tin người cấp ID thực tế.

Phần tự đánh giá trên là nội dung dự thảo theo vai trò và kết quả của nhóm. Thành viên cần xác nhận lại, bổ sung email và những thao tác thực tế đã thực hiện trước khi nộp báo cáo cá nhân.
