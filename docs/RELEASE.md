# Bàn giao và tự nghiệm thu — EasyPhoneK

Bắt đầu dự án: 08/11/2026 · Cập nhật hồ sơ: 03/12/2026

## 1. Phiên bản

| Nội dung | Giá trị |
|---|---|
| Tag bản nộp | `v1.0-cuoi-ky` (gắn khi chốt bản thuyết trình) |
| Commit đã chạy kiểm thử | `652340b` |
| Ứng dụng | iPhone, iOS 18 trở lên |
| Máy chủ | Python 3.12, chạy trên Render |

Thay đổi trong bản nộp so với commit đã kiểm thử sẽ được ghi lại ở đây khi gắn tag.

## 2. Cách chạy

### Cách 1: Dữ liệu mẫu (không cần tài khoản)
Cần máy Mac có Xcode và máy ảo iPhone 18 Pro. Lần build đầu cần mạng để tải thư viện.

```bash
xcodebuild -scheme EasyPhoneAI -destination 'platform=iOS Simulator,name=iPhone 18 Pro' -derivedDataPath build/dd build
xcrun simctl boot "iPhone 18 Pro"
open -a Simulator
xcrun simctl install booted build/dd/Build/Products/Debug-iphonesimulator/EasyPhoneAI.app
xcrun simctl launch booted vn.namkhanh.easyphone -uiTestScenario uiTest
```

### Cách 2: Chạy đầy đủ
1. Chép `Config/Secrets.example.xcconfig` thành `Config/Secrets.xcconfig` và điền Supabase.
2. Chép `backend/.env.example` thành `backend/.env` và điền các khóa.
3. Tạo bảng bằng các tệp `.sql` trong `backend/migrations/`, theo thứ tự số.
4. Chạy máy chủ: `cd backend && uv sync && uv run uvicorn app.main:app`
5. Mở `EasyPhoneAI.xcodeproj` bằng Xcode, chọn thiết bị và bấm Run.

Cài trên iPhone bằng tài khoản Apple miễn phí thì phải cài lại sau 7 ngày.

## 3. Dữ liệu thử

Dữ liệu mẫu có sẵn một liên hệ giả "Nguyễn Văn Minh". Không dùng dữ liệu cá nhân thật.

| Gõ câu | Kết quả mong đợi |
|---|---|
| Nhắc tôi 8 giờ sáng mai uống thuốc | Bản nháp lời nhắc |
| Gọi cho anh Minh | Tìm thấy Minh, chờ xác nhận |
| Nhắn anh Minh là chiều nay em đến muộn | Tin nhắn soạn sẵn. Máy ảo không gửi được SMS nên app báo không thành công |
| Làm sao kết nối wifi | Hướng dẫn từng bước |

## 4. Tính năng

| Tình trạng | Tính năng |
|---|---|
| **Đạt**, đã thử trên iPhone | Mở nhanh, bản nháp và xác nhận, lịch, lời nhắc, danh bạ, gọi điện, tin nhắn, địa điểm, đăng nhập, Gmail |
| **Đạt trên máy ảo** | Gói Premium thử nghiệm |
| **Đạt kiểm thử tự động**, chưa thử đủ trên iPhone | Đọc ảnh, lịch sử, âm lịch, hướng dẫn từng bước, trợ năng, giữ bản nháp khi mất mạng, xóa tài khoản |
| **Chưa làm** | Đặt xe, đặt đồ ăn |

## 5. Biên bản tự nghiệm thu

Tiêu chí lấy từ [PROJECT.md](PROJECT.md) mục 9. Bằng chứng nằm trong [TEST-REPORT.md](TEST-REPORT.md).

| Mã | Tiêu chí | Kết luận | Ghi chú |
|---|---|---|---|
| NT01 | Tạo được lịch và lời nhắc | **Đạt** | iPhone, 12/11 |
| NT02 | Trùng tên thì phải chọn, người dùng tự gửi tin | **Đạt** | iPhone, 12/11 |
| NT03 | Không thay đổi khi chưa được xác nhận hoặc cho phép | **Đạt một phần** | Kiểm thử tự động đạt |
| NT04 | Thử lại không tạo trùng | **Đạt một phần** | Kiểm thử tự động đạt |
| NT05 | Không mất bản nháp | **Đạt một phần** | Máy ảo đạt, chưa thử trên iPhone |
| NT06 | Không báo "đã xong" khi chỉ mở ứng dụng khác | **Đạt một phần** | Máy ảo đạt |
| NT07 | Hết lượt AI thì bị chặn | **Đạt** | Máy ảo, 22/11 |
| NT08 | Cỡ chữ lớn nhất và VoiceOver | **Đạt một phần** | Kiểm tra cỡ chữ tự động đạt, chưa thử VoiceOver |
| NT09 | Thư soạn chỉ nằm trong Thư nháp | **Đạt** | iPhone, 18/11 |
| NT10 | Ngày giỗ đúng và không trùng | **Đạt một phần** | Kiểm thử tự động đạt |
| NT11 | Câu hỏi về tiền có cảnh báo lừa đảo | **Đạt một phần** | Bộ câu thử đạt, chưa thử trên iPhone |
| NT12 | Chạy hết kịch bản demo | **Chưa đạt** | Chưa thực hiện |

**Tổng: 4 đạt, 7 đạt một phần, 1 chưa đạt.** Người nghiệm thu: sinh viên thực hiện.

## 6. Tồn đọng

- Thử trên iPhone các mục "đạt một phần" và chạy hết kịch bản demo.
- Lần đầu tạo lời nhắc có thể báo thiếu quyền. Mở lại app thì dùng được; chưa tái hiện lại được.
- AI có thể hiểu sai một số câu, nên luôn cần xem lại bản nháp.
- Chưa có người dùng khác thử app.

## 7. Vận hành

| Việc | Cách làm |
|---|---|
| Kiểm tra máy chủ | Mở địa chỉ máy chủ kèm `/v1/health`, thấy `"status":"ok"` |
| Cập nhật máy chủ | Push lên nhánh `demo_git`, Render tự triển khai |
| Đổi hạn mức, mô hình AI | Sửa biến môi trường theo `backend/app/config.py` |
| Khóa bị lộ | Thu hồi, tạo khóa mới, cập nhật trên Render |
