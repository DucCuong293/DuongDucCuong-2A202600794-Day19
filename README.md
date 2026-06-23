# Lab Day 19 — Building a GraphRAG System

**Học viên:** Dương Đức Cường  
**Mã số sinh viên:** 2A202600794  
**Trường:** VinUniversity  
**Lớp:** AICB - Phase 2 - Track 2 - Tuần 4  

Dự án này chứa toàn bộ mã nguồn, dữ liệu thực nghiệm và báo cáo kết quả thực hành xây dựng hệ thống **GraphRAG** (Retrieval-Augmented Generation dựa trên Đồ thị tri thức) cục bộ và so sánh đối chứng với **Flat RAG** truyền thống.

---

## 1. Các thành phần chính trong thư mục
*   **[graphrag_lab.ipynb](graphrag_lab.ipynb)**: File Notebook chính chứa toàn bộ mã nguồn của bài Lab, đã được sửa lỗi chạy cục bộ và chạy thành công 100% tất cả các cell.
*   **[BaoCao_GraphRAG.md](BaoCao_GraphRAG.md)**: Báo cáo chi tiết bằng tiếng Việt phân tích ưu/nhược điểm và đối chiếu kết quả trả lời 4 câu hỏi kiểm tra giữa GraphRAG và Flat RAG.
*   **[knowledge_graph.png](knowledge_graph.png)**: Ảnh sơ đồ mạng lưới 25 thực thể kết nối mạnh nhất (top degree entities) được tự động trích xuất và vẽ bằng thư viện NetworkX.
*   **[dataset/](dataset/)**: Thư mục chứa 70 tài liệu văn bản thô dùng để xây dựng đồ thị tri thức.
*   **[.gitignore](.gitignore)**: Tệp cấu hình bỏ qua các file nhạy cảm chứa API Key cá nhân (`.env`) và môi trường ảo (`.venv/`).

---

## 2. Công việc đã thực hiện hoàn thành
1.  **Thiết lập môi trường local**: Tạo môi trường ảo Python `.venv` cục bộ và cài đặt đầy đủ các thư viện phụ thuộc (`networkx`, `openai`, `langextract`, `matplotlib`, `neo4j`...).
2.  **Tương thích hóa mã nguồn**:
    *   Chuyển cấu hình `LLM_PROVIDER` sang sử dụng **OpenAI** (`gpt-4o-mini` và `text-embedding-3-small`) sử dụng API Key trong file `.env` cục bộ.
    *   Loại bỏ các lệnh Linux của Google Colab (như `!unzip`, `!apt-get`, `!curl`), thay thế bằng mã nguồn Python thuần để chạy mượt mà trên Windows.
    *   Sửa lỗi treo luồng đồ họa bằng cách cấu hình `matplotlib` sử dụng backend không tương tác (`matplotlib.use('Agg')`), giúp lưu tệp đồ thị `knowledge_graph.png` thành công khi chạy ngầm.
3.  **Tự động thực thi và kiểm thử**: Viết script chạy tự động toàn bộ 36 cells của notebook và lưu lại toàn bộ các log và kết quả trực quan vào tệp notebook gốc.

---

## 3. Tóm tắt kết quả so sánh đối chứng (GraphRAG vs. Flat RAG)

*   **Khả năng trả lời câu hỏi liên kết đa nguồn (Multi-hop)**:
    *   *Ví dụ ở Câu 2:* Khi hỏi về mối quan hệ giữa các công ty liên quan tới sự tăng trưởng của xe điện (NVIDIA, Lucid, IM Motors).
    *   **GraphRAG**: Trả lời xuất sắc và chính xác nhờ duyệt theo các cạnh quan hệ trên đồ thị thực thể (chỉ ra NVIDIA cung cấp công nghệ AI/Auto cho Lucid và IM Motors).
    *   **Flat RAG**: Thất bại hoàn toàn và trả về `"I don't have enough information."` do các thông tin này nằm rải rác ở các tài liệu khác nhau và không cùng nằm chung trong một đoạn văn ngắn để tìm kiếm tương đồng vector.
*   **Khả năng trích xuất số liệu chi tiết (Detailed metrics)**:
    *   *Ví dụ ở Câu 4:* Khi hỏi về mối quan hệ giữa chính sách hỗ trợ và việc sử dụng xe điện giữa các vùng.
    *   **Flat RAG**: Cho ra câu trả lời chi tiết hơn với các số liệu phần trăm rõ ràng vì nó tìm trực tiếp được đoạn văn bản thô chứa các thống kê này.
    *   **GraphRAG**: Chỉ đưa ra các suy luận gián tiếp dựa trên các thực thể.
*   **Kết luận**: Mô hình lý tưởng trong thực tế là sự kết hợp **Hybrid (Vector + Graph)** để tận dụng tối đa thế mạnh của cả hai phương pháp.

---

## 4. Hướng dẫn chạy chương trình cục bộ
Nếu muốn chạy lại notebook trên máy cá nhân, bạn thực hiện các bước sau:
1.  Đảm bảo đã tạo file `.env` ở thư mục gốc chứa khóa OpenAI:
    ```env
    OPENAI_API_KEY=your-openai-api-key-here
    ```
2.  Kích hoạt môi trường ảo và chạy notebook:
    *   **Kích hoạt venv (Windows)**:
        ```powershell
        .venv\Scripts\activate
        ```
    *   **Chạy Jupyter Notebook**:
        ```bash
        jupyter notebook graphrag_lab.ipynb
        ```
