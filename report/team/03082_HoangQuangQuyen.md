# Báo cáo cá nhân — Hoàng Quang Quyền

## 1. Thông tin thành viên

- Họ tên: Hoàng Quang Quyền
- MSSV: 202603082
- Email: Chưa cung cấp
- STT trong nhóm (khớp `1.json`): 1
- Khúc phụ trách (frame): 0–4
- Vai trò trong nhóm: Trưởng nhóm
- Nhóm / Level: BTSD / L2A

## 2. Phần việc phụ trách

Theo phân công ban đầu trong `TEAM.md`, em phụ trách khúc frame 0–4 và giữ vai trò trưởng nhóm. Điều phối phân công bốn thành viên, quản lý các phiên bản nhãn, tổng hợp QC, duy trì sổ quyết định và tích hợp dữ liệu để nộp bài. Trong khúc 0–4, trọng tâm là các vật gần giới hạn phạm vi và ca Cyclist ở đầu sequence.

Theo kế hoạch kiểm chéo vòng tròn, em kiểm tra khúc của Hoàng Kim Chi (frame 4–9); người được phân công kiểm tra khúc của em là Phạm Gia Bách. Đây là phân công, chưa phải xác nhận đã hoàn thành kiểm chéo độc lập.

## 3. Đóng góp cụ thể

### Hiệu chỉnh (frame 0 và 12)

Theo sổ quyết định chung, em đã ghi nhận ca Van ở frame 0 (41,29 m ước lượng) và Cyclist ở frame 0–1 (chiều dài 1,14 m). Chưa có kết quả gán độc lập của em tại frame 0 và 12.

### Phase 1 (cuboid)

Em đã thực hiện các lệnh lưu phiên bản, kiểm tra cấu trúc và push Phase 1 (commit `d1e7463`). Khúc đầu có 79 Cuboid trước QC, 78 sau QC. Đây là số nhãn của khúc được tách từ task chung, không phải số nhãn em tự vẽ.

### Kiểm chéo & sửa lỗi

Em đã chạy QC và ghi nhận 5 cờ ưu tiên giảm xuống 0 trên bộ nhãn chung. Đã kiểm tra mapping, số frame và cấu trúc hồ sơ. Việc kiểm chéo riêng khúc của Chi cần bổ sung nhật ký thực hiện.

### Phase 2 (tracking & `gid`)

Em đã chạy kiểm tra Track/GID, xác định Van và Car dùng chung GID 16, xác nhận bản backup cuối có 18 GID duy nhất và xuất báo cáo ghép trước/sau. Khúc của em có 16 Track và 78 Cuboid hiện diện. Chưa có nhật ký riêng về thao tác Merge từng Track.

| Hạng mục trong khúc phụ trách | Số liệu |
|---|---:|
| Cuboid Phase 1 trước QC | 79 |
| Cuboid Phase 1 sau QC | 78 |
| Thay đổi ròng | -1 |
| Cuboid Phase 2 trước sửa GID | 78 |
| Cuboid Phase 2 sau sửa GID | 78 |
| Track Phase 2 trước sửa GID | 16 |
| Track Phase 2 sau sửa GID | 16 |

Số liệu là kết quả trích từ task chung theo khúc được giao, bao gồm frame gối nếu có; không đại diện cho số nhãn hoặc Track em tự tạo độc lập. Kết quả QC chung được dùng để tham khảo, không quy thành thành tích cá nhân khi thiếu nhật ký.

## 4. Bằng chứng

- Bản trước QC: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`.
- Bản sau QC: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`.
- Nhãn nhóm: `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`.
- Hồ sơ: `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`.
- Báo cáo kiểm tra ghép: `khac_biet_p1_before.csv`, `khac_biet_p1.csv`, `khac_biet_p2_before.csv`, `khac_biet_p2.csv`.
- Commit Phase 1: `d1e7463`.

Các file trước/sau QC được tách từ task CVAT chung. Bản Phase 1 trước QC đã được chuyển đổi từ Datumaro; không coi là bản gán độc lập của cá nhân.

## 5. Tự đánh giá và bài học rút ra

Từ vai trò trưởng nhóm, bài học cần rút ra là phân biệt kiểm tra cấu trúc với chất lượng nhãn, khóa phiên bản sau mỗi phase và quản lý GID tập trung. Số lỗi ghép giảm không đủ để kết luận mọi Track đều đúng danh tính. Em cần bổ sung bằng chứng calibration độc lập và phân công kiểm chéo theo từng thành viên.

Phần tự đánh giá trên là nội dung dự thảo theo vai trò và kết quả của nhóm. Thành viên cần xác nhận lại, bổ sung email và những thao tác thực tế đã thực hiện trước khi nộp báo cáo cá nhân.
