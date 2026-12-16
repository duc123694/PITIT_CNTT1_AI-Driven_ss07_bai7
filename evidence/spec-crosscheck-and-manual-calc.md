# Kiểm chứng đối chiếu Spec & Tính tay dữ liệu mẫu — Bài 07 (`ex07`)

## 1. Dữ liệu mẫu thực tế từ `starter-booking-app`

Kết quả chạy lệnh `node server/show-bookings.js` trong thư mục `starter-booking-app`:

```text
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┬──────────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │ cancelled_at │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┼──────────────┤
│ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '09:00'    │ '10:00'  │ null         │
│ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null         │
│ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null         │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┴──────────────┘
```

**Tổng hợp cho Nam trong tuần `14/12–20/12` (Thứ Hai `2026-12-14` → Chủ Nhật `2026-12-20`):**
- Lịch #1 (`id=1`, Phòng Sen, `2026-12-14`, `09:00–10:00`, `cancelled_at=null`): `60 phút` (1 giờ)
- Lịch #2 (`id=2`, Phòng Mai, `2026-12-15`, `14:00–15:30`, `cancelled_at=null`): `90 phút` (1 giờ 30 phút)
- Lịch #3 (`id=3`, Phòng Trúc, `2026-12-14`, `13:30–14:30`, `owner='Hà'`): `60 phút` — thuộc Hà, **không tính vào Nam**
- **Tổng giờ hiện có của Nam:** `60 + 90 = 150 phút` (**2 giờ 30 phút**)
- **Quỹ giờ còn lại của Nam (so với trần 300 phút):** `300 - 150 = 150 phút` (**2 giờ 30 phút**)

---

## 2. Tính tay 2 tiêu chí bằng dữ liệu mẫu để xác nhận bấm thử được

