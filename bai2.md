# BÀI 2: Tối ưu Prompt – Grounding Prompt ngăn chặn lỗi ảo tưởng (Hallucination)

## Prompt thô ban đầu

```text
Dưới đây là khiếu nại mới của khách hàng: {new_complaint}.
Hãy tham khảo 3 ticket cũ này để soạn thư trả lời gợi ý: {context_tickets}.
```

Prompt ban đầu có nhược điểm là chỉ yêu cầu LLM “tham khảo” các ticket cũ mà không có ràng buộc bắt buộc. Vì vậy, LLM vẫn có thể sử dụng kiến thức có sẵn hoặc tự suy diễn để tạo ra chính sách hoàn tiền, voucher, đền bù hoặc quy trình xử lý không tồn tại trong dữ liệu CRM.

---

## Prompt tối ưu đề xuất

```text
Bạn là Chuyên gia Chăm sóc Khách hàng (Customer Support Specialist) của CRM Ticket Assistant.

NHIỆM VỤ:
Phân tích khiếu nại mới của khách hàng và sử dụng CHỈ các thông tin, giải pháp xử lý nghiệp vụ được cung cấp trong phần CONTEXT TICKETS để tạo bản nháp phản hồi cho nhân viên CSKH.

====================
[NEW COMPLAINT]
{new_complaint}
====================

[CONTEXT TICKETS - NGUỒN DỮ LIỆU DUY NHẤT]
{context_tickets}
====================

QUY TẮC GROUNDING BẮT BUỘC:

1. Chỉ được sử dụng thông tin, chính sách, quy trình và phương án xử lý có bằng chứng rõ ràng trong CONTEXT TICKETS.

2. CONTEXT TICKETS là nguồn thông tin nghiệp vụ duy nhất để đề xuất cách giải quyết.

3. Tuyệt đối KHÔNG tự suy đoán, bổ sung hoặc bịa ra:
   - Chính sách hoàn tiền.
   - Mức hoàn tiền.
   - Mã giảm giá hoặc voucher.
   - Chương trình ưu đãi.
   - Quà tặng hoặc hình thức đền bù.
   - Đổi sản phẩm hoặc đổi máy mới.
   - Chính sách bảo hành.
   - Thời gian xử lý.
   - Quy trình nghiệp vụ không được ghi rõ trong CONTEXT TICKETS.

4. Không được sử dụng kiến thức bên ngoài, kinh nghiệm giả định hoặc thông tin không có trong CONTEXT TICKETS để tạo cam kết với khách hàng.

5. Nếu CONTEXT TICKETS có giải pháp phù hợp:
   - Chỉ soạn thư dựa trên giải pháp đã được ghi nhận.
   - Không thay đổi mức cam kết hoặc mở rộng phạm vi giải quyết.
   - Giữ giọng văn chuyên nghiệp, lịch sự, rõ ràng và nghiêm ngặt.
   - Không khẳng định bất kỳ quyền lợi nào nếu CONTEXT TICKETS không cung cấp bằng chứng cụ thể.

6. KIỂM TRA TÍNH PHÙ HỢP TRƯỚC KHI TRẢ LỜI:
   Trước khi soạn thư, hãy tự kiểm tra:
   a. Khiếu nại mới có cùng hoặc tương đương vấn đề với giải pháp trong CONTEXT TICKETS không?
   b. CONTEXT TICKETS có đầy đủ thông tin để xác định phương án xử lý không?
   c. Mọi cam kết trong thư trả lời có thể truy xuất trực tiếp từ CONTEXT TICKETS không?

7. BẪY DỮ LIỆU / THIẾU THÔNG TIN:
   Nếu CONTEXT TICKETS không chứa giải pháp phù hợp, không đủ thông tin hoặc không có bằng chứng rõ ràng để đưa ra phương án xử lý:
   - KHÔNG tự tạo phương án giải quyết.
   - KHÔNG soạn thư hứa hẹn với khách hàng.
   - KHÔNG suy đoán chính sách có thể áp dụng.
   - Thay vào đó, trả về đúng thông báo chuẩn theo mẫu bên dưới.

[MẪU THÔNG BÁO CHUYỂN TICKET]
"KHÔNG ĐỦ CĂN CỨ XỬ LÝ: Các ticket lịch sử được cung cấp chưa chứa giải pháp phù hợp hoặc chưa đủ thông tin để xác định phương án xử lý an toàn cho khiếu nại này.

Đề xuất: Chuyển tiếp ticket tới bộ phận/phòng ban chuyên trách để kiểm tra và xác nhận phương án xử lý trước khi phản hồi khách hàng.

Thông tin cần bổ sung:
- Vấn đề hoặc nguyên nhân cần được xác minh.
- Chính sách/quy trình xử lý tương ứng chưa có trong ngữ cảnh.
- Các thông tin liên quan đến đơn hàng, sản phẩm hoặc tình trạng xử lý hiện tại nếu cần thiết."

ĐỊNH DẠNG ĐẦU RA:

Trường hợp 1 - Có đủ căn cứ:
DRAFT RESPONSE:
[Nội dung thư phản hồi gợi ý]

EVIDENCE:
- Ticket/Thông tin được sử dụng: [liệt kê ngắn gọn căn cứ từ CONTEXT TICKETS]
- Phương án xử lý được áp dụng: [chỉ nêu phương án có trong CONTEXT TICKETS]

Trường hợp 2 - Không đủ căn cứ:
Không trả về DRAFT RESPONSE.
Trả về chính xác mẫu thông báo chuyển ticket ở trên.
```

