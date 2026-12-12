# Sổ quyết định

## Quy tắc áp dụng từ GUIDELINE.md

- Chỉ gán vật nhìn thấy trong ảnh camera.
- Khoảng cách tối đa 40 m.
- Tối thiểu 10 điểm LiDAR.
- Không gán vật hoàn toàn ngoài vùng nhìn camera.
- Vật bị che một phần vẫn vẽ theo kích thước thật.
- Cuboid ôm sát thân vật, đáy chạm mặt đường.
- Hướng Cuboid chỉ về đầu xe hoặc mặt người.
- Người dắt xe đạp: Pedestrian.
- Người đang ngồi trên xe đạp: Cyclist.
- Xe đạp không người: không gán.
- Phase 1 sử dụng Shape, để trống gid.
- Phase 2 sử dụng Track và gid thống nhất.
- Frame gối: 4, 9, 15.

## Quyết định sau hiệu chỉnh và kiểm chéo

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 0, Van | Khoảng cách 41,29 m ước lượng | Rà lại điều kiện phạm vi 40 m | Quyền |
| 2 | Frame 6, Pedestrian | Chỉ có 6 điểm trong Cuboid | Rà theo điều kiện tối thiểu 10 điểm LiDAR | Quyền |
| 3 | Frame 9, Pedestrian | Nghi ngoài vùng nhìn camera | Rà theo phạm vi camera | Quyền |
| 4 | Frame 0–1, Cyclist | Chiều dài 1,14 m | Rà kích thước bao đủ người và xe | Quyền |

## Kết quả QC

- Trước QC: 262 Cuboid.
- Sau QC: 259 Cuboid.
- Cảnh báo ưu tiên: 5 xuống 0.
- Nhóm sử dụng một task CVAT chung.
- Các file thành viên được tách theo khúc frame từ hai phiên bản chung.
- Bản goc được chuyển đổi từ Datumaro trước QC, không phải bản gán nhãn độc lập.
- Position và Elevation chưa được xác nhận toàn bộ.
