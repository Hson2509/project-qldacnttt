# Đánh Giá Nguồn Lực Và Kế Hoạch Cân Bằng Tải Dự Án

- **Tên dự án:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Mã dự án:** `01-NCKH-CSE392`
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Người biên soạn tài liệu:** Nguyễn Hữu Hồng Sơn (MSV: 2451160823 - Nhóm trưởng / PM)
- **Tài liệu đầu vào tham chiếu:**
  - `01_co_cau_va_nang_luc_nguon_luc.md` (RBS, Skill Matrix & Available Hours)
  - `02_bang_uoc_luong_pert_wbs.md` (Bảng ước lượng PERT 3 điểm cho 18 gói WBS Cấp 3)

---

## 1. Đánh Giá Cân Bằng Tải Nhân Lực (Demand vs. Capacity — Trước Điều Chỉnh)

### 1.1. Công thức và ngưỡng đánh giá
- **Quỹ giờ khả dụng thực tế (`Available Hours`):** Đã khấu trừ lịch học/thi và nhân `Focus Factor = 0.75` (tổng toàn nhóm = **558.0 giờ** trong 12 tuần).
- **Hệ số sử dụng nguồn lực:**
  $$\text{Utilization (\%)} = \frac{\text{Tổng giờ } E \text{ được giao}}{\text{Available Hours}} \times 100\%$$
- **Ngưỡng phân loại:** `< 60%` (Dư tải) | `60% – 85%` (Tối ưu) | `86% – 100%` (Cận biên) | `> 100%` (**Quá tải — Bắt buộc điều chỉnh**).

### 1.2. Đánh giá tổng thể toàn dự án (12 tuần) trước điều chỉnh

| STT | Thành viên | Vai trò | Tổng $E$ được giao (giờ) | Quỹ giờ khả dụng (giờ) | `Utilization (%)` | Trạng thái |
| :-: | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | **Nguyễn Hữu Hồng Sơn** | PM | 56.0 | 108.0 | **51.85%** | Dư tải (`< 60%`) |
| 2 | **Nguyễn Tuấn Dũng** | BA | 81.0 | 108.0 | **75.00%** | Tối ưu (`60%–85%`) |
| 3 | **Nguyễn Đức Tùng Lâm** | AI/BE | 165.0 | 126.0 | **130.95%** | **Quá tải nghiêm trọng (`> 100%`)** |
| 4 | **Giáp Văn Hùng** | FE/UI | 77.0 | 108.0 | **71.30%** | Tối ưu (`60%–85%`) |
| 5 | **Nguyễn Quang Thực** | QA | 54.0 | 108.0 | **50.00%** | Dư tải (`< 60%`) |
| | **TOÀN NHÓM** | — | **433.0 giờ** | **558.0 giờ** | **77.60%** | **Chênh lệch Max–Min: 80.95%** |

### 1.3. Phân tích tải cục bộ theo từng Milestone (M1 – M4) trước điều chỉnh

| Thành viên | M1 (3 tuần) `Demand / Cap` | M2 (2 tuần) `Demand / Cap` | M3 (5 tuần) `Demand / Cap` | M4 (2 tuần) `Demand / Cap` | Điểm nghẽn phát hiện |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Sơn (PM)** | `23.0h / 27.0h` (85.2%) | `0.0h / 18.0h` (0.0%) | `0.0h / 45.0h` (0.0%) | `33.0h / 18.0h` (**183.3%**) | Rảnh ở M2–M3 nhưng dồn tải báo cáo ở M4. |
| **Dũng (BA)** | `27.0h / 27.0h` (100.0%) | `31.0h / 18.0h` (**172.2%**) | `0.0h / 45.0h` (0.0%) | `23.0h / 18.0h` (**127.8%**) | Quá tải ở M2 (làm sạch 5.000 mẫu) và rảnh hoàn toàn ở M3. |
| **Lâm (AI/BE)** | `42.0h / 31.5h` (**133.3%**) | `41.0h / 21.0h` (**195.2%**) | `82.0h / 52.5h` (**156.2%**) | `0.0h / 21.0h` (0.0%) | **Quá tải liên tục cả 3 giai đoạn M1–M3 (+61.5h vượt tải).** |
| **Hùng (FE/UI)** | `0.0h / 27.0h` (0.0%) | `0.0h / 18.0h` (0.0%) | `77.0h / 45.0h` (**171.1%**) | `0.0h / 18.0h` (0.0%) | Rảnh toàn bộ M1–M2 nhưng dồn 100% việc UI/FE vào M3. |
| **Thực (QA)** | `6.0h / 27.0h` (22.2%) | `4.0h / 18.0h` (22.2%) | `10.0h / 45.0h` (22.2%) | `34.0h / 18.0h` (**188.9%**) | Dư tải M1–M3, quá tải ở M4 khi dồn toàn bộ kiểm thử về cuối. |

