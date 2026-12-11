# Dự Toán Chi Phí, Hạ Tầng Tính Toán, Công Cụ Và Dữ Liệu Dự Án

- **Tên dự án:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Mã dự án:** `01-NCKH-CSE392`
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Giảng viên hướng dẫn:** ThS. Đỗ Cường
- **Người biên soạn tài liệu:** Nguyễn Đức Tùng Lâm (MSV: `2451160802` - Thành viên Dev AI/Backend)
- **Tài liệu tham chiếu đầu vào:**
  - `01_co_cau_va_nang_luc_nguon_luc.md` (RBS, cấu hình thiết bị, công cụ & quỹ giờ khả dụng)
  - `02_bang_uoc_luong_pert_wbs.md` (Ước lượng PERT 18 gói WBS Cấp 3, tài nguyên phi nhân sự & tổng hợp dự toán)
  - `../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md` (Ranh giới In-Scope / Out-of-Scope & chỉ tiêu cam kết)

---

## 1. Mục Đích Và Phạm Vi Tài Liệu

Tài liệu này chi tiết hóa các nhóm nguồn lực phi nhân sự (**RBS Nhóm 2, Nhóm 3**) và ngân sách dự toán (**RBS Nhóm 4**) cho dự án trong **12 tuần (4 Milestones: M1–M4)**, bao gồm:
1. Định lượng hạ tầng phần cứng, tài nguyên Cloud/GPU, phần mềm, API LLM và bộ dữ liệu NCKH kèm **Cơ sở ước lượng (Basis of Estimates)** rõ ràng.
2. Lập bảng dự toán chi phí trực tiếp, chi phí nhân công quy đổi giả định và quỹ dự phòng rủi ro **15%** đồng bộ 100% với tệp `02_bang_uoc_luong_pert_wbs.md`.
3. Đánh giá tính khả thi của hạ tầng, dữ liệu, hạn mức API và khả năng chi trả thực tế của sinh viên kèm phương án thay thế miễn phí/mã nguồn mở (đáp ứng tiêu chí **C03, C04, C07, C08, C12** của Task 03).

---

## 2. Dự Toán Hạ Tầng Tính Toán & Thiết Bị (RBS Nhóm 2)

### 2.1. Định lượng thiết bị và tài nguyên tính toán theo giai đoạn

| Mã RBS | Hạng mục hạ tầng / Thiết bị | Đơn vị đo | Khối lượng ước lượng | Giai đoạn sử dụng | Gói WBS liên quan | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **2.1** | **Laptop cá nhân của 05 thành viên** *(CPU Core i5/Ryzen 5–i7, RAM 8–16GB, SSD 256–512GB, GPU tích hợp)* | Máy × Tuần | **5 máy × 12 tuần** | M1 – M4 | `1.1.1` – `1.6.3` | Phục vụ toàn bộ hoạt động soạn thảo, lập trình Backend/Frontend, chạy DB cục bộ, kiểm thử và tổng hợp báo cáo; sử dụng tài sản cá nhân sẵn có. |
| **2.2** | **Cloud GPU (Google Colab Free T4 – 15GB VRAM)** | Giờ GPU | **15 – 20 giờ GPU** | M2 | `1.3.3` | Sinh vector embedding cho **≥ 5.000 mẫu** dữ liệu ngành nghề (~15.000–25.000 chunks sau tách đoạn): thời gian chạy thực tế ~2–3h/lần + 3–4 vòng thử nghiệm chunk size & tái lập chỉ mục + thời gian thiết lập môi trường. |
| **2.3** | **Thiết bị di động cá nhân kiểm thử Responsive** *(Android / iOS)* | Máy | **2 – 3 máy** | M3 – M4 | `1.5.2`, `1.5.3`, `1.6.1`, `1.6.2` | Kiểm thử thực tế giao diện Dashboard, Form hồ sơ và khung Chat AI trên màn hình điện thoại (viewport 360px–430px), kết hợp Chrome DevTools Device Mode. |

