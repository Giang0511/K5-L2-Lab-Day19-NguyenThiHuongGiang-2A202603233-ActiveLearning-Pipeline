# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt`.
- **Bộ test:** 30 ảnh, gồm 78 `car`, 13 `truck` và 10 `pedestrian` (101 box).
- **Cách chọn 20 ảnh vòng 0:** dùng `py tools/al.py init --seed 42`. Công cụ lấy mẫu trải đều các đoạn ghi; tôi giữ danh sách do công cụ tạo trong `selections/round0.txt`.
- **Quy ước tự thêm khi gán nhãn:** N/A — không ghi nhận quy ước bổ sung ngoài `docs/GUIDELINE.md`.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.715 | 0.816 | 0.792 | 0.804 | 0.872 | 0.550 | 0.722 |
| round0 | 20 | 0.555 | 0.742 | 0.713 | 0.727 | 0.801 | 0.255 | 0.608 |
| round1 | 35 | 0.624 | 0.790 | 0.782 | 0.786 | 0.840 | 0.338 | 0.694 |
| round2 | 50 | 0.626 | 0.743 | 0.802 | 0.771 | 0.854 | 0.315 | 0.711 |

AP50 đo chất lượng phát hiện tại IoU 0,50; mAP50 là trung bình AP50 của ba lớp có trong bộ test. Các phase được đo trên cùng bộ test (SHA-256: `d8fdef687e1b2f08a5b64b195e377c8ca67e9633df6ac2f8585c6b4c5446f64e`).

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 49 / 9 / 2 / 6 / 10 | `d19_085.jpg` (uncertainty 0.9072 trong `results/round0/scores.csv`); điểm bất định cao cho thấy confidence của các box chưa dứt khoát. |
| round2 | 15 / 15 | 39 / 5 / 0 / 2 / 2 | `d19_129.jpg` (uncertainty 0.6710 trong `results/round1/scores.csv`); đây là ảnh bất định cao nhất trong danh sách được chọn cho vòng 2. |

## 4. Phân tích

- **So sánh với baseline COCO:** sau round2, mAP50 giảm từ 0.715 xuống 0.626. AP50 của `car` giảm 0.872 → 0.854, `truck` giảm 0.550 → 0.315, và `pedestrian` giảm 0.722 → 0.711. Dữ liệu train giúp các chỉ số phục hồi so với round0, nhưng chưa vượt baseline.
- **Thay đổi theo lớp:** từ round0 đến round2, `pedestrian` tăng nhiều nhất (+0.103 AP50), tiếp theo là `truck` (+0.059) và `car` (+0.052). So với baseline, cả ba lớp đều thấp hơn ở round2; `truck` giảm nhiều nhất. Bộ test chỉ có 13 box truck, nên một số ít dự đoán sai ảnh hưởng đáng kể đến AP50 của lớp này.
- **Ví dụ bỏ sót:** `d19_272.jpg`, lớp `truck` — nhãn test có truck nhưng dự đoán round2 không có box truck khớp ở IoU ≥ 0.50. Khả năng model chưa nhận ra đủ đặc trưng của xe tải trong ảnh; cần xem ảnh và preview để xác nhận nguyên nhân thị giác cụ thể.
- **Ví dụ nhận nhầm:** `d19_024.jpg`, có dự đoán `car` dư gần vùng truck. Có thể model nhầm lớp hoặc sinh box chồng lên cùng vật; cần đối chiếu `preview.jpg` khi rà ảnh.
- **Ảnh được chọn:** vòng 0 dùng danh sách ngẫu nhiên có seed 42, trải đều các đoạn ghi. Vòng 1 và 2 do model chọn theo uncertainty và bộ lọc ảnh gần nhau/trùng hình; chúng ưu tiên trường hợp model thiếu chắc chắn thay vì lấy mẫu ban đầu.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ ba đoạn ghi, nên không đại diện cho mọi điều kiện đường sá, thời tiết, góc nhìn hay mật độ vật thể. Số box `truck` (13) và `pedestrian` (10) cũng ít; các chỉ số theo lớp có thể dao động khi vài dự đoán thay đổi.
- Tôi dừng sau round2 theo các vòng bắt buộc của bài. Nếu có thêm hai giờ, tôi sẽ chạy vòng 3 nếu model chọn ảnh mới, duyệt và train như các vòng trước; sau đó kiểm tra lỗi theo từng lớp trên cùng bộ test và báo cáo kết quả, không thay đổi nhãn test.
