# Báo cáo phân tích rủi ro và chiến lược bảo vệ Refresh Token

## 1. Giới thiệu

Trong các hệ thống xác thực hiện đại, đặc biệt là ứng dụng tài chính ngân hàng, cơ chế sử dụng **Access Token** và **Refresh Token** được dùng rất phổ biến. Access Token thường có thời gian sống ngắn và được dùng để truy cập các API được bảo vệ. Refresh Token có thời gian sống dài hơn, dùng để xin cấp Access Token mới khi Access Token hết hạn.

Cơ chế này giúp cân bằng giữa bảo mật và trải nghiệm người dùng. Người dùng không cần đăng nhập lại liên tục, trong khi Access Token ngắn hạn giúp giảm thiểu rủi ro nếu token bị lộ.

Tuy nhiên, Refresh Token lại là một mục tiêu rất nguy hiểm nếu bị đánh cắp. Vì Refresh Token có thời gian sống dài, kẻ tấn công có thể lợi dụng nó để liên tục tạo Access Token mới và duy trì quyền truy cập trái phép vào tài khoản người dùng trong thời gian dài.

Trong môi trường tài chính ngân hàng, việc Refresh Token bị lộ có thể dẫn đến hậu quả nghiêm trọng như mất dữ liệu cá nhân, rò rỉ thông tin tài chính, giao dịch trái phép và thiệt hại tài sản thực tế.

---

## 2. Vai trò của Refresh Token trong hệ thống xác thực

Refresh Token là token dùng để cấp lại Access Token mới mà không yêu cầu người dùng phải nhập lại tài khoản và mật khẩu.

Quy trình thông thường như sau:

1. Người dùng đăng nhập bằng username và password.
2. Server xác thực thông tin đăng nhập.
3. Server trả về Access Token và Refresh Token.
4. Client dùng Access Token để gọi API.
5. Khi Access Token hết hạn, client gửi Refresh Token lên server.
6. Nếu Refresh Token hợp lệ, server cấp Access Token mới.
7. Người dùng tiếp tục sử dụng hệ thống mà không cần đăng nhập lại.

Nhờ Refresh Token, trải nghiệm người dùng trở nên mượt mà hơn. Tuy nhiên, nếu hệ thống không bảo vệ Refresh Token đúng cách, token này có thể trở thành điểm yếu lớn nhất trong toàn bộ hệ thống xác thực.

---

## 3. Các kịch bản Refresh Token bị đánh cắp hoặc lạm dụng

### 3.1. Kịch bản 1: Tấn công Cross-Site Scripting XSS

XSS xảy ra khi kẻ tấn công chèn được mã JavaScript độc hại vào website. Nếu website lưu Refresh Token trong `LocalStorage` hoặc `SessionStorage`, đoạn mã JavaScript độc hại có thể đọc trực tiếp token này.

Ví dụ, nếu hệ thống lưu token như sau:

```javascript
localStorage.setItem("refreshToken", token);
```

Khi có lỗ hổng XSS, hacker có thể chạy đoạn mã:

```javascript
const token = localStorage.getItem("refreshToken");
```

Sau đó gửi token này về máy chủ của hacker.

Đây là một kịch bản rất nguy hiểm vì `LocalStorage` có thể bị truy cập bởi JavaScript chạy trên cùng domain. Nếu attacker lấy được Refresh Token, họ có thể gửi token đó đến API `/refresh-token` để xin Access Token mới và tiếp tục truy cập tài khoản người dùng.

Hậu quả là người dùng có thể bị chiếm quyền tài khoản dù mật khẩu không bị lộ.

---

### 3.2. Kịch bản 2: Tấn công Man-in-the-Middle MITM

MITM là hình thức tấn công trong đó kẻ tấn công đứng giữa client và server để nghe lén hoặc chỉnh sửa dữ liệu truyền tải.

Nếu ứng dụng không sử dụng HTTPS hoặc cấu hình HTTPS không an toàn, Refresh Token có thể bị chặn trong quá trình truyền từ client đến server. Khi đó, attacker có thể lấy token và dùng nó để tạo Access Token mới.

