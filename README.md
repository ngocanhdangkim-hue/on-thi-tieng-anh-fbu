# Ôn thi tiếng Anh FBU

Web ôn thi tiếng Anh FBU (Institute of Foreign Languages): Unit 1–8, Revision 1–2, audio nghe thật, flashcard, thi thử, sổ câu sai.

**Địa chỉ web:** https://ngocanhdangkim-hue.github.io/on-thi-tieng-anh-fbu/

## Quản lý thành viên

1. Mở web, chọn tab **Đăng nhập Admin**.
2. Lần đầu: nhập Gmail quản trị, mật khẩu (ít nhất 8 ký tự) và **mã truy cập GitHub**, rồi bấm **Tạo tài khoản quản trị**.
3. Trong **Quản lý thành viên**: dán Gmail của bạn bè (mỗi dòng một địa chỉ) để cấp quyền, bấm **Xóa quyền** để thu hồi.
4. Bạn bè mở web, nhập Gmail ở tab **Thành viên** là vào học. Gmail chưa được cấp quyền sẽ bị chặn.

### Tạo mã truy cập GitHub (một lần)

1. Vào https://github.com/settings/personal-access-tokens/new
2. **Token name:** `fbu-admin`. **Expiration:** chọn thời hạn (ví dụ 1 năm).
3. **Repository access:** *Only select repositories* → chọn `on-thi-tieng-anh-fbu`.
4. **Permissions → Repository permissions → Contents:** *Read and write*.
5. Bấm **Generate token**, sao chép mã (bắt đầu bằng `github_pat_`) và dán vào web.

Mã chỉ lưu trong trình duyệt của máy bạn dán. Dùng máy khác để quản lý thì dán lại mã ở mục **Kết nối GitHub trên thiết bị này**. Không gửi mã này cho ai.

## Cách hoạt động

- Danh sách Gmail nằm trong tệp `members.json` của kho này: Gmail được băm để kiểm tra quyền, và được mã hóa bằng mật khẩu quản trị nên người ngoài không đọc được địa chỉ.
- Tiến độ học (câu đã làm, câu sai) lưu trong trình duyệt của từng người.
- Lớp đăng nhập giúp chỉ người được mời mới dùng giao diện. Nội dung bài học vẫn là tệp tĩnh công khai, nên đừng đưa thông tin bí mật vào web.

## Cấu trúc

- `index.html`: toàn bộ ứng dụng.
- `audio/`: file nghe từng Unit/Revision, mỗi phần một file.
- `pics/`: tranh phần Picture description.
- `members.json`: tạo tự động khi thiết lập quản trị viên.