### 2.2. Dự toán dung lượng lưu trữ cục bộ & CSDL

| Thành phần lưu trữ | Công nghệ dự kiến | Dung lượng ước lượng | Giai đoạn | Cơ sở ước lượng |
| :--- | :--- | :---: | :---: | :--- |
| **Dữ liệu thô & sạch (Raw / Clean Dataset)** | JSON / CSV cục bộ | **~1.5 GB** | M2 – M4 | ≥ 5.000 tin tuyển dụng & báo cáo thị trường (mỗi bản ghi kèm metadata, log crawl, bản trung gian trước/sau làm sạch và 15 tệp phân nhóm ngành). |
| **CSDL Quan hệ (Relational DB)** | PostgreSQL / SQLite | **~0.2 GB** | M2 – M4 | Lưu bảng danh mục 15 nhóm ngành, số liệu thống kê tổng hợp, hồ sơ khảo sát người dùng và lịch sử phiên chat UAT (≥ 50 người dùng). |
| **Vector Database (Embedding Index)** | ChromaDB / Qdrant | **~0.3 – 0.5 GB** | M2 – M4 | ~15.000–25.000 vector (chiều 384–768 hoặc 1536) + HNSW index + payload văn bản nguồn trích dẫn; tổng cộng lưu trữ CSDL khoảng **~2.0 GB** (khớp tệp `02`). |

---

## 3. Dự Toán Phần Mềm, Công Cụ, API Và Bộ Dữ Liệu NCKH (RBS Nhóm 3)

### 3.1. Phần mềm, nền tảng quản lý và môi trường phát triển

| Mã RBS | Hạng mục phần mềm / Công cụ | Đơn vị đo | Khối lượng | Phiên bản / Gói sử dụng | Giai đoạn | Chi phí dự kiến |
| :---: | :--- | :---: | :---: | :--- | :---: | :---: |
| **3.1** | Git, GitHub & GitHub Projects | Tài khoản | **5 tài khoản** | Free Plan / GitHub Education | M1 – M4 | 0 VNĐ |
| **3.1** | Canva, Figma, Draw.io | Tài khoản | **5 tài khoản** | Free / Education Plan | M1, M3, M4 | 0 VNĐ |
| **3.2** | Visual Studio Code, Python (`>= 3.10`), Node.js (`>= 18`) | Bộ cài đặt | **5 bộ** | Mã nguồn mở / Free | M1 – M4 | 0 VNĐ |
| **3.2** | FastAPI/Flask, LangChain/LangGraph, React/Next.js, ChromaDB, PostgreSQL/SQLite | Thư viện / Engine | **1 bộ stack** | Mã nguồn mở (MIT/Apache 2.0) | M2 – M4 | 0 VNĐ |
| **3.2** | Swagger UI, Postman, Google Forms, Excel | Công cụ | **5 bộ** | Free Plan / Tài khoản sinh viên | M1, M3, M4 | 0 VNĐ |

### 3.2. Định lượng tiêu thụ LLM API & Embedding API (Token Budget)

