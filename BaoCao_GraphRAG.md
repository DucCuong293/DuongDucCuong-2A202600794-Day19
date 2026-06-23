# BÁO CÁO KẾT QUẢ THỰC HÀNH LAB 19 — XÂY DỰNG HỆ THỐNG GRAPHRAG

## 1. Giới thiệu & Mục tiêu
Bài thực hành Lab 19 tập trung vào việc xây dựng một pipeline **GraphRAG** hoàn chỉnh từ kho dữ liệu văn bản thô (dataset gồm các tài liệu về xe điện và công nghệ) và tiến hành so sánh đối chứng trực tiếp với hệ thống **Flat RAG** truyền thống dựa trên độ tương đồng Vector.

Hệ thống được thiết lập chạy cục bộ (local) trên Windows, kết nối đến **OpenAI API (gpt-4o-mini & text-embedding-3-small)** để trích xuất thực thể, quan hệ và trả lời truy vấn.

---

## 2. Kết quả xây dựng Đồ thị Tri thức (Knowledge Graph)
Hệ thống đã thực hiện phân nhỏ tài liệu văn bản (chunks), gửi dữ liệu đến OpenAI để trích xuất các bộ ba quan hệ `(Chủ thể, Mối quan hệ, Đối tượng)`. 

* **Số lượng tài liệu xử lý (MAX_DOCS)**: 3 tài liệu lớn (đã được chia nhỏ thành 27 chunks).
* **Số lượng bộ ba quan hệ thô trích xuất được**: 321 bộ ba.
* **Số lượng thực thể sau khi gộp/khử trùng lặp (Deduplication)**: 300 thực thể chuẩn hóa (từ 317 dạng từ bề mặt).
* **Số lượng nút (Nodes)**: 300 nút thực thể.
* **Số lượng cạnh (Edges)**: 321 cạnh quan hệ.

Sơ đồ mạng lưới 25 thực thể có số bậc kết nối (degree) cao nhất đã được tự động lưu lại:

![Sơ đồ Đồ thị Tri thức (Knowledge Graph)](knowledge_graph.png)

*Các thực thể kết nối mạnh nhất được phát hiện:*
1. **NVIDIA** (135 kết nối)
2. **NVIDIA Corporation** (23 kết nối)
3. **BloombergNEF** (15 kết nối)
4. **battery components** (10 kết nối)
5. **EVO Report 2024** (9 kết nối)

---

## 3. Bảng So sánh Đối chứng Câu trả lời (GraphRAG vs. Flat RAG)

| Câu hỏi | Kết quả GraphRAG | Kết quả Flat RAG | Phân tích lý do |
| :--- | :--- | :--- | :--- |
| **Q1: How does the EV sector connect to charging infrastructure and government policy?** | **Đầy đủ, mạch lạc**: Chỉ ra sự tác động qua lại giữa tỷ lệ mua xe điện và nhu cầu sạc; định giá thị trường trạm sạc đạt $242B đến năm 2050; nhấn mạnh vai trò thúc đẩy của luật lệ giảm phát thải. | **Chính xác nhưng ngắn**: Tập trung vào việc các trạm sạc tại công sở/công cộng tăng lượng mua xe, nhắc đến các chính sách ưu đãi mua sạc. | Cả hai đều trả lời tốt vì chủ đề này được nhắc trực tiếp trong nhiều đoạn văn bản riêng lẻ. |
| **Q2: Which companies are mentioned in relation to EV market growth, and how are they connected?** | **Hoàn hảo (Multi-hop)**: Liên kết được **NVIDIA**, **Lucid** và **IM Motors**. Giải thích rõ NVIDIA cung cấp công nghệ AI/Auto cho Lucid (Mỹ) và IM Motors (Trung Quốc) phát triển xe điện. | **Thất bại hoàn toàn**: Trả lời `"I don't have enough information."` | **Ưu thế tuyệt đối của GraphRAG**: Do thông tin về NVIDIA và Lucid/IM Motors nằm ở các tài liệu khác nhau, Flat RAG không thể tìm thấy chúng trong cùng một ngữ cảnh tìm kiếm vector. GraphRAG giải quyết được nhờ đi qua các nút kết nối. |
| **Q3: What financial trends or sentiments are associated with renewable energy investments?** | Không có thông tin trong dữ liệu nạp. | Không có thông tin trong dữ liệu nạp. | Cả hai đều phản hồi an toàn và chính xác về việc thiếu thông tin. |
| **Q4: How do government incentives relate to EV adoption across regions?** | **Khá tốt**: Suy luận gián tiếp từ sự tác động của chính sách chính phủ lên hạ tầng sạc, gián tiếp thúc đẩy adoption. | **Rất chi tiết**: Đưa ra số liệu cụ thể về tỷ lệ sử dụng xe điện tại các bang có quy định không phát thải (ZEV) so với bang không có. | Flat RAG tìm kiếm tốt hơn ở đây do thông tin so sánh số liệu nằm tập trung hoàn toàn trong một đoạn văn bản thô cụ thể. |

---

## 4. Kết luận & Đánh giá (Key Takeaways)
1. **GraphRAG chiến thắng ở khả năng liên kết đa nguồn (Cross-document/Multi-hop)**: Khi câu hỏi yêu cầu tổng hợp mối quan hệ giữa các thực thể xuất hiện rải rác trong tài liệu (như Câu 2), Flat RAG hoàn toàn không hoạt động, trong khi GraphRAG đưa ra câu trả lời cực kỳ chính xác.
2. **Flat RAG chiến thắng ở khả năng trích xuất số liệu chi tiết (Detailed metrics)**: Với các thông tin thống kê tập trung trong một đoạn văn, Flat RAG đọc được ngữ cảnh thô chi tiết hơn là việc GraphRAG cố chuyển hóa nó thành các nút đồ thị tối giản.
3. **Kiến trúc tối ưu**: Hướng đi đúng đắn nhất trong thực tế là sự kết hợp **Hybrid (Vector + Graph)**: Sử dụng Vector Index để tìm các tài liệu thô liên quan, sau đó mở rộng ngữ cảnh bằng việc duyệt đồ thị xung quanh các thực thể chính để trả lời đầy đủ nhất.