Trong hệ thống ngân hàng, đây là rủi ro rất nghiêm trọng vì các request xác thực thường chứa thông tin nhạy cảm. Nếu hacker lấy được Refresh Token, họ có thể giả mạo người dùng và thực hiện các hành vi nguy hiểm.

Ví dụ hậu quả có thể bao gồm:

* Xem thông tin tài khoản.
* Xem số dư.
* Xem lịch sử giao dịch.
* Thực hiện giao dịch trái phép.
* Thay đổi thông tin cá nhân.

---

### 3.3. Kịch bản 3: Lưu trữ Refresh Token không an toàn trên client

Một lỗi phổ biến là lưu Refresh Token trong `LocalStorage` hoặc `SessionStorage`.

`LocalStorage` có ưu điểm là dễ sử dụng và dữ liệu không mất sau khi đóng trình duyệt. Tuy nhiên, nó có nhược điểm rất lớn là có thể bị truy cập bởi JavaScript. Nếu hệ thống bị XSS, Refresh Token gần như có thể bị đánh cắp ngay lập tức.

`SessionStorage` an toàn hơn một chút vì dữ liệu sẽ mất khi đóng tab hoặc trình duyệt. Tuy nhiên, nó vẫn có thể bị truy cập bởi JavaScript, nên vẫn không đủ an toàn trước XSS.

Cookies cũng có rủi ro nếu cấu hình không đúng. Nếu cookie không bật `HttpOnly`, JavaScript vẫn có thể đọc được cookie. Nếu không bật `Secure`, cookie có thể bị gửi qua HTTP. Nếu không cấu hình `SameSite`, hệ thống có thể gặp rủi ro CSRF.

Do đó, việc lưu trữ Refresh Token ở phía client cần được thiết kế cẩn thận. Với ứng dụng web, cách an toàn hơn là lưu Refresh Token trong **HTTP-only Secure SameSite Cookie**.

---

### 3.4. Kịch bản 4: Thiết bị người dùng bị mất hoặc nhiễm mã độc

Nếu người dùng đăng nhập trên điện thoại hoặc laptop, Refresh Token có thể được lưu trong trình duyệt hoặc ứng dụng. Khi thiết bị bị mất, bị đánh cắp hoặc nhiễm mã độc, hacker có thể trích xuất token từ thiết bị.

Trong trường hợp Refresh Token có thời gian sống dài và không có cơ chế revoke hiệu quả, attacker có thể tiếp tục duy trì quyền truy cập trong nhiều ngày hoặc nhiều tuần.

Đối với ứng dụng tài chính ngân hàng, đây là nguy cơ rất lớn vì người dùng có thể mất quyền kiểm soát tài khoản trong thời gian dài mà không phát hiện ngay.

---

### 3.5. Kịch bản 5: Refresh Token bị lộ qua log hoặc công cụ debug

Một lỗi triển khai thường gặp là ghi token vào log để debug.

Ví dụ:

```java
System.out.println("Refresh token: " + refreshToken);
```

Trong môi trường phát triển, điều này có vẻ tiện lợi. Nhưng trong môi trường thực tế, log có thể được lưu trữ tập trung, chia sẻ cho nhiều nhóm kỹ thuật hoặc bị truy cập trái phép.

Nếu Refresh Token xuất hiện trong log, attacker hoặc người nội bộ không có quyền có thể lấy token và sử dụng nó.

Vì vậy, hệ thống tuyệt đối không nên ghi đầy đủ Refresh Token vào log. Nếu cần log, chỉ nên log một phần token đã được che đi.

---

## 4. Hậu quả khi Refresh Token bị lộ

### 4.1. Kẻ tấn công có thể duy trì quyền truy cập lâu dài

Refresh Token có thời gian sống dài hơn Access Token. Nếu bị lộ, attacker có thể liên tục dùng Refresh Token để xin Access Token mới. Điều này cho phép attacker duy trì quyền truy cập trong thời gian dài mà không cần biết mật khẩu người dùng.

Ngay cả khi Access Token chỉ sống 15 phút, hacker vẫn có thể lấy Access Token mới nếu Refresh Token còn hợp lệ.

