# Báo cáo nhóm — Day 26: Sequence Tracking & ID

## 1. Thông tin nhóm

- Tên nhóm: BTSD
- Lớp / Level: L2A
- Số thành viên: 4
- Nhóm trưởng: Hoàng Quang Quyền — 202603082
- Repo: [K5-L2A-DAY26-BTSD-SequenceTrackingID](https://github.com/quyenhoang0712/K5-L2A-DAY26-BTSD-SequenceTrackingID/tree/quyen-day26)
- Dữ liệu: 25 frame LiDAR và ảnh camera đồng bộ, frame 0–24, từ bộ dữ liệu Day 26.
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md).

| STT | Thành viên | MSSV | Frame | Vai trò theo phân công |
|---:|---|---|---|---|
| 1 | Hoàng Quang Quyền | 202603082 | 0–4 | Trưởng nhóm; điều phối, tích hợp và kiểm tra kết quả |
| 2 | Hoàng Kim Chi | 202603172 | 4–9 | Giữ guideline; rà phạm vi, lớp và thuộc tính |
| 3 | Hồ Đăng Mạnh | 202603092 | 9–15 | Giữ sổ ID; rà liên kết Track và GID |
| 4 | Phạm Gia Bách | 202603085 | 15–24 | QC, báo cáo; kiểm hướng và kích thước |

## 2. Quy trình phối hợp và hiệu chỉnh

Mục tiêu của nhóm là xây dựng bộ Cuboid 3D đúng phạm vi gán nhãn, sau đó liên kết cùng một vật thể qua các frame thành Track có GID nhất quán. Nhóm sử dụng một task CVAT chung; dữ liệu trước và sau QC được tách theo bốn khúc frame để quản lý hồ sơ. Các frame 4, 9 và 15 là frame gối. Đây là quy trình thực tế khác với việc từng thành viên tạo bộ nhãn độc lập.

**Hiệu chỉnh guideline.** Nhóm sử dụng các quy tắc đã ghi trong `QUYET_DINH.md`: vật phải nhìn thấy trên ảnh camera, khoảng cách tối đa 40 m, tối thiểu 10 điểm LiDAR; Cuboid bao đủ vật thể và có đáy phù hợp mặt đường; phân biệt Pedestrian và Cyclist theo hành vi. Phase 1 sử dụng Shape chưa gán GID; Phase 2 liên kết vật thể và quản lý GID. Chưa có số liệu bất đồng từ bốn lượt gán độc lập tại frame 0 và 12, vì vậy không báo cáo kết quả calibration độc lập hay tỷ lệ đồng thuận giữa annotator.

**Phase 1 — Cuboid.** Nhóm sử dụng bản nhãn đề xuất, hiệu chỉnh và sửa tay trên CVAT. Số Cuboid qua các phiên bản:

| Phiên bản | Cuboid | Ghi chú |
|---|---:|---|
| V0 | 178 | Bản Auto Label |
| V1 | 196 | Bản Auto Fix |
| Manual (`ahihi.zip`) | 262 | Bản sau sửa tay, trước QC ưu tiên |
| Manual V2 (`ahuhu.zip`) | 259 | Bản sau QC ưu tiên, đủ 25 frame |

So với V1, bản Manual tăng ròng 66 Cuboid, trong đó tăng 61 Pedestrian. Sau lượt rà ưu tiên, số nhãn giảm ròng 3 (1 Van và 2 Pedestrian). Kiểm tra lại LiDAR, Range, Camera và Dimension cho kết quả 5 cờ xuống 0. Bản Phase 1 cuối được lưu dưới dạng CVAT Backup, gồm 259 Shape, không có Track. Commit Phase 1: `d1e7463`; script kiểm tra hồ sơ trả về 0 lỗi, 0 cảnh báo.

| Lớp | V0 | V1 | Manual | Phase 1 cuối |
|---|---:|---:|---:|---:|
| Car | 59 | 55 | 57 | 57 |
| Van | 0 | 21 | 23 | 22 |
| Truck | 0 | 0 | 0 | 0 |
| Pedestrian | 106 | 107 | 168 | 166 |
| Cyclist | 13 | 13 | 14 | 14 |
| **Tổng** | **178** | **196** | **262** | **259** |

