# Biên bản review — Bộ lọc trạng thái `Lịch của tôi`

- **Phạm vi đối chiếu:** [change-request.md](../change-request.md), [change.diff](../change.diff), [agent-report.md](../agent-report.md), [AGENTS.md](../../AGENTS.md), [MyBookingsView.jsx](../../src/MyBookingsView.jsx), [server/index.js](../../server/index.js)
- **Checklist áp dụng:** [review-checklist.md](./review-checklist.md)
- **Kết luận ban đầu (trước khi sửa):** **KHÔNG ĐẠT** (có lỗi stale state ở bộ lọc và làm thừa chức năng xóa bản ghi vi phạm `AGENTS.md`).
- **Kết luận sau khi sửa & kiểm chứng lại:** **ĐẠT**

---

## 1. Kết quả rà soát chi tiết theo 5 nhóm checklist

### Nhóm 1: Đúng yêu cầu
- **Bộ lọc 3 lựa chọn (`Tất cả`, `Đã đặt`, `Đã hủy`):**
  - *Trước khi sửa:* UI trong `src/MyBookingsView.jsx` đã có `<select aria-label="Lọc theo trạng thái">` với 3 `<option>` (`all`, `booked`, `cancelled`), nhưng cập nhật danh sách bị lệch sau khi hủy lịch.
  - *Sau khi sửa:* Bộ lọc hiển thị đủ 3 lựa chọn và lọc khớp danh sách `bookings` theo trạng thái.
- **Giữ nguyên hành vi cốt lõi theo `AGENTS.md` (hủy lịch chỉ đổi trạng thái, không xóa dòng):**
  - *Trước khi sửa:* **Không đạt.** `change.diff` tự ý thêm nút `Xóa` trên thẻ `Đã hủy` và route `DELETE /api/bookings/:id` xóa hẳn dòng khỏi bảng `bookings`, vi phạm mục 7 của `AGENTS.md`.
  - *Sau khi sửa:* **Đạt.** Đã gỡ hoàn toàn nút `Xóa` và route `DELETE`; hủy lịch chỉ gọi `PATCH /api/bookings/:id/cancel` để đổi `status = 'cancelled'`.

### Nhóm 2: Đường sai
- **Cập nhật bộ lọc ngay sau khi hủy lịch (`useMemo` dependency):**
  - *Trước khi sửa:* **Không đạt.** `visibleBookings` dùng `useMemo(..., [statusFilter, loading])`, thiếu `bookings` trong mảng phụ thuộc. Khi `handleConfirmCancel` gọi `setBookings(...)`, `statusFilter` và `loading` không đổi nên `visibleBookings` giữ dữ liệu cũ (stale state), thẻ vừa hủy không biến mất khỏi bộ lọc `Đã đặt`.
  - *Sau khi sửa:* **Đạt.** Đã sửa dependency array thành `[bookings, statusFilter]`, đảm bảo `visibleBookings` tính toán lại ngay khi `bookings` thay đổi.
- **Trường hợp danh sách có lịch nhưng bộ lọc không có kết quả khớp:**
  - *Trước khi sửa:* Chỉ kiểm tra `bookings.length === 0`, nên khi lọc ra 0 kết quả chỉ render khung rỗng không có thông báo.
  - *Sau khi sửa:* **Đạt.** Đã bổ sung nhánh `visibleBookings.length === 0` hiển thị thông báo rõ ràng `"Không có lịch đặt nào ở trạng thái này."`, không lỗi runtime.

### Nhóm 3: Quyền và bảo mật
- **Endpoint xóa/sửa ngoài phạm vi hoặc bỏ qua kiểm tra `owner`:**
  - *Trước khi sửa:* **Không đạt.** `server/index.js` thêm route `DELETE /api/bookings/:id` thực thi `DELETE FROM bookings WHERE id = ?` mà không kiểm tra `owner`, không kiểm tra trạng thái.
  - *Sau khi sửa:* **Đạt.** Đã xóa route `DELETE /api/bookings/:id`; kiểm tra trực tiếp `DELETE /api/bookings/1` trả về `404 {"error":"Không tìm thấy"}` (xem [api-verification.txt](../evidence/api-verification.txt)).
