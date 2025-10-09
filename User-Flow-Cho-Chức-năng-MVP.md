# 1. Chức năng: Đăng ký / Đăng nhập tài khoản

## 1.1. Mô tả (Description)
Mô tả quá trình người dùng mở ứng dụng, thực hiện đăng ký tài khoản mới hoặc đăng nhập bằng tài khoản đã có để truy cập vào hệ thống. Bao gồm các bước xác thực thông tin, OTP/email, và xử lý quên mật khẩu.

## 1.2. Tác nhân (Actors)
- Người dùng (User)

## 1.3. Tiền điều kiện (Preconditions)
1. Người dùng đã cài đặt ứng dụng.  
2. Có kết nối Internet.  
3. Nếu đăng ký: chưa có tài khoản trong hệ thống.  
4. Nếu đăng nhập: đã có tài khoản hợp lệ.  

## 1.4. Hậu điều kiện (Postconditions)
1. Nếu thành công: Người dùng đăng nhập vào ứng dụng và chuyển tới màn hình **Home Page**.  
2. Nếu thất bại: Hệ thống thông báo lỗi và yêu cầu nhập lại thông tin.  

## 1.5. Kích hoạt (Trigger)
Người dùng mở ứng dụng và chọn chức năng **Đăng ký** hoặc **Đăng nhập**.  

---

## 1.6. Luồng chính (Main Flow)

1. Người dùng mở ứng dụng.  
2. Ứng dụng hiển thị màn hình **Authentication**.  
3. Người dùng chọn nhánh thao tác:  

   **Đăng ký tài khoản mới**  
   3.1. Nhập thông tin.  
   3.2. Hệ thống kiểm tra hợp lệ.  
   3.3. Xác thực email/OTP.  
   3.4. Nếu OTP hợp lệ → Tài khoản mới được tạo → Chuyển đến màn hình **Đăng nhập**.  

   **Đăng nhập tài khoản đã có**  
   3.5. Nhập email/mật khẩu.  
   3.6. Hệ thống kiểm tra thông tin hợp lệ.  
   3.7. Nếu đúng → Vào **Home Page**.  

---

## 1.7. Luồng ngoại lệ (Alternate / Error Flow)

**Đăng ký**  
1. Thông tin nhập không hợp lệ → Hiển thị **Error message**, quay lại bước nhập.  
2. OTP không hợp lệ → Hiển thị thông báo và cho phép **Resend/Retry**.  
3. Người dùng hủy thao tác → Quay về màn hình trước.  

**Đăng nhập**  
4. Thông tin đăng nhập không hợp lệ → Hiển thị **Error message**, quay lại màn hình đăng nhập.  
5. Người dùng chọn **Quên mật khẩu**:  
   5.1. Nhập email/số điện thoại.  
   5.2. Hệ thống gửi OTP.  
   5.3. Người dùng nhập OTP.  
   5.4. Nếu OTP hợp lệ → Cho phép tạo mật khẩu mới.  
   5.5. Nếu OTP không hợp lệ → Hiển thị thông báo và cho phép **Resend/Retry**.  
