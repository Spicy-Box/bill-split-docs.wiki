# 🧮 Impact–Effort Matrix cho MVP Ứng dụng “Chia tiền ăn”

## 🎯 Mục tiêu
Xác định và ưu tiên các tính năng cốt lõi cho phiên bản **MVP (Minimum Viable Product)** của ứng dụng **Chia tiền ăn**, dựa trên **mức độ ảnh hưởng (Impact)** và **nỗ lực thực hiện (Effort)**.

---

## 🧩 Tính năng MVP được chọn
### **1.1. Đăng nhập / Đăng ký (User Authentication)**

**Mô tả chi tiết:**

* Cho phép người dùng tạo tài khoản cá nhân hoặc đăng nhập thông qua các nền tảng phổ biến như Google hoặc Facebook.
* Sau khi đăng nhập, dữ liệu cá nhân như danh sách nhóm, lịch sử chia tiền, hóa đơn, file xuất (PDF/Excel) sẽ được **lưu trữ và đồng bộ hóa trên cloud**, đảm bảo người dùng có thể tiếp tục sử dụng trên các thiết bị khác.
* Tích hợp cơ chế **mã hóa dữ liệu và xác thực an toàn (JWT, Firebase Auth)** nhằm bảo vệ thông tin cá nhân.
* Giao diện đăng nhập/đăng ký được thiết kế **tối giản**, thân thiện, chỉ yêu cầu những thông tin thật sự cần thiết (email, tên, ảnh đại diện).

**Lý do chọn cho phiên bản đầu tiên:**

* Đây là tính năng **nền tảng bắt buộc** cho toàn bộ hệ thống vì mọi dữ liệu lịch sử chia tiền, bill, nhóm đều gắn liền với người dùng cụ thể, giúp người dùng có trải nghiệm cá nhân hóa. 
* Đảm bảo dữ liệu không bị mất khi đổi thiết bị, hỗ trợ nhiều người dùng cùng tham gia nhóm chia tiền.
* Giúp đảm bảo tính **minh bạch và riêng tư** trong quá trình chia tiền.
* Cho phép triển khai các tính năng cộng tác (chia nhóm, lịch sử giao dịch) ở giai đoạn sau.
* Effort thấp, có thể tận dụng thư viện xác thực sẵn có (Firebase, Google OAuth).

**→ Impact:** Cao  **→ Effort:** Thấp
**→ Ưu tiên:** Triển khai đầu tiên để tạo nền tảng hệ thống và kiểm chứng dòng đăng nhập người dùng.

---

### **1.2. Chia tiền (Bill Splitting Core Logic)**

**Mô tả chi tiết:**

* Cho phép người dùng **tạo mới hóa đơn (bill)** và nhập thủ công các món ăn, số lượng, giá tiền, người gọi món.
* Hỗ trợ nhiều **phương thức chia tiền linh hoạt**:

  1. **Chia đều** cho toàn bộ thành viên trong nhóm.
  2. **Chia theo món** (người gọi món nào thì chỉ trả phần đó).
  3. **Chia theo tỷ lệ trọng số** (ví dụ: người ăn nhiều hoặc uống thêm đồ thì trả cao hơn).
* Ứng dụng sẽ **tự động tính tổng, làm tròn thông minh**, và hiển thị rõ phần chi trả của từng người.
* Cho phép gán “người thanh toán” (người tạm ứng trước) để sau khi chia, hệ thống tính số tiền từng thành viên cần trả lại.
* Dữ liệu được lưu tạm thời hoặc liên kết với tài khoản để xem lại sau.

**Lý do chọn cho phiên bản đầu tiên:**

* Đây là **trung tâm giá trị (core value)** của ứng dụng — nếu không có tính năng này, toàn bộ hệ thống mất đi ý nghĩa tồn tại.
* Giải quyết **trực tiếp pain point** của người dùng: việc chia tiền thủ công dễ sai sót, tốn thời gian và gây tranh cãi.
* Cần ra mắt sớm để nhóm có thể test logic chia tiền, thu thập phản hồi người dùng, và tinh chỉnh công bằng – chính xác.
* Cung cấp **trải nghiệm có thể kiểm chứng ngay lập tức**: người dùng chỉ cần thử một lần là thấy rõ giá trị.
* Có thể mở rộng dễ dàng về sau (chia theo nhóm, đồng bộ ví điện tử, tính năng trả góp, v.v.).

**→ Impact:** Rất cao  **→ Effort:** Trung bình
**→ Ưu tiên:** Là trọng tâm của MVP, cần hoàn thiện sớm để test với người dùng thực tế.

---

### **1.3. Xuất file PDF/Excel (Export Result Report)**

**Mô tả chi tiết:**

* Sau khi chia tiền xong, người dùng có thể **xuất kết quả ra file PDF hoặc Excel**.
* File thể hiện rõ ràng thông tin sau:

  * Tổng tiền hóa đơn.
  * Danh sách món ăn, giá từng món.
  * Số tiền mỗi người cần trả và người đã thanh toán.
  * Ngày, địa điểm, ghi chú (nếu có).
