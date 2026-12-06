# Cấu Trúc Phân Rã Công Việc (WBS) Và Từ Điển WBS

- **Tên đề tài NCKH:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Giảng viên hướng dẫn:** Đỗ Cường
- **Tài liệu thuộc nhiệm vụ:** Task 01 - Xác định phạm vi dự án từ đề tài NCKH

---

## 1. Sơ Đồ Cây WBS (3 Cấp)

```text
1.0 Hệ thống AI Agent phân tích xu hướng ngành nghề cho HS THPT và Sinh viên
├── 1.1 Khởi tạo và Quản lý dự án
│   ├── 1.1.1 Xác định mục tiêu, tuyên bố phạm vi và lập kế hoạch tổng thể
│   ├── 1.1.2 Thiết lập môi trường làm việc nhóm (GitHub, Trello/Notion) và quy chuẩn code
│   └── 1.1.3 Giám sát tiến độ, quản lý rủi ro và kiểm soát thay đổi phạm vi
├── 1.2 Nghiên cứu tổng quan và Phân tích yêu cầu
│   ├── 1.2.1 Khảo sát thực trạng hướng nghiệp và nghiên cứu các mô hình AI Agent liên quan
│   ├── 1.2.2 Thu thập yêu cầu người dùng (HS THPT, Sinh viên) và viết đặc tả SRS
│   └── 1.2.3 Thiết kế kiến trúc hệ thống, cơ sở dữ liệu và luồng hội thoại Agent
├── 1.3 Thu thập và Xử lý dữ liệu xu hướng ngành nghề
│   ├── 1.3.1 Xây dựng công cụ thu thập dữ liệu tuyển dụng và danh mục ngành đào tạo
│   ├── 1.3.2 Làm sạch, chuẩn hóa và gán nhãn dữ liệu theo 15 nhóm ngành nghề
│   └── 1.3.3 Tạo vector embedding và nạp dữ liệu vào Vector Database
├── 1.4 Phát triển lõi AI Agent và Backend API
│   ├── 1.4.1 Xây dựng các công cụ (Tools) phân tích xu hướng và đối chiếu kỹ năng (Skill Gap)
│   ├── 1.4.2 Lập trình điều phối AI Agent (RAG + Reasoning) cho luồng THPT và Sinh viên
│   └── 1.4.3 Phát triển RESTful API kết nối dữ liệu và phiên hội thoại
├── 1.5 Thiết kế UI/UX và Phát triển Frontend Web
│   ├── 1.5.1 Thiết kế Wireframe và giao diện mẫu (UI/UX Prototype)
│   ├── 1.5.2 Xây dựng Dashboard trực quan hóa biểu đồ xu hướng ngành nghề
│   └── 1.5.3 Xây dựng giao diện nhập hồ sơ năng lực, khung chat AI và tích hợp API
└── 1.6 Kiểm thử, Đánh giá thực nghiệm và Đóng gói NCKH
    ├── 1.6.1 Lập kế hoạch kiểm thử và thực thi kiểm thử chức năng, hiệu năng hệ thống
    ├── 1.6.2 Triển khai khảo sát thực nghiệm trên tối thiểu 50 HS THPT và Sinh viên
    └── 1.6.3 Hoàn thiện báo cáo khoa học NCKH, slide thuyết trình và đóng gói bàn giao
```

---

