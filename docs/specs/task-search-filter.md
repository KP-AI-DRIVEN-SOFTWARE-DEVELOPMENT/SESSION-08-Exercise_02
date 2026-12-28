# Spec: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

## User story
Là Hà (phụ trách app di động) và chị Linh (trưởng nhóm), tôi muốn tìm kiếm và lọc danh sách việc qua `GET /tasks` theo từ khóa tên việc, trạng thái xong, người phụ trách và khoảng ngày hạn, để nhanh chóng xem đúng các việc cần theo dõi trên app và trong buổi họp sáng thứ Hai.

## Tham số truy vấn
- `q` (tùy chọn): chuỗi tìm một phần trong `title` (không dấu, không phân biệt hoa thường, bỏ khoảng trắng thừa). Rỗng (`?q=`) thì bỏ qua lọc.
- `done` (tùy chọn): `true` hoặc `false`.
- `assignee_id` (tùy chọn): số nguyên dương.
- `due_from` (tùy chọn): ngày `YYYY-MM-DD`, lấy việc có `due_date >= due_from`.
- `due_to` (tùy chọn): ngày `YYYY-MM-DD`, lấy việc có `due_date <= due_to`.
- Tham số kết hợp theo điều kiện **AND** (thỏa mãn tất cả bộ lọc đang bật). Việc có `due_date: null` không khớp khi có `due_from` hoặc `due_to`.
- Tham số lạ hoặc sai kiểu trả HTTP `400`, mã lỗi `INVALID_QUERY`.

## Tiêu chí chấp nhận
1. Tìm không dấu, hoa thường, thừa khoảng trắng: chạy `node scripts/try-request.js GET "/tasks?q=DANG%20%20NHAP"`, trả mã `200`, mảng JSON gồm 2 việc `#1` (`Duyệt giao diện màn hình đăng nhập`) và `#5` (`Sửa lỗi đăng nhập trên Android`).
2. Từ khóa rỗng: chạy `node scripts/try-request.js GET "/tasks?q="`, trả mã `200`, mảng JSON đủ 6 việc như `GET /tasks`.
3. Lọc theo người phụ trách kết hợp trạng thái: chạy `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"`, trả mã `200`, mảng JSON gồm 1 việc `#5` (`Sửa lỗi đăng nhập trên Android`).
4. Lọc theo khoảng ngày hạn (bỏ qua việc `due_date: null`): chạy `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`, trả mã `200`, mảng JSON gồm 3 việc `#2`, `#3`, `#5` (không có `#4` vì `due_date: null`).
5. Không tìm thấy kết quả: chạy `node scripts/try-request.js GET "/tasks?q=khongtontai"`, trả mã `200`, mảng JSON rỗng `[]`.
6. Tham số `done` sai: chạy `node scripts/try-request.js GET "/tasks?done=maybe"`, trả mã `400`, JSON lỗi `INVALID_QUERY`.
7. Tham số lạ: chạy `node scripts/try-request.js GET "/tasks?foo=bar"`, trả mã `400`, JSON lỗi `INVALID_QUERY`.
8. Tham số `assignee_id` hoặc ngày sai (`due_from=2026-02-30`, `due_from > due_to`): chạy `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`, trả mã `400`, JSON lỗi `INVALID_QUERY`.
9. Phần cũ không đổi: chạy `npm test`, toàn bộ test cũ qua hết, mã thoát `0`; dữ liệu `data/` không đổi.

## Ngoài phạm vi
- Tìm theo tên người phụ trách (chỉ tìm trong `title`).
- Sắp xếp hoặc phân trang (giữ thứ tự danh sách hiện có).
- Thay đổi cấu trúc JSON của từng việc trong phản hồi `GET /tasks`.
