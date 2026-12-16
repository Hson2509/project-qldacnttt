# Bảng Ước Lượng Nguồn Lực PERT 3 Điểm Theo WBS Và Dự Toán Dự Án

- **Tên dự án:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Mã dự án:** `01-NCKH-CSE392`
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin

---

## 1. Phương Pháp Và Quy Ước Ước Lượng (Bottom-Up + PERT 3 Điểm)

Toàn bộ **18 gói công việc WBS Cấp 3** (`1.1.1` đến `1.6.3`) được ước lượng theo phương pháp **PERT 3 điểm (Three-Point Estimation)** kết hợp tổng hợp **Bottom-Up**, bao gồm đầy đủ **6 nhóm công việc ẩn** thường bị bỏ quên (họp định kỳ và họp xử lý rủi ro; thu thập, làm sạch và gán nhãn dữ liệu; tích hợp các thành phần/API; kiểm thử, sửa lỗi *bug fixing* và chỉnh sửa tài liệu; viết báo cáo NCKH; chuẩn bị slide và kịch bản bảo vệ):

- **$O$ (Optimistic):** Giờ công ước lượng trong điều kiện thuận lợi nhất.
- **$M$ (Most Likely):** Giờ công ước lượng khả dĩ nhất trong điều kiện thực tế.
- **$P$ (Pessimistic):** Giờ công ước lượng khi gặp trở ngại/rủi ro kỹ thuật (`O <= M <= P`).
- **Công thức tính:**
  $$E = \frac{O + 4M + P}{6} \quad (\text{Giờ công kỳ vọng})$$
  $$\sigma_i = \frac{P - O}{6} \quad (\text{Độ lệch chuẩn gói } i \text{ – mức độ bất định})$$
  $$V_i = \sigma_i^2 = \left(\frac{P - O}{6}\right)^2 \quad (\text{Phương sai gói } i)$$
  $$\sigma_{\text{tổng}}^2 = \sum V_i \quad \Longrightarrow \quad \sigma_{\text{tổng}} = \sqrt{\sum V_i} \quad (\text{Độ lệch chuẩn tổng hợp toàn dự án, giả định các gói độc lập thống kê})$$
  $$Z = \frac{T - \sum E}{\sigma_{\text{tổng}}} \quad (\text{Chỉ số chuẩn hóa đánh giá xác suất hoàn thành trong ngưỡng } T\text{ giờ})$$
- **Ngưỡng cảnh báo độ bất định ($\sigma$):**
  - $\sigma \le 2.50$: Rủi ro tiến độ **Thấp**.
  - $2.50 < \sigma \le 3.50$: Rủi ro tiến độ **Trung bình** (cần theo dõi).
  - $\sigma > 3.50$: Rủi ro tiến độ **Cao** (đánh dấu cảnh báo, cần phương án dự phòng).

---

## 2. Bảng Ước Lượng PERT 3 Điểm Cho 100% WBS Cấp 3