---

### 4.2. Chiếm quyền tài khoản người dùng

Khi hacker có Refresh Token, họ có thể giả mạo người dùng hợp lệ. Hệ thống có thể cấp Access Token mới vì cho rằng request đến từ client hợp lệ.

Từ đó, hacker có thể truy cập các API nhạy cảm như:

* Thông tin cá nhân.
* Thông tin tài khoản ngân hàng.
* Lịch sử giao dịch.
* Danh sách người thụ hưởng.
* Thông tin thẻ hoặc khoản vay.

Điều này có thể dẫn đến mất quyền kiểm soát tài khoản.

---

### 4.3. Thực hiện giao dịch trái phép

Trong ứng dụng tài chính ngân hàng, hậu quả nguy hiểm nhất là hacker có thể thực hiện giao dịch trái phép.

Ví dụ:

* Chuyển tiền.
* Thanh toán hóa đơn.
* Thay đổi hạn mức giao dịch.
* Thêm người thụ hưởng mới.
* Thay đổi thông tin bảo mật.

Nếu hệ thống không có xác thực bổ sung như OTP, MFA hoặc xác nhận sinh trắc học cho giao dịch quan trọng, thiệt hại có thể rất nghiêm trọng.

---

### 4.4. Vượt qua cơ chế hết hạn ngắn của Access Token

Access Token ngắn hạn chỉ có hiệu quả nếu Refresh Token được bảo vệ tốt. Nếu Refresh Token bị lộ, cơ chế Access Token hết hạn sau 5 hoặc 15 phút không còn đủ an toàn nữa.

Kẻ tấn công chỉ cần dùng Refresh Token để lấy Access Token mới. Như vậy, Refresh Token trở thành “chìa khóa dài hạn” để duy trì phiên đăng nhập.

---

### 4.5. Khó phát hiện hành vi tấn công

Nếu hệ thống không theo dõi hành vi bất thường, hacker có thể sử dụng Refresh Token từ một địa chỉ IP hoặc thiết bị khác mà không bị phát hiện.

Ví dụ, người dùng thường đăng nhập tại Việt Nam, nhưng Refresh Token lại được dùng từ một quốc gia khác. Nếu hệ thống không ghi nhận và phân tích dấu hiệu này, attacker có thể tiếp tục truy cập trong thời gian dài.

---

### 4.6. Ảnh hưởng uy tín và pháp lý

Đối với hệ thống tài chính ngân hàng, sự cố bảo mật không chỉ gây thiệt hại cho người dùng mà còn ảnh hưởng nghiêm trọng đến uy tín của tổ chức.

Hệ thống có thể phải đối mặt với:

* Mất niềm tin từ người dùng.
* Khiếu nại và bồi thường.
* Điều tra bảo mật.
* Vi phạm quy định bảo vệ dữ liệu.
* Thiệt hại tài chính và thương hiệu.

---

## 5. Đánh giá cơ chế Revoke Token hiện tại

Cơ chế Revoke Token là một biện pháp quan trọng để vô hiệu hóa Refresh Token khi người dùng đăng xuất, đổi mật khẩu hoặc khi phát hiện hành vi bất thường.

Thông thường, hệ thống sẽ lưu Refresh Token trong database với trạng thái như:

```text
revoked = true hoặc false
```

Khi client gửi Refresh Token để xin Access Token mới, server kiểm tra:

1. Token có tồn tại trong database không.
2. Token đã hết hạn chưa.
3. Token có bị revoke chưa.

Nếu `revoked = true`, server từ chối cấp Access Token mới.

Cơ chế này có ưu điểm là đơn giản, dễ triển khai và giúp server kiểm soát được Refresh Token.

Tuy nhiên, cơ chế này vẫn có một số hạn chế.

---

## 6. Hạn chế của cơ chế Revoke Token hiện tại

### 6.1. Không ngăn được Access Token đã cấp trước đó

Khi Refresh Token bị revoke, nó không thể dùng để lấy Access Token mới. Tuy nhiên, các Access Token đã được cấp trước đó vẫn có thể còn hiệu lực cho đến khi hết hạn.

