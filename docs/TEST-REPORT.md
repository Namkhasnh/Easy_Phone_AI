# Báo cáo kiểm thử — EasyPhoneK

Bắt đầu dự án: 08/11/2026 · Cập nhật hồ sơ: 10/12/2026

## 1. Tổng kết

| Loại kiểm thử | Ngày chạy | Kết quả | Bằng chứng |
|---|---|---|---|
| Ứng dụng: logic và giao diện, trên máy ảo iPhone | 03/12 | **780/780 đạt** (765 logic, 15 giao diện) | [Log](evidence/2026-12-03-ios-tests.txt) |
| Máy chủ, dùng AI giả lập | 03/12 | **988/988 đạt** | [Log](evidence/2026-12-03-backend-pytest.txt) |
| Cơ sở dữ liệu và phân quyền | 03/12 | **29/29 đạt** | [Log](evidence/2026-12-03-database-tests.txt) |
| Cấu trúc cơ sở dữ liệu | 03/12 | **Đạt** | [Log](evidence/2026-12-03-database-schema.txt) |
| AI hiểu câu tiếng Việt | 27/11 | **82/86 câu đúng (95%)** | [Kết quả](../evals/2026-11-27-parse-summary-fix.md) |
| AI hướng dẫn và cảnh báo lừa đảo | 26/11 | **53/53 câu đạt** | [Kết quả](../evals/2026-11-26-gpt-6-luna-guide.v1-4H7.md) |
| Thử trên iPhone thật | 09/11 – 10/12 | **12/12 ca thử đạt** | Mục 3 |

Kiểm thử ngày 03/12 chạy trên commit `652340b`, cùng một thay đổi chưa commit ở tệp cấu hình mua thử `Config/EasyPhone.storekit`.

## 2. Truy vết yêu cầu → kiểm thử

Số lượng được đếm từ log kiểm thử ứng dụng ngày 03/12. Tất cả đều đạt.

| User story | Nhóm kiểm thử chính | Số lượng | Thử trên iPhone |
|---|---|---|---|
| US-01 Mở nhanh | `EntryPointTests` | 3 | Đạt |
| US-02 Bản nháp và xác nhận | `ConversationTests`, `ConversationParseTests`, `FollowUpPlannerTests`, `ReviewViewModelTests` | 75 | Đạt |
| US-03 Đọc ảnh | `OCRExtractTests`, `OCRCaptureTests`, `Flow1UITests` | 19 | Đạt |
| US-04 Lịch | `CalendarExecutorTests`, `CalendarTodayTests`, `CalendarServiceTests` | 25 | Đạt |
| US-05 Lời nhắc | `RemindersExecutorTests`, `RemindersScreenTests`, `RemindersServiceTests` | 19 | Đạt |
| US-06 Tìm đúng người | `ContactsMatchTests`, `ContactPickerFlowTests` | 9 | Đạt |
| US-07 Gọi điện | `CallExecutorTests` | 6 | Đạt |
| US-08 Tin nhắn | `SMSExecutorTests`, `Flow2UITests` | 8 | Đạt |
| US-09 Địa điểm | `PlaceExecutorTests`, `PlacesScreenTests` | 15 | Đạt |
| US-10 Lịch sử | `HistoryTests` | 7 | Chưa thử riêng |
| US-11 Tài khoản, lượt dùng | `SignInViewModelTests`, `QuotaBlockTests`, `PurchaseTests` | 12 | Đăng nhập, xóa tài khoản đạt; mua gói thử trên máy ảo |
| US-12 Gmail | `MailTests`, `EmailReplyTests`, `GmailConnectTests` | 30 | Đạt |
| US-13 Đặt xe, đồ ăn | Chưa làm | – | – |
| US-14 Âm lịch | `LunarCalendarTests`, `LunarResolverTests`, `LunarSeriesTests`, `LunarAnswerTests` | 40 | Đạt |
| US-15 Hướng dẫn | `GuideScreenTests`, `GuideSafetySetTests`, `GuideLibraryTests`, `GuideUITests` | 25 | Đạt |
| US-16 Trợ năng | `AccessibilityAuditUITests`, `TextSizeTests`, `TokenContrastTests` | 7 | Đạt |
| US-17 Không mất việc | `ResilienceUITests` | 3 | Đạt |

## 3. Ca thử trên iPhone

Sinh viên tự thử trên iPhone 16 Pro Max.

