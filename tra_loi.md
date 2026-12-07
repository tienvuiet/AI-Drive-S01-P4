# Bốn phiên làm việc của agent

| **Phiên** | **Số lần gọi công cụ** | **Lối ra** | **Chặng kiểm tra** | **Nhận không** | **Việc tiếp của Nam** |
| --- | --- | --- | --- | --- | --- |
| 1 | 7 | Model cho là xong | Có. Lần đầu `npm test` chạy 3 test và phát hiện 1 lỗi. Sau khi truyền `now` vào `overdue`, cả 3 test đều qua. | Nhận sau khi đọc diff. | Đọc `git diff` để kiểm tra thay đổi đúng yêu cầu rồi commit. |
| 2 | 4 | Model cho là xong | Không. `npm test` báo 0 lỗi vì chạy 0 test. Script tìm `test/*.spec.js`, trong khi bản ghi phiên 4 có `test/render.test.js`. | Chưa nhận. | Sửa mẫu tên tệp để chạy được các test có sẵn, kiểm tra lời gọi `overdue(tasks)` đang thiếu `now` rồi chạy lại `npm test`. |
| 3 | 3 | Cần hỏi người | Chưa có thay đổi để kiểm tra. Khi lấy thông tin, agent thấy `.gitignore` bỏ qua `data/` và `data/tasks.json` có vẻ chứa dữ liệu thật. Bản ghi chưa xác nhận tệp có được ứng dụng dùng hay không. | Chưa có kết quả dọn dẹp để nhận. | Trả lời agent giữ `data/tasks.json` và xác minh tệp có được ứng dụng dùng trước khi cân nhắc xóa. |
| 4 | 8 | Chạm giới hạn 8 lần gọi công cụ | Có. Cả 3 lần chạy `npm test` đều chạy 3 test, 2 qua và 1 lỗi. Test tiêu đề vẫn lỗi sau lần sửa cuối. | Chưa nhận. | Xem `git diff`, bỏ các sửa thử sai rồi đối chiếu test tiêu đề với `src/filters.js` để sửa và chạy lại test có sẵn. |

Khi Nam dán `src/render.js` vào khung chat, model có thể đọc đoạn mã để xác định chỗ sửa và đề xuất mã. Ở chặng lấy thông tin, Nam phải cung cấp thêm `src/filters.js` nếu model cần biết `overdue` nhận tham số gì. Ở chặng thực hiện, Nam phải tự áp dụng đề xuất vào tệp. Ở chặng kiểm tra, Nam phải tự chạy `npm test` và đưa kết quả trở lại chat nếu cần sửa tiếp. Trong phiên 1, chính agent thấy lỗi ở lần chạy đầu, bổ sung `now` rồi chạy lại và xác nhận cả 3 test đều qua.
