# PHÂN TÍCH RỦI RO VÀ CHIẾN LƯỢC BẢO VỆ REFRESH TOKEN

## 1. Giới thiệu

Refresh Token giúp người dùng duy trì phiên đăng nhập mà không cần đăng nhập lại nhiều lần. Tuy nhiên, vì Refresh Token thường có thời gian sống dài nên nếu bị lộ, kẻ tấn công có thể sử dụng nó để tạo Access Token mới và tiếp tục truy cập vào hệ thống.

Trong ứng dụng tài chính ngân hàng, việc Refresh Token bị đánh cắp có thể gây ra hậu quả rất nghiêm trọng như mất dữ liệu cá nhân, truy cập trái phép tài khoản và thực hiện giao dịch không hợp lệ.

## 2. Các kịch bản tấn công

### 2.1. Tấn công XSS

Nếu website có lỗi Cross-Site Scripting, kẻ tấn công có thể chèn mã JavaScript độc hại vào trang web. Nếu Refresh Token được lưu trong `LocalStorage` hoặc `SessionStorage`, đoạn mã độc có thể đọc token và gửi về máy chủ của kẻ tấn công.

Đây là lý do không nên lưu Refresh Token trong LocalStorage đối với các hệ thống yêu cầu bảo mật cao.

### 2.2. Tấn công Man-in-the-Middle

Nếu hệ thống không sử dụng HTTPS hoặc cấu hình truyền tải không an toàn, kẻ tấn công có thể chặn dữ liệu giữa client và server. Khi đó, Refresh Token có thể bị đánh cắp trong quá trình truyền.

Điều này đặc biệt nguy hiểm khi người dùng sử dụng mạng Wi-Fi công cộng hoặc mạng không đáng tin cậy.

### 2.3. Lưu trữ token không an toàn trên client

Nếu Refresh Token được lưu trực tiếp trong LocalStorage, SessionStorage hoặc file không được bảo vệ, token có thể bị lấy cắp khi trình duyệt, thiết bị hoặc ứng dụng bị tấn công.

LocalStorage dễ bị đọc bởi JavaScript, còn SessionStorage tuy chỉ tồn tại trong phiên trình duyệt nhưng vẫn không an toàn nếu có lỗi XSS.

### 2.4. Thiết bị bị mất hoặc bị đánh cắp

Nếu người dùng bị mất điện thoại hoặc laptop đang đăng nhập, Refresh Token trên thiết bị đó có thể tiếp tục được sử dụng. Nếu hệ thống không có chức năng thu hồi token hoặc đăng xuất tất cả thiết bị, kẻ xấu vẫn có thể duy trì quyền truy cập.

## 3. Hậu quả khi Refresh Token bị lộ

Khi Refresh Token bị lộ, kẻ tấn công có thể dùng nó để xin Access Token mới. Từ đó, kẻ tấn công có thể truy cập các API bảo vệ giống như người dùng thật.

Các hậu quả có thể xảy ra gồm:

* Mạo danh người dùng.
* Truy cập thông tin cá nhân và dữ liệu tài chính.
* Thực hiện giao dịch trái phép.
* Duy trì quyền truy cập trong thời gian dài.
* Vượt qua cơ chế hết hạn ngắn của Access Token.
* Gây thiệt hại tài chính và ảnh hưởng uy tín hệ thống.

Trong hệ thống ngân hàng, hậu quả này đặc biệt nghiêm trọng vì liên quan trực tiếp đến tiền và dữ liệu nhạy cảm của người dùng.

## 4. Đánh giá cơ chế Revoke Token hiện tại

Cơ chế revoke token giúp hệ thống thu hồi Refresh Token khi người dùng đăng xuất hoặc khi phát hiện rủi ro. Đây là một biện pháp cần thiết, nhưng nếu chỉ revoke token theo cách đơn giản thì vẫn còn hạn chế.

Ví dụ: nếu Refresh Token bị lộ và kẻ tấn công nhanh chóng dùng nó để tạo một Refresh Token mới trước khi token cũ bị thu hồi, hệ thống có thể không phát hiện được hành vi bất thường.

