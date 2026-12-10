# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: ...
- Lớp: ...
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Không dùng Antigravity — làm theo nhánh dự phòng của đề (môi trường không có Antigravity đã đăng nhập/mở được GUI)
- Cài đặt hỏi trước đã bật: Không áp dụng (nhánh dự phòng)
- Ngày làm: 2026-12-10

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js add "Đặt phòng họp"`, `node todo.js add "Gửi lịch demo"`, `node todo.js done 1`, `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` / `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: bản sau | `node todo.js list > ../ban_sau.txt` | `#1 [x] Đặt phòng họp` / `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì, mã thoát 0 — hai bản giống nhau |
| Xem agent đã sửa gì | `git status --short` và `git diff --stat` | `M todo.js` và `todo.js | 16 ++++++++++++++--` (1 file changed, 14 insertions(+), 2 deletions(-)) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` sau khi hàm `undone` được viết xong | `8/8 tình huống đạt.` — gồm lệnh cũ, mở lại đúng việc, `list` hiện lại `[ ]`, và đủ bốn trường hợp lỗi (thiếu số, không phải số, số không có, việc chưa xong) |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` trước khi commit | Chỉ `todo.js` bị sửa (`1 file changed, 14 insertions(+), 2 deletions(-)`), không có tệp mới hay tệp nào ngoài phạm vi |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, rồi thử lỗi `node todo.js undone abc` | `undone 1` in `Đã mở lại #1: Đặt phòng họp`; `list` in `#1 [ ] Đặt phòng họp` / `#2 [ ] Gửi lịch demo`; `undone abc` in một dòng `Số việc không hợp lệ: "abc".` và thoát mã 1 |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chỉ `todo.js` bị sửa, không thêm tệp nào | Giữ | Đúng ràng buộc "chỉ sửa `todo.js`", không có tệp ngoài phạm vi |
| Hàm `undone` viết theo mẫu hàm `done`, kiểm số bằng `/^\d+$/` và tìm việc theo `id` | Giữ | Đúng hợp đồng: thiếu số, không phải số, số không có trong danh sách đều in một dòng lý do, thoát mã 1, dữ liệu giữ nguyên |
| Kiểm tra `if (!task.done) fail(...)` trước khi mở lại | Giữ | Đề yêu cầu trường hợp "việc đó chưa xong" phải báo lỗi; bộ kiểm tra tình huống 8 đạt |
| Dòng "Cách dùng" được thêm `undone <số>` | Giữ | Chỉ mở rộng hướng dẫn, ba lệnh cũ vẫn chạy và in y như trước (tình huống 1 đạt) |
| Không có bằng chứng trực tiếp từ Antigravity | Giữ | Làm theo nhánh dự phòng của đề: ghi lý do vào nhật ký, tự viết hàm `undone`, vẫn kiểm đủ ba nguồn ở trên |

## 4. Số liệu

- Số lượt em gửi cho agent: 0 (không dùng Antigravity; tự viết theo nhánh dự phòng)
- Bộ kiểm tra ngay khi agent báo xong: 8/8 (chạy sau khi tự viết hàm `undone`)
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: không
