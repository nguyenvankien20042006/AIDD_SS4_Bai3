# Yêu cầu cho lệnh `undone`

Họ tên: Nguyễn Văn Kiên
Lớp: CNTT2

Trong thư mục này còn có: `todo.js` (app hiện tại, chạy thử để biết app in ra gì), `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác) và `kiem_khung.js` (công cụ kiểm hình thức khung).

Chạy thử (không bắt buộc): `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list`, và thử `node todo.js done abc` để xem một thông báo lỗi trông thế nào.

Nhiệm vụ: viết khung bốn phần cho lệnh mới `undone <số>`, dựa trên `HOP_DONG.md` (hợp đồng app Todo hiện tại) và mục "Việc cần làm" bên dưới. Chỉ viết, chưa giao cho agent (việc giao là Bài 3).

## Việc cần làm (đề bài)

Thêm lệnh `undone <số>`: mở lại một việc đã đánh dấu xong, để nó trở lại chưa xong.

- Làm được: in `Đã mở lại #<số>: <tên việc>`, việc đó trở lại `[ ]` khi `list`.
- Chỉ đổi đúng việc được chỉ định, các việc khác giữ nguyên.
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: thiếu số, số không hợp lệ (ví dụ `abc`), số không có trong danh sách, việc đó chưa xong.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi tên hay đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành từ 4 đến 6 gạch, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi (nhớ có cả trường hợp lỗi và lệnh cũ).

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong thành chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chạy chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong tệp `todos.json` cùng thư mục với `todo.js`. Khi chạy `list`, mỗi việc in theo dạng `#<số> [ ] <tên việc>` (chưa xong) hoặc `#<số> [x] <tên việc>` (đã xong).

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm, chỉ dùng mô-đun có sẵn của Node. Không đổi tên hay đổi cách lưu của `todos.json`. Ba lệnh cũ `add`, `list`, `done` giữ nguyên hành vi và đầu ra. Lệnh `undone <số>` chỉ đổi trạng thái đúng việc được chỉ định, giữ nguyên các việc khác; nếu không làm được (thiếu số, số không hợp lệ, số không có trong danh sách, hoặc việc chưa xong) thì in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.

Tiêu chí hoàn thành:
- Có việc #1 [x] "Đặt phòng họp" và #2 [x] "Gửi lịch demo": chạy `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp` (mã thoát 0), sau đó `node todo.js list` in `#1 [ ] Đặt phòng họp` và `#2 [x] Gửi lịch demo` (chỉ việc #1 đổi, việc #2 giữ nguyên).
- Thiếu số: chạy `node todo.js undone` in một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Số không hợp lệ: chạy `node todo.js undone abc` in một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Số không có trong danh sách: với danh sách chỉ có việc #1, #2, chạy `node todo.js undone 99` in một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Việc chưa xong: có việc #1 [ ] "Đặt phòng họp", chạy `node todo.js undone 1` in một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Ba lệnh cũ: `node todo.js add "Kiểm thử"`, `node todo.js list`, `node todo.js done 1` in đúng định dạng và cập nhật `todos.json` như trước.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 4 6`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng với kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Đủ bốn trường hợp lỗi và cả lệnh cũ.
