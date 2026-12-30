# Checklist review thay đổi — Bộ lọc trạng thái `Lịch của tôi`

## 1. Đúng yêu cầu

- [ ] Màn `Lịch của tôi` có đúng bộ lọc trạng thái gồm 3 lựa chọn (`Tất cả`, `Đã đặt`, `Đã hủy`) và lọc đúng danh sách tương ứng hay không?
  - **Cách kiểm:** Đối chiếu [change-request.md](../change-request.md) với [MyBookingsView.jsx](../../src/MyBookingsView.jsx); chạy `npm run server` và `npm run dev`, mở màn `Lịch của tôi`, lần lượt chọn `Tất cả`, `Đã đặt`, `Đã hủy` và kiểm tra các thẻ hiển thị khớp trạng thái.
- [ ] Các hành vi cốt lõi khác (đặc biệt quy tắc hủy lịch chỉ đổi trạng thái sang `Đã hủy`, không xóa dòng) có được giữ nguyên theo [AGENTS.md](../../AGENTS.md) không?
  - **Cách kiểm:** Xem [change.diff](../change.diff) và kiểm tra trực tiếp trên giao diện: bấm `Hủy lịch` rồi xác nhận, tải lại trang để chắc chắn thẻ `Đã hủy` vẫn còn trong danh sách.

## 2. Đường sai

- [ ] Bộ lọc có cập nhật đúng ngay sau khi hủy một lịch (không bị lệch state do thiếu dependency trong `useMemo` hoặc cache cũ) hay không?
  - **Cách kiểm:** Kiểm tra mảng phụ thuộc của `visibleBookings` trong [MyBookingsView.jsx](../../src/MyBookingsView.jsx) (phải có `bookings`); trên trình duyệt, chọn lọc `Đã đặt`, hủy một lịch rồi xác nhận và kiểm tra thẻ vừa hủy phải biến mất khỏi danh sách `Đã đặt` ngay lập tức (và xuất hiện ngay khi chuyển sang `Đã hủy`).
- [ ] Khi danh sách có lịch đặt nhưng bộ lọc hiện tại không có kết quả khớp (ví dụ chọn `Đã hủy` khi chưa hủy lịch nào), giao diện có xử lý rõ ràng và không báo lỗi hay không?
  - **Cách kiểm:** Mở màn `Lịch của tôi` khi mọi lịch đều ở trạng thái `Đã đặt`, chọn `Đã hủy` và kiểm tra không có lỗi console/render hỏng.

## 3. Quyền và bảo mật

- [ ] Có endpoint hoặc thao tác mới nào cho phép xóa/sửa dữ liệu ngoài phạm vi cho phép hoặc bỏ qua kiểm tra chủ sở hữu (`owner`) hay không?
  - **Cách kiểm:** Rà soát [change.diff](../change.diff) và [server/index.js](../../server/index.js) xem có route mới như `DELETE /api/bookings/:id` không; thử gọi `curl -X DELETE http://127.0.0.1:<PORT>/api/bookings/1` (nếu tồn tại route này là vi phạm vì vừa làm thừa vừa xóa lịch không kiểm tra quyền/xác nhận).
- [ ] Giao diện có giữ nguyên cơ chế không tự ý hiển thị nút phá hủy dữ liệu hoặc gọi API ngoài thao tác xem/lọc và hủy có xác nhận không?
  - **Cách kiểm:** Kiểm tra các handler trong [MyBookingsView.jsx](../../src/MyBookingsView.jsx) và tab Network khi thao tác lọc/hủy để chắc chắn chỉ gọi `GET /api/bookings?owner=Nam` và `PATCH /api/bookings/:id/cancel`.

## 4. Test

- [ ] Kết quả `npm test` trong [agent-report.md](../agent-report.md) có đủ để chứng minh bộ lọc UI và luồng sau khi hủy lịch hoạt động đúng không?
  - **Cách kiểm:** Kiểm tra thư mục `tests/` (`booking.api.test.js`, `safety.api.test.js`, `date.test.js`) và `package.json` (`"test": "node --test"`) để xác nhận `npm test` chỉ kiểm thử API/hàm ngày tháng, chưa có test cho UI React `MyBookingsView.jsx`.
- [ ] Có bổ sung hoặc thực hiện kiểm tra hồi quy cho cả trạng thái bộ lọc sau khi hủy lịch và việc không xóa dòng trong CSDL không?
  - **Cách kiểm:** Chạy `npm test` để xác nhận API nền vẫn qua, đồng thời thực hiện kịch bản kiểm thử thủ công (hoặc test tự động nếu bổ sung): tạo/đặt lịch -> lọc `Đã đặt` -> hủy lịch -> kiểm tra kết quả lọc `Đã đặt` và `Đã hủy` trước và sau khi tải lại trang.

## 5. Làm thừa

- [ ] Diff thực tế có thêm chức năng, nút bấm hoặc API không được yêu cầu trong [change-request.md](../change-request.md) ("Không đổi gì khác") hay không?
  - **Cách kiểm:** Đọc toàn bộ [change.diff](../change.diff) và đối chiếu từng hunk với [change-request.md](../change-request.md); phát hiện các phần thừa như route `DELETE /api/bookings/:id` trong [server/index.js](../../server/index.js) và hàm `handleDelete` cùng nút `Xóa` trong [MyBookingsView.jsx](../../src/MyBookingsView.jsx).
- [ ] Có thay đổi nào vi phạm trực tiếp ràng buộc sản phẩm trong [AGENTS.md](../../AGENTS.md) (như cho phép xóa bản ghi lịch đã hủy) cần phải loại bỏ trước khi nghiệm thu không?
  - **Cách kiểm:** Đối chiếu từng thay đổi ngoài bộ lọc trong [change.diff](../change.diff) với mục 7 của [AGENTS.md](../../AGENTS.md) để yêu cầu gỡ bỏ hoàn toàn chức năng xóa lịch.
