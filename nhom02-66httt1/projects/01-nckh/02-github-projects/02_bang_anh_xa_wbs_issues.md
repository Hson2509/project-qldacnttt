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
| **1.5.2** | Xây dựng Dashboard xu hướng ngành nghề | `1.5 Thiết kế UI/UX và Phát triển Frontend Web` | [`#18`](https://github.com/Hson2509/project-qldacnttt/issues/18) | `@hunggiap06` | `type:design` · `High` | `Depends on #17, #14` | `27.0` | `2027-01-16` | `2027-02-05` | `BackLog` (`Open`) |
| **1.5.3** | Xây dựng giao diện Chat AI & tích hợp API | `1.5 Thiết kế UI/UX và Phát triển Frontend Web` | [`#19`](https://github.com/Hson2509/project-qldacnttt/issues/19) | `@hunggiap06` | `type:design` · `High` | `Depends on #17, #14` | `31.0` | `2027-01-30` | `2027-02-26` | `Done` (`Closed`) |
| **1.6.1** | Lập kế hoạch và thực thi kiểm thử | `1.6 Kiểm thử, Đánh giá thực nghiệm và Đóng gói NCKH` | [`#15`](https://github.com/Hson2509/project-qldacnttt/issues/15) | `@quangthuc2312-collab` | `type:test` · `High` | `Depends on #14, #18, #19` | `30.0` | `2027-01-30` | `2027-02-26` | `Done` (`Closed`) |
| **1.6.2** | Khảo sát thực nghiệm >= 50 người dùng | `1.6 Kiểm thử, Đánh giá thực nghiệm và Đóng gói NCKH` | [`#16`](https://github.com/Hson2509/project-qldacnttt/issues/16) | **`@nguyentuandung-coder`** | `type:test` · `High` | `Depends on #19, #15` | `23.0` | `2027-02-13` | `2027-02-26` | `Todo` (`Open`) |
| **1.6.3** | Hoàn thiện báo cáo NCKH và bàn giao | `1.6 Kiểm thử, Đánh giá thực nghiệm và Đóng gói NCKH` | [`#20`](https://github.com/Hson2509/project-qldacnttt/issues/20) | `@Hson2509`, **`@nguyentuandung-coder`** | `type:docs` · `Medium` | `Depends on #15, #16` | `33.0` | `2027-02-13` | `2027-03-05` | `Done` (`Closed`) |

> **Lưu ý rà soát đồng bộ trên GitHub:**
> - Hai Issue `#1` (`đfdfdf`) và `#2` (`[1.1.1]` trùng lặp với `#3`) đang mở ngoài bảng Project — PM cần đóng/xóa để giữ sạch danh sách 18 Issue chuẩn.
> - Hai Issue `#9` (`1.3.1`) và `#17` (`1.5.1`) hiện chưa được liên kết vào Project `Nhom_02`.
> - Issue `#13` (`1.4.2`) trên Project đang để `Target Date: Jan 12, 2027` (trước `Start Date: Jan 23, 2027`), cần chỉnh lại thành `2027-02-12`.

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

## 4. Theo Dõi Mô Phỏng Vòng Đời Issue & Yêu Cầu Thay Đổi Phạm Vi (CR)

### 4.1. Nhật ký mô phỏng vòng đời Issue `WBS-1.2.2` (`#7` — BA `@nguyentuandung-coder`)
Nhằm kiểm chứng quy trình vận hành khép kín trên GitHub Projects:
1. **Khởi tạo (`Todo`):** Issue `#7` đã được tạo, gắn Milestone `1.2`, Label `type:docs`, Priority `Medium`, `Estimate: 27`, `Start Date: 2026-12-19`, `Target Date: 2027-01-01`.
2. **Đang thực hiện (`In progress`):** Issue `#7` hiện đang nằm ở cột `In progress` trên Project `Nhom_02`.
3. **Liên kết Commit (`Refs #7`):** Thực hiện commit cập nhật bảng ánh xạ trên nhánh `nhom02-66httt1` với cú pháp chuẩn:
   ```bash
   git commit -m "docs(nhom02-66httt1): [task02] cap nhat bang anh xa WBS-1.2.2 sang issue (Refs #7)"
   ```
4. **Chờ duyệt (`In review/Testing`):** Đẩy commit lên nhánh `nhom02-66httt1`, kéo thẻ Issue `#7` sang cột `In review/Testing` để PM (`@Hson2509`) kiểm tra.
5. **Hoàn thành (`Done`):** PM kiểm tra tiêu chí nghiệm thu, tick `- [x]` trên checklist của Issue `#7` và chuyển thẻ sang `Done`.

### 4.2. Theo dõi Issue Change Request (`[CR-01]`)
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
| `CR-01` | [`#21`](https://github.com/Hson2509/project-qldacnttt/issues/21) | `[CR-01] Yêu cầu thay đổi/bổ sung phạm vi kiểm thử và đối chiếu dữ liệu phục vụ đánh giá hệ thống` | `type:change-request` | `1.1.3` / `1.6.1` / `1.6.2` | `@quangthuc2312-collab` | `@Hson2509` | `Todo` *(Chờ PM xử lý)* |
