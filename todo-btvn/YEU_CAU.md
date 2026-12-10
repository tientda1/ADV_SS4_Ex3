# Yêu cầu: lệnh undone

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo, mở lại một việc đã đánh dấu xong để nó trở lại chưa xong và in `Đã mở lại #<số>: <tên việc>`.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal với `node todo.js <lệnh>`; tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục, mỗi việc có `id`, `title`, `done` (true là đã xong). `list` in mỗi việc một dòng dạng `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`. Lệnh lỗi hiện tại in một dòng lý do ra stderr và thoát mã 1, ví dụ `done abc` in `Số việc không hợp lệ: "abc".`

Ràng buộc: Chỉ sửa `todo.js`, không đụng tệp khác. Không cài gói npm, chỉ dùng mô-đun có sẵn của Node. Không đổi tên hay cách lưu của `todos.json`. `undone` chỉ đổi đúng việc được chỉ định, các việc khác giữ nguyên. Mọi trường hợp không làm được phải giữ nguyên dữ liệu. Ba lệnh `add`, `list`, `done` giữ nguyên cách chạy và cách in như trước.

Tiêu chí hoàn thành:
- Có #1 "Đặt phòng họp" đã xong và #2 cũng đã xong: `node todo.js undone 1` in đúng một dòng `Đã mở lại #1: Đặt phòng họp`; sau đó `node todo.js list` in `#1 [ ] Đặt phòng họp` và `#2 [x] ...` giữ nguyên.
- Thiếu số: `node todo.js undone` in đúng một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Số không hợp lệ: `node todo.js undone abc` in đúng một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Số không có trong danh sách: `node todo.js undone 99` in đúng một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Việc đó chưa xong: với #1 đang chưa xong, `node todo.js undone 1` in đúng một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Ba lệnh cũ giữ nguyên: `node todo.js add "A"` in `Đã thêm #1: A`, `node todo.js list` in `#1 [ ] A`, `node todo.js done 1` in `Đã xong #1: A`.
```
