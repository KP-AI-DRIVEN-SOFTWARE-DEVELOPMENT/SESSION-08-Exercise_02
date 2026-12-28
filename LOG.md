# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Phan Trung Kiên
- Lớp: CNTT
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 2026-12-28

## 1. Nhật ký brainstorm

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Ô tìm kiếm tìm theo trường nào và có phân biệt dấu/hoa thường không? | Câu mở | Hà: "Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu (\"dang nhap\"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ." Chị Linh: "Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau." | Lời Hà, Lời chị Linh |
| 2 | Cần hỗ trợ những bộ lọc nào và kết hợp AND hay OR? | Lựa chọn | Hà: "Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn \"từ ngày ... đến ngày ...\". Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật." | Lời Hà |
| 3 | Khi `q` rỗng, không tìm thấy kết quả, hoặc gửi tham số lạ thì xử lý ra sao? | Cách làm | Hà: "Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm." Hà: "Không tìm thấy gì thì trả mảng rỗng, app tự hiện chữ \"Không tìm thấy việc nào\"." Hà: "Gửi tham số mà server không hiểu thì báo lỗi giúp mình." | Lời Hà |
| 4 | Tên tham số API và mã lỗi dùng gì? | Trình bày lại | Mình đồng ý dùng `q`, `done`, `assignee_id`, `due_from`, `due_to`; mọi lỗi tham số trả HTTP 400 với mã `INVALID_QUERY` có sẵn. | Mình quyết (giữ đúng quy ước `docs/api.md` và `AGENTS.md`) |

## 2. Quyết định đã chốt

- Tìm kiếm (`q`) chỉ tìm theo tên việc (`title`), hỗ trợ khớp một phần, bỏ dấu tiếng Việt, không phân biệt hoa thường, chuẩn hóa khoảng trắng thừa (lời Hà, lời chị Linh).
- Tham số tìm rỗng (`?q=`) coi như không lọc và trả về cả danh sách (lời Hà).
- Hỗ trợ lọc kết hợp AND theo `done` (`true`/`false`), `assignee_id` (số nguyên dương), `due_from` và `due_to` (`YYYY-MM-DD`, gồm cả hai đầu mút); việc có `due_date: null` không khớp lọc ngày (lời Hà, lời chị Linh).
- Không tìm thấy việc nào thì trả HTTP `200` kèm mảng rỗng `[]`, giữ nguyên cấu trúc việc và thứ tự hiện có (lời Hà, lời chị Linh).
- Mọi tham số query lạ hoặc sai kiểu đều trả HTTP `400` với mã lỗi `INVALID_QUERY` (lời Hà, mình quyết dùng lại mã có sẵn).
- Ngoài phạm vi: tìm theo tên người phụ trách, sắp xếp, phân trang (lời chị Linh).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): `7/7 mục đạt`
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Không cần sửa thêm; đã kiểm khớp đầy đủ với `requester-notes.md` và `data/tasks.json`.
- `node check.mjs spec <tệp spec>` sau khi sửa: `7/7 mục đạt`

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: `7/7 mục đạt`
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Plan chia 3 task nhỏ đúng thứ tự phụ thuộc (`src/utils/search.js` → `src/routes/tasks.js` → kiểm lỗi & `docs/api.md`), bỏ dấu `- ` trước `Run:` / `Expected:` để khớp bộ kiểm.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 4 | 0 | Không |
| Plan | 1 | 0 | Không |
