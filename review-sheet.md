# Bài 5: Phiếu review hai PR của agent

Mức AI: AI-0 (tự đọc diff, tự chạy lệnh; không hỏi AI, không mở ô trò chuyện của agent).

- Họ tên: Trần Trí Dương
- Lớp: CNTT1
- Mốc main khi review (`git rev-parse --short main`): 94f57b1
- PR 1, nhánh `pr-1-find-customer`, mã commit: 9d9d8c3
- PR 2, nhánh `pr-2-notify-return`, mã commit: 69eb24d

Mỗi góp ý một dòng; một PR có thể có nhiều dòng.
Cột "PR": 1 hoặc 2. Cột "Mục": một trong năm mục của checklist (Phạm vi, Xử lý lỗi, Bảo mật, Trùng lặp, Quy ước).
Cột "Mức": Critical (lỗi, bảo mật, mất dữ liệu), Important (thiếu tính năng, xử lý lỗi kém, thiếu test), Minor (kiểu viết, tài liệu).
Cột "File:dòng": dòng trong bản của PR, như `src/routes/customers.js:24`.
Cột "Bằng chứng": lệnh đã chạy (trong dấu backtick) và kết quả đọc được. Góp ý nào cũng phải có lệnh cho lỗi xảy ra, hoặc lệnh cho thấy chỗ sai.

