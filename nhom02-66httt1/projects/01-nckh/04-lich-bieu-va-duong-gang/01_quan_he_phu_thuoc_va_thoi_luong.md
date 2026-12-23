# Quy Ước Lịch, Quy Đổi Thời Lượng (Effort → Duration) Và Quan Hệ Phụ Thuộc PDM (Task 04)

| Thông tin nhóm | Nội dung |
| :--- | :--- |
| **Tên nhóm / lớp** | `nhom02-66httt1` *(CSE392 - Quản lý dự án CNTT)* |
| **Tên đề tài NCKH** | Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên |
| **Kho Fork (URL)** | `https://github.com/Hson2509/project-qldacnttt` |
| **Nhánh làm bài** | `nhom02-66httt1` |
| **GitHub Project (URL)** | `https://github.com/users/Hson2509/projects/13` (**Public**) |
| **Ngày bắt đầu dự án (Ngày 0)** | `12 / 12 / 2026` (`2026-12-12`) |
| **Hạn chót mục tiêu ($T_{\text{mục tiêu}}$)** | `05 / 03 / 2027` (`2027-03-05` — Tổng số ngày lịch: **`84 ngày`** / 12 tuần) |
| **Người thực hiện & rà soát** | Nguyễn Tuấn Dũng (BA) & Nguyễn Hữu Hồng Sơn (PM) |

---

## BƯỚC 0 — Chuẩn Bị Nhánh Làm Việc Và Đối Chiếu Đầu Vào

### 0.1. Đồng bộ kho làm việc
- `[x]` Đã xác nhận đứng đúng trên nhánh `nhom02-66httt1`, không còn thay đổi chưa commit từ Task 03.
- `[x]` GitHub Project của nhóm (`https://github.com/users/Hson2509/projects/13`) đang ở trạng thái **Public** và bật sẵn chế độ xem **Roadmap**.

### 0.2. Bảng kiểm tra đầu vào bắt buộc từ TH1 – TH3

| Tài liệu đầu vào | Vị trí đối chiếu trong kho Fork | Đã có? | Ghi chú đối chiếu |
| :--- | :--- | :---: | :--- |
| Cây WBS 3 cấp (100% In-Scope) | `../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` | `[x]` | Đủ 18 gói WBS Cấp 3 (`1.1.1` – `1.6.3`) |
| GitHub Issues khớp 1-1 WBS Cấp 3 | `../02-github-projects/02_bang_anh_xa_wbs_issues.md` | `[x]` | Issues `#3` – `#20` + 6 Milestones (`1.1` – `1.6`) |
| Bảng Available Hours & lịch tuần thi | `../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` | `[x]` | `Focus Factor = 0.75`, tổng `558.0h` |
| Bảng PERT đầy đủ $E$, $\sigma$ | `../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` | `[x]` | $\sum E = 433.0\text{h}$, $\sigma_{\text{tổng}} = 13.15\text{h}$ |
| Bảng phân công sau cân bằng tải | `../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md` | `[x]` | `0/5` người quá tải (`74.07% – 80.56%`) |

---

## BƯỚC 1 — Thiết Lập Quy Ước Lịch Và Quy Đổi Effort → Duration

### 1.1. Khai báo khung lịch dự án và các tuần thi / tuần bận (12 tuần = 84 ngày)

| Giai đoạn / Tuần | Khoảng thời gian (từ ngày – đến ngày) | Trạng thái | Quỹ giờ khả dụng TB/tuần/TV | Ghi chú tác động |
| :--- | :---: | :--- | :---: | :--- |
| **Tuần 1 – Tuần 3** *(M1)* | `12/12/2026 – 01/01/2027` | Bình thường | `9.30h/tuần` | Sơn, Dũng, Hùng, Thực: `9.0h/w`; Lâm: `10.5h/w` |
| **Tuần 4 – Tuần 5** *(M2)* | `02/01/2027 – 15/01/2027` | Tuần ôn & thi giữa kỳ | `9.30h/tuần` *(đã trừ sẵn `2–4h` lịch thi ở TH3)* | Giám sát sát gói dữ liệu `1.3.2` ($\sigma=3.67$) |
| **Tuần 6 – Tuần 10** *(M3)* | `16/01/2027 – 19/02/2027` | Bình thường | `9.30h/tuần` | Tập trung phát triển AI Agent, Backend & Frontend |
| **Tuần 11 – Tuần 12** *(M4)* | `20/02/2027 – 05/03/2027` | Tuần thi / Bảo vệ | `9.30h/tuần` *(đã trừ sẵn `2–4h` lịch thi ở TH3)* | Kiểm thử cuốn chiếu từ Tuần 8 để tránh dồn tải cuối kỳ |