Ví dụ, nếu Access Token sống 15 phút, attacker vẫn có thể tiếp tục sử dụng Access Token đó trong tối đa 15 phút sau khi Refresh Token bị revoke.

Điều này có thể chấp nhận được nếu Access Token có thời gian sống rất ngắn. Nhưng với hệ thống ngân hàng, các API nhạy cảm vẫn nên yêu cầu xác thực bổ sung.

---

### 6.2. Không xử lý tốt trường hợp attacker dùng token trước khi bị revoke

Một tình huống phức tạp là hacker lấy được Refresh Token và dùng nó rất nhanh để xin Access Token mới trước khi người dùng hoặc admin kịp revoke.

Nếu hệ thống chỉ revoke token cũ nhưng không có cơ chế phát hiện token reuse hoặc token rotation, attacker vẫn có thể đã nhận được Access Token mới.

Nguy hiểm hơn, nếu hệ thống cấp lại Refresh Token mới mỗi lần refresh nhưng không kiểm soát chặt, attacker có thể tiếp tục duy trì phiên bằng token mới.

---

### 6.3. Không phát hiện được hành vi bất thường

Cơ chế revoke đơn giản chỉ kiểm tra trạng thái token. Nó không tự phát hiện được các dấu hiệu nguy hiểm như:

* Refresh Token được dùng từ IP lạ.
* Refresh Token được dùng từ thiết bị lạ.
* Tần suất refresh quá cao.
* Một token được sử dụng đồng thời ở nhiều vị trí địa lý.
* Token đã được dùng lại sau khi token mới được cấp.

Nếu thiếu các cơ chế giám sát này, hệ thống chỉ phản ứng khi có người chủ động revoke, thay vì tự phát hiện nguy cơ.

---

### 6.4. Chưa gắn token với thiết bị hoặc phiên cụ thể

Nếu Refresh Token không được liên kết với `deviceId`, `userAgent` hoặc thông tin phiên đăng nhập, hệ thống khó biết token đó thuộc thiết bị nào.

Điều này gây khó khăn trong các tình huống như:

* Đăng xuất khỏi một thiết bị cụ thể.
* Đăng xuất khỏi tất cả thiết bị.
* Phát hiện token bị dùng từ thiết bị khác.
* Cảnh báo người dùng về phiên đăng nhập lạ.

---

## 7. Chiến lược bảo vệ Refresh Token nâng cao

### 7.1. Lưu Refresh Token trong HTTP-only Secure SameSite Cookie

Đối với ứng dụng web, Refresh Token không nên lưu trong `LocalStorage` vì dễ bị đánh cắp qua XSS.

Giải pháp an toàn hơn là lưu Refresh Token trong cookie có cấu hình:

```text
HttpOnly
Secure
SameSite=Strict hoặc Lax
```

Ý nghĩa:

* `HttpOnly`: JavaScript không thể đọc cookie, giảm nguy cơ bị đánh cắp qua XSS.
* `Secure`: cookie chỉ được gửi qua HTTPS.
* `SameSite`: giảm nguy cơ bị tấn công CSRF.

Ví dụ cấu hình cookie:

```text
Set-Cookie: refreshToken=...; HttpOnly; Secure; SameSite=Strict; Path=/api/auth/refresh-token
```

Ngoài ra, nên giới hạn `Path` của cookie để Refresh Token chỉ được gửi đến endpoint cần thiết, ví dụ `/api/auth/refresh-token`, thay vì gửi đến mọi API.

---

### 7.2. Bắt buộc sử dụng HTTPS và bảo vệ tầng truyền tải

Tất cả request chứa Access Token hoặc Refresh Token phải được truyền qua HTTPS. Nếu dùng HTTP, token có thể bị đánh cắp qua MITM.

Các biện pháp nên áp dụng:

* Bắt buộc HTTPS trên toàn hệ thống.
* Bật HSTS để trình duyệt luôn dùng HTTPS.
* Không cho phép downgrade về HTTP.
* Không truyền token qua URL query string.
* Không ghi token vào log request.
* Cấu hình TLS an toàn.

Việc bảo vệ tầng truyền tải là bắt buộc trong hệ thống tài chính ngân hàng.

