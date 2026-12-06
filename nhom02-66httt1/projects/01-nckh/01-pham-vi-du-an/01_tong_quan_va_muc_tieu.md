# 01. TỔNG QUAN VÀ MỤC TIÊU DỰ ÁN

## 1. Thông Tin Chung

- **Tên đề tài NCKH:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Giảng viên hướng dẫn:** Đỗ Cường
- **Tài liệu thuộc nhiệm vụ:** Task 01 - Xác định phạm vi dự án từ đề tài NCKH

---

## 2. Bối Cảnh Và Bài Toán Thực Tiễn

### 2.1. Bối cảnh thực tế
Trong bối cảnh chuyển đổi số mạnh mẽ và sự bùng nổ của trí tuệ nhân tạo (AI), thị trường lao động đang biến động nhanh chóng: nhiều ngành nghề truyền thống thu hẹp hoặc thay đổi yêu cầu kỹ năng, trong khi nhiều vị trí công việc mới liên tục xuất hiện. Đối với **học sinh THPT** (đang đứng trước ngưỡng cửa chọn ngành, chọn trường) và **sinh viên đại học** (đang định hướng chuyên ngành, kỹ năng và cơ hội việc làm sau tốt nghiệp), việc nắm bắt đúng xu hướng ngành nghề đóng vai trò quyết định đến tương lai nghề nghiệp.

### 2.2. Vấn đề và bài toán cần giải quyết
Hiện nay, việc tìm hiểu thông tin nghề nghiệp và hướng nghiệp cho học sinh, sinh viên vẫn gặp nhiều hạn chế:
- **Dữ liệu phân tán và thiếu cập nhật:** Thông tin tuyển dụng, mức lương, kỹ năng cần thiết và xu hướng nhân lực nằm rải rác ở nhiều nguồn (báo cáo thị trường, cổng tuyển dụng, mạng xã hội), gây khó khăn cho người học khi tự tổng hợp.
- **Công cụ tư vấn truyền thống mang tính tĩnh:** Các bài trắc nghiệm hướng nghiệp truyền thống (như Holland, MBTI) thường đưa ra kết quả chung chung, chưa gắn kết được hồ sơ năng lực/sở thích cá nhân với dữ liệu biến động thực tế của thị trường lao động.
- **Thiếu tương tác chuyên sâu và cá nhân hóa:** Học sinh, sinh viên cần một trợ lý thông minh có thể hỏi – đáp linh hoạt, phân tích dữ liệu theo thời gian thực và gợi ý lộ trình học tập/kỹ năng phù hợp với từng đối tượng.

**Bài toán đặt ra:** Nghiên cứu, thiết kế và xây dựng **hệ thống AI Agent phân tích xu hướng ngành nghề** có khả năng tổng hợp dữ liệu thị trường lao động, phân tích thông tin đầu vào của học sinh THPT/sinh viên và cung cấp phân tích xu hướng, gợi ý ngành nghề cùng lộ trình phát triển kỹ năng mang tính cá nhân hóa cao.

---

## 3. Mục Tiêu Dự Án Theo Tiêu Chí SMART

### 3.1. Tổng hợp mục tiêu theo khung SMART

