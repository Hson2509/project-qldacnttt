# Ma Trận Phân Công Trách Nhiệm (RACI)

- **Tên dự án:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Mã dự án:** `01-NCKH-CSE392`
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Người biên soạn tài liệu:** Giáp Văn Hùng (MSV: 2451160786 - Dev Frontend/UI)

---

## 1. Quy Ước Vai Trò Và Nguyên Tắc Phân Quyền RACI

### 1.1. Định nghĩa các ký hiệu RACI
- **R – Responsible (Người trực tiếp thực hiện):** Thành viên trực tiếp triển khai công việc, viết mã nguồn hoặc soạn thảo tài liệu đầu ra. Một gói công việc có thể có nhiều hơn một `R` nếu cần phối hợp liên chuyên môn.
- **A – Accountable (Người chịu trách nhiệm phê duyệt cuối cùng):** Thành viên kiểm tra, nghiệm thu chất lượng gói công việc trước khi bàn giao. **Nguyên tắc bắt buộc:** Mỗi gói công việc chỉ có **duy nhất 01 người giữ vai trò `A`**.
- **C – Consulted (Người được tham vấn):** Thành viên cung cấp ý kiến chuyên môn, dữ liệu đầu vào hoặc phản biện kỹ thuật trước khi gói công việc hoàn tất (giao tiếp hai chiều).
- **I – Informed (Người được thông báo):** Thành viên được cập nhật tiến độ và kết quả hoàn thành để đảm bảo tính đồng bộ toàn dự án (giao tiếp một chiều).

### 1.2. Nguyên tắc phân công trong nhóm
1. **Phân tách rõ vai trò kỹ thuật:** AI/Backend (`Nguyễn Đức Tùng Lâm`), Frontend/UI (`Giáp Văn Hùng`), Phân tích nghiệp vụ & dữ liệu (`Nguyễn Tuấn Dũng`) và Kiểm thử/Hồ sơ (`Nguyễn Quang Thực`) chịu trách nhiệm `R` đúng mảng chuyên môn.
2. **Thống nhất đầu mối kiểm soát:** Nhóm trưởng (`Nguyễn Hữu Hồng Sơn`) giữ vai trò `A` xuyên suốt 18 gói công việc WBS để đảm bảo tiến độ 12 tuần và tính nhất quán của đề tài NCKH.

---

## 2. Ma Trận Trách Nhiệm RACI Theo Gói Công Việc WBS

| Mã WBS | Tên gói công việc (Ánh xạ từ tệp `03_wbs_phan_ra_cong_viec.md`) | Nguyễn Hữu Hồng Sơn (PM) | Nguyễn Tuấn Dũng (BA) | Nguyễn Đức Tùng Lâm (AI/BE) | Giáp Văn Hùng (FE/UI) | Nguyễn Quang Thực (QA) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | Xác định mục tiêu, phạm vi và kế hoạch tổng thể | **A / R** | **R** | C | C | C |
| **1.1.2** | Thiết lập môi trường làm việc nhóm & quy chuẩn Git | **A / R** | I | C | C | I |
| **1.1.3** | Giám sát tiến độ, rủi ro và kiểm soát thay đổi phạm vi | **A** | C | I | I | **R** |
| **1.2.1** | Nghiên cứu tổng quan & mô hình AI Agent liên quan | **A / R** | C | C | I | I |
| **1.2.2** | Thu thập yêu cầu & viết đặc tả SRS | **A** | **R** | C | C | C |
| **1.2.3** | Thiết kế kiến trúc hệ thống & CSDL | **A** | C | **R** | C | I |
| **1.3.1** | Xây dựng công cụ thu thập dữ liệu tuyển dụng | **A / R** | C | C | I | **R** |
| **1.3.2** | Làm sạch, chuẩn hóa và gán nhãn 15 nhóm ngành | **A** | **R** | C | I | C |
| **1.3.3** | Tạo embedding và nạp dữ liệu vào Vector Database | **A** | **R** | **R** | I | I |
| **1.4.1** | Xây dựng các Tools phân tích xu hướng & Skill Gap | **A** | C | **R** | I | C |
| **1.4.2** | Lập trình điều phối AI Agent (RAG + Reasoning) | **A** | C | **R** | I | C |
| **1.4.3** | Phát triển RESTful API Backend | **A** | I | **R** | **R** | C |
| **1.5.1** | Thiết kế Wireframe và UI/UX Prototype | **A** | C | I | **R** | C |
| **1.5.2** | Xây dựng Dashboard trực quan hóa xu hướng ngành nghề | **A** | C | C | **R** | I |
| **1.5.3** | Xây dựng giao diện Chat AI & tích hợp Backend API | **A** | I | C | **R** | C |
| **1.6.1** | Lập kế hoạch và thực thi kiểm thử chức năng, hiệu năng | **A** | C | C | C | **R** |
| **1.6.2** | Triển khai khảo sát thực nghiệm trên >= 50 người dùng | **A** | **R** | I | I | **R** |
| **1.6.3** | Hoàn thiện báo cáo khoa học NCKH và đóng gói bàn giao | **A / R** | **R** | **R** | **R** | **R** |

---

## 3. Thống Kê Phân Bổ Vai Trò Theo Thành Viên

| STT | Thành viên | Vai trò chính | Số gói `A` | Số gói `R` | Số gói `C` | Số gói `I` | Tổng gói tham gia |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | **Nguyễn Hữu Hồng Sơn** | Nhóm trưởng (PM) | 18 | 5 | 0 | 0 | 18 / 18 |
| 2 | **Nguyễn Tuấn Dũng** | Phân tích nghiệp vụ (BA) | 0 | 6 | 9 | 3 | 18 / 18 |
| 3 | **Nguyễn Đức Tùng Lâm** | Phát triển AI Agent & Backend | 0 | 6 | 9 | 3 | 18 / 18 |
| 4 | **Giáp Văn Hùng** | Thiết kế UI/UX & Frontend | 0 | 5 | 5 | 8 | 18 / 18 |
| 5 | **Nguyễn Quang Thực** | Kiểm thử (QA) & Kiểm soát hồ sơ | 0 | 5 | 8 | 5 | 18 / 18 |

---

## 4. Liên Kết Quy Trình Kiểm Soát Thay Đổi Phạm Vi

- Sau khi ma trận RACI và Tuyên bố phạm vi (`02_tuyen_bo_pham_vi.md`) được thống nhất, mọi đề xuất điều chỉnh thêm/bớt gói công việc hoặc thay đổi đầu ra kỹ thuật đều phải thông qua quy trình kiểm soát thay đổi chính thức.
- Toàn bộ **Quy trình 5 bước xử lý Change Request**, **Biểu mẫu đề xuất thay đổi** và **Sổ theo dõi thay đổi phạm vi** được tách riêng và quản lý tập trung tại tệp **`05_kiem_soat_thay_doi_pham_vi.md`** do thành viên **Nguyễn Quang Thực (QA/Tester)** phụ trách.