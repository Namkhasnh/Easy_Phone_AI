# User story — EasyPhoneK

> Môn CSE3045, dự án cá nhân. Viết ngày **03/12/2026**.
> US-01 đến US-13 có từ bản yêu cầu đầu dự án và được cập nhật khi phạm vi thay đổi. US-14 đến US-17 tách ra hoặc bổ sung sau.
> Mức ưu tiên được xếp lại khi viết tài liệu này, dựa trên thứ tự đã làm.

**Vai người dùng** (giả định, chưa khảo sát, xem [BRAINSTORM.md](BRAINSTORM.md) mục 2):
**Người dùng** là người dùng iPhone nói tiếng Việt. **Người lớn tuổi** là người cần chữ to, ít bước và được hướng dẫn.

## 1. Danh sách và mức ưu tiên

Ưu tiên: **P1** bắt buộc · **P2** nên có · **P3** có thể có · **Sau** chưa làm trong đợt này.

| Mã | Là… | Tôi muốn… | Để… | Ưu tiên | Tình trạng |
|---|---|---|---|---|---|
| US-01 | Người dùng | mở trợ lý bằng một chạm hoặc một câu nói | không phải tìm trong menu | P2 | ✅ |
| US-02 | Người dùng | nói hoặc gõ một câu tiếng Việt và nhận bản nháp sửa được | kiểm tra trước khi máy làm | **P1** | ✅ |
| US-03 | Người dùng | chụp giấy hẹn và lấy thông tin chính | không phải gõ lại | P3 | 🟡 |
| US-04 | Người dùng | xem, tạo, sửa, xóa lịch | lịch luôn đúng | **P1** | ✅ |
| US-05 | Người dùng | tạo lời nhắc, báo xong, hoãn, sửa, xóa | không quên việc | **P1** | ✅ |
| US-06 | Người dùng | tìm đúng người theo tên hoặc tên gọi như "mẹ" | không gọi hay nhắn nhầm | **P1** | ✅ |
| US-07 | Người dùng | gọi điện bằng câu nói | không phải tìm danh bạ | **P1** | ✅ |
| US-08 | Người dùng | có sẵn tin nhắn đã soạn | chỉ cần bấm Gửi | **P1** | ✅ |
| US-09 | Người dùng | tìm đường và lưu Nhà, Công ty | dùng lại nhanh | P2 | ✅ |
| US-10 | Người dùng | xem việc nào xong, việc nào đang chờ | làm tiếp việc dở | P2 | 🟡 |
| US-11 | Người dùng | đăng nhập đơn giản và biết còn bao nhiêu lượt AI | không bất ngờ về chi phí | P2 | ✅ |
| US-12 | Người dùng | nghe tóm tắt thư mới và có thư nháp | xử lý email nhanh hơn | P2 | ✅ |
| US-13 | Người dùng | chuẩn bị đặt xe hoặc đồ ăn | không phải nhập lại | Sau | ⬜ |
| US-14 | Người dùng | đặt lịch giỗ, rằm theo âm lịch | không phải tự đổi ngày | P2 | 🟡 |
| US-15 | Người lớn tuổi | được chỉ từng bước dùng điện thoại và cảnh báo lừa đảo | tự làm được và an toàn hơn | P2 | 🟡 |
| US-16 | Người lớn tuổi | dùng app với chữ to, nút lớn hoặc trình đọc màn hình | không cần người khác giúp | **P1** | 🟡 |
| US-17 | Người dùng | không mất việc đang làm khi mất mạng hoặc tắt app | không phải làm lại từ đầu | **P1** | 🟡 |

✅ Luồng chính đã chạy được khi thử · 🟡 Đã lập trình và có kiểm thử tự động, **chưa kiểm tra đủ trên iPhone** · ⬜ Chưa làm.

## 2. Tiêu chí chấp nhận

### Quy tắc chung cho mọi story
- Mặc định, app chỉ làm sau khi người dùng xác nhận. Việc an toàn có thể xác nhận bằng giọng nói ("đồng ý"),
  hoặc tự chạy nếu người dùng **tự bật** chế độ "Làm luôn".
- Xóa luôn phải bấm, không xóa bằng giọng nói.
- Sửa nội dung sau khi xác nhận thì phải xác nhận lại.
- App chỉ báo "đã xong" khi kiểm tra được kết quả. Mở ứng dụng khác không được tính là đã xong.