> **Kết luận đánh giá tải:** Tổng quỹ giờ toàn nhóm (`558.0h`) đủ đáp ứng tổng nhu cầu (`433.0h` cơ sở; `498.0h` gồm 15% dự phòng), nhưng phân bổ hiện tại **mất cân bằng nghiêm trọng** (Lâm quá tải `130.95%`, chênh lệch tải Max–Min lên tới `80.95%`, và nhiều thành viên bị dồn việc cục bộ vào một Milestone).

---

## 2. Đánh Giá Khoảng Trống Kỹ Năng (Skill Gap) Và Điểm Nghẽn Đơn Điểm (SPOF)

Đối chiếu bảng **Skill Matrix** trong tệp `01_co_cau_va_nang_luc_nguon_luc.md`:

### 2.1. Các khoảng trống kỹ năng (Skill Gap)
| STT | Kỹ năng thiếu hụt / dưới ngưỡng | Thực trạng trong nhóm | Gói WBS ảnh hưởng | Biện pháp khắc phục |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **AI Agent, RAG, Prompting & Vector DB** | Chỉ Lâm đạt `4/5`; 4 thành viên còn lại ở mức `2/5` (dưới ngưỡng `3/5`). | `1.3.3`, `1.4.1`, `1.4.2` | Lâm tổ chức 01 buổi chia sẻ kiến trúc RAG/ChromaDB (2h) ở cuối M1; viết tài liệu hướng dẫn chạy local để các bạn hiểu luồng và hỗ trợ test prompt. |
| 2 | **Python & Backend RESTful API** | Lâm (`4/5`), Hùng (`3/5`); Sơn, Dũng, Thực ở mức `2/5`. | `1.3.1`, `1.4.3` | Tận dụng năng lực `3/5` của Hùng để cùng Lâm chia sẻ các endpoint CRUD cơ bản và viết Swagger docs; dùng FastAPI chuẩn hóa cấu trúc. |
| 3 | **Thiết kế UI/UX & Frontend Web** | Chỉ Hùng đạt `4/5`; 4 thành viên còn lại ở mức `2/5`. | `1.5.1` – `1.5.3` | Dùng bộ thư viện giao diện chuẩn (Tailwind/Chart.js hoặc React component có sẵn) để giảm thời gian code thuần và dễ bảo trì. |
| 4 | **Thu thập & Làm sạch dữ liệu** | Dũng (`4/5`), Lâm (`4/5`), Thực (`3/5`) đạt chuẩn; Sơn (`2/5`). | `1.3.1`, `1.3.2` | Dũng & Lâm lập sẵn file mẫu quy chuẩn JSON/CSV và script lọc trùng tự động trước khi chia gói dữ liệu thô cho Sơn/Thực hỗ trợ gán nhãn. |

### 2.2. Điểm nghẽn đơn điểm (Single Point of Failure – SPOF)
1. **`SPOF-01` (Mảng AI Agent & Backend – Lâm):** Toàn bộ phần lõi `1.4.1`–`1.4.3` phụ thuộc vào Lâm. Nếu Lâm bận lịch thi hoặc gặp lỗi kỹ thuật, Frontend và QA sẽ bị tắc theo.
   - **Giải pháp dự phòng (`Backup`):** Chốt **API Contract** sớm ở M1 (`1.2.3`) để Hùng tạo mock API làm Frontend song song; **Hùng** làm người dự phòng (`Backup`) cho phần REST API (`1.4.3`), **Dũng** hỗ trợ phần chuẩn bị dữ liệu đầu vào Vector DB (`1.3.3`).