* Cho phép người dùng **chia sẻ file ngay qua các nền tảng nhắn tin (Zalo, Messenger, v.v.)** để đảm bảo minh bạch và dễ xác nhận.
* Có thể lưu file cục bộ hoặc đồng bộ với cloud storage.

**Lý do chọn cho phiên bản đầu tiên:**

* Tăng tính **minh bạch và tin tưởng** giữa các thành viên trong nhóm: người dùng có thể xuất kết quả, gửi nhóm chat hoặc lưu trữ để đảm bảo minh bạch.
* Là bước “chốt hạ” hoàn chỉnh trải nghiệm người dùng — giúp họ thấy rõ hiệu quả của tính năng chia tiền.
* Giúp ứng dụng trông chuyên nghiệp hơn, dễ thuyết phục nhóm người dùng đầu tiên.
* Dễ triển khai nhờ thư viện xuất dữ liệu sẵn có (ReportLab, ExcelWriter, PDFKit).
* Giúp thu thập phản hồi về **tính minh bạch, cách trình bày kết quả**, từ đó hoàn thiện UI/UX.

**→ Impact:** Cao  **→ Effort:** Thấp – Trung bình
**→ Ưu tiên:** Là bước hoàn thiện luồng trải nghiệm của MVP, nên triển khai sau tính năng chia tiền.

---

### **1.4. OCR (Nhận diện hóa đơn cơ bản)**

**Mô tả chi tiết:**

* Người dùng có thể **chụp ảnh hóa đơn/bill** bằng camera hoặc tải ảnh có sẵn lên.
* Hệ thống sử dụng **OCR (Optical Character Recognition)** để tự động nhận diện:
  * Tên món ăn.
  * Số lượng, đơn giá, tổng tiền.
* Dữ liệu nhận dạng sẽ được hiển thị để người dùng **chỉnh sửa lại thủ công nếu OCR nhận sai** (tránh lỗi phát sinh).
* Hỗ trợ xử lý tiếng Việt và định dạng hóa đơn phổ biến tại Việt Nam (Nhà hàng, Quán cà phê, Trà sữa,…).
* Ở giai đoạn đầu, chỉ thực hiện OCR cơ bản: mục tiêu của nhóm là chỉ cần đọc được tổng số tiền trong một hóa đơn và số dòng chính, chưa cần tính thông minh, cụ thể hóa cao.

**Lý do chọn cho phiên bản đầu tiên:**

* Tạo trải nghiệm *“mượt mà”* giúp app khác biệt so với các cách chia tiền thủ công.
* Giúp người dùng tiết kiệm thời gian nhập liệu – chỉ cần chụp bill và xác nhận.
* Dù effort cao hơn, nhưng **phiên bản MVP chỉ cần mức OCR cơ bản**, đủ để minh họa giá trị “thông minh” của ứng dụng.
* Tạo nền tảng để phát triển các tính năng AI nâng cao sau này (tự nhận diện nhà hàng, nhóm món ăn, gợi ý chia tiền,…).

**→ Impact:** Cao  **→ Effort:** Cao
**→ Ưu tiên:** Có thể triển khai giai đoạn cuối của MVP để trình diễn giá trị công nghệ và thu hút người dùng sớm.



---

## 🔶 Bảng phân tích Impact–Effort

| Mức độ ảnh hưởng (Impact) | Nỗ lực thực hiện (Effort) | Ưu tiên | Tính năng | Giải thích |
|----------------------------|----------------------------|----------|-------------|-------------|
| **Cao** | **Trung bình** |  **1** | **Chia tiền** | Là tính năng cốt lõi, trực tiếp tạo ra giá trị cho người dùng. Nếu tính năng này chưa tốt, sản phẩm mất ý nghĩa. Cần được hoàn thiện đầu tiên để đảm bảo độ chính xác, dễ thao tác, và phản hồi tức thì. |
| **Cao** | **Trung bình–Cao** |  **2** | **Đăng nhập/Đăng ký** | Là nền tảng quản lý dữ liệu người dùng, giúp lưu thông tin nhóm, lịch sử chia tiền, và đồng bộ dữ liệu. Tuy không phải “giá trị cốt lõi”, nhưng là yêu cầu bắt buộc để hệ thống hoạt động ổn định và bảo mật. |
| **Trung bình–Cao** | **Thấp–Trung bình** |  **3** | **Xuất PDF/Excel** | Nâng cao tính minh bạch và chuyên nghiệp, cho phép người dùng chia sẻ hoặc lưu kết quả chia tiền. Nỗ lực không quá lớn (dựa vào thư viện có sẵn), nhưng tạo ấn tượng tốt và niềm tin cao từ người dùng. |
| **Trung bình** | **Cao** |  **4** | **OCR (cơ bản)** | Giúp nhập liệu nhanh, hạn chế sai sót khi gõ tay. Tuy nhiên, công nghệ OCR thường phức tạp (xử lý ảnh, trích xuất số liệu, v.v.), nên ở giai đoạn đầu chỉ nên dừng ở mức cơ bản — ví dụ: nhận diện tổng hóa đơn, không cần tách món. |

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