---

### 7.3. Áp dụng Rotating Refresh Token

Rotating Refresh Token là cơ chế cấp Refresh Token mới mỗi lần client dùng Refresh Token để lấy Access Token mới.

Quy trình:

1. Client gửi Refresh Token A.
2. Server kiểm tra A hợp lệ.
3. Server revoke Refresh Token A.
4. Server cấp Access Token mới và Refresh Token B.
5. Từ thời điểm đó, chỉ Refresh Token B còn hợp lệ.

Nếu Refresh Token A bị dùng lại sau khi đã bị rotate, hệ thống xem đây là dấu hiệu token bị đánh cắp.

Khi phát hiện reuse, hệ thống nên:

* Revoke toàn bộ Refresh Token của user.
* Buộc người dùng đăng nhập lại.
* Gửi cảnh báo bảo mật.
* Ghi log sự kiện nghi ngờ bị tấn công.

Cơ chế này giúp giảm nguy cơ attacker tiếp tục dùng token cũ.

---

### 7.4. Gắn Refresh Token với thiết bị hoặc phiên đăng nhập

Mỗi Refresh Token nên được liên kết với một thiết bị hoặc phiên cụ thể thông qua các thông tin như:

* `deviceId`
* `userAgent`
* địa chỉ IP gần nhất
* thời điểm tạo
* thời điểm sử dụng gần nhất

Ví dụ bảng Refresh Token có thể gồm:

| Trường         | Ý nghĩa                       |
| -------------- | ----------------------------- |
| `token`        | Giá trị Refresh Token         |
| `user_id`      | Người dùng sở hữu token       |
| `device_id`    | Thiết bị hoặc phiên đăng nhập |
| `user_agent`   | Trình duyệt hoặc ứng dụng     |
| `ip_address`   | IP gần nhất                   |
| `revoked`      | Trạng thái thu hồi            |
| `expiry_date`  | Thời điểm hết hạn             |
| `created_at`   | Thời điểm tạo                 |
| `last_used_at` | Lần sử dụng gần nhất          |

Cách này giúp hệ thống quản lý phiên đăng nhập rõ ràng hơn. Người dùng có thể xem danh sách thiết bị đang đăng nhập và chọn đăng xuất khỏi một thiết bị cụ thể hoặc tất cả thiết bị.

---

### 7.5. Phát hiện hành vi bất thường

Hệ thống nên có cơ chế phát hiện bất thường khi Refresh Token được sử dụng.

Một số dấu hiệu nguy hiểm:

* Token được dùng từ quốc gia khác trong thời gian ngắn.
* IP thay đổi bất thường.
* User-Agent thay đổi.
* Tần suất gọi refresh quá cao.
* Một Refresh Token được dùng đồng thời từ hai nơi khác nhau.
* Token đã bị rotate nhưng vẫn được sử dụng lại.

Khi phát hiện bất thường, hệ thống có thể:

* Từ chối cấp Access Token mới.
* Revoke toàn bộ Refresh Token của user.
* Yêu cầu đăng nhập lại.
* Yêu cầu xác thực MFA.
* Gửi email hoặc thông báo cảnh báo cho người dùng.
* Ghi log để phục vụ điều tra bảo mật.

---

### 7.6. Sử dụng MFA cho thao tác nhạy cảm

Ngay cả khi attacker có Access Token hợp lệ, các thao tác nhạy cảm vẫn nên yêu cầu xác thực bổ sung.

Ví dụ:

* Chuyển tiền.
* Thay đổi mật khẩu.
* Thêm tài khoản thụ hưởng.
* Thay đổi số điện thoại.
* Rút tiền hoặc đầu tư.
* Thay đổi thiết lập bảo mật.

Các thao tác này nên yêu cầu OTP, xác thực sinh trắc học hoặc xác nhận qua thiết bị tin cậy.

Điều này giúp giảm thiệt hại nếu token bị lộ.

---

### 7.7. Rút ngắn thời gian sống và giới hạn phạm vi token

Refresh Token không nên có thời gian sống quá dài. Thời gian hợp lý phụ thuộc vào mức độ rủi ro của hệ thống.

