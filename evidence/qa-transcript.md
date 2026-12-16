# Nhật ký hội thoại hỏi đáp với Agent — Bài 07 (`ex07`)

> Ghi chép trung thực tiến trình hỏi đáp từng câu một để làm rõ nghiệp vụ từ câu gốc trong `ex07/docs/request.md`: *"Mỗi người một tuần chỉ được đặt một số giờ thôi."*

## Lượt 0 — Giao yêu cầu ban đầu
- **Người dùng:** Giao đề bài `[Nâng cao] Hỏi đáp và spec cho hạn mức giờ đặt phòng` (quy tắc: người dùng quyết, agent chỉ hỏi và khuyên, chưa viết code; hỏi từng câu một; làm rõ tuần tính từ thứ mấy, lịch đã hủy, đổi giờ làm dài thêm, người đã vượt hạn mức từ trước; viết `docs/specs/weekly-quota.md` đủ 5 phần; đối chiếu sửa chỗ lệch; tính tay 2 tiêu chí bằng dữ liệu mẫu Nam tuần 14/12).
- **Agent:** Đọc `ex07/docs/request.md` và kiểm tra dữ liệu mẫu trong `starter-booking-app/server/db.js`, rồi bắt đầu hỏi Câu 1.

---

## Câu 1 — Hạn mức giờ mỗi tuần và phạm vi áp dụng
- **Agent hỏi:** Mỗi người được đặt tối đa bao nhiêu giờ mỗi tuần, và mức này áp dụng chung cho mọi người, cộng dồn trên tất cả các phòng hay có phân biệt theo phòng/vai trò?
  - *Gợi ý:* Tối đa **5 giờ/tuần**, áp dụng chung mọi người và cộng dồn mọi phòng (vì app chỉ có trường `owner`, chưa có phân quyền, và hợp lý với dữ liệu mẫu 2,5 giờ của Nam).
- **Người dùng (lần 1):** `bạn chọn hộ`
- **Agent phản hồi:** Nhắc lại quy tắc *"người dùng quyết, agent chỉ hỏi và khuyên"*, không tự chốt thay; đưa 3 lựa chọn A (5 giờ/tuần chung mọi phòng), B (mức khác), C (*"chưa biết, cần hỏi chị Linh"*).
- **Người dùng chốt:** `A` → **5 giờ/tuần, áp dụng chung mọi người & cộng dồn tất cả các phòng.**

## Câu 2 — "Một tuần" tính từ thứ mấy đến thứ mấy?
- **Agent hỏi:** Phạm vi 1 tuần khi cộng tổng giờ theo ngày diễn ra lịch (`date`) được tính thế nào?
  - *A (Gợi ý):* Tuần lịch **Thứ Hai đến hết Chủ Nhật** (ví dụ tuần 14/12 gồm `2026-12-14` – `2026-12-20`).
  - *B:* Chủ Nhật đến hết Thứ Bảy.
  - *C:* 7 ngày trượt.
  - *D:* *"Chưa biết, cần hỏi chị Linh"*.
- **Người dùng chốt:** `A` → **Tuần lịch Thứ Hai đến hết Chủ Nhật.**

## Câu 3 — Lịch đã hủy có tính vào hạn mức không?
- **Agent hỏi:** Khi người dùng hủy lịch (`cancelled_at` được ghi nhận), số giờ đó có được hoàn lại vào quỹ giờ tuần không?
  - *A (Gợi ý):* **Không tính lịch đã hủy** (chỉ cộng các lịch `cancelled_at IS NULL`; hủy lịch hoàn lại quỹ giờ ngay).
  - *B:* Vẫn tính lịch đã hủy (hoặc chỉ hoàn nếu hủy trước một mốc thời gian).
  - *C:* *"Chưa biết, cần hỏi chị Linh"*.
- **Người dùng chốt:** `A` → **Không tính lịch đã hủy; hủy lịch hoàn lại quỹ giờ ngay.**

## Câu 4 — Đổi giờ làm lịch dài thêm kiểm tra thế nào?
- **Agent hỏi:** Khi bấm **Đổi giờ** trên một lịch có sẵn làm tổng giờ tuần vượt 5 giờ thì xử lý ra sao?
  - *A (Gợi ý):* **Bắt buộc kiểm tra hạn mức khi đổi giờ**: `(tổng giờ các lịch hiệu lực khác trong cùng tuần, trừ lịch đang sửa) + thời lượng mới`; nếu vượt 5 giờ thì từ chối, giữ nguyên lịch cũ và báo lỗi.
  - *B:* Không kiểm tra hạn mức khi đổi giờ.
  - *C:* *"Chưa biết, cần hỏi chị Linh"*.
