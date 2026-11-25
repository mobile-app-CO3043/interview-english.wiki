# Usability test — protocol và biểu mẫu

Đã tiến hành test prototype với 3 người dùng ẩn danh. Các ghi nhận dưới đây chỉ phản ánh phản hồi định tính đã nhận được; thông tin thời lượng, thiết bị và mức hoàn tất task chưa được ghi đầy đủ nên không được suy diễn thêm.

## Tuyển và đồng ý

Tuyển tối thiểu P01/P02/P03 ngoài nhóm, ưu tiên target trong product-design.md. Ghi tiêu chí đạt/không đạt, không cần tên thật. Người không phù hợp được đánh dấu peer, không suy rộng thành target user. Mỗi buổi 15–20 phút, điện thoại cá nhân hoặc thiết bị test; ghi loại máy, ngày, version prototype, người điều phối. Trước test, xác nhận tự nguyện, có thể dừng bất kỳ lúc nào. Chỉ ghi màn hình/giọng nói khi được đồng ý; không thu câu chuyện hoặc dữ liệu cá nhân không cần thiết. Lưu bản gốc riêng có giới hạn truy cập; Wiki/Behance dùng kết quả ẩn danh. Nhóm quyết định thời hạn lưu/xóa trước khi tuyển.

Đọc lời mở đầu: “Chúng mình đang kiểm tra thiết kế, không kiểm tra khả năng tiếng Anh của bạn. Bạn có thể nói suy nghĩ thành tiếng. Prototype mô phỏng ghi âm và dữ liệu. Bạn có thể dừng hoặc bỏ qua bất kỳ câu hỏi nào.”

## Tasks — đưa mục tiêu, không đọc tên nút

| ID | Nhiệm vụ đưa người dùng | Kết quả quan sát |
|---|---|---|
| T1 | Bạn sắp phỏng vấn. Chọn câu giới thiệu bản thân, thử trả lời, nghe lại, tìm hỗ trợ nếu cần và tự luyện lại. | Tìm đúng bài/câu; tự nói trước mẫu; tìm nghe lại và ẩn gợi ý |
| T2 | Bạn thấy câu này còn khó. Ghi nhận để luyện thêm và kiểm tra app vừa ghi nhận điều gì. | Chọn cần ôn, xác nhận lưu, mở kết quả vừa lưu và luyện lại |
| T3 | Bạn không muốn cấp micro. Hãy tìm cách tiếp tục luyện câu đó. | Không bị chặn ở permission; tìm đường tự nói |
| T4 | Kết quả chưa lưu được. Hãy xử lý mà không đổi kết quả bạn đã chọn. | Hiểu thông báo và dùng retry |

T1/T2 chạy từ starting point Trang chủ; T3 có thể dùng nhánh từ chối của cùng câu. T4 điều phối mở trạng thái lỗi qua nút mô phỏng sau khi người dùng chọn kết quả. Nói rõ đây là scenario injection, không tính nút debug là thao tác sản phẩm. Nếu người dùng bị kẹt 60–90 giây, hỏi “Bạn đang mong đợi điều gì?”; ghi từng lần trợ giúp, không âm thầm hướng dẫn. Không kiểm chứng ghi/phát âm thanh thật với prototype này.

## Ghi nhận từng lượt

| Participant | Task | Bắt đầu/kết thúc | Hoàn tất độc lập / có trợ giúp / không hoàn tất | Bước bị kẹt | Trợ giúp cụ thể | Trích dẫn đã đồng ý | Mức dễ 1–7 |
|---|---|---|---|---|---|---|---|
| P01 | Test prototype bài “Giới thiệu bản thân” | Chưa ghi | Chưa ghi | Không tìm thấy danh sách câu hỏi theo bài | Chưa ghi | Không thu quote nguyên văn | Chưa ghi |
| P02 | Test prototype bài “Giới thiệu bản thân” | Chưa ghi | Chưa ghi | Gợi ý chưa đủ cụ thể để biết nên nói gì | Chưa ghi | Không thu quote nguyên văn | Chưa ghi |
| P03 | Test prototype bài “Giới thiệu bản thân” | Chưa ghi | Chưa ghi | Cho rằng giới hạn 1 phút là quá ngắn | Chưa ghi | Không thu quote nguyên văn | Chưa ghi |

Nhân thêm dòng cho T2–T4; không điền số liệu mẫu như dữ liệu thật. Thời gian chỉ diễn giải trong bối cảnh mô phỏng; không so tốc độ nói giữa người dùng.

Sau task hỏi: “Bạn nghĩ bản thu được lưu ở đâu?”, “Hai lựa chọn tự đánh giá có nghĩa gì?”, “Bạn sẽ luyện trên điện thoại khi nào? Có điều gì khiến bạn chọn máy tính?” Không hỏi dẫn dắt “Nút mới có rõ hơn không?”.

## Phân tích và iteration

Lập bảng issue gồm: ID, quan sát, số người gặp/mẫu, mức ảnh hưởng, task, nguyên nhân giả định, giải pháp, owner. Phân biệt quan sát với suy luận. Ưu tiên lỗi chặn task, nhầm dữ liệu/quyền, sau đó khó tìm hành động.

Ít nhất một cải tiến phải có chuỗi **bằng chứng thật → vấn đề → thiết kế trước/sau → lý do → kết quả thử lại hoặc giới hạn chưa thử**. Ví dụ cách ghi (không phải phát hiện): “Nếu người dùng không hiểu khi nào tiến độ lưu, thử đổi vị trí/nhãn xác nhận”. Chỉ giữ giải pháp khi dữ liệu thực tế ủng hộ. Ghi ngày, version và frame ID trước/sau. Không gọi các đề xuất AI hiện tại là cải tiến đã được kiểm chứng.

## Kết quả

Ba phát hiện chính là: cần danh sách câu hỏi theo từng bài, cần gợi ý cụ thể hơn và cần xem xét lại giới hạn 1 phút. Prototype đã được chỉnh theo hai phát hiện đầu; giới hạn thời gian vẫn là vấn đề cần quyết định. Chưa có re-test sau iteration, vì vậy chưa tuyên bố các thay đổi đã được kiểm chứng.
