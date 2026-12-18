# Spec: tìm kiếm và lọc danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã rà soát và sửa ngày 17/12/2026
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là người dùng app di động của nhóm (Hà làm app, chị Linh dùng khi họp sáng thứ Hai), mình muốn gõ một phần tên việc và bật các bộ lọc theo người phụ trách, trạng thái xong, khoảng hạn, để thấy ngay đúng những việc mình cần mà không phải cuộn cả danh sách.

## Tiêu chí chấp nhận
Chạy lệnh trong Git Bash tại thư mục repo với `data/tasks.json` hiện có. Mỗi phản hồi HTTP 200 là mảng các việc theo thứ tự hiện tại của `GET /tasks`. Mỗi số # bên dưới đại diện cho một việc đủ các trường `id`, `title`, `assignee_id`, `due_date`, `done` với giá trị như trong dữ liệu mẫu.

1. Tìm theo một phần tên: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, việc #1, #5.
2. Không phân biệt hoa thường: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"` → HTTP 200, việc #1, #5.
3. Không phân biệt dấu: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, việc #1, #5.
4. Chữ đ gõ thành d: `node scripts/try-request.js GET "/tasks?q=dat phong"` → HTTP 200, việc #4.
5. Ô tìm rỗng (app gửi khi người dùng xóa ô tìm): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, đủ sáu việc #1, #2, #3, #4, #5, #6 như `GET /tasks`.
6. Không có kết quả: `node scripts/try-request.js GET "/tasks?q=thanh toán"` → HTTP 200, `[]`.
7. Lọc theo người phụ trách: `node scripts/try-request.js GET "/tasks?assignee_id=3"` → HTTP 200, việc #1, #5 của Hà.
8. Kết hợp hai bộ lọc: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"` → HTTP 200, việc #5.
9. Kết hợp ô tìm và hai bộ lọc: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"` → HTTP 200, việc #3.
10. Khoảng hạn tính cả hai đầu, loại việc chưa đặt hạn: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, việc #2, #3, #5.
11. Chỉ có ngày kết thúc: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"` → HTTP 200, việc #1, #2, #3, #5, #6.
12. Thành viên không có trong nhóm: `node scripts/try-request.js GET "/tasks?assignee_id=9"` → HTTP 200, `[]`.
13. Số thành viên sai dạng: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã `INVALID_QUERY`.
14. Ngày không có thật: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã `INVALID_QUERY`.
15. Khoảng hạn ngược: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"` → HTTP 400, mã `INVALID_QUERY`.
16. Tham số lọc rỗng (khác ô tìm): `node scripts/try-request.js GET "/tasks?assignee_id="` → HTTP 400, mã `INVALID_QUERY`.
17. Tham số lạ (gõ nhầm tên): `node scripts/try-request.js GET "/tasks?assignee=3"` → HTTP 400, mã `INVALID_QUERY`.
18. Không ảnh hưởng phần cũ: `node scripts/try-request.js GET /tasks` → HTTP 200, việc #1, #2, #3, #4, #5, #6; `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã `INVALID_QUERY`; `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.
19. Khoảng trắng thừa ở đầu, giữa và cuối: `node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20%20"` → HTTP 200, việc #1, #5.
20. Chỉ có ngày bắt đầu: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, việc #3, #6.
21. Việc của Nam có hạn trong tuần họp: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, việc #3.
22. Không tìm theo tên người phụ trách: `node scripts/try-request.js GET "/tasks?q=Linh"` → HTTP 200, `[]`.
23. Xóa ô tìm khi vẫn lọc việc đã xong: `node scripts/try-request.js GET "/tasks?q=&done=true"` → HTTP 200, việc #1.
24. Trạng thái rỗng: `node scripts/try-request.js GET "/tasks?done="` → HTTP 400, mã `INVALID_QUERY`.
25. Ngày bắt đầu rỗng: `node scripts/try-request.js GET "/tasks?due_from="` → HTTP 400, mã `INVALID_QUERY`.
26. Ngày kết thúc rỗng: `node scripts/try-request.js GET "/tasks?due_to="` → HTTP 400, mã `INVALID_QUERY`.

