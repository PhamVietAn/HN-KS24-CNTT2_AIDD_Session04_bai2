# Yêu cầu cho lệnh `undone`

Họ tên: Phạm Việt An
Lớp: HN-KS24-CNTT2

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
Mục tiêu: Thêm lệnh `undone <số>` để mở lại một việc đã xong, chuyển việc đó về trạng thái chưa xong và in `Đã mở lại #<số>: <tên việc>`.

Bối cảnh: App Todo chạy bằng Node 22, JavaScript, trong terminal với cú pháp `node todo.js <lệnh> [tham số]`. Tệp chính là `todo.js`; ba lệnh hiện có là `add`, `list`, `done`, hoạt động theo `HOP_DONG.md`. Dữ liệu lưu trong `todos.json` cùng thư mục với `todo.js`, gồm `nextId` và mảng `tasks`; mỗi việc có `id`, `title`, `done`. Lệnh `list` in theo số tăng dần, mỗi việc một dòng dạng `#<số> [ ] <tên>` khi chưa xong hoặc `#<số> [x] <tên>` khi đã xong; danh sách rỗng in `Chưa có việc nào.`. Số việc được giữ cố định, không đổi và không dùng lại cho việc khác.

Ràng buộc: Chỉ sửa `todo.js`; chỉ dùng mô-đun có sẵn của Node, không cài gói npm. Không đổi tên hay cấu trúc lưu trữ của `todos.json`; luôn đọc, ghi tệp nằm cùng thư mục với `todo.js` dù gọi lệnh từ thư mục khác. Khi mở lại thành công, chỉ đổi `done` của đúng việc được chỉ định từ `true` thành `false`, lưu dữ liệu, giữ nguyên số, tên, `nextId` và mọi việc khác; in đúng một dòng thông báo thành công và thoát mã 0. Số đầu vào phải gồm toàn chữ số như cách kiểm tra của lệnh `done` hiện tại. Có đủ bốn lỗi: thiếu số, số không hợp lệ, số không tồn tại, việc chưa xong; mỗi lỗi phải in đúng một dòng nêu lý do, thoát mã 1 và giữ nguyên dữ liệu (không tạo tệp nếu chưa có). Giữ nguyên toàn bộ hành vi, định dạng đầu ra và quy tắc lỗi của `add`, `list`, `done` theo `HOP_DONG.md`.

Tiêu chí hoàn thành:
- Thành công: chuẩn bị việc #1 "Đặt phòng họp" đã xong và việc #2 "Gửi lịch demo" chưa xong; chạy `node todo.js undone 1` phải in đúng một dòng `Đã mở lại #1: Đặt phòng họp`, thoát mã 0, lưu `done: false` cho #1 (khi liệt kê sẽ là `#1 [ ] Đặt phòng họp`), giữ nguyên mọi trường khác và việc #2.
- Thiếu số: chạy `node todo.js undone` phải in đúng một dòng nêu lý do thiếu số việc, thoát mã 1 và giữ nguyên nội dung `todos.json` từng byte.
- Số không hợp lệ: chạy `node todo.js undone abc` phải in đúng một dòng nêu số việc không hợp lệ, thoát mã 1 và giữ nguyên nội dung `todos.json` từng byte.
- Số không tồn tại: với danh sách chỉ có #1 và #2, chạy `node todo.js undone 999` phải in đúng một dòng nêu không có việc #999, thoát mã 1 và giữ nguyên nội dung `todos.json` từng byte.
- Việc chưa xong: với việc #1 "Đặt phòng họp" đang có `done: false`, chạy `node todo.js undone 1` phải in đúng một dòng nêu việc #1 chưa xong nên không thể mở lại, thoát mã 1 và giữ nguyên nội dung `todos.json` từng byte.
- Ba lệnh cũ: bắt đầu với dữ liệu rỗng, kiểm tra lần lượt `node todo.js add "A"` in `Đã thêm #1: A`, `node todo.js list` in `#1 [ ] A`, `node todo.js done 1` in `Đã xong #1: A`; cả ba thoát mã 0, việc #1 được lưu với tên "A" và `done: true` sau lệnh cuối, đúng hành vi trước khi thêm `undone`.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 4 6`: mọi dòng kiểm tra phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí có lệnh gõ được cộng với kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Đủ bốn trường hợp lỗi và cả lệnh cũ.