| Tiêu chí | Nội dung cam kết của dự án |
| :--- | :--- |
| **S – Specific (Cụ thể)** | Xây dựng hoàn chỉnh bộ tài liệu nghiên cứu/quản lý dự án và nguyên mẫu (prototype) hệ thống Web tích hợp **AI Agent** hỗ trợ phân tích xu hướng ngành nghề, gợi ý nghề nghiệp và lộ trình kỹ năng cho học sinh THPT và sinh viên. |
| **M – Measurable (Đo lường được)** | - Hệ thống hỗ trợ đầy đủ **3 luồng nghiệp vụ cốt lõi**: (1) Tra cứu & trực quan hóa xu hướng ngành nghề; (2) Khảo sát hồ sơ năng lực/sở thích cá nhân; (3) Hỏi – đáp và tư vấn cá nhân hóa qua AI Agent.<br>- Tập dữ liệu mẫu bao phủ tối thiểu **10–15 nhóm ngành nghề phổ biến**.<br>- Đạt tỷ lệ **100% test case chức năng cốt lõi** vượt qua (pass) và điểm hài lòng người dùng thử nghiệm (UAT nội bộ/khảo sát mẫu) đạt **≥ 80%**. |
| **A – Achievable (Khả thi)** | Nhóm gồm **05 thành viên** phân vai rõ ràng (01 PM, 01 BA, 02 Dev AI/Backend & Frontend, 01 QA/Tester), tận dụng các mô hình ngôn ngữ lớn (LLM) qua API kết hợp kiến trúc AI Agent/RAG và công nghệ Web phổ biến phù hợp năng lực sinh viên năm 2–3 ngành HTTT. |
| **R – Relevant (Phù hợp)** | Giải quyết trực tiếp nhu cầu hướng nghiệp thực tiễn của học sinh THPT và sinh viên; đồng thời đáp ứng đầy đủ chuẩn đầu ra của đề tài NCKH và học phần Quản lý dự án CNTT (CSE392). |
| **T – Time-bound (Có thời hạn)** | Hoàn thành toàn bộ phạm vi dự án, sản phẩm demo và báo cáo tổng kết trong **01 học kỳ** (dự kiến **12–14 tuần** theo tiến độ học phần CSE392 và lịch nghiệm thu NCKH). |

### 3.2. Các mục tiêu chi tiết
1. **Về nghiên cứu & phân tích nghiệp vụ:** Khảo sát nhu cầu hướng nghiệp của học sinh THPT/sinh viên; xây dựng đặc tả yêu cầu (SRS) và thiết kế luồng xử lý của AI Agent.
2. **Về kỹ thuật & AI Agent:** Thiết kế kiến trúc AI Agent có khả năng truy xuất dữ liệu xu hướng ngành nghề (kỹ năng, nhu cầu tuyển dụng, mức độ cạnh tranh) để trả lời có căn cứ và hạn chế sai lệch thông tin (hallucination).
3. **Về giao diện & trải nghiệm người dùng:** Xây dựng giao diện Web trực quan, dễ sử dụng trên cả máy tính và thiết bị di động, hiển thị biểu đồ xu hướng rõ ràng.
4. **Về quản lý dự án & chất lượng:** Áp dụng quy trình quản lý dự án chuẩn (Scope, WBS, RACI, Risk, QA/Testing) đảm bảo tiến độ và chất lượng sản phẩm bàn giao.

---

## 4. Sản Phẩm Cốt Lõi Dự Kiến (Core Deliverables)

1. **Bộ hồ sơ quản lý dự án & tài liệu NCKH:**
   - Tài liệu xác định phạm vi (Tổng quan, Tuyên bố phạm vi, WBS, RACI & Kiểm soát thay đổi).
   - Tài liệu đặc tả yêu cầu hệ thống (SRS) và tài liệu thiết kế kiến trúc AI Agent.
   - Báo cáo tổng kết đề tài NCKH và slide thuyết trình bảo vệ.
2. **Hệ thống Backend & AI Agent:**
   - Pipeline thu thập, làm sạch và chuẩn hóa dữ liệu xu hướng ngành nghề.
   - Dịch vụ AI Agent (phân tích hồ sơ người dùng, truy vấn tri thức ngành nghề, sinh gợi ý lộ trình học tập/kỹ năng) cung cấp qua RESTful API.
3. **Ứng dụng Web Frontend:**
   - Trang tra cứu & biểu đồ trực quan xu hướng ngành nghề theo lĩnh vực/kỹ năng.
   - Giao diện trò chuyện tương tác trực tiếp với AI Agent và biểu mẫu nhập thông tin định hướng cá nhân.
