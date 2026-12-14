---
title: Hỗ trợ DriveAtlas
permalink: /vi/
lang: vi
---

# Hỗ trợ DriveAtlas

[Chính sách quyền riêng tư](https://thienanblog.github.io/driveatlas/vi/privacy/) · [English](https://thienanblog.github.io/driveatlas/)

DriveAtlas lập danh mục cho các ổ cứng ngoài để bạn tìm tệp mà không cần cắm ổ, và kết nối các ổ mạng của bạn.

Có câu hỏi, gặp trục trặc hay muốn góp ý: [anvutech@gmail.com](mailto:anvutech@gmail.com). Vui lòng cho biết bạn đang dùng phiên bản macOS nào. Đừng bao giờ gửi mật khẩu.

## Thêm ổ đĩa như thế nào?

Cắm ổ vào. Ổ sẽ hiện trong DriveAtlas ở mục “Đã kết nối, chưa có trong danh mục”. Chọn ổ đó rồi bấm “Cho phép truy cập và quét…”. Một cửa sổ mở ra với ổ đĩa đã được chọn sẵn: hãy bấm “Cho phép truy cập” mà không chọn thư mục nào.

## Dùng được với những ổ đĩa nào?

Mọi ổ cứng ngoài hiện trong Finder: APFS, Mac OS Extended (HFS+), exFAT, FAT32 và NTFS. Với ổ đĩa Linux dùng ext2, ext3 hoặc ext4, macOS cần một ứng dụng riêng của nhà phát triển khác, ví dụ ExtendFS. Không hỗ trợ Btrfs, XFS và ZFS.

## DriveAtlas có thay đổi gì trên ổ đĩa của tôi không?

Không. Ứng dụng chỉ đọc tên, kích thước và ngày của tệp. Ứng dụng cũng không ghi được lên ổ NTFS.

## Vì sao tôi không mở được tệp vừa tìm thấy?

Danh mục chỉ chứa danh sách tệp, không chứa tệp. Hãy cắm ổ đĩa vào rồi chọn “Hiện trong Finder”.

## Không thấy các tệp mới thêm

DriveAtlas quét lại ổ đĩa khi bạn cắm ổ vào. Bạn cũng có thể chọn ổ đĩa rồi bấm “Quét lại”.

## Kết nối thư mục chia sẻ từ Windows hoặc NAS như thế nào?

Chọn “Kết nối ổ mạng…” rồi dán địa chỉ đúng như Windows hiển thị, ví dụ `\\OFFICE-PC\Documents`. Đăng nhập bằng tài khoản của máy tính đang chia sẻ thư mục. Với máy Windows, đó là mật khẩu của tài khoản Windows, không phải mã PIN.

macOS sẽ hỏi có cho phép DriveAtlas tìm các thiết bị trên mạng cục bộ không. Hãy bấm “Cho phép”. Nếu bạn đã không cho phép, hãy bật DriveAtlas trong Cài đặt hệ thống > Quyền riêng tư & Bảo mật > Mạng cục bộ.

## Có tìm được tệp trên ổ mạng không?

Có. Chọn ổ mạng rồi bấm “Lập danh mục ổ mạng này”. DriveAtlas liệt kê các tệp một lần, sau đó bạn tìm được chúng kể cả khi ổ mạng chưa kết nối. macOS sẽ hỏi DriveAtlas có được truy cập các tệp trong ổ đĩa mạng không: hãy bấm “Cho phép”. Nếu bạn đã không cho phép, hãy bật “Ổ đĩa mạng” cho DriveAtlas trong Cài đặt hệ thống > Quyền riêng tư & Bảo mật > Tệp & Thư mục.

DriveAtlas không tự đọc lại ổ mạng, vì việc đó có thể mất nhiều thời gian. Hãy bấm “Quét lại” khi bạn muốn cập nhật danh sách. Nếu mất kết nối giữa chừng, danh sách đầy đủ gần nhất vẫn được giữ.

Khi bạn đổi địa chỉ của ổ mạng, danh sách tệp và các thẻ vẫn được giữ nếu tên thư mục chia sẻ không đổi. Nếu là thư mục chia sẻ khác, chúng sẽ bị xóa.

Không lập danh mục được cho thư mục do chính máy Mac này chia sẻ như một ổ mạng.

## Bản miễn phí dùng được đến đâu?

2 ổ đĩa và 1 ổ mạng. Lập danh mục cho ổ mạng không tính là thêm một ổ đĩa. Xóa một ổ thì bạn thêm được ổ khác. Mua một lần là hết giới hạn, không phải thuê bao.

## Tôi đã mua mở khóa. Làm sao dùng trên máy Mac khác?

Trên máy đó, hãy đăng nhập App Store bằng cùng Tài khoản Apple, mở DriveAtlas > Cài đặt rồi bấm “Khôi phục giao dịch mua”.

## Muốn hoàn tiền thì làm thế nào?

Apple xử lý việc thanh toán và hoàn tiền: <https://reportaproblem.apple.com>. Sau khi hoàn tiền, mọi thứ bạn đã thêm vẫn ở lại trong DriveAtlas. Những gì vượt quá mức miễn phí vẫn tìm được nhưng không được quét lại. Các ổ mạng vẫn tự kết nối.
