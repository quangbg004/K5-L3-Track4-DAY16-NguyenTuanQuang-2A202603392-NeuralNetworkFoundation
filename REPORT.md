# Báo cáo Day 16 · Buổi 1 Track 4 (1 trang)

**Mã số:** 2A202603392   **Seed (in từ set_student):** 1290045211

> Bản đang làm. Các số liệu dưới đây lấy từ các lượt đã chạy và ô chẩn đoán đã chạy.

## 0. Kết quả

Accuracy val của bản nộp **91,21%**. Macro-F1 **89,08%**. Có **16** lượt trong `runs.csv`.

## 1. Vì sao bản khởi điểm (thí nghiệm A) học kém?

- Loss bước 0 là 3,78, so với `ln(43) ≈ 3,76`.
- Trên 16 ảnh, loss bước 199 là 1,7970 với A và 0,0159 khi bật chuẩn hoá.
- Độ lệch chuẩn theo cột nằm trong khoảng 0,047–0,205 với HOG và 0,186–0,275 với lưới màu.
- Lượt A đạt 48,50% train và 42,56% val. Val loss giảm từ 3,58 xuống 2,20.
- Lượt B chỉ bật chuẩn hoá, đạt 88,01% val, cao hơn A 45,45 điểm phần trăm.

Loss bước 0 gần mốc phân bố đều, nên phép kiểm loại trừ sai lệch lớn về thang loss lúc khởi tạo. Batch nhỏ học thuộc được sau chuẩn hoá, cho thấy vòng cập nhật hoạt động. B kiểm chứng ảnh hưởng trên toàn bộ tập val.

## 2. Bảng thí nghiệm (mỗi lần chỉ đổi một thứ)

| Mã | Lượt tham chiếu | Tham số thay đổi | Dự đoán val (%) | Kết quả val (%) | Hiện tượng | Vì sao |
|---|---|---|---|---|---|---|
| A | Khởi điểm | Cấu hình mẫu | 80,0 | 42,56 | Underfit | Train và val còn thấp, cả hai đường loss vẫn giảm. |
| B | A | Bật chuẩn hoá | 70,0 | 88,01 | Ổn theo `diagnose` | Chỉ bật chuẩn hoá, val tăng 45,45 điểm. |
| C | B | Momentum 0,9 | 90,00 | 90,85 | Ổn | Val epoch đầu tăng từ 50,67% lên 87,13%. |
| D | C | LR 0,01 → 0,001 | 85,00 | 88,14 | Ổn | Val epoch đầu từ 87,13% xuống 48,79%. |
| E | C | SGD → Adam, cùng LR | 89,00 | 87,11 | Overfit | Val loss tăng từ 1,58 lên 9,72. |
| F | C | Batch 128 → 1.024 | 88,00 | 88,79 | Ổn | Số bước cập nhật từ 178 xuống 23 mỗi epoch. |
| F-lr | F | LR 0,01 → 0,02 | 90,00 | 90,26 | Ổn | Val tăng 1,47 điểm với cùng batch size. |
| G | C | `hidden=(512, 256)` | 91,00 | 91,21 | Ổn | Val tăng 0,36 điểm, cả hai lượt đạt 100% train. |
| H | G | 10 → 20 epoch | 90,00 | 91,21 | Val loss tăng nhẹ | Accuracy val giữ nguyên, val loss tăng từ 0,304 lên 0,321. |
| M-ReLU | C | Mạng 6 lớp × 256 | 85,00 | 82,69 | Overfit | Khoảng cách train–val 16,71 điểm. |
| M-sigmoid | M-ReLU | ReLU → sigmoid | 5,00 | 5,43 | Gradient biến mất | Gradient lớp đầu/lớp cuối 6,35×10⁻⁵. |
| I | C | Dropout 0,2 | 91,00 | 91,09 | Ổn | Val loss 0,312 → 0,296. |
| J | C | Weight decay 1e-4 | 91,00 | 90,88 | Ổn | Đúng thêm 1 ảnh val. |
| K | C | Lịch cosine | 91,00 | 90,62 | Ổn | Khoảng dao động val loss ở 5 epoch cuối thu hẹp. |
| L | C | Nhiễu đầu vào 0,05 | 91,00 | 90,93 | Ổn | Đúng thêm 3 ảnh val, val loss gần như giữ nguyên. |
| final | G | Chạy lại, giữ cấu hình và seed | 91,21 | 91,21 | Ổn | Tái lập 91,21% val. |

### 2b. Ba hình đã chọn để trình chiếu

- **A, đường cong train–val.** Accuracy train còn 48,50% và hai đường loss vẫn giảm. B thử chuẩn hoá đầu vào.
- **E, đường cong C–E.** Adam ở LR 0,01 đạt 99,03% train, trong khi val loss tăng từ 1,58 lên 9,72. Có thể kiểm tra LR thấp hơn ở một lượt riêng.
- **M-sigmoid, biểu đồ gradient.** Tỉ số lớp đầu/lớp cuối là 6,35×10⁻⁵. Cùng kiến trúc, M-ReLU có tỉ số 1,33.

## 3. Cấu hình cuối

Chọn **G** vì đạt **91,21% val** sau **10 epoch**. Chạy lại với `seed_offset=0` cho cùng accuracy.

- Ba lượt thử tốt nhất theo val gồm G (91,21%), H (91,21%), I (91,09%).
- Ba lượt thử thấp nhất theo val gồm M-sigmoid (5,43%), A (42,56%), M-ReLU (82,69%).

Lớp *Go straight or left* có F1 thấp nhất (37,84%). Mô hình nhận đúng 7/30 ảnh và nhầm 22 ảnh sang *Ahead only*. Lớp này có 120 ảnh train, thấp hơn trung vị 360 ảnh mỗi lớp.

G giữ chuẩn hoá và momentum từ C. Đổi riêng kiến trúc sang (512, 256) tăng val 0,36 điểm. Tăng tiếp lên 20 epoch ở H giữ nguyên accuracy và làm val loss tăng nhẹ.

## 4. Điều tôi chưa chắc

Các phép so sánh dùng cùng một seed. Mức cải thiện của J và L chỉ tương đương 1 và 3 ảnh trong 3.870 ảnh val. Kết quả có thể đổi với seed hoặc tập đánh giá khác.

## 5. Nếu có thêm 30 phút, tôi sẽ thử gì và dự đoán kết quả

Tôi sẽ lấy G làm mốc và chỉ bật `dropout=0.2`. Tôi dự đoán đạt **91,5% val** vì dropout có thể giảm overfit.
