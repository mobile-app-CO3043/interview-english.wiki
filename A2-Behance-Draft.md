# Interview English — Nói được, không chỉ nhớ từ.

**Bản thảo biên tập, chưa xuất bản.** Nhóm cần tự viết lại theo quyết định và quá trình thật, bổ sung bằng chứng kiểm thử trước khi xuất bản. Không đưa phần “chưa thu” lên Behance như kết quả nghiên cứu.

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
- Giữ scope nhỏ và khả thi cho Assignment 3; chưa có AI chấm điểm.

Những lý do trên là rationale thiết kế cần nhóm duyệt và kiểm chứng, chưa phải kết luận từ test.

## User flow & design system

Chèn một flow chính ngắn và một nhánh permission/lỗi lưu. Chèn foundations thật từ Figma: Inter, brand tím, canvas sáng, spacing 8/12/16/20/24, Button component và variants. Dùng ảnh của những instance đã áp dụng trong màn hình, tránh chỉ trưng bày palette.

## Selected screens

Ưu tiên 6 màn hình kể trọn một lượt: Trang chủ, câu hỏi, đang thu, nghe lại, gợi ý/tự đánh giá, kết quả đã lưu. Thêm 2 ảnh permission và lỗi lưu khi giải thích recovery. Xuất ảnh rõ chữ từ Figma, không dùng ảnh giả giao diện đã phát hành.

## Usability findings — chờ dữ liệu thật

Sau ít nhất 3 buổi, ghi phương pháp, participant ẩn danh, task, version, hoàn tất độc lập/có trợ giúp và 2–3 issue có quan sát cụ thể. Không thay task test bằng câu hỏi “có thích không”. Không thêm testimonial hoặc tỷ lệ không có nguồn.

## Iteration — chờ bằng chứng thật

Chọn một issue quan trọng. Trình bày ảnh trước/sau cùng quan sát thúc đẩy thay đổi. Nêu điều đã cải thiện và điều chưa kiểm tra lại. Các frame do AI chuẩn bị không tự được tính là iteration từ usability testing.

## Try the prototype

[Mở prototype](https://www.figma.com/proto/x11OJ7cFULJTR3nITsWBJF/Interview-English?node-id=24-9&starting-point-node-id=24%3A9). Nêu rõ ghi âm và lưu dữ liệu đang được mô phỏng; chưa là app phát hành. Thêm landing page đã kiểm tra công khai sau triển khai.

## Reflection & AI disclosure

Nhóm điền những gì học được, giới hạn mẫu và ưu tiên triển khai A3. Công khai AI đã hỗ trợ frame, liên kết, bản nháp nội dung và website. Mô tả phần nhóm tự thiết kế, nghiên cứu và sửa theo bằng chứng; xem AI disclosure trong README. Xuất bản trên tài khoản Behance của nhóm sau khi các phần này có thật, sau đó cập nhật link trên landing và Wiki.
