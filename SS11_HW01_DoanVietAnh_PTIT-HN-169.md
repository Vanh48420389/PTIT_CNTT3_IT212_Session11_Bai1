## Đáp Án Lựa Chọn: Phương Án B

**Lý do Phương án B phát huy hiệu quả tối ưu:** Phương án này đáp ứng xuất sắc cấu trúc chuẩn của một Prompt kỹ thuật (5 thành phần), đặc biệt phù hợp khi xây dựng các luồng xử lý chặt chẽ trong kiến trúc backend như mô hình MVC.

* **Vai trò (Role):** *"Đóng vai Senior Java Developer"* – Thiết lập tiêu chuẩn đầu ra ở mức chuyên gia, giúp mã nguồn được tối ưu về mặt hiệu suất và tuân thủ các nguyên tắc Lập trình hướng đối tượng (OOP).  
* **Nhiệm vụ (Task):** *"Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng"* – Xác định mục tiêu cốt lõi một cách trực diện.  
* **Ngữ cảnh (Context):** *"Hệ thống E-commerce, cần validate trước khi gửi API thanh toán"* – Giúp AI hiểu rõ vị trí của đoạn code trong hệ thống, từ đó tránh việc sinh ra các log dư thừa hoặc cách xử lý không phù hợp với luồng gọi API.  
* **Ràng buộc (Constraint):** *"Dùng Java 17, triển khai thuật toán Luhn, ném ra ngoại lệ IllegalArgumentException nếu thẻ rỗng hoặc chứa chữ cái"* – Đây là yếu tố quan trọng nhất. Việc chỉ định rõ version ngôn ngữ và cơ chế kiểm soát ngoại lệ đảm bảo code có thể nhúng trực tiếp vào dự án mà không gây lỗi biên dịch hay phá vỡ logic xử lý lỗi chung.  
* **Định dạng đầu ra (Format):** *"Chỉ trả về mã nguồn Java trong một code block, không giải thích"* – Tiết kiệm thời gian đọc hiểu và tiện lợi khi sao chép trực tiếp vào IDE hoặc các công cụ hỗ trợ sinh mã.

## **Phân Tích Lỗ Hổng & Rủi Ro Của Các Phương Án Còn Lại**

**1\. Phương án A: Thiếu ràng buộc và thiếu ngữ cảnh**

* **Prompt:** *"Viết cho tôi một class Java tên là PaymentValidator để kiểm tra số thẻ tín dụng bằng thuật toán Luhn. Code ngắn gọn thôi nhé."*  
* **Lỗ hổng:** Mệnh lệnh "Code ngắn gọn thôi nhé" là một chỉ thị mơ hồ. Khác với các thành phần giao diện, logic xử lý thanh toán cần sự chặt chẽ, không ưu tiên sự ngắn gọn nếu nó đánh đổi bằng tính an toàn.  
* **Rủi ro:** Do không có ràng buộc đầu vào, AI có thể bỏ qua hoàn toàn các bước validate cơ bản (như xử lý chuỗi rỗng `null`, chuỗi chứa ký tự lạ), dẫn đến lỗi runtime (ví dụ: `NullPointerException`) khi tích hợp vào dự án. AI cũng không được giới hạn phiên bản Java, có thể sử dụng các API lỗi thời hoặc không tương thích với môi trường dự án hiện tại.

**2\. Phương án C: Sai lệch ngữ cảnh và vi phạm bảo mật**

* **Prompt:** *"Tôi cần một đoạn code kiểm tra thẻ tín dụng. Hãy viết bằng Java và sinh thêm cả database SQL để lưu thông tin thẻ. Nhớ hướng dẫn tôi cách cài đặt database và kết nối JDBC luôn nhé."*  
* **Lỗ hổng (Scope Creep):** Yêu cầu AI làm quá nhiều việc không liên quan đến mục tiêu cốt lõi (kiểm tra thuật toán Luhn). Việc mở rộng phạm vi sang cơ sở dữ liệu làm loãng trọng tâm của class.  
* **Rủi ro vi phạm bảo mật:** Yêu cầu tạo bảng SQL để "lưu thông tin thẻ" là một lỗ hổng thiết kế hệ thống nghiêm trọng. Trong thực tế, việc lưu trữ số thẻ tín dụng nguyên bản vi phạm các tiêu chuẩn bảo mật quốc tế (như PCI-DSS).  
* **Rủi ro ảo tưởng (Hallucination):** Khi bị ép phải hướng dẫn cài đặt DB, thiết kế bảng và viết kết nối JDBC trong cùng một luồng, AI rất dễ sinh ra các đoạn code kết nối giả định, sử dụng sai thông tin đăng nhập, hoặc gọi các thư viện không tồn tại, khiến đoạn code trả về trở nên vô dụng đối với module `PaymentValidator`.

