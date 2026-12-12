# Ghi chép Lab 11

## Ba câu

- Tháng 3 và tháng 4 đều có PSI cao. Vì sao nhóm xử lý hai tháng khác nhau: Ở T3, tôi chọn điều tra cơ cấu tuyển mới vì PSI kinh nghiệm lên 0.1738 sau TD-02 nhưng tỷ lệ khớp vẫn đạt 0.6850. T4 đổi đề theo TD-03, PSI điểm 1.2862 và khớp chỉ 0.5663 nên phải dừng để kiểm tra lại ý nghĩa điểm.
- Tháng 6 không có biểu đồ trôi nào giải thích được tỷ lệ duyệt giảm. Điều gì trong vết kiểm toán đã giải thích, và nếu không có sổ đăng ký thì sao: Q04002 có điểm 0.5534, nằm giữa ngưỡng duyệt 0.50 và ngưỡng chạy 0.58. Sổ và TD-01 xác nhận cấu hình được phép, còn nhật ký thay đổi không có lần duyệt mới. Thiếu sổ sẽ khó chứng minh đúng bản trọng số và phân biệt sửa mô hình với đổi ngưỡng.
- Một ngưỡng nhóm đặt ở chu trình 3 mà sau Lab nhóm muốn sửa, và vì sao: Tôi đề xuất thử nâng ngưỡng cảnh báo tỷ lệ khớp từ 0.65 lên 0.66 trên dữ liệu kỳ tới, giữ dừng 0.60. T5 đã xuống 0.6400 so với nền 0.69, nên cần kiểm tra liệu cảnh báo sớm hơn có giúp giảm số hồ sơ phải rà lại. Chỉ thay sau kiểm định độc lập, giữ nguyên sáu tháng đã báo cáo.

## Nguồn đã kiểm lại

- [SEC, BNET Reject E-mail Messages](https://www.sec.gov/files/litigation/admin/2013/34-70694.pdf), [NYDFS, tr. 6](https://www.dfs.ny.gov/system/files/documents/2021/03/rpt_202103_apple_card_investigation.pdf), [Fed/OCC, SR 11-7, tr. 11](https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107a1.pdf).
- [Sổ](../ket-qua/so-mo-hinh.json), [giám sát](../ket-qua/theo-doi.csv), [mức](../ket-qua/canh-bao.md), [tái hiện T5, T6 và Q04002](../ket-qua/tai-hien.txt), [thay đổi](../du-lieu/nhat-ky-thay-doi.csv) và [phân quyền](../du-lieu/vai-tro.csv).
- [Phần B](lab-11-phan-b/README.md) cung cấp số liệu bài đọc Wong và giả định tình huống EEOC. Tính lại trên [dữ liệu tuần](../du-lieu/epic-covid-canh-bao.csv). [Phần C](lab-11-phan-c/README.md) và các bảng phan-b, phan-c trong ket-qua là căn cứ thống kê.
- [Đối chiếu ngưỡng T6](../ket-qua/doi-chieu-nguong-t6.md) tính lại số đề xuất theo giới từ cùng 800 điểm trong nhật ký vận hành. [Danh mục AI](../capstone/khung-ai/danh-muc-ai.csv) xác định vai trò của chủ hệ thống FaceCheck (A11).

## Phương pháp và phạm vi hỗ trợ

Tôi dùng Codex để đọc nguồn, chạy script, phân tích kết quả và soạn bài. Các hành động, thời hạn và ngưỡng là đề xuất cho mô phỏng. Đăng ký trước phần B ở commit 9b802df. Ngưỡng vận hành phần A được chọn sau khi xem dữ liệu và chỉ dùng hồi cứu.
