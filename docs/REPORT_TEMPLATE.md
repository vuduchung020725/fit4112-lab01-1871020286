# FIT4112 – Lab 1: Báo cáo ngắn

**Họ tên:** ... *(điền họ tên)*  
**Lớp:** ... *(điền lớp)*  
**Mã sinh viên:** 1871020286  
**Dữ liệu:** `transactions_demo.csv` (mặc định) và `online_retail.csv` (mở rộng)  
**Link mã nguồn (nếu có):** https://github.com/vuduchung020725/fit4112-lab01-1871020286

## 1. Làm sạch và tạo giỏ hàng
- **Số dòng trước/sau làm sạch:** `152` dòng (`43` hóa đơn) / `149` dòng (`40` hóa đơn); đã loại bỏ `3` dòng không hợp lệ (`C600041` hóa đơn hủy và `Quantity = -1`, `600042` có `UnitPrice = 0`, `600043` ở thị trường `France`).
- **Vì sao phải loại bỏ hóa đơn hủy và số lượng âm?** Hóa đơn bắt đầu bằng `C` và các dòng có `Quantity <= 0` phản ánh giao dịch hủy/trả hàng, không phải nhu cầu mua thực tế; nếu giữ lại sẽ làm sai tổng số hóa đơn (mẫu số tính `support`) và tạo mẫu đồng xuất hiện giả. Tương tự, `UnitPrice <= 0` là lỗi đơn giá/hàng tặng, còn lọc `Country == "United Kingdom"` giúp giữ phạm vi thị trường đồng nhất.
- **Kích thước ma trận basket (hóa đơn × sản phẩm):** `(40, 9)` (`40` hóa đơn × `9` sản phẩm; mật độ ô có sản phẩm `0.4111`). Mỗi **hàng** là 1 hóa đơn (`InvoiceNo`), mỗi **cột** là 1 sản phẩm (`Description`).
- **Ý nghĩa của giá trị 0 và 1:** Thuật toán Apriori chỉ xét sản phẩm có xuất hiện trong hóa đơn hay không (`1` = có mua ít nhất 1 sản phẩm, `0` = không mua), không dùng trực tiếp số lượng mua nhiều hay ít.

## 2. Năm luật kết hợp đáng chú ý (`transactions_demo.csv`)

| STT | Nếu mua | Thì thường mua | Support | Confidence | Lift |
|---|---|---|---:|---:|---:|
| 1 | Eggs | Rice | 0.200 | 1.000 | 4.000 |
| 2 | Coffee | Milk | 0.250 | 1.000 | 3.077 |
| 3 | Butter | Bread | 0.350 | 1.000 | 2.000 |
| 4 | Bread | Butter | 0.350 | 0.700 | 2.000 |
| 5 | Cookies | Tea | 0.700 | 1.000 | 1.250 |

> **Lưu ý về Confidence cao nhưng Lift không hấp dẫn:** Luật `Bread → Tea` có `support = 0.400`, `confidence = 0.800` nhưng `lift = 1.000` (và `Butter → Tea` có `confidence = 0.786`, `lift = 0.982 < 1`). Vì `Tea` có mặt trong `80%` tổng số hóa đơn, việc mua `Bread` không làm tăng xác suất mua `Tea` so với ngẫu nhiên; do đó cần xem đồng thời cả 3 chỉ số `Support`, `Confidence`, `Lift`.

## 3. Thử thay đổi `min_support` (`MIN_CONFIDENCE = 0.30`, `MAX_LEN = 3`)

| `min_support` | Số tập mục phổ biến | Số luật |
|---:|---:|---:|
| 0.10 | 70 | 211 |
| 0.20 | 35 | 84 |

**Nhận xét:** Khi tăng `min_support` từ `0.10` (tối thiểu 4/40 hóa đơn) lên `0.20` (tối thiểu 8/40 hóa đơn), số tập mục phổ biến giảm một nửa (`70 → 35`) và số luật giảm từ `211` xuống `84`. Theo tính chất đơn điệu ngược (anti-monotonicity) của Apriori, nâng ngưỡng `min_support` loại bỏ các tập mục ít xuất hiện (đặc biệt là tập 2–3 sản phẩm), kéo theo số luật sinh ra giảm mạnh.

## 4. Diễn giải 2 luật
- **Luật 1 (`Coffee → Milk`; Support = `0.250`, Confidence = `1.000`, Lift = `3.077`):** Có `25%` tổng số hóa đơn (`10/40` đơn) mua cả `Coffee` và `Milk`. Trong toàn bộ hóa đơn có `Coffee`, `100%` đều mua kèm `Milk`, với mức liên kết cao gấp `3.077` lần xác suất mua `Milk` ngẫu nhiên (`13/40 = 0.325`). Đây là tương quan đồng xuất hiện, không khẳng định mua `Coffee` là nguyên nhân bắt buộc phải mua `Milk`.
- **Luật 2 (`Butter → Bread`; Support = `0.350`, Confidence = `1.000`, Lift = `2.000`):** Có `35%` hóa đơn (`14/40` đơn) chứa cả `Butter` và `Bread`; `100%` hóa đơn mua `Butter` đều có `Bread`, và `Lift = 2.000` cho thấy mức đồng xuất hiện cao gấp 2 lần trường hợp độc lập.

## 5. Đề xuất và giới hạn
- **Đề xuất một hành động bán lẻ:** Đặt quầy **Coffee** gần khu vực **Milk** (và **Bread** cạnh quầy **Butter**), kết hợp chạy gói combo ưu đãi nhẹ (ví dụ giảm 5% khi mua cặp `Coffee + Milk`). **Điều kiện áp dụng:** đảm bảo biên lợi nhuận sau khuyến mãi vẫn dương và kiểm chứng lại bằng thử nghiệm A/B trong 2–4 tuần trên doanh số thực tế.
- **Dựa vào luật nào và vì sao:** Dựa vào `Coffee → Milk` (`Support = 0.250`, `Confidence = 1.000`, `Lift = 3.077`) và `Butter → Bread` (`Support = 0.350`, `Confidence = 1.000`, `Lift = 2.000`) vì hai cặp có độ phủ giỏ hàng ổn định (`25%–35%`) và `Lift ≥ 2.0`, phản ánh nhu cầu bổ trợ rõ nét.
- **Một hạn chế của kết luận:** `transactions_demo.csv` là bộ dữ liệu giả lập rất nhỏ (`40` hóa đơn hợp lệ, `9` sản phẩm) nên không đại diện cho hành vi mua sắm thực tế ngoài thị trường; ngoài ra dữ liệu thiếu thông tin bối cảnh (mùa vụ, khuyến mãi, phân khúc khách hàng) và luật kết hợp không chứng minh quan hệ nhân quả.

## 6. Mở rộng nâng cao (tự chọn trên `online_retail.csv`)
- Làm sạch `541,909` dòng còn `485,123` dòng tại UK; lấy mẫu `(1667, 100)` theo quy chuẩn Notebook 02 và chạy ở `min_support = 0.02`, `max_len = 3`: **Apriori** (`0.2773s`) và **FP-Growth** (`3.4948s`) cùng tìm ra **`688` tập mục phổ biến** giống nhau hoàn toàn.
- Khi tăng `min_confidence` (`0.30 → 0.50 → 0.70 → 0.80`), số luật giảm `821 → 292 → 102 → 37` nhưng Lift trung bình tăng `6.139 → 7.832 → 9.302 → 9.679`.
