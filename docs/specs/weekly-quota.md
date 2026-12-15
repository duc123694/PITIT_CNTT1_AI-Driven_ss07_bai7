# Spec: Hạn mức giờ đặt phòng theo tuần

## Vấn đề
Trên ứng dụng đặt phòng họp (`starter-booking-app`), một số người đặt giữ phòng quá nhiều giờ trong tuần khiến người khác khó tìm phòng trống. Chị Linh yêu cầu giới hạn tổng số giờ mỗi người được đặt trong một tuần (`ex07/docs/request.md`).

## Phạm vi
- **Làm:**
  - Áp dụng hạn mức tối đa **5 giờ/tuần (300 phút)** cho mỗi người (`owner`), cộng dồn trên tất cả các phòng.
  - Tính tuần theo tuần lịch từ **Thứ Hai đến hết Chủ Nhật** dựa trên ngày diễn ra lịch đặt (`date`).
  - Kiểm tra hạn mức ở phía server (API) cho cả hai thao tác: **Đặt phòng mới** (`POST /api/bookings`) và **Đổi giờ** (`PATCH /api/bookings/:id/reschedule`).
  - Tính thời lượng chính xác theo phút; chỉ cộng các lịch còn hiệu lực (`cancelled_at IS NULL`).
  - Xử lý rõ trường hợp người đã vượt hạn mức từ trước khi áp dụng quy định.
  - Trả về và hiển thị thông báo lỗi bằng tiếng Việt trên vùng báo lỗi sẵn có của màn **Đặt phòng** và **Đổi giờ** khi vượt hạn mức.
- **Không làm:**
  - Không thêm khu vực/thanh hiển thị số giờ đã dùng hoặc còn lại trên màn **Đặt phòng** hay **Lịch của tôi** (chỉ hiện thông báo lỗi khi người dùng bấm gửi mà vượt hạn mức).
  - Không phân biệt hạn mức theo từng phòng hay theo vai trò/chức vụ.
  - Không làm cơ chế miễn trừ, ngoại lệ vượt hạn mức hay luồng gửi yêu cầu xin duyệt.
  - Không làm màn hình quản trị để cấu hình thay đổi số giờ hạn mức.
  - Không tự động hủy các lịch đã đặt từ trước khi áp dụng luật.

## Hành vi
1. **Quy tắc tính tổng giờ trong tuần:**
   - Mỗi người (`owner`) có hạn mức tối đa **5 giờ/tuần = 300 phút**, cộng dồn tất cả các phòng.
   - Ranh giới một tuần là **tuần lịch từ Thứ Hai đến hết Chủ Nhật** (7 ngày liên tiếp) chứa ngày `date` (`YYYY-MM-DD`) của lịch đang đặt hoặc đang đổi giờ. Ví dụ: ngày `2026-12-14` (Thứ Hai) và `2026-12-20` (Chủ Nhật) cùng thuộc tuần `14/12–20/12`; ngày `2026-12-21` (Thứ Hai) thuộc tuần mới `21/12–27/12`.
   - Thời lượng mỗi lịch được tính chính xác theo phút: `durationMinutes = toMinutes(end_time) - toMinutes(start_time)`, không làm tròn.
   - Chỉ cộng các lịch của cùng `owner` trong cùng tuần lịch đang có hiệu lực (`cancelled_at IS NULL`). Lịch đã hủy (`cancelled_at IS NOT NULL`) không được tính.
2. **Khi đặt phòng mới (`POST /api/bookings`):**
   - Sau khi kiểm tra dữ liệu đầu vào hợp lệ (`endTime > startTime`, đủ thông tin) và không trùng phòng, hệ thống tính:
     `projectedTotal = currentActiveMinutesInWeek + newBookingMinutes`
   - Nếu `projectedTotal <= 300`: cho phép đặt phòng như bình thường (HTTP `201`).
   - Nếu `projectedTotal > 300`: từ chối đặt phòng (HTTP `409`), không tạo dòng lịch mới, trả về lỗi tiếng Việt nêu rõ hạn mức 5 giờ/tuần, số giờ đã đặt và số giờ còn lại trong tuần đó.
     - Ví dụ mẫu thông báo: `"Vượt hạn mức 5 giờ/tuần. Bạn đã đặt 2 giờ 30 phút trong tuần 14/12–20/12, chỉ còn 2 giờ 30 phút."`
     - Nếu người dùng đã đặt từ 5 giờ trở lên trong tuần, phần còn lại ghi `"chỉ còn 0 phút"`.