2. **`SPOF-02` (Mảng UI/UX & Frontend – Hùng):** Toàn bộ giao diện `1.5.1`–`1.5.3` chỉ có Hùng phụ trách chính.
   - **Giải pháp dự phòng (`Backup`):** Chuyển Wireframe `1.5.1` lên làm sớm từ M2; **Lâm** làm `Backup` kỹ thuật tích hợp API ở gói `1.5.3`.

---

## 3. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách

| Trục đánh giá | Kết quả thẩm định tính khả thi | Rủi ro tiềm ẩn & Phương án dự phòng miễn phí |
| :--- | :--- | :--- |
| **1. Dữ liệu NCKH** (`>= 5.000` mẫu, `>= 15` ngành) | **Khả thi** nếu chia sẻ công việc thu thập & gán nhãn (không dồn riêng cho 1–2 người) và ưu tiên nguồn báo cáo/dataset công khai hợp pháp. | *Rủi ro:* Trang tuyển dụng chặn crawler.<br>*Dự phòng:* Kết hợp dữ liệu từ báo cáo thị trường mở (TopDev, VietnamWorks, Tổng cục Thống kê) và bộ dataset công khai trên Kaggle/GitHub. |
| **2. Hạ tầng tính toán & Thiết bị** | **Hoàn toàn khả thi.** 3/5 thành viên có RAM 16GB chạy tốt Backend/Frontend/ChromaDB cục bộ; Google Colab Free T4 đủ chạy Embedding (`15–20h GPU`). | *Rủi ro:* Colab Free bị giới hạn thời gian phiên.<br>*Dự phòng:* Chuyển sang **Kaggle Notebook (30h GPU Free/tuần)** hoặc chạy model embedding nhẹ (`all-MiniLM` / Gemini Embedding API) trực tiếp trên máy local. |
| **3. Phần mềm & LLM API** | **Khả thi.** Toàn bộ công cụ quản lý/IDE đều dùng gói Free/Education. Gemini API Free Tier đủ cho giai đoạn phát triển. | *Rủi ro:* Vượt rate limit khi 50 người UAT đồng thời.<br>*Dự phòng:* Đã bố trí khoản dự phòng `300.000 VNĐ` cho API quota ở M4, hoặc xếp lịch test UAT theo từng đợt nhỏ (10–15 người/đợt). |
| **4. Ngân sách dự án** | **Khả thi với sinh viên.** Tổng ngân sách trực tiếp tối đa chỉ **`1.150.000 VNĐ`** (~`230.000 VNĐ/người` nếu dùng hết dự phòng `15%`). | *Dự phòng:* Tận dụng triệt để Render/Vercel Free Tier cho bản demo và khảo sát trực tuyến qua Google Forms để giữ chi phí thực tế ở mức tối thiểu. |

---

## 4. Phương Án Tối Ưu & Cân Bằng Nguồn Lực (Resource Leveling & Smoothing)

Nhóm áp dụng đồng thời **2 kỹ thuật tối ưu**:

### 4.1. Điều chuyển khối lượng công việc (Resource Smoothing — Giữ tổng 433.0 giờ)
1. **San tải gói `1.2.1` (19.0h — Nghiên cứu tổng quan & viết chương Tổng quan NCKH):** Chuyển vai trò thực hiện chính từ **Lâm → Sơn** *(Lâm chuyển sang `C` – tham vấn kỹ thuật AI/RAG)*. → **Lâm `-19.0h`**, **Sơn `+19.0h`**.
2. **San tải gói `1.3.1` (24.0h — Thu thập dữ liệu nguồn mở & danh mục ngành học):** Chia thành phần việc thu thập dữ liệu báo cáo/danh mục 15 ngành học (không đòi hỏi code crawler phức tạp) cho **Sơn (`10.0h`)** và **Thực (`14.0h`)** thực hiện; Lâm kiểm soát schema đầu vào. → **Lâm `-24.0h`**, **Sơn `+10.0h`**, **Thực `+14.0h`**.
3. **San tải gói `1.3.3` (17.0h — Chuẩn hóa chunking & nạp Vector DB):** **Dũng** (có điểm dữ liệu `4/5`) nhận phần làm sạch metadata và chia đoạn văn bản (`14.0h`); Lâm chỉ phụ trách cấu hình pipeline Embedding/ChromaDB (`3.0h`). → **Lâm `-14.0h`**, **Dũng `+14.0h`**.
4. **San tải gói `1.4.3` (23.0h — RESTful API Backend):** **Hùng** (điểm Backend `3/5`) nhận **`10.0h`** xây dựng các endpoint CRUD cơ bản (`/trends`, `/industries`, `/profile`) và tài liệu Swagger; Lâm tập trung vào endpoint `/chat` và AI Agent (`13.0h`). → **Lâm `-10.0h`**, **Hùng `+10.0h`**.
5. **Cân bằng lại gói `1.6.2` (23.0h — Khảo sát thực nghiệm >= 50 người):** Theo ma trận RACI (`04_raci.md`), cả Dũng và Thực đều giữ vai trò `R`. Chuyển **`12.0h`** điều phối khảo sát và tổng hợp thống kê cho **Thực** để Dũng có quỹ giờ hỗ trợ gói `1.3.3`. → **Dũng `-12.0h`**, **Thực `+12.0h`**.