### 1.2. Công thức quy đổi & Ví dụ minh họa trên gói WBS 1.4.2
- **Công thức bắt buộc:**
  $$D_{\text{tuần}} = \frac{E_i}{\sum \text{Giờ khả dụng/tuần của các TV trực tiếp làm gói}}, \qquad D = \lceil D_{\text{tuần}} \times 7 \rceil \text{ (ngày lịch)}$$
- **Ví dụ minh họa (`WBS 1.4.2` — Lập trình điều phối AI Agent RAG):**

| Thông số gói `WBS 1.4.2` | Giá trị | Cách tính đúng (theo năng lực sinh viên) |
| :--- | :---: | :--- |
| Effort kỳ vọng ($E$) từ TH3 | `34.0 giờ công` | Kế thừa trực tiếp từ bảng PERT tệp `02` TH3 |
| Quỹ giờ khả dụng TV phụ trách (Lâm) | `10.5 giờ/tuần` | `14.0 giờ rảnh/tuần × Focus Factor 0.75` |
| Thời lượng theo tuần ($D_{\text{tuần}}$) | `3.24 tuần` | `34.0 / 10.5 = 3.2381 tuần` |
| Thời lượng ngày lịch ($D$) | **`23 ngày lịch`** | $\lceil 3.2381 \times 7 \rceil = \lceil 22.67 \rceil = \mathbf{23\text{ ngày}}$ *(KHÔNG lấy `34 / 8 = 5 ngày`)* |

### 1.3. Phiếu quy đổi Effort → Duration cho 100% 18 gói WBS Cấp 3 (`#3` – `#20`)

*(Quy ước thống nhất với tệp `02` để lập bảng CPM gốc trước nén: các gói có nhiều thành viên phối hợp sau cân bằng tải như `1.2.1`, `1.3.1`, `1.3.3`, `1.4.3`, `1.6.2` sử dụng định mức quỹ giờ/tuần của người chủ trì kỹ thuật chính theo bảng PERT gốc TH3 để bảo toàn biên an toàn trước khi áp dụng Crashing ở Bước 6.)*

| Mã WBS | Issue # | Tên gói công việc | Phụ trách (`R`) | Effort $E$ (h) | Quỹ giờ/tuần (h/w) | $D_{\text{tuần}}$ (tuần) | Trùng thi? | $D$ (ngày) |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | `#3` | Xác định mục tiêu, phạm vi và kế hoạch | Sơn | `14.0` | `9.0` | `1.56` | Không | **`11`** |
| **1.1.2** | `#4` | Thiết lập môi trường làm việc nhóm & Git | Sơn | `9.0` | `9.0` | `1.00` | Không | **`7`** |
| **1.1.3** | `#5` | Giám sát tiến độ, rủi ro và kiểm soát phạm vi | Thực | `24.0` | `9.0` | `2.67` | Có *(rải 12w)* | **`19`** |
| **1.2.1** | `#6` | Nghiên cứu tổng quan & mô hình liên quan | Lâm *(cùng Sơn)* | `19.0` | `10.5` | `1.81` | Không | **`13`** |
| **1.2.2** | `#7` | Thu thập yêu cầu & viết đặc tả SRS | Dũng | `27.0` | `9.0` | `3.00` | Không | **`21`** |
| **1.2.3** | `#8` | Thiết kế kiến trúc hệ thống & CSDL | Lâm | `23.0` | `10.5` | `2.19` | Không | **`16`** |
| **1.3.1** | `#9` | Xây dựng công cụ & thu thập dữ liệu | Lâm *(chuyển Thực + Sơn)* | `24.0` | `10.5` | `2.29` | Có *(Tuần 4)* | **`16`** |
| **1.3.2** | `#10` | Làm sạch, chuẩn hóa & gán nhãn 15 ngành | Dũng | `31.0` | `9.0` | `3.44` | Có *(Tuần 4–5)* | **`25`** |
| **1.3.3** | `#11` | Tạo embedding và nạp Vector Database | Lâm *(cùng Dũng)* | `17.0` | `10.5` | `1.62` | Có *(Tuần 5)* | **`12`** |
| **1.4.1** | `#12` | Xây dựng các Tools cho AI Agent | Lâm | `25.0` | `10.5` | `2.38` | Không | **`17`** |
| **1.4.2** | `#13` | Lập trình điều phối AI Agent (RAG) | Lâm | `34.0` | `10.5` | `3.24` | Không | **`23`** |
| **1.4.3** | `#14` | Phát triển RESTful API Backend | Lâm *(cùng Hùng)* | `23.0` | `10.5` | `2.19` | Không | **`16`** |
| **1.5.1** | `#17` | Thiết kế Wireframe và UI/UX Prototype | Hùng | `19.0` | `9.0` | `2.11` | Có *(Tuần 4–5)* | **`15`** |
| **1.5.2** | `#18` | Xây dựng Dashboard xu hướng ngành nghề | Hùng | `27.0` | `9.0` | `3.00` | Không | **`21`** |
| **1.5.3** | `#19` | Xây dựng giao diện Chat AI & tích hợp API | Hùng | `31.0` | `9.0` | `3.44` | Không | **`25`** |
| **1.6.1** | `#15` | Lập kế hoạch và thực thi kiểm thử | Thực | `30.0` | `9.0` | `3.33` | Có *(Tuần 11)* | **`24`** |
| **1.6.2** | `#16` | Khảo sát thực nghiệm >= 50 người dùng | Dũng *(cùng Thực)* | `23.0` | `9.0` | `2.56` | Có *(Tuần 11)* | **`18`** |
| **1.6.3** | `#20` | Hoàn thiện báo cáo NCKH và bàn giao | Sơn | `33.0` | `9.0` | `3.67` | Có *(Tuần 11–12)* | **`26`** |