3. **Khi hủy lịch (`PATCH /api/bookings/:id/cancel`):**
   - Lịch được đánh dấu `cancelled_at` như quy ước hiện tại; số phút của lịch đó lập tức không còn được cộng vào tổng giờ tuần, tức quỹ giờ được hoàn lại ngay.
4. **Khi đổi giờ (`PATCH /api/bookings/:id/reschedule`):**
   - Sau khi kiểm tra giờ hợp lệ (`endTime > startTime`), lịch tồn tại và không trùng phòng, hệ thống tính:
     - `oldDuration = toMinutes(existing.end_time) - toMinutes(existing.start_time)`
     - `newDuration = toMinutes(newEndTime) - toMinutes(newStartTime)`
     - `otherActiveMinutes = tổng số phút các lịch còn hiệu lực khác của cùng owner trong cùng tuần (id != existing.id)`
     - `projectedTotal = otherActiveMinutes + newDuration`
   - Cho phép đổi giờ nếu `projectedTotal <= 300`, **hoặc** nếu `newDuration <= oldDuration` (cho phép dời khung giờ hoặc rút ngắn lịch ngay cả khi người dùng đang vượt hạn mức từ trước).
   - Nếu `projectedTotal > 300` **và** `newDuration > oldDuration`: từ chối đổi giờ (HTTP `409`), giữ nguyên lịch cũ (không ghi `cancelled_at`, không thêm dòng mới), trả về thông báo lỗi tiếng Việt nêu rõ hạn mức 5 giờ/tuần, tổng giờ hiện đã đặt trong tuần và số giờ còn lại (`max(0, 300 - (otherActiveMinutes + oldDuration))`), hiển thị ngay dưới form **Đổi giờ**.

## Trường hợp biên
- **Chạm đúng trần 5 giờ (`projectedTotal === 300`):** Được phép đặt hoặc đổi giờ. Chỉ chặn từ `301 phút` trở lên (`projectedTotal > 300`).
- **Lịch có phút lẻ (ví dụ 45 phút, 1 giờ 30 phút):** Cộng chính xác từng phút, không làm tròn lên hay xuống.
- **Lịch đã hủy:** Không tính vào tổng tuần. Hủy một lịch rồi đặt lại lịch mới trong cùng tuần phải thành công ngay nếu tổng mới `<= 300` phút.
- **Đổi giờ lịch đang có (không tính trùng bản thân):** Khi đổi giờ một lịch, bắt buộc loại trừ dòng lịch cũ (`id != existing.id`) khỏi `otherActiveMinutes` trước khi cộng `newDuration`.
- **Người đã vượt hạn mức từ trước (ví dụ đã có 6 giờ hoặc 7 giờ trong tuần trước khi bật luật):**
  - Toàn bộ lịch đã đặt từ trước được **giữ nguyên**, không tự động hủy.
  - Mọi yêu cầu **đặt thêm lịch mới** trong tuần đó đều bị chặn (vì `projectedTotal > 300`).
  - Yêu cầu **đổi giờ** một lịch cũ trong tuần đó:
    - Nếu `newDuration <= oldDuration` (dời sang khung giờ khác cùng độ dài hoặc rút ngắn bớt): **cho phép** (nếu không trùng phòng).
    - Nếu `newDuration > oldDuration` (kéo dài thêm): **chặn** và giữ nguyên lịch cũ.
