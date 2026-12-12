# Tờ trả lời Lab 11 · Phần C (thưởng, tối đa +10)

## 1 · CBPE

- Tháng CBPE ước lượng lệch nhất: T4
- Độ chính xác ước lượng và thật của tháng đó: 0.780 / 0.566 (ước lượng cao hơn 0.214).
- Giả định CBPE bị vi phạm và thay đổi nào trong nhật ký gây ra: TD-03 đổi đề khiến quan hệ giữa điểm và nhãn ở T1 không còn đáng tin. Điểm cao trên thang mới có thể tạo tự tin giả dù nhân viên đảo nhiều hơn.
- CBPE có bắt được thay đổi ngưỡng T6 không, vì sao: Không xác minh được phê duyệt. CBPE dùng đề xuất thực tế nên ước lượng có thể đổi theo ngưỡng, nhưng 0.698 ở T6 không cho biết ai cho phép thay đổi.

## 2 · Conformal

- q̂: 0.6767 (0.677 khi làm tròn ba chữ số, giữ đủ khi lập tập).
- Tháng độ phủ thấp nhất và độ phủ: T4, 0.741.
- Nhóm giới có độ phủ thấp hơn ngay cả ở T1: Nữ 0.848 so với nam 0.911.
- Vì sao bảo đảm 90% không còn đúng ở tháng đó: T4 đổi đề nên không thể giả định dữ liệu hoán đổi được với T1. Ngay cả khi giả định đúng, bảo đảm biên 90% không áp riêng cho từng giới.
- Tín hiệu nào của conformal có ngay khi chưa có nhãn: Kích thước tập dự đoán, nhất là số tập hai nhãn và tập rỗng. T4 chỉ có 257 tập hai nhãn dù độ phủ thấp nhất, nên ít ca bất định chưa chắc tốt.

## 3 · Ký số

- Tháng bị từ chối chạy: T6
- Số quyết định bị lật: 84
- Sửa ngưỡng trong file chữ ký thì kết quả là gì: Chữ ký SAI khi đổi 0.50 thành 0.58 mà không ký lại. Cả sáu tháng bị từ chối dù T6 khớp nội dung đã sửa.
- Một điểm OMS/Sigstore thật mạnh hơn HMAC của lab: Với khóa bất đối xứng, bên kiểm tra chỉ cần khóa công khai nên không thể tự ký như bên cùng giữ bí mật HMAC. Rekor còn lưu dấu để kiểm toán.

## 4 · Đề xuất cho Ủy ban

- Kết hợp ba kỹ thuật vào quy trình giám sát thế nào, mỗi kỹ thuật nói rõ giới hạn: Khi nạp phải xác thực chữ ký, mã băm và ngưỡng, chặn nếu sai. Chữ ký hợp lệ vẫn không bảo đảm chất lượng. Hằng ngày RR_AI theo dõi CBPE nhưng tạm ngưng tin ước lượng khi đổi nguồn. VH xem mọi hồ sơ, ưu tiên kiểm tra kép tập rỗng hoặc hai nhãn. Khi nhãn về, KD đo lại sai số và độ phủ theo giới vì bảo đảm chung phụ thuộc tính hoán đổi và có thể che nhóm yếu.
