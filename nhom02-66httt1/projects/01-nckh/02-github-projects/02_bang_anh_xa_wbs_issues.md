# Bảng Ánh Xạ Truy Vết WBS – GitHub Issues (Task 02)

- **Tên dự án NCKH:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Mã dự án:** `01-NCKH-CSE392`
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Giảng viên hướng dẫn:** ThS. Đỗ Cường
---

## 1. Quy Ước Truy Vết Và Đồng Bộ Dữ Liệu

1. **Nguyên tắc ánh xạ 1-1:** Toàn bộ **18 gói công việc WBS Cấp 3** (`1.1.1` – `1.6.3`) từ `03_wbs_phan_ra_cong_viec.md` được tạo thành 18 GitHub Issues trên kho `Hson2509/project-qldacnttt`, gắn vào **6 Milestones** tương ứng WBS Cấp 2.
2. **Danh sách tài khoản GitHub thành viên:**
   - **Nguyễn Hữu Hồng Sơn (PM):** `@Hson2509`
   - **Nguyễn Tuấn Dũng (BA):** `@nguyentuandung-coder`
   - **Nguyễn Đức Tùng Lâm (AI/BE):** `@ndtlam25012006-hue`
   - **Giáp Văn Hùng (FE/UI):** `@hunggiap06`
   - **Nguyễn Quang Thực (QA):** `@quangthuc2312-collab`
3. **Đồng bộ ước lượng & lịch trình:** Các trường `Estimate` ($E$), `Start Date` và `Target Date` được đối chiếu theo phương án sau cân bằng tải tại `03_danh_gia_va_can_bang_nguon_luc.md` (tổng nỗ lực `433.0 giờ`, khung 12 tuần `2026-12-12` → `2027-03-05`) và hiển thị thực tế trên GitHub Project `Nhom_02`.
4. **Quy tắc liên kết commit (`Refs #<id>` / `Closes #<id>`):**
   - Trong quá trình làm việc, commit trung gian sử dụng `Refs #<id>` (ví dụ `Refs #7` cho `WBS-1.2.2`) để tham chiếu tiến độ về Issue tương ứng trên GitHub.
   - Chỉ đóng Issue (`Closed` / `Done`) khi gói công việc đáp ứng đủ **Tiêu chí nghiệm thu (Acceptance Criteria)** và được PM (`@Hson2509`) duyệt.

---

## 2. Bảng Ánh Xạ Tổng Thể 18 Gói WBS Cấp 3 Sang GitHub Issues