- **Đặt lịch sang tuần khác (ranh giới Chủ Nhật -> Thứ Hai):** Lịch ngày Chủ Nhật `2026-12-20` tính vào tuần `14/12–20/12`; lịch ngày Thứ Hai `2026-12-21` tính vào tuần `21/12–27/12`. Đầy 5 giờ ở tuần `14/12–20/12` vẫn đặt được tối đa 5 giờ ở tuần `21/12–27/12`.
- **Nhiều phòng khác nhau của cùng một người:** Tổng giờ cộng dồn tất cả các phòng của cùng `owner` trong tuần, không tính riêng theo từng phòng.
- **Nhiều người khác nhau:** Hạn mức tính độc lập theo từng `owner`. Lịch của Hà không ảnh hưởng đến quỹ giờ của Nam.
- **Trùng phòng đồng thời vượt hạn mức:** Hệ thống kiểm tra theo thứ tự cố định: (1) dữ liệu hợp lệ (`400`) → (2) trùng phòng (`409`, `"Phòng đã có người đặt trong giờ này"`) → (3) hạn mức tuần (`409`). Nếu lịch vừa trùng phòng vừa vượt hạn mức thì trả lỗi trùng phòng và không lưu lịch.
- **Kiểm tra qua API trực tiếp:** Luật được thực thi tại backend (`POST /api/bookings` và `PATCH /api/bookings/:id/reschedule`), nên gọi API trực tiếp bỏ qua giao diện vẫn bị chặn như nhau.