4. **Bộ tài liệu kiểm thử & vận hành:**
   - Kế hoạch kiểm thử, bộ Test Cases, báo cáo kết quả kiểm thử (Test Report) và hướng dẫn cài đặt/chạy thử hệ thống (`README.md`).

---

## 5. Danh Sách Các Bên Liên Quan Chính (Stakeholders)

| STT | Bên liên quan (Stakeholder) | Phân loại | Vai trò & Mối quan tâm chính | Mức độ ảnh hưởng | Chiến lược phối hợp / Giao tiếp |
| :-: | :--- | :--- | :--- | :---: | :--- |
| 1 | **Giảng viên hướng dẫn (Thầy Đỗ Cường)** | Bên ngoài (Chủ dự án / Nghiệm thu) | Định hướng chuyên môn NCKH và quản lý dự án; kiểm duyệt, đánh giá và nghiệm thu sản phẩm từng giai đoạn. | Rất cao | Báo cáo tiến độ định kỳ; nộp bài qua GitHub Pull Request; tiếp thu phản hồi và điều chỉnh kịp thời. |
| 2 | **Học sinh THPT** | Bên ngoài (Người dùng cuối) | Cần thông tin dễ hiểu về ngành học, triển vọng nghề nghiệp tương lai và gợi ý chọn ngành phù hợp sở thích/năng lực. | Cao | Khảo sát nhu cầu thực tế ở giai đoạn BA; mời trải nghiệm thử nghiệm (UAT) để đánh giá mức độ dễ hiểu. |
| 3 | **Sinh viên đại học** | Bên ngoài (Người dùng cuối) | Cần cập nhật xu hướng kỹ năng thị trường, vị trí việc làm mới và lộ trình bổ sung kỹ năng trước khi ra trường. | Cao | Tham gia khảo sát đầu vào và kiểm thử giao diện, đánh giá độ hữu ích của các gợi ý từ AI Agent. |
| 4 | **Nhóm trưởng / PM (Nguyễn Hữu Hồng Sơn)** | Nội bộ nhóm | Lập kế hoạch, điều phối công việc, quản lý phạm vi, tiến độ, rủi ro và tổng hợp báo cáo nộp giảng viên. | Rất cao | Họp nhóm hằng tuần, theo dõi tiến độ trên GitHub/WBS, kiểm soát chất lượng đầu ra. |
| 5 | **Business Analyst – BA (Nguyễn Tuấn Dũng)** | Nội bộ nhóm | Thu thập/phân tích yêu cầu, xác định phạm vi, viết tài liệu đặc tả và thiết kế luồng nghiệp vụ tư vấn. | Cao | Phối hợp chặt chẽ với PM và Dev để làm rõ yêu cầu, xác nhận tiêu chí nghiệm thu với QA. |
| 6 | **Nhóm Phát triển – Dev AI/Backend & Frontend (Nguyễn Đức Tùng Lâm, Giáp Văn Hùng)** | Nội bộ nhóm | Xây dựng dữ liệu, phát triển AI Agent, API backend và giao diện web frontend theo đúng đặc tả. | Rất cao | Đồng bộ API contract thường xuyên, commit/push code lên nhánh `nhom02-66httt1`, phối hợp fix bug. |
| 7 | **Kiểm thử – QA/Tester (Nguyễn Quang Thực)** | Nội bộ nhóm | Lập kế hoạch test, viết test case, kiểm thử chức năng/độ chính xác câu trả lời AI và theo dõi rủi ro. | Cao | Tham gia review yêu cầu sớm, thực hiện kiểm thử sau mỗi cột mốc và báo lỗi cho Dev xử lý. |
| 8 | **Hội đồng NCKH / Bộ môn** | Bên ngoài (Đánh giá) | Đánh giá tính mới, tính khoa học, tính ứng dụng thực tiễn của đề tài khi nghiệm thu cấp khoa/trường. | Trung bình – Cao | Chuẩn bị đầy đủ báo cáo NCKH, demo chạy ổn định và số liệu kiểm chứng rõ ràng. |
