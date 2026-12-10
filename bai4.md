# Bài 4: Không tin lời "đã xong"

Họ tên: ...
Lớp: ...

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| In dòng `DEBUG` thừa ngoài mẫu hợp đồng | `console.log('DEBUG open =', open.length);` (`diff.txt`) và `DEBUG open = 2` (`ket_qua_lenh.txt`, tự chạy `node todo.js next`) | Loại bỏ | Hợp đồng yêu cầu "không in gì ngoài mẫu trên"; dòng `DEBUG` làm sai định dạng đầu ra |
| Sập app khi không còn việc chưa xong | `TypeError: Cannot read properties of undefined (reading 'id')` ở `sau/todo.js:54` khi chạy `node todo.js next` lúc `#1`, `#2` đã xong (`ket_qua_lenh.txt`, tự chạy) | Sửa | Hợp đồng yêu cầu in `Không còn việc nào chưa xong.` và thoát mã 0, nhưng `next()` không kiểm tra `if (!task)` |
| Tự ý thêm tệp `README.md` | Tệp `ban_giao/README.md` và dòng `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` (`bao_cao_agent.txt`) | Loại bỏ | Hợp đồng ghi rõ "Chỉ sửa `todo.js`, không thêm tệp khác" |
| Thêm hàm `listOpen()` thừa không được dùng | `+function listOpen() {` (`diff.txt`), không có chỗ nào trong `sau/todo.js` gọi hàm này | Loại bỏ | Hàm dư thừa không được sử dụng, làm rối mã nguồn |
| Chọn đúng việc chưa xong có số nhỏ nhất và in đúng mẫu | `const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` (`diff.txt`) và `Việc tiếp theo: #1: Đặt phòng họp` (`ket_qua_lenh.txt`, tự chạy) | Giữ | Đúng logic và đúng mẫu `Việc tiếp theo: #<số>: <tên việc>` khi còn việc chưa xong |
| Đăng ký lệnh `next` và giữ nguyên 3 lệnh cũ | `+const commands = { add, list, done, next };` (`diff.txt`), `add`/`done`/`list` vẫn in đúng trong `ket_qua_lenh.txt` | Giữ | Cần thiết để gọi lệnh `next` và không làm hỏng `add`, `list`, `done` |
| Báo "các test đều qua" nhưng thực tế bị lỗi | `- Chạy thử, các test đều qua.` (`bao_cao_agent.txt`), nhưng `ket_qua_lenh.txt` không có lệnh chạy test và `node todo.js next` bị `TypeError` | Sửa | Không có bằng chứng test qua; cần sửa lỗi và chạy kiểm chứng lại đầy đủ |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Trả lại bản này cho agent, không nhận vì còn lỗi sập app khi hết việc và vi phạm ràng buộc hợp đồng. Câu gửi lại cho agent: "Sửa `todo.js`: xóa dòng `console.log('DEBUG open =', open.length)`, xóa hàm thừa `listOpen()`, và khi không còn việc chưa xong (`!task`) thì in `Không còn việc nào chưa xong.` rồi thoát mã 0; đồng thời xóa tệp `README.md`. Kiểm tra bằng cách đánh dấu `done` hết mọi việc rồi chạy `node todo.js next`, phải in đúng `Không còn việc nào chưa xong.` (mã thoát 0) và không có dòng `DEBUG`."

## Tự kiểm trước khi nộp

- [ ] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [ ] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [ ] Kết luận nói rõ nhận hay trả lại.
