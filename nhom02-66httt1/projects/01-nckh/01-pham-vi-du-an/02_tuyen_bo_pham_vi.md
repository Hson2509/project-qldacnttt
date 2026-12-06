# Tổng Quan Và Mục Tiêu Dự Án NCKH

## 1. Thông Tin Nhận Diện Dự Án

- **Tên đề tài NCKH:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Giảng viên hướng dẫn:** Đỗ Cường
- **Tài liệu thuộc nhiệm vụ:** Task 01 - Xác định phạm vi dự án từ đề tài NCKH


---

## 2. Bối Cảnh Và Bài Toán Thực Tiễn

### 2.1. Bối cảnh
Thị trường lao động giai đoạn 2025–2030 biến động nhanh dưới tác động của trí tuệ nhân tạo (AI), tự động hóa và chuyển đổi số. Nhiều nhóm nghề truyền thống thu hẹp trong khi các vị trí liên ngành (AI Engineer, Data Analyst, Product Owner, Digital Supply Chain...) tăng trưởng mạnh về yêu cầu kỹ năng. Tuy nhiên, dữ liệu tuyển dụng, báo cáo lương và khung năng lực hiện phân tán trên nhiều nền tảng khác nhau và thiếu tính tổng hợp theo lộ trình học tập.

### 2.2. Bài toán cần giải quyết
1. **Đối với học sinh THPT:** Thiếu thông tin trực quan về bức tranh ngành nghề tương lai, thường chọn ngành theo cảm tính, phong trào hoặc định hướng áp đặt từ gia đình, dẫn đến tỷ lệ chuyển ngành hoặc học trái sở trường cao.
2. **Đối với sinh viên đại học:** Khó đối chiếu năng lực hiện tại (môn học, kỹ năng cứng/mềm, dự án cá nhân) với yêu cầu thực tế của doanh nghiệp, dẫn đến lúng túng khi chọn chuyên ngành hẹp hoặc chuẩn bị hồ sơ thực tập.
3. **Hạn chế của công cụ hiện có:** Các bài trắc nghiệm hướng nghiệp truyền thống (Holland, MBTI) chỉ dừng ở mức phân loại tính cách tĩnh, chưa kết hợp được dữ liệu biến động thời gian thực của thị trường tuyển dụng và khả năng đối thoại phân tích chuyên sâu như một cố vấn hướng nghiệp.

---

## 3. Mục Tiêu Dự Án Theo Tiêu Chí SMART

| Tiêu chí | Nội dung cụ thể hóa cho dự án |
| :--- | :--- |
| **S – Specific (Cụ thể)** | Xây dựng hoàn chỉnh hệ thống Web tích hợp **AI Agent đa tác vụ** có khả năng thu thập dữ liệu tuyển dụng/báo cáo thị trường lao động, phân tích xu hướng ngành nghề theo lĩnh vực/khu vực và tư vấn lộ trình học tập – kỹ năng cá nhân hóa cho hai nhóm đối tượng: học sinh THPT và sinh viên. |
| **M – Measurable (Đo lường được)** | - Thu thập và chuẩn hóa tối thiểu **5.000 mẫu dữ liệu** tin tuyển dụng và báo cáo thị trường lao động Việt Nam.<br>- Bao phủ tối thiểu **15 nhóm ngành nghề** trọng điểm (CNTT, Kinh tế – Tài chính, Kỹ thuật, Truyền thông, Logistics...).<br>- Thời gian phản hồi trung bình của AI Agent dưới **6 giây/truy vấn**; tỷ lệ hài lòng và độ phù hợp của gợi ý đạt tối thiểu **80%** qua khảo sát thử nghiệm trên **50 học sinh THPT và sinh viên**. |
| **A – Achievable (Khả thi)** | Tận dụng kiến trúc RAG (Retrieval-Augmented Generation) kết hợp LLM API hiện có, framework điều phối Agent (LangChain/LangGraph), Python Backend và giao diện Web hiện đại phù hợp với năng lực kỹ thuật của 5 thành viên trong nhóm. |
| **R – Relevant (Thực tiễn)** | Giải quyết trực tiếp nhu cầu định hướng chọn ngành, chọn chuyên ngành và lấp đầy khoảng trống kỹ năng (skill gap) của học sinh THPT và sinh viên Đại học Thủy lợi, đồng thời đáp ứng đầy đủ chuẩn đầu ra NCKH sinh viên. |
| **T – Time-bound (Có thời hạn)** | Hoàn thành toàn bộ từ khảo sát, thiết kế, xây dựng MVP đến kiểm thử và báo cáo nghiệm thu NCKH trong vòng **12 tuần** theo kế hoạch học phần CSE392. |

