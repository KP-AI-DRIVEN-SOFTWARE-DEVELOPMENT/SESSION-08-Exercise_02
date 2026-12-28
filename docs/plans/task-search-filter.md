# Plan: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

Spec: `docs/specs/task-search-filter.md`

### Task 1: Thêm helper chuẩn hóa tiếng Việt và lọc việc trong `src/utils/search.js`
**Files:**
- Create: `src/utils/search.js`
- Create: `test/search-utils.test.js`
**Interfaces:**
- `normalizeText(text)`: chuyển chữ thường, bỏ dấu tiếng Việt (NFD + xóa dấu kết hợp + thay `đ`/`Đ`), gộp khoảng trắng thừa, `trim()`.
- `parseTaskFilters(query)`: kiểm tra tham số cho phép (`q`, `done`, `assignee_id`, `due_from`, `due_to`), trả `{ ok: true, filters }` hoặc `{ ok: false, message }`. Dùng lại `isValidDate` từ `./date` và `parseId`/`parseFlag` từ `./input`.
- `filterTasks(tasks, filters)`: lọc theo điều kiện AND, giữ nguyên thứ tự gốc.

Run: `node --test test/search-utils.test.js`
Expected: Toàn bộ test đơn vị cho `normalizeText`, `parseTaskFilters`, `filterTasks` qua hết, mã thoát `0`.

### Task 2: Nối bộ lọc vào `handleListTasks` trong `src/routes/tasks.js`
**Files:**
- Modify: `src/routes/tasks.js`
**Interfaces:** Gọi `parseTaskFilters(query)` và `filterTasks(readTasks(), filters)` trong `handleListTasks`; nếu `!result.ok` thì gọi `sendError(res, 400, 'INVALID_QUERY', result.message)`.

Run: `node scripts/try-request.js GET "/tasks?q=DANG%20%20NHAP"`
Expected: Trả mã `200`, mảng JSON gồm 2 việc `#1` và `#5`.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: Trả mã `200`, mảng JSON đủ 6 việc.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"`
Expected: Trả mã `200`, mảng JSON gồm 1 việc `#5`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: Trả mã `200`, mảng JSON gồm 3 việc `#2`, `#3`, `#5`.

### Task 3: Kiểm tra lỗi tham số lạ / sai kiểu và cập nhật `docs/api.md`
**Files:**
- Modify: `docs/api.md`
- Create: `test/tasks-filter.test.js`
**Interfaces:** Cập nhật dòng `GET /tasks` trong `docs/api.md` mô tả đủ 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và lỗi `400 INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?q=khongtontai"`
Expected: Trả mã `200`, mảng JSON rỗng `[]`.

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: Trả mã `400`, JSON lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?foo=bar"`
Expected: Trả mã `400`, JSON lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: Trả mã `400`, JSON lỗi `INVALID_QUERY`.

Run: `npm test`
Expected: Toàn bộ test qua hết, mã thoát `0`.
