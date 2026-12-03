# Thiết kế và cấu hình — EasyPhoneK

Bắt đầu dự án: 08/11/2026 · Cập nhật hồ sơ: 03/12/2026

## 1. Công nghệ và lý do chọn

| Phần | Công nghệ | Lý do |
|---|---|---|
| Ứng dụng iPhone | Swift 6, SwiftUI | Truy cập trực tiếp Lịch, Lời nhắc, Danh bạ của iPhone |
| Lưu trên máy | SwiftData | Giữ bản nháp khi mất mạng hoặc tắt app |
| Máy chủ | Python 3.12, FastAPI | Gọn, kiểm tra dữ liệu vào và ra rõ ràng |
| Cơ sở dữ liệu, đăng nhập | Supabase (PostgreSQL, đăng nhập Google) | Có gói miễn phí và phân quyền theo từng người dùng |
| AI | OpenAI API, trả kết quả theo cấu trúc cố định | App đọc được kết quả, không phải đoán từ văn bản tự do |
| Triển khai | Docker, Render | Gói miễn phí, tự triển khai từ Git |

## 2. Kiến trúc tổng thể

```mermaid
flowchart LR
    U[Người dùng] --> APP[Ứng dụng iPhone]
    APP --> IOS[Lịch, Lời nhắc, Danh bạ, Tin nhắn, Bản đồ]
    APP --> LOCAL[(Dữ liệu trên máy)]
    APP -->|HTTPS| API[Máy chủ FastAPI]
    APP -->|Đăng nhập| AUTH[Supabase Auth]
    API --> DB[(PostgreSQL)]
    API --> AI[OpenAI]
    API --> GM[Gmail]
```

**Nguyên tắc:** việc trên iPhone do ứng dụng làm; máy chủ chỉ xử lý AI, Gmail, tài khoản và lượt dùng. Khóa OpenAI chỉ nằm ở máy chủ.

### Các lớp của ứng dụng

```mermaid
flowchart TD
    V[View: hiển thị] --> VM[ViewModel: nhận thao tác]
    VM --> E[TaskEngine: quy tắc và trạng thái]
    E --> X[Executor: thực hiện từng loại việc]
    X --> S[Service: giao tiếp với iPhone hoặc máy chủ]
```

| Thành phần | Trách nhiệm | Vị trí |
|---|---|---|
| View, ViewModel | Giao diện từng màn hình | `EasyPhoneAI/Features/` |
| `TaskEngine` | Nơi duy nhất thay đổi trạng thái của một việc | `EasyPhoneAI/Core/Engine/` |
| `LocalIntent`, `LocalSchedule` | Hiểu câu đơn giản ngay trên máy | `EasyPhoneAI/Core/Engine/` |
| Executor | Tạo lịch, lời nhắc, cuộc gọi, tin nhắn… | `EasyPhoneAI/Core/Engine/` |
| Service | Mỗi dịch vụ có bản thật và bản giả để kiểm thử | `EasyPhoneAI/Core/Services/` |
| Router | Nhận và trả yêu cầu HTTP | `backend/app/routers/` |
| Service máy chủ | Quy tắc xử lý, gọi AI, tính lượt dùng | `backend/app/services/` |
| Repository | Đọc và ghi cơ sở dữ liệu | `backend/app/repositories/` |

## 3. Luồng xử lý một yêu cầu

```mermaid
sequenceDiagram
    actor U as Người dùng
    participant A as Ứng dụng
    participant M as Máy chủ
    participant O as OpenAI
    participant I as iPhone
    U->>A: Nói hoặc gõ yêu cầu
    alt Câu đơn giản
        A->>A: Tự hiểu trên máy
    else Câu phức tạp
        A->>M: Gửi câu yêu cầu
        M->>M: Kiểm tra đăng nhập và lượt dùng
        M->>O: Nhờ AI phân tích
        O-->>M: Kết quả có cấu trúc
        M-->>A: Bản nháp
    end
    A->>U: Hiện bản nháp, hỏi thêm nếu thiếu
    U->>A: Sửa và xác nhận
    A->>I: Thực hiện
    I-->>A: Kết quả
    A->>U: Báo đúng kết quả kiểm tra được
```

### Trạng thái của một việc (các trạng thái chính)

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> needsInfo: thiếu thông tin
    draft --> awaitingApproval: đủ thông tin
    needsInfo --> awaitingApproval: đã bổ sung
    awaitingApproval --> processing: xác nhận
    processing --> succeeded: kiểm tra được kết quả
    processing --> handedOff: đã mở ứng dụng khác
    processing --> failed: có lỗi
    processing --> unknown: bị ngắt giữa chừng
    failed --> awaitingApproval: thử lại
    unknown --> awaitingApproval: thử lại
    unknown --> succeeded: tìm thấy kết quả
    handedOff --> userMarkedDone: người dùng báo xong
    succeeded --> awaitingApproval: sửa tiếp
