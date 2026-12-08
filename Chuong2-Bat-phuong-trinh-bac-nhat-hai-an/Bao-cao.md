# Báo cáo – Chương 2: Bất phương trình và hệ bất phương trình bậc nhất hai ẩn

File: `Chuong2-Bat-phuong-trinh-bac-nhat-hai-an.tex` (chép vào `Data/` rồi `\input{Data/Chuong2-Bat-phuong-trinh-bac-nhat-hai-an}`).
Đã biên dịch thử với mẫu Main v1.4.1, không sửa mẫu: không lỗi, cả khi hiện lời giải (27 trang) và khi bật `\anloigiai` (16 trang).

Số lượng: 20 ví dụ (`vd`, có 2 ví dụ bổ sung), 14 bài tập tự luyện (`bt`), 50 câu trắc nghiệm (`ex`). Câu nào cũng có lời giải.

## Cách sắp xếp
- Mỗi bài gồm: A. Tóm tắt lý thuyết (kiến thức → dạng toán → ví dụ) → B. Bài tập tổng hợp tự luyện → C. Bài tập trắc nghiệm (Phần I/II/III).
- Theo yêu cầu 6, mục "Rèn luyện kĩ năng giải toán" của bản gốc được gộp vào phần A: mỗi dạng toán đứng ngay sau kiến thức tương ứng. Không mất nội dung nào. Số thứ tự ví dụ do mẫu tự đánh nên có thể lệch so với bản gốc. Ví dụ, "Ví dụ 1, Ví dụ 2" minh họa cách biểu diễn miền nghiệm trong phần lý thuyết thành VD4, VD5.
- Ô phương pháp của các dạng toán trong bản gốc để trống, trừ dạng "Ứng dụng của hệ bất phương trình". Mình viết thêm phương pháp ngắn, đánh dấu `%----- PHƯƠNG PHÁP BỔ SUNG -----` (5 chỗ).
- 47 hình miền nghiệm được vẽ lại bằng TikZ theo cùng một quy ước: phần bị gạch là phần **không** thuộc miền nghiệm, bờ nét đứt là bờ không thuộc miền nghiệm. Chương này không có bảng xét dấu nên không dùng tkz-tab.

## Các chỗ đề gốc có vấn đề (đề vẫn giữ nguyên, chỉ ghi chú trong lời giải)
| Vị trí | Vấn đề |
|---|---|
| Bài 1 – VD7 | "Từ 200 đến 300 nghìn đồng" cho ra hai bất phương trình (200 ≤ x + 2y ≤ 300), không phải một như đề yêu cầu. |
| Bài 1 – TN Câu 14 | Đề không nói có kể bờ d hay không. Nếu không kể bờ thì A (x − y > 4) cũng đúng. Đã chọn D theo đáp án gốc, vì bờ vẽ nét liền. |
| **Bài 1 – TN Câu 16** | **Bảng đáp án gốc ghi B, nhưng hình B có bờ là 3x + 2y = −6. Đáp án đúng là C.** |
| **Bài 1 – TN Câu 17** | **Không phương án nào đúng. Bất phương trình đúng là 13x + 10y ≥ 26. Đáp án gốc C (≤ 26) ngược chiều với "tối thiểu". Đã chọn D (> 26), là phương án gần nhất.** |
| **Bài 1 – TN Câu 20** | **Theo số liệu, kết quả là 2x + 3y ≤ 2620, còn phương án D ghi 2720. Đã chọn D và ghi chú.** |
| **Bài 1 – ĐS Câu 22** | **Bảng đáp án gốc ghi S-S-S-S. Tính lại thì ý b) (bộ (1;1) cho 7 ≥ 0) và ý d) (hình vẽ đúng) đều Đúng. Đáp án đúng: S-Đ-S-Đ.** |
| Bài 2 – ĐS Câu 19 | Đề không cho giới hạn trên của lượng nguyên liệu. Giả thiết: chỉ cần x ≥ 0, y ≥ 0. |
| Bài 2 – TLN Câu 24 | Lỗi đánh máy "Xưởng sản xuấ loại sản xuất loại I và II". Đáp số 32 tính theo đơn vị triệu đồng. |

Các câu còn lại khớp với bảng đáp án gốc. Riêng Bài 2, toàn bộ 25 câu khớp.

## Ví dụ bổ sung (tìm dòng `%----- VÍ DỤ BỔ SUNG -----`)
1. Bài 1 – Định nghĩa bất phương trình bậc nhất hai ẩn: nhận dạng bất phương trình và chỉ ra a, b, c, kể cả các trường hợp a = 0 hoặc b = 0 (2x ≥ 7, −y < 4) và một trường hợp không phải (x + y² > 1).
2. Bài 1 – Các bước biểu diễn miền nghiệm: bản gốc chỉ có ví dụ trong đó điểm thử cho mệnh đề **đúng**. Mình bổ sung x + 2y ≥ 4, một ví dụ trong đó điểm thử O cho mệnh đề **sai**, có hình TikZ.

## Phần còn trống / chưa xử lý
- Không còn phần nào trống: mọi ví dụ, bài tập và câu hỏi đều đã có lời giải.
- Trong mẫu, các ô "Phát biểu" của câu đúng sai có chứa hình (Bài 1 Câu 21, 22) hiển thị hình ngay trong bảng. Nếu thấy chật, có thể thu nhỏ hình hoặc đưa ra ngoài bảng.
