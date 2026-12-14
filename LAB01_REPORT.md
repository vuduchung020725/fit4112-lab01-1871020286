# FIT4112 – Lab 1: Báo cáo ngắn

**Họ tên:** ... *(điền họ tên)*  
**Lớp:** ... *(điền lớp)*  
**Mã sinh viên:** ... *(điền MSSV)*  
**Dữ liệu:** `transactions_demo.csv` (mặc định) và `online_retail.csv` (mở rộng)  
**Link mã nguồn:** https://github.com/HTTT18-01-CNTT18-08/fit4112-lab01-1871020286

## 1. Làm sạch và tạo giỏ hàng
- **Số dòng trước/sau làm sạch:** `152` dòng (`43` hóa đơn) / `149` dòng (`40` hóa đơn); đã loại `3` dòng không hợp lệ (`C600041` hóa đơn hủy và `Quantity = -1`, `600042` có `UnitPrice = 0`, `600043` ở thị trường `France`).
- **Vì sao phải loại bỏ hóa đơn hủy và số lượng âm?** Hóa đơn bắt đầu bằng `C` và các dòng có `Quantity <= 0` phản ánh giao dịch hủy/trả hàng, không phải nhu cầu mua thực tế; nếu giữ lại sẽ làm sai tổng số hóa đơn (mẫu số tính `support`) và tạo mẫu đồng xuất hiện giả. Tương tự, `UnitPrice <= 0` là lỗi đơn giá/hàng tặng, còn lọc `Country == "United Kingdom"` giúp cố định phạm vi thị trường.
- **Kích thước ma trận basket (hóa đơn × sản phẩm):** `(40, 9)` (`40` hóa đơn × `9` sản phẩm; tỷ lệ ô có sản phẩm `0.4111`). Mỗi **hàng** là 1 hóa đơn (`InvoiceNo`), mỗi **cột** là 1 sản phẩm (`Description`).
- **Ý nghĩa của giá trị 0 và 1:** Apriori chỉ xét sự có mặt hay không của sản phẩm trong một đơn hàng (`1` = có mua ít nhất 1 sản phẩm đó, `0` = không mua), không tính trực tiếp số lượng mua nhiều hay ít.

## 2. Năm luật kết hợp đáng chú ý (`transactions_demo.csv`)

| STT | Nếu mua | Thì thường mua | Support | Confidence | Lift |
|---|---|---|---:|---:|---:|
| 1 | Eggs | Rice | 0.200 | 1.000 | 4.000 |
| 2 | Coffee | Milk | 0.250 | 1.000 | 3.077 |
| 3 | Butter | Bread | 0.350 | 1.000 | 2.000 |
| 4 | Bread | Butter | 0.350 | 0.700 | 2.000 |
| 5 | Cookies | Tea | 0.700 | 1.000 | 1.250 |

> **Lưu ý về Confidence cao nhưng Lift không hấp dẫn:** Luật `Bread → Tea` có `support = 0.400`, `confidence = 0.800` nhưng `lift = 1.000` (hoặc `Butter → Tea` có `confidence = 0.786`, `lift = 0.982`). Nguyên nhân là `Tea` vốn xuất hiện ở `80%` tổng số hóa đơn, nên mua `Bread` không làm tăng xác suất mua `Tea` so với ngẫu nhiên. Vì vậy cần đánh giá đồng thời cả `support`, `confidence` và `lift`.

## 3. Thử thay đổi `min_support` (`MIN_CONFIDENCE = 0.30`, `MAX_LEN = 3`)

| `min_support` | Số tập mục phổ biến | Số luật |
|---:|---:|---:|
| `0.10` | 70 | 211 |
| `0.20` | 35 | 84 |

**Nhận xét:** Khi tăng `min_support` từ `0.10` (tối thiểu 4/40 hóa đơn) lên `0.20` (tối thiểu 8/40 hóa đơn), số tập mục phổ biến giảm một nửa (`70 → 35`) và số luật giảm mạnh (`211 → 84`). Theo tính chất đơn điệu ngược (anti-monotonicity) của Apriori, nâng ngưỡng `min_support` sẽ loại bỏ các tập mục ít xuất hiện (nhất là tập 2–3 sản phẩm), kéo theo số luật sinh ra giảm tương ứng.

