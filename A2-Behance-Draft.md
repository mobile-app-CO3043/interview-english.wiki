# Interview English — Nói được, không chỉ nhớ từ.

**Đã xuất bản:** [Interview English — Behance case study](https://www.behance.net/gallery/259021391/Interview-English). Nội dung cần tiếp tục được nhóm kiểm tra để bảo đảm khớp với prototype và bằng chứng test thật.

## Product overview

Interview English là concept ứng dụng hỗ trợ sinh viên CNTT luyện trả lời phỏng vấn Software Intern bằng tiếng Anh trong các lượt 3–5 phút. MVP tập trung vào 3 chủ đề và 9 câu hỏi: giới thiệu bản thân, dự án/kỹ năng và teamwork/giải quyết vấn đề.

Ảnh đề xuất: cover tên sản phẩm, slogan và 2–3 màn hình thực tế; ghi “Mobile product design · CO3043 · Prototype”. Điền tên và đóng góp thật của từng thành viên; không ghi vai trò thay nhóm.

## Problem & audience

Biết mình đã làm gì chưa đồng nghĩa với việc kể lại rõ ràng bằng tiếng Anh. Hướng thiết kế tập trung vào người sắp ứng tuyển Software Intern, có dự án hoặc kinh nghiệm học tập để kể và có không gian riêng để luyện nói. Khảo sát khám phá A1 là cơ sở đặt giả định, chưa chứng minh hiệu quả của sản phẩm.

## Value proposition

Một vòng luyện có điểm bắt đầu và kết thúc: đọc/nghe câu hỏi → tự nói → xem cụm từ và mẫu song ngữ → ẩn gợi ý để nói lại → tự đánh giá. Nội dung có ngữ cảnh Software Intern, giúp bắt đầu bằng trải nghiệm cá nhân thay vì chỉ học từ rời rạc.

## Key design decisions

- Ưu tiên tự nói trước khi mở mẫu để tránh chỉ đọc theo.
- Cho phép tiếp tục khi không cấp micro.
- Cho nghe lại, ghi lại và xóa bản thu tạm; giải thích dữ liệu tại điểm sử dụng.
- Tách lựa chọn tự đánh giá với xác nhận lưu để người học có thể sửa.
- Prototype có trạng thái phản hồi nội dung bằng AI; chưa chấm phát âm và không bảo đảm kết quả phỏng vấn.

Những lý do trên là rationale thiết kế cần nhóm duyệt và kiểm chứng, chưa phải kết luận từ test.

## User flow & design system

Chèn một flow chính ngắn và một nhánh permission/lỗi lưu. Chèn foundations thật từ Figma: Inter, brand tím, canvas sáng, spacing 8/12/16/20/24, Button component và variants. Dùng ảnh của những instance đã áp dụng trong màn hình, tránh chỉ trưng bày palette.

## Selected screens

Ưu tiên 6 màn hình kể trọn một lượt: Trang chủ, câu hỏi, đang thu, nghe lại, gợi ý/tự đánh giá, kết quả đã lưu. Thêm 2 ảnh permission và lỗi lưu khi giải thích recovery. Xuất ảnh rõ chữ từ Figma, không dùng ảnh giả giao diện đã phát hành.

## Usability findings

Đã test 3 người dùng ẩn danh. P01 cần danh sách câu hỏi theo từng bài; P02 cần gợi ý cụ thể hơn cho từng câu; P03 cho rằng 1 phút trả lời là quá ngắn. Đây là phản hồi định tính, không phải tỷ lệ đại diện. Chi tiết protocol và bảng ghi nhận nằm trong [A2-Usability-Testing](A2-Usability-Testing).

## Iteration

Hai thay đổi đã được đưa vào prototype: thêm màn hình danh sách câu hỏi theo bài và làm phần gợi ý cụ thể hơn. Chưa re-test sau thay đổi; giới hạn 1 phút vẫn cần được quyết định và kiểm tra tiếp. Các frame do AI hỗ trợ tạo không tự được tính là iteration từ usability testing.

## Try the prototype

[Mở prototype](https://www.figma.com/proto/x11OJ7cFULJTR3nITsWBJF/Interview-English?node-id=24-9&starting-point-node-id=24%3A9). Nêu rõ ghi âm và lưu dữ liệu đang được mô phỏng; chưa là app phát hành. Thêm landing page đã kiểm tra công khai sau triển khai.

## Reflection & AI disclosure

Nhóm cần điền những gì học được, giới hạn mẫu và ưu tiên triển khai A3. AI đã hỗ trợ frame, liên kết, bản nháp nội dung và website; nhóm vẫn chịu trách nhiệm kiểm tra, chọn và sửa quyết định cuối cùng. Không có participant, quote hoặc kết quả nào được tạo thay dữ liệu thật. Link Behance đã được cập nhật trên landing page và Wiki.
