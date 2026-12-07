# Báo cáo – Chương 7: Đại số tổ hợp

File: `Chuong7-Dai-so-to-hop.tex` (chép vào `Data/` rồi `\input{Data/Chuong7-Dai-so-to-hop}`).
Đã biên dịch thử với mẫu Main v1.4.1, không sửa mẫu: không lỗi, cả khi hiện lời giải (42 trang) và khi bật `\anloigiai` (23 trang).

Số lượng: 46 ví dụ (`vd`, có 7 ví dụ bổ sung), 43 bài tập tự luyện (`bt`), 90 câu trắc nghiệm (`ex`). Câu nào cũng có lời giải.

## Cách sắp xếp
- Mỗi bài gồm: A. Lý thuyết cần nhớ → B. Bài tập tự luyện → C. Bài tập trắc nghiệm (Phần I/II/III).
- Theo yêu cầu 6, các dạng toán và ví dụ được đưa vào phần A, ngay sau kiến thức tương ứng. Vì vậy mục "Rèn luyện kĩ năng giải toán / Phân loại và phương pháp giải toán" của bản gốc không còn là một tiêu đề riêng, nhưng không mất nội dung nào. Số thứ tự ví dụ do mẫu tự đánh nên có thể lệch so với bản gốc.
- Bản gốc ghi "Chương 8"; số chương trong file do `\chapter` tự đánh.
- Ô phương pháp của nhiều dạng toán trong bản gốc để trống. Mình đã viết thêm phương pháp ngắn, đánh dấu bằng dòng `%----- PHƯƠNG PHÁP BỔ SUNG -----`.
- Tài liệu không có bảng xét dấu hay bảng biến thiên nào nên không dùng tkz-tab. Tất cả hình đều vẽ lại bằng TikZ: sơ đồ cây, xúc xắc, mạng đường đi, bản đồ 5 xã, tin nhắn OTP, khóa số, thẻ nhân viên, đồ thị đường một chiều, lưới 2×2, hình tam giác đếm, các đường thẳng song song.

## Các chỗ đề gốc có vấn đề (đề vẫn giữ nguyên, chỉ ghi chú trong lời giải)
| Vị trí | Vấn đề |
|---|---|
| §1 VD4b | Không có đáp số; cụm "hai phương tiện khác nhau" hiểu được hai cách. Lời giải chọn "khác loại phương tiện" → 248; nếu hiểu là "khác chuyến" thì 380. |
| §1 TN Câu 5 | Câu hỏi bị lặp cụm "có bao nhiêu kết quả". |
| §2 VD (DT1) "Cho tập S…", VD "S={0..6}", BT7 | Đặt tên tập là S nhưng câu hỏi lại ghi "tập A". |
| §2 VD 7 nam 3 nữ, ý b | "hàng học" → hiểu là "hàng dọc". |
| **§2 BT17** | **Đáp số gốc 1440 sai; đáp số đúng là 720.** |
| §2 TN Câu 5 | Các phương án ghi A_m^4, đúng phải là A_n^4. |
| §2 TN Câu 6 | Phương án C ghi "A² − n", thiếu chỉ số dưới. |
| §2 TN Câu 23 | Trùng nội dung với ví dụ "Thầy giáo Dương" ở phần Tổ hợp. |
| §3 TN Câu 11 | Ghi "α ∈ ℝ" nhưng tham số là a; câu này trùng Câu 17. |
| §3 TN Câu 16 | Trùng ví dụ ở dạng 2 (tổng hệ số 1024, hệ số x¹²). |
| **§3 TN Câu 18** | **Không phương án nào đúng: kết quả đúng là 13440. Đã chọn D (13340) vì nhiều khả năng là lỗi đánh máy.** |
| §3 ĐS Câu 23c | "Số hạng chứa x²y² là 80": thực ra số hạng là 80x²y², còn 80 là hệ số. Lời giải hiểu theo hệ số → Đúng. |
| §3 ĐS Câu 24 | Chữ "của" bị lặp ("Hệ số của của x³"). |
| **§3 TLN Câu 30** | **Đề hỏi hai đại lượng (năm nào, bao nhiêu tiền) nhưng chỉ có một ô trả lời. Ô trả lời ghi 1000 (triệu đồng); lời giải nêu thêm thời điểm là n = 200 tháng ≈ năm thứ 17.** |
| §1 TN Câu 20, §2 BT9 | Đề không nói rõ. Giả thiết: các bông hoa đôi một khác nhau; mỗi vé số trúng nhiều nhất một giải. |

## Ví dụ bổ sung (tìm dòng `%----- VÍ DỤ BỔ SUNG -----`)
1. §1 – Quy tắc cộng: ví dụ hai câu lạc bộ có thành viên chung, cho thấy vì sao điều kiện "không trùng nhau" là bắt buộc.
2. §2 – Chỉnh hợp: tính A₅³ và A₅⁵ theo cả hai công thức, minh họa A_n^n = P_n và quy ước 0! = 1.
3. §2 – Tổ hợp: liệt kê các tổ hợp chập 2 của 5 phần tử, kiểm tra C = A/k!, và giải thích C₅⁰ = 1 (tập rỗng).
4. §2 – Công thức ①: tính C₂₀¹⁸ và giải C₁₂ˣ = C₁₂ˣ⁺⁴.
5. §2 – Công thức ② (Pascal): tính C₇³ + C₇⁴ và rút gọn C₁₀⁴ + 2C₁₀⁵ + C₁₀⁶.
6. §3 – Hai hệ quả của nhị thức (tổng bằng 2ⁿ, tổng đan dấu bằng 0): tính các tổng với n = 10.
7. §3 – Mục "Chú ý" (số số hạng, tổng số mũ, hệ số đối xứng): ví dụ với (a+b)⁷, đủ cả 3 ý.

## Phần còn trống / chưa xử lý
- Không còn câu nào thiếu lời giải hay thiếu hình.
- Không tạo bảng đáp án (`\Opensolutionfile` / `\indapan`) vì yêu cầu chỉ là phần nội dung. Nếu cần, thầy/cô thêm các lệnh này như trong `Mau-de-thi.tex`.
- Hình xúc xắc, khóa số, thẻ nhân viên là hình minh họa vẽ lại gần giống bản gốc, không giống hệt ảnh.
