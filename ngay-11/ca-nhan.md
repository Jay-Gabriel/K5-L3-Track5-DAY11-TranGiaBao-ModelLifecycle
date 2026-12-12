# Bài cá nhân · Ngày 11 · Jay-Gabriel

Tôi sử dụng Codex để phân tích tình huống và soạn nội dung.

## Phiếu ra lớp trên giấy

Tỷ lệ duyệt giảm 15% trong hai tuần dù cơ cấu hồ sơ ổn định chưa đủ để kết luận trôi khái niệm. Trước tiên, tôi sẽ đối chiếu phiên bản, mã băm, ngưỡng và quy tắc thực thi với sổ cùng nhật ký thay đổi. Sau đó, tôi sẽ chạy lại một mẫu hồ sơ trước và sau thời điểm tỷ lệ duyệt bắt đầu giảm bằng cấu hình đã duyệt. Nếu kết quả khớp nhật ký, tôi sẽ kiểm tra xem cách tính các trường đầu vào có thay đổi không và so sánh kết quả thực tế ở cùng mức điểm khi có nhãn.

## Bài LMS · FaceCheck trước ca làm

FaceCheck (A11) có thể khiến tài xế mất ca nếu từ chối nhầm, hoặc cho người mạo danh vào hệ thống nếu chấp nhận nhầm. Tôi đề xuất hai chỉ số hằng tháng trên mẫu được xác minh độc lập, gồm cả lượt qua và lượt bị chặn.

- Trong số lượt đúng người, cảnh báo khi tỷ lệ bị từ chối từ 2%, dừng từ 4%.
- Trong số lượt mạo danh đã xác minh, cảnh báo khi tỷ lệ được chấp nhận từ 0,5%, dừng từ 1%.

Đây là mốc thử nghiệm. Cần kiểm định theo thiết bị, ánh sáng và cỡ mẫu trước khi áp dụng. Nếu thiếu mẫu mạo danh, báo thiếu bằng chứng và bổ sung bộ thử có kiểm soát tách khỏi số liệu vận hành.

Tôi đề xuất xác minh danh tính trong 24 giờ, dành tối đa 7 ngày cho ca nghi gian lận. Trong lúc chờ, theo dõi tỷ lệ thử lại, ảnh mờ, mở khóa thủ công và khiếu nại theo phiên bản ứng dụng. Đối chiếu lại khi nhãn về.

Giám đốc Vận hành tài xế được tạm dừng khi bảng chỉ số kèm mẫu số, khoảng tin cậy và hồ sơ đối soát cho thấy chạm ngưỡng. Trưởng nhóm Vận hành tài xế tổ chức xác thực thủ công để tránh mất ca.

Một bản cập nhật camera có thể tự nén ảnh mạnh hơn dù tên trường không đổi. Hợp đồng dữ liệu cần quy định độ phân giải tối thiểu, chuẩn nén, phiên bản và thông báo trước 14 ngày. Chỉ nhận nguồn mới sau khi thử song song, đạt cả hai chỉ số và có phương án quay lại bản cũ.