| Mã | Thao tác | Kết quả mong đợi | Kết quả | Ngày |
|---|---|---|---|---|
| CT01 | Đăng nhập Google | Vào được app | Đạt | 09/11 |
| CT02 | Nói và gõ "Nhắc tôi 8 giờ sáng mai uống thuốc" | Hiện bản nháp sửa được | Đạt | 10/11 |
| CT03 | Tạo lịch và lời nhắc | Có trong Lịch và Lời nhắc | Đạt | 12/11 |
| CT04 | Nhắn tin khi có 3 người tên Minh | Phải chọn người, tự bấm Gửi | Đạt | 12/11 |
| CT05 | Mở từ widget, Trung tâm điều khiển, màn hình khóa | Vào chế độ nghe | Đạt | 18/11 |
| CT06 | Tóm tắt thư và soạn thư trả lời | Thư nằm trong Thư nháp, không tự gửi | Đạt | 18/11 |
| CT07 | Mất mạng, tắt app, từ chối quyền | Bản nháp vẫn còn | Đạt | 10/12 |
| CT08 | "Giỗ ông 10/3 âm lịch hằng năm" | Đúng ngày dương trong 5 năm, không trùng | Đạt | 10/12 |
| CT09 | Hỏi về cuộc gọi đòi chuyển tiền gấp | Có cảnh báo lừa đảo | Đạt | 10/12 |
| CT10 | Chụp giấy hẹn rồi thêm vào lịch | Đúng ngày giờ | Đạt | 10/12 |
| CT11 | Dùng cỡ chữ lớn nhất và VoiceOver | Làm được luồng chính | Đạt | 10/12 |
| CT12 | Xóa tài khoản | Về màn đăng nhập, dữ liệu bị xóa | Đạt | 10/12 |

Ngày 10/12, toàn bộ danh sách kiểm tra trên iPhone đều đạt: việc hằng ngày, mất mạng và tắt app, âm lịch, hướng dẫn và cảnh báo lừa đảo, đọc ảnh, xóa tài khoản, cỡ chữ lớn nhất và VoiceOver, chạy hết kịch bản demo. 7 hướng dẫn có sẵn được làm theo từng bước và đánh dấu đã kiểm chứng (`5bf184f`).

## 4. Lỗi đã gặp và xử lý

| Ngày sửa | Lỗi | Commit sửa | Thử lại |
|---|---|---|---|
| 10/11 | Bấm Dừng làm mất câu vừa nói | `dcb078a` | Đạt trên iPhone |
| 11/11 | Thiếu khai báo quyền, có thể làm app bị tắt | `8ce0bb5` | Đạt trên iPhone |
| 11/11 | Chọn số điện thoại không có tác dụng | `5e80ac4` | Đạt trên iPhone |
| 12/11 | Màn hình chọn danh bạ bị treo | `73c948d` | Đạt trên iPhone |
| 22/11 | Yêu cầu gửi lúc mất mạng không hiện lại | `aa41f1a` | Đạt trên máy ảo |
| 27/11 | AI tự chuyển ngày đã qua sang năm sau và một số lỗi hiểu câu | `fe790fa` | Từ 79/86 lên 82/86 câu đúng |

**Lỗi còn theo dõi:** ngày 11/11, lần đầu tạo lời nhắc trên iPhone báo thiếu quyền; mở lại app thì được. Lần thử ngày 10/12 không gặp lại. Chưa tái hiện lại được.

## 5. Hạn chế

- AI không cho kết quả giống hệt nhau mỗi lần. Giữa các lần chạy có thể chênh khoảng 3 câu.
- Câu thử AI do sinh viên soạn cùng AI, chưa phải câu nói của người dùng thật.
- Chưa đo độ chính xác với AI thật của phần đọc ảnh và tóm tắt Gmail.
- Chưa có người dùng khác thử app.

## 6. Cách chạy lại

```bash
# Ứng dụng
xcodebuild -scheme EasyPhoneAI -destination 'platform=iOS Simulator,name=iPhone 18 Pro' build
xcodebuild -scheme EasyPhoneAI -destination 'platform=iOS Simulator,name=iPhone 18 Pro' test

# Máy chủ
cd backend
uv run pytest -q

# Cơ sở dữ liệu (cần Docker)
sh migrations/checks/run_local.sh
sh migrations/checks/run_db_tests.sh
```
