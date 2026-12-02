# Chính sách quyền riêng tư

**Cập nhật lần cuối:** 02-12-2026

## Phạm vi

Chính sách này áp dụng cho trình tiện ích (extension) **Video Learning Toolkit**.

## Dữ liệu được xử lý

Extension xử lý dữ liệu ngay trong trình duyệt để cung cấp tính năng:

- Cài đặt, tốc độ phát đã nhớ và vị trí thanh điều khiển.
- Nội dung ghi chú, timestamp, thời điểm tạo và tiêu đề trang/bài học.
- URL trang hiện tại và một số thuộc tính của trình phát/nguồn video để phân biệt bài học.
- Thời điểm phát hiện tại để tạo timestamp và đưa video về đúng đoạn khi bấm ghi chú.

Extension lưu các dữ liệu này bằng `chrome.storage.local` trong hồ sơ trình duyệt của người dùng. Ghi chú có thể chứa nội dung do người dùng tự nhập.

## Thu thập, truyền và chia sẻ

Extension không gửi các dữ liệu nêu trên tới máy chủ của nhà phát triển hoặc dịch vụ bên thứ ba; không có tài khoản, đồng bộ đám mây, quảng cáo hay analytics.

Người dùng chủ động tạo file khi chọn xuất ghi chú Markdown hoặc JSON. Sau khi xuất, file nằm trong quyền quản lý của người dùng và có thể được chia sẻ theo cách họ chọn.

## Quyền truy cập trang web

Content script được khai báo cho `<all_urls>` và `all_frames` để phát hiện trình phát video/audio trên nhiều website, kể cả nội dung nhúng trong iframe. Để gắn ghi chú đúng bài, extension có thể đọc URL trang, tiêu đề trang/heading gần video và thuộc tính liên quan đến nguồn media. Extension không cần nội dung này để gửi ra ngoài trình duyệt.

Quyền `storage` được dùng để lưu cài đặt và dữ liệu tính năng trong bộ nhớ cục bộ của trình duyệt. Website có thể giới hạn quyền truy cập hoặc triển khai player khiến một số tính năng không hoạt động.

## Lựa chọn và xóa dữ liệu

- Người dùng có thể xuất ghi chú hiện tại ra Markdown.
- Người dùng có thể xuất toàn bộ ghi chú ra JSON từ trang Cài đặt.
- Người dùng có thể xóa toàn bộ ghi chú từ trang Cài đặt.
- Gỡ extension hoặc xóa dữ liệu extension trong trình duyệt có thể làm mất dữ liệu đang lưu cục bộ; hãy xuất bản sao lưu trước nếu cần giữ lại.

## Trẻ em và thay đổi chính sách

Extension không hướng đến trẻ em và không chủ động thu thập dữ liệu để nhận diện trẻ em. Nếu cách xử lý dữ liệu thay đổi, chính sách này phải được cập nhật trước khi phát hành phiên bản có thay đổi đó.

## Liên hệ

Nhà phát triển: **bee**  
Email hỗ trợ/quyền riêng tư: **bee14042007@gmail.com**