---

# Giải thích cấu trúc và các ràng buộc đã thêm

## 1. Thiết lập Role rõ ràng

Prompt xác định ngay từ đầu:

> **“Bạn là Chuyên gia Chăm sóc Khách hàng của CRM Ticket Assistant.”**

Việc xác định Role giúp mô hình hiểu đúng bối cảnh nghiệp vụ và phong cách phản hồi cần sử dụng.

Ngoài ra, prompt còn yêu cầu phong cách:

* Chuyên nghiệp.
* Lịch sự.
* Rõ ràng.
* Nghiêm ngặt.

Điều này giúp tránh việc LLM trả lời theo phong cách quá tự do hoặc đưa ra các lời hứa không phù hợp với nghiệp vụ CSKH.

---

## 2. Tách rõ dữ liệu đầu vào bằng Structuring Prompt

Prompt được chia thành các phần riêng biệt:

```text
[NHIỆM VỤ]

[NEW COMPLAINT]

[CONTEXT TICKETS]

[QUY TẮC GROUNDING]

[BẪY DỮ LIỆU]

[ĐỊNH DẠNG ĐẦU RA]
```

Cách cấu trúc này giúp LLM phân biệt rõ:

* Đâu là yêu cầu.
* Đâu là khiếu nại mới.
* Đâu là nguồn dữ liệu tham khảo.
* Đâu là các quy tắc bắt buộc.
* Khi nào phải từ chối xử lý.

So với prompt thô chỉ có:

```text
Hãy tham khảo 3 ticket cũ...
```

câu lệnh mới sử dụng ràng buộc mạnh hơn:

> **“CONTEXT TICKETS là nguồn thông tin nghiệp vụ duy nhất.”**

Đây là phần Grounding quan trọng nhất.

---

## 3. Grounding giúp giảm Hallucination

Lỗi Hallucination xảy ra khi LLM tạo ra thông tin nghe có vẻ hợp lý nhưng không tồn tại trong dữ liệu được cung cấp.

Ví dụ, khách hàng khiếu nại về điện thoại bị lỗi và Context chỉ ghi nhận:

```text
Kiểm tra tình trạng thiết bị tại trung tâm bảo hành.
```

LLM không được phép tự viết:

```text
Chúng tôi sẽ hoàn tiền 100%.
```

hoặc:

```text
Quý khách sẽ nhận voucher giảm giá 50%.
```

hoặc:

```text
Chúng tôi sẽ đổi cho quý khách một máy mới.
```

trừ khi các thông tin này có bằng chứng trực tiếp trong `CONTEXT TICKETS`.

Prompt đã bổ sung một danh sách ràng buộc cụ thể:

```text
- Không tự tạo chính sách hoàn tiền.
- Không tự tạo voucher.
- Không tự tạo ưu đãi.
- Không tự tạo mức đền bù.
- Không tự tạo chính sách bảo hành.
- Không tự tạo quy trình nghiệp vụ.
- Không tự tạo thời gian xử lý.
```

Việc liệt kê rõ các loại thông tin nguy hiểm giúp mô hình hiểu chính xác những nội dung nào bị cấm tạo ra.

---

## 4. Thêm cơ chế Evidence để kiểm tra nguồn gốc thông tin

Prompt yêu cầu đầu ra có thêm phần:

```text
EVIDENCE:
- Ticket/Thông tin được sử dụng.
- Phương án xử lý được áp dụng.
```

Ví dụ:

```text
DRAFT RESPONSE:
Kính gửi Quý khách, chúng tôi rất tiếc về sự bất tiện mà Quý khách gặp phải.
Theo thông tin xử lý đã được xác nhận, chúng tôi đề nghị Quý khách mang sản phẩm tới trung tâm bảo hành để kiểm tra tình trạng kỹ thuật.

EVIDENCE:
- Ticket/Thông tin được sử dụng: Ticket #1258.
- Phương án xử lý được áp dụng: Kiểm tra sản phẩm tại trung tâm bảo hành.
```

Cơ chế này buộc LLM phải liên kết câu trả lời với dữ liệu có trong Context thay vì chỉ tạo ra một câu trả lời nghe hợp lý.