## Tiêu chí nghiệm thu
*(Dữ liệu mẫu ban đầu tuần `14/12–20/12` của Nam trong `starter-booking-app`: lịch #1 Phòng Sen `2026-12-14` `09:00–10:00` = 60 phút; lịch #2 Phòng Mai `2026-12-15` `14:00–15:30` = 90 phút; tổng = **150 phút = 2 giờ 30 phút**, còn lại **150 phút = 2 giờ 30 phút**. Lịch của Hà `2026-12-14` `13:30–14:30` không tính vào Nam.)*

1. **Đặt mới chạm đúng trần 5 giờ thành công:**
   - **Bối cảnh:** Dữ liệu mẫu ban đầu (Nam đang có 150 phút trong tuần `14/12–20/12`).
   - **Thao tác:** Đặt cho Nam, Phòng Trúc, ngày `2026-12-16`, `09:00–11:30` (150 phút).
   - **Kết quả:** Đặt thành công (HTTP `201`, hiện `"Đã đặt phòng"`). Tổng tuần `14/12–20/12` của Nam đạt đúng 300 phút (5 giờ).
2. **Đặt mới vượt quá 5 giờ bị chặn và báo lỗi tiếng Việt:**
   - **Bối cảnh:** Dữ liệu mẫu ban đầu (Nam đang có 150 phút trong tuần `14/12–20/12`).
   - **Thao tác:** Đặt cho Nam, Phòng Sen, ngày `2026-12-16`, `09:00–12:00` (180 phút → tổng dự kiến 330 phút).
   - **Kết quả:** Bị từ chối (HTTP `409`), không thêm lịch vào cơ sở dữ liệu; giao diện hiện thông báo lỗi tiếng Việt nêu rõ hạn mức 5 giờ/tuần, đã dùng `2 giờ 30 phút` và còn lại `2 giờ 30 phút` trong tuần `14/12–20/12`.
3. **Đặt mới vượt đúng 1 phút bị chặn (tính chính xác theo phút):**
   - **Bối cảnh:** Dữ liệu mẫu ban đầu (Nam đang có 150 phút trong tuần `14/12–20/12`).
   - **Thao tác:** Đặt cho Nam, Phòng Sen, ngày `2026-12-16`, `09:00–11:31` (151 phút → tổng dự kiến 301 phút).
   - **Kết quả:** Bị từ chối (HTTP `409`), không tạo lịch mới.
4. **Hủy lịch hoàn lại quỹ giờ ngay lập tức:**
   - **Bối cảnh:** Nam đã đặt chạm 300 phút trong tuần `14/12–20/12` (gồm lịch #1 `09:00–10:00` = 60 phút).
   - **Thao tác:** Hủy lịch #1, sau đó đặt lịch mới cho Nam vào `2026-12-17`, `10:00–11:00` (60 phút).
   - **Kết quả:** Hủy thành công (ghi `cancelled_at`), tổng hiệu lực giảm còn 240 phút; đặt lịch mới 60 phút thành công (tổng lại đúng 300 phút).
5. **Đổi giờ làm dài thêm vượt 5 giờ bị chặn và giữ nguyên lịch cũ:**
   - **Bối cảnh:** Dữ liệu mẫu ban đầu (Nam có lịch #1 `14/12` `09:00–10:00` = 60 phút và lịch #2 `15/12` `14:00–15:30` = 90 phút).
   - **Thao tác:** Mở **Lịch của tôi**, bấm **Đổi giờ** lịch #1 thành `09:00–13:00` (240 phút → tổng dự kiến `90 + 240 = 330` phút).
   - **Kết quả:** Bị từ chối (HTTP `409`), hiện thông báo lỗi tiếng Việt ngay dưới form đổi giờ; lịch #1 vẫn giữ nguyên `09:00–10:00` và không bị ghi `cancelled_at`.
6. **Đổi giờ kéo dài nhưng tổng mới `<= 5` giờ thành công (không cộng trùng giờ cũ):**
   - **Bối cảnh:** Dữ liệu mẫu ban đầu (Nam có lịch #1 = 60 phút, lịch #2 = 90 phút).
   - **Thao tác:** Đổi giờ lịch #1 (`2026-12-14`, Phòng Sen) thành `09:00–12:30` (210 phút → tổng dự kiến `90 + 210 = 300` phút).
   - **Kết quả:** Thành công (HTTP `200`), lịch cũ được hủy (`cancelled_at`), lịch mới `09:00–12:30` được tạo và hiển thị trên **Lịch của tôi**.
7. **Ranh giới tuần lịch Thứ Hai – Chủ Nhật:**
   - **Bối cảnh:** Nam đã có đủ 300 phút trong tuần `14/12–20/12`.
   - **Thao tác:**
     - (a) Đặt thêm 30 phút vào Chủ Nhật `2026-12-20` (`10:00–10:30`) → bị chặn vì vẫn thuộc tuần `14/12–20/12`.
     - (b) Đặt 2 giờ vào Thứ Hai `2026-12-21` (`09:00–11:00`) → thành công vì thuộc tuần mới `21/12–27/12`.
8. **Người đã vượt hạn mức từ trước (giả lập dữ liệu cũ > 300 phút trong tuần `14/12–20/12`):**
   - **Bối cảnh:** Từ dữ liệu mẫu ban đầu của Nam (150 phút), chèn trực tiếp vào bảng `bookings` thêm 2 lịch cho Nam: Phòng Sen `2026-12-16` `09:00–12:00` (180 phút) và Phòng Trúc `2026-12-17` `10:00–10:30` (30 phút) → tổng = 360 phút (6 giờ).
   - **Thao tác & Kết quả:**
     - (a) Mở **Lịch của tôi**: toàn bộ lịch cũ vẫn hiển thị nguyên vẹn, không lịch nào bị tự động hủy.
     - (b) Đặt thêm lịch mới `2026-12-18` `09:00–09:30` (30 phút): bị chặn (HTTP `409`).
     - (c) Đổi giờ lịch `2026-12-16` từ `09:00–12:00` (180 phút) sang `13:00–15:00` (120 phút, ngắn hơn) hoặc `13:00–16:00` (180 phút, bằng cũ): thành công (HTTP `200`).
     - (d) Đổi giờ lịch `2026-12-16` từ `09:00–12:00` (180 phút) sang `09:00–12:30` (210 phút, dài hơn): bị chặn (HTTP `409`), giữ nguyên lịch cũ.
9. **Độc lập giữa các người dùng:**
   - **Bối cảnh:** Nam đã đạt 300 phút trong tuần `14/12–20/12`; Hà mới có 60 phút (`2026-12-14`, `13:30–14:30`).
   - **Thao tác:** Gọi `POST /api/bookings` với `owner = "Hà"`, ngày `2026-12-16`, `09:00–11:00` (120 phút → tổng của Hà 180 phút).
   - **Kết quả:** Thành công (HTTP `201`).