| Mã WBS | Gói công việc (WBS Cấp 3) | Milestone | Phụ trách chính | $O$ (giờ) | $M$ (giờ) | $P$ (giờ) | $E$ (giờ) | $\sigma_i$ (giờ) | $V_i = \sigma_i^2$ | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.1.1** | Xác định mục tiêu, phạm vi và kế hoạch | M1 | Nguyễn Hữu Hồng Sơn | 10 | 14 | 18 | **14.0** | 1.33 | 1.78 | Thấp | Soạn 5 tài liệu phạm vi (`01`–`05`), WBS 18 gói, RACI & biểu đồ lịch trình 12 tuần (~2.5–3h/tài liệu). |
| **1.1.2** | Thiết lập môi trường làm việc nhóm | M1 | Nguyễn Hữu Hồng Sơn | 6 | 8 | 16 | **9.0** | 1.67 | 2.78 | Thấp | Cấu hình kho Fork, nhánh `nhom02-66httt1`, GitHub Projects (18 Issues, 4 Milestones) và hướng dẫn thành viên. |
| **1.1.3** | Giám sát tiến độ, rủi ro và phạm vi | M1–M4 | Nguyễn Quang Thực | 18 | 24 | 30 | **24.0** | 2.00 | 4.00 | Thấp | **Công việc ẩn:** Họp nhóm định kỳ 12 tuần (1h/tuần × 12), họp xử lý rủi ro, cập nhật sổ rủi ro, Change Log và rà soát tiến độ. |
| **1.2.1** | Nghiên cứu tổng quan & mô hình liên quan | M1 | Nguyễn Đức Tùng Lâm | 14 | 18 | 28 | **19.0** | 2.33 | 5.44 | Thấp | Đọc và tổng hợp ~10–12 bài báo/tài liệu về AI Agent, RAG, hệ thống hướng nghiệp để viết chương Tổng quan NCKH. |
| **1.2.2** | Thu thập yêu cầu & viết đặc tả SRS | M1 | Nguyễn Tuấn Dũng | 20 | 26 | 38 | **27.0** | 3.00 | 9.00 | Trung bình | Khảo sát nhu cầu sơ bộ, thiết kế Use Case cho 3 luồng nghiệp vụ chính, đặc tả API/UI và rà soát 2 vòng. |
| **1.2.3** | Thiết kế kiến trúc hệ thống & CSDL | M1 | Nguyễn Đức Tùng Lâm | 16 | 22 | 34 | **23.0** | 3.00 | 9.00 | Trung bình | Thiết kế kiến trúc 4 tầng, lược đồ ERD (PostgreSQL/SQLite), cấu trúc chỉ mục Vector DB và luồng Tool-calling. |
| **1.3.1** | Xây dựng công cụ thu thập dữ liệu | M2 | Nguyễn Đức Tùng Lâm | 16 | 22 | 40 | **24.0** | **4.00** | **16.00** | **Cao** | Viết 3–4 script Python thu thập tin tuyển dụng & danh mục ngành; rủi ro cao nếu website đổi HTML hoặc chặn request. |
| **1.3.2** | Làm sạch, chuẩn hóa và gán nhãn dữ liệu | M2 | Nguyễn Tuấn Dũng | 22 | 30 | 44 | **31.0** | **3.67** | **13.44** | **Cao** | **Công việc ẩn:** Lọc trùng, chuẩn hóa kỹ năng/mức lương và phân loại **≥ 5.000 mẫu** vào **≥ 15 nhóm ngành chuẩn**. |
| **1.3.3** | Tạo embedding và nạp Vector Database | M2 | Nguyễn Đức Tùng Lâm | 12 | 16 | 26 | **17.0** | 2.33 | 5.44 | Thấp | Viết pipeline chunking, gọi Embedding model trên Colab/API và nạp 5.000+ vector vào ChromaDB/Qdrant. |
| **1.4.1** | Xây dựng các Tools cho AI Agent | M3 | Nguyễn Đức Tùng Lâm | 18 | 24 | 36 | **25.0** | 3.00 | 9.00 | Trung bình | Lập trình 3 module Tools Python: thống kê xu hướng ngành, phân tích Skill Gap và gợi ý lộ trình học tập. |
| **1.4.2** | Lập trình điều phối AI Agent (RAG) | M3 | Nguyễn Đức Tùng Lâm | 24 | 32 | 52 | **34.0** | **4.67** | **21.78** | **Cao** | Thiết kế System Prompt cho 2 đối tượng (THPT/SV), nối LangChain/LangGraph, tinh chỉnh giảm ảo giác và tối ưu < 6s. |
| **1.4.3** | Phát triển RESTful API Backend | M3 | Nguyễn Đức Tùng Lâm | 16 | 22 | 34 | **23.0** | 3.00 | 9.00 | Trung bình | Xây dựng 6–8 endpoints FastAPI/Flask (`/chat`, `/profile`, `/trends`, `/industries`), lưu lịch sử và viết Swagger docs. |
| **1.5.1** | Thiết kế Wireframe và UI/UX Prototype | M3 | Giáp Văn Hùng | 14 | 18 | 28 | **19.0** | 2.33 | 5.44 | Thấp | Thiết kế Wireframe 4 màn hình chính (Landing, Dashboard, Form hồ sơ, Chat AI) trên Figma/Canva cho Desktop & Mobile. |
| **1.5.2** | Xây dựng Dashboard xu hướng ngành nghề | M3 | Giáp Văn Hùng | 20 | 26 | 38 | **27.0** | 3.00 | 9.00 | Trung bình | Lập trình giao diện Dashboard, bộ lọc 15 nhóm ngành, KPI cards và biểu đồ tương tác (Chart.js/Recharts) Responsive. |
| **1.5.3** | Xây dựng giao diện Chat AI & tích hợp API | M3 | Giáp Văn Hùng | 22 | 30 | 44 | **31.0** | **3.67** | **13.44** | **Cao** | **Công việc ẩn:** Lập trình Form hồ sơ multi-step, khung Chat AI (Quick Prompts, trích dẫn) và tích hợp đồng bộ Backend API. |
| **1.6.1** | Lập kế hoạch và thực thi kiểm thử | M4 | Nguyễn Quang Thực | 22 | 28 | 46 | **30.0** | **4.00** | **16.00** | **Cao** | **Công việc ẩn:** Viết Test Plan, 30+ Test Cases, test API/AI hallucination, đo độ trễ < 6s, phối hợp Dev sửa lỗi (bug fixing) và chỉnh sửa tài liệu kiểm thử. |
| **1.6.2** | Khảo sát thực nghiệm người dùng | M4 | Nguyễn Tuấn Dũng | 16 | 22 | 34 | **23.0** | 3.00 | 9.00 | Trung bình | Thiết kế phiếu khảo sát, tổ chức UAT cho **≥ 50 HS THPT & Sinh viên**, tổng hợp thống kê mức hài lòng (mục tiêu ≥ 80%). |
| **1.6.3** | Hoàn thiện báo cáo NCKH và bàn giao | M4 | Nguyễn Hữu Hồng Sơn | 24 | 32 | 46 | **33.0** | **3.67** | **13.44** | **Cao** | **Công việc ẩn:** Tổng hợp & chỉnh sửa toàn văn báo cáo khoa học NCKH (~50–60 trang), thiết kế slide, chuẩn bị kịch bản bảo vệ, quay/chạy demo và đóng gói repo. |
| **TỔNG** | **Toàn bộ 18 gói WBS Cấp 3** | **12 tuần** | **05 thành viên** | **310** | **414** | **632** | **433.0** | **$\sigma_{\text{tổng}} = 13.15$** | **$\sum V_i = 173.00$** | **6 gói Cao** | **Tổng hợp Bottom-Up 100% phạm vi In-Scope ($\sigma_{\text{tổng}} = \sqrt{173.00} = 13.15\text{h}$).** |