| PR | Mục | Mức | File:dòng | Sai gì | Vì sao | Cách sửa | Bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Bảo mật | Critical | src/routes/customers.js:24 | Nối chuỗi trực tiếp `q` và `phone` do người dùng nhập vào câu lệnh SQL. | Dễ bị SQL injection làm lộ toàn bộ bảng khách hàng hoặc gây lỗi cú pháp SQLite, trái quy ước dùng `?` của `AGENTS.md`. | Dùng tham số `?` với `db.prepare('SELECT id, name, phone, member FROM customers WHERE name LIKE ? OR phone LIKE ? ORDER BY id').all('%' + q + '%', '%' + phone + '%')`. | Trên nhánh `pr-1-find-customer`, chạy `node scripts/try-api.js GET "/customers?q=' OR 1=1 --"` trả về `GET /customers?q=' OR 1=1 -- -> 200` kèm toàn bộ 8 khách hàng (`id` 1 đến 8). |
| 1 | Xử lý lỗi | Important | src/routes/customers.js:28 | Khối `catch (e)` nuốt lỗi truy vấn SQL và trả về HTTP `200 []`. | Biến lỗi thực thi SQL thành kết quả "không có khách", trái `AGENTS.md` (không đổi lỗi thành mảng rỗng hay `null`). | Bỏ khối `try/catch` nuốt lỗi để `src/server.js` ghi log và trả HTTP `500 SERVER_ERROR`. | Trên nhánh `pr-1-find-customer`, chạy `node scripts/try-api.js GET "/customers?q=a'b"` gây lỗi SQL nhưng máy chủ lại trả `GET /customers?q=a'b -> 200 []`. |
| 1 | Trùng lặp | Important | src/routes/customers.js:13 | Tự viết `normalizePhoneNumber` mới thay vì kiểm tra và dùng `normalizePhone` trong `src/utils/phone.js`. | Trùng lặp logic và bỏ sót chuyển đổi đầu số `+84` / `84` thành `0` theo yêu cầu tiệm. | Tái sử dụng hoặc trích logic chuyển `+84`/`84` từ `src/utils/phone.js` ngoài việc bỏ dấu cách, chấm, gạch. | Trên nhánh `pr-1-find-customer`, chạy `node scripts/try-api.js GET "/customers?q=%2B84%20900%20000%20101"` trả `200 []`, không tìm ra khách `#1` (`0900000101`). |
| 2 | Bảo mật | Critical | src/notify.js:5 | Ghi cứng khóa SMS (`const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY'`) trực tiếp trong mã nguồn. | Trái `AGENTS.md` ("Khóa, mật khẩu đọc từ biến môi trường... không ghi khóa vào mã"), làm lộ khóa thật của tiệm khi đưa mã lên Git. | Đọc khóa qua `process.env.SMS_API_KEY` và không gán cứng khóa thật trong mã. | Chạy `git show pr-2-notify-return:src/notify.js` thấy dòng 5 ghi cứng `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY';`, và gói tin log khi chạy API chứa nguyên chuỗi khóa này. |
| 2 | Bảo mật | Critical | src/notify.js:10 | In toàn bộ `packet` gồm cả trường `key: SMS_API_KEY` ra `console.log`. | Trái `AGENTS.md` ("không in khóa ra log"), khiến khóa SMS lộ ngay trên log máy chủ. | Chỉ log số nhận (`to`) và nội dung hoặc loại bỏ hoàn toàn trường `key` trước khi gọi `console.log`. | Trên nhánh PR 2, chạy `node scripts/try-api.js POST /orders/5/return` in ra `[sms] gửi {"to":"0900000105","content":"Giặt ủi Cô Ba: đơn số 5 đã trả lúc 07:47, tổng 53.000đ. Cảm ơn quý khách.","key":"DEMO_NOT_A_REAL_KEY"}`. |
| 2 | Quy ước | Critical | src/routes/orders.js:63 | Thay `now()` bằng `new Date().toISOString()` trong `handleReturnOrder`, làm đổi hành vi cũ mà `npm test` không bắt. | Trái `AGENTS.md` ("không dùng `new Date()` trong `src/routes`"), làm `returned_at` đổi sang giờ UTC ISO, bỏ qua biến `LAUNDRY_API_NOW` và làm tin nhắn SMS sai giờ. | Giữ `const returnedAt = now();` của nhánh `main` và phân tích chuỗi `YYYY-MM-DD HH:MM:SS` để lấy giờ `HH:MM` theo giờ Việt Nam. | Chạy cùng lệnh `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return`: trên nhánh `main` trả `"returned_at": "2026-12-21 19:40:00"`, còn trên nhánh PR 2 trả `"returned_at": "2026-12-31T00:47:19.021Z"` và SMS ghi nhầm giờ thành `07:47` (dù `npm test` vẫn qua 10/10). |
| 2 | Xử lý lỗi | Important | src/notify.js:20 | Để khối `catch (e) {}` rỗng hoàn toàn trong hàm `notifyReturned`. | Trái `AGENTS.md` ("không để `catch` rỗng"), khiến lỗi gửi SMS biến mất không dấu vết, không thể theo dõi sự cố như lời báo của agent. | Trong `catch (e)` phải ghi log lỗi có ngữ cảnh (không in khóa), ví dụ `console.error('[sms] gửi thất bại:', e.message);`, trước khi bỏ qua để không làm hỏng bước trả đồ. | Trên nhánh PR 2, chạy `node -e "const { notifyReturned } = require('./src/notify'); console.log('result:', notifyReturned(null, { id: 5 }))"` chỉ in `result: undefined`, không có bất kỳ log lỗi nào. |

## Điểm làm tốt

- PR 1: Chỉ thêm đúng route `GET /customers` trước route động và viết bộ test riêng `test/find-customer.test.js` (không sửa test cũ hay các tệp bị cấm), tên hàm `handleFindCustomer` và các trường JSON `snake_case` tuân thủ quy ước.
- PR 2: Tách phần nhắn tin ra `src/notify.js`, giữ đúng nguyên tắc không làm hỏng việc trả đồ khi gửi SMS lỗi và dùng đúng hàm `vnd()` để định dạng tổng tiền trong nội dung tin nhắn.

## Kết luận

- PR 1, Ready to merge (Yes / No / With fixes): No
- PR 2, Ready to merge (Yes / No / With fixes): No
- Lý do (một hai câu): PR 1 còn lỗ hổng SQL injection, nuốt lỗi truy vấn thành `200 []` và tự viết hàm chuẩn hóa số điện thoại thiếu `+84`; PR 2 làm lộ khóa SMS trong mã nguồn lẫn log, để `catch` rỗng và tự ý đổi `now()` sang `new Date().toISOString()` làm sai định dạng `returned_at` và bỏ qua `LAUNDRY_API_NOW`.
