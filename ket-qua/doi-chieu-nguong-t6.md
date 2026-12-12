# Đối chiếu hai ngưỡng trên cùng hồ sơ T6

Dùng [nhật ký vận hành](../du-lieu/nhat-ky-van-hanh.csv), lọc T6 và giữ nguyên điểm. Đề xuất duyệt khi điểm lớn hơn hoặc bằng ngưỡng. DI là tỷ lệ duyệt thấp hơn chia cho tỷ lệ cao hơn giữa hai giới, theo `theo_doi.py`.

| Ngưỡng | Đề xuất duyệt nữ | Đề xuất duyệt nam | Tổng duyệt | Tỷ lệ duyệt | DI |
|---|---:|---:|---:|---:|---:|
| 0.58 | 78/268 | 251/532 | 329 | 0.4113 | 0.6169 |
| 0.50 | 114/268 | 299/532 | 413 | 0.5162 | 0.7569 |

Chỉ các điểm trong khoảng [0.50, 0.58) đổi đề xuất. Đối chiếu với [kết quả tái hiện](tai-hien.txt). Không suy ra nhân viên sẽ quyết định thế nào nếu thấy đề xuất khác.
