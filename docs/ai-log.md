# Nhật ký sử dụng AI (`ai-log.md`)

- **Bài tập:** Review và hoàn thiện thay đổi bộ lọc trạng thái màn `Lịch của tôi`
- **Tài liệu đầu vào:** [change-request.md](./change-request.md), [agent-report.md](./agent-report.md), [change.diff](./change.diff), [AGENTS.md](../AGENTS.md), [review-checklist.md](./reviews/review-checklist.md)

---

## Bước 1: Yêu cầu AI review theo checklist (chỉ đọc, chưa sửa file)
- **Prompt của tôi:** Yêu cầu AI review thay đổi dựa trên `app/docs/reviews/review-checklist.md` và không sửa file ngay.
- **Kết quả AI trả về:**
  - Chạy `npm test` trước khi sửa: 27/27 test pass (3 suite), nhưng chỉ ra rằng bộ test không phủ giao diện `MyBookingsView.jsx`.
  - Phát hiện 3 vấn đề chính:
    1. `useMemo` cho `visibleBookings` thiếu `bookings` trong dependency array (`[statusFilter, loading]`).
    2. Làm thừa route `DELETE /api/bookings/:id` trong `server/index.js` (không kiểm tra `owner`) và nút `Xóa` + `handleDelete` trong `MyBookingsView.jsx` (vi phạm mục 7 của `AGENTS.md` và `"Không đổi gì khác"`).
    3. Chưa có thông báo rõ ràng khi `bookings.length > 0` nhưng bộ lọc không có kết quả khớp.
- **Kiểm chứng của tôi:** Tôi đối chiếu trực tiếp các dòng code được chỉ ra trong `src/MyBookingsView.jsx` và `server/index.js`, xác nhận các phát hiện đều chính xác.

## Bước 2: Yêu cầu AI sửa lỗi và gỡ bỏ phần làm thừa
- **Prompt của tôi:** *"Tiến hành sửa phần đang sai và xóa chỗ bị thừa"*
- **Thay đổi AI thực hiện:**
  - `app/server/index.js`: Xóa route `DELETE /api/bookings/:id`.
  - `app/src/MyBookingsView.jsx`:
    - Sửa dependency array của `visibleBookings` thành `[bookings, statusFilter]`.
    - Xóa `handleDelete` và nút `Xóa` trên thẻ `Đã hủy`.
    - Thêm thông báo `"Không có lịch đặt nào ở trạng thái này."` khi `visibleBookings.length === 0`.
- **Kiểm chứng của tôi:**
  - Chạy `npm test`: 27/27 pass.
  - Chạy `npm run build`: build Vite thành công (34 modules).

## Bước 3: Thu thập bằng chứng và hoàn thiện hồ sơ bàn giao
- **Prompt của tôi:** Yêu cầu hoàn thiện đầy đủ các sản phẩm bàn giao còn thiếu (biên bản review, `ai-log.md`, thư mục `evidence/`, phần giải thích cá nhân) theo vai trò của tôi.
- **Kiểm chứng & ghi nhận:**
  - Lưu log `npm test` và `npm run build` vào [evidence/test-and-build.txt](./evidence/test-and-build.txt).
  - Khởi chạy server tạm trên cổng `5199` để kiểm tra thực tế `DELETE /api/bookings/1` trả về `404` và `GET /api/bookings?owner=Nam` trả về `200`, lưu kết quả vào [evidence/api-verification.txt](./evidence/api-verification.txt).
  - Hoàn thiện [reviews/review-report.md](./reviews/review-report.md) kèm phần giải thích cá nhân.
