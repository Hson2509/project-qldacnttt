# Cơ Cấu Và Năng Lực Nguồn Lực Dự Án (RBS, Skill Matrix & Available Hours)

- **Tên dự án:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Mã dự án:** `01-NCKH-CSE392`
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Người biên soạn tài liệu:** Giáp Văn Hùng (MSV: 2451160786 - Dev Frontend/UI)

---

## 1. Cấu Trúc Phân Rã Nguồn Lực (RBS – Resource Breakdown Structure)

Toàn bộ nguồn lực phục vụ đề tài NCKH trong 12 tuần được phân rã theo **4 nhóm quy chuẩn** kèm đơn vị đo lường thống nhất:

```text
RBS - Nguồn lực dự án Hệ thống AI Agent phân tích xu hướng ngành nghề
├── 1. Nhân lực (Human Resources) [Đơn vị: Giờ công / person-hours]
│   ├── 1.1 Quản lý dự án (PM): Nguyễn Hữu Hồng Sơn
│   ├── 1.2 Phân tích nghiệp vụ & Dữ liệu (BA): Nguyễn Tuấn Dũng
│   ├── 1.3 Phát triển AI Agent & Backend (AI/BE Dev): Nguyễn Đức Tùng Lâm
│   ├── 1.4 Thiết kế UI/UX & Frontend (FE/UI Dev): Giáp Văn Hùng
│   └── 1.5 Kiểm thử & Đảm bảo chất lượng (QA/Tester): Nguyễn Quang Thực
├── 2. Hạ tầng tính toán & Thiết bị (Hardware / Compute) [Đơn vị: Giờ GPU / GB RAM / Tháng thuê]
│   ├── 2.1 Máy tính cá nhân của 05 thành viên (CPU đa nhân, 8GB–16GB RAM)
│   ├── 2.2 Tài nguyên Cloud/GPU phục vụ tạo Vector Embedding: Google Colab (Free GPU T4)
│   └── 2.3 Thiết bị di động cá nhân kiểm thử giao diện Responsive (Android/iOS)
├── 3. Phần mềm, Công cụ & Dữ liệu (Software, APIs & Data) [Đơn vị: Tài khoản / Token / GB]
│   ├── 3.1 Công cụ quản lý & mã nguồn: Git, GitHub, GitHub Projects, Draw.io, Canva
│   ├── 3.2 Môi trường phát triển & CSDL: VS Code, Python 3.10+, Node.js 18+, PostgreSQL, ChromaDB
│   ├── 3.3 Dịch vụ API bên thứ ba: Gemini API / OpenAI API (LLM & Embedding Token)
│   └── 3.4 Bộ dữ liệu NCKH: Tập dữ liệu xu hướng ngành nghề & tuyển dụng (>= 5.000 mẫu, ~1.5 GB)
└── 4. Ngân sách & Dự phòng (Budget & Contingency) [Đơn vị: VNĐ]
    ├── 4.1 Chi phí hạ tầng, API & Hosting (ưu tiên gói Free Tier + gói dự phòng trả phí)
    ├── 4.2 Chi phí khảo sát thực nghiệm & in ấn tài liệu bảo vệ NCKH
    ├── 4.3 Chi phí nhân công quy đổi giả định theo vai trò (phục vụ lập dự toán CNTT)
    └── 4.4 Quỹ dự phòng rủi ro ước lượng (Contingency Reserve: 15% tổng nỗ lực/chi phí)
```

---

## 2. Ma Trận Kỹ Năng Thành Viên (Skill Matrix)

### 2.1. Thang đánh giá năng lực (1 – 5)
- **Mức 1 (Cơ bản):** Mới tìm hiểu lý thuyết, cần tài liệu hướng dẫn chi tiết khi thực hiện.
- **Mức 2 (Sơ cấp):** Đã từng thực hành qua bài tập môn học, làm được các tác vụ đơn giản.
- **Mức 3 (Trung bình khá):** Nắm vững kiến thức nền tảng, tự triển khai được các chức năng tiêu chuẩn.
- **Mức 4 (Thành thạo):** Có kinh nghiệm làm dự án thực tế/đồ án nhóm, xử lý tốt lỗi và tối ưu giải pháp.
- **Mức 5 (Chuyên sâu):** Làm chủ công nghệ, có khả năng thiết kế kiến trúc và hướng dẫn/review cho thành viên khác.

### 2.2. Bảng đánh giá năng lực 5 thành viên theo nhóm kỹ năng dự án

