# 🧮 Impact–Effort Matrix cho MVP Ứng dụng “Chia tiền ăn”

## 🎯 Mục tiêu
Xác định và ưu tiên các tính năng cốt lõi cho phiên bản **MVP (Minimum Viable Product)** của ứng dụng **Chia tiền ăn**, dựa trên **mức độ ảnh hưởng (Impact)** và **nỗ lực thực hiện (Effort)**.

---

## 🧩 Tính năng MVP được chọn
1. **Đăng nhập/Đăng ký**  
2. **Chia tiền**  
3. **Xuất PDF/Excel**  
4. **OCR (cơ bản)**

---

## 🔶 Bảng phân tích Impact–Effort

| Mức độ ảnh hưởng (Impact) | Nỗ lực thực hiện (Effort) | Ưu tiên | Tính năng | Giải thích |
|----------------------------|----------------------------|----------|-------------|-------------|
| **Cao** | **Trung bình** | ⭐️ **1** | **Chia tiền** | Là tính năng cốt lõi, trực tiếp tạo ra giá trị cho người dùng. Nếu tính năng này chưa tốt, sản phẩm mất ý nghĩa. Cần được hoàn thiện đầu tiên để đảm bảo độ chính xác, dễ thao tác, và phản hồi tức thì. |
| **Cao** | **Trung bình–Cao** | ⭐️ **2** | **Đăng nhập/Đăng ký** | Là nền tảng quản lý dữ liệu người dùng, giúp lưu thông tin nhóm, lịch sử chia tiền, và đồng bộ dữ liệu. Tuy không phải “giá trị cốt lõi”, nhưng là yêu cầu bắt buộc để hệ thống hoạt động ổn định và bảo mật. |
| **Trung bình–Cao** | **Thấp–Trung bình** | ⭐️ **3** | **Xuất PDF/Excel** | Nâng cao tính minh bạch và chuyên nghiệp, cho phép người dùng chia sẻ hoặc lưu kết quả chia tiền. Nỗ lực không quá lớn (dựa vào thư viện có sẵn), nhưng tạo ấn tượng tốt và niềm tin cao từ người dùng. |
| **Trung bình** | **Cao** | ⭐️ **4** | **OCR (cơ bản)** | Giúp nhập liệu nhanh, hạn chế sai sót khi gõ tay. Tuy nhiên, công nghệ OCR thường phức tạp (xử lý ảnh, trích xuất số liệu, v.v.), nên ở giai đoạn đầu chỉ nên dừng ở mức cơ bản — ví dụ: nhận diện tổng hóa đơn, không cần tách món. |

---
## 🔷 Giải thích vì sao các tính năng này được chọn cho MVP

### 1. Chia tiền (Core Functionality)

- Là trái tim của ứng dụng: toàn bộ ý nghĩa “chia tiền ăn” nằm ở đây.  
- Cần ra mắt sớm để nhóm có thể test logic chia tiền, thu thập phản hồi người dùng, và tinh chỉnh công bằng – chính xác. 
- Càng triển khai sớm, càng giúp đội ngũ xác định các yêu cầu phụ (OCR, thanh toán, xuất file…).

### 2. Đăng nhập / Đăng ký (User Foundation)

- Đảm bảo dữ liệu không bị mất khi đổi thiết bị, hỗ trợ nhiều người dùng cùng tham gia nhóm chia tiền.
- Giúp xây dựng hệ thống nhóm, quyền truy cập, và phân quyền chủ nhóm – thành viên cho các phiên bản sau.


### 3. Xuất PDF / Excel (Transparency & Reporting)

- Là giá trị bổ sung dễ làm – tác động lớn: người dùng có thể xuất kết quả, gửi nhóm chat hoặc lưu trữ để đảm bảo minh bạch.
- Giúp ứng dụng trông chuyên nghiệp hơn, dễ thuyết phục nhóm người dùng đầu tiên.


### 4. OCR (Basic)

- Giai đoạn đầu chỉ cần đọc tổng tiền và số dòng chính, chưa cần thông minh hóa cao.
- Mục tiêu là thử nghiệm quy trình OCR → chia tiền → hiển thị kết quả, làm nền cho phiên bản nâng cấp (OCR thông minh hơn, chia theo món, phân loại tự động).
---

## 🚀 Thứ tự ưu tiên triển khai (Release Plan)

| Ưu tiên | Tính năng | Lý do chính |
|----------|------------|--------------|
| **1** | 💎 **Chia tiền** | Giá trị cốt lõi, phải hoàn thiện sớm nhất. |
| **2** | 🔐 **Đăng nhập/Đăng ký** | Cần cho lưu trữ và đồng bộ dữ liệu. |
| **3** | 📄 **Xuất PDF/Excel** | Tăng độ tin cậy và minh bạch. |
| **4** | 🤖 **OCR (cơ bản)** | Tăng tiện ích, là nền cho bản nâng cấp sau. |

---

## ✅ Kết luận
Bộ tính năng MVP trên giúp nhóm:
- Có **sản phẩm hoạt động thực tế** sớm để thu thập phản hồi.  
- Tập trung vào **giá trị cốt lõi và trải nghiệm chính xác** trước khi mở rộng.  
- Xây nền tảng cho các tính năng nâng cao (OCR thông minh, thanh toán tự động, chia theo món, v.v.).