## 2. Bảng Từ Điển WBS (WBS Dictionary)
| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến | Phụ trách chính |
| :---: | :--- | :--- | :--- | :--- |
| **1.1.1** | Xác định mục tiêu, phạm vi và kế hoạch | Xây dựng tôn chỉ dự án, mục tiêu SMART, tuyên bố phạm vi In/Out-Scope và lịch trình 12 tuần. | Bộ tài liệu phạm vi dự án (`01` đến `04`) và kế hoạch tiến độ. | Nguyễn Hữu Hồng Sơn |
| **1.1.2** | Thiết lập môi trường làm việc nhóm | Cấu hình kho GitHub phân nhánh theo quy chuẩn, thiết lập bảng theo dõi công việc và quy tắc commit. | Kho GitHub `nhom02-66httt1` hoạt động chuẩn quy trình. | Nguyễn Hữu Hồng Sơn |
| **1.1.3** | Giám sát tiến độ, rủi ro và phạm vi | Tổ chức họp tuần, cập nhật sổ theo dõi rủi ro và xử lý các yêu cầu thay đổi phạm vi (Change Request). | Biên bản họp tuần, sổ rủi ro và nhật ký thay đổi phạm vi. | Nguyễn Quang Thực |
| **1.2.1** | Nghiên cứu tổng quan & mô hình liên quan | Tổng hợp tài liệu khoa học về hệ thống gợi ý hướng nghiệp, kiến trúc AI Agent và RAG. | Chương tổng quan nghiên cứu trong báo cáo NCKH. | Nguyễn Đức Tùng Lâm |
| **1.2.2** | Thu thập yêu cầu & viết đặc tả SRS | Khảo sát nhu cầu thực tế của học sinh THPT và sinh viên; mô hình hóa Use Case và đặc tả yêu cầu chức năng. | Tài liệu đặc tả yêu cầu phần mềm (SRS). | Nguyễn Tuấn Dũng |
| **1.2.3** | Thiết kế kiến trúc hệ thống & CSDL | Thiết kế sơ đồ kiến trúc tổng thể, lược đồ CSDL quan hệ, cấu trúc Vector DB và luồng điều phối Agent. | Tài liệu thiết kế kiến trúc hệ thống và lược đồ ERD. | Nguyễn Đức Tùng Lâm |
| **1.3.1** | Xây dựng công cụ thu thập dữ liệu | Viết script thu thập dữ liệu mô tả công việc, kỹ năng, mức lương từ các nguồn công khai và danh mục ngành học. | Bộ mã nguồn crawler/scraper và tập dữ liệu thô ban đầu. | Nguyễn Đức Tùng Lâm |
| **1.3.2** | Làm sạch, chuẩn hóa và gán nhãn dữ liệu | Loại bỏ bản ghi trùng lặp, chuẩn hóa tên kỹ năng/ngành nghề và phân loại thành 15 nhóm ngành chuẩn. | Bộ dữ liệu sạch >= 5.000 bản ghi định dạng JSON/CSV. | Nguyễn Tuấn Dũng |
| **1.3.3** | Tạo embedding và nạp Vector Database | Chia nhỏ văn bản (chunking), sinh vector nhúng và lưu trữ vào Vector DB phục vụ truy xuất ngữ nghĩa. | Kho dữ liệu Vector DB sẵn sàng truy vấn. | Nguyễn Đức Tùng Lâm |
| **1.4.1** | Xây dựng các Tools cho AI Agent | Lập trình các hàm công cụ truy vấn thống kê ngành nghề, so sánh mức lương và phân tích lỗ hổng kỹ năng. | Module Python chứa bộ công cụ phân tích dữ liệu cho Agent. | Nguyễn Đức Tùng Lâm |
| **1.4.2** | Lập trình điều phối AI Agent (RAG) | Thiết kế System Prompt, luồng suy luận đa bước và cơ chế kiểm soát ảo giác cho 2 đối tượng THPT & Sinh viên. | Lõi AI Agent hoàn chỉnh trả lời chính xác có dẫn nguồn. | Nguyễn Đức Tùng Lâm |
| **1.4.3** | Phát triển RESTful API Backend | Xây dựng các endpoint xác thực phiên, gửi/nhận tin nhắn chat, lấy dữ liệu biểu đồ và lưu lịch sử tư vấn. | Hệ thống Backend API kèm tài liệu Swagger/OpenAPI. | Nguyễn Đức Tùng Lâm |
| **1.5.1** | Thiết kế Wireframe và UI/UX Prototype | Phác thảo bố cục các màn hình chính, luồng tương tác người dùng tối ưu cho cả học sinh THPT và sinh viên. | Bản thiết kế giao diện trên Figma / Canva. | Giáp Văn Hùng |
| **1.5.2** | Xây dựng Dashboard xu hướng ngành nghề | Lập trình giao diện hiển thị biểu đồ cột, biểu đồ đường về nhu cầu tuyển dụng, kỹ năng hot và mức lương. | Trang Dashboard trực quan hóa dữ liệu hoạt động mượt mà. | Giáp Văn Hùng |
| **1.5.3** | Xây dựng giao diện Chat AI & tích hợp API | Lập trình biểu mẫu nhập thông tin cá nhân, khung hội thoại thời gian thực với AI Agent và kết nối Backend API. | Ứng dụng Web Frontend hoàn chỉnh kết nối thông suốt Backend. | Giáp Văn Hùng |
| **1.6.1** | Lập kế hoạch và thực thi kiểm thử | Viết bộ Test Case kiểm thử chức năng, kiểm thử độ chính xác câu trả lời của AI Agent và ghi nhận sửa lỗi. | Báo cáo kiểm thử phần mềm và danh sách lỗi đã khắc phục. | Nguyễn Quang Thực |
| **1.6.2** | Khảo sát thực nghiệm người dùng | Tổ chức cho tối thiểu 50 học sinh THPT và sinh viên trải nghiệm hệ thống, thu thập và phân tích số liệu đánh giá. | Bộ dữ liệu khảo sát và biểu đồ đánh giá hiệu quả thực nghiệm. | Nguyễn Tuấn Dũng |
| **1.6.3** | Hoàn thiện báo cáo NCKH và bàn giao | Tổng hợp toàn văn báo cáo khoa học, hoàn thiện slide bảo vệ và đóng gói mã nguồn kèm tài liệu hướng dẫn. | Báo cáo NCKH hoàn chỉnh, slide bảo vệ và gói sản phẩm cuối. | Nguyễn Hữu Hồng Sơn |
# Cấu Trúc Phân Rã Công Việc (WBS) Và Từ Điển WBS

