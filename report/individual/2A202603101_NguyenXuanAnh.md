# Báo cáo Day 14 — Nguyễn Xuân Anh — 2A202603101

- Mã học viên dùng với `--student`: `2A202603101`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ 0.1 lên khoảng 0.3 - 0.4) và `min_points` (tăng lên 5 hoặc 10).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Khi quan sát ảnh BEV và kết quả prelabel của 3 frame tập A (`s03f49`, `s04f24`, `s05f13`), số lượng box phát hiện khá nhiều (44, 28, 28 box), trong đó có nhiều box ở xa hoặc cụm điểm rất thưa, nhiễu và dễ bị gán sai lớp hoặc box thừa (false positive). Việc tăng `score_thr` và lọc các box có quá ít điểm LiDAR (`min_points`) sẽ loại bỏ bớt các box thừa này, giúp giảm đáng kể công xóa box mà không làm sót các vật thể chính ở gần.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603101/compare/s03f49.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603101/frames_B.txt --config d14_2A202603101/best_config.json --gt d14_2A202603101/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật):
  1. Tập tune A chỉ gồm 3 frame là cỡ mẫu nhỏ, dễ dẫn đến hiện tượng overfit cấu hình tối ưu cục bộ cho 3 frame này thay vì tổng quát hóa tốt cho toàn bộ tập B.
  2. Model PointPillars huấn luyện trên KITTI chỉ nhận diện 3 lớp (Car, Cyclist, Pedestrian) và phạm vi góc nhìn phía trước, không có nhãn gốc cho Truck/Bus; trong khi tập dữ liệu xe thực tế có nhiều xe tải, xe buýt cần phải sửa lại lớp thủ công.
  3. Công thức tính chi phí ($0.3 \cdot \text{xóa} + 1.0 \cdot \text{thêm} + 0.5 \cdot \text{sửa}$) là mô hình ước tính tuyến tính dựa trên thao tác nhấp chuột, chưa phản ánh hoàn toàn thời gian suy nghĩ, căn chỉnh góc xoay yaw hay độ phức tạp thực tế khi gán nhãn 3D trên giao diện CVAT.