| Hạng mục sử dụng API | Giai đoạn & Gói WBS | Số lượt gọi ước tính | Trung bình token / lượt | Tổng token ước lượng | Cơ sở ước lượng (Basis of Estimates) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1. Tạo Embedding cho Vector DB** | M2 (`1.3.3`) | ~20.000 – 25.000 chunks *(×2 vòng test)* | ~200 – 300 tokens/chunk | **~1.0 – 1.5 triệu token** *(hoặc 0 token API nếu chạy local/Colab)* | Ưu tiên chạy mô hình Embedding tiếng Việt/đa ngôn ngữ miễn phí trên Colab T4; dự phòng dùng Gemini/OpenAI Embedding API. |
| **2. Phát triển & tinh chỉnh AI Agent** | M3 (`1.4.1`, `1.4.2`) | ~600 – 800 lượt | ~3.000 – 4.000 tokens *(Input + Output)* | **~2.0 – 3.0 triệu token** | Thử nghiệm System Prompt, RAG top-k (`k=4..6`), Tool-calling 3 công cụ cho 2 luồng THPT & Sinh viên (~25–30 lượt/ngày trong 4 tuần). |
| **3. Kiểm thử QA, đo độ trễ & giảm ảo giác** | M4 (`1.6.1`) | ~500 – 700 lượt | ~3.000 – 4.000 tokens | **~1.5 – 2.5 triệu token** | Chạy tối thiểu 30+ Test Cases qua nhiều vòng hồi quy (regression test) sau khi sửa lỗi prompt và backend. |
| **4. Khảo sát thực nghiệm UAT (≥ 50 HS/SV)** | M4 (`1.6.2`) | ~750 – 1.250 lượt *(50–60 người × 15–20 câu/người)* | ~3.500 – 4.000 tokens | **~3.5 – 5.0 triệu token** | Mỗi người dùng thử cả Luồng 2 (phân tích hồ sơ) và Luồng 3 (hỏi đáp lộ trình nhiều vòng có ngữ cảnh lịch sử chat). |
| **TỔNG CỘNG TOKEN DỰ KIẾN** | **M2 – M4** | **~1.850 – 2.750 lượt chat** *(+ embedding)* | — | **~8.0 – 12.0 triệu token** | Khớp chính xác dải **8 – 12 triệu token** đã khai báo ở Mục 4 tệp `02_bang_uoc_luong_pert_wbs.md`. |

### 3.3. Định lượng nguồn bộ dữ liệu NCKH (RBS 3.4)

| Thành phần dữ liệu | Quy mô cam kết | Định dạng | Nguồn thu thập hợp pháp | Phân bổ công việc (`WBS`) |
| :--- | :---: | :---: | :--- | :--- |
| **Tin tuyển dụng thị trường lao động VN** | **≥ 4.500 mẫu** sạch | JSON / CSV | Cổng tuyển dụng công khai cho phép truy cập hợp pháp (không vượt rào chống bot, không thu thập dữ liệu cá nhân nhạy cảm) | `1.3.1` (Lâm thu thập) → `1.3.2` (Dũng làm sạch, gắn nhãn 15 ngành) |
| **Báo cáo thị trường & Danh mục ngành đào tạo** | **≥ 500 mục** tri thức chuẩn hóa | JSON / Markdown | Báo cáo thường niên mở (TopDev, VietnamWorks, Navigos), số liệu Tổng cục Thống kê, danh mục mã ngành đại học/tổ hợp môn THPT | `1.3.1`, `1.3.2` |
| **Tổng bộ dữ liệu NCKH chuẩn hóa** | **≥ 5.000 mẫu (~1.5 GB)** thuộc **≥ 15 nhóm ngành** | RDB + Vector DB (`~2.0 GB`) | Đáp ứng 100% Scope Baseline tại `02_tuyen_bo_pham_vi.md` | Nạp vào CSDL & Vector DB tại `1.3.3` |

---

## 4. Dự Toán Ngân Sách & Dự Phòng Rủi Ro (RBS Nhóm 4)

Thực hiện tách bạch rõ ràng theo quy chuẩn Task 03 gồm: **(4.1) Chi phí trực tiếp bằng tiền mặt** mà nhóm dự kiến chi trả và **(4.2) Chi phí nhân công quy đổi giả định** phục vụ thực hành quản trị dự toán dự án CNTT.

### 4.1. Bảng dự toán chi phí trực tiếp (Direct Costs) theo kịch bản