**Phase 2 — Sequence Tracking và GID.** Bản tracking đề xuất tự động ban đầu có 22 Track dự kiến, 259 Cuboid và 88 dòng cảnh báo (86 có cờ thay đổi kích thước, 6 có cờ nghi nhầm ID, trong đó 4 dòng có cả hai). Nhóm tiếp tục thao tác trên CVAT; backup trước sửa trùng GID có 18 Track và 17 GID duy nhất. Sau khi tách GID của Car khỏi Van, backup cuối có 18 Track, 18 GID duy nhất, không thiếu GID và không trùng GID. Số Cuboid hiển thị theo hàm xử lý của công cụ ghép là 259 trên 25 frame, khớp số lượng từng frame với Phase 1. Việc sử dụng đề xuất tự động cần đối chiếu phạm vi cho phép của coach, đặc biệt đối với Tracking; không mô tả bản đề xuất là kết quả gán hoàn toàn thủ công.

| Lớp | Số Track cuối |
|---|---:|
| Pedestrian | 11 |
| Car | 5 |
| Cyclist | 1 |
| Van | 1 |
| Truck | 0 |
| **Tổng** | **18** |

## 3. Số liệu bất đồng trước và sau xử lý

Số liệu dưới đây lấy từ các CSV do hàm `ghep` của `tools/ghep.py` xuất khi kiểm tra bốn khúc frame trước và sau QC.

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 0 | 0 | Không phát hiện bất đồng tại frame gối |
| Phase 2 (`khac_biet_p2.csv`) | 6 | 0 | Một GID cho hai khối (5); một GID có nhiều lớp (1) |

Bản trước QC được lưu trong `khac_biet_p1_before.csv` và `khac_biet_p2_before.csv`. Kết quả Phase 2 giảm 6/6 dòng lỗi ghép, tương ứng 100% số lỗi thuộc phép kiểm tra này. Phase 1 có 0 bất đồng ở cả hai thời điểm vì các khúc được tách từ cùng phiên bản chung; không tính đây là bằng chứng đồng thuận độc lập.

**QC hình học Phase 1:** Trên bản Manual 262 Cuboid, QC cơ bản phát hiện một Cuboid Pedestrian có 6 điểm LiDAR. QC chuyên sâu phát sinh 164 cờ trên 139 Cuboid, gồm 112 Position, 47 Elevation, 2 Dimension, 1 Range, 1 LiDAR, 1 Camera; 3 HIGH và 161 MEDIUM. Không có cờ Yaw hoặc Duplicate theo ngưỡng đã dùng. Sau sửa, bốn nhóm QC ưu tiên LiDAR, Range, Camera và Dimension đều không còn cờ. Position và Elevation chưa có số liệu tái kiểm tra toàn bộ; các cảnh báo heuristic không mặc nhiên là lỗi thật. Range và Camera dùng calibration ước lượng, không phải phép đo chuẩn đối chứng.

**QC Tracking Phase 2:** Backup cuối không còn GID trùng hoặc thiếu, giữ 259 Cuboid hiện diện theo `tools/ghep.py`. Kết quả này xác nhận cấu trúc và số lượng, chưa chứng minh mọi liên kết đúng vật thể hoặc mọi kích thước/yaw đã nhất quán. Không sử dụng 88 cờ của bản draft 22 Track như số lỗi của bản cuối 18 Track vì cách cấp ID đã thay đổi.

## 4. Ba ca khó nhất

1. **Frame 0 — Van, khoảng cách gần ngưỡng 40 m.** QC báo khoảng cách ước lượng 41,29 m. Cần phân biệt xe thực sự ngoài phạm vi với sai số calibration. Quy tắc chốt là chỉ giữ vật đủ điều kiện phạm vi; bản sau sửa không còn cờ Range. Số Van giảm ròng một, nhưng chưa có log đối chiếu từng thao tác để khẳng định chính xác khối bị xóa.
2. **Frame 6 — Pedestrian có 6 điểm LiDAR.** Cuboid không đạt ngưỡng tối thiểu 10 điểm bên trong. Cách xử lý là đối chiếu cụm điểm và ảnh camera; chỉnh nếu khối đặt lệch hoặc loại nếu vật không đủ điểm. Sau QC ưu tiên, không còn Cuboid bị cờ LiDAR. Không nới khối chỉ để đạt số điểm.
3. **Frame 18–22 — Van và Car trùng GID 16.** Hai Track khác lớp cùng tồn tại trên năm frame, tạo 5 lỗi một GID cho hai khối và 1 lỗi GID có nhiều lớp. Nhóm giữ GID 16 cho Van (frame 1–22) và đổi Car (frame 18–24) sang GID 18. Sau sửa, 18 GID đều duy nhất và công cụ ghép không còn báo lỗi.