---

## BƯỚC 2 — Thiết Lập Quan Hệ Phụ Thuộc PDM Và Kiểm Tra DAG

### 2.1. Tham chiếu 4 loại quan hệ PDM và Lead/Lag áp dụng
- **`FS` (Finish-to-Start):** Gói sau bắt đầu khi gói trước kết thúc (ví dụ: `1.5.1` khóa Wireframe → `1.5.2` code Dashboard; hoặc `1.4.2` → `1.6.1` với Lead `-10d`).
- **`SS` (Start-to-Start) + Lag:** Gói sau bắt đầu song song sau khi gói trước khởi động được `k` ngày (ví dụ: `1.3.1` thu thập dữ liệu được 5 ngày → `1.3.2` bắt đầu làm sạch cuốn chiếu).
- **`FF` (Finish-to-Finish) + Lag:** Gói sau chỉ hoàn tất sau khi gói trước hoàn tất (ví dụ: `1.6.3` báo cáo NCKH hoàn tất sau khi có kết quả `1.6.2` với Lag `+4d`).
- **`SF` (Start-to-Finish):** Gói sau kết thúc khi gói trước bắt đầu (hiếm gặp trong dự án phát triển mới; không phát sinh trong mạng công việc của nhóm).
- **`Lead (-)` / `Lag (+)`:** Chạy sớm (`-`) hoặc chờ trễ (`+`) theo ngày lịch giữa hai công việc phụ thuộc.

### 2.2. Phiếu lập bảng phụ thuộc kỹ thuật PDM (100% 18 gói WBS Cấp 3 — đồng bộ với CPM `02`)