---

## 3. Tổng Hợp Nỗ Lực Bottom-Up Theo WBS Cấp 2 & Quỹ Dự Phòng Rủi Ro

### 3.1. Tổng hợp theo nhóm công việc WBS Cấp 2 (Milestone)

| Mã WBS Cấp 2 | Nhóm công việc (Milestone) | Số gói Cấp 3 | $O$ (giờ) | $M$ (giờ) | $P$ (giờ) | Tổng $E$ (giờ) | Tổng phương sai $\sum V_i$ | $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ | Tỷ trọng $E$ (%) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1** | Khởi tạo và Quản lý dự án | 3 | 34 | 46 | 64 | **47.0** | 8.56 | 2.92 | 10.85% |
| **1.2** | Nghiên cứu tổng quan và Phân tích yêu cầu | 3 | 50 | 66 | 100 | **69.0** | 23.44 | 4.84 | 15.94% |
| **1.3** | Thu thập và Xử lý dữ liệu xu hướng ngành nghề | 3 | 50 | 68 | 110 | **72.0** | 34.89 | 5.91 | 16.63% |
| **1.4** | Phát triển lõi AI Agent và Backend API | 3 | 58 | 78 | 122 | **82.0** | 39.78 | 6.31 | 18.94% |
| **1.5** | Thiết kế UI/UX và Phát triển Frontend Web | 3 | 56 | 74 | 110 | **77.0** | 27.89 | 5.28 | 17.78% |
| **1.6** | Kiểm thử, Đánh giá thực nghiệm và Đóng gói NCKH | 3 | 62 | 82 | 126 | **86.0** | 38.44 | 6.20 | 19.86% |
| | **Tổng nỗ lực cơ sở (Baseline Effort)** | **18** | **310** | **414** | **632** | **433.0 giờ** | **$\sum V_i = 173.00$** | **$\sigma_{\text{tổng}} = 13.15\text{ giờ}$** | **100.00%** |
| | **Quỹ dự phòng rủi ro ước lượng (15% tổng $E$)** | — | — | — | — | **65.0 giờ** | — | *(+4.94 $\sigma_{\text{tổng}}$)* | *(+15.0%)* |
| | **TỔNG NỖ LỰC DỰ KIẾN TOÀN DỰ ÁN** | **18** | — | — | — | **498.0 giờ** | — | — | — |