*(Dữ liệu trích xuất trực tiếp từ tab [Issues](https://github.com/Hson2509/project-qldacnttt/issues) và [Project Nhom_02](https://github.com/users/Hson2509/projects/13))*

| Mã WBS | Tên gói công việc (WBS Cấp 3) | Milestone (WBS Cấp 2) | Mã Issue | `Assignees` thực tế | Labels / Priority | Phụ thuộc (`Depends on`) | `Estimate` (giờ) | `Start Date` | `Target Date` | Trạng thái (`Project` / `Issue`) |
| :---: | :--- | :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | Xác định mục tiêu, phạm vi và kế hoạch | `1.1 Khởi tạo và Quản lý dự án` | [`#3`](https://github.com/Hson2509/project-qldacnttt/issues/3) | `@Hson2509` | `type:docs` · `High` | Không có | `14.0` | `2026-12-12` | `2026-12-18` | `Done` (`Closed`) |
| **1.1.2** | Thiết lập môi trường làm việc nhóm & Git | `1.6` *(cần chỉnh về `1.1`)* | [`#4`](https://github.com/Hson2509/project-qldacnttt/issues/4) | `@Hson2509` | `type:research` · `Medium` | `Depends on #3` | `9.0` | `2026-12-12` | `2026-12-25` | `Done` (`Closed`) |
| **1.1.3** | Giám sát tiến độ, rủi ro và phạm vi | `1.6` *(cần chỉnh về `1.1`)* | [`#5`](https://github.com/Hson2509/project-qldacnttt/issues/5) | `@quangthuc2312-collab` | `type:test` · `High` | `Depends on #3, #4` | `24.0` | `2026-12-12` | `2027-03-05` | `Todo` (`Open`) |
| **1.2.1** | Nghiên cứu tổng quan & mô hình liên quan | `1.2 Nghiên cứu tổng quan và Phân tích yêu cầu` | [`#6`](https://github.com/Hson2509/project-qldacnttt/issues/6) | `@ndtlam25012006-hue` | `type:docs` · `Medium` | `Depends on #3` | `19.0` | `2026-12-12` | `2027-01-01` | `In progress` (`Open`) |
| **1.2.2** | Thu thập yêu cầu & viết đặc tả SRS | `1.2 Nghiên cứu tổng quan và Phân tích yêu cầu` | [`#7`](https://github.com/Hson2509/project-qldacnttt/issues/7) | **`@nguyentuandung-coder`** | `type:docs` · `Medium` | `Depends on #3` | `27.0` | `2026-12-19` | `2027-01-01` | `In progress` (`Open`) |
| **1.2.3** | Thiết kế kiến trúc hệ thống & CSDL | `1.2 Nghiên cứu tổng quan và Phân tích yêu cầu` | [`#8`](https://github.com/Hson2509/project-qldacnttt/issues/8) | `@ndtlam25012006-hue` | `type:docs` · `High` | `Depends on #6, #7` | `23.0` | `2026-12-19` | `2027-01-01` | `In progress` (`Open`) |
| **1.3.1** | Xây dựng công cụ & thu thập dữ liệu | `1.3 Thu thập và Xử lý dữ liệu xu hướng ngành nghề` | [`#9`](https://github.com/Hson2509/project-qldacnttt/issues/9) | `@ndtlam25012006-hue` | `type:research` · `High` | `Depends on #8` | `24.0` | `2026-12-26` | `2027-01-08` | *(Chưa gắn Project)* (`Open`) |
| **1.3.2** | Làm sạch, chuẩn hóa & gán nhãn 15 ngành | `1.3 Thu thập và Xử lý dữ liệu xu hướng ngành nghề` | [`#10`](https://github.com/Hson2509/project-qldacnttt/issues/10) | **`@nguyentuandung-coder`** | `type:research` · `High` | `Depends on #9` | `31.0` | `2027-01-02` | `2027-01-15` | `Todo` (`Open`) |
| **1.3.3** | Tạo embedding và nạp Vector Database | `1.3 Thu thập và Xử lý dữ liệu xu hướng ngành nghề` | [`#11`](https://github.com/Hson2509/project-qldacnttt/issues/11) | `@ndtlam25012006-hue` *(phối hợp `@nguyentuandung-coder`)* | `type:research` · `High` | `Depends on #8, #10` | `17.0` | `2027-01-09` | `2027-01-15` | `Todo` (`Open`) |
| **1.4.1** | Xây dựng các Tools cho AI Agent | `1.4 Phát triển lõi AI Agent và Backend API` | [`#12`](https://github.com/Hson2509/project-qldacnttt/issues/12) | `@hunggiap06` | `type:dev` · `High` | `Depends on #8, #11` | `25.0` | `2027-01-16` | `2027-01-29` | `In review/Testing` (`Open`) |
| **1.4.2** | Lập trình điều phối AI Agent (RAG) | `1.4 Phát triển lõi AI Agent và Backend API` | [`#13`](https://github.com/Hson2509/project-qldacnttt/issues/13) | `@ndtlam25012006-hue` | `type:dev` · `High` | `Depends on #11, #12` | `34.0` | `2027-01-23` | `2027-02-12` *(trên Project đang ghi `Jan 12`)* | `In review/Testing` (`Open`) |
| **1.4.3** | Phát triển RESTful API Backend | `1.4 Phát triển lõi AI Agent và Backend API` | [`#14`](https://github.com/Hson2509/project-qldacnttt/issues/14) | `@hunggiap06`, `@ndtlam25012006-hue` | `type:dev` · `High` | `Depends on #8, #12, #13` | `23.0` | `2027-01-23` | `2027-02-12` | `In review/Testing` (`Open`) |
| **1.5.1** | Thiết kế Wireframe và UI/UX Prototype | `1.5 Thiết kế UI/UX và Phát triển Frontend Web` | [`#17`](https://github.com/Hson2509/project-qldacnttt/issues/17) | `@hunggiap06` | `type:design` · `High` | `Depends on #7` | `19.0` | `2027-01-02` | `2027-01-15` | *(Chưa gắn Project)* (`Open`) |
| **1.5.2** | Xây dựng Dashboard xu hướng ngành nghề | `1.5 Thiết kế UI/UX và Phát triển Frontend Web` | [`#18`](https://github.com/Hson2509/project-qldacnttt/issues/18) | `@hunggiap06` | `type:design` *(nên bổ sung `type:dev`)* · `High` | `Depends on #17, #14` | `27.0` | `2027-01-16` | `2027-02-05` | `BackLog` (`Open`) |
| **1.5.3** | Xây dựng giao diện Chat AI & tích hợp API | `1.5 Thiết kế UI/UX và Phát triển Frontend Web` | [`#19`](https://github.com/Hson2509/project-qldacnttt/issues/19) | `@hunggiap06` | `type:design` *(nên bổ sung `type:dev`)* · `High` | `Depends on #14, #17, #18` | `31.0` | `2027-01-30` | `2027-02-19` *(trên Project đang ghi `2027-02-26`)* | `Done` (`Closed`) *(cần PM rà soát mở lại `Open`)* |
| **1.6.1** | Lập kế hoạch và thực thi kiểm thử | `1.6 Kiểm thử, Đánh giá thực nghiệm và Đóng gói NCKH` | [`#15`](https://github.com/Hson2509/project-qldacnttt/issues/15) | `@quangthuc2312-collab` | `type:test` · `High` | `Depends on #14, #18, #19` | `30.0` | `2027-01-30` | `2027-02-26` | `Done` (`Closed`) |
| **1.6.2** | Khảo sát thực nghiệm >= 50 người dùng | `1.6 Kiểm thử, Đánh giá thực nghiệm và Đóng gói NCKH` | [`#16`](https://github.com/Hson2509/project-qldacnttt/issues/16) | **`@nguyentuandung-coder`** | `type:test` · `High` | `Depends on #19, #15` | `23.0` | `2027-02-13` | `2027-02-26` | `Todo` (`Open`) |
| **1.6.3** | Hoàn thiện báo cáo NCKH và bàn giao | `1.6 Kiểm thử, Đánh giá thực nghiệm và Đóng gói NCKH` | [`#20`](https://github.com/Hson2509/project-qldacnttt/issues/20) | `@Hson2509`, **`@nguyentuandung-coder`** | `type:docs` · `Medium` | `Depends on #15, #16` | `33.0` | `2027-02-13` | `2027-03-05` | `Done` (`Closed`) |

> **Lưu ý rà soát đồng bộ trên GitHub:**
> - Hai Issue `#1` (`đfdfdf`) và `#2` (`[1.1.1]` trùng lặp với `#3`) đang mở ngoài bảng Project — PM cần đóng/xóa để giữ sạch danh sách 18 Issue chuẩn.
> - Hai Issue `#9` (`1.3.1`) và `#17` (`1.5.1`) hiện chưa được liên kết vào Project `Nhom_02`.
> - Issue `#13` (`1.4.2`) trên Project đang để `Target Date: Jan 12, 2027` (trước `Start Date: Jan 23, 2027`), cần chỉnh lại thành `2027-02-12`.
> - Issue `#18` (`1.5.2`) và `#19` (`1.5.3`) hiện gắn nhãn `type:design` (khuyến nghị bổ sung `type:dev` khi lập trình Frontend); riêng `#19` đang có `Target Date: 2027-02-26` và trạng thái `Done` (`Closed`) trên GitHub — cần PM kiểm tra mở lại `Open` và đồng bộ hạn về `2027-02-19` theo kế hoạch cân bằng tải (`03_danh_gia_va_can_bang_nguon_luc.md`).

---

## 3. Chi Tiết Đặc Tả & Tiêu Chí Nghiệm Thu Các Gói WBS Của BA (Nguyễn Tuấn Dũng)

### 3.1. Gói `WBS-1.2.2` — Thu thập yêu cầu & viết đặc tả SRS
- **Mã Issue:** [`#7`](https://github.com/Hson2509/project-qldacnttt/issues/7)
- **Milestone:** `1.2 Nghiên cứu tổng quan và Phân tích yêu cầu`
- **Phụ thuộc:** `Depends on #3` *(hoàn thiện Tuyên bố phạm vi & WBS gốc)*
- **Sản phẩm đầu ra (Deliverable):** Tài liệu đặc tả yêu cầu phần mềm (SRS) trên nhánh `nhom02-66httt1`, bao gồm:
  - Phân tích nhu cầu thực tế của 02 nhóm đối tượng: **Học sinh THPT** (chọn ngành/tổ hợp môn, định hướng nghề nghiệp) và **Sinh viên** (phân tích kỹ năng thiếu hụt, lộ trình việc làm).
  - Biểu đồ Use Case và đặc tả chi tiết cho **03 luồng nghiệp vụ cốt lõi** (Dashboard xu hướng, Hồ sơ năng lực, Chat AI Agent).
  - Yêu cầu phi chức năng (thời gian phản hồi AI `< 6 giây`, bảo mật dữ liệu đầu vào, giao diện responsive).
- **Tiêu chí nghiệm thu (Acceptance Criteria):**
  - [ ] Hoàn thiện khảo sát nhu cầu sơ bộ cho cả 2 nhóm đối tượng (THPT & Sinh viên).
  - [ ] Đặc tả đầy đủ Use Case, Functional & Non-Functional Requirements trong tài liệu SRS, không mâu thuẫn với `02_tuyen_bo_pham_vi.md`.
  - [ ] Được AI/BE (`@ndtlam25012006-hue`), FE/UI (`@hunggiap06`), QA (`@quangthuc2312-collab`) góp ý (`C`) và PM (`@Hson2509`) duyệt (`A`).

### 3.2. Gói `WBS-1.3.2` — Làm sạch, chuẩn hóa và gán nhãn dữ liệu theo 15 nhóm ngành
- **Mã Issue:** [`#10`](https://github.com/Hson2509/project-qldacnttt/issues/10)
- **Milestone:** `1.3 Thu thập và Xử lý dữ liệu xu hướng ngành nghề`
- **Phụ thuộc:** `Depends on #9` *(nhận tập dữ liệu thô từ công cụ thu thập `1.3.1`)*
- **Sản phẩm đầu ra (Deliverable):** Bộ dữ liệu sạch định dạng `JSON/CSV` lưu trữ trong nhánh `nhom02-66httt1` kèm tài liệu mô tả bộ nhãn 15 nhóm ngành.
- **Tiêu chí nghiệm thu (Acceptance Criteria):**
  - [ ] Loại bỏ 100% bản ghi trùng lặp, bản ghi thiếu trường bắt buộc hoặc dữ liệu nhiễu/rác.
  - [ ] Chuẩn hóa tên kỹ năng, dải mức lương, trình độ yêu cầu và gán nhãn đầy đủ vào **`>= 15` nhóm ngành nghề chuẩn**.
  - [ ] Đạt quy mô tối thiểu **`>= 5.000` bản ghi sạch**, được AI/BE kiểm tra khớp schema đầu vào Vector DB và PM (`@Hson2509`) duyệt.

### 3.3. Gói `WBS-1.3.3` — Tạo vector embedding và nạp dữ liệu vào Vector Database
- **Mã Issue:** [`#11`](https://github.com/Hson2509/project-qldacnttt/issues/11)
- **Milestone:** `1.3 Thu thập và Xử lý dữ liệu xu hướng ngành nghề`
- **Phụ thuộc:** `Depends on #8, #10` *(cần cấu trúc Vector DB từ `1.2.3` và dữ liệu sạch từ `1.3.2`)*
- **Phân công phối hợp (sau cân bằng tải):** `@nguyentuandung-coder` (`14.0h` — chuẩn hóa metadata & chunking văn bản), `@ndtlam25012006-hue` (`3.0h` — cấu hình pipeline Embedding & ChromaDB/Qdrant).
- **Sản phẩm đầu ra (Deliverable):** Tập dữ liệu đã chunking kèm metadata chuẩn và kho Vector Database sẵn sàng truy vấn ngữ nghĩa.
- **Tiêu chí nghiệm thu (Acceptance Criteria):**
  - [ ] Hoàn thành chia đoạn (chunking) và chuẩn hóa metadata (`ngành_nghề`, `kỹ_năng`, `mức_lương`, `nguồn_dữ_liệu`) cho `>= 5.000` bản ghi sạch.
  - [ ] Phối hợp AI/BE nạp thành công toàn bộ vector nhúng vào Vector DB (ChromaDB/Qdrant).
  - [ ] Kiểm thử truy xuất ngữ nghĩa (top-k retrieval) trả về đúng nhóm ngành mục tiêu và được PM (`@Hson2509`) duyệt.

---

## 4. Chi Tiết Đặc Tả & Tiêu Chí Nghiệm Thu Các Gói WBS Của FE/UI (Giáp Văn Hùng)

### 4.1. Gói `WBS-1.5.1` — Thiết kế Wireframe và UI/UX Prototype
- **Mã Issue:** [`#17`](https://github.com/Hson2509/project-qldacnttt/issues/17)
- **Milestone:** `1.5 Thiết kế UI/UX và Phát triển Frontend Web`
- **Phụ thuộc:** `Depends on #7` *(dựa trên đặc tả SRS, 3 luồng nghiệp vụ và 2 nhóm đối tượng THPT / Sinh viên)*
- **Lịch trình & Ước lượng (sau cân bằng tải):** `Estimate: 19.0 giờ` · `2027-01-02` → `2027-01-15` *(đẩy sớm từ Tuần 4–5 theo Resource Leveling)*.
- **Sản phẩm đầu ra (Deliverable):** Bộ Wireframe và UI/UX Prototype trên Figma / Canva kèm tài liệu/liên kết thiết kế trong thư mục nhóm trên nhánh `nhom02-66httt1`, bao phủ đầy đủ **04 màn hình cốt lõi**:
  1. Trang chủ & chọn đối tượng (**Học sinh THPT** / **Sinh viên đại học**).
  2. Dashboard trực quan hóa xu hướng ngành nghề (15 nhóm ngành, bộ lọc, KPI cards, biểu đồ).
  3. Biểu mẫu khảo sát hồ sơ năng lực cá nhân (multi-step / chọn tag kỹ năng, sở thích).
  4. Khung trò chuyện AI Agent (Quick Prompts, hiển thị nguồn trích dẫn, xuất/lưu lộ trình).
- **Tiêu chí nghiệm thu (Acceptance Criteria):**
  - [ ] Hoàn thiện thiết kế Wireframe / Prototype đầy đủ 4 màn hình chính cho cả Desktop (`>= 1280px`) và Mobile (`360px–430px`).
  - [ ] Thống nhất bảng màu, typography, hệ thống component (Design System) và luồng điều hướng rõ ràng giữa 3 luồng nghiệp vụ.
  - [ ] Được BA (`@nguyentuandung-coder`) và QA (`@quangthuc2312-collab`) góp ý (`C`), PM (`@Hson2509`) phê duyệt (`A`) trước khi chuyển sang lập trình UI.

### 4.2. Gói `WBS-1.5.2` — Xây dựng Dashboard xu hướng ngành nghề
- **Mã Issue:** [`#18`](https://github.com/Hson2509/project-qldacnttt/issues/18)
- **Milestone:** `1.5 Thiết kế UI/UX và Phát triển Frontend Web`
- **Phụ thuộc:** `Depends on #17, #14` *(cần Wireframe đã duyệt từ `1.5.1` và các API `/api/trends`, `/api/industries` từ `1.4.3`; có thể phát triển trước bằng mock JSON theo API Contract)*
- **Lịch trình & Ước lượng:** `Estimate: 27.0 giờ` · `2027-01-16` → `2027-02-05` *(Tuần 6–8)*.
- **Sản phẩm đầu ra (Deliverable):** Mã nguồn giao diện Dashboard Web (`React / Next.js` tại `nhom02-66httt1/projects/01-nckh/...` hoặc `src/frontend/` trên nhánh `nhom02-66httt1`) tích hợp thư viện biểu đồ (`Chart.js` / `Recharts`).
- **Tiêu chí nghiệm thu (Acceptance Criteria):**
  - [ ] Hiển thị đầy đủ bộ lọc theo **15 nhóm ngành nghề**, thanh tìm kiếm kỹ năng, các thẻ chỉ số (KPI Cards) và biểu đồ cột/đường tương tác (nhu cầu tuyển dụng, phân bố mức lương, kỹ năng hot).
  - [ ] Tích hợp thành công dữ liệu thật từ RESTful API (`GET /api/trends`, `GET /api/industries`), xử lý tốt trạng thái loading / empty / error.
  - [ ] Hiển thị Responsive chuẩn trên Desktop và trình duyệt di động (`360px–430px`), không vỡ layout hay lỗi console nghiêm trọng; được PM (`@Hson2509`) duyệt.

### 4.3. Gói `WBS-1.5.3` — Xây dựng giao diện Chat AI & tích hợp API
- **Mã Issue:** [`#19`](https://github.com/Hson2509/project-qldacnttt/issues/19)
- **Milestone:** `1.5 Thiết kế UI/UX và Phát triển Frontend Web`
- **Phụ thuộc:** `Depends on #14, #17, #18` *(cần Wireframe `1.5.1`, layout/trạng thái dùng chung từ `1.5.2` và Backend RESTful API `/api/chat`, `/api/profile/analyze` từ `1.4.3`)*
- **Lịch trình & Ước lượng:** `Estimate: 31.0 giờ` · `2027-01-30` → `2027-02-19` *(Tuần 8–10)*.
- **Sản phẩm đầu ra (Deliverable):** Mô-đun giao diện chọn đối tượng (THPT / Sinh viên), biểu mẫu nhập hồ sơ năng lực và khung Chat AI thời gian thực kết nối thông suốt Backend API trên nhánh `nhom02-66httt1`.
- **Tiêu chí nghiệm thu (Acceptance Criteria):**
  - [ ] Hoàn thiện Form khảo sát hồ sơ cá nhân phân nhánh riêng **THPT** (tổ hợp môn, điểm TB, sở thích) và **Sinh viên** (chuyên ngành, kỹ năng, dự án).
  - [ ] Hoàn thiện khung Chat AI hỗ trợ **Quick Prompts**, trạng thái đang xử lý ("Agent đang tra cứu dữ liệu ngành..."), hiển thị **nguồn dữ liệu trích dẫn** và xuất/lưu nội dung tư vấn lộ trình.
  - [ ] Tích hợp thông suốt các endpoint (`POST /api/profile/analyze`, `POST /api/chat`), kiểm thử Responsive trên `2–3` thiết bị di động (`360px–430px`) và được AI/BE (`@ndtlam25012006-hue`), QA (`@quangthuc2312-collab`) phối hợp xác nhận trước khi PM (`@Hson2509`) duyệt.

### 4.4. Phối hợp triển khai `WBS-1.4.3` (`#14` — Cân bằng tải Backend API)
- **Mã Issue:** [`#14`](https://github.com/Hson2509/project-qldacnttt/issues/14) · **Phụ trách phối hợp:** `@hunggiap06` (`10.0 giờ`) cùng `@ndtlam25012006-hue` (`13.0 giờ`).
- **Phạm vi FE/UI tham gia:** Xây dựng các endpoint CRUD dữ liệu danh mục/thống kê (`GET /api/trends`, `GET /api/industries`, `POST /api/profile`) và hoàn thiện tài liệu **Swagger / OpenAPI** sớm để đồng bộ API Contract cho gói `1.5.2` và `1.5.3`.

### 4.5. Bổ sung mục kiểm tra UI/UX cho Issue Template (Frontend)
Đối với các Issue thuộc Milestone `1.5` (`#17`, `#18`, `#19`) và các PR giao diện, áp dụng bổ sung danh mục kiểm tra nhanh sau vào phần **5. Tiêu chí nghiệm thu** của Issue Template (`01_cau_hinh_github_project.md`):
```markdown
### Kiểm tra UI/UX & Responsive (Bổ sung cho mảng Frontend)
- [ ] Khớp bố cục Wireframe/Prototype đã được duyệt ở WBS-1.5.1 (`#17`)
- [ ] Hỗ trợ đầy đủ 02 ngữ cảnh đối tượng: Học sinh THPT & Sinh viên đại học
- [ ] Responsive trên Desktop (>= 1280px) và Mobile (360px–430px), không tràn ngang
- [ ] Xử lý đủ trạng thái Loading, Empty State và thông báo lỗi API rõ ràng
```

---

## 5. Theo Dõi Mô Phỏng Vòng Đời Issue & Yêu Cầu Thay Đổi Phạm Vi (CR)

### 5.1. Nhật ký mô phỏng vòng đời Issue `WBS-1.2.2` (`#7` — BA `@nguyentuandung-coder`)
Nhằm kiểm chứng quy trình vận hành khép kín trên GitHub Projects:
1. **Khởi tạo (`Todo`):** Issue `#7` đã được tạo, gắn Milestone `1.2`, Label `type:docs`, Priority `Medium`, `Estimate: 27`, `Start Date: 2026-12-19`, `Target Date: 2027-01-01`.
2. **Đang thực hiện (`In progress`):** Issue `#7` hiện đang nằm ở cột `In progress` trên Project `Nhom_02`.
3. **Liên kết Commit (`Refs #7`):** Thực hiện commit cập nhật bảng ánh xạ trên nhánh `nhom02-66httt1` với cú pháp chuẩn:
   ```bash
   git commit -m "docs(nhom02-66httt1): [task02] cap nhat bang anh xa WBS-1.2.2 sang issue (Refs #7)"
   ```
4. **Chờ duyệt (`In review/Testing`):** Đẩy commit lên nhánh `nhom02-66httt1`, kéo thẻ Issue `#7` sang cột `In review/Testing` để PM (`@Hson2509`) kiểm tra.
5. **Hoàn thành (`Done`):** PM kiểm tra tiêu chí nghiệm thu, tick `- [x]` trên checklist của Issue `#7` và chuyển thẻ sang `Done`.

### 5.2. Theo dõi Issue Change Request (`[CR-01]`)
Theo dõi vòng đời xử lý yêu cầu thay đổi phạm vi (`CR-01`) thực tế trên kho `Hson2509/project-qldacnttt`:
1. **Khởi tạo (`Todo`):** Issue [`#21`](https://github.com/Hson2509/project-qldacnttt/issues/21) với tiêu đề `[CR-01] Yêu cầu thay đổi/bổ sung phạm vi kiểm thử và đối chiếu dữ liệu phục vụ đánh giá hệ thống` đã được QA (`@quangthuc2312-collab`) khởi tạo trên GitHub, gắn nhãn `type:change-request`, liên kết các gói WBS `1.1.3` / `1.6.1` / `1.6.2` và đặt ở trạng thái `Todo` *(Chờ PM xử lý)*.
2. **Tiếp nhận & đánh giá (`Todo` → `In progress` / `In review/Testing`):** PM (`@Hson2509`) tiếp nhận Issue `#21`, chuyển sang `In progress` để phân tích tác động của `CR-01` đến phạm vi, tiến độ và khối lượng kiểm thử/đối chiếu dữ liệu của các gói `1.1.3`, `1.6.1`, `1.6.2`; sau đó chuyển sang `In review/Testing` để rà soát phương án điều chỉnh cùng nhóm.
3. **Quyết định & cập nhật (`In review/Testing` → `Done`):** Khi PM (`@Hson2509`) chốt quyết định phê duyệt/từ chối và cập nhật đồng bộ tài liệu phạm vi cùng các Issue WBS liên quan, PM ghi nhận kết quả xử lý trên Issue `#21` và chuyển trạng thái sang `Done` (`Closed`).
4. **Liên kết commit (`Refs #21`):** Mọi commit cập nhật tài liệu phạm vi, kế hoạch kiểm thử hoặc bảng theo dõi liên quan tới `CR-01` trên nhánh `nhom02-66httt1` đều gắn tham chiếu theo cú pháp chuẩn:
   ```bash
   git commit -m "docs(nhom02-66httt1): [task02] cap nhat theo doi xu ly CR-01 (Refs #21)"
   ```

| Mã CR | Mã Issue trên GitHub | Tiêu đề Issue | Nhãn (`Label`) | Gói WBS liên quan | Người đề xuất | Người xử lý / đóng | Trạng thái (`Status`) |
| :---: | :---: | :--- | :---: | :---: | :--- | :--- | :---: |
| `CR-01` | [`#21`](https://github.com/Hson2509/project-qldacnttt/issues/21) | `[CR-01] Yêu cầu thay đổi/bổ sung phạm vi kiểm thử và đối chiếu dữ liệu phục vụ đánh giá hệ thống` | `type:change-request` | `1.1.3` / `1.6.1` / `1.6.2` | `@quangthuc2312-collab` | `@Hson2509` | `Done` *(`Closed` — Đã phê duyệt `Approved` ngày `2026-12-14`)* |
