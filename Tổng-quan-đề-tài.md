# Tổng quan đề tài: Ứng dụng Chia Tiền Ăn

## Mô tả về ý tưởng - Pain Point
Trong cuộc sống hằng ngày, mỗi khi đi ăn cùng với bạn bè hay đi tiệc tùng, việc thanh toán tiền ở cuối mỗi buổi ăn là một vấn đề hết sức nan giải.

Khi đi ăn chung một nhóm, có nhiều tình huống có thể xảy ra:
- Một số món được gọi chung để mọi người cùng thưởng thức.
- Một số thành viên lại gọi thêm món riêng cho bản thân.
- Ngoài ra, còn có các khoản thuế, phí dịch vụ hoặc tiền tip kèm theo.
- Bill trước người khác trả, bill này người khác trả.

Vì vậy, việc chia tiền không đơn giản chỉ là chia đều tổng hoá đơn cho số người tham gia, mà cần phải tính toán chi tiết hơn để đảm bảo công bằng cho tất cả mọi người.

Mặc dù thoạt nhìn đây chỉ là một bài toán nhỏ, dễ dàng giải quyết nhưng đôi lúc sẽ gây cập rập cho mọi người xung quanh và có thể gây ra xung đột nếu vấn đề tiền bạc không được minh bạch.

**Chính vì thế, ứng dụng “Chia tiền ăn” ra đời nhằm:**
- Giúp tự động tính toán và phân chia chi phí minh bạch, nhanh chóng.
- Hỗ trợ các trường hợp chia đều, chia theo món hoặc chia theo tỉ lệ.
- Giảm thiểu mâu thuẫn và tạo trải nghiệm thoải mái, công bằng cho mọi thành viên trong bữa ăn.

## Câu hỏi phản biện

### Why: Vì sao chưa có giải pháp?
Hiện nay, ở Việt Nam, mọi người vẫn thường chia tiền theo cách thủ công: tự cộng bill, bấm máy tính và chia đều, sau đó thông báo đến nhóm chat số tiền cần chia.

### What: Thách thức
- Thiết kế UI/UX siêu đơn giản: người dùng chỉ muốn nhập nhanh, không rườm rà.
- Xử lý các tình huống phức tạp: chia đều, chia theo món, chia theo trọng số, thêm thuế, phí, tip.
- Đồng bộ và minh bạch: nhóm nhiều người, ai cũng muốn thấy con số rõ ràng, không lệch.
- Đảm bảo chính xác số học (vấn đề làm tròn, số lẻ).

### How: Cách thực hiện
- Hỗ trợ chia đều, chia theo món.
- Làm tròn thông minh để giảm phiền toái với tiền lẻ.
- Có thể tạo bill và thêm từng món cùng với số tiền.
- Người dùng có thể chọn món nào là riêng, món nào chia đều.
- Hỗ trợ OCR: chụp hình bill, hệ thống tự đọc và gợi ý phân chia.
- Đa nền tảng: mobile app (Android/iOS).

### Who: Đối tượng sử dụng
- **Sinh viên**: hay đi ăn nhóm, tiền ít, dễ gây mâu thuẫn.
- **Nhân viên văn phòng**: ăn trưa theo nhóm, thường có người trả trước.
- **Nhóm bạn du lịch**: nhiều chi phí chung (khách sạn, ăn uống, đi lại).

### When: Thời điểm áp dụng
- Sau khi đi ăn tiệc: nhiều món chung và riêng, dễ nhầm lẫn.
- Sau khi đi uống trà sữa/cà phê: thường có người trả trước, app giúp chia nhỏ chính xác.
- Sau khi thuê khách sạn/nhà nghỉ: chia phí phòng theo số người hoặc số ngày.
- Sau khi đi du lịch nhóm: nhiều khoản chi (ăn uống, đi lại, khách sạn, vé tham quan).

## Core Feature chốt lại
Ứng dụng dùng để chia tiền **đơn giản – minh bạch – công bằng**, có khả năng đọc bill qua hình ảnh hoặc nhập thủ công, hỗ trợ nhiều tình huống chia tiền, tránh gây xung đột.

## 🎯 Purpose (Mục đích)  
Ứng dụng/giải pháp được tạo ra nhằm giải quyết vấn đề quen thuộc trong các hoạt động nhóm (ăn uống, đi chơi, du lịch, sinh hoạt chung), nơi thường phát sinh tình huống **chi trả không minh bạch**, **tính toán thủ công gây mất thời gian**, hoặc **chia không đều dẫn đến mâu thuẫn**.  

- **Đảm bảo tính minh bạch**: mọi người đều thấy rõ ai đã chi bao nhiêu, chia cho ai, kết quả ra sao.  
- **Tăng tính công bằng**: phân bổ chi phí theo đúng mức sử dụng, tiêu dùng hoặc quy tắc đã thỏa thuận (chia đều, theo % hay theo món).  
- **Tối ưu tốc độ và tiện lợi**: thay vì ghi chép thủ công và tính toán bằng tay, hệ thống tự động hóa các bước nhập dữ liệu, tính toán, lưu trữ và xuất báo cáo.  
- **Hạn chế xung đột, phiền toái**: tránh các tranh luận “ai nợ ai”, “ai trả nhiều hơn”, nhờ có cơ chế chia tiền rõ ràng, có bằng chứng (hóa đơn, lịch sử giao dịch).  

---

## 🚀 Goals (Mục tiêu)  

**1. Giảm công sức tính toán**  
- Cho phép nhập hóa đơn nhanh chóng (OCR hoặc thủ công).  
- Tự động chia tiền theo nhiều phương thức (chia đều, theo % đóng góp, theo từng món).  

**2. Tăng minh bạch và niềm tin trong nhóm**  
- Lưu lại lịch sử chi tiêu và kết quả chia.  
- Có báo cáo rõ ràng, xuất được ra PDF/Excel để đối chiếu.  

**3. Tối ưu trải nghiệm người dùng**  
- Giao diện đơn giản, dễ thao tác ngay cả khi đang di chuyển.  
- Có thể chia sẻ kết quả trực tiếp qua các kênh (Messenger, Zalo, Email).  

**4. Hỗ trợ nhóm đa dạng quy mô và nhu cầu**  
- Từ nhóm bạn nhỏ đi ăn uống → đến nhóm lớn đi du lịch.  
- Linh hoạt trong cách chia: một người trả, nhiều người trả, tạm ứng trước, trả sau.  

**5. Hướng tới mở rộng**  
- Tích hợp liên kết ngân hàng / ví điện tử để thanh toán trực tiếp.  
- Có cơ chế **“fairness”** để đảm bảo công bằng dài hạn (ví dụ: ghi nhận ai thường xuyên trả hộ).  


## Kết chương
Từ những vấn đề thực tế khi chia tiền trong các hoạt động ăn uống, du lịch hay sinh hoạt nhóm, đề tài đã chỉ ra sự cần thiết của một ứng dụng hỗ trợ chia tiền minh bạch, nhanh chóng và công bằng.  

Ứng dụng “Chia tiền ăn” không chỉ giải quyết pain point thường gặp mà còn hướng đến việc giảm thiểu mâu thuẫn, nâng cao trải nghiệm người dùng và tạo nên một công cụ hữu ích cho sinh viên, nhân viên văn phòng và các nhóm bạn trong đời sống hằng ngày.  

Nội dung này sẽ là cơ sở để bước sang các chương tiếp theo, đi sâu vào **phân tích thị trường, thiết kế hệ thống và phát triển sản phẩm**.