### Tiêu chí A — Đặt lịch mới trong tuần `14/12–20/12` (TC #1 chạm trần & TC #2 vượt trần)
- **Kiểm tra không trùng phòng:** Ngày `2026-12-16` (Thứ Tư) trong dữ liệu mẫu chưa có lịch nào trên cả 3 phòng → bấm thử không bị nhiễu bởi lỗi trùng phòng.
- **Nhánh 1 — Chạm đúng trần 5 giờ (TC #1):**
  - Thao tác: Đặt cho `Nam`, Phòng Trúc, `2026-12-16`, `09:00–11:30`.
  - Tính tay: `newBookingMinutes = 11:30 - 09:00 = 150 phút`.
  - `projectedTotal = 150 + 150 = 300 phút <= 300 phút`.
  - Kết quả mong đợi: **Thành công** (HTTP `201`, hiện `"Đã đặt phòng"`).
- **Nhánh 2 — Vượt trần 30 phút (TC #2, thử từ dữ liệu mẫu ban đầu):**
  - Thao tác: Đặt cho `Nam`, Phòng Sen, `2026-12-16`, `09:00–12:00`.
  - Tính tay: `newBookingMinutes = 12:00 - 09:00 = 180 phút`.
  - `projectedTotal = 150 + 180 = 330 phút > 300 phút` (vượt `30 phút`).
  - Kết quả mong đợi: **Bị chặn** (HTTP `409`), không thêm dòng vào SQLite, hiện lỗi tiếng Việt: *"Vượt hạn mức 5 giờ/tuần. Bạn đã đặt 2 giờ 30 phút trong tuần 14/12–20/12, chỉ còn 2 giờ 30 phút."*

### Tiêu chí B — Đổi giờ lịch hiện có trong tuần `14/12–20/12` (TC #5 vượt trần & TC #6 chạm trần)
- **Kiểm tra không trùng phòng:** Thao tác trên lịch #1 (*"Họp nhóm tuần"*, Phòng Sen, `2026-12-14`, đang là `09:00–10:00`). Ngày `2026-12-14` ở Phòng Sen không có lịch nào khác (lịch của Hà ở Phòng Trúc `13:30–14:30`) → bấm thử không vướng trùng phòng.
- **Tham số cố định từ dữ liệu mẫu:**
  - `oldDuration = 10:00 - 09:00 = 60 phút`
  - `otherActiveMinutes` (loại trừ `id=1`): chỉ còn lịch #2 = `90 phút`
- **Nhánh 1 — Đổi giờ làm dài thêm vượt 5 giờ (TC #5):**
  - Thao tác: Đổi lịch #1 sang `09:00–13:00` → `newDuration = 240 phút`.
  - Tính tay: `projectedTotal = 90 + 240 = 330 phút > 300 phút` và `newDuration (240) > oldDuration (60)`.
  - Kết quả mong đợi: **Bị chặn** (HTTP `409`), giữ nguyên lịch #1 (`09:00–10:00`, `cancelled_at = null`), hiện báo lỗi tiếng Việt ngay dưới form **Đổi giờ**.
- **Nhánh 2 — Đổi giờ kéo dài chạm đúng 5 giờ (TC #6):**
  - Thao tác: Đổi lịch #1 sang `09:00–12:30` → `newDuration = 210 phút`.
  - Tính tay: `projectedTotal = 90 + 210 = 300 phút <= 300 phút`.
  - Kết quả mong đợi: **Thành công** (HTTP `200`), lịch #1 cũ được ghi `cancelled_at`, tạo lịch mới `09:00–12:30` (không bị cộng trùng 60 phút cũ).

---

## 3. Bảng đối chiếu Spec (`docs/specs/weekly-quota.md`) với 8 câu đã chốt

| Câu chốt | Nội dung chốt | Vị trí trong `docs/specs/weekly-quota.md` | Trạng thái sau rà soát |
|---|---|---|---|
| Câu 1 | Tối đa 5 giờ/tuần (300 phút), chung mọi người, cộng dồn mọi phòng | Dòng 8, 16, 23, 57–58, TC #1, #2, #9 | Khớp hoàn toàn |
| Câu 2 | Tuần lịch Thứ Hai – Chủ Nhật theo `date` | Dòng 9, 24, 56, TC #7 | Khớp hoàn toàn |
| Câu 3 | Lịch đã hủy (`cancelled_at IS NOT NULL`) không tính; hủy hoàn quỹ ngay | Dòng 11, 26, 34–35, 48, TC #4 | Khớp hoàn toàn |
| Câu 4 | Đổi giờ kiểm hạn mức với `(lịch khác trong tuần) + thời lượng mới` | Dòng 10, 36–43, 49, TC #5, #6 | Đã bổ sung công thức báo lỗi cho rõ hơn |
| Câu 5 | Người vượt từ trước: giữ lịch cũ, chặn đặt mới; đổi giờ cho `mới ≤ cũ`, chặn dài thêm | Dòng 12, 19, 42–43, 50–55, TC #8 | Đã ghi rõ phòng/ngày/giờ cho dữ liệu giả lập TC #8 |
| Câu 6 | Tính chính xác theo phút; chạm đúng 300 phút hợp lệ, từ 301 phút chặn | Dòng 11, 25, 30–31, 46–47, TC #1, #3 | Khớp hoàn toàn |
| Câu 7 | Chỉ báo lỗi tiếng Việt khi vượt (hạn mức, đã dùng, còn lại); không thêm bộ đếm UI | Dòng 13, 15, 31–33, 43, TC #2, #5 | Đã khóa 1 cách ghi duy nhất `"chỉ còn 0 phút"` |
| Câu 8 | Không làm ngoại lệ / miễn trừ / xin duyệt ở bản đầu | Dòng 17 | Khớp hoàn toàn |
| Biên bổ sung | Trùng phòng đồng thời vượt hạn mức | Dòng 59 | Đã khóa thứ tự cố định `400 → trùng phòng (409) → hạn mức (409)` |