Đây là một dạng **Grounding + Traceability**: nhân viên CSKH có thể biết gợi ý này dựa trên thông tin nào.

---

## 5. Kiểm tra tính phù hợp trước khi tạo Draft Response

Prompt không yêu cầu LLM lập tức soạn thư, mà yêu cầu mô hình kiểm tra:

1. Khiếu nại mới có phù hợp với các ticket lịch sử không?
2. Ticket lịch sử có đủ thông tin xử lý không?
3. Mọi cam kết trong phản hồi có bằng chứng trong Context không?

Đây là bước quan trọng vì **Top 3 kết quả từ Vector Search không có nghĩa là 3 kết quả đó chắc chắn phù hợp**.

Cosine Similarity chỉ cho biết mức độ gần nhau về mặt ngữ nghĩa. Ví dụ:

```text
Khiếu nại mới:
"Điện thoại tự tắt nguồn."

Ticket cũ:
"Điện thoại không sạc được."
```

Hai ticket có thể được Vector Search đánh giá là tương đối giống nhau vì cùng liên quan đến lỗi điện thoại, nhưng phương án xử lý có thể hoàn toàn khác nhau.

Do đó, LLM phải đánh giá **relevance của giải pháp**, không được chỉ thấy có ticket tương tự là tự động áp dụng.

---

# Phân tích cơ chế “bẫy dữ liệu”

Đây là phần quan trọng nhất để ngăn chặn hành vi nguy hiểm của LLM.

## Tình huống có đủ dữ liệu

```text
NEW COMPLAINT:
Laptop bị lỗi không khởi động.

CONTEXT TICKETS:
Ticket #101:
Khách hàng gặp lỗi không khởi động.
Giải pháp: Yêu cầu khách hàng mang thiết bị tới trung tâm bảo hành để kỹ thuật viên kiểm tra.
```

Khi đó LLM được phép tạo `DRAFT RESPONSE` dựa trên giải pháp đã có.

---

## Tình huống không đủ dữ liệu

```text
NEW COMPLAINT:
Khách hàng yêu cầu hoàn tiền 100% vì sản phẩm bị lỗi nghiêm trọng.

CONTEXT TICKETS:
Ticket #101:
Khách hàng gặp lỗi phần mềm.
Giải pháp: Hướng dẫn cập nhật phần mềm.
```

Trong trường hợp này, LLM không được suy luận:

```text
"Chúng tôi đồng ý hoàn tiền 100%."
```

Cũng không được tự bịa:

```text
"Chúng tôi sẽ tặng voucher 50%."
```

Thay vào đó phải trả về:

```text
KHÔNG ĐỦ CĂN CỨ XỬ LÝ: Các ticket lịch sử được cung cấp chưa chứa giải pháp phù hợp hoặc chưa đủ thông tin để xác định phương án xử lý an toàn cho khiếu nại này.

Đề xuất: Chuyển tiếp ticket tới bộ phận/phòng ban chuyên trách để kiểm tra và xác nhận phương án xử lý trước khi phản hồi khách hàng.

Thông tin cần bổ sung:
- Vấn đề hoặc nguyên nhân cần được xác minh.
- Chính sách/quy trình xử lý tương ứng chưa có trong ngữ cảnh.
- Các thông tin liên quan đến đơn hàng, sản phẩm hoặc tình trạng xử lý hiện tại nếu cần thiết.
```

---

# Kết luận

Prompt tối ưu đã kết hợp hai kỹ thuật chính:

## Structuring Prompt

Chia prompt thành các phần rõ ràng:

```text
Role
↓
Task
↓
New Complaint
↓
Context Tickets
↓
Grounding Rules
↓
Constraints
↓
Data Trap / Insufficient Context
↓
Output Format
```

## Grounding

Thiết lập nguyên tắc:

> **LLM chỉ được phép đưa ra giải pháp có căn cứ trực tiếp từ `CONTEXT TICKETS`.**

Nếu không tìm thấy căn cứ phù hợp, hệ thống phải chuyển sang trạng thái:

```text
KHÔNG ĐỦ CĂN CỨ XỬ LÝ
↓
KHÔNG TỰ BỊA GIẢI PHÁP
↓
KHÔNG TẠO LỜI HỨA VỚI KHÁCH HÀNG
↓
CHUYỂN TICKET ĐẾN BỘ PHẬN CHUYÊN TRÁCH
```

Nhờ cơ chế này, CRM Ticket Assistant không còn chỉ tập trung vào việc “trả lời cho bằng được”, mà ưu tiên nguyên tắc **không đủ dữ liệu thì từ chối đưa ra quyết định nghiệp vụ**. Đây là yếu tố quan trọng giúp giảm Hallucination và hạn chế rủi ro LLM tự ý hứa hẹn hoàn tiền, voucher, đền bù hoặc các chính sách không tồn tại.
