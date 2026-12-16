# ChatGPT · Quản lý tài khoản — Windows

[**Tải phiên bản mới nhất**](https://github.com/zsky410/chatgpt-2fa-releases/releases/latest)

1. Tải file có đuôi **-portable.zip** trong Assets.
2. Giải nén toàn bộ vào một thư mục của bạn.
3. Mở **Tool.exe** ở thư mục gốc; giữ nguyên thư mục `versions` và các tệp đi kèm.

Không cần cài Python hoặc kích hoạt license. Có nhập một/nhiều tài khoản, file,
bảng trạng thái trực tiếp và Log Console.

## Thay đổi 1.2.1

- Nhận thêm `Email---Pass---TOTP` qua ô dán, file và CLI; giữ nguyên mật khẩu.
  File xuất mặc định vẫn dùng `Email|Pass|TOTP`.
- Xử lý bước chọn workspace Business sau mật khẩu/TOTP và giữ đúng workspace
  khi đọc gói/usage, kể cả khi workspace Free là mặc định.
- Chọn Business khi có đúng một lựa chọn Business, hoặc chọn workspace duy nhất
  do OpenAI cung cấp. Nhiều lựa chọn chưa rõ báo `workspace_selection_required`;
  SSO/CAPTCHA vẫn cần xác minh theo yêu cầu.

## Chức năng từ 1.2.0

- Kiểm tra gói, hạn gói, usage còn và lượt reset.
- Đổi 2FA và xác minh khóa mới; giữ nguyên mật khẩu tài khoản.
- Đăng xuất các thiết bị; cột Đăng xuất hiển thị **Hoàn tất** khi yêu cầu thành công.
- Nhập đúng ba cột `Email|Pass|TOTP`. Khóa mới thay vị trí khóa cũ sau khi xác minh;
  không thêm cột TOTP mới vào file nhập.
- Một nút **Xuất kết quả** mở form chọn **TXT / CSV** và các trường cần xuất.
  Mặc định **Email, Pass, 2FA**; chọn thêm **Gói, Hạn gói, Usage còn, Reset,
  Trạng thái**. Có xem trước, xuất toàn bộ danh sách gồm cả tài khoản lỗi.
- Với lượt đổi chưa xác nhận, cột 2FA trong file xuất để trống. Tài khoản Free
  không bị đánh dấu thiếu dữ liệu do không có hạn thuê bao/quota trả phí.

TXT mặc định có thể nhập lại vào tool. CSV có tiêu đề và UTF-8 BOM; các file chọn
thêm trường dùng làm báo cáo. Pass/2FA xuất dạng văn bản theo trường đã chọn.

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
