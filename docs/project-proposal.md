# Đề xuất bài tập lớn — SecureLearn (BTl-24)

Đề tài: **SecureLearn — Hệ thống hỗ trợ giảng dạy và học tập môn An toàn thông tin**. Tài liệu bám theo Hướng dẫn đề tài BTl-24.

## 1. Tóm tắt sản phẩm

SecureLearn giúp giảng viên xây dựng học liệu trực quan (bài giảng bảo mật, bộ bài tập tình huống, mô phỏng tấn công/phòng thủ) và giúp sinh viên nâng cao nhận thức qua mô phỏng các kiểu tấn công mạng (phishing, brute-force, SQL injection, XSS), bài tập nhận thức bảo mật, và cây mật khẩu/ma trận xác thực. Sản phẩm tập trung phát triển **frontend nhiều trang, nhiều vai trò, dữ liệu qua mock API**.

## 2. Thông tin nhóm

- **Môn học:** CSE122
- **Nhóm:** Team Starbucks (`teamstarbuckss`)
- **Thành viên:** Trần Thị Mai, Lê Châu An
- **Giảng viên hướng dẫn:** Kiều Tuấn Dũng

## 3. Ngữ cảnh

An toàn thông tin là môn trang bị kỹ năng bảo vệ dữ liệu, nhận diện tấn công và hiểu mật mã, xác thực. Kiến thức thiên về tình huống và "ẩn" — sinh viên khó hình dung một cuộc tấn công chiếm quyền hay một cuộc lừa đảo phishing nếu chỉ đọc lý thuyết. Giảng viên cần mô phỏng trực quan tấn công/phòng thủ và các bài nhận thức để sinh viên biết cách ứng phó thực tế.

## 4. Phát biểu vấn đề

| Mã | Vấn đề |
|---|---|
| P1 | Sinh viên khó hình dung diễn biến một cuộc tấn công (SQL injection, brute-force, phishing) mà không thấy trực quan. |
| P2 | Nhận thức bảo mật (email lừa đảo, mật khẩu yếu, link độc) còn hạn chế vì thiếu bài tập tình huống sống động. |
| P3 | Kiến thức mã hóa/xác thực trừu tượng; sinh viên dễ nhầm mã hóa đối xứng/bất đối xứng, chữ ký số, vai trò của hash. |
| P4 | Giảng viên khó giao và chấm bài tập mô tả tấn công/cách phòng thủ nhất quán và hấp dẫn. |

## 5. Mục tiêu

- **O1.** Biến bài toán dạy–học An toàn thông tin thành sản phẩm Frontend có hành trình người dùng rõ ràng.
- **O2.** Thiết kế đầy đủ giao diện cho từng vai trò (tối thiểu 3 màn/vai trò — ngưỡng tối thiểu).
- **O3.** Thể hiện CRUD/trạng thái nghiệp vụ: chương, bài giảng, bài tập, tình huống, nộp bài, chấm điểm, tiến độ.
- **O4.** Dùng JavaScript/DOM mô phỏng tấn công/phòng thủ từng bước và bài tập nhận thức tương tác.
- **O5.** Dữ liệu qua mock API / LocalStorage / MockAPI kèm `db.json`.
- **O6.** (Tùy chọn) 3 ý tưởng AI mô phỏng ở Frontend: đánh giá độ mạnh mật khẩu, mô tả tấn công, gợi ý phòng thủ.
- **O7.** Làm việc nhóm bằng Trello/Jira/Notion và Git/GitHub theo nhánh + yêu cầu hợp nhất.

## 6. Vai trò người dùng

| Vai trò | Trách nhiệm chính |
|---|---|
| Khách | Xem giới thiệu khóa, xem mô phỏng tấn công mẫu, góp ý chủ đề cần bổ sung |
| Sinh viên | Học bài giảng bảo mật, xem mô phỏng tấn công/phòng thủ, làm bài nhận thức & bài tập, xem điểm & tiến độ, hỏi AI |
| Giảng viên | Dựng bài giảng và học liệu, xây tình huống mô phỏng, tạo bài tập, chấm & phản hồi |
| Quản trị viên | Quản lý tài khoản, chương trình học, bộ tình huống mẫu, cấu hình hệ thống, báo cáo |

