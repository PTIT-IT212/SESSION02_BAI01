
## BÀI 1: Phân tích & Lựa chọn (Lựa chọn công cụ tối ưu & Hạn chế chuyển đổi ngữ cảnh)

### Đáp án lựa chọn

**Phương án C**

---

### Phân tích lý do Phương án C là tối ưu nhất

Phương án C phân bổ công cụ AI dựa trên **đặc thù và phạm vi ngữ cảnh** của từng tác vụ, tối ưu cả về chất lượng đầu ra lẫn năng suất lập trình:

| Tác vụ | Công cụ được chọn | Lý do |
|--------|-------------------|-------|
| **Viết tài liệu API** | Web Chat (ChatGPT/Claude) | Tài liệu API là văn bản thuần túy, không phụ thuộc vào codebase. Web Chat có khả năng lập luận ngôn ngữ tự nhiên tốt, Context Window rộng đủ để xử lý toàn bộ bản thảo tài liệu mà không cần truy cập repository. |
| **Refactor lớp Book (4 file)** | Agentic/Repository-wide Assistant | Tác vụ cần phân tích đồng bộ trên nhiều file (`Book.java`, `BookService.java`, `BookController.java`, `BookRepository.java`). Agentic Assistant có khả năng đọc toàn bộ repository, hiểu mối quan hệ phụ thuộc giữa các file, và cập nhật đồng bộ — điều mà Inline Completion không làm được. |
| **Sửa lỗi cú pháp nhỏ** | Inline Code Assistant (Copilot) | Sửa lỗi thiếu `;` hay sai kiểu dữ liệu tại một dòng cụ thể là tác vụ "tại chỗ", cần độ trễ thấp và không cần ngữ cảnh rộng. Inline Completion đáp ứng hoàn hảo. |

**Tối ưu Context Window & hạn chế Context Switching:**
- Mỗi công cụ được giao đúng loại tác vụ phù hợp với khả năng, tránh lãng phí Context Window.
- Không phải sao chép qua lại giữa IDE và trình duyệt cho các tác vụ code (giảm Context Switching).
- Tài liệu API vốn là văn bản, dùng Web Chat là tự nhiên nhất.

---

### Nhược điểm của các phương án còn lại

**Phương án A (Web Chat cho cả 3 tác vụ):**
- **Context Switching nghiêm trọng:** Lập trình viên phải liên tục copy-paste giữa IDE và trình duyệt, gây gián đoạn luồng tư duy.
- **Mất ngữ cảnh dự án:** Web Chat không có quyền truy cập repository, không thể hiểu được mối quan hệ giữa 4 file `Book*.java`. Mỗi lần paste, lập trình viên phải cung cấp lại ngữ cảnh → lãng phí Context Window.
- **Dễ xảy ra lỗi đồng bộ:** Khi refactor, Web Chat dễ bỏ sót file hoặc tạo code không khớp với codebase thực tế.
- **Phản hồi chậm cho lỗi nhỏ:** Với lỗi thiếu `;`, dùng Web Chat là "dùng dao mổ trâu giết gà", gây chậm trễ không cần thiết.

**Phương án B (Inline Completion cho cả 3 tác vụ):**
- **Không phù hợp cho tài liệu API:** Inline Completion được thiết kế để hoàn thành code, không có khả năng viết tài liệu Markdown dài, có cấu trúc.
- **Không thể refactor đa file:** Inline Completion chỉ hoạt động trong phạm vi file hiện tại, không thể phân tích và đồng bộ hóa thay đổi trên 4 file cùng lúc. Đây là giới hạn cốt lõi của công cụ này.
- **Thiếu khả năng lập luận tổng thể:** Các gợi ý inline thường chỉ dựa trên vài dòng lân cận, không đủ ngữ cảnh để hiểu toàn bộ kiến trúc lớp `Book`.

---

### Kết luận

Phương án C thể hiện nguyên tắc: **"Đúng công cụ cho đúng việc"** — phân bổ dựa trên phạm vi ngữ cảnh cần thiết, hạn chế tối đa Context Switching, và tận dụng tối ưu Context Window của từng loại AI Assistant.
