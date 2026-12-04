# Khải Sport AI Manager

AI management and automation projects for Khai Sport.

Kho mã tập trung các công cụ AI và tự động hóa phục vụ hoạt động kinh doanh của **Khải Sport** – cửa hàng dụng cụ thể thao (bóng chuyền, bóng đá, bóng rổ…) bán qua TikTok Shop, Shopee, Facebook và Zalo.

## Mục tiêu

- Tự động hóa các việc lặp lại: đăng bài, chăm sóc khách, làm video bán hàng.
- Gom các công cụ đang làm rời rạc về một nơi, dùng chung cấu hình và thư viện.
- Dễ bảo trì, dễ mở rộng sang nền tảng mới.

## Các module

| Thư mục | Chức năng |
| --- | --- |
| [`facebook-manager`](facebook-manager/) | Quản lý, hẹn giờ đăng bài Facebook (trang cá nhân và Fanpage) |
| [`zalo-manager`](zalo-manager/) | Trợ lý trả lời và chăm sóc khách hàng qua Zalo PC |
| [`tiktok-affiliate`](tiktok-affiliate/) | Hỗ trợ TikTok Shop và tiếp thị liên kết (affiliate) |
| [`video-maker`](video-maker/) | Sản xuất video bán hàng tự động |
| [`capcut-mcp`](capcut-mcp/) | Kết nối AI với CapCut để dựng và chỉnh video |
| [`github-skills`](github-skills/) | Kỹ năng và quy trình làm việc với GitHub cho trợ lý AI |
| [`shared`](shared/) | Thư viện, cấu hình mẫu và tiện ích dùng chung |
| [`docs`](docs/) | Tài liệu hướng dẫn, kiến trúc và quy trình |

## Trạng thái

Dự án đang ở giai đoạn khởi tạo cấu trúc. Mã nguồn sẽ được bổ sung dần cho từng module.

## Bảo mật

Đây là kho **công khai**. Tuyệt đối không đưa lên:

- Token, mật khẩu, khóa API, cookie đăng nhập, file `.env`.
- Dữ liệu khách hàng (tên, số điện thoại, địa chỉ, đơn hàng).
- Ảnh chụp màn hình có chứa thông tin cá nhân.

Cấu hình bí mật lưu ở máy cục bộ; trong kho chỉ để file mẫu như `.env.example` với giá trị trống.
