# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `83f05af` | Tự nhận sửa file (AcceptEdits) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` ở `src/filters.js`; 4 test cũ và 3 test Phần A qua; kiểm tra thêm `filterByStatus(tasks, ' Done ')` trả về `['T3']`, không truyền/null/123 trả về mảng mới 6 phần tử, dữ liệu `done: 'false'` và `done: 1` được xếp vào `active` |
| 2 | B | `5bdeb4b` | Tự nhận sửa file (AcceptEdits) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ sửa `src/report.js`, dùng `todayLocal(now)` từ `./filters` theo giờ máy; 4 test cũ, 3 test Phần A và 2 test Phần B qua; kiểm tra thêm `00:30` ngày `08/12` ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }`, dữ liệu `done: 'false'`/thiếu hạn/`assignee` rỗng hoặc toàn dấu cách xử lý đúng, `now` không hợp lệ ném lỗi `Thời điểm không hợp lệ` |
| 3 | C | `215237d` | Tự nhận sửa file (AcceptEdits) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ thêm thân hàm `renameTask` trong `src/tasks.js`; 4 test cũ và toàn bộ test Phần A, B, C qua (12/14); kiểm tra thêm trim hai đầu, giữ nguyên danh sách gốc và các phần tử khác, đúng 60 ký tự hợp lệ, 61 ký tự báo `Tiêu đề tối đa 60 ký tự`, null/số/chuỗi trắng báo `Tiêu đề phải là chuỗi khác rỗng` |
| - | D | `7713960` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Diff chỉ sửa `src/tabs.js`; toàn bộ 14 test qua (14/14); kiểm tra thêm `'ACTIVE'`, `'  dOnE  '`, `null`, không truyền và dữ liệu `done: 'false'` / `done: 1` đều ra đúng định dạng thẻ |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Triển khai Phần A `filterByStatus(tasks, status)` trong `src/filters.js`: lọc theo `'all'`, `'active'`, `'done'` (trim và không phân biệt hoa/thường, giá trị khác/null/số/không truyền lấy mọi việc không lỗi), chỉ coi `done === true` là đã xong, luôn trả mảng mới giữ thứ tự.

### Lượt 2

Triển khai Phần B `countOverdueByAssignee(tasks, now)` trong `src/report.js`: dùng đúng thời điểm `now` theo giờ máy (không lệch múi giờ), kiểm tra `now` hợp lệ (lỗi `Thời điểm không hợp lệ`), chỉ tính việc `done !== true` có `due` `YYYY-MM-DD` trước ngày hôm nay, trim `assignee` (trống/null/thiếu ghi `'Chưa giao'`), chỉ giữ người có ít nhất 1 việc quá hạn hoặc `{}`.

### Lượt 3

Triển khai Phần C `renameTask(list, id, newTitle)` trong `src/tasks.js`: trả mảng mới với tiêu đề đã trim cho việc có mã `id`, giữ nguyên danh sách gốc và các việc khác; kiểm tra lần lượt `newTitle` không phải chuỗi/rỗng (`Tiêu đề phải là chuỗi khác rỗng`), dài hơn 60 ký tự sau trim (`Tiêu đề tối đa 60 ký tự`), không có mã `id` (`Không có việc <id>`).