- **Tên đề tài NCKH:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Giảng viên hướng dẫn:** Đỗ Cường
- **Tài liệu thuộc nhiệm vụ:** Task 01 - Xác định phạm vi dự án từ đề tài NCKH

---

## 1. Sơ Đồ Cây WBS (3 Cấp)

```text
1.0 Hệ thống AI Agent phân tích xu hướng ngành nghề cho HS THPT và Sinh viên
├── 1.1 Khởi tạo và Quản lý dự án
│   ├── 1.1.1 Xác định mục tiêu, tuyên bố phạm vi và lập kế hoạch tổng thể
│   ├── 1.1.2 Thiết lập môi trường làm việc nhóm (GitHub, Trello/Notion) và quy chuẩn code
│   └── 1.1.3 Giám sát tiến độ, quản lý rủi ro và kiểm soát thay đổi phạm vi
├── 1.2 Nghiên cứu tổng quan và Phân tích yêu cầu
│   ├── 1.2.1 Khảo sát thực trạng hướng nghiệp và nghiên cứu các mô hình AI Agent liên quan
│   ├── 1.2.2 Thu thập yêu cầu người dùng (HS THPT, Sinh viên) và viết đặc tả SRS
│   └── 1.2.3 Thiết kế kiến trúc hệ thống, cơ sở dữ liệu và luồng hội thoại Agent
├── 1.3 Thu thập và Xử lý dữ liệu xu hướng ngành nghề
│   ├── 1.3.1 Xây dựng công cụ thu thập dữ liệu tuyển dụng và danh mục ngành đào tạo
│   ├── 1.3.2 Làm sạch, chuẩn hóa và gán nhãn dữ liệu theo 15 nhóm ngành nghề
│   └── 1.3.3 Tạo vector embedding và nạp dữ liệu vào Vector Database
├── 1.4 Phát triển lõi AI Agent và Backend API
│   ├── 1.4.1 Xây dựng các công cụ (Tools) phân tích xu hướng và đối chiếu kỹ năng (Skill Gap)
│   ├── 1.4.2 Lập trình điều phối AI Agent (RAG + Reasoning) cho luồng THPT và Sinh viên
│   └── 1.4.3 Phát triển RESTful API kết nối dữ liệu và phiên hội thoại
├── 1.5 Thiết kế UI/UX và Phát triển Frontend Web
│   ├── 1.5.1 Thiết kế Wireframe và giao diện mẫu (UI/UX Prototype)
│   ├── 1.5.2 Xây dựng Dashboard trực quan hóa biểu đồ xu hướng ngành nghề
│   └── 1.5.3 Xây dựng giao diện nhập hồ sơ năng lực, khung chat AI và tích hợp API
└── 1.6 Kiểm thử, Đánh giá thực nghiệm và Đóng gói NCKH
    ├── 1.6.1 Lập kế hoạch kiểm thử và thực thi kiểm thử chức năng, hiệu năng hệ thống
    ├── 1.6.2 Triển khai khảo sát thực nghiệm trên tối thiểu 50 HS THPT và Sinh viên
    └── 1.6.3 Hoàn thiện báo cáo khoa học NCKH, slide thuyết trình và đóng gói bàn giao
```