| STT | Khoản mục chi phí trực tiếp | Đơn vị | SL | Đơn giá (VNĐ) | Kịch bản Tối ưu Free Tier (VNĐ) | Kịch bản Dự phòng Tối đa (VNĐ) | Thời điểm chi (Milestone) | Điều kiện kích hoạt & Ghi chú |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | Hạ tầng GitHub, Google Colab, ChromaDB, Figma/Canva, VS Code | Gói | 1 | 0 | 0 | **0** | M1 – M4 | Miễn phí 100% qua gói Free / Education Tier. |
| 2 | Dự phòng API LLM (Gemini / OpenAI trả phí) | Gói quota | 1 | 300.000 | 0 | **300.000** | M3 – M4 | Mặc định dùng Gemini API Free Tier; chỉ kích hoạt nếu bị giới hạn RPM khi test đồng thời ở UAT. |
| 3 | Hosting Web Demo tạm thời (Render / Vercel / Railway) | Tháng | 1 | 200.000 | 0 | **200.000** | M4 | Mặc định chạy Vercel/Render Free Tier hoặc demo localhost; chỉ thuê 1 tháng tuần bảo vệ nếu cần ổn định cao. |
| 4 | In ấn quyển báo cáo NCKH, tài liệu phục vụ hội đồng | Bộ | 4 | 75.000 | 300.000 | **300.000** | M4 (`1.6.3`) | Bắt buộc chi khi nộp quyển cứng bảo vệ NCKH (4 bản cho GVHD & hội đồng). |
| 5 | Chi phí hỗ trợ khảo sát thực nghiệm (≥ 50 HS/SV) | Đợt | 1 | 200.000 | 200.000 | **200.000** | M4 (`1.6.2`) | Hỗ trợ truyền thông/mini-gift khích lệ ≥ 50 HS THPT & SV hoàn thành khảo sát UAT đầy đủ. |
| | **Tổng chi phí trực tiếp cơ sở (Baseline)** | | | | **500.000 VNĐ** | **1.000.000 VNĐ** | | Khớp 100% Mục 5.1 tệp `02_bang_uoc_luong_pert_wbs.md`. |
| | **Quỹ dự phòng rủi ro chi phí trực tiếp (15%)** | | | | **75.000 VNĐ** | **150.000 VNĐ** | M3 – M4 | Tách riêng theo chuẩn Contingency Reserve (10%–20%). |
| | **TỔNG NGÂN SÁCH TRỰC TIẾP CẦN CHUẨN BỊ** | | | | **575.000 VNĐ** | **1.150.000 VNĐ** | | Mức đóng góp tối đa **~230.000 VNĐ/thành viên** (hoặc **~115.000 VNĐ/người** ở kịch bản tối ưu). |

### 4.2. Phân bổ dòng tiền chi phí trực tiếp theo Milestone (Cashflow Plan)

| Giai đoạn / Milestone | Thời lượng | Chi phí cơ sở (VNĐ) | Dự phòng 15% (VNĐ) | Tổng dự kiến giải ngân (VNĐ) | Khoản mục phát sinh chính |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **M1: Khởi tạo, Nghiên cứu & Phân tích** | Tuần 1–3 | 0 | 0 | **0** | Hoàn toàn sử dụng công cụ miễn phí. |
| **M2: Thu thập & Xử lý dữ liệu** | Tuần 4–5 | 0 | 0 | **0** | Sử dụng laptop cá nhân + Colab Free T4. |
| **M3: Phát triển AI Agent, Backend & Frontend** | Tuần 6–10 | 300.000 *(nếu cần)* | 45.000 | **345.000** | Dự phòng quota LLM API khi test tích hợp cường độ cao. |
| **M4: Kiểm thử, Khảo sát UAT & Bảo vệ NCKH** | Tuần 11–12 | 700.000 | 105.000 | **805.000** | Hosting bảo vệ, khảo sát ≥ 50 HS/SV và in 4 bộ báo cáo. |
| **TỔNG CỘNG (12 TUẦN)** | **12 tuần** | **1.000.000** | **150.000** | **1.150.000** | **Trung bình ~230.000 VNĐ/thành viên (mức trần).** |

