# Tờ trả lời Lab 11 · Phần B

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Bốn phân phối đầu vào như tập kiểm định | Ít nhất một phân phối đổi | 0,01 mỗi tháng | Một phía phải của PSI lớn nhất |
| Đặc trưng × tháng | Phân phối ô như gốc | Phân phối khác gốc | 0,05 thô và cho họ 24 phép (FWER Bonferroni, FDR BH) | Hai chiều thay đổi, đuôi phải χ² |
| Tỷ lệ duyệt theo thời gian | Xác suất duyệt giữ ở nền T1–T2 | Xác suất tăng hoặc giảm kéo dài | Không có α cố định cho chuỗi, dùng k=0,5 và h=5, ARL₀ ≈465 mỗi phía theo đề | Hai phía |
| DI giới tính tháng t | DI = 0,91 | DI < 0,91 | 0,05 khi tính lực 80% | Một phía trái, kèm KTC hai phía 95% so với mốc 0,80 |

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: 0.019
- Các tháng bác bỏ H0 ở α đã đăng ký: T3, T4, T5, T6 (p = 0.0005 mỗi tháng, α = 0.01).
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: Khắt khe vì 0.10 cao hơn 5 lần p99 và vượt cả cực đại mô phỏng 0.029. Có thể bỏ sót dịch chuyển nhỏ có thật.
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Khớp từng đặc trưng đến ba số lẻ (0.017, 0.014, 0.017, 0.012). Tập gốc cố định nên chỉ mẫu tháng đóng góp phương sai lấy mẫu.
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: Không. Cùng chạm sàn p nhưng PSI T4 là 1.286 ở điểm thi, T6 là 0.173 ở kinh nghiệm. Cần xét thêm tổn hại đầu ra và từng nhóm.

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: 6 / 5 / 5
- Ô bị loại sau hiệu chỉnh: T5 × Loại xe (p = 3.06e-02).
- Vì sao ô đó nhiều khả năng là báo động sai: p vượt 0.00208 của Bonferroni và 0.01250 của BH ở hạng 6. Dưới H0 toàn cục kỳ vọng 1.2 báo sai trong 24 phép. Tín hiệu đơn lẻ này có thể do nhiễu.

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): Q02406 (báo tăng Q02421, TD-03).
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): Q04107 (báo giảm Q04116).
- Báo động không nối được với thay đổi nào trong nhật ký: Q01503 ở T2, ước khởi đầu Q01494, không có sự kiện tương ứng. T3 và T5 có TD-02 và TD-04/05 để điều tra. T6 thiếu bản ghi phê duyệt nhưng cột nguong xác nhận thay đổi từ 0.50 sang 0.58.
- Giải thích bằng ARL0: ARL₀ ≈ 465 quan sát mỗi phía theo chuẩn tham khảo của đề. Chuỗi 4.800 dài hơn 10 lần mốc này nên có thể báo giả ngay cả khi ổn định. Đây là xấp xỉ vì dữ liệu nhị phân và nền được ước lượng.

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: T4 [0.91, 1.00] nằm trên, T6 [0.50, 0.75] nằm dưới.
- Số ứng viên nữ cần để phát hiện DI = 0,80: 362 (so với 0.91, một phía, α = 0.05, lực 0.80, giả định tỷ lệ nam cố định).
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: Báo hàng tháng cả hai tỷ lệ, mẫu số và KTC. Gộp trượt khoảng 4 tháng cùng chế độ đến đủ 362 nữ, tách khi đổi cấu hình. Điều tra ngay nếu dưới mốc, không chờ gộp khi cả KTC đã thấp. KTC cắt 0.80 vẫn chưa kết luận được.

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 3, 5, 6, 8, 10
- Lý do, mỗi đoạn một câu: [1] Gộp kỳ che đỉnh PSI 1.286 ở T4. [3] Với 40 phép đúng H0 đã kỳ vọng 2 báo sai mỗi tháng, cần hiệu chỉnh trước khi hành động. [5] KTC chồng lấn và thiếu đối chứng nên chưa quy được chênh lệch cho cập nhật. [6] Chọn ngưỡng sau khi thấy kết quả làm mất tính độc lập của đánh giá. [8] Đầu vào ổn định vẫn có thể đổi quan hệ với nhãn hoặc đổi quy tắc quyết định. [10] p thô 0.03 không đo độ lớn và bị loại sau cả hai hiệu chỉnh.

## 6 · Bài đọc Epic (không chấm điểm)

- Bảng 2×2 (TP, FP, FN, TN): 843, 6128, 1709, 29775 (tổng 38455 lượt theo đề).
- Độ nhạy / PPV / độ đặc hiệu / số cảnh báo cho một ca thật: 33.03% / 12.09% / 82.93% / 8.27
- Vì sao nhãn khởi phát theo can thiệp làm AUC phát triển cao hơn: Nếu cửa sổ đặc trưng chứa dấu vết y lệnh dùng để xác định ca bệnh, mô hình có thể nhận ra can thiệp đã diễn ra thay vì dự báo sớm.
- Một lý do AUC theo khung giờ bị lệch: Một lượt nằm lâu đóng góp nhiều giờ tương quan, làm lệch trọng số giữa các lượt.
- Giai đoạn COVID hiện ra ở kiểm định nào: CUSUM phía tăng trên biến cảnh báo, chuẩn hóa theo lượng bệnh nhân từng kỳ.

## 7 · Epic và COVID (không chấm điểm)

- KTC 95% hiệu tỷ lệ tuần +21 so với −21: [10.04, 12.29] điểm phần trăm, không chứa 0. Dùng 1363/6634 trừ 953/10159 ± 1.96 lần sai số chuẩn nhị thức độc lập, cộng hai phương sai.
- Tuần CUSUM báo động: +7 ngày (tuần +1), S⁺ = 5.79 với nền gộp 6 tuần 8.988%, z dùng sai số chuẩn theo n tuần, k = 0.5, h = 5. Cảnh báo sớm cho phép rà tải trước khi cân nhắc tạm dừng như Michigan. Mốc tương đối không xác định ngày lịch.
- Bệnh-nhân-ngày không độc lập làm p-value thật lớn hơn hay nhỏ hơn: Thường lớn hơn nếu có tương quan dương trong một bệnh nhân, vì số quan sát độc lập hữu hiệu giảm.
- Trôi đầu vào hay trôi khái niệm, kết luận được gì khi chưa có nhãn: Tải cảnh báo đổi, có thể do cơ cấu ca đổi. Cần phân phối đầu vào và nhãn sepsis để phân biệt trôi dữ liệu với trôi khái niệm và đo suy giảm.

## 8 · Suy luận ngược EEOC (không chấm điểm)

- Quy tắc 4/5 là sàng lọc hay kiểm định: Sàng lọc. T5 có DI 0.83 nhưng KTC vẫn chứa 0.80, trong khi cả KTC T6 dưới mốc.
- Rủi ro còn lại nếu bỏ báo cáo DI: Theo giả định đề bài, bỏ đo có thể che khuất bất lợi theo nhóm, làm yếu bằng chứng khiếu nại theo Title VII và gây thiếu dữ liệu kiểm toán NYC hoặc giám sát tại EU nếu thuộc phạm vi áp dụng.
- Câu gửi Ủy ban: Xin duy trì 0.80 làm mốc nội bộ và rà lại bằng mức nền, khoảng tin cậy, lực kiểm định và hậu quả từ chối sai.
