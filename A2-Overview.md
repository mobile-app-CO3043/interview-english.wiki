# Assignment 2 — Interview English

Cập nhật 25/11/2026. Trạng thái: **đã có prototype, landing page, Behance và kết quả test 3 người; cần nhóm rà soát lần cuối trước khi nộp**.

## Liên kết

- [Figma gốc, có bổ sung A2](https://www.figma.com/design/x11OJ7cFULJTR3nITsWBJF/Interview-English?node-id=24-9).
- [Prototype bắt đầu tại Trang chủ](https://www.figma.com/proto/x11OJ7cFULJTR3nITsWBJF/Interview-English?node-id=24-9&starting-point-node-id=24%3A9).
- [Behance case study](https://www.behance.net/gallery/259021391/Interview-English), đã xuất bản.
- [Landing page công khai](https://interview-english-software-intern.baohuynhgpt.chatgpt.site), đã triển khai và kiểm tra HTTP 200 không đăng nhập.

## Đối chiếu rubric

| Tiêu chí | Công việc đã chuẩn bị | Việc còn cần bằng chứng |
|---|---|---|
| A — MVP 15% | [Phạm vi & quyết định](A2-Product-Design), giữ 3 chủ đề/9 câu từ A1 | Nhóm duyệt thay đổi và cập nhật Wiki/Project |
| B — Flows/states 20% | Đọc/nghe → nói → ghi âm → nghe lại → gợi ý → luyện lại → chọn kết quả → xác nhận → lưu; quyền, gián đoạn, lỗi lưu, offline | Chạy tay các kịch bản trên điện thoại |
| C — Mobile UX 15% | Màn hình 375×920, nút 52px, nội dung song ngữ, xác nhận xóa | Kiểm tra font lớn, cỡ 320/390/430, talkback và tương phản |
| D — Design system 10% | Variables, Inter, Auto Layout, Button instances; bảng foundations và variant Selected/Disabled/Loading/Error | Nhóm duyệt cách áp dụng states và tương phản |
| E — Prototype 15% | Có 3 starting points và liên kết 9 câu | Kiểm thử tính nhất quán tiến độ qua nhiều lượt; hiện mô phỏng từng kịch bản |
| F — Testing 15% | [Protocol và kết quả ghi nhận](A2-Usability-Testing) | Đã test 3 người; cần bổ sung bằng chứng ảnh/chụp hoặc nhật ký test và re-test sau iteration |
| G — Behance 5% | [Behance case study](https://www.behance.net/gallery/259021391/Interview-English) và [bản nội dung](A2-Behance-Draft) | Đã xuất bản; cần kiểm tra lại quyền truy cập và nội dung cuối |
| H — Landing 5% | Đã public, HTTP 200 ẩn danh, kiểm tra ảnh desktop 1280/mobile 375, đã thêm link Behance thật | Kiểm tra lại trên thiết bị của người nộp |

## Giới hạn prototype cần biết trước khi test

Các màn hình `A2 ·` là phần bổ sung; bốn màn hình ban đầu vẫn giữ làm đối chiếu. Các bản sao trạng thái dùng cùng Button component, màu và khoảng cách variables gốc. Nhiều frame biểu diễn trạng thái cho cùng một màn hình logic, không phải tính năng mới.

Ghi âm, phát âm thanh, quyền hệ điều hành và ghi dữ liệu đều được mô phỏng. Mỗi nhánh kết quả minh họa một câu vừa đánh giá; chưa cộng dồn tiến độ qua nhiều câu. Nút về Trang chủ quay về trạng thái khởi đầu. Không dùng prototype này để kiểm chứng độ chính xác âm thanh, offline thật hoặc persistence. Cần bổ sung biến prototype để kiểm thử tích lũy nhiều lượt; hoặc giới hạn task test ở một lượt và báo rõ giới hạn.

## AI disclosure

Ngày 20/11/2026, Codex hỗ trợ đọc yêu cầu A2, rà soát code/Figma, tạo các frame và liên kết prototype bổ sung, bản nháp tài liệu, nội dung Behance và landing page. Đây là đóng góp AI đáng kể, không chỉ sửa câu chữ. Không có participant, quote, kết quả test hoặc xác nhận giảng viên nào được tạo thay dữ liệu thật.

Theo mục 6 của đề, bài nộp không được hoàn toàn hoặc phần lớn do AI tạo. Nhóm phải làm chủ nội dung: tự thực hiện kiểm thử, phân tích, thiết kế lại theo bằng chứng, sửa và chọn các phần sử dụng; ghi tác giả/đóng góp thật của từng thành viên. Việc chỉ đọc lại hoặc thêm disclosure không tự đáp ứng điều kiện tác giả chính. Không nộp nguyên bộ nháp này như sản phẩm cuối.

## Kết quả usability test và iteration

Đã thử prototype với 3 người dùng ẩn danh. Các phát hiện được ghi theo phản hồi thực tế, mỗi vấn đề xuất hiện ở một người:

| Người dùng | Vấn đề được nêu | Quyết định thiết kế/iteration |
|---|---|---|
| P01 | Muốn tìm danh sách câu hỏi theo từng bài lớn như “Giới thiệu bản thân”, nhưng không thấy nơi mở danh sách. | Prototype đã bổ sung màn hình danh sách câu hỏi cho bài học. Chưa re-test độc lập sau thay đổi. |
| P02 | Xem phần gợi ý nhưng chưa hình dung cụ thể cần nói gì trong từng câu. | Prototype đã làm gợi ý cụ thể hơn bằng cụm từ, mẫu trả lời và các điểm cần đề cập. Chưa re-test độc lập sau thay đổi. |
| P03 | Cảm thấy giới hạn 1 phút cho một câu trả lời là quá ít. | Ghi nhận là vấn đề về giới hạn thời gian; cần nhóm quyết định timer linh hoạt hoặc cho phép tiếp tục sau 1 phút, rồi re-test. |

Đây là kết quả định tính từ 3 lượt test, không dùng để suy rộng thành tỷ lệ người dùng. Bằng chứng gốc cần được đính kèm hoặc liên kết riêng trong bản nộp.

## Cập nhật GitHub

Các file trong thư mục này là nguồn tài liệu để đồng bộ với Wiki hiện có. Trong Project hiện có, thêm task theo bảng rubric, gắn owner thật và chỉ chuyển Done khi có bằng chứng/link. Không thay thế Project/Wiki bằng README.

Giới hạn công cụ: Figma Starter đã hết lượt MCP khi bổ sung progress variables; thao tác đó không thực hiện. Frame A2, liên kết, starting points và bảng design system đã lưu. Không coi tiến độ tích lũy qua nhiều lượt là đã hoàn thành.