### 4.3. Dự toán chi phí nhân công quy đổi giả định (Imputed Labor Cost)

*(Tham chiếu chuẩn lập dự toán dự án CNTT với đơn giá giả định mức Thực tập sinh/Junior tại Việt Nam trên tổng nỗ lực cơ sở **433.0 giờ** từ bảng PERT trước cân bằng tải tại tệp `02`.)*

| STT | Vai trò & Thành viên phụ trách chính | Giờ công cơ sở $E$ (giờ) | Đơn giá giả định (VNĐ/giờ) | Thành tiền quy đổi (VNĐ) | Tỷ trọng giá trị |
| :-: | :--- | :---: | :---: | :---: | :---: |
| 1 | **PM** (`Nguyễn Hữu Hồng Sơn`) | 56.0 | 80.000 | **4.480.000** | 12.81% |
| 2 | **BA** (`Nguyễn Tuấn Dũng`) | 81.0 | 75.000 | **6.075.000** | 17.38% |
| 3 | **AI / Backend Dev** (`Nguyễn Đức Tùng Lâm`) | 165.0 | 90.000 | **14.850.000** | 42.48% |
| 4 | **Frontend / UI Dev** (`Giáp Văn Hùng`) | 77.0 | 75.000 | **5.775.000** | 16.52% |
| 5 | **QA / Tester** (`Nguyễn Quang Thực`) | 54.0 | 70.000 | **3.780.000** | 10.81% |
| | **Tổng giá trị nhân công cơ sở** | **433.0 giờ** | **~80.739** *(TB gia quyền)* | **34.960.000 VNĐ** | **100.00%** |
| | **Quỹ dự phòng rủi ro nhân công (15%)** | **65.0 giờ** | ~80.700 *(TB)* | **5.244.000 VNĐ** | *(+15.00%)* |
| | **Tổng giá trị nhân công quy đổi (gồm dự phòng)** | **498.0 giờ** | — | **40.204.000 VNĐ** | — |
| | **TỔNG GIÁ TRỊ DỰ TOÁN TOÀN DỰ ÁN** *(Nhân công + Chi phí trực tiếp)* | **498.0 giờ** | — | **41.354.000 VNĐ** | Khớp 100% Mục 5.2 tệp `02`. |

> **Lưu ý đồng bộ:** Số giờ công theo từng thành viên trên đây là dữ liệu **trước cân bằng tải** từ tệp `02_bang_uoc_luong_pert_wbs.md`. Sau khi thực hiện cân bằng tải cho vị trí AI/Backend Dev (hiện đang ở mức `130.95%` tại `02`) trong tệp `03_danh_gia_va_can_bang_nguon_luc.md`, tổng giờ cơ sở **433.0 giờ** giữ nguyên nhưng chi phí nhân công quy đổi theo từng cá nhân sẽ được điều chỉnh tương ứng theo phân công mới.

---

## 5. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách (Phần 2.3 & Checklist C12)