| Mã WBS | Tên gói công việc | Tiền nhiệm (`Predecessors`) | Loại (`FS/SS/FF/SF`) | Lead / Lag | Lý do phụ thuộc kỹ thuật |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **1.1.1** | Xác định mục tiêu, phạm vi và kế hoạch | `—` *(Khởi đầu)* | `—` | `0` | Gói mở đầu dự án (Ngày 0 = `2026-12-12`) |
| **1.1.2** | Thiết lập môi trường làm việc nhóm & Git | `1.1.1` | `SS` | `+4d` | Khởi tạo kho Fork/Projects sau 4 ngày khi khung phạm vi sơ bộ đã hình thành |
| **1.1.3** | Giám sát tiến độ, rủi ro và phạm vi | `1.1.1` | `FS` | `0` | Giám sát tiến độ, rủi ro & Change Log chính thức sau khi chốt mục tiêu và kế hoạch `1.1.1` |
| **1.2.1** | Nghiên cứu tổng quan & mô hình liên quan | `1.1.1` | `SS` | `+4d` | Đọc tổng quan tài liệu AI/RAG sau khi chốt tên đề tài và phạm vi sơ bộ |
| **1.2.2** | Thu thập yêu cầu & viết đặc tả SRS | `1.1.1` | `SS` | `+4d` | Khảo sát & viết SRS song song sau khi chốt mục tiêu SMART & In-Scope sơ bộ |
| **1.2.3** | Thiết kế kiến trúc hệ thống & CSDL | `1.1.2`, `1.2.1`, `1.2.2` | `FS` / `SS` | `0` (`1.1.2`, `1.2.1`); `+16d` (`1.2.2`) | Cần xong môi trường Git (`1.1.2`), tổng quan kiến trúc RAG (`1.2.1`) và phần lớn SRS (`1.2.2`) |
| **1.3.1** | Xây dựng công cụ & thu thập dữ liệu | `1.2.3` | `SS` | `+4d` | Bắt đầu thu thập dữ liệu thô khi có schema CSDL sơ bộ sau 4 ngày thiết kế |
| **1.3.2** | Làm sạch, chuẩn hóa & gán nhãn 15 ngành | `1.3.1` | `SS` | `+5d` | Làm sạch cuốn chiếu các lô dữ liệu thô sau 5 ngày thu thập |
| **1.3.3** | Tạo embedding và nạp Vector Database | `1.3.2` | `SS` | `+14d` | Nạp Vector DB cuốn chiếu khi phần lớn mẫu dữ liệu đã được làm sạch và gán nhãn |
| **1.4.1** | Xây dựng các Tools cho AI Agent | `1.2.3` | `FS` | `0` | Cần chốt hoàn toàn kiến trúc hệ thống, API Contract & Tool-calling schema (`1.2.3`) |
| **1.4.2** | Lập trình điều phối AI Agent (RAG) | `1.3.3`, `1.4.1` | `SS` | `+5d` (`1.3.3`); `+10d` (`1.4.1`) | Ghép nối LangChain/LangGraph khi Vector DB đã nạp lô đầu và các Tools cốt lõi đã chạy |
| **1.4.3** | Phát triển RESTful API Backend | `1.4.1` | `SS` | `+7d` | Xây dựng API endpoints song song sau khi các module Tools cốt lõi hoàn thiện phần khung |
| **1.5.1** | Thiết kế Wireframe và UI/UX Prototype | `1.2.2` | `SS` | `+10d` | Thiết kế UI/UX song song khi SRS hoàn tất đặc tả các luồng màn hình người dùng |
| **1.5.2** | Xây dựng Dashboard xu hướng ngành nghề | `1.3.2`, `1.4.3`, `1.5.1` | `SS` / `FS` | `+14d` (`1.3.2`); `0` (`1.4.3`, `1.5.1`) | Cần Wireframe đã khóa (`1.5.1`), bộ API Backend khởi động (`1.4.3`) và số liệu 15 ngành (`1.3.2`) |
| **1.5.3** | Xây dựng giao diện Chat AI & tích hợp API | `1.4.3`, `1.5.2` | `SS` | `+7d` (`1.4.3`); `+10d` (`1.5.2`) | Tích hợp giao diện Chat AI khi Backend API (`/chat`) và khung Dashboard Frontend đã sẵn sàng |
| **1.6.1** | Lập kế hoạch và thực thi kiểm thử | `1.1.3`, `1.4.2`, `1.5.3` | `SS` / `FS` / `FF` | `+30d` (`1.1.3`); `-10d` (`1.4.2`); `+5d` (`1.5.3`) | Kiểm thử cuốn chiếu API/AI từ cuối giai đoạn `1.4.2` (Lead `-10d`) và chỉ kết thúc sau khi hoàn tất tích hợp UI `1.5.3` |
| **1.6.2** | Khảo sát thực nghiệm >= 50 người dùng | `1.6.1` | `SS` | `+10d` | Mở khảo sát UAT sau 10 ngày kiểm thử khi các lỗi nghiêm trọng vòng 1 đã được xử lý |
| **1.6.3** | Hoàn thiện báo cáo NCKH và bàn giao | `1.6.1`, `1.6.2` | `SS` / `FF` | `+8d` (`1.6.1`); `+4d` (`1.6.2`) | Bắt đầu đóng gói báo cáo song song giai đoạn kiểm thử (`SS+8d`) và chỉ hoàn tất sau kết quả UAT (`FF+4d`) |

### 2.3. Kiểm tra tính hợp lệ của mạng công việc (DAG)
- `[x]` **Không tồn tại vòng lặp (Cycle):** Toàn bộ quan hệ đi xuôi chiều từ `1.1` → `1.2` → `1.3` → `1.4/1.5` → `1.6`.
- `[x]` **Không tồn tại nút mồ côi:** Mọi gói (trừ gói khởi đầu `1.1.1` và gói kết thúc `1.6.3`) đều có ít nhất 1 Predecessor và 1 Successor.
- `[x]` **Giải trình kỹ thuật:** Các quan hệ `SS`, `FF` và `Lead/Lag` đều có lý do kỹ thuật rõ ràng gắn với đặc thù phát triển AI Agent & Web.