Ngoài ra, nếu hệ thống chỉ xóa một token cụ thể thì chưa đủ trong trường hợp người dùng đăng nhập trên nhiều thiết bị. Khi một thiết bị bị mất, người dùng cần có khả năng đăng xuất toàn bộ thiết bị để đảm bảo an toàn.

Vì vậy, revoke token là cần thiết nhưng chưa đủ. Hệ thống cần kết hợp thêm các biện pháp nâng cao như rotating refresh token, phát hiện hành vi bất thường và quản lý token theo thiết bị.

## 5. Chiến lược bảo vệ Refresh Token

### 5.1. Lưu Refresh Token an toàn

Refresh Token không nên lưu trong LocalStorage vì dễ bị đánh cắp khi có lỗi XSS.

Một phương án an toàn hơn là lưu Refresh Token trong cookie có các thuộc tính:

```text
HttpOnly
Secure
SameSite=Strict hoặc SameSite=Lax
```

`HttpOnly` giúp JavaScript không đọc được cookie. `Secure` chỉ cho phép gửi cookie qua HTTPS. `SameSite` giúp giảm nguy cơ tấn công CSRF.

### 5.2. Bảo vệ khi truyền tải

Toàn bộ hệ thống phải sử dụng HTTPS để mã hóa dữ liệu khi truyền giữa client và server. Không được gửi Refresh Token qua kết nối HTTP thông thường.

Ngoài ra, hệ thống nên cấu hình HSTS để bắt buộc trình duyệt chỉ sử dụng HTTPS.

### 5.3. Sử dụng Rotating Refresh Token

Rotating Refresh Token là cơ chế mỗi lần dùng Refresh Token để lấy Access Token mới, server sẽ cấp luôn một Refresh Token mới và vô hiệu hóa token cũ.

Nếu token cũ bị sử dụng lại, hệ thống có thể xem đó là dấu hiệu bị đánh cắp và thu hồi toàn bộ phiên đăng nhập liên quan.

Cơ chế này giúp giảm rủi ro khi Refresh Token bị lộ.

### 5.4. Quản lý token theo thiết bị

Mỗi Refresh Token nên gắn với một `deviceId` hoặc sessionId riêng. Nhờ đó, hệ thống có thể biết token thuộc thiết bị nào.

Khi người dùng đăng xuất khỏi một thiết bị, hệ thống chỉ xóa token của thiết bị đó. Khi phát hiện rủi ro, hệ thống có thể xóa toàn bộ token của người dùng trên tất cả thiết bị.

### 5.5. Phát hiện hành vi bất thường

Hệ thống nên ghi log và kiểm tra các dấu hiệu bất thường như:

* Refresh Token được sử dụng từ IP lạ.
* Thiết bị lạ đăng nhập.
* Token được dùng nhiều lần trong thời gian ngắn.
* Token cũ đã bị thu hồi nhưng vẫn tiếp tục được sử dụng.
* Vị trí đăng nhập thay đổi bất thường.

Khi phát hiện rủi ro, hệ thống có thể yêu cầu người dùng đăng nhập lại hoặc xác thực thêm bằng OTP.

### 5.6. Giới hạn thời gian sống của Refresh Token

Refresh Token không nên có thời gian sống quá dài. Hệ thống nên đặt thời gian hết hạn hợp lý, ví dụ vài ngày đến vài tuần tùy mức độ bảo mật.

Với ứng dụng tài chính ngân hàng, nên kết hợp thêm cơ chế hết hạn tuyệt đối và hết hạn do không hoạt động trong thời gian dài.

## 6. Kết luận

Refresh Token là thành phần quan trọng trong hệ thống xác thực hiện đại, nhưng cũng là mục tiêu nguy hiểm nếu bị đánh cắp.

Để bảo vệ Refresh Token, hệ thống không nên chỉ dựa vào cơ chế revoke token đơn giản. Cần kết hợp nhiều chiến lược như lưu trữ an toàn bằng HttpOnly Secure Cookie, bắt buộc HTTPS, sử dụng Rotating Refresh Token, quản lý token theo thiết bị, phát hiện hành vi bất thường và giới hạn thời gian sống của token.

Những biện pháp này giúp giảm thiểu rủi ro bảo mật, đồng thời vẫn đảm bảo trải nghiệm đăng nhập thuận tiện cho người dùng.