---

## 4. Sản Phẩm Cốt Lõi Dự Kiến

1. **Bộ dữ liệu & Pipeline xử lý xu hướng ngành nghề:** Kho dữ liệu có cấu trúc và cơ sở dữ liệu vector lưu trữ thông tin nhu cầu tuyển dụng, mức lương tham chiếu, bộ kỹ năng cốt lõi và dự báo tăng trưởng ngành.
2. **Lõi AI Agent phân tích & tư vấn hướng nghiệp:** Hệ thống tác tử thông minh gồm các công cụ chuyên biệt:
   - *Agent Thu thập & Phân tích thị trường:* Tổng hợp số liệu, so sánh mức độ cạnh tranh và xu hướng kỹ năng theo ngành.
   - *Agent Đánh giá hồ sơ & Gợi ý lộ trình:* Tiếp nhận sở thích, học lực (THPT) hoặc bảng điểm/kỹ năng hiện có (Sinh viên) để đề xuất ngành học, vị trí việc làm và lộ trình bồi dưỡng kỹ năng.
3. **Ứng dụng Web tương tác người dùng:** Giao diện trực quan gồm Bảng điều khiển (Dashboard) biểu đồ xu hướng ngành nghề và Khung hội thoại tương tác trực tiếp với AI Agent.
4. **Bộ hồ sơ quản lý dự án và Báo cáo NCKH:** Đầy đủ tài liệu phạm vi, WBS, kiểm thử, đánh giá thực nghiệm và báo cáo tổng kết khoa học.

---

## 5. Danh Sách Các Bên Liên Quan Chính (Stakeholders)

| STT | Bên liên quan | Vai trò | Mức độ ảnh hưởng | Nhu cầu & Kỳ vọng chính |
| :-: | :--- | :--- | :---: | :--- |
| 1 | **ThS. Đỗ Cường** | Giảng viên hướng dẫn / Sponsor | Cao | Định hướng phương pháp nghiên cứu khoa học, phê duyệt phạm vi, đánh giá tính mới và chất lượng sản phẩm. |
| 2 | **Nhóm thực hiện (`nhom02-66httt1`)** | Đội ngũ phát triển dự án (5 thành viên) | Cao | Phân công rõ ràng, phối hợp đúng tiến độ, hoàn thiện sản phẩm kỹ thuật và đạt kết quả tốt ở cả NCKH lẫn học phần CSE392. |
| 3 | **Học sinh THPT (lớp 10–12)** | Người dùng cuối (Nhóm 1) | Cao | Giao diện dễ hiểu, ngôn ngữ gần gũi, gợi ý tổ hợp môn và ngành đại học phù hợp với năng lực, sở thích và xu hướng 4–5 năm tới. |
| 4 | **Sinh viên đại học** | Người dùng cuối (Nhóm 2) | Cao | Phân tích chi tiết kỹ năng cần bổ sung (skill gap), xu hướng tuyển dụng thực tập/fresher và lộ trình phát triển nghề nghiệp. |
| 5 | **Cố vấn học tập / Chuyên gia hướng nghiệp** | Nhóm tham vấn chuyên môn | Trung bình | Đóng góp tiêu chí đánh giá năng lực người học và thẩm định tính hợp lý của các gợi ý hướng nghiệp từ AI. |
| 6 | **Hội đồng nghiệm thu NCKH (Khoa CNTT)** | Đơn vị đánh giá & nghiệm thu | Cao | Đề tài có cơ sở khoa học rõ ràng, kiến trúc AI Agent minh bạch, số liệu thực nghiệm khách quan và demo vận hành ổn định. |