### P1 — bắt buộc
| Mã | Tiêu chí | Kiểm thử liên quan |
|---|---|---|
| US-02 | Thấy và sửa được câu vừa nói · Thiếu thông tin thì hỏi **từng câu một** · Sửa được từng ô mà không làm lại từ đầu · Ngày không rõ thì hỏi lại | `ConversationTests`, `FollowUpPlannerTests`, `ReviewTests` |
| US-04 | Báo trùng lịch trước khi tạo · Tạo xong thì đọc lại từ Lịch để chắc chắn có · Thử lại không tạo trùng | `CalendarExecutorTests`, `CalendarTodayTests` |
| US-05 | Lời nhắc có giờ báo · Hoãn được 15 phút, 1 giờ hoặc sáng mai | `RemindersExecutorTests`, `RemindersScreenTests` |
| US-06 | Gõ không dấu vẫn tìm ra · Nhiều người trùng tên thì **phải cho chọn** · Danh bạ không gửi lên máy chủ | `ContactsMatchTests`, `ContactPickerFlowTests` |
| US-07 | Người có nhiều số thì cho chọn · Chỉ báo "đã chuyển sang gọi", không báo "đã gọi" | `CallExecutorTests`, `Flow2UITests` |
| US-08 | Sửa được tin nhắn · Người dùng tự bấm Gửi · Hủy gửi thì quay lại bản nháp | `SMSExecutorTests`, `Flow2UITests` |
| US-16 | Làm được bằng chữ và nút, không cần giọng nói · Cỡ chữ lớn nhất không bị cắt · Dùng được với VoiceOver | `AccessibilityAuditUITests`, `TextSizeTests` |
| US-17 | Mất mạng, tắt app hoặc từ chối quyền thì bản nháp vẫn còn | `ResilienceUITests` |

### P2, P3
| Mã | Tiêu chí | Kiểm thử liên quan |
|---|---|---|
| US-01 | Mở vào chế độ nghe từ màn hình chính, Siri, widget và Trung tâm điều khiển | `EntryPointTests` |
| US-03 | Đọc chữ từ một ảnh · Sửa được mọi ô · Tạo được lịch hoặc lời nhắc từ ảnh | `Flow1UITests`, `OCRExtractTests` |
| US-09 | Người dùng tự chọn địa điểm trong kết quả · Mở được ứng dụng bản đồ | `PlaceExecutorTests`, `PlacesScreenTests` |
| US-10 | Việc được chia nhóm theo tình trạng · Bấm vào thì mở lại đúng bước | `HistoryTests` |
| US-11 | Đăng nhập Google · Thấy số lượt còn lại · Hết lượt thì các việc không cần AI vẫn dùng được | `SignInViewModelTests`, `QuotaBlockTests`, `PurchaseTests` |
| US-12 | Mỗi ý tóm tắt gắn với một thư · Thư soạn được lưu vào Thư nháp, **không tự gửi** | `MailTests`, `EmailReplyTests` |
| US-14 | Hiện cả ngày âm và ngày dương · Giỗ hằng năm được tạo cho 5 năm, không trùng | `LunarCalendarTests`, `LunarSeriesTests` |
| US-15 | Hiện từng bước một · Câu hỏi về tiền luôn có cảnh báo lừa đảo · Che mã OTP, số tài khoản trước khi gửi AI | `GuideScreenTests`, `GuideSafetySetTests` |

US-13 chưa làm nên chưa có kiểm thử. Kết quả chạy kiểm thử sẽ có trong `TEST-REPORT.md`.

## 3. Luồng sử dụng chính

Ví dụ: *"Nhắc tôi 8 giờ sáng mai uống thuốc"*.

```mermaid
flowchart TD
    A[Nói hoặc gõ yêu cầu] --> B[App soạn bản nháp]
    B --> C{Đủ thông tin?}
    C -- Chưa --> D[Hỏi một câu] --> C
    C -- Đủ --> E[Người dùng xem lại, sửa nếu cần]
    E --> F{Xác nhận?}
    F -- Không --> G[Giữ bản nháp hoặc hủy]
    F -- Có --> H[App thực hiện]
    H --> I{Kiểm tra được kết quả?}
    I -- Có --> J[Báo đã xong]
    I -- Không, đã mở ứng dụng khác --> K[Báo đã chuyển, hỏi lại khi quay về]
    I -- Lỗi --> L[Báo lỗi, cho thử lại]
```

**Các tình huống khác:**
- **Trùng tên:** "Nhắn anh Minh tối nay em đến muộn" → app cho chọn đúng anh Minh → mở tin nhắn soạn sẵn → người dùng bấm Gửi.
- **Mất mạng:** yêu cầu được giữ lại → có mạng thì bấm "Thử lại".
- **Ngoài khả năng:** app báo "Chưa hỗ trợ", không làm một phần.
