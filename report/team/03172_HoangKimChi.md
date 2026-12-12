# Báo cáo cá nhân — Hoàng Kim Chi

## 1. Thông tin thành viên

- Họ tên: Hoàng Kim Chi
- MSSV: 202603172
- Email: Chưa cung cấp
- STT trong nhóm (khớp `2.json`): 2
- Khúc phụ trách (frame): 4–9
- Vai trò trong nhóm: Giữ guideline
- Nhóm / Level: BTSD / L2A

## 2. Phần việc phụ trách

Theo phân công ban đầu trong `TEAM.md`, em phụ trách khúc frame 4–9 và giữ vai trò giữ guideline. Rà điều kiện gán nhãn theo guideline, phân biệt các lớp, kiểm tra số điểm LiDAR, phạm vi camera và các thuộc tính occlusion, truncated, uncertain. Phối hợp thống nhất quyết định tại frame gối 4 và 9.

Theo kế hoạch kiểm chéo vòng tròn, em kiểm tra khúc của Hồ Đăng Mạnh (frame 9–15); người được phân công kiểm tra khúc của em là Hoàng Quang Quyền. Đây là phân công, chưa phải xác nhận đã hoàn thành kiểm chéo độc lập.

## 3. Đóng góp cụ thể

### Hiệu chỉnh (frame 0 và 12)

Nhiệm vụ hiệu chỉnh là đối chiếu frame 0 và 12 để thống nhất điều kiện nhận hoặc loại vật thể và cách phân loại. Chưa có dữ liệu gán độc lập của em tại hai frame này.

### Phase 1 (cuboid)

Khúc 4–9 có 81 Cuboid trước QC và 79 Cuboid sau QC. Hai trường hợp trong phạm vi cần chú ý là Pedestrian frame 6 chỉ có 6 điểm LiDAR và Pedestrian frame 9 bị cờ ngoài FOV ước lượng. Cần kiểm tra bằng Point Cloud và ảnh camera trước khi kết luận.

### Kiểm chéo & sửa lỗi

Nhiệm vụ kiểm chéo là đối chiếu guideline trên khúc của Mạnh và thống nhất tại frame 9. Bộ nhãn nhóm sau sửa không còn cờ LiDAR, Range, Camera và Dimension. Chưa có nhật ký xác nhận các thao tác kiểm chéo hoặc chỉnh nhãn do em thực hiện.

### Phase 2 (tracking & `gid`)

Khúc 4–9 có 16 Track với 79 Cuboid hiện diện. Nhiệm vụ là bảo đảm các thuộc tính và lớp nhất quán khi vật thể đi qua frame gối. Bản cuối không còn lỗi ghép GID theo công cụ chính thức; chưa có log thao tác Tracking riêng của em.

| Hạng mục trong khúc phụ trách | Số liệu |
|---|---:|
| Cuboid Phase 1 trước QC | 81 |
| Cuboid Phase 1 sau QC | 79 |
| Thay đổi ròng | -2 |
| Cuboid Phase 2 trước sửa GID | 79 |
| Cuboid Phase 2 sau sửa GID | 79 |
| Track Phase 2 trước sửa GID | 16 |
| Track Phase 2 sau sửa GID | 16 |

Số liệu là kết quả trích từ task chung theo khúc được giao, bao gồm frame gối nếu có; không đại diện cho số nhãn hoặc Track em tự tạo độc lập. Kết quả QC chung được dùng để tham khảo, không quy thành thành tích cá nhân khi thiếu nhật ký.

## 4. Bằng chứng

- Bản trước QC: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`.
- Bản sau QC: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`.
- Nhãn nhóm: `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`.
- Hồ sơ: `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`.
- Báo cáo kiểm tra ghép: `khac_biet_p1_before.csv`, `khac_biet_p1.csv`, `khac_biet_p2_before.csv`, `khac_biet_p2.csv`.
- Commit Phase 1: `d1e7463`.

Các file trước/sau QC được tách từ task CVAT chung. Bản Phase 1 trước QC đã được chuyển đổi từ Datumaro; không coi là bản gán độc lập của cá nhân.

## 5. Tự đánh giá và bài học rút ra

Bài học từ dữ liệu là phải phân biệt quy tắc bắt buộc (10 điểm LiDAR, phạm vi 40 m) với ngưỡng tham khảo của QC hình học. Cờ camera có thể phụ thuộc calibration, do đó cần đối chiếu ảnh gốc. Em cần xác nhận phần công việc thực tế và ghi lại các trường hợp khó khi áp dụng guideline.

Phần tự đánh giá trên là nội dung dự thảo theo vai trò và kết quả của nhóm. Thành viên cần xác nhận lại, bổ sung email và những thao tác thực tế đã thực hiện trước khi nộp báo cáo cá nhân.
