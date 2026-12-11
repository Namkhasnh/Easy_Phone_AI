# Kế hoạch và theo dõi — EasyPhoneK

Bắt đầu dự án: 08/11/2026 · Cập nhật hồ sơ: 10/12/2026

**Thời gian:** 4 tuần, từ 08/11 đến 05/12/2026. **Ngày thi:** chưa có lịch.

## 1. Phân rã công việc (WBS) và ước lượng

Kế hoạch ngày 08/11 chia dự án thành 10 giai đoạn. Quy mô được ước lượng bằng **số đầu việc**, gồm cả việc kiểm tra cuối mỗi giai đoạn.

| Mã | Giai đoạn | Đầu việc | Phụ thuộc | Hoàn thành khi |
|---|---|---|---|---|
| 0 | Khung dự án: ứng dụng, máy chủ, đăng nhập | 20 | – | Đăng nhập Google được trên iPhone |
| 1A | Lõi xử lý: bản nháp, trạng thái, màn hình xác nhận | 15 | 0 | Kiểm thử mọi chuyển trạng thái đạt |
| 1B | Nhập bằng giọng nói và chữ, kết nối AI | 16 | 1A | Câu tiếng Việt thành bản nháp |
| 1C | Lịch, lời nhắc, danh bạ, gọi, nhắn tin, địa điểm | 19 | 1B | Luồng chính chạy trên iPhone |
| 1D | Đọc thông tin từ ảnh | 12 | 1C | Tạo được lịch từ ảnh |
| 1E | Mở nhanh: Siri, widget, Trung tâm điều khiển | 6 | 1D | Mở được vào chế độ nghe |
| 1F | Gói dịch vụ và lượt dùng AI | 10 | 1E | Hết lượt thì bị chặn |
| 1G | Chuẩn bị demo: trợ năng, độ tin cậy, xóa tài khoản | 12 | 1F | Chạy hết kịch bản demo |
| 2 | Gmail | 5 | 1G | Tóm tắt thư và lưu thư nháp |
| 3 | Chuẩn bị đặt xe, đồ ăn | 3 | 2 | Mở được dịch vụ với thông tin sẵn |
| | **Tổng** | **118** | | |

## 2. Lịch 4 tuần

Kế hoạch ban đầu xếp theo thứ tự giai đoạn. Tuần 1–3 bên dưới được tổng hợp ngày 03/12 từ lịch sử Git; tuần 4 là kế hoạch.

| Tuần | Công việc và mục tiêu | Đầu ra | Kết quả thực tế và điều chỉnh |
|---|---|---|---|
| **1** (08–14/11) | 0, 1A, 1B, 1C; bắt đầu 1D | App nhận câu tiếng Việt và làm được việc trên iPhone | Xong 0, 1A, 1B, 1C; đã thử trên iPhone |
| **2** (15–21/11) | 1D, Gmail, 1E, 1F, 1G | Gmail, mở nhanh, gói dịch vụ, máy chủ trực tuyến | Dừng 1D để ưu tiên Gmail; thêm nói chuyện rảnh tay |
| **3** (22–28/11) | Hoàn thiện 1F, 1G; âm lịch; hướng dẫn từng bước | Các tính năng khác biệt với Siri | Đã lập trình và có kiểm thử tự động; **chưa kiểm tra đủ trên iPhone** |
| **4** (29/11–05/12) | Hồ sơ, kiểm thử, sửa lỗi, nghiệm thu, báo cáo | Phiên bản và hồ sơ để nộp | Hồ sơ và bản báo cáo đầu tiên xong 03/12; thử trên iPhone xong 10/12, **trễ 6 ngày** so với kế hoạch |
| **Ngày thi** | Nộp toàn bộ dự án, thuyết trình, demo | Repo, báo cáo, slide | Chưa có lịch |

## 3. Công việc còn lại của tuần 4

| Việc | Ước lượng | Phụ thuộc | Hạn dự kiến | Tình trạng |
|---|---|---|---|---|
| Hồ sơ ý tưởng, user story, yêu cầu, thiết kế, kế hoạch | 1 ngày | – | 03/12 | Đã viết |
| Hồ sơ rủi ro | 1 buổi | Kế hoạch | 04/12 | Đã viết 03/12 |
| Kiểm tra app trên iPhone, sửa lỗi | 1 buổi | – | 04/12 | Xong 10/12, đạt hết, không phải sửa lỗi |
| Báo cáo kiểm thử | 1 buổi | Kiểm tra iPhone | 04/12 | Đã viết 03/12, chờ bổ sung kết quả iPhone |
| Nghiệm thu, README, video demo | 1 buổi | Báo cáo kiểm thử | 05/12 | Đã viết nghiệm thu và README, còn video |
| Báo cáo 20–30 trang, slide | 1 ngày | Các hồ sơ trên | 05/12 | Bản Word đầu tiên 03/12, đang chỉnh bố cục; slide chưa làm |
| Gộp vào `main`, gắn tag bản nộp | 1 giờ | Tất cả | 05/12 | Chưa làm |

