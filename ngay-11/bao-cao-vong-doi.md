# Báo cáo vòng đời DriverFast 2.0 · Lab 11

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: 2.0 · 2d8267ed · VAN_HANH.
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: PHAT_TRIEN → VAN_HANH bị TU_CHOI ở bước 2 vì NHOM_PT tự duyệt, bỏ KIEM_DINH, thiếu EV-GS, EV-CN và ghi chú.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: UB_AI dựa trên EV-KD, EV-GS và EV-CN sau khi CHU_HT chuyển sang kiểm định với EV-DS, EV-CB và EV-MC.

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: T4. PSI_DAU_VAO 1.2862, TY_LE_KHOP 0.5663 và LECH_TY_LE_DUYET 0.3192 đều chạm mức dừng.
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): TD-03 đổi sang đề B mà không báo chủ mô hình. PSI điểm thi tăng mạnh, tỷ lệ đề xuất duyệt lên 0.8688 trong khi khớp giảm. Nghi cùng điểm nay phản ánh năng lực khác. Cần so nhãn ở cùng dải điểm trước và sau quy đổi TD-04.
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: Ứng viên nữ, đặc biệt cần rà nhóm mới vào nghề sau TD-05. DI giảm từ 0.9898 xuống 0.8287. Trong [báo cáo giám sát](../ket-qua/theo-doi.md), tỷ lệ có tối đa hai năm kinh nghiệm là 77% ở nữ và 20% ở nam. KTC 95% [0.71, 0.96] với 283 nữ còn chứa 0.80 nên chưa xác định được DI tổng thể nằm phía nào của mốc. Cần so tỷ lệ duyệt theo giới trong từng nhóm thâm niên để kiểm tra vai trò của cơ cấu hồ sơ.

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): 0.1819 ở T5 và 0.1733 ở T6. PSI kinh nghiệm còn cao nhưng giảm nhẹ, không có cú tăng mới.
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: THAY_DOI_KHONG_DUYET. Cả 800 lượt dùng 0.58 thay cho 0.50 ở TD-01, không có phiếu thay đổi. Q04002 khớp mã băm và điểm 0.5534 nhưng chuyển từ duyệt sang từ chối. Tỷ lệ duyệt toàn tháng giảm từ 0.5288 xuống 0.4113.
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: 84 đề xuất bị lật. Nam nhiều hơn về số lượng (48), nữ chịu tỷ lệ cao hơn (36/268 ≈ 13.43% so với 48/532 ≈ 9.02%). Nhân viên vẫn duyệt 44 trong 84, cần xét lại cả 40 ca còn lại.
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: RR_AI rà tác động, KD kiểm định lại, UB_AI duyệt thay đổi lớn cấp 3 trước khi áp dụng. Lưu đề xuất, người ký, hiệu lực và phương án hoàn tác trong nhật ký thay đổi, cập nhật sổ cùng cấu hình ký số và ghi ngưỡng từng quyết định.

**Khôi phục ngưỡng có đủ để mở lại?** [Chấm lại cùng 800 hồ sơ](../ket-qua/doi-chieu-nguong-t6.md) ở ngưỡng 0.50 làm số đề xuất duyệt tăng từ 329 lên 413. DI tăng từ 0.6169 lên 0.7569, vẫn dưới ngưỡng dừng 0.80. Vì vậy, tôi đề nghị tiếp tục xét duyệt thủ công và điều tra chênh lệch còn lại ngay cả khi đã sửa cấu hình.

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG vì từ chối ảnh hưởng trực tiếp cơ hội việc làm. Yêu cầu nhận xét độc lập trước khi hiện gợi ý, ghi lý do cuối cùng và kiểm tra mù một mẫu để phát hiện thiên lệch tự động hóa.
- Ai được đảo một đề xuất của mô hình: Nhân viên tuyển dụng (VH) được đảo từng đề xuất trước khi trả lời ứng viên, lưu người và lý do trong ngày.
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: Trưởng phòng Tuyển dụng tài xế (CHU_HT) tạm dừng trong 1 giờ, báo RR_AI và UB_AI, chuyển toàn bộ sang xét tay.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: 0.29 và 0.43. Nhân viên can thiệp nhiều hơn khi đổi đề. Tỷ lệ đảo không tự chứng minh bên nào đúng, còn tỷ lệ thấp có thể do quá tin máy.
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: Sau khi sửa nguồn và cấu hình, nếu khớp dưới 0.65 hai kỳ liên tiếp và nhãn mới xác nhận suy giảm, huấn luyện bản đối chứng từ G2. UB_AI ngừng dùng nếu hết mục đích, mất quyền dùng dữ liệu hoặc không thể khắc phục sau hai vòng kiểm định.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): TAM_DUNG
- Ba việc phải làm, mỗi việc có người chịu và hạn: (1) CHU_HT ngắt đề xuất và bảo toàn log trong 1 giờ. (2) Trưởng nhóm tuyển dụng rà 84 hồ sơ và liên hệ ca cần sửa trong 48 giờ. (3) RR_AI trong 72 giờ trình UB_AI kết quả KD chạy lại cấu hình 0.50 đã ký, kèm phân tích DI theo thâm niên và kế hoạch khắc phục. Chỉ mở lại khi KD xác nhận cả bốn chỉ số đã ra khỏi mức dừng và UB_AI phê duyệt.

## 6. Đối chiếu ca thật

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: THAY_DOI_KHONG_DUYET, T6. Triển khai lệch giữa máy chủ kích hoạt mã cũ, tương tự cấu hình thực thi khác bản đã duyệt.
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: 97 email. Thư tự động về lỗi không được thiết kế thành cảnh báo hành động, nhân viên thường không xem ngay nên không kích hoạt dừng trước phiên.
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): Gần 400.000 hồ sơ ở New York, KHONG_VI_PHAM theo mã bài. Phân tích hồi quy không tìm thấy bằng chứng vi phạm cho vay công bằng. Khiếu nại là đầu mối điều tra, chưa đủ suy rộng.
- SR 11-7: ba thành phần của thẩm định mô hình: Đánh giá tính hợp lý về khái niệm, giám sát liên tục và phân tích kết quả (gồm kiểm thử hồi cứu).
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: TY_LE_KHOP so với quyết định cuối, một nhãn đại diện có thể chịu ảnh hưởng của gợi ý. Khi kết quả thật chưa về, theo dõi đầu vào và đầu ra, rồi ghép nhãn đúng lứa hồ sơ để kiểm lại, tránh coi ca chưa có nhãn là đúng.
