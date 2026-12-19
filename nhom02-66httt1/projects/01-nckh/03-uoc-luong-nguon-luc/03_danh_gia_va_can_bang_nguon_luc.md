# Đánh Giá Nguồn Lực, Skill Gap, Tính Khả Thi Và Kế Hoạch Cân Bằng Tải (Task 03)

- **Tên dự án:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Mã dự án:** `01-NCKH-CSE392`
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Giảng viên hướng dẫn:** ThS. Đỗ Cường
- **Người biên soạn & rà soát QA:** Nguyễn Quang Thực (MSV: `2451160834` - QA/Tester, `@quangthuc2312-collab`) *(hoàn thiện và chuẩn hóa theo đề TH3 trên cơ sở khung đánh giá của PM Nguyễn Hữu Hồng Sơn - `@Hson2509`)*
- **Người phê duyệt (`A`):** Nguyễn Hữu Hồng Sơn (MSV: `2451160823` - Nhóm trưởng / PM, `@Hson2509`)
- **Kho lưu trữ & GitHub Project đối chiếu:**
  - **Repository:** `Hson2509/project-qldacnttt` (nhánh làm việc `nhom02-66httt1`)
  - **GitHub Project (`Nhom_02`):** [`https://github.com/users/Hson2509/projects/13`](https://github.com/users/Hson2509/projects/13)
- **Tài liệu đầu vào tham chiếu:**
  - `01_co_cau_va_nang_luc_nguon_luc.md` (RBS, Skill Matrix thang 1–5 & Available Hours)
  - `02_bang_uoc_luong_pert_wbs.md` (Ước lượng PERT 3 điểm cho 18 gói WBS Cấp 3 In-Scope & 6 nhóm công việc ẩn)
  - `05_du_toan_chi_phi_va_ha_tang.md` (Dự toán hạ tầng, token API, dữ liệu & ngân sách)
  - `../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md`, `04_raci.md`, `05_kiem_soat_pham_vi.md`
  - `../02-github-projects/02_bang_anh_xa_wbs_issues.md`, `03_phan_cong_va_can_bang_tai.md`

---

## 1. Đánh Giá Capacity, Demand Và Utilization Trước Cân Bằng Tải

### 1.1. Công thức và ngưỡng đánh giá chuẩn (theo đề TH3)
- **Quỹ giờ khả dụng thực tế (`Available Hours`):** Đã khấu trừ lịch học chính khóa, lịch thi/việc cá nhân (`2.0–4.0h/tuần`) và nhân với **`Focus Factor = 0.75`** (thuộc khoảng chuẩn `0.70–0.80` của đề TH3) trong **12 tuần** (`2026-12-12` → `2027-03-05`), tổng quỹ toàn nhóm đạt **`558.0 giờ`** (khớp Mục 3.2 tệp `01_co_cau_va_nang_luc_nguon_luc.md`):
  $$\text{Available Hours} = \text{Số tuần thực hiện} \times \text{Giờ rảnh/tuần} \times \text{Focus Factor}$$
- **Hệ số sử dụng nguồn lực (`Utilization %`):**
  $$\text{Utilization (\%)} = \frac{\text{Tổng giờ } E \text{ được giao}}{\text{Available Hours}} \times 100\%$$
- **Ngưỡng phân loại trạng thái (áp dụng đúng quy tắc không làm tròn ngược của đề TH3):**
  - `< 60%`: **Dư tải** *(có thể phân thêm công việc hỗ trợ nếu hợp lý)*
  - `60% – 85%`: **Tối ưu** *(giữ kế hoạch)*
  - `> 85% – 100%`: **Cận biên** *(theo dõi sát; không giao thêm việc phát sinh)*
  - `> 100%`: **Quá tải** *(bắt buộc thực hiện Resource Leveling hoặc Resource Smoothing)*

### 1.2. Bảng Demand toàn dự án (12 tuần) trước cân bằng tải

*(Tổng hợp từ 18 gói WBS Cấp 3 In-Scope trong `02_bang_uoc_luong_pert_wbs.md` Mục 2 & Mục 3.2, đối chiếu mã Issue tại `02_bang_anh_xa_wbs_issues.md`)*

| STT | Thành viên (`GitHub`) | Vai trò | Giờ rảnh/tuần | Focus Factor | Số tuần | `Available Hours` (giờ) | Gói WBS & Issue phụ trách ban đầu (`02`) | Tổng $E$ được giao (giờ) | `Utilization (%)` | Trạng thái |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: | :---: | :--- |
| 1 | **Nguyễn Hữu Hồng Sơn** (`@Hson2509`) | PM | `12.0h` | `0.75` | `12` | **`108.0`** | `1.1.1` (`#3`: 14.0h), `1.1.2` (`#4`: 9.0h), `1.6.3` (`#20`: 33.0h) | **`56.0`** | **`51.85%`** | **Dư tải** (`< 60%`) |
| 2 | **Nguyễn Tuấn Dũng** (`@nguyentuandung-coder`) | BA | `12.0h` | `0.75` | `12` | **`108.0`** | `1.2.2` (`#7`: 27.0h), `1.3.2` (`#10`: 31.0h), `1.6.2` (`#16`: 23.0h) | **`81.0`** | **`75.00%`** | **Tối ưu** (`60%–85%`) |
| 3 | **Nguyễn Đức Tùng Lâm** (`@ndtlam25012006-hue`) | AI/BE | `14.0h` | `0.75` | `12` | **`126.0`** | `1.2.1` (`#6`: 19.0h), `1.2.3` (`#8`: 23.0h), `1.3.1` (`#9`: 24.0h), `1.3.3` (`#11`: 17.0h), `1.4.1` (`#12`: 25.0h), `1.4.2` (`#13`: 34.0h), `1.4.3` (`#14`: 23.0h) | **`165.0`** | **`130.95%`** | **Quá tải** (`> 100%`) |
| 4 | **Giáp Văn Hùng** (`@hunggiap06`) | FE/UI | `12.0h` | `0.75` | `12` | **`108.0`** | `1.5.1` (`#17`: 19.0h), `1.5.2` (`#18`: 27.0h), `1.5.3` (`#19`: 31.0h) | **`77.0`** | **`71.30%`** | **Tối ưu** (`60%–85%`) |
| 5 | **Nguyễn Quang Thực** (`@quangthuc2312-collab`) | QA | `12.0h` | `0.75` | `12` | **`108.0`** | `1.1.3` (`#5`: 24.0h), `1.6.1` (`#15`: 30.0h) | **`54.0`** | **`50.00%`** | **Dư tải** (`< 60%`) |
| | **TOÀN NHÓM** | — | `62.0h` | `0.75` | `12` | **`558.0`** | **18 / 18 gói WBS Cấp 3 (`#3` – `#20`)** | **`433.0`** | **`77.60%`** | **Chênh lệch Max–Min: `80.95` điểm %** |

> **Lưu ý kiểm soát phạm vi (Scope Integrity):** Bảng trên chỉ tính **18 gói In-Scope (`1.1.1` – `1.6.3`)** với tổng $E = \mathbf{433.0\text{ giờ}}$ (chưa gộp quỹ dự phòng `+65.0h` = `15% E`, tổng nỗ lực kế hoạch **`498.0 giờ`**), không đưa hạng mục Out-of-Scope và chưa bao gồm công việc phát sinh từ Change Request [`[CR-01]` (`#21`)](https://github.com/Hson2509/project-qldacnttt/issues/21) đang ở trạng thái `Todo` chờ PM xem xét.

### 1.3. Phân tích tải cục bộ theo từng Milestone (M1 – M4) trước điều chỉnh

*(Đối chiếu quỹ giờ từng giai đoạn tại Mục 3.3 tệp `01_co_cau_va_nang_luc_nguon_luc.md`: M1 = 3 tuần, M2 = 2 tuần, M3 = 5 tuần, M4 = 2 tuần)*

| Thành viên | M1 (3 tuần) `Demand / Cap` | M2 (2 tuần) `Demand / Cap` | M3 (5 tuần) `Demand / Cap` | M4 (2 tuần) `Demand / Cap` | Điểm nghẽn cục bộ phát hiện |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Sơn** (`PM`) | `23.0h / 27.0h` (`85.19%` — **Cận biên**) | `0.0h / 18.0h` (`0.00%`) | `0.0h / 45.0h` (`0.00%`) | `33.0h / 18.0h` (**`183.33%`** — **Quá tải**) | Trống việc ở M2–M3 nhưng dồn toàn bộ báo cáo, slide & kịch bản bảo vệ (`1.6.3`) vào 2 tuần cuối M4. |
| **Dũng** (`BA`) | `27.0h / 27.0h` (`100.00%` — **Cận biên**) | `31.0h / 18.0h` (**`172.22%`** — **Quá tải**) | `0.0h / 45.0h` (`0.00%`) | `23.0h / 18.0h` (**`127.78%`** — **Quá tải**) | Quá tải ở M2 (làm sạch & gán nhãn `>= 5.000` mẫu) và M4 (khảo sát UAT `>= 50` người), nhưng rảnh 100% ở M3. |
| **Lâm** (`AI/BE`) | `42.0h / 31.5h` (**`133.33%`** — **Quá tải**) | `41.0h / 21.0h` (**`195.24%`** — **Quá tải**) | `82.0h / 52.5h` (**`156.19%`** — **Quá tải**) | `0.0h / 21.0h` (`0.00%`) | **Quá tải liên tục cả 3 giai đoạn M1–M3 (`+61.5h` vượt quỹ khả dụng 105.0h của M1–M3).** |
| **Hùng** (`FE/UI`) | `0.0h / 27.0h` (`0.00%`) | `0.0h / 18.0h` (`0.00%`) | `77.0h / 45.0h` (**`171.11%`** — **Quá tải**) | `0.0h / 18.0h` (`0.00%`) | Rảnh toàn bộ M1–M2 nhưng dồn 100% việc UI/FE & tích hợp API (`1.5.1`–`1.5.3`) vào M3. |
| **Thực** (`QA`) | `6.0h / 27.0h` (`22.22%`) | `4.0h / 18.0h` (`22.22%`) | `10.0h / 45.0h` (`22.22%`) | `34.0h / 18.0h` (**`188.89%`** — **Quá tải**) | Dư tải M1–M3 (`1.1.3` họp định kỳ & rủi ro phân bổ đều `2h/tuần`), quá tải ở M4 khi dồn toàn bộ kiểm thử & sửa lỗi `1.6.1` về cuối. |

> **Kết luận phân tích trước cân bằng:** Tổng quỹ giờ toàn nhóm (`558.0h`) đủ đáp ứng tổng nhu cầu cơ sở (`433.0h`) lẫn tổng nỗ lực có dự phòng (`498.0h`), nhưng phân bổ gốc **mất cân bằng nghiêm trọng**: Lâm quá tải toàn kỳ (`130.95%`), chênh lệch tải giữa thành viên cao nhất (`130.95%`) và thấp nhất (`50.00%`) lên tới **`80.95` điểm phần trăm**, đồng thời tất cả 5 thành viên đều bị quá tải cục bộ ở ít nhất 1 Milestone.

---

## 2. Đánh Giá Khoảng Trống Kỹ Năng (Skill Gap) Và Điểm Nghẽn Đơn Điểm (SPOF)

Đối chiếu trực tiếp **Ma trận kỹ năng (Skill Matrix)** thang `1–5` tại Mục 2.2 tệp `01_co_cau_va_nang_luc_nguon_luc.md` (trong đó `1`: chưa biết/cần hướng dẫn nhiều; `3`: làm được cơ bản độc lập; `5`: chuyên gia, hỗ trợ người khác) với phân công WBS/RACI/Issues:

### 2.1. Phân tích Skill Gap (Mức kỹ năng người phụ trách/hỗ trợ thấp hơn yêu cầu tối thiểu)

| STT | Kỹ năng / Gói WBS & Issue ảnh hưởng | Mức yêu cầu tối thiểu | Điểm Skill Matrix thực tế | Mức chênh lệch (`Skill Gap`) | Biện pháp khắc phục cụ thể (Đào tạo, Pair Work, PERT & Phân công) |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | **Kiến trúc AI Agent, RAG, Prompting & Vector DB**<br>*(`1.3.3` `#11`, `1.4.1` `#12`, `1.4.2` `#13`, kiểm thử AI ở `1.6.1` `#15`)* | **`3 / 5`** | Lâm (`4/5`); **Sơn, Dũng, Hùng, Thực đều ở mức `2/5`** | **Thiếu `-1` bậc ở 4/5 thành viên** *(đặc biệt khi Dũng `2/5` phối hợp `1.3.3` và Thực `2/5` test hallucination ở `1.6.1`)* | - **Đào tạo ngắn (2h cuối M1):** Lâm tổ chức buổi chia sẻ kiến trúc RAG/ChromaDB và chuẩn hóa prompt test cho cả nhóm.<br>- **Pair Work:** Ghép cặp **Lâm (`4/5`) + Dũng (`2/5`)** tại `1.3.3` (`#11`) và **Lâm + Thực (`2/5`)** khi lập bộ test kiểm tra độ trễ `< 6s` & trích dẫn nguồn tại `1.6.1` (`#15`).<br>- **Cộng giờ học/nghiên cứu vào PERT:** Đã tính sẵn biên $P$ rộng và độ bất định $\sigma$ cao ở `1.4.2` ($P=52\text{h}, \sigma=4.67\text{h}$) và `1.6.1` ($P=46\text{h}, \sigma=4.00\text{h}$), kèm quỹ dự phòng `15%` (`+65.0h`). |
| 2 | **Lập trình Python & Backend RESTful API**<br>*(`1.3.1` `#9`, `1.4.3` `#14`)* | **`4 / 5`** | Lâm (`4/5`); **Hùng (`3/5`)**; Sơn, Dũng, Thực (`2/5`) | **Thiếu `-1` bậc ở Hùng (`3/5`) khi nhận phần CRUD API tại `1.4.3`** | - **Phân tách độ phức tạp + Pair Work:** Chỉ giao cho Hùng `10.0h` các endpoint CRUD cơ bản (`/trends`, `/industries`, `/profile`) và Swagger docs; phần tích hợp AI `/chat` giữ cho Lâm (`4/5`, `13.0h`).<br>- **Đào tạo ngắn & Chuẩn hóa:** Lâm chốt mẫu FastAPI + API Contract ngay trong `1.2.3` (`#8`) để Hùng tham chiếu triển khai song song. |
| 3 | **Thu thập, làm sạch & chuẩn hóa dữ liệu**<br>*(`1.3.1` `#9`, `1.3.2` `#10`)* | **`3 / 5`** | Dũng (`4/5`), Lâm (`4/5`), Thực (`3/5`); **Sơn (`2/5`)**, Hùng (`2/5`) | **Thiếu `-1` bậc ở Sơn (`2/5`) khi hỗ trợ `10.0h` ở `1.3.1`** | - **Phân loại tác vụ & Pair Work:** Sơn chỉ phụ trách phần thu thập báo cáo thị trường mở & danh mục 15 ngành học (không yêu cầu code crawler phức tạp); Thực (`3/5`) xử lý phần dữ liệu có cấu trúc, dưới sự kiểm soát schema của Dũng (`4/5`) và Lâm (`4/5`). |
| 4 | **Thiết kế UI/UX & Frontend Web**<br>*(`1.5.1` `#17`, `1.5.2` `#18`, `1.5.3` `#19`)* | **`4 / 5`** | Hùng (`4/5`); **Sơn, Dũng, Lâm, Thực đều ở mức `2/5`** | **Thiếu `-2` bậc ở 4 thành viên còn lại nếu phải thay thế Hùng** | - **Dùng thư viện chuẩn hóa:** Sử dụng bộ component sẵn có (Tailwind CSS / Chart.js / Recharts) để giảm phụ thuộc code giao diện thuần.<br>- **Pair Work tích hợp:** Ghép **Hùng (`4/5`) + Lâm (`2/5` FE, `4/5` BE)** ở gói `1.5.3` (`#19`) để rút ngắn thời gian tích hợp API. |
| 5 | **Kiểm thử phần mềm, đánh giá AI & Viết báo cáo NCKH**<br>*(`1.6.1` `#15`, `1.6.3` `#20`)* | **`4 / 5`** | Thực (`4/5`); **Sơn, Dũng, Lâm, Hùng ở mức `3/5`** | **Thiếu `-1` bậc ở Sơn (`3/5`) khi chủ trì đóng gói báo cáo `1.6.3`** | - **Phối hợp RACI (`R/C`):** Theo `04_raci.md`, gói `1.6.3` (`#20`) có cả 5 thành viên giữ vai trò `R` đóng góp theo từng chương chuyên môn (Sơn tổng hợp khung báo cáo, slide & kịch bản bảo vệ; Thực `4/5` rà soát chỉnh sửa tài liệu & số liệu kiểm thử). |

### 2.2. Nhận diện Điểm nghẽn đơn điểm (Single Point of Failure – SPOF) & Biện pháp dự phòng

| Mã SPOF | Thành viên giữ điểm nghẽn | Các gói WBS & Issue phụ thuộc duy nhất | Rủi ro nếu thành viên gặp sự cố | Biện pháp khắc phục & Bố trí Backup cụ thể |
| :---: | :--- | :--- | :--- | :--- |
| **`SPOF-01`** | **Nguyễn Đức Tùng Lâm** *(AI/BE — `4/5`)* | `1.2.3` (`#8`), `1.3.3` (`#11` phần Embedding), `1.4.1` (`#12`), `1.4.2` (`#13`), `1.4.3` (`#14` phần `/chat`) | Nếu Lâm vướng lịch thi hoặc lỗi kỹ thuật RAG, toàn bộ chuỗi tích hợp `1.4` → `1.5.3` → `1.6.1` trên đường găng sẽ bị tắc. | 1. **Chốt API Contract từ M1 (`1.2.3` `#8`):** Cho phép Hùng tạo Mock API để phát triển Frontend `1.5.2`, `1.5.3` song song mà không bị block.<br>2. **Bố trí Backup:** **Hùng (`3/5`)** làm người dự phòng trực tiếp cho REST API (`1.4.3`); **Dũng (`4/5` dữ liệu)** gánh `14.0h` chuẩn hóa chunking/metadata của `1.3.3`; **Thực** phối hợp kiểm thử & sửa lỗi sớm từ Tuần 8.<br>3. **Điều chuyển giảm tải:** Rút `1.2.1` (`#6`) và `1.3.1` (`#9`) khỏi Lâm để tập trung 100% cho lõi AI/BE. |
| **`SPOF-02`** | **Giáp Văn Hùng** *(FE/UI — `4/5`)* | `1.5.1` (`#17`), `1.5.2` (`#18`), `1.5.3` (`#19`) | Toàn bộ giao diện Web Prototype chỉ có 1 người `4/5`; dồn toàn bộ vào M3 dễ gây quá tải (`171.11%`) và trễ tích hợp với QA. | 1. **Resource Leveling:** Đẩy sớm Wireframe `1.5.1` (`#17`) sang Tuần 4–5 (lúc Hùng đang rảnh `0%` ở M2) để giải phóng tải cho M3.<br>2. **Bố trí Backup:** **Lâm** làm `Backup` kỹ thuật phần kết nối tích hợp API tại `1.5.3`; khóa thiết kế sau `1.5.1` để tránh chỉnh sửa giao diện nhiều lần. |
| **`SPOF-03`** | **Nguyễn Quang Thực** *(QA — `4/5`)* & **Nguyễn Tuấn Dũng** *(BA/Data — `4/5`)* | `1.6.1` (`#15`, $\sigma = 4.00\text{h}$) ở QA; `1.2.2` (`#7`), `1.3.2` (`#10`, $\sigma = 3.67\text{h}$) ở BA | Dồn kiểm thử & sửa lỗi vào 2 tuần cuối M4 gây nghẽn (`188.89%`) hoặc làm sạch & gán nhãn `>= 5.000` mẫu quá sức 1 người ở M2 (`172.22%`). | 1. **Shift-left Testing:** Thực kiểm thử cuốn chiếu từng API/UI và phối hợp Dev sửa lỗi ngay từ Tuần 8–10 thay vì chờ xong hết mới test.<br>2. **Chia tải M2 & M4:** Chuyển `12.0h` khảo sát `1.6.2` (`#16`) cho Thực để Dũng hỗ trợ `1.3.3`; Sơn/Thực rà soát dữ liệu thô ở `1.3.1` (`#9`) đúng schema giúp giảm áp lực cho Dũng ở `1.3.2`. |

### 2.3. Ma trận dự phòng nhân sự (Backup Matrix) cho cả 5 thành viên
Nhằm đảm bảo không có bất kỳ vai trò nào bị gián đoạn khi thành viên chính bận lịch thi, ốm đau hoặc gặp sự cố đột xuất (`>= 48 giờ` không thể xử lý công việc), nhóm chốt cơ chế **Backup 2 lớp** cho đủ 5/5 thành viên:

| STT | Thành viên chính | Vai trò & Mảng phụ trách | Người dự phòng chính (`Primary Backup`) | Người hỗ trợ phụ (`Secondary Backup`) | Phạm vi bàn giao & Quy trình kích hoạt |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | **Nguyễn Hữu Hồng Sơn** | **PM** (`1.1.1`, `1.1.2`, `1.2.1`, `1.3.1`, `1.6.3`) | **Nguyễn Quang Thực** *(QA/Hồ sơ)* | **Nguyễn Tuấn Dũng** *(BA)* | Thực tạm quyền điều phối họp tuần, rà soát GitHub Projects & hồ sơ; Dũng hỗ trợ tổng hợp chương báo cáo NCKH. |
| 2 | **Nguyễn Tuấn Dũng** | **BA & Dữ liệu** (`1.2.2`, `1.3.2`, `1.3.3`, `1.6.2`) | **Nguyễn Quang Thực** *(QA)* | **Nguyễn Hữu Hồng Sơn** *(PM)* | Thực tiếp nhận khảo sát/SRS & điều phối UAT (`1.6.2`); Sơn & Lâm hỗ trợ rà soát làm sạch/gán nhãn dữ liệu (`1.3.2`). |
| 3 | **Nguyễn Đức Tùng Lâm** | **AI Agent & Backend** (`1.2.3`, `1.3.3`, `1.4.1`–`1.4.3`) | **Giáp Văn Hùng** *(FE/BE `3/5`)* | **Nguyễn Tuấn Dũng** *(Data/Chunking)* | Hùng phụ trách duy trì RESTful API CRUD (`1.4.3`) & mock endpoint; Dũng hỗ trợ chuẩn hóa dữ liệu & chunking Vector DB (`1.3.3`). |
| 4 | **Giáp Văn Hùng** | **UI/UX & Frontend** (`1.4.3`, `1.5.1`–`1.5.3`) | **Nguyễn Đức Tùng Lâm** *(AI/BE)* | **Nguyễn Hữu Hồng Sơn** *(PM)* | Lâm hỗ trợ kỹ thuật tích hợp API vào Frontend (`1.5.3`); Sơn hỗ trợ kiểm tra giao diện & chỉnh sửa nội dung hiển thị. |
| 5 | **Nguyễn Quang Thực** | **QA/Tester & CR** (`1.1.3`, `1.3.1`, `1.6.1`, `1.6.2`) | **Nguyễn Tuấn Dũng** *(BA)* | **Nguyễn Hữu Hồng Sơn** *(PM)* | Dũng tiếp nhận chạy Test Case & tổng hợp số liệu UAT; Sơn tạm giữ nhật ký rủi ro & theo dõi Change Request (`1.1.3`). |

> **Quy tắc kích hoạt Backup:** Khi thành viên chính báo bận trước ít nhất 24h (hoặc vắng đột xuất), PM (`Sơn`) chuyển trạng thái Issue liên quan, gắn thêm `Primary Backup` vào `Assignees` trên GitHub Projects và ghi chú lý do bàn giao trực tiếp trong phần bình luận Issue.

---

## 3. Đánh Giá Tính Khả Thi (Feasibility) Có Minh Chứng Cụ Thể

Trả lời trực tiếp **5 câu hỏi thẩm định khả thi** tại Mục 10.4 đề TH3 (và đồng bộ bảng dự toán chi phí/hạ tầng ở `05_du_toan_chi_phi_va_ha_tang.md`: tổng chi phí trực tiếp tối ưu **`575.000 VNĐ`**, tối đa **`1.150.000 VNĐ`**, tổng dự toán quy đổi **`41.354.000 VNĐ`**), dẫn chiếu minh chứng cụ thể tới bảng/tệp/Issue và ghi rõ các ràng buộc cần xác nhận trước khi thực thi:

### 3.1. Câu 1: Dataset có nguồn tải hợp pháp, giấy phép phù hợp không?
- **Kết luận:** **Khả thi có điều kiện (đang ràng buộc về xác nhận giấy phép chi tiết từng nguồn).**
- **Minh chứng dẫn chiếu:**
  - `02_tuyen_bo_pham_vi.md` (Mục 4 – Out-of-Scope) và `05_du_toan_chi_phi_va_ha_tang.md` (Mục 6.4) quy định rõ **loại trừ hoàn toàn** việc mua dữ liệu trái phép hoặc dùng công cụ vượt rào chống bot từ nền tảng cấm crawl.
  - `05_du_toan_chi_phi_va_ha_tang.md` (Mục 3.3 – Bảng định lượng bộ dữ liệu NCKH & Mục 5 dòng 2) và `02_bang_uoc_luong_pert_wbs.md` (Mục 4 – RBS 3.Dữ liệu NCKH) xác định nguồn gồm: tin tuyển dụng công khai (`>= 4.500` mẫu, tuân thủ `delay 1–2s/request`) và báo cáo thị trường mở/danh mục ngành học (`>= 500` mục từ TopDev, VietnamWorks report, Navigos, Tổng cục Thống kê) gắn với Issue [`#9`](https://github.com/Hson2509/project-qldacnttt/issues/9) (`1.3.1`) và [`#10`](https://github.com/Hson2509/project-qldacnttt/issues/10) (`1.3.2`).
- **Ràng buộc & điểm `[Cần xác nhận với nhóm]`:** Trong các tệp `01`, `02`, `05` hiện mới nêu tên nhóm nguồn mở (TopDev, VietnamWorks, TCTK, cổng tuyển dụng công khai) mà **chưa liệt kê URL cụ thể và mã giấy phép chi tiết** (ví dụ: `CC-BY 4.0`, `MIT`, `Open Data`, hay điều khoản *Terms of Service / robots.txt* của từng trang tuyển dụng). Theo quy tắc Mục 8.3 đề TH3, **nếu nguồn dữ liệu nào không có giấy phép cho phép sử dụng hoặc cấm thu thập tự động, nhóm bắt buộc loại bỏ nguồn đó khỏi `#9` (`1.3.1`)**, không tự suy diễn hợp lệ và ưu tiên thay bằng dataset mở có giấy phép rõ ràng trên Kaggle / số liệu công bố chính thức của cơ quan nhà nước.

### 3.2. Câu 2: Số bản ghi đã gán nhãn có phù hợp thời gian không?
- **Kết luận:** **Khả thi sau khi cân bằng tải và tự động hóa tiền xử lý.**
- **Minh chứng dẫn chiếu:**
  - Phạm vi cam kết tại `02_tuyen_bo_pham_vi.md` (Mục 1 & 3) và `05_du_toan_chi_phi_va_ha_tang.md` (Mục 3.3): **`>= 5.000` mẫu sạch** thuộc **`>= 15` nhóm ngành nghề**.
  - Ước lượng PERT tại `02_bang_uoc_luong_pert_wbs.md` (Mục 2): tổng nỗ lực cụm `1.3` là **`72.0 giờ`** gồm `1.3.1` ([`#9`](https://github.com/Hson2509/project-qldacnttt/issues/9): $E=24.0\text{h}, \sigma=4.00\text{h}$), `1.3.2` ([`#10`](https://github.com/Hson2509/project-qldacnttt/issues/10): $E=31.0\text{h}, \sigma=3.67\text{h}$), `1.3.3` ([`#11`](https://github.com/Hson2509/project-qldacnttt/issues/11): $E=17.0\text{h}, \sigma=2.33\text{h}$).
- **Giải trình năng lực đáp ứng:** Nếu dồn toàn bộ `1.3.1`–`1.3.3` trong 2 tuần M2, Dũng bị quá tải (`31.0h / 18.0h = 172.22%` ở `1.3.2`) và Lâm quá tải (`195.24%`). Sau khi **đẩy sớm `1.3.1` từ Tuần 3** (`2026-12-26` → `2027-01-08` cho Thực `14.0h` và Sơn `10.0h`), giữ `1.3.2` cho Dũng (`31.0h` có script lọc trùng tự động & từ điển kỹ năng rule-based đạt tốc độ xử lý ~`161` mẫu/giờ, cộng hỗ trợ rà soát gán nhãn chéo) và chia `1.3.3` (`14.0h` Dũng + `3.0h` Lâm), nhóm có **3 tuần liên tiếp (Tuần 3–5)** để hoàn tất thu thập, làm sạch & gán nhãn `>= 5.000` bản ghi sạch mà không làm vỡ mốc M2 (`2027-01-15`).

### 3.3. Câu 3: GPU/VRAM/RAM có đủ cho huấn luyện thử nghiệm không?
- **Kết luận:** **Hoàn toàn đủ** *(với điều kiện tuân thủ Out-of-Scope không tự huấn luyện/fine-tune LLM nặng)*.
- **Minh chứng dẫn chiếu:**
  - `02_tuyen_bo_pham_vi.md` (Mục 4) và `05_du_toan_chi_phi_va_ha_tang.md` (Mục 6.1) khẳng định **không pre-train hay fine-tune mô hình LLM quy mô lớn từ đầu**, chỉ dùng LLM API + RAG + sinh vector embedding cho ~`15.000–25.000` chunks.
  - `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 4.1 – Bảng cấu hình phần cứng): **03/05 laptop có 16GB RAM** (`Sơn`, `Lâm` SSD 512GB, `Hùng` SSD 512GB) và 02 laptop 8GB RAM (`Dũng`, `Thực`).
  - `05_du_toan_chi_phi_va_ha_tang.md` (Mục 2.1, Mục 2.2 & Mục 5 dòng 1): Nhu cầu Cloud GPU cho gói `1.3.3` ([`#11`](https://github.com/Hson2509/project-qldacnttt/issues/11)) chỉ là **`15–20 giờ GPU`** trên **Google Colab Free T4 (15 GB VRAM)**; tổng dung lượng CSDL chỉ khoảng **`~2.0 GB`** (`~1.5 GB` dataset + `~0.2 GB` RDB + `~0.3–0.5 GB` Vector DB ChromaDB/Qdrant), chạy mượt trên laptop 16GB RAM của Lâm (`1.2.3`, `1.4.1`–`1.4.3`) và Hùng (`1.5.2`–`1.5.3`).

### 3.4. Câu 4: API/Hosting có nằm trong ngân sách không?
- **Kết luận:** **Có, nằm trong ngân sách sinh viên đã lập** *(kịch bản tối ưu `575.000 VNĐ`, kịch bản dự phòng tối đa `1.150.000 VNĐ`)*.
- **Minh chứng dẫn chiếu:**
  - `05_du_toan_chi_phi_va_ha_tang.md` (Mục 3.2 – Định lượng token & Mục 4.1, 4.2 – Bảng ngân sách trực tiếp và dòng tiền M1–M4), khớp 100% với `02_bang_uoc_luong_pert_wbs.md` (Mục 5.1):
    - Nhu cầu LLM API & Embedding ước tính **`~8.0 – 12.0 triệu token`** (~`1.850–2.750` lượt chat trong `1.4.2` [`#13`](https://github.com/Hson2509/project-qldacnttt/issues/13), `1.6.1` [`#15`](https://github.com/Hson2509/project-qldacnttt/issues/15) và `1.6.2` [`#16`](https://github.com/Hson2509/project-qldacnttt/issues/16)).
    - **Kịch bản Tối ưu Free Tier:** `0 VNĐ` cho API & Hosting (chỉ chi `300.000 VNĐ` in 4 quyển báo cáo `1.6.3` + `200.000 VNĐ` hỗ trợ khảo sát UAT `1.6.2` + `75.000 VNĐ` dự phòng 15% = **`575.000 VNĐ`**, ~`115.000 VNĐ/người`).
    - **Kịch bản Dự phòng Tối đa:** Bổ sung `300.000 VNĐ` quota LLM API trả phí (M3–M4) + `200.000 VNĐ` Hosting demo 1 tháng bảo vệ (M4) + `150.000 VNĐ` dự phòng 15% = **`1.150.000 VNĐ`** (~`230.000 VNĐ/người`).
- **Ràng buộc cần theo dõi (`[Cần xác nhận với nhóm]`):** Chốt model LLM cụ thể (ví dụ Gemini Flash/Pro hoặc OpenAI mini) và đối chiếu biểu giá token chính thức tại thời điểm bắt đầu M3 (`1.4.2` `#13`) để bảo đảm khoản `300.000 VNĐ` đủ phủ `~8.0–12.0 triệu token` nếu phải trả phí toàn bộ.

### 3.5. Câu 5: Nếu hết hạn mức miễn phí, phương án thay thế nào đang sẵn sàng?
- **Minh chứng dẫn chiếu:** `05_du_toan_chi_phi_va_ha_tang.md` (Mục 3.2, Mục 4.1, Mục 5) và `02_bang_uoc_luong_pert_wbs.md` (Mục 4 & 5.1). Các phương án dự phòng sẵn sàng kích hoạt ngay theo từng loại tài nguyên miễn phí:
  1. **Nếu hết hạn mức Google Colab Free GPU T4 (hoặc bị ngắt phiên tại `1.3.3` [`#11`](https://github.com/Hson2509/project-qldacnttt/issues/11)):** Chuyển ngay sang **Kaggle Notebook (30 giờ GPU miễn phí/tuần)**; hoặc chạy mô hình embedding nhẹ (`all-MiniLM-L6-v2` / `intfloat/multilingual-e5-small`) theo batch trên CPU laptop 16GB RAM; hoặc dùng Gemini Embedding API Free Tier.
  2. **Nếu hết hạn mức/rate limit (`429`) của Gemini/OpenAI API Free Tier (khi kiểm thử [`#15`](https://github.com/Hson2509/project-qldacnttt/issues/15) hoặc UAT ≥ 50 người [`#16`](https://github.com/Hson2509/project-qldacnttt/issues/16)):**
     - **Giảm tải kỹ thuật:** Tách Luồng 1 (Dashboard thống kê) truy vấn 100% SQL/RDB không gọi LLM; bật **Caching** câu hỏi phổ biến; chia khảo sát UAT thành từng đợt `10–15` người/lần.
     - **Chuyển nguồn/kích hoạt quỹ:** Kích hoạt gói dự phòng **`300.000 VNĐ`** đã bố trí sẵn ở M3–M4; trường hợp không nạp được thẻ thanh toán, chuyển sang mô hình LLM mã nguồn mở nhẹ chạy cục bộ (qua Ollama trên máy 16GB RAM) hoặc thay bằng API free-tier dự phòng khác để bảo đảm demo luồng RAG không gián đoạn.
  3. **Nếu hết hạn mức Hosting miễn phí (Render/Vercel/Supabase Free Tier bị sleep hoặc giới hạn băng thông ở M4 [`#20`](https://github.com/Hson2509/project-qldacnttt/issues/20)):** Kích hoạt khoản **`200.000 VNĐ`** thuê VPS/Hosting 1 tháng trong tuần bảo vệ NCKH, hoặc chạy bản đóng gói cục bộ (`venv` / Docker Compose trên laptop 16GB RAM của Lâm/Hùng) khi bảo vệ trực tiếp trước hội đồng.

---

## 4. Phương Án Tối Ưu & Cân Bằng Nguồn Lực (Resource Leveling & Smoothing)

### 4.1. Chi tiết điều chuyển khối lượng công việc (nguyên nhân, kỹ thuật & ngày thay đổi)

Nhóm áp dụng đồng thời **Resource Smoothing** (điều chuyển giờ công giữ nguyên mốc tổng `433.0h`) và **Resource Leveling** (giãn lịch trình sang Milestone còn dư tải), **tuyệt đối không hạ thấp Acceptance Criteria, không đưa Out-of-Scope vào, và không tạo Issue mới**:

| Gói WBS / Issue | Nguyên nhân quá tải / mất cân bằng | Kỹ thuật xử lý | Giờ điều chuyển | Người giao → Người nhận mới | Ngày thay đổi & Mốc lịch trình | Bảo toàn AC & Phạm vi |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| **`1.2.1`** ([`#6`](https://github.com/Hson2509/project-qldacnttt/issues/6))<br>*Nghiên cứu tổng quan & mô hình* | Lâm giữ 7 gói (`165.0h`, `130.95%`), quá tải ngay từ M1 (`133.33%`). Gói viết tổng quan khoa học không bắt buộc Dev chính tự soạn toàn bộ. | **Resource Smoothing** | **`19.0h`** | **Lâm** (`-19.0h`) → **Sơn** (`+19.0h`) *(Lâm chuyển sang `C`)* | **Ngày chốt điều chỉnh:** `2026-12-14`<br>**Lịch giữ nguyên:** `2026-12-12` → `2027-01-01` | Giữ nguyên đầu ra chương Tổng quan NCKH & 10–12 tài liệu tham khảo. |
| **`1.3.1`** ([`#9`](https://github.com/Hson2509/project-qldacnttt/issues/9))<br>*Thu thập dữ liệu ngành nghề* | Lâm quá tải `195.24%` ở M2 (`41.0h/21.0h`), trong khi Sơn (`0%`) và Thực (`22.22%`) còn dư tải; phần thu thập báo cáo mở & danh mục ngành không cần code phức tạp. | **Resource Smoothing** + **Resource Leveling** | **`24.0h`** | **Lâm** (`-24.0h`) → **Thực** (`+14.0h`) & **Sơn** (`+10.0h`) *(Lâm kiểm soát schema)* | **Ngày chốt điều chỉnh:** `2026-12-14`<br>**Giãn sớm lịch:** từ M2 (`2027-01-02` → `2027-01-15`) sang **Tuần 3–4** (`2026-12-26` → `2027-01-08`) | Giữ nguyên quy mô `>= 5.000` mẫu thô và ràng buộc nguồn công khai hợp pháp. |
| **`1.3.3`** ([`#11`](https://github.com/Hson2509/project-qldacnttt/issues/11))<br>*Tạo embedding & nạp Vector DB* | Lâm quá tải ở M2; Dũng (`4/5` kỹ năng dữ liệu) đã nắm cấu trúc dữ liệu sạch từ `1.3.2` nên thuận lợi làm phần chunking & metadata. | **Resource Smoothing** *(Chia gói phối hợp)* | **`14.0h`** | **Lâm** (`-14.0h`, giữ `3.0h` cấu hình Colab/Vector DB) → **Dũng** (`+14.0h`) | **Ngày chốt điều chỉnh:** `2026-12-14`<br>**Lịch giữ nguyên:** `2027-01-09` → `2027-01-15` | Giữ nguyên `>= 5.000` vector nạp ChromaDB/Qdrant và test top-k retrieval. |
| **`1.4.3`** ([`#14`](https://github.com/Hson2509/project-qldacnttt/issues/14))<br>*RESTful API Backend* | Lâm quá tải `156.19%` ở M3 (`82.0h/52.5h`); Hùng có kỹ năng Backend `3/5` phù hợp làm các endpoint CRUD cơ bản & Swagger. | **Resource Smoothing** *(Chia gói phối hợp)* | **`10.0h`** | **Lâm** (`-10.0h`, giữ `13.0h` `/chat` & AI Agent) → **Hùng** (`+10.0h` CRUD & Swagger) | **Ngày chốt điều chỉnh:** `2026-12-14`<br>**Lịch giữ nguyên:** `2027-01-23` → `2027-02-12` | Giữ nguyên đủ 6–8 endpoints FastAPI và tài liệu Swagger/OpenAPI. |
| **`1.6.2`** ([`#16`](https://github.com/Hson2509/project-qldacnttt/issues/16))<br>*Khảo sát UAT >= 50 người* | Dũng nhận thêm `14.0h` tại `1.3.3` và quá tải cục bộ M4 (`127.78%`); theo `04_raci.md` cả Thực và Dũng đều là `R` ở `1.6.2`. | **Resource Smoothing** *(Chia gói phối hợp)* | **`12.0h`** | **Dũng** (`-12.0h`, giữ `11.0h`) → **Thực** (`+12.0h`) | **Ngày chốt điều chỉnh:** `2026-12-14`<br>**Lịch giữ nguyên:** `2027-02-13` → `2027-02-26` | Giữ nguyên `>= 50` HS THPT & SV khảo sát và mục tiêu hài lòng `>= 80%`. |

### 4.2. Giãn tiến độ cục bộ (Resource Leveling) & Kiểm tra bao phủ 6 nhóm công việc ẩn

1. **Các gói giãn tiến độ theo Milestone (`Resource Leveling`):**
   - **Đẩy sớm Wireframe (`1.5.1` `#17` — `19.0h` của Hùng):** Chuyển từ M3 sang **Tuần 4–5 (`2027-01-02` → `2027-01-15`, trong M2 lúc Hùng đang rảnh `0%`)**, giúp giảm tải M3 cho Hùng (`10.0h` CRUD + `27.0h` Dashboard + `31.0h` Chat AI = `68.0h` / 5 tuần, ~`13.6h/tuần`, hoàn toàn khả thi).
   - **Đẩy sớm thu thập dữ liệu (`1.3.1` `#9` — `24.0h`):** Bắt đầu sớm từ **Tuần 3 (`2026-12-26` → `2027-01-08`)** để kịp dữ liệu thô cho Dũng làm sạch & gán nhãn ở M2 (`1.3.2` `#10`).
   - **Kiểm thử cuốn chiếu & sửa lỗi (`1.6.1` `#15` — `30.0h`):** Thực thực hiện *Shift-left Testing* ngay từ **Tuần 8–11 (`2027-01-30` → `2027-02-26`)**, phối hợp Dev sửa lỗi (*bug fixing*) theo từng API/UI để tránh dồn ứ ở 2 tuần cuối M4.
   - **Khởi động báo cáo, slide & kịch bản bảo vệ (`1.6.3` `#20` — `33.0h`):** Sơn chủ trì khởi động đồng bộ từ **Tuần 10 (`2027-02-13` → `2027-03-05`)** cùng cả nhóm (`R/C` theo `04_raci.md`) để hoàn tất viết/chỉnh sửa báo cáo NCKH, thiết kế slide và chuẩn bị kịch bản bảo vệ đúng hạn.

2. **Bảng rà soát bao phủ đủ 6 nhóm công việc ẩn thường bị bỏ quên trong kế hoạch cân bằng tải:**

| STT | Nhóm công việc ẩn (theo quy chuẩn Bottom-Up) | Gói WBS & Issue gánh tải | Giờ công đã tính (`E`) & Người thực hiện sau cân bằng | Xác nhận bao phủ |
| :-: | :--- | :--- | :--- | :---: |
| 1 | **Họp định kỳ & họp xử lý rủi ro** | `1.1.3` ([`#5`](https://github.com/Hson2509/project-qldacnttt/issues/5)) | `24.0h` — Thực (`@quangthuc2312-collab`): họp tuần định kỳ 12 buổi (1h/tuần), họp xử lý rủi ro & cập nhật Change Log (`CR-01` `#21`). | **Đủ 100%** |
| 2 | **Thu thập, làm sạch & gán nhãn dữ liệu** | `1.3.1` ([`#9`](https://github.com/Hson2509/project-qldacnttt/issues/9)), `1.3.2` ([`#10`](https://github.com/Hson2509/project-qldacnttt/issues/10)) | `24.0h` (Thực `14h` + Sơn `10h`) + `31.0h` (Dũng làm sạch, chuẩn hóa & gán nhãn `>= 5.000` mẫu theo `>= 15` ngành). | **Đủ 100%** |
| 3 | **Tích hợp các thành phần (Integration)** | `1.4.2` ([`#13`](https://github.com/Hson2509/project-qldacnttt/issues/13)), `1.4.3` ([`#14`](https://github.com/Hson2509/project-qldacnttt/issues/14)), `1.5.3` ([`#19`](https://github.com/Hson2509/project-qldacnttt/issues/19)) | `34.0h` (Lâm nối RAG/Tools) + `23.0h` (Lâm `13h` + Hùng `10h` API) + `31.0h` (Hùng tích hợp Frontend–Backend API). | **Đủ 100%** |
| 4 | **Kiểm thử, sửa lỗi (`bug fixing`) & chỉnh sửa tài liệu** | `1.6.1` ([`#15`](https://github.com/Hson2509/project-qldacnttt/issues/15)), `1.2.2` ([`#7`](https://github.com/Hson2509/project-qldacnttt/issues/7)), `1.6.3` ([`#20`](https://github.com/Hson2509/project-qldacnttt/issues/20)) | `30.0h` (Thực kiểm thử & phối hợp Dev sửa lỗi bug fixing); rà soát chỉnh sửa tài liệu SRS (`1.2.2` `27.0h`) và hồ sơ/báo cáo (`1.6.3`, `1.1.3`). | **Đủ 100%** |
| 5 | **Viết báo cáo NCKH** | `1.6.3` ([`#20`](https://github.com/Hson2509/project-qldacnttt/issues/20)) | Nằm trong `33.0h` của gói `1.6.3` (Sơn chủ trì, cả nhóm `R/C` viết các chương kỹ thuật tương ứng, ~50–60 trang). | **Đủ 100%** |
| 6 | **Chuẩn bị slide & kịch bản bảo vệ** | `1.6.3` ([`#20`](https://github.com/Hson2509/project-qldacnttt/issues/20)) | Nằm trong `33.0h` của gói `1.6.3` (Sơn chủ trì cùng cả nhóm: thiết kế slide thuyết trình, chuẩn bị kịch bản bảo vệ & chạy thử demo). | **Đủ 100%** |

### 4.3. Bảng so sánh Trước điều chỉnh và Sau điều chỉnh

| Thành viên (`GitHub`) | Vai trò | `Available Hours` | `E` trước | `Utilization` trước | `E` sau | `Utilization` sau | Giờ điều chuyển | Cách xử lý tóm tắt | Trạng thái sau cân bằng |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| **Nguyễn Hữu Hồng Sơn** (`@Hson2509`) | PM | `108.0h` | `56.0h` | `51.85%` *(Dư tải)* | **`85.0h`** | **`78.70%`** | **`+29.0h`** | Nhận `1.2.1` (`+19.0h`) và phần thu thập `1.3.1` (`+10.0h`) từ Lâm bằng **Resource Smoothing**; khởi động báo cáo/slide/kịch bản bảo vệ `1.6.3` từ Tuần 10 (**Leveling**). | **Tối ưu** (`60%–85%`) |
| **Nguyễn Tuấn Dũng** (`@nguyentuandung-coder`) | BA | `108.0h` | `81.0h` | `75.00%` *(Tối ưu)* | **`83.0h`** | **`76.85%`** | **`+2.0h`** | Nhận `14.0h` chunking/metadata tại `1.3.3` từ Lâm; chuyển `12.0h` khảo sát `1.6.2` sang Thực bằng **Resource Smoothing**. | **Tối ưu** (`60%–85%`) |
| **Nguyễn Đức Tùng Lâm** (`@ndtlam25012006-hue`) | AI/BE | `126.0h` | `165.0h` | **`130.95%`** *(Quá tải)* | **`98.0h`** | **`77.78%`** | **`-67.0h`** | Chuyển `1.2.1` (`19h`) cho Sơn, `1.3.1` (`24h`) cho Thực/Sơn, `1.3.3` (`14h`) cho Dũng, CRUD `1.4.3` (`10h`) cho Hùng (**Resource Smoothing**). | **Tối ưu** (`60%–85%`) |
| **Giáp Văn Hùng** (`@hunggiap06`) | FE/UI | `108.0h` | `77.0h` | `71.30%` *(Tối ưu)* | **`87.0h`** | **`80.56%`** | **`+10.0h`** | Nhận `10.0h` CRUD endpoints tại `1.4.3` từ Lâm (**Smoothing**); đẩy sớm Wireframe `1.5.1` lên Tuần 4–5 (**Resource Leveling**). | **Tối ưu** (`60%–85%`) |
| **Nguyễn Quang Thực** (`@quangthuc2312-collab`) | QA | `108.0h` | `54.0h` | `50.00%` *(Dư tải)* | **`80.0h`** | **`74.07%`** | **`+26.0h`** | Nhận `14.0h` thu thập dữ liệu `1.3.1` từ Lâm và `12.0h` khảo sát `1.6.2` từ Dũng (**Smoothing**); test cuốn chiếu & phối hợp sửa lỗi `1.6.1` từ Tuần 8 (**Leveling**). | **Tối ưu** (`60%–85%`) |
| **TỔNG / CHÊNH LỆCH MAX–MIN** | — | **`558.0h`** | **`433.0h`** | **`77.60%`** *(Lệch **`80.95`** điểm %)* | **`433.0h`** | **`77.60%`** *(Lệch **`6.49`** điểm %)* | **`0.0h`** *(cân bằng nội bộ)* | **0/5 thành viên quá tải (`> 100%`); chênh lệch tải `6.49 <= 20` điểm phần trăm.** | **Đạt chuẩn TH3** |

---

## 5. Bảng Dữ Liệu Đồng Bộ Lên GitHub Projects & Bước Tiếp Theo (Task 03 → GitHub)

### 5.1. Bảng thông số chuẩn hóa 18 Issues WBS Cấp 3 sau cân bằng tải

*(Quy ước: giữ nguyên giá trị kỳ vọng $E$ từ bảng PERT tệp `02` làm `Estimate`; khung thời gian 12 tuần `2026-12-12` → `2027-03-05`; đối chiếu với [`02_bang_anh_xa_wbs_issues.md`](../02-github-projects/02_bang_anh_xa_wbs_issues.md))*

| Mã WBS | Mã Issue | Tiêu đề gói công việc | `Estimate` (`E`) | `Assignees` sau cân bằng | `Start Date` | `Target Date` | Ghi chú đồng bộ trên GitHub Project `Nhom_02` |
| :---: | :---: | :--- | :---: | :--- | :---: | :---: | :--- |
| **1.1.1** | [`#3`](https://github.com/Hson2509/project-qldacnttt/issues/3) | Xác định mục tiêu, phạm vi và kế hoạch | `14.0` | `@Hson2509` | `2026-12-12` *(T1)* | `2026-12-18` *(T1)* | Đã khớp (`Done` / `Closed`). |
| **1.1.2** | [`#4`](https://github.com/Hson2509/project-qldacnttt/issues/4) | Thiết lập môi trường làm việc nhóm & Git | `9.0` | `@Hson2509` | `2026-12-12` *(T1)* | `2026-12-25` *(T2)* | Chỉnh Milestone từ `1.6` về đúng `1.1`. |
| **1.1.3** | [`#5`](https://github.com/Hson2509/project-qldacnttt/issues/5) | Giám sát tiến độ, rủi ro và phạm vi | `24.0` | `@quangthuc2312-collab` | `2026-12-12` *(T1)* | `2027-03-05` *(T12)* | Chỉnh Milestone từ `1.6` về `1.1`; bao gồm họp tuần & rủi ro; theo dõi liên đới `[CR-01]` (`#21`). |
| **1.2.1** | [`#6`](https://github.com/Hson2509/project-qldacnttt/issues/6) | Nghiên cứu tổng quan & mô hình liên quan | `19.0` | **`@Hson2509`** *(Lâm `C`)* | `2026-12-12` *(T1)* | `2027-01-01` *(T3)* | **Cập nhật `Assignee`:** trên GitHub đang gán `@ndtlam25012006-hue` → đổi sang `@Hson2509` + bình luận lý do cân bằng tải. |
| **1.2.2** | [`#7`](https://github.com/Hson2509/project-qldacnttt/issues/7) | Thu thập yêu cầu & viết đặc tả SRS | `27.0` | `@nguyentuandung-coder` | `2026-12-19` *(T2)* | `2027-01-01` *(T3)* | Đã khớp (`In progress`); bao gồm rà soát & chỉnh sửa tài liệu SRS 2 vòng. |
| **1.2.3** | [`#8`](https://github.com/Hson2509/project-qldacnttt/issues/8) | Thiết kế kiến trúc hệ thống & CSDL | `23.0` | `@ndtlam25012006-hue` | `2026-12-19` *(T2)* | `2027-01-01` *(T3)* | Đã khớp (`In progress`). |
| **1.3.1** | [`#9`](https://github.com/Hson2509/project-qldacnttt/issues/9) | Xây dựng công cụ & thu thập dữ liệu | `24.0` | **`@quangthuc2312-collab`** (`14h`), **`@Hson2509`** (`10h`) | `2026-12-26` *(T3)* | `2027-01-08` *(T4)* | **Gắn vào Project `Nhom_02`**; đổi `Assignee` từ `@ndtlam25012006-hue` sang Thực & Sơn; cập nhật `Start/Target Date` + bình luận. |
| **1.3.2** | [`#10`](https://github.com/Hson2509/project-qldacnttt/issues/10) | Làm sạch, chuẩn hóa & gán nhãn 15 ngành | `31.0` | `@nguyentuandung-coder` | `2027-01-02` *(T4)* | `2027-01-15` *(T5)* | Đã khớp (`Todo`). |
| **1.3.3** | [`#11`](https://github.com/Hson2509/project-qldacnttt/issues/11) | Tạo embedding và nạp Vector Database | `17.0` | **`@nguyentuandung-coder`** (`14h`), `@ndtlam25012006-hue` (`3h`) | `2027-01-09` *(T5)* | `2027-01-15` *(T5)* | **Bổ sung `Assignee`:** thêm `@nguyentuandung-coder` vào Issue `#11` + bình luận chia tải `14h/3h`. |
| **1.4.1** | [`#12`](https://github.com/Hson2509/project-qldacnttt/issues/12) | Xây dựng các Tools cho AI Agent | `25.0` | **`@ndtlam25012006-hue`** | `2027-01-16` *(T6)* | `2027-01-29` *(T7)* | **Sửa `Assignee`:** trên GitHub đang gán nhầm `@hunggiap06` → chuyển về `@ndtlam25012006-hue`. |
| **1.4.2** | [`#13`](https://github.com/Hson2509/project-qldacnttt/issues/13) | Lập trình điều phối AI Agent (RAG) | `34.0` | `@ndtlam25012006-hue` | `2027-01-23` *(T7)* | `2027-02-12` *(T9)* | **Sửa `Target Date`:** trên Project đang ghi `Jan 12, 2027` (trước `Start Date`) → sửa thành `2027-02-12`. |
| **1.4.3** | [`#14`](https://github.com/Hson2509/project-qldacnttt/issues/14) | Phát triển RESTful API Backend | `23.0` | `@ndtlam25012006-hue` (`13h`), `@hunggiap06` (`10h`) | `2027-01-23` *(T7)* | `2027-02-12` *(T9)* | Đã gán đủ 2 `Assignees`; bổ sung bình luận phân chia `13h/10h`. |
| **1.5.1** | [`#17`](https://github.com/Hson2509/project-qldacnttt/issues/17) | Thiết kế Wireframe và UI/UX Prototype | `19.0` | `@hunggiap06` | `2027-01-02` *(T4)* | `2027-01-15` *(T5)* | **Gắn vào Project `Nhom_02`** và đồng bộ `Start/Target Date` đẩy sớm (`2027-01-02` → `2027-01-15`). |
| **1.5.2** | [`#18`](https://github.com/Hson2509/project-qldacnttt/issues/18) | Xây dựng Dashboard xu hướng ngành nghề | `27.0` | `@hunggiap06` | `2027-01-16` *(T6)* | `2027-02-05` *(T8)* | Đã khớp (`BackLog` → sắp xếp vào M3). |
| **1.5.3** | [`#19`](https://github.com/Hson2509/project-qldacnttt/issues/19) | Xây dựng giao diện Chat AI & tích hợp API | `31.0` | `@hunggiap06` | `2027-01-30` *(T8)* | `2027-02-19` *(T10)* | **`[Cần xác nhận với nhóm]`:** trên Project đang ghi `2027-02-26` và trạng thái `Done` (`Closed`); cần PM mở lại `Open` và đồng bộ hạn về `2027-02-19` (khớp Milestone `1.5`). |
| **1.6.1** | [`#15`](https://github.com/Hson2509/project-qldacnttt/issues/15) | Lập kế hoạch và thực thi kiểm thử | `30.0` | `@quangthuc2312-collab` | `2027-01-30` *(T8)* | `2027-02-26` *(T11)* | Bao gồm kiểm thử cuốn chiếu, sửa lỗi (`bug fixing`) & chỉnh sửa tài liệu kiểm thử; theo dõi liên đới `[CR-01]` (`#21`). |
| **1.6.2** | [`#16`](https://github.com/Hson2509/project-qldacnttt/issues/16) | Khảo sát thực nghiệm >= 50 người dùng | `23.0` | **`@quangthuc2312-collab`** (`12h`), `@nguyentuandung-coder` (`11h`) | `2027-02-13` *(T10)* | `2027-02-26` *(T11)* | **Bổ sung `Assignee`:** thêm `@quangthuc2312-collab` vào Issue `#16` + bình luận chia tải `12h/11h`; theo dõi liên đới `[CR-01]` (`#21`). |
| **1.6.3** | [`#20`](https://github.com/Hson2509/project-qldacnttt/issues/20) | Hoàn thiện báo cáo NCKH và bàn giao | `33.0` | `@Hson2509` *(cả nhóm `R/C`)* | `2027-02-13` *(T10)* | `2027-03-05` *(T12)* | Thống nhất `Start Date` **Tuần 10 (`2027-02-13`)**; bao gồm viết/chỉnh sửa báo cáo, chuẩn bị slide & kịch bản bảo vệ. |

### 5.2. Quy trình thao tác bắt buộc trên GitHub Projects & GitHub Issues (Bước 5 đề TH3)
1. **Cập nhật trực tiếp trên từng Issue WBS & Project `Nhom_02`:**
   - Gắn bổ sung `#9` (`1.3.1`) và `#17` (`1.5.1`) vào Project `Nhom_02`; đồng bộ `Estimate` (đủ `433.0h` trên 18 Issue), `Start Date`, `Target Date` và `Assignees` theo Bảng 5.1; đóng/xóa 2 Issue thử nghiệm/trùng lặp (`#1`, `#2`) và chỉnh Milestone của `#4`, `#5` từ `1.6` về `1.1`.
2. **Ghi bình luận cập nhật trên các Issue có thay đổi kế hoạch (`#6`, `#9`, `#11`, `#12`, `#13`, `#14`, `#16`, `#17`, `#19`):**
   - Mỗi Issue được điều chỉnh phải có bình luận ghi đủ 4 thông tin theo yêu cầu Bước 5 đề TH3: *(i) Lý do điều chỉnh (xử lý quá tải/SPOF theo TH3); (ii) `Estimate` trước/sau (giờ cá nhân chia tải); (iii) Người phụ trách mới; (iv) Ngày cập nhật (`2026-12-14`)*.
   - Nếu không chỉnh sửa trực tiếp được custom field trên giao diện Project, phải ghi rõ trong bình luận Issue kèm đường dẫn Project view (`https://github.com/users/Hson2509/projects/13`) và đường dẫn Issue để giảng viên biết bước thao tác còn cần kiểm tra.
3. **Xử lý Change Request `[CR-01]` (`#21`) đúng nguyên tắc kiểm soát phạm vi:**
   - Không mở rộng phạm vi hay tạo Issue mới trong TH3; mọi điều chỉnh liên quan đến bổ sung phạm vi kiểm thử/đối chiếu dữ liệu cho `1.1.3` (`#5`), `1.6.1` (`#15`), `1.6.2` (`#16`) được theo dõi tập trung tại Issue [`#21`](https://github.com/Hson2509/project-qldacnttt/issues/21) (`Done` / `Closed` — đã được PM `@Hson2509` phê duyệt `Approved` ngày `2026-12-14` theo `05_kiem_soat_pham_vi.md`).
4. **Các điểm cần đối chiếu & xác nhận thêm với nhóm (`[Cần xác nhận với nhóm]`):**
   - Chốt danh sách URL/giấy phép từng nguồn dataset (`1.3.1` `#9`) và biểu giá token LLM dự phòng (`1.4.2` `#13`) trước khi bước vào M2/M3.
   - Rà soát trạng thái `Done`/`Closed` thực tế trên GitHub của `#3`, `#4`, `#15`, `#19`, `#20` (đặc biệt mở lại `#19` nếu chưa hoàn tất tích hợp Frontend–Backend).
