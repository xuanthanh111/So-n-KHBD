# Báo cáo – Chương 3: Hệ thức lượng trong tam giác. Giải tam giác

File: `Chuong3-He-thuc-luong-trong-tam-giac.tex` (chép vào `Data/` rồi `\input{Data/Chuong3-He-thuc-luong-trong-tam-giac}`).
Đã biên dịch thử với mẫu Main v1.4.1, không sửa mẫu: không lỗi, cả khi hiện lời giải (21 trang) và khi bật `\anloigiai` (13 trang).

Số lượng: 27 ví dụ (`vd`, có 1 ví dụ bổ sung), 13 bài tập tự luyện (`bt`), 20 câu trắc nghiệm (`ex`). Câu nào cũng có lời giải.

## Cách sắp xếp
- §1: A. Tóm tắt lý thuyết → C. Bài tập trắc nghiệm. Bản gốc không có bài tập tự luyện cho §1.
- §2: A. Tóm tắt lý thuyết → B. Bài tập tự luyện. Bản gốc không có phần trắc nghiệm cho §2.
- Theo yêu cầu 6, mục "Rèn luyện kĩ năng giải toán" được gộp vào phần A, mỗi dạng toán đứng ngay sau kiến thức tương ứng:
  - §1: DT1 ngay sau "Giá trị lượng giác của một góc". DT2 và DT3 sau "Mối quan hệ giữa các giá trị lượng giác", vì cả hai dùng công thức góc bù, góc phụ.
  - §2: DT1 sau định lý cô-sin, DT2 sau định lý sin, DT3 sau công thức diện tích. DT4 (kèm công thức trung tuyến) và DT5 (thực tiễn) đứng cuối.
- Nội dung "Nhận dạng" của DT1 và DT2 trong bản gốc được đặt vào ô phương pháp. Các ô phương pháp còn trống được viết thêm, đánh dấu `%----- PHƯƠNG PHÁP BỔ SUNG -----` (5 chỗ).
- Hình vẽ lại bằng TikZ (25 hình):
  - nửa đường tròn đơn vị: định nghĩa, góc bù, góc phụ, VD1, VD2, VD3, TN Câu 16, TN Câu 20
  - tam giác cho định lý cô-sin, định lý sin (có đường tròn ngoại tiếp), đường trung tuyến
  - hai tàu thủy, cù lao giữa sông, tháp Chàm Por Klong Garai
  - BT6 khúc sông, BT7 tòa nhà và ăng-ten, BT8 cái ao, BT9 tháp truyền hình, BT10 tháp trên đồi, BT11 la bàn và hải trình, BT13 con diều
- Không có bảng xét dấu nên không dùng tkz-tab. Bảng giá trị lượng giác dùng `tabular`; ô không xác định ghi "∥" như bản gốc.

## Các chỗ đề gốc có vấn đề (đề vẫn giữ nguyên, chỉ ghi chú trong lời giải)
| Vị trí | Vấn đề |
|---|---|
| **§1 – VD7d** | **"tan α = 3 và 90° < α < 180°" mâu thuẫn, vì góc tù có tan âm. Không tồn tại α. Lời giải nêu thêm kết quả nếu đề muốn cho tan α = −3.** |
| §1 – VD8d | tan(A − B + C) = −tan 2B chỉ có nghĩa khi B ≠ 45°. Đề không nêu điều kiện này. |
| §1 – TN Câu 10 | Phương án D ghi (a² − 11)/2, có lẽ là lỗi đánh máy. Đáp án C không bị ảnh hưởng. |
| §1 – ĐS Câu 15 | Bốn ý được đánh nhãn A, B, C, D thay cho a), b), c), d). Trong file dùng `\choiceTF` nên hiển thị a)–d). |
| §2 – VD8 | Đề không nói cạnh nào ứng với đỉnh nào. **Giả thiết: a = BC = 13, b = 14, c = 15** (ảnh hưởng đến h_a). |
| §2 – VD10 | sin A = √3/2 cho hai trường hợp A = 60° hoặc 120°, nên BC = √13 hoặc √37. Đề không loại trường hợp nào nên lời giải nêu cả hai. |
| §2 – VD18 | Đề hỏi "gần với kết quả nào nhất" nhưng không có phương án. Lời giải nêu CD ≈ 22,67 m. |
| **§2 – BT7** | **Đáp số in trong đề (Â = 15°, B̂ = 45°, Ĉ = 120°, h = 23,5 m) không khớp với số liệu 75° và 45°. Tính đúng theo đề: Â = 30°, B̂ = 15°, Ĉ = 135°, tòa nhà cao ≈ 12,56 m. Dòng "Đáp số" vẫn giữ nguyên.** |
| §2 – BT12 | Lỗi chính tả "đỉ được". |
| §2 – BT13 | Giả thiết: mắt hai bạn A, B cùng nằm trên một đường thẳng đứng sát tường tòa nhà. Kết quả ≈ 26 m. |

Bản gốc không có bảng đáp án cho chương này. Mình tự giải tất cả: §1 Phần I 1B 2A 3C 4D 5D 6C 7C 8A 9A 10C 11C 12A; Phần II Câu 13 Đ-S-S-Đ, Câu 14 Đ-S-Đ-S, Câu 15 Đ-Đ-S-Đ, Câu 16 S-Đ-Đ-Đ; Phần III 1; −1; −0,5; 0,4.

## Ví dụ bổ sung (tìm dòng `%----- VÍ DỤ BỔ SUNG -----`)
1. §1 – Các công thức cơ bản ①③④⑤: bản gốc không có ví dụ nào dùng trực tiếp các công thức này trước dạng 3. Mình bổ sung ví dụ "cho tan α = 2 (α nhọn), tính cot α, cos α, sin α" và chứng minh (sin α + cos α)² + (sin α − cos α)² = 2.

Các phần lý thuyết còn lại đã có ví dụ minh họa đủ:
- bảng giá trị: VD1, VD2
- góc bù, góc phụ: VD4–VD6
- định lý cô-sin: tính cạnh (VD1, VD2) và tính góc (VD2, VD3)
- định lý sin: tính cạnh và R (VD4, VD5)
- năm công thức diện tích: VD6–VD10
- công thức trung tuyến: VD11, VD12

## Phần còn trống / chưa xử lý
- Không còn phần nào trống: mọi ví dụ, bài tập và câu hỏi đều đã có lời giải.
- Hình BT7 (tòa nhà) vẽ minh họa, không theo tỉ lệ, vì số liệu đề và đáp số gốc không khớp nhau.