Từ sau 05/12 đến ngày thi: diễn tập, cài lại app trên iPhone.

## 4. Mốc Git

| Ngày | Mục tiêu | Commit | Kiểm chứng | Quyết định tiếp theo |
|---|---|---|---|---|
| 09/11 | Đăng nhập Google trên iPhone | `7c3470f` | Đạt | Làm lõi xử lý |
| 10/11 | Lõi xử lý và trạng thái | `cfcac19` | Đạt | Kết nối AI |
| 10/11 | Câu tiếng Việt thành bản nháp | `94d120e` | Đạt | Làm việc thật trên iPhone |
| 11/11 | Tạo, sửa, xóa lịch | `2905376` | Đạt | Danh bạ, tin nhắn |
| 11/11 | Soạn tin nhắn | `32b1c3b` | Đạt | Đọc ảnh |
| 18/11 | Lưu thư nháp vào Gmail | `488ecca` | Đạt | Mở nhanh, gói dịch vụ |
| 18/11 | Gói Premium thử nghiệm | `abff37d` | Đạt ngày 22/11 | Đưa máy chủ lên mạng |
| 19/11 | Máy chủ trực tuyến | `d736afb` | Đạt | Hoàn thiện trải nghiệm |
| 23/11 | Âm lịch | `62fe3d9` | Kiểm thử tự động đạt, chưa kiểm tra trên iPhone | Hướng dẫn từng bước |
| 24/11 | Bộ hướng dẫn có sẵn | `fe1ef75` | Kiểm thử tự động đạt, chưa kiểm tra trên iPhone | Đánh giá tổng thể |
| 27/11 | Sửa lỗi sau khi đánh giá AI | `fe790fa` | Đạt 82/86 câu thử | Nghiệm thu trên iPhone |
| 10/12 | Thử toàn bộ trên iPhone | `5bf184f` | Đạt toàn bộ danh sách kiểm tra | Hoàn thiện báo cáo, gắn tag |

## 5. Thay đổi so với kế hoạch

| Ngày | Thay đổi | Lý do | Ảnh hưởng |
|---|---|---|---|
| 11/11 | Đưa tài liệu làm việc với AI ra khỏi Git | Không muốn công khai | Lịch sử Git được ghi lại một lần; code, ngày và thứ tự commit code giữ nguyên |
| 17/11 | Tạm dừng đọc ảnh, làm Gmail trước | Tập trung vào việc hằng ngày | Gmail vào phạm vi chính |
| 18/11 | Thêm nói chuyện rảnh tay | Dùng được khi không tiện chạm màn hình | Thêm việc ở tuần 2 |
| 18/11 | Hiểu câu đơn giản ngay trên máy | Nhanh hơn, đỡ tốn lượt AI | Giảm phụ thuộc vào máy chủ |
| 19/11 | Đổi máy chủ từ Google Cloud sang Render | Google Cloud không nhận thẻ thanh toán | Không phát sinh chi phí |
| 22/11 | Thêm âm lịch, hướng dẫn từng bước và cảnh báo lừa đảo | Sản phẩm còn giống Siri | Bỏ đặt xe, đồ ăn khỏi đợt này |
| 27/11 | Giữ đọc ảnh ở mức đơn giản | Nói bằng giọng nhanh hơn | Bỏ phần AI phân tích ảnh trực tiếp |
| 10/12 | Giảm giới hạn chi phí AI từ 5 xuống 1 USD mỗi tháng | Chi phí thực tế thấp hơn nhiều | Máy chủ dừng gọi AI sớm hơn khi vượt giới hạn |

## 6. Cách theo dõi

- **Tiến độ:** mỗi giai đoạn có danh sách đầu việc và điều kiện hoàn thành. Chỉ đánh dấu xong sau khi kiểm tra.
- **Thay đổi:** ghi lại ngày, lý do và ảnh hưởng trước khi làm.
- **Chất lượng:** chạy kiểm thử tự động; tính năng dùng phần cứng phải thử trên iPhone thật.
- **Phản hồi:** tự dùng app trên iPhone, ghi lỗi và sửa.
- **Phiên bản:** quản lý bằng Git theo quy ước trong [DESIGN.md](DESIGN.md).