## 7. Hành trình người dùng tổng quát

`Khám phá/đăng nhập` → `Thực hiện nghiệp vụ chính theo vai trò` → `Xem trạng thái/dữ liệu/phản hồi` → `(Tùy chọn) AI hỗ trợ` → `Chấp nhận/Sửa/Từ chối/Lưu` → `Vai trò vận hành duyệt/xử lý` → `Bảng điều khiển/báo cáo/hoàn tất`

## 8. Phạm vi

- Nguyên tắc bắt buộc: **"3 giao diện/vai trò" là ngưỡng tối thiểu**, không phải mục tiêu. Tiêu chí: **độ đầy đủ của nghiệp vụ > số lượng giao diện**.
- **Trong phạm vi:** 16 màn bắt buộc + 8 màn dùng chung; frontend thuần (HTML/CSS/JS); dữ liệu qua JSON Server / MockAPI / LocalStorage kèm `db.json`.
- **Ngoài phạm vi:** backend thật, thanh toán, video call, ứng dụng di động.

## 9. Bảng kiểm kê màn hình

Chi tiết đầy đủ tại [screen-list.md](screen-list.md): 16 màn bắt buộc (Khách 3, SV 5, GV 5, Admin 3) + 8 màn dùng chung, kèm CRUD/trạng thái và người phụ trách.

## 10. Chuẩn từng màn hình (Definition of Done)

Mỗi màn phải có: bản mô phỏng Figma/Canva; HTML ngữ nghĩa; CSS hoàn chỉnh + responsive; tương tác JavaScript; kiểm tra hợp lệ biểu mẫu; dữ liệu mock API/JSON; trạng thái rỗng + tải/lỗi; khả năng tiếp cận cơ bản; PR đã review merge `dev`; video OBS giảng giải; README/bảng kiểm kê cập nhật.

## 11. Quy tắc CRUD

C = Tạo, R = Đọc, U = Sửa, D = Xóa; với dữ liệu nghiệp vụ thay Xóa bằng **Hủy / Lưu trữ / Vô hiệu hóa / Đóng** khi phù hợp. Bắt buộc phủ trạng thái: đang tải, rỗng, thành công, lỗi, vô hiệu hóa, đang chờ, bị từ chối, hoàn thành, đã hủy/lưu trữ.

## 12. Ma trận thực thể & CRUD

| Thực thể | C | R | U | D/Lưu trữ | Ghi chú |
|---|---|---|---|---|---|
| users | ✓ | ✓ | ✓ | ✓/Vô hiệu hóa | Tài khoản SV/GV/Admin |
| courses | ✓ | ✓ | ✓ | ✓/Đóng | Khóa học An toàn thông tin |
| chapters | ✓ | ✓ | ✓ | ✓/Lưu trữ | Chương: mật mã, xác thực, tấn công, nhận thức |
| lessons | ✓ | ✓ | ✓ | ✓/Lưu trữ | Bài giảng trực quan từng chương |
| attackScenarios | ✓ | ✓ | ✓ | ✓/Vô hiệu hóa | Kịch bản tấn công/phòng thủ từng bước |
| awarenessQuestions | ✓ | ✓ | ✓ | ✓/Vô hiệu hóa | Câu hỏi nhận thức + đáp án |
| cryptoLabs | ✓ | ✓ | ✓ | ✓/Lưu trữ | Bài thực hành mã hóa/xác thực |
| submissions | ✓ | ✓ | ✓ | ✓/Lưu trữ | Bài nộp: Đang chờ/Đạt/Chưa đạt |
| passwordPolicies | ✓ | ✓ | ✓ | ✓/Lưu trữ | Chính sách/độ mạnh mật khẩu |
| aiTutorLogs | ✓ | ✓ | ✓ | ✓/Xóa | Nhật ký hỏi AI (nếu làm AI) |