> **Nhận xét thống kê:** Với $\sum E = \mathbf{433.0\text{ giờ}}$, tổng phương sai $\sigma_{\text{tổng}}^2 = \sum V_i = \mathbf{173.00}$ và độ lệch chuẩn tổng hợp $\sigma_{\text{tổng}} = \sqrt{173.00} = \mathbf{13.15\text{ giờ}}$; tổng nỗ lực dự kiến gồm 15% dự phòng (`498.0 giờ`) nằm an toàn trong quỹ giờ khả dụng toàn nhóm (`558.0 giờ`, dư đệm `60.0 giờ`). Tuy nhiên, cần đối chiếu tải từng cá nhân ở bảng 3.2 để xử lý điểm nghẽn cục bộ.

### 3.2. Tổng hợp giờ công kỳ vọng ($E$) theo người phụ trách chính (Trước cân bằng tải)

*(Dữ liệu đầu vào trực tiếp cho tệp `03_danh_gia_va_can_bang_nguon_luc.md`)*

| STT | Thành viên | Vai trò | Các gói WBS phụ trách chính | Tổng $E$ được giao (giờ) | Quỹ giờ khả dụng (`01`) | `Utilization %` sơ bộ | Trạng thái ban đầu |
| :-: | :--- | :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | **Nguyễn Hữu Hồng Sơn** | PM | `1.1.1`, `1.1.2`, `1.6.3` | **56.0 giờ** | 108.0 giờ | **51.85%** | Dư tải (`< 60%`) |
| 2 | **Nguyễn Tuấn Dũng** | BA | `1.2.2`, `1.3.2`, `1.6.2` | **81.0 giờ** | 108.0 giờ | **75.00%** | Tối ưu (`60%–85%`) |
| 3 | **Nguyễn Đức Tùng Lâm** | AI/BE | `1.2.1`, `1.2.3`, `1.3.1`, `1.3.3`, `1.4.1`, `1.4.2`, `1.4.3` | **165.0 giờ** | 126.0 giờ | **130.95%** | **Quá tải (`> 100%`)** |
| 4 | **Giáp Văn Hùng** | FE/UI | `1.5.1`, `1.5.2`, `1.5.3` | **77.0 giờ** | 108.0 giờ | **71.30%** | Tối ưu (`60%–85%`) |
| 5 | **Nguyễn Quang Thực** | QA | `1.1.3`, `1.6.1` | **54.0 giờ** | 108.0 giờ | **50.00%** | Dư tải (`< 60%`) |
| | **TỔNG CỘNG** | — | **18 gói WBS Cấp 3** | **433.0 giờ** | **558.0 giờ** | **77.60%** | **Cần cân bằng tải cho Lâm** |