| Trục đánh giá | Hiện trạng & Ràng buộc thực tế | Mức độ khả thi | Rủi ro tiềm ẩn | Phương án dự phòng / Thay thế miễn phí |
| :--- | :--- | :---: | :--- | :--- |
| **1. Phần cứng & Cloud GPU** | 05 laptop cá nhân (8–16GB RAM, SSD 256–512GB) chạy tốt IDE, Backend FastAPI, Frontend React và ChromaDB local. Sinh embedding ~20k chunks bằng Google Colab Free T4 chỉ mất ~15–20 giờ GPU trong tuần 4–5. | **Cao (Khả thi)** | Google Colab ngắt phiên hoặc giới hạn thời gian GPU T4 vào giờ cao điểm. | Chuyển sang **Kaggle Free GPU** (hạn mức 30 giờ/tuần), hoặc dùng model nhẹ (`all-MiniLM-L6-v2` / `intfloat/multilingual-e5-small`) chạy theo batch nhỏ trên CPU local qua đêm, hoặc gọi Embedding Free Tier qua API. |
| **2. Dữ liệu NCKH (≥ 5.000 mẫu, ≥ 15 ngành)** | Nguồn tin tuyển dụng công khai + báo cáo thị trường mở (TopDev, VietnamWorks, TCTK) cho phép thu thập và trích xuất dữ liệu thống kê; quy mô lưu trữ chỉ ~1.5–2.0 GB. | **Trung bình – Cao** | Trang tuyển dụng thay đổi cấu trúc HTML hoặc chặn request liên tục (`WBS 1.3.1` có $\sigma = 4.00$h); khối lượng làm sạch/gán nhãn `≥ 5.000` mẫu trong 2 tuần (`M2`) khá nặng. | Tuân thủ `rate limit` (`delay 1–2s/request`), ưu tiên nguồn có API/JSON công khai hoặc file báo cáo chính thức; viết script rule-based chuẩn hóa tự động kết hợp từ điển kỹ năng để giảm công gán nhãn thủ công. |
| **3. Hạn mức LLM API & Độ trễ `< 6s`** | Gemini API Free Tier đủ đáp ứng giai đoạn phát triển (`M3`) và test chức năng đơn lẻ (`M4`). Tuy nhiên khi UAT đồng thời **≥ 50 HS/SV**, ngưỡng RPM (Requests Per Minute) của gói Free có thể bị nghẽn. | **Trung bình – Cao** | Vượt ngưỡng `429 Too Many Requests` trong phiên khảo sát tập trung hoặc phản hồi chậm `> 6 giây`. | (1) Triển khai **Caching** câu hỏi phổ biến và tách Luồng 1 (Dashboard thống kê) truy vấn trực tiếp SQL/RDB không tốn LLM token; (2) Chia nhóm UAT theo khung giờ; (3) Kích hoạt gói dự phòng **300.000 VNĐ** hoặc dùng model flash/nhẹ tốc độ cao. |
| **4. Ngân sách sinh viên** | Kịch bản tối ưu chỉ mất **575.000 VNĐ** (~115k/người); kịch bản dự phòng tối đa **1.150.000 VNĐ** (~230k/người) cho toàn bộ 12 tuần. | **Rất cao (Khả thi)** | Phát sinh chi phí ngoài dự kiến nếu thuê server cloud dài ngày hoặc dùng model LLM trả phí đắt tiền. | Triển khai Backend/Frontend bằng **Render/Vercel/Supabase Free Tier** hoặc chạy trực tiếp trên máy chủ cục bộ khi bảo vệ; giữ chặt quỹ dự phòng **15%** (`150.000 VNĐ`). |

---

## 6. Kiểm Soát Ranh Giới Phạm Vi Trong Dự Toán (Out-of-Scope Check – Checklist C03)

Đối chiếu trực tiếp với danh mục **Ngoài phạm vi (Out-of-Scope)** tại tệp `02_tuyen_bo_pham_vi.md`, bản dự toán này **cam kết loại trừ hoàn toàn** các hạng mục sau để tránh đội chi phí và phình phạm vi:
1. **Không** dự toán chi phí thuê cụm GPU chuyên dụng để tự huấn luyện (`pre-train`) hay `fine-tune` mô hình LLM quy mô lớn từ đầu.
2. **Không** dự toán chi phí đăng ký tài khoản phát hành ứng dụng di động (**Apple Developer Program $99/năm**, **Google Play Console $25**) do hệ thống chỉ xây dựng **Web Prototype Responsive**.
3. **Không** dự toán chi phí tích hợp cổng thanh toán trực tuyến, tên miền thương mại dài hạn hay hạ tầng đa thuê bao (multi-tenant) cho doanh nghiệp/nhà trường.
4. **Không** dự toán chi phí mua dữ liệu độc quyền hay sử dụng công cụ vượt rào kỹ thuật để thu thập dữ liệu từ các nền tảng cấm crawl.