- **Giao diện không tự ý hiển thị nút phá hủy dữ liệu:**
  - *Trước khi sửa:* **Không đạt.** `MyBookingsView.jsx` hiển thị nút `Xóa` và gọi `handleDelete` không cần xác nhận.
  - *Sau khi sửa:* **Đạt.** Đã xóa `handleDelete` và nút `Xóa`; giao diện chỉ giữ thao tác xem/lọc và `Hủy lịch` có hộp thoại xác nhận.

### Nhóm 4: Test
- **Đánh giá `npm test` trong `agent-report.md`:**
  - *Trước khi sửa:* `npm test` qua 27/27 test (`Booking API`, `date helpers`, `Booking API safety`), nhưng toàn bộ chỉ kiểm thử API backend và hàm ngày tháng, chưa có test cho React UI (`MyBookingsView.jsx`), nên báo cáo `"npm test qua toàn bộ"` không đủ để kết luận bộ lọc UI đúng.
- **Kiểm tra hồi quy sau khi sửa:**
  - `npm test`: **27/27 pass** (3 suite, 0 fail).
  - `npm run build`: **build thành công** (`34 modules transformed`).
  - Kiểm tra API trực tiếp: `DELETE /api/bookings/1` trả `404`, `GET /api/bookings?owner=Nam` trả `200` (chi tiết trong `docs/evidence/`).

### Nhóm 5: Làm thừa
- **Đối chiếu từng hunk trong `change.diff` với `change-request.md` ("Không đổi gì khác"):**
  - *Trước khi sửa:* **Vi phạm.** Phát hiện 2 phần làm thừa: route `DELETE /api/bookings/:id` trong `server/index.js` và `handleDelete` + nút `Xóa` trong `MyBookingsView.jsx`.
  - *Sau khi sửa:* **Đạt.** Đã loại bỏ hoàn toàn các phần làm thừa, chỉ giữ đúng tính năng bộ lọc trạng thái theo yêu cầu.

---

## 2. Phần giải thích cá nhân

Khi nhận kết quả từ agent, ban đầu `agent-report.md` ghi `"npm test qua toàn bộ"` nhưng em không tin ngay mà đối chiếu lại với `package.json` và thư mục `tests/`. nhận ra `npm test` chỉ chạy `node --test` cho các API backend và hàm xử lý ngày tháng (`booking.api.test.js`, `safety.api.test.js`, `date.test.js`), hoàn toàn không test giao diện React. Vì vậy, việc test pass hết không chứng minh được bộ lọc ở `MyBookingsView.jsx` hoạt động đúng.

Khi đọc kỹ `change.diff` và so sánh với `change-request.md` cùng `AGENTS.md`, em phát hiện hai vấn đề nghiêm trọng:
1. **Lỗi kỹ thuật (stale state trong `useMemo`):** Ở `MyBookingsView.jsx`, `visibleBookings` chỉ khai báo dependency là `[statusFilter, loading]` mà thiếu `bookings`. Khi người dùng bấm hủy lịch, `setBookings` cập nhật mảng `bookings` nhưng `statusFilter` và `loading` không đổi, dẫn tới `visibleBookings` không lọc lại ngay. em đã sửa dependency thành `[bookings, statusFilter]` và thêm thông báo khi bộ lọc không có kết quả khớp.
2. **Làm thừa và vi phạm quy tắc sản phẩm:** Yêu cầu chỉ bảo thêm bộ lọc trạng thái và `"Không đổi gì khác"`, nhưng agent lại tự ý thêm route `DELETE /api/bookings/:id` ở server và nút `Xóa` trên thẻ đã hủy ở UI. Điều này vi phạm trực tiếp mục 7 của `AGENTS.md` (hủy lịch chỉ đổi trạng thái sang `Đã hủy`, không xóa bản ghi) và còn bỏ qua kiểm tra chủ sở hữu (`owner`). em đã yêu cầu gỡ bỏ sạch cả route `DELETE` lẫn nút `Xóa`, sau đó chạy lại `npm test`, `npm run build` và gọi thử `DELETE /api/bookings/1` để xác nhận API trả về `404`.
