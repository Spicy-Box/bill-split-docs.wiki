# 🧮 Impact–Effort Matrix cho MVP Ứng dụng “Chia tiền ăn”

## 🎯 Mục tiêu
Phiên bản MVP của ứng dụng “Chia tiền ăn” được xây dựng với mục tiêu kiểm chứng giá trị cốt lõi của ý tưởng: **chia tiền nhanh – minh bạch – công bằng** trong các tình huống ăn uống nhóm.
Nhóm lựa chọn các tính năng trong MVP dựa trên mức độ ảnh hưởng (Impact) và nỗ lực triển khai (Effort), nhằm đạt cân bằng giữa _**tính khả thi kỹ thuật**_ và _**giá trị người dùng cảm nhận được ngay trong bản đầu tiên**_.

---
## Ma trận Impact–Effort
![](./images/MVP-Features/impact-effort-matrix.jpeg)

Để xác định các tính năng phù hợp cho phiên bản phát hành đầu tiên (MVP), nhóm tiến hành đánh giá toàn bộ ý tưởng chức năng dựa trên ma trận Impact–Effort, trong đó trục tung biểu thị mức độ tác động (Impact) mà tính năng mang lại cho người dùng và cho việc kiểm chứng ý tưởng sản phẩm, còn trục hoành thể hiện mức độ nỗ lực (Effort) cần thiết để phát triển, bao gồm chi phí thời gian, độ phức tạp kỹ thuật và nguồn lực.

Mục tiêu của nhóm là lựa chọn các tính năng có tác động cao nhưng yêu cầu triển khai ở mức vừa phải, nhằm đưa ra sản phẩm khả dụng trong thời gian ngắn nhất mà vẫn thể hiện được giá trị cốt lõi. Sau khi phân tích, nhóm đã chọn ra bốn tính năng nằm trong vùng High Impact, bao gồm: **_Chia tiền, Đăng nhập/Đăng ký, Xuất file PDF/Excel, và OCR (nhận diện hóa đơn cơ bản)_**.

Các tính năng còn lại như Liên kết ngân hàng, Share link, Đánh giá bữa ăn, Vòng quay, Chế độ tối được xếp ưu tiên thấp hơn do tác động không lớn, effort triển khai cao, không giúp trực tiếp kiểm chứng được giá trị cốt lõi là "chia tiền" của sản phẩm ở giai đoạn đầu.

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

**→ Impact:** Cao / **Effort:** Thấp - Trung bình

**→ Ưu tiên:** Triển khai sau xuất PDF để tạo nền tảng cho các chức năng sau này của hệ thống.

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
* Cần ra mắt sớm để nhóm có thể test được logic chia tiền, thu thập phản hồi người dùng, và tinh chỉnh sao cho dễ thao tác, phản hồi tức thì, và duy trì tính công bằng – chính xác.
* Cung cấp **trải nghiệm có thể kiểm chứng ngay lập tức**: người dùng chỉ cần thử một lần là thấy rõ giá trị.
* Có thể mở rộng dễ dàng về sau (chia theo nhóm, đồng bộ ví điện tử, tính năng trả góp, v.v.).

**→ Impact:** Rất cao / **Effort:** Thấp

**→ Ưu tiên:** Là trọng tâm của MVP, cần triển khai đầu tiên và hoàn thiện sớm để test với người dùng thực tế.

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

**→ Impact:** Cao / **Effort:** Trung bình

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
* Giúp nhập liệu nhanh, hạn chế sai sót khi gõ tay. Tuy nhiên, công nghệ OCR thường phức tạp (xử lý ảnh, trích xuất số liệu, v.v.), nên ở giai đoạn đầu nhóm chỉ dừng ở mức cơ bản: mục tiêu của là nhận diện được tổng số tiền trong một hóa đơn và số dòng chính, không cần tách món cụ thể, chưa cần tính thông minh, tính cụ thể hóa cao.

**Lý do chọn cho phiên bản đầu tiên:**

* Tạo trải nghiệm *“mượt mà”* giúp app khác biệt so với các cách chia tiền thủ công.
* Giúp người dùng tiết kiệm thời gian nhập liệu – chỉ cần chụp bill và xác nhận.
* Dù effort cao hơn, nhưng **phiên bản MVP chỉ cần mức OCR cơ bản**, đủ để minh họa giá trị “thông minh” của ứng dụng.
* Tạo nền tảng để phát triển các tính năng AI nâng cao sau này (tự nhận diện nhà hàng, nhóm món ăn, gợi ý chia tiền,…).

**→ Impact:** Cao / **Effort:** Trung bình - Cao

**→ Ưu tiên:** Có thể triển khai giai đoạn cuối của MVP để trình diễn giá trị tiện lợi, nhanh chóng giúp thu hút người dùng.



---


## 🚀 Thứ tự ưu tiên triển khai (Release Plan)

| Ưu tiên | Tính năng | Lý do chính |
|----------|------------|--------------|
| **1** | 💎 **Chia tiền** | Giá trị cốt lõi, cần phải hoàn thiện sớm nhất. |
| **2** | 📄 **Xuất PDF/Excel** | Tăng độ tin cậy và minh bạch. |
| **3** | 🔐 **Đăng nhập/Đăng ký** | Cần cho việc phân biệt người dùng trong một sự kiện, lưu trữ và đồng bộ dữ liệu. |
| **4** | 🤖 **OCR (cơ bản)** | Hỗ trợ trải nghiệm, tăng tính tiện lợi, nhanh chóng và là nền cho bản nâng cấp sau. |

---

## ✅ Kết luận
Việc xác định và tập trung vào đúng các tính năng MVP trên giúp nhóm:
- Sớm có được một sản phẩm **hoạt động thực tế** để thu thập phản hồi người dùng.  
- Dễ dàng tập trung vào **giá trị cốt lõi và trải nghiệm chính xác** trước khi mở rộng.  
- Xây dựng nền tảng tốt để mở rộng thêm cho các tính năng nâng cao như OCR thông minh, thanh toán tự động, chia theo món, v.v..