## Ngoài phạm vi
- Sắp xếp và chia trang danh sách (chị Linh: lần này chưa cần; giữ thứ tự danh sách hiện nay).
- Tìm theo tên người phụ trách hay trong trường khác ngoài tên việc (chị Linh: để lần sau).
- Tìm gần đúng khi gõ sai chính tả, xếp kết quả theo mức khớp.
- Endpoint mới hay đổi dạng phản hồi: vẫn là mảng việc như `GET /tasks` (Hà: app đang đọc đúng dạng đó).
- Giao diện ô tìm, nút lọc trên app (việc của Hà).

## Cách tìm và lọc đã chốt
- Hà cần một ô tìm trên màn hình “Việc của nhóm”. Ô tìm `q` khớp một phần tên việc, chỉ xét `title` (Hà và chị Linh). Khi so cả hai chuỗi, bỏ khoảng trắng thừa ở đầu và cuối, gộp các khoảng trắng liên tiếp ở giữa thành một, không phân biệt hoa thường và dấu (lời Hà). Đổi đ thành d khi so là đề xuất của agent được Nam đồng ý.
- Hà muốn kết quả thỏa đồng thời ô tìm và mọi bộ lọc đang bật. Lọc theo số người phụ trách `assignee_id` (số nguyên dương), trạng thái `done` (`true` hoặc `false`) và hạn `due_date` từ `due_from` đến `due_to` (ngày có thật dạng `YYYY-MM-DD`). Khoảng hạn tính cả hai đầu theo quyết định ở mục 2 của nhật ký.
- Khi có `due_from` hoặc `due_to`, loại việc chưa đặt hạn (lời chị Linh). Nếu chỉ có một mốc thì chỉ so với mốc đó.
- Ô tìm rỗng sau khi bỏ khoảng trắng thì bỏ qua riêng ô tìm. Không có kết quả thì trả HTTP 200 với `[]` để app tự hiện thông báo (lời Hà).
- Tham số lạ phải trả HTTP 400 `INVALID_QUERY` (lời Hà). Giá trị sai dạng hoặc tham số lọc khác `q` bị rỗng cũng trả HTTP 400 `INVALID_QUERY` (chị Linh nêu với `assignee_id`; Nam quyết áp dụng cho mọi tham số lọc theo cách xử lý `done=` hiện tại).
- `assignee_id` hợp lệ nhưng không có trong nhóm trả HTTP 200 với `[]`. Nếu `due_from` sau `due_to` thì trả HTTP 400 `INVALID_QUERY` (hai đề xuất của agent được Nam đồng ý).
- Khi triển khai, ghi đủ năm tham số cùng quy tắc và lỗi vào bảng `GET /tasks` trong `docs/api.md` theo yêu cầu của Hà. Tên tham số do agent đề xuất, Nam đồng ý.

## Ràng buộc (từ AGENTS.md)
Tên tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn `INVALID_QUERY`, không thêm mã mới; dùng hàm có sẵn trong `src/utils/` (`parseId`, `parseFlag`, `isValidDate`, `cleanTitle`); cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm; `npm run check` sạch trước khi báo xong.

## Các cách đã cân nhắc
- Nam đồng ý với đề xuất của agent thêm tham số vào `GET /tasks`. App đang gọi đúng đường này, bộ lọc `done` cũng đã ở đây.
- Bỏ: endpoint mới `GET /tasks/search`. Hai chỗ cùng lọc `done`, app phải đổi đường gọi.
- Bỏ: app tải cả danh sách rồi tự lọc. Không bỏ dấu, không báo lỗi tham số giống nhau ở mọi nơi; danh sách dài dần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/utils/`; câu báo lỗi đi kèm mã `INVALID_QUERY`.