Ví dụ:

* Access Token: 5 đến 15 phút.
* Refresh Token: 7 ngày hoặc ngắn hơn đối với hệ thống nhạy cảm.
* Với thiết bị không tin cậy: thời gian Refresh Token nên ngắn hơn.

Ngoài ra, Refresh Token chỉ nên dùng để xin Access Token mới, không được dùng trực tiếp để truy cập tài nguyên nghiệp vụ.

---

### 7.8. Hash Refresh Token trước khi lưu vào database

Refresh Token không nên lưu dạng plain text trong database. Nếu database bị lộ, attacker có thể lấy token và sử dụng ngay.

Cách an toàn hơn là lưu hash của Refresh Token.

Quy trình:

1. Server tạo Refresh Token ngẫu nhiên.
2. Server gửi token gốc cho client.
3. Server hash token rồi lưu hash vào database.
4. Khi client gửi token lên, server hash token đó và so sánh với hash trong database.

Nhờ vậy, nếu database bị lộ, attacker không thể sử dụng trực tiếp Refresh Token.

---

### 7.9. Cho phép người dùng quản lý phiên đăng nhập

Hệ thống nên cung cấp giao diện cho người dùng xem các phiên đăng nhập hiện tại.

Ví dụ:

* Thiết bị đang đăng nhập.
* Vị trí gần đúng.
* Thời gian đăng nhập.
* Lần hoạt động gần nhất.
* Nút “Đăng xuất thiết bị này”.
* Nút “Đăng xuất tất cả thiết bị”.

Điều này vừa tăng bảo mật vừa cải thiện trải nghiệm người dùng.

---

## 8. Đề xuất kiến trúc bảo vệ tổng thể

Một kiến trúc bảo vệ Refresh Token phù hợp cho ứng dụng tài chính ngân hàng nên gồm:

1. Access Token sống ngắn, khoảng 5 đến 15 phút.
2. Refresh Token được lưu trong HTTP-only Secure SameSite Cookie.
3. Toàn bộ hệ thống bắt buộc dùng HTTPS.
4. Refresh Token được lưu trong database dưới dạng hash.
5. Refresh Token có trạng thái `revoked`.
6. Áp dụng Rotating Refresh Token.
7. Phát hiện reuse của Refresh Token cũ.
8. Gắn Refresh Token với thiết bị hoặc phiên đăng nhập.
9. Theo dõi IP, User-Agent và hành vi bất thường.
10. Revoke toàn bộ token khi nghi ngờ bị lộ.
11. Yêu cầu MFA cho thao tác nhạy cảm.
12. Không ghi token vào log.
13. Tự động dọn dẹp token hết hạn hoặc đã revoke lâu ngày.

---

## 9. Kết luận

Refresh Token là thành phần quan trọng giúp cải thiện trải nghiệm người dùng trong hệ thống xác thực hiện đại. Tuy nhiên, vì có thời gian sống dài, Refresh Token cũng là mục tiêu rất hấp dẫn đối với kẻ tấn công.

Nếu Refresh Token bị đánh cắp, attacker có thể liên tục xin Access Token mới và duy trì quyền truy cập trái phép trong thời gian dài. Trong hệ thống tài chính ngân hàng, hậu quả có thể bao gồm chiếm quyền tài khoản, rò rỉ dữ liệu cá nhân, thực hiện giao dịch trái phép và gây thiệt hại tài chính.

Cơ chế Revoke Token là cần thiết nhưng chưa đủ. Hệ thống cần kết hợp nhiều biện pháp bảo vệ nâng cao như HTTP-only Secure SameSite Cookie, HTTPS, Rotating Refresh Token, phát hiện hành vi bất thường, gắn token với thiết bị, hash token trong database và yêu cầu MFA cho thao tác nhạy cảm.

Việc bảo vệ Refresh Token cần được xem là một phần cốt lõi trong kiến trúc bảo mật của hệ thống, đặc biệt với các ứng dụng tài chính ngân hàng, nơi dữ liệu và tài sản người dùng phải được bảo vệ ở mức cao nhất.