```

Việc chưa kết thúc có thể bị hủy (`cancelled`). Quy tắc đầy đủ nằm trong `EasyPhoneAI/Core/Engine/TaskStateMachine.swift`.

## 4. Thiết kế dữ liệu

### Trên máy chủ (PostgreSQL)

```mermaid
erDiagram
    profiles ||--o{ subscriptions : "có"
    profiles ||--o{ usage_events : "có"
    profiles ||--o{ gmail_accounts : "có"
    profiles ||--o{ gmail_draft_keys : "có"
    gmail_accounts ||--o{ gmail_draft_keys : "có"
    profiles {
        uuid id PK
        text locale
    }
    subscriptions {
        uuid id PK
        uuid user_id FK
        text product_id
        text status
        timestamptz expires_at
    }
    usage_events {
        bigint id PK
        uuid user_id FK
        text endpoint
        int units
        text idempotency_key
        numeric cost_usd
    }
    gmail_accounts {
        text id PK
        uuid user_id FK
        text email
        bytea refresh_token_enc
        text status
    }
    gmail_draft_keys {
        uuid user_id PK
        text idempotency_key PK
        text account_id FK
        text draft_id
    }
```

- Sơ đồ chỉ ghi các cột chính. Cấu trúc đầy đủ nằm trong `backend/migrations/`.
- Người dùng chỉ đọc được dữ liệu của mình. Riêng hai bảng Gmail, ứng dụng không đọc trực tiếp được.
- Xóa tài khoản thì dữ liệu liên quan bị xóa theo.

### Trên iPhone (SwiftData)

| Dữ liệu | Nội dung |
|---|---|
| `TaskDraft` | Một yêu cầu, gồm một hoặc nhiều bước và các ô thông tin |
| `SavedPlace` | Nơi đã lưu như Nhà, Công ty |
| `Nickname` | Tên gọi gắn với người trong danh bạ |
| `AppSettings` | Cài đặt của người dùng |

## 5. Thiết kế API

API dùng HTTPS và JSON, riêng ảnh và ghi âm gửi dạng tệp. Tất cả cần đăng nhập, trừ `/v1/health`.

| API | Chức năng | Lượt AI |
|---|---|---|
| `GET /v1/health` | Kiểm tra máy chủ | – |
| `GET /v1/me` · `DELETE /v1/me` | Xem tài khoản và lượt dùng · Xóa tài khoản | – |
| `POST /v1/parse` | Câu yêu cầu → bản nháp | 1 |
| `POST /v1/extract` | Chữ trong ảnh → thông tin | 1 |
| `POST /v1/ocr` | Ảnh → chữ, khi iPhone không đọc được | 1 |
| `POST /v1/transcribe` | Ghi âm → chữ, khi iPhone không nghe được | 0, có giới hạn mỗi giờ |
| `POST /v1/guide` | Câu hỏi → hướng dẫn từng bước | 1 |
| `GET`, `POST /v1/gmail/accounts` · `DELETE /v1/gmail/accounts/{id}` | Xem, kết nối · Ngắt kết nối Gmail | – |
| `POST /v1/gmail/summary` | Tóm tắt thư mới | 1, không có thư thì 0 |
| `POST /v1/gmail/drafts` | Lưu thư nháp | – |
| `POST /v1/billing/verify` | Kiểm tra gói Premium | – |

**Chống tính lượt hai lần:** mỗi yêu cầu AI có một khóa riêng (`Idempotency-Key`). Gửi lại cùng khóa chỉ tính một lần, lỗi thì hoàn lượt.

## 6. Thiết kế giao diện

```mermaid
flowchart LR
    DN[Đăng nhập] --> TC[Trang chính]
    TC --> HT[Nói hoặc gõ]
    HT --> XL[Xem lại và xác nhận]
    XL --> KQ[Kết quả]
    TC --> ANH[Chụp giấy tờ]
    ANH --> XL
    TC --> LS[Lịch sử]
    LS --> XL
    TC --> CD[Cài đặt]
    HT --> MH[Lịch, Lời nhắc, Thư, Hướng dẫn]
```

- Mỗi màn hình tập trung vào một việc, tối đa 2 nút chính.
- Trạng thái luôn có biểu tượng kèm chữ, không chỉ dùng màu.
- Chữ hiển thị nằm trong `Localizable.xcstrings`, không viết thẳng trong code.

## 7. Cấu hình và dịch vụ ngoài

| Dịch vụ | Dùng để | Cấu hình |
|---|---|---|
| Supabase | Đăng nhập, cơ sở dữ liệu | `SUPABASE_URL`, `DATABASE_URL` |
| OpenAI | Phân tích câu, hướng dẫn, tóm tắt | `OPENAI_API_KEY`, `MODEL_*` |
| Google | Đăng nhập, Gmail | `GMAIL_CLIENT_ID`, `GMAIL_TOKEN_KEY` |
| Render | Chạy máy chủ | `render.yaml`, `backend/Dockerfile` |
| StoreKit | Thử gói Premium, không thu tiền thật | `Config/EasyPhone.storekit` |

- **Ứng dụng:** chép `Config/Secrets.example.xcconfig` thành `Config/Secrets.xcconfig` rồi điền giá trị.
- **Máy chủ:** chép `backend/.env.example` thành `backend/.env` rồi điền giá trị.
- Tệp chứa khóa bí mật không được đưa lên Git. Tên mô hình AI, hạn mức và chi phí được đặt trong `backend/app/config.py`.

## 8. Triển khai

```mermaid
flowchart LR
    DEV[Máy Mac] -->|git push| GH[GitHub]
    GH --> CI[Kiểm thử máy chủ tự động]
    GH -->|nhánh demo_git| R[Render: máy chủ]
    DEV -->|Xcode| IP[iPhone]
    IP -->|HTTPS| R
```

## 9. Quy ước Git

| Nội dung | Quy ước |
|---|---|
| Nhánh | `demo_git` để phát triển, `main` để bàn giao; gộp bằng pull request |
| Commit | Mỗi commit một thay đổi có ý nghĩa |
| Thông điệp | `[giai đoạn] việc đã làm`, ví dụ `[1A] approval hash + tests` |
| Phiên bản nộp | Gắn tag để xác định đúng bản thuyết trình |
| Bảo mật | Không commit khóa bí mật, mật khẩu hoặc dữ liệu cá nhân |