---

## 2. Bảng Từ Điển WBS (WBS Dictionary)
| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến | Phụ trách chính |
| :---: | :--- | :--- | :--- | :--- |
| **1.1.1** | Xác định mục tiêu, phạm vi và kế hoạch | Xây dựng tôn chỉ dự án, mục tiêu SMART, tuyên bố phạm vi In/Out-Scope và lịch trình 12 tuần. | Bộ tài liệu phạm vi dự án (`01` đến `04`) và kế hoạch tiến độ. | Nguyễn Hữu Hồng Sơn |
| **1.1.2** | Thiết lập môi trường làm việc nhóm | Cấu hình kho GitHub phân nhánh theo quy chuẩn, thiết lập bảng theo dõi công việc và quy tắc commit. | Kho GitHub `nhom02-66httt1` hoạt động chuẩn quy trình. | Nguyễn Hữu Hồng Sơn |
| **1.1.3** | Giám sát tiến độ, rủi ro và phạm vi | Tổ chức họp tuần, cập nhật sổ theo dõi rủi ro và xử lý các yêu cầu thay đổi phạm vi (Change Request). | Biên bản họp tuần, sổ rủi ro và nhật ký thay đổi phạm vi. | Nguyễn Quang Thực |
| **1.2.1** | Nghiên cứu tổng quan & mô hình liên quan | Tổng hợp tài liệu khoa học về hệ thống gợi ý hướng nghiệp, kiến trúc AI Agent và RAG. | Chương tổng quan nghiên cứu trong báo cáo NCKH. | Nguyễn Đức Tùng Lâm |
| **1.2.2** | Thu thập yêu cầu & viết đặc tả SRS | Khảo sát nhu cầu thực tế của học sinh THPT và sinh viên; mô hình hóa Use Case và đặc tả yêu cầu chức năng. | Tài liệu đặc tả yêu cầu phần mềm (SRS). | Nguyễn Tuấn Dũng |
| **1.2.3** | Thiết kế kiến trúc hệ thống & CSDL | Thiết kế sơ đồ kiến trúc tổng thể, lược đồ CSDL quan hệ, cấu trúc Vector DB và luồng điều phối Agent. | Tài liệu thiết kế kiến trúc hệ thống và lược đồ ERD. | Nguyễn Đức Tùng Lâm |
| **1.3.1** | Xây dựng công cụ thu thập dữ liệu | Viết script thu thập dữ liệu mô tả công việc, kỹ năng, mức lương từ các nguồn công khai và danh mục ngành học. | Bộ mã nguồn crawler/scraper và tập dữ liệu thô ban đầu. | Nguyễn Đức Tùng Lâm |
| **1.3.2** | Làm sạch, chuẩn hóa và gán nhãn dữ liệu | Loại bỏ bản ghi trùng lặp, chuẩn hóa tên kỹ năng/ngành nghề và phân loại thành 15 nhóm ngành chuẩn. | Bộ dữ liệu sạch >= 5.000 bản ghi định dạng JSON/CSV. | Nguyễn Tuấn Dũng |
| **1.3.3** | Tạo embedding và nạp Vector Database | Chia nhỏ văn bản (chunking), sinh vector nhúng và lưu trữ vào Vector DB phục vụ truy xuất ngữ nghĩa. | Kho dữ liệu Vector DB sẵn sàng truy vấn. | Nguyễn Đức Tùng Lâm |
| **1.4.1** | Xây dựng các Tools cho AI Agent | Lập trình các hàm công cụ truy vấn thống kê ngành nghề, so sánh mức lương và phân tích lỗ hổng kỹ năng. | Module Python chứa bộ công cụ phân tích dữ liệu cho Agent. | Nguyễn Đức Tùng Lâm |
| **1.4.2** | Lập trình điều phối AI Agent (RAG) | Thiết kế System Prompt, luồng suy luận đa bước và cơ chế kiểm soát ảo giác cho 2 đối tượng THPT & Sinh viên. | Lõi AI Agent hoàn chỉnh trả lời chính xác có dẫn nguồn. | Nguyễn Đức Tùng Lâm |
| **1.4.3** | Phát triển RESTful API Backend | Xây dựng các endpoint xác thực phiên, gửi/nhận tin nhắn chat, lấy dữ liệu biểu đồ và lưu lịch sử tư vấn. | Hệ thống Backend API kèm tài liệu Swagger/OpenAPI. | Nguyễn Đức Tùng Lâm |
| **1.5.1** | Thiết kế Wireframe và UI/UX Prototype | Phác thảo bố cục các màn hình chính, luồng tương tác người dùng tối ưu cho cả học sinh THPT và sinh viên. | Bản thiết kế giao diện trên Figma / Canva. | Giáp Văn Hùng |
| **1.5.2** | Xây dựng Dashboard xu hướng ngành nghề | Lập trình giao diện hiển thị biểu đồ cột, biểu đồ đường về nhu cầu tuyển dụng, kỹ năng hot và mức lương. | Trang Dashboard trực quan hóa dữ liệu hoạt động mượt mà. | Giáp Văn Hùng |
| **1.5.3** | Xây dựng giao diện Chat AI & tích hợp API | Lập trình biểu mẫu nhập thông tin cá nhân, khung hội thoại thời gian thực với AI Agent và kết nối Backend API. | Ứng dụng Web Frontend hoàn chỉnh kết nối thông suốt Backend. | Giáp Văn Hùng |
| **1.6.1** | Lập kế hoạch và thực thi kiểm thử | Viết bộ Test Case kiểm thử chức năng, kiểm thử độ chính xác câu trả lời của AI Agent và ghi nhận sửa lỗi. | Báo cáo kiểm thử phần mềm và danh sách lỗi đã khắc phục. | Nguyễn Quang Thực |
| **1.6.2** | Khảo sát thực nghiệm người dùng | Tổ chức cho tối thiểu 50 học sinh THPT và sinh viên trải nghiệm hệ thống, thu thập và phân tích số liệu đánh giá. | Bộ dữ liệu khảo sát và biểu đồ đánh giá hiệu quả thực nghiệm. | Nguyễn Tuấn Dũng |
| **1.6.3** | Hoàn thiện báo cáo NCKH và bàn giao | Tổng hợp toàn văn báo cáo khoa học, hoàn thiện slide bảo vệ và đóng gói mã nguồn kèm tài liệu hướng dẫn. | Báo cáo NCKH hoàn chỉnh, slide bảo vệ và gói sản phẩm cuối. | Nguyễn Hữu Hồng Sơn |