### 3.3. Bảng Khoảng Tin Cậy (Confidence Intervals) Và Phân Tích Xác Suất Z-Score

Áp dụng Định lý giới hạn trung tâm cho 18 gói WBS độc lập với giá trị kỳ vọng $\mu = \sum E = \mathbf{433.00\text{ giờ}}$, tổng phương sai $\sum V_i = \mathbf{173.00}$ và độ lệch chuẩn tổng hợp $\sigma_{\text{tổng}} = \sqrt{\sum V_i} = \mathbf{13.15\text{ giờ}}$:

#### A. Khoảng tin cậy ước lượng tổng nỗ lực toàn dự án
| Mức độ tin cậy | Công thức biên độ | Giá trị cận dưới (giờ) | Giá trị cận trên (giờ) | Ý nghĩa quản trị |
| :---: | :---: | :---: | :---: | :--- |
| **68.27%** | $\sum E \pm 1.00 \times \sigma_{\text{tổng}}$ | `419.85` | `446.15` | Khoảng dao động thông thường nếu chỉ phát sinh biến động nhỏ ở 1–2 gói. |
| **90.00%** | $\sum E \pm 1.645 \times \sigma_{\text{tổng}}$ | `411.36` | `454.64` | Biên lập kế hoạch chặt (cần dự phòng tối thiểu `+21.64h` so với baseline). |
| **95.00%** | $\sum E \pm 1.96 \times \sigma_{\text{tổng}}$ | `407.22` | `458.78` | Ngưỡng an toàn chuẩn thống kê (`95%`); cận trên `458.78h` vẫn thấp hơn mốc dự phòng `498.0h`. |
| **99.73%** | $\sum E \pm 3.00 \times \sigma_{\text{tổng}}$ | `393.54` | `472.46` | Kịch bản bất lợi hiếm gặp (3 sigma); cận trên `472.46h` vẫn thấp hơn `498.0h` và quỹ `558.0h`. |

#### B. Đánh giá xác suất hoàn thành theo các mốc giờ công mục tiêu (`Z-Score`)
| Mốc giờ công mục tiêu ($T$) | Công thức $Z = (T - 433.0) / 13.15$ | Giá trị `Z-Score` | Xác suất hoàn thành tích lũy $P(\text{Effort} \le T)$ | Kết luận đánh giá |
| :--- | :---: | :---: | :---: | :--- |
| **Mốc cơ sở (`Baseline`: `433.0 giờ`)** | `(433.0 - 433.0) / 13.15` | `0.00` | **`50.00%`** | Không nên cam kết mốc cứng không có dự phòng vì rủi ro vượt giờ là `50%`. |
| **Mốc `460.0 giờ` (`+27.0h` / `+6.24%`)** | `(460.0 - 433.0) / 13.15` | `+2.05` | **`98.00%`** | Vượt qua ngưỡng tin cậy `95%`, độ an toàn cao. |
| **Mốc `480.0 giờ` (`+47.0h` / `+10.85%`)** | `(480.0 - 433.0) / 13.15` | `+3.57` | **`99.98%`** | Tương ứng mức dự phòng tối thiểu `~10%` theo khuyến nghị TH3. |
| **Mốc kế hoạch có dự phòng 15% (`498.0 giờ`)** | `(498.0 - 433.0) / 13.15` | **`+4.94`** | **`~100.00%`** *(> 99.99%)* | Quỹ dự phòng `+65.0h` (`15% E`) bao phủ vượt ngưỡng $3\sigma$, bảo vệ vững chắc tiến độ. |
| **Trần quỹ giờ khả dụng (`558.0 giờ`)** | `(558.0 - 433.0) / 13.15` | `+9.50` | **`~100.00%`** | Tổng năng lực nhóm còn dư đệm `60.0h` ngay cả khi dùng hết `498.0h`. |

### 3.4. Bảng Cảnh Báo & Biện Pháp Kiểm Soát 6 Gói Rủi Ro Cao ($\sigma$ > 3.50 giờ)

