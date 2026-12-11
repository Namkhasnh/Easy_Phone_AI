# EasyPhoneK

Trợ lý trên iPhone giúp làm việc hằng ngày bằng một câu tiếng Việt. App soạn sẵn việc cần làm, người dùng kiểm tra rồi xác nhận.

Dự án cá nhân môn **CSE3045 – Học theo dự án Khoa học và Kỹ thuật**, Trường Đại học Việt Nhật. Bắt đầu: 08/11/2026.

<img src="docs/evidence/man-hinh-chinh.png" alt="Màn hình chính của EasyPhoneK" width="260">

**Demo:** trình bày trực tiếp trong buổi thuyết trình. Cách tự chạy: xem mục [Chạy thử](#chạy-thử).

## Bài toán

Siri tiếng Việt chưa đáp ứng tốt nhiều việc hằng ngày. EasyPhoneK cho phép nói hoặc gõ tự nhiên, ví dụ *"Nhắc tôi 8 giờ sáng mai uống thuốc"*, và luôn để người dùng kiểm soát việc được thực hiện.

## Chức năng

- Tạo lịch và lời nhắc, có hỗ trợ âm lịch và ngày giỗ
- Gọi điện, soạn tin nhắn, chỉ đường
- Tóm tắt Gmail và lưu thư nháp, không tự gửi
- Đọc thông tin từ ảnh giấy tờ
- Hướng dẫn dùng điện thoại từng bước, có cảnh báo lừa đảo
- Chữ lớn, nút lớn và hỗ trợ VoiceOver

Tình trạng từng chức năng: [docs/RELEASE.md](docs/RELEASE.md).

## Công nghệ

| Phần | Công nghệ |
|---|---|
| Ứng dụng | Swift 6, SwiftUI, SwiftData, iOS 18 trở lên |
| Máy chủ | Python 3.12, FastAPI, Docker, Render |
| Dữ liệu, đăng nhập | Supabase (PostgreSQL, đăng nhập Google) |
| AI | OpenAI API |

## Chạy thử

Cần máy Mac có Xcode và máy ảo iPhone 18 Pro. Cách này dùng dữ liệu mẫu, không cần tài khoản.

```bash
git clone https://github.com/Namkhasnh/Easy_Phone_AI.git
cd Easy_Phone_AI
xcodebuild -scheme EasyPhoneAI -destination 'platform=iOS Simulator,name=iPhone 18 Pro' -derivedDataPath build/dd build
xcrun simctl boot "iPhone 18 Pro"
open -a Simulator
xcrun simctl install booted build/dd/Build/Products/Debug-iphonesimulator/EasyPhoneAI.app
xcrun simctl launch booted vn.namkhanh.easyphone -uiTestScenario uiTest
```

Cách chạy đầy đủ với máy chủ và câu thử mẫu: [docs/RELEASE.md](docs/RELEASE.md).

## Hồ sơ dự án

| Hồ sơ | Nội dung |
|---|---|
| [BRAINSTORM](docs/BRAINSTORM.md) | Ý tưởng và lý do chọn đề tài |
| [USER-STORIES](docs/USER-STORIES.md) | User story, tiêu chí chấp nhận, luồng chính |
| [PROJECT](docs/PROJECT.md) | Mục tiêu, phạm vi, yêu cầu |
| [DESIGN](docs/DESIGN.md) | Kiến trúc, dữ liệu, API, giao diện, cấu hình |
| [PLAN](docs/PLAN.md) | Kế hoạch 4 tuần, tiến độ, thay đổi |
| [RISKS](docs/RISKS.md) | Rủi ro và tiêu chí chất lượng |
| [TEST-REPORT](docs/TEST-REPORT.md) | Kiểm thử, lỗi và cách sửa |
| [RELEASE](docs/RELEASE.md) | Bàn giao và tự nghiệm thu |

## Cấu trúc repo

| Thư mục | Nội dung |
|---|---|
| `EasyPhoneAI/` | Mã nguồn ứng dụng |
| `Widgets/`, `Shared/` | Widget và phần dùng chung với ứng dụng |
| `EasyPhoneTests/`, `EasyPhoneUITests/` | Kiểm thử ứng dụng |
| `backend/` | Máy chủ, cơ sở dữ liệu và kiểm thử |
| `Config/` | Cấu hình, không chứa khóa bí mật |
| `evals/` | Kết quả đo độ chính xác của AI |
| `tools/` | Công cụ hỗ trợ phát triển |
| `docs/` | Hồ sơ dự án và bằng chứng kiểm thử |

## Phần tự làm và công cụ hỗ trợ

- **Sinh viên:** ý tưởng, quyết định tính năng và thứ tự ưu tiên, thiết lập dịch vụ, thử trên iPhone, phản hồi và duyệt thay đổi.
- **AI (Claude Code):** viết phần lớn mã nguồn và kiểm thử, soạn hồ sơ theo yêu cầu của sinh viên.
- **Video nhân vật Khoai:** tạo bằng công cụ AI.
- **Thư viện chính:** Supabase Swift, FastAPI, Pydantic, asyncpg, PyJWT, OpenAI Python.