## 4. Diễn giải 2 luật
- **Luật 1 (`Coffee → Milk`, Support = `0.250`, Confidence = `1.000`, Lift = `3.077`):** Trong `40` hóa đơn hợp lệ, có `25%` (`10` đơn) mua đồng thời `Coffee` và `Milk`. Toàn bộ `100%` hóa đơn có `Coffee` đều có `Milk`, và xác suất mua `Milk` khi đã có `Coffee` cao gấp `3.077` lần mức trung bình chung. Đây là mối tương quan đồng xuất hiện trong giỏ hàng, không chứng minh mua `Coffee` là nguyên nhân bắt buộc gây ra việc mua `Milk`.
- **Luật 2 (`Butter → Bread`, Support = `0.350`, Confidence = `1.000`, Lift = `2.000`):** Có `35%` hóa đơn (`14/40` đơn) chứa cả `Butter` và `Bread`; `100%` hóa đơn có `Butter` đều mua kèm `Bread`, với mức liên kết dương cao gấp `2.0` lần trường hợp hai sản phẩm độc lập.

## 5. Đề xuất và giới hạn
- **Đề xuất một hành động bán lẻ:** Trưng bày **Coffee** gần khu vực **Milk** (hoặc **Bread** cạnh quầy **Butter**) và thiết kế gói combo ưu đãi nhỏ (ví dụ giảm 5% khi mua cặp `Coffee + Milk`). **Điều kiện áp dụng:** đảm bảo biên lợi nhuận sau giảm giá vẫn dương, hàng không cận hạn sử dụng và kiểm chứng lại bằng thử nghiệm A/B trong 2–4 tuần trên dữ liệu bán hàng thật.
- **Dựa vào luật nào và vì sao:** Dựa vào `Coffee → Milk` (`Support = 0.250`, `Confidence = 1.000`, `Lift = 3.077`) và `Butter → Bread` (`Support = 0.350`, `Confidence = 1.000`, `Lift = 2.000`) vì hai cặp đều có tần suất xuất hiện ổn định (`25%–35%` giỏ hàng) và `Lift ≥ 2.0`, phản ánh nhu cầu tiêu dùng bổ trợ rõ ràng.
- **Một hạn chế của kết luận:** `transactions_demo.csv` chỉ là tập dữ liệu giả lập rất nhỏ (`40` hóa đơn, `9` sản phẩm) nên không đại diện cho hành vi mua sắm thực tế; ngoài ra dữ liệu thiếu ngữ cảnh (thời điểm khuyến mãi, mùa vụ, nhóm khách hàng) và luật kết hợp chỉ chỉ ra sự đồng xuất hiện chứ không chứng minh quan hệ nhân quả.

## 6. Nâng cao (tự chọn): Online Retail, `min_confidence` và Apriori vs FP-Growth
Thực hiện trên `online_retail.csv` (làm sạch từ `541,909` dòng còn `485,123` dòng tại UK; giới hạn `2,000` hóa đơn đầu và `100` sản phẩm phổ biến nhất tạo basket `(1667, 100)`):
- **So sánh Apriori vs FP-Growth (`min_support = 0.02`, `max_len = 3`):** Cả hai thuật toán cho kết quả giống hệt nhau (**`688` tập mục phổ biến**). Thời gian chạy đo được là **`0.1099` giây** (Apriori) và **`1.3522` giây** (FP-Growth) — trên ma trận kích thước vừa (`100` cột) với `min_support = 0.02`, Apriori được vector hóa bằng NumPy/pandas nhanh hơn, trong khi FP-Growth thường phát huy lợi thế khi số cột rất lớn hoặc `min_support` rất thấp.
- **Ảnh hưởng của `min_confidence`:** Khi tăng `min_confidence` lần lượt `0.30 → 0.50 → 0.70 → 0.80`, số luật giảm mạnh (`821 → 292 → 102 → 37`) nhưng `Lift` trung bình tăng đều (`6.139 → 7.832 → 9.302 → 9.679`). Ngoài ra, trong dữ liệu thật xuất hiện mục phí vận chuyển (`DOTCOM POSTAGE`) ở top luật — đây là dấu hiệu cần lọc bỏ các mã dịch vụ/phi hàng hóa ở bước tiền xử lý nâng cao.