## 13. Ba cách truyền đạt kiến thức trực quan (điểm nhấn)

1. **Mô phỏng tấn công/phòng thủ từng bước** — `student-attack-sim.html`: diễn hoạt theo bước, mũi tên, điều khiển tiến/lùi, hiện bước phòng thủ tương ứng.
2. **Bài nhận thức bảo mật dạng tình huống** — `student-security-awareness.html`: email/liên kết giả lập, SV chọn an toàn/nghi ngờ/nguy hiểm, hệ thống giải thích.
3. **Phòng thí nghiệm mã hóa & xác thực** — `student-crypto-auth.html`: mã hóa giả lập, đo độ mạnh mật khẩu bằng thanh trực quan.
4. **Flashcard + đố nhanh thuật ngữ** — `student-defense-guide.html`: ôn khái niệm CIA, đối xứng/bất đối xứng, chữ ký số kèm minigame.

## 14. Ý tưởng AI (tùy chọn, không bắt buộc)

| Mã | Ý tưởng | Mô phỏng |
|---|---|---|
| AI-1 | Đánh giá độ mạnh mật khẩu + gợi ý cải thiện | JSON thang điểm + JS theo quy tắc; LLM API tùy chọn |
| AI-2 | Phân tích tình huống lừa đảo + cách phòng thủ | JSON giả lập + JS theo quy tắc |
| AI-3 | Gợi ý biện pháp phòng thủ theo loại tấn công | JSON giả lập + JS theo quy tắc |

Nếu làm AI: tuân thủ luồng `Input → Validation → Processing → Result → Explanation → Accept/Edit/Reject → Save` và có trạng thái không đủ dữ liệu/không chắc chắn/lỗi.

## 15. Dữ liệu giả lập / API

- 10 entity: `users`, `courses`, `chapters`, `lessons`, `attackScenarios`, `awarenessQuestions`, `cryptoLabs`, `submissions`, `passwordPolicies`, `aiTutorLogs`.
- Triển khai: JSON Server / MockAPI / LocalStorage, kèm `db.json` (dùng mẫu `attackScenarios`, `awarenessQuestions`, `passwordPolicies` trong đề).

## 16. Kế hoạch triển khai

| Mốc | Nội dung | Sản phẩm |
|---|---|---|
| Mốc 1 — 23:59 06/12/2026 | Chốt đề tài, phân tích, bảng kiểm kê, thiết kế Figma/Canva | Repo + docs + Figma 24 màn |
| Mốc 2 | Màn dùng chung + Khách + SV cốt lõi (dashboard, attack-sim, awareness) | HTML/CSS/JS + mock data |
| Mốc 3 | SV crypto/defense + GV toàn bộ | Màn hoàn chỉnh + trạng thái |
| Mốc 4 | Admin + responsive + video OBS + bảo vệ | Sản phẩm hoàn thiện |

(Lịch chi tiết của các mốc sau cập nhật theo LMS.)

## 17. Quy trình Git & làm việc nhóm

- `main` ổn định, `dev` tích hợp; mỗi màn một nhánh `feature/<ten-man>` → PR → review chéo → merge `dev`.
- Quản lý công việc trên Trello/Notion: mỗi thẻ ghi rõ màn hình, người phụ trách, hạn.
- Video OBS giảng giải theo từng luồng end-to-end.

## 18. Tiêu chí đánh giá

- Mỗi sinh viên tự hoàn thành ≥1 luồng end-to-end và giảng giải được.
- Đủ trạng thái, validation, responsive, mock data, accessibility cơ bản.
- Sẵn sàng chỉnh sửa ngẫu nhiên 5–10 phút khi bảo vệ (thêm filter, đổi bảng thành card, thêm field + validation...).