Ca bổ sung: Cyclist ở frame 0–1 có chiều dài 1,14 m, thấp hơn khoảng tham khảo của QC 0,06 m; phải rà cả người và xe đạp, không coi ngưỡng tham khảo là giới hạn cứng của guideline. Bản cuối không còn cờ Dimension theo phép kiểm tra ưu tiên.

## 5. Tổng hợp đóng góp

| Thành viên | Khúc frame | Cuboid P1 trước QC | Cuboid P1 sau QC | Track P2 sau QC | Nhiệm vụ theo phân công |
|---|---|---:|---:|---:|---|
| Quyền | 0–4 | 79 | 78 | 16 | Điều phối, lưu phiên bản, chạy QC, tích hợp và bàn giao |
| Chi | 4–9 | 81 | 79 | 16 | Rà guideline, thuộc tính và điều kiện gán nhãn |
| Mạnh | 9–15 | 75 | 74 | 13 | Rà liên kết Track, GID và sổ ID |
| Bách | 15–24 | 63 | 63 | 10 | Rà kích thước, yaw, QC và tổng hợp báo cáo |

Do frame gối được lưu trong hai khúc, không cộng các cột này để suy ra số vật thể hoặc số Track duy nhất của nhóm. Các số liệu là số nhãn có trong phạm vi được giao, không phải số nhãn mỗi người tự tạo.

Kế hoạch kiểm chéo: Quyền kiểm Chi; Chi kiểm Mạnh; Mạnh kiểm Bách; Bách kiểm Quyền. Chưa có đủ nhật ký xác nhận bốn lượt kiểm chéo độc lập đã được thực hiện. Báo cáo cá nhân trình bày phạm vi, nhiệm vụ được giao, bằng chứng dữ liệu và phần cần thành viên xác nhận; không quy công việc chung thành đóng góp cá nhân chưa có chứng cứ.

Các file `goc/` Phase 1 được chuyển đổi từ Datumaro trước QC; phép đối chiếu mapping với backup thực tế cho 0 lỗi, 0 shape không khớp và sai khác tọa độ tối đa khoảng 0,004993 trong lần kiểm tra. Phase 2 `goc/` tách từ backup trước sửa GID. Đây là các snapshot trước/sau QC của task chung, không phải bốn bản gốc gán nhãn độc lập.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Nhóm đề xuất chuẩn hóa quy tắc phân biệt Car/Van, ngưỡng điểm LiDAR, cách xử lý vật bị che khuất và giới hạn phạm vi ngay ở buổi calibration. Cần ghi nhận các quyết định bằng frame, lớp, tọa độ và ảnh minh họa để các thành viên có thể tái kiểm tra. Với Tracking, cần cấp GID theo một sổ chung, kiểm tra tính duy nhất trên mỗi frame, lớp không thay đổi và trạng thái Outside khi vật rời phạm vi. Cần rà kích thước và hướng theo cùng một vật thể thay vì chỉ dựa trên số lượng Cuboid. Khi dùng ngưỡng QC heuristic, nên lưu quyết định xác nhận lỗi thật hoặc cờ nhầm để giảm sửa quá mức.

Nếu thực hiện lại, nhóm nên lưu riêng bản gán độc lập của từng annotator trước kiểm chéo, tổ chức calibration tại frame 0 và 12, kiểm chéo theo vòng đã phân công và lưu bản sau sửa. Chỉ báo cáo mức cải thiện đồng thuận khi có các bộ nhãn độc lập phù hợp. Cần hoàn tất việc xác nhận Position, Elevation, các liên kết ID và kích thước/yaw trên bản Tracking cuối; bổ sung người cấp GID thực tế trong `SO_ID.csv`. Các kết quả hiện có không thay thế việc chấm theo toàn bộ rubric.