### 4.2. Giãn tiến độ cục bộ theo Milestone (Resource Leveling)
- **Đẩy sớm Wireframe (`1.5.1` – 19.0h) của Hùng:** Thực hiện từ **Tuần 4–5** (cuối M1 – M2, lúc Hùng đang rảnh) thay vì chờ đến M3, giúp giảm tải M3 cho Hùng xuống còn `68.0h` trong 5 tuần (`13.6h/tuần`, hoàn toàn khả thi).
- **Kéo dài nhẹ thu thập dữ liệu (`1.3.1`):** Bắt đầu sớm từ **Tuần 3** (cuối M1) để có dữ liệu thô kịp cho Dũng làm sạch trong M2.
- **Kiểm thử cuốn chiếu (Shift-left Testing – `1.6.1`) & Viết báo cáo sớm (`1.6.3`):** Thực kiểm thử từng API/UI ngay từ **Tuần 8–10** trong M3; Sơn dựng khung báo cáo NCKH từ **Tuần 9–10** để tránh nghẽn cổ chai ở 2 tuần cuối M4.

### 4.3. Bảng so sánh Trước điều chỉnh và Sau điều chỉnh

| Thành viên | Quỹ giờ khả dụng | Trước điều chỉnh (`E` / `Util %`) | Điều chỉnh (`+/- giờ`) | Sau điều chỉnh (`E` / `Util %`) | Trạng thái sau cân bằng |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Nguyễn Hữu Hồng Sơn** *(PM)* | 108.0h | 56.0h (**51.85%**) | `+29.0h` | **85.0h (78.70%)** | **Tối ưu (`60%–85%`)** |
| **Nguyễn Tuấn Dũng** *(BA)* | 108.0h | 81.0h (**75.00%**) | `+2.0h` | **83.0h (76.85%)** | **Tối ưu (`60%–85%`)** |
| **Nguyễn Đức Tùng Lâm** *(AI/BE)* | 126.0h | 165.0h (**130.95%**) | `-67.0h` | **98.0h (77.78%)** | **Tối ưu (`60%–85%`)** |
| **Giáp Văn Hùng** *(FE/UI)* | 108.0h | 77.0h (**71.30%**) | `+10.0h` | **87.0h (80.56%)** | **Tối ưu (`60%–85%`)** |
| **Nguyễn Quang Thực** *(QA)* | 108.0h | 54.0h (**50.00%**) | `+26.0h` | **80.0h (74.07%)** | **Tối ưu (`60%–85%`)** |
| **TỔNG / CHÊNH LỆCH MAX–MIN** | **558.0h** | **433.0h (Lệch 80.95%)** | **0.0h** | **433.0h (Lệch 6.49%)** | **0/5 người quá tải; Lệch `<= 20%`** |

---

## 5. Bảng Dữ Liệu Đồng Bộ Lên GitHub Projects (Task 02)

Dưới đây là thông số chuẩn hóa để PM cập nhật lại trường **`Estimate`**, **`Assignees`**, **`Start Date`** và **`Target Date`** (quy đổi theo ngày dương lịch trên **GitHub Projects**, tính từ `2026-12-12` cho 12 tuần):