- **Người dùng chốt:** `A` → **Kiểm tra hạn mức khi đổi giờ theo công thức loại trừ lịch đang sửa; vượt thì từ chối và giữ nguyên lịch cũ.**

## Câu 5 — Người đã vượt hạn mức từ trước xử lý thế nào?
- **Agent hỏi:** Giả sử trước khi bật luật, một người đã đặt sẵn 7 giờ trong tuần. Hệ thống xử lý ra sao?
  - *A (Gợi ý):* **Giữ nguyên** các lịch đã đặt (không tự hủy), **chặn đặt thêm lịch mới** trong tuần đó; khi **đổi giờ** lịch cũ thì **cho phép** nếu `thời lượng mới ≤ thời lượng cũ` (dời giờ hoặc rút ngắn), và **chặn** nếu làm dài thêm.
  - *B:* Giữ nguyên lịch cũ, nhưng chặn cả đặt mới lẫn mọi thao tác đổi giờ cho đến khi tổng ≤ 5 giờ.
  - *C:* Tự động hủy bớt các lịch đặt gần nhất.
  - *D:* *"Chưa biết, cần hỏi chị Linh"*.
- **Người dùng chốt:** `A` → **Giữ nguyên lịch cũ, chặn đặt mới; đổi giờ cho phép nếu ngắn hơn hoặc bằng cũ, chặn nếu dài thêm.**

## Câu 6 — Tính chính xác theo phút hay làm tròn, và chạm đúng 5 giờ có được không?
- **Agent hỏi:** Với lịch lẻ phút (ví dụ 45 phút, 1 giờ 30 phút) và trường hợp tổng đúng bằng 5 giờ (300 phút) thì tính ra sao?
  - *A (Gợi ý):* Tính **chính xác đến từng phút** (5 giờ = 300 phút, không làm tròn) và **cho phép chạm đúng 5 giờ** (`≤ 300 phút` hợp lệ; từ 301 phút trở lên mới chặn).
  - *B:* Tính theo phút nhưng chặn ngay khi chạm 5 giờ (`< 300 phút`).
  - *C:* Làm tròn lên theo block 30 phút / 1 giờ.
  - *D:* *"Chưa biết, cần hỏi chị Linh"*.
- **Người dùng chốt:** `A` → **Tính chính xác theo từng phút và cho phép chạm đúng 300 phút.**

## Câu 7 — Hiển thị quỹ giờ trên giao diện & câu báo lỗi
- **Agent hỏi:** Trên giao diện có cần hiện sẵn số giờ đã dùng/còn lại hay chỉ báo lỗi khi bấm gửi vượt hạn mức?
  - *A (Gợi ý):* **Chỉ báo lỗi bằng tiếng Việt** khi bấm Đặt phòng / Lưu giờ mà vượt hạn mức (nêu rõ hạn mức, số giờ đã đặt và còn lại trong tuần); chưa thêm bộ đếm trên giao diện.
  - *B:* Hiện sẵn dòng số giờ đã dùng / 5 giờ ngay trên màn Đặt phòng + báo lỗi khi vượt.
  - *C:* *"Chưa biết, cần hỏi chị Linh"*.
- **Người dùng chốt:** `A` → **Chỉ báo lỗi tiếng Việt khi vượt hạn mức, không thêm bộ đếm trên UI.**

## Câu 8 — Ngoại lệ vượt hạn mức / xin duyệt
- **Agent hỏi:** Có cần ngoại lệ cho một số người (quản lý, trợ lý) hoặc luồng xin duyệt vượt hạn mức không?
  - *A (Gợi ý):* **Không có ngoại lệ** ở phiên bản đầu (đưa vào phần *Không làm*).
  - *B:* Có danh sách miễn trừ hoặc nút gửi yêu cầu duyệt.
  - *C:* *"Chưa biết, cần hỏi chị Linh"*.
- **Người dùng chốt:** `A` → **Không làm ngoại lệ hay luồng duyệt ở phiên bản đầu.**
