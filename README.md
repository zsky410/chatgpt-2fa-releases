# ChatGPT · Đổi 2FA — Windows

[**Tải phiên bản mới nhất**](https://github.com/zsky410/chatgpt-2fa-releases/releases/latest)

1. Tải file có đuôi **-portable.zip** trong Assets.
2. Giải nén toàn bộ vào một thư mục của bạn.
3. Mở **Tool.exe** ở thư mục gốc; giữ nguyên thư mục `versions` và các tệp đi kèm.

Không cần cài Python hoặc kích hoạt license. Có nhập một/nhiều tài khoản, file,
bảng trạng thái trực tiếp, Log Console và xuất `Email|Pass|TOTP_mới`.
Cột TOTP mới trong file nhập để trống; tool nhận khóa mới do OpenAI cấp.
Mật khẩu tài khoản được giữ nguyên.

## Cập nhật

Bấm **Cập nhật** trong tool. Khi có bản mới, xác nhận để tải và mở lại.
Hãy xuất kết quả cần giữ trước khi cập nhật; danh sách trong bộ nhớ sẽ đóng.
Tool kiểm tra chữ ký gói, thử runtime mới và giữ bản trước nếu chuyển phiên bản lỗi.
Checkpoint nằm tại `%LOCALAPPDATA%\ChatGPT2FA`, được giữ qua các lần cập nhật.

File **-update.zip** và **update.json** dành cho bộ cập nhật trong tool.
Các gói có SHA256 và chữ ký Ed25519 của nhà phát hành. Đây không phải chữ ký
Authenticode bằng chứng chỉ Windows; exe hiện chưa có chứng chỉ code signing.

## Kiểm chứng

Bản x64 hướng tới Windows 10/11. Build và kiểm tra thực hiện dưới Wine trên Arch;
chưa xác minh trực tiếp trên Windows native. Không yêu cầu tắt phần mềm bảo vệ.
Các kiểm tra phát triển dùng dữ liệu giả và không đổi MFA tài khoản thật.

Repository này chỉ dùng phát hành binary và hướng dẫn. Giấy phép các thành phần
được giữ trong `LICENSES` bên trong gói portable.