*(Riêng **6 gói cảnh báo Cao** đóng góp tổng phương sai $21.78 + 16.00 + 16.00 + 13.44 \times 3 = \mathbf{94.11 / 173.00}$, chiếm tới **`54.40%`** tổng độ bất định của toàn dự án và cần giám sát ưu tiên hằng tuần ở `1.1.3`)*

| Thứ tự ưu tiên | Mã WBS (`Issue`) | Tên gói công việc | $O / M / P$ (`E`) | $\sigma_i$ (giờ) | $V_i = \sigma_i^2$ | Tỷ trọng phương sai (`V_i / 173`) | Phụ trách sau cân bằng | Nguyên nhân bất định & Biện pháp kiểm soát rủi ro |
| :-: | :---: | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **1** | **`1.4.2`** ([`#13`](https://github.com/Hson2509/project-qldacnttt/issues/13)) | Lập trình điều phối AI Agent (RAG) | `24 / 32 / 52` (**`34.0h`**) | **`4.67`** | **`21.78`** | **`12.59%`** | Lâm (`@ndtlam25012006-hue`) | **Nguyên nhân:** Tinh chỉnh System Prompt cho 2 đối tượng (THPT/SV), giảm ảo giác và tối ưu độ trễ `< 6s`.<br>**Kiểm soát:** Dùng Caching câu hỏi phổ biến, tách Luồng 1 dùng SQL trực tiếp, bố trí quỹ dự phòng `300.000 VNĐ` API. |
| **2** | **`1.3.1`** ([`#9`](https://github.com/Hson2509/project-qldacnttt/issues/9)) | Xây dựng công cụ thu thập dữ liệu | `16 / 22 / 40` (**`24.0h`**) | **`4.00`** | **`16.00`** | **`9.25%`** | Thực (`14h`), Sơn (`10h`) *(Lâm kiểm soát schema)* | **Nguyên nhân:** Cổng tuyển dụng thay đổi HTML hoặc chặn crawl (`robots.txt`/rate limit).<br>**Kiểm soát:** Đẩy sớm khởi động từ Tuần 3 (`2026-12-26`), `delay 1–2s/request`, kết hợp báo cáo mở (TopDev, VietnamWorks, TCTK) & dataset Kaggle có giấy phép hợp lệ. |
| **3** | **`1.6.1`** ([`#15`](https://github.com/Hson2509/project-qldacnttt/issues/15)) | Lập kế hoạch và thực thi kiểm thử | `22 / 28 / 46` (**`30.0h`**) | **`4.00`** | **`16.00`** | **`9.25%`** | Thực (`@quangthuc2312-collab`) | **Nguyên nhân:** Có thể phát sinh nhiều vòng regression khi sửa lỗi (*bug fixing*) AI hallucination & độ trễ `< 6s`.<br>**Kiểm soát:** Áp dụng *Shift-left Testing* từ Tuần 8 (`2027-01-30`), Pair Work với Lâm (`1.4.2`) và Hùng (`1.5.3`) để chốt lỗi sớm. |
| **4** | **`1.3.2`** ([`#10`](https://github.com/Hson2509/project-qldacnttt/issues/10)) | Làm sạch, chuẩn hóa & gán nhãn dữ liệu | `22 / 30 / 44` (**`31.0h`**) | **`3.67`** | **`13.44`** | **`7.77%`** | Dũng (`@nguyentuandung-coder`) | **Nguyên nhân:** Dữ liệu thô nhiễu, trùng lặp nhiều khi gán nhãn `>= 5.000` mẫu vào `>= 15` ngành.<br>**Kiểm soát:** Viết script rule-based lọc trùng & từ điển kỹ năng chuẩn hóa tự động; Thực/Sơn kiểm tra schema đầu vào ngay từ `1.3.1`. |
| **5** | **`1.5.3`** ([`#19`](https://github.com/Hson2509/project-qldacnttt/issues/19)) | Xây dựng giao diện Chat AI & tích hợp API | `22 / 30 / 44` (**`31.0h`**) | **`3.67`** | **`13.44`** | **`7.77%`** | Hùng (`@hunggiap06`) *(Lâm Backup)* | **Nguyên nhân:** Khối lượng tích hợp đa luồng (Form THPT/SV + Chat + trích dẫn + API) và test Responsive.<br>**Kiểm soát:** Chốt API Contract từ M1 (`1.2.3`), dùng Mock API song song và bố trí Lâm hỗ trợ tích hợp API. |
| **6** | **`1.6.3`** ([`#20`](https://github.com/Hson2509/project-qldacnttt/issues/20)) | Hoàn thiện báo cáo NCKH và bàn giao | `24 / 32 / 46` (**`33.0h`**) | **`3.67`** | **`13.44`** | **`7.77%`** | Sơn (`@Hson2509`) *(cả nhóm `R/C`)* | **Nguyên nhân:** Cần nhiều vòng rà soát, chỉnh sửa toàn văn báo cáo 50–60 trang, slide, kịch bản bảo vệ & demo.<br>**Kiểm soát:** Khởi động đồng bộ từ Tuần 10 (`2027-02-13`), phân công cả 5 thành viên viết song song các chương chuyên môn theo `04_raci.md`. |
| | **CỘNG 6 GÓI RỦI RO CAO** | **6 / 18 gói WBS Cấp 3** | — (**`183.0h`**) | — | **`94.11`** | **`54.40%`** | — | **Chiếm `42.26%` giờ công cơ sở (`183/433h`) nhưng đóng góp `54.40%` tổng phương sai toàn dự án.** |

---

## 4. Ước Lượng Tài Nguyên Phi Nhân Sự (Hạ Tầng, Phần Mềm & Dữ Liệu)

| Nhóm RBS | Hạng mục tài nguyên | Đơn vị đo | Khối lượng ước lượng | Thời gian / Giai đoạn dùng | Nguồn cung cấp & Phương án dự phòng |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **2. Hạ tầng tính toán & Thiết bị** | Laptop cá nhân của 05 thành viên (8–16GB RAM) | Máy × Tuần | 5 máy × 12 tuần | M1 – M4 | Tài sản cá nhân sẵn có (0 VNĐ). |
| **2. Hạ tầng tính toán & Thiết bị** | GPU Cloud (Google Colab Free T4) để chạy Embedding | Giờ GPU | ~15 – 20 giờ GPU | M2 (WBS `1.3.3`) | Google Colab Free Tier; dự phòng dùng Kaggle Free GPU (30h/tuần) hoặc CPU local với model nhỏ. |
| **2. Hạ tầng tính toán & Thiết bị** | Thiết bị di động kiểm thử Responsive | Máy | 2–3 máy (Android/iOS) | M3 – M4 | Thiết bị cá nhân + Chrome DevTools Device Mode. |
| **3. Phần mềm & API** | Tài khoản GitHub, VS Code, Draw.io, Canva, Postman | Tài khoản | 5 bộ tài khoản | M1 – M4 | Gói Free / GitHub Education (0 VNĐ). |
| **3. Phần mềm & API** | LLM API (Gemini API / OpenAI API) cho phát triển & UAT | Token (triệu token) | ~8 – 12 triệu token | M3 – M4 | Gemini API Free Tier (rate limit miễn phí) + Credit dự phòng cho giai đoạn UAT 50 người dùng. |
| **3. Phần mềm & API** | CSDL PostgreSQL / SQLite & Vector DB (ChromaDB) | Dung lượng (GB) | ~2.0 GB lưu trữ | M2 – M4 | Chạy local hoặc Supabase/Neon Free Tier (500MB–2GB). |
| **3. Dữ liệu NCKH** | Bộ dữ liệu tuyển dụng & báo cáo ngành nghề Việt Nam | Mẫu dữ liệu / GB | **≥ 5.000 mẫu** (~1.5 GB thô & sạch) | M2 – M4 | Crawl công khai hợp pháp + báo cáo thị trường mở (TopDev, VietnamWorks report, Tổng cục Thống kê). |

---

## 5. Dự Toán Ngân Sách & Chi Phí Dự Án (Budget & Contingency)

Dự toán được lập gồm 2 phần: **(A) Chi phí trực tiếp bằng tiền** (sinh viên chi trả thực tế) và **(B) Chi phí nhân công quy đổi giả định** (nhằm thực hành chuẩn mực lập dự toán dự án CNTT theo quy chuẩn RBS).

### 5.1. Chi phí trực tiếp dự kiến (Direct Costs)

| STT | Khoản mục chi phí trực tiếp | Đơn vị | Số lượng | Đơn giá (VNĐ) | Thành tiền (VNĐ) | Ghi chú |
| :-: | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | Hạ tầng GitHub, Colab, ChromaDB, Figma/Canva | Gói | 1 | 0 | **0** | Sử dụng hoàn toàn gói Free / Education Tier. |
| 2 | Dự phòng API LLM (Gemini/OpenAI trả phí khi UAT 50 người) | Gói quota | 1 | 300.000 | **300.000** | Chỉ kích hoạt nếu Free Tier bị giới hạn RPM khi test đồng thời. |
| 3 | Hosting Web Demo tạm thời (Render/Vercel/Railway) | Tháng | 1 | 200.000 | **200.000** | Ưu tiên Free Tier; dự phòng gói cơ bản tuần bảo vệ NCKH. |
| 4 | In ấn quyển báo cáo NCKH, tài liệu phục vụ hội đồng | Bộ | 4 | 75.000 | **300.000** | In màu bìa + đóng quyển phục vụ bảo vệ. |
| 5 | Chi phí hỗ trợ khảo sát thực nghiệm (≥ 50 HS/SV) | Đợt | 1 | 200.000 | **200.000** | Khảo sát online Google Forms là chính, chi nhỏ cho truyền thông/mini-gift. |
| | **Tổng chi phí trực tiếp cơ sở** | | | | **1.000.000 VNĐ** | |
| | **Dự phòng rủi ro chi phí trực tiếp (15%)** | | | | **150.000 VNĐ** | |
| | **TỔNG NGÂN SÁCH TRỰC TIẾP CẦN CHI** | | | | **1.150.000 VNĐ** | (~230.000 VNĐ/thành viên nếu dùng hết mức dự phòng) |

### 5.2. Dự toán chi phí nhân công quy đổi giả định (tham chiếu quản trị dự án CNTT)

*(Áp dụng đơn giá giả định mức thực tập sinh/Junior tại Việt Nam để quy đổi giá trị công sức 433.0 giờ công)*

| Vai trò | Số giờ công ($E$) | Đơn giá giả định (VNĐ/giờ) | Thành tiền quy đổi (VNĐ) |
| :--- | :---: | :---: | :---: |
| PM (`Nguyễn Hữu Hồng Sơn`) | 56.0 | 80.000 | 4.480.000 |
| BA (`Nguyễn Tuấn Dũng`) | 81.0 | 75.000 | 6.075.000 |
| AI / Backend Dev (`Nguyễn Đức Tùng Lâm`) | 165.0 | 90.000 | 14.850.000 |
| Frontend / UI Dev (`Giáp Văn Hùng`) | 77.0 | 75.000 | 5.775.000 |
| QA / Tester (`Nguyễn Quang Thực`) | 54.0 | 70.000 | 3.780.000 |
| **Tổng giá trị nhân công cơ sở** | **433.0 giờ** | — | **34.960.000 VNĐ** |
| **Quỹ dự phòng rủi ro nhân công (15%)** | **65.0 giờ** | ~80.700 *(TB)* | **5.244.000 VNĐ** |
| **TỔNG GIÁ TRỊ DỰ TOÁN QUY ĐỔI (Gồm chi phí trực tiếp)** | **498.0 giờ** | — | **41.354.000 VNĐ** |