| STT | Nhóm kỹ năng chuyên môn | Nguyễn Hữu Hồng Sơn (PM) | Nguyễn Tuấn Dũng (BA) | Nguyễn Đức Tùng Lâm (AI/BE) | Giáp Văn Hùng (FE/UI) | Nguyễn Quang Thực (QA) | Mức yêu cầu tối thiểu |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **Quản lý dự án, lập kế hoạch & Git/GitHub** | **4** | 3 | 3 | 3 | 3 | **4** |
| 2 | **Phân tích yêu cầu (SRS) & Thiết kế luồng nghiệp vụ** | 3 | **4** | 3 | 3 | 3 | **4** |
| 3 | **Thu thập, làm sạch & chuẩn hóa dữ liệu ngành nghề** | 2 | **4** | **4** | 2 | 3 | **3** |
| 4 | **Lập trình Python & Phát triển Backend RESTful API** | 2 | 2 | **4** | 3 | 2 | **4** |
| 5 | **Kiến trúc AI Agent, RAG, Prompting & Vector DB** | 2 | 2 | **4** | 2 | 2 | **3** |
| 6 | **Thiết kế UI/UX (Figma/Canva) & Frontend Web (HTML/CSS/JS/React)** | 2 | 2 | 2 | **4** | 2 | **4** |
| 7 | **Kiểm thử phần mềm (Test Case), đánh giá AI & Viết báo cáo NCKH** | 3 | 3 | 3 | 3 | **4** | **4** |
| | **Điểm trung bình năng lực cá nhân** | **2.57** | **2.86** | **3.29** | **2.86** | **2.71** | — |

---

## 3. Bảng Tính Quỹ Giờ Khả Dụng (Available Hours) Trong 12 Tuần

### 3.1. Cơ sở tính toán
- **Tổng thời gian thực hiện dự án:** **12 tuần** (theo kế hoạch học phần CSE392 và tiến độ NCKH).
- **Khấu trừ lịch bận thực tế:** Mỗi sinh viên có quỹ thời gian ngoài giờ lên lớp khoảng `16.0 giờ/tuần`. Sau khi trừ lịch học chính khóa, bài tập các môn khác và quỹ ôn thi giữa kỳ/cuối kỳ (trung bình `2.0–4.0 giờ/tuần`), nhóm xác định được **Giờ rảnh danh nghĩa/tuần**.
- **Hệ số hiệu suất thực tế (Focus Factor):** Áp dụng **`0.75`** (trong khoảng chuẩn `0.70–0.80`) để khấu trừ thời gian chuyển đổi ngữ cảnh và trao đổi phát sinh ngoài lịch họp cố định.
- **Công thức áp dụng:**
  $$\text{Giờ khả dụng thực tế/tuần} = \text{Giờ rảnh danh nghĩa/tuần} \times 0.75$$
  $$\text{Tổng quỹ giờ khả dụng (12 tuần)} = \text{Giờ khả dụng thực tế/tuần} \times 12$$

### 3.2. Bảng tổng hợp quỹ giờ khả dụng theo từng thành viên

| STT | Thành viên | Vai trò | Tổng quỹ ngoài lớp/tuần | Giờ trừ lịch học, thi & việc riêng/tuần | Giờ rảnh danh nghĩa/tuần | Focus Factor | Giờ khả dụng thực tế/tuần | Tổng giờ khả dụng (12 tuần) |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **Nguyễn Hữu Hồng Sơn** | PM | 16.0h | 4.0h | 12.0h | 0.75 | **9.0h** | **108.0 giờ** |
| 2 | **Nguyễn Tuấn Dũng** | BA | 16.0h | 4.0h | 12.0h | 0.75 | **9.0h** | **108.0 giờ** |
| 3 | **Nguyễn Đức Tùng Lâm** | AI/BE | 16.0h | 2.0h | 14.0h | 0.75 | **10.5h** | **126.0 giờ** |
| 4 | **Giáp Văn Hùng** | FE/UI | 16.0h | 4.0h | 12.0h | 0.75 | **9.0h** | **108.0 giờ** |
| 5 | **Nguyễn Quang Thực** | QA | 16.0h | 4.0h | 12.0h | 0.75 | **9.0h** | **108.0 giờ** |
| | **TỔNG CỘNG TOÀN NHÓM** | — | **80.0h** | **18.0h** | **62.0h** | **0.75** | **46.5h** | **558.0 giờ** |

### 3.3. Phân bổ quỹ giờ khả dụng theo giai đoạn (Milestone)
*(Căn cứ đối chiếu trực tiếp với bảng ước lượng PERT ở tệp `02` và tính Utilization % ở tệp `03`)*