| Mã WBS | Tiêu đề Issue tương ứng | `Estimate` (`E` - giờ) | `Assignees` (sau cân bằng) | `Start Date` | `Target Date` |
| :---: | :--- | :---: | :--- | :---: | :---: |
| **1.1.1** | Xác định mục tiêu, phạm vi và kế hoạch | `14.0` | Sơn | `2026-12-12` *(Tuần 1)* | `2026-12-18` *(Tuần 1)* |
| **1.1.2** | Thiết lập môi trường làm việc nhóm & Git | `9.0` | Sơn | `2026-12-12` *(Tuần 1)* | `2026-12-25` *(Tuần 2)* |
| **1.1.3** | Giám sát tiến độ, rủi ro và phạm vi | `24.0` | Thực | `2026-12-12` *(Tuần 1)* | `2027-03-05` *(Tuần 12)* |
| **1.2.1** | Nghiên cứu tổng quan & mô hình liên quan | `19.0` | Sơn *(Lâm `C`)* | `2026-12-12` *(Tuần 1)* | `2027-01-01` *(Tuần 3)* |
| **1.2.2** | Thu thập yêu cầu & viết đặc tả SRS | `27.0` | Dũng | `2026-12-19` *(Tuần 2)* | `2027-01-01` *(Tuần 3)* |
| **1.2.3** | Thiết kế kiến trúc hệ thống & CSDL | `23.0` | Lâm | `2026-12-19` *(Tuần 2)* | `2027-01-01` *(Tuần 3)* |
| **1.3.1** | Xây dựng công cụ & thu thập dữ liệu | `24.0` | Thực (`14h`), Sơn (`10h`) | `2026-12-26` *(Tuần 3)* | `2027-01-08` *(Tuần 4)* |
| **1.3.2** | Làm sạch, chuẩn hóa & gán nhãn 15 ngành | `31.0` | Dũng | `2027-01-02` *(Tuần 4)* | `2027-01-15` *(Tuần 5)* |
| **1.3.3** | Tạo embedding và nạp Vector Database | `17.0` | Dũng (`14h`), Lâm (`3h`) | `2027-01-09` *(Tuần 5)* | `2027-01-15` *(Tuần 5)* |
| **1.4.1** | Xây dựng các Tools cho AI Agent | `25.0` | Lâm | `2027-01-16` *(Tuần 6)* | `2027-01-29` *(Tuần 7)* |
| **1.4.2** | Lập trình điều phối AI Agent (RAG) | `34.0` | Lâm | `2027-01-23` *(Tuần 7)* | `2027-02-12` *(Tuần 9)* |
| **1.4.3** | Phát triển RESTful API Backend | `23.0` | Lâm (`13h`), Hùng (`10h`) | `2027-01-23` *(Tuần 7)* | `2027-02-12` *(Tuần 9)* |
| **1.5.1** | Thiết kế Wireframe và UI/UX Prototype | `19.0` | Hùng | `2027-01-02` *(Tuần 4)* | `2027-01-15` *(Tuần 5)* |
| **1.5.2** | Xây dựng Dashboard xu hướng ngành nghề | `27.0` | Hùng | `2027-01-16` *(Tuần 6)* | `2027-02-05` *(Tuần 8)* |
| **1.5.3** | Xây dựng giao diện Chat AI & tích hợp API | `31.0` | Hùng | `2027-01-30` *(Tuần 8)* | `2027-02-19` *(Tuần 10)* |
| **1.6.1** | Lập kế hoạch và thực thi kiểm thử | `30.0` | Thực | `2027-01-30` *(Tuần 8)* | `2027-02-26` *(Tuần 11)* |
| **1.6.2** | Khảo sát thực nghiệm >= 50 người dùng | `23.0` | Thực (`12h`), Dũng (`11h`) | `2027-02-13` *(Tuần 10)* | `2027-02-26` *(Tuần 11)* |
| **1.6.3** | Hoàn thiện báo cáo NCKH và bàn giao | `33.0` | Sơn *(cả nhóm `R/C`)* | `2027-02-13` *(Tuần 10)* | `2027-03-05` *(Tuần 12)* |