| Giai đoạn / Milestone | Thời lượng | Sơn (PM) | Dũng (BA) | Lâm (AI/BE) | Hùng (FE/UI) | Thực (QA) | Tổng quỹ giờ giai đoạn |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **M1: Khởi tạo, Nghiên cứu & Phân tích (WBS 1.1 – 1.2)** | 3 tuần | 27.0h | 27.0h | 31.5h | 27.0h | 27.0h | **139.5 giờ** |
| **M2: Thu thập & Xử lý dữ liệu ngành nghề (WBS 1.3)** | 2 tuần | 18.0h | 18.0h | 21.0h | 18.0h | 18.0h | **93.0 giờ** |
| **M3: Phát triển lõi AI Agent, Backend & Frontend (WBS 1.4 – 1.5)** | 5 tuần | 45.0h | 45.0h | 52.5h | 45.0h | 45.0h | **232.5 giờ** |
| **M4: Kiểm thử, Khảo sát thực nghiệm & Đóng gói NCKH (WBS 1.6)** | 2 tuần | 18.0h | 18.0h | 21.0h | 18.0h | 18.0h | **93.0 giờ** |
| **TỔNG CỘNG (12 TUẦN)** | **12 tuần** | **108.0h** | **108.0h** | **126.0h** | **108.0h** | **108.0h** | **558.0 giờ** |

---

## 4. Danh Mục Hạ Tầng, Thiết Bị Và Công Cụ Hiện Có

### 4.1. Cấu hình thiết bị phần cứng của 5 thành viên

| STT | Thành viên | Thiết bị sử dụng | Cấu hình phần cứng (CPU / RAM / GPU / Ổ cứng) | Hệ điều hành | Mức độ đáp ứng tác vụ |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | **Nguyễn Hữu Hồng Sơn** | Laptop cá nhân | Intel Core i5 (Gen 11), RAM 16GB, GPU tích hợp, SSD 512GB | Windows 11 | Đáp ứng tốt quản lý dự án, GitHub Projects & soạn thảo |
| 2 | **Nguyễn Tuấn Dũng** | Laptop cá nhân | Intel Core i5 (Gen 11), RAM 8GB, GPU tích hợp, SSD 512GB | Windows 11 | Đáp ứng tốt xử lý dữ liệu CSV/Excel & viết đặc tả SRS |
| 3 | **Nguyễn Đức Tùng Lâm** | Laptop cá nhân | AMD Ryzen 5 / Core i7, RAM 16GB, GPU tích hợp, SSD 512GB | Windows 11 / WSL2 | Đáp ứng tốt chạy Python Backend & Vector DB cục bộ |
| 4 | **Giáp Văn Hùng** | Laptop cá nhân | Intel Core i5, RAM 16GB, GPU tích hợp, SSD 512GB | Windows 11 | Đáp ứng tốt lập trình Frontend Web, local server & Canva |
| 5 | **Nguyễn Quang Thực** | Laptop cá nhân | Intel Core i5 (Gen 10), RAM 8GB, GPU tích hợp, SSD 256GB | Windows 10 | Đáp ứng tốt kiểm thử trình duyệt, API & tổng hợp báo cáo |

### 4.2. Danh mục phần mềm, công cụ và hạ tầng Cloud/API sẵn có

| Nhóm công cụ | Tên công cụ / Nền tảng | Phiên bản / Gói sử dụng | Chi phí | Mục đích sử dụng trong dự án |
| :--- | :--- | :--- | :---: | :--- |
| **Quản lý mã nguồn & Dự án** | Git, GitHub & GitHub Projects | Free Plan (05 tài khoản) | 0 VNĐ | Quản lý kho Fork, nhánh `nhom02-66httt1`, Issues & Milestones |
| **Môi trường lập trình (IDE)** | Visual Studio Code, Python, Node.js | VS Code mới nhất, Python >= 3.10, Node >= 18 | 0 VNĐ | Phát triển Backend API, AI Agent và giao diện Web Frontend |
| **Thiết kế UI/UX & Sơ đồ** | Canva, Figma, Draw.io | Free / Education Plan | 0 VNĐ | Thiết kế Wireframe giao diện, biểu đồ RBS/WBS & sơ đồ kiến trúc |
| **Hạ tầng tính toán & Vector DB** | Google Colab, ChromaDB | Free Tier (GPU T4 / Local) | 0 VNĐ | Chạy sinh Vector Embedding và lưu trữ chỉ mục dữ liệu ngành nghề |
| **Dịch vụ LLM API** | Gemini API / OpenAI API | Free Tier / Credit nghiên cứu | 0 VNĐ | Xử lý suy luận ngôn ngữ tự nhiên (RAG + Reasoning) cho AI Agent |
| **Kiểm thử & Khảo sát** | Swagger UI, Postman, Google Forms, Excel | Free Plan | 0 VNĐ | Kiểm thử endpoint API, khảo sát >= 50 người dùng & tính toán PERT |