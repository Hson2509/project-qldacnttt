# Cấu Hình GitHub Project, Labels, Fields Và Minh Chứng Views (Task 02)

- **Tên dự án NCKH:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Mã dự án:** `01-NCKH-CSE392`
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Giảng viên hướng dẫn:** ThS. Đỗ Cường
- **Người biên soạn tài liệu:** Nguyễn Hữu Hồng Sơn (MSV: `2451160823` - Nhóm trưởng / PM)

---

## 1. Thông Tin Liên Kết GitHub Project & Kho Lưu Trữ

| Hạng mục | Đường dẫn / Giá trị cấu hình | Trạng thái / Quyền truy cập |
| :--- | :--- | :--- |
| **Tên GitHub Project** | `[QLDACNTT] nhom02-66httt1 - Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên` | Đang hoạt động |
| **URL GitHub Project** | `https://github.com/users/Hson2509/projects/13` | **Public** *(cho phép giảng viên kiểm tra trực tiếp)* |
| **URL Kho Fork & Tab Issues** | `https://github.com/Hson2509/project-qldacnttt/issues` | Đã bật `Issues` trong `Settings → General → Features` |
| **Nhánh làm việc chính** | `nhom02-66httt1` | 5/5 thành viên là Collaborator (`Write`) trên Repo & Project |

---

## 2. Danh Sách 6 Milestones (Ánh Xạ 1-1 Với WBS Cấp 2)

| STT | Tên Milestone (khớp WBS Cấp 2) | Phạm vi gói WBS Cấp 3 | Ngày bắt đầu | Hạn hoàn thành (`Due Date`) | Mục tiêu cột mốc |
| :-: | :--- | :---: | :---: | :---: | :--- |
| 1 | **`1.1 Khởi tạo và Quản lý dự án`** | `1.1.1`, `1.1.2`, `1.1.3` | `2026-12-12` | `2027-03-05` *(khởi tạo `2026-12-25`)* | Hoàn thiện bộ hồ sơ phạm vi, thiết lập GitHub Projects và giám sát tiến độ/rủi ro xuyên suốt 12 tuần. |
| 2 | **`1.2 Nghiên cứu tổng quan và Phân tích yêu cầu`** | `1.2.1`, `1.2.2`, `1.2.3` | `2026-12-12` | `2027-01-01` | Hoàn thiện chương Tổng quan AI/RAG, tài liệu đặc tả SRS, kiến trúc hệ thống & lược đồ ERD. |
| 3 | **`1.3 Thu thập và Xử lý dữ liệu xu hướng ngành nghề`** | `1.3.1`, `1.3.2`, `1.3.3` | `2026-12-26` | `2027-01-15` | Thu thập, làm sạch `>= 5.000` mẫu dữ liệu theo `>= 15` nhóm ngành và nạp vào Vector Database. |
| 4 | **`1.4 Phát triển lõi AI Agent và Backend API`** | `1.4.1`, `1.4.2`, `1.4.3` | `2027-01-16` | `2027-02-12` | Hoàn thiện 3 Tools Skill Gap, lõi RAG Agent (`< 6s`) và RESTful API kèm tài liệu Swagger. |
| 5 | **`1.5 Thiết kế UI/UX và Phát triển Frontend Web`** | `1.5.1`, `1.5.2`, `1.5.3` | `2027-01-02` | `2027-02-19` | Hoàn thiện Wireframe Prototype, Dashboard biểu đồ xu hướng và giao diện Chat AI tích hợp API. |
| 6 | **`1.6 Kiểm thử, Đánh giá thực nghiệm và Đóng gói NCKH`** | `1.6.1`, `1.6.2`, `1.6.3` | `2027-01-30` | `2027-03-05` | Đạt 100% Test Case cốt lõi, khảo sát `>= 50` HS/SV (`>= 80%` hài lòng), hoàn thiện báo cáo & slide. |

---

## 3. Bộ Nhãn Phân Loại Chuẩn (Labels)

Nhóm thiết lập đầy đủ **3 nhóm Labels** trên tab `Issues → Labels` của kho Fork `Hson2509/project-qldacnttt`:

| Nhóm Label | Tên Label | Màu gợi ý | Mục đích sử dụng |
| :--- | :--- | :---: | :--- |
| **Loại công việc** | `type:research` | `#5319E7` | Nghiên cứu tổng quan tài liệu, khảo sát mô hình AI/RAG, khảo sát thực nghiệm |
| **Loại công việc** | `type:docs` | `#0075CA` | Tài liệu phạm vi, SRS, đặc tả, báo cáo NCKH, slide thuyết trình |
| **Loại công việc** | `type:design` | `#D4C5F9` | Thiết kế kiến trúc hệ thống, ERD, Wireframe & UI/UX Prototype |
| **Loại công việc** | `type:dev` | `#0E8A16` | Thu thập/xử lý dữ liệu, lập trình AI Agent, Backend API & Frontend Web |
| **Loại công việc** | `type:test` | `#FBCA04` | Lập kế hoạch kiểm thử, viết Test Case, chạy kiểm thử chức năng/hiệu năng |
| **Loại công việc** | `type:change-request` | `#E99695` | Tiếp nhận và phân tích các yêu cầu thay đổi phạm vi (`CR-XX`) |
| **Mức độ ưu tiên** | `priority:high` | `#B60205` | Công việc thuộc đường găng hoặc điều kiện tiên quyết của các gói khác |
| **Mức độ ưu tiên** | `priority:medium` | `#D93F0B` | Công việc quan trọng theo tiến độ chuẩn của Milestone |
| **Mức độ ưu tiên** | `priority:low` | `#C2E0C6` | Công việc bổ trợ hoặc có thể thực hiện linh hoạt trong tuần |
| **Kiểm soát phạm vi** | `blocked` | `#000000` | Công việc đang bị vướng phụ thuộc hoặc chờ xử lý kỹ thuật |
| **Kiểm soát phạm vi** | `out-of-scope` | `#CFD3D7` | Yêu cầu thay đổi nằm ngoài phạm vi (`Out-of-Scope`), bị từ chối thực thi |

---

## 4. Cấu Hình Custom Fields Và 3 Khung Nhìn (Views)

### 4.1. Trường dữ liệu (Fields) trên GitHub Project
1. **`Status`** *(Single select — 4 cột Workflow)*: `Todo` → `In Progress` → `In Review` → `Done`.
2. **`Assignees`** *(Người thực hiện)*: Gán theo tài khoản GitHub của thành viên giữ vai trò `R` trong `04_raci.md`.
3. **`Milestone`** & **`Labels`**: Đồng bộ tự động từ GitHub Issues của kho `Hson2509/project-qldacnttt`.
4. **`Phase`** *(Single select)*: `1.1 Khởi tạo & QLDA`, `1.2 Nghiên cứu & BA`, `1.3 Dữ liệu`, `1.4 AI & Backend`, `1.5 Frontend`, `1.6 Kiểm thử & NCKH`.
5. **`Priority`** *(Single select)*: `High`, `Medium`, `Low`.
6. **`Estimate`** *(Number)*: Số giờ công kỳ vọng ($E$) theo phương pháp PERT (`02_bang_uoc_luong_pert_wbs.md`).
7. **`Start Date`** & **`Target Date`** *(Date)*: Ngày bắt đầu và ngày mục tiêu hoàn thành theo lịch trình 12 tuần (`2026-12-12` → `2027-03-05`).

### 4.2. Ba khung nhìn bắt buộc (Views)
- **View 1 – `Table`:** Hiển thị đầy đủ các cột `Title`, `Assignees`, `Status`, `Milestone`, `Labels`, `Priority`, `Estimate`, `Start Date`, `Target Date`; thiết lập nhóm (`Group by`) theo **`Milestone`** (hoặc `Phase`).
- **View 2 – `Board`:** Bảng Kanban nhóm theo trường **`Status`** (`Todo`, `In Progress`, `In Review`, `Done`).
- **View 3 – `Roadmap`:** Biểu đồ tiến độ theo cặp trường **`Start Date`** và **`Target Date`** trải dài 12 tuần.

---

## 5. Biểu Mẫu Mô Tả Issue Chuẩn (Issue Template)

Toàn bộ Issue tạo mới trên kho `Hson2509/project-qldacnttt` áp dụng thống nhất mẫu 5 phần sau:

```markdown
### 1. Mã WBS
- **Mã gói công việc:** WBS-x.y.z
- **Milestone / Giai đoạn:** `1.1` / `1.2` / `1.3` / `1.4` / `1.5` / `1.6`

### 2. Mô tả công việc
- Trình bày ngắn gọn nội dung cần thực hiện theo Từ điển WBS (`03_wbs_phan_ra_cong_viec.md`).

### 3. Sản phẩm đầu ra (Deliverable)
- Đường dẫn tệp / module bàn giao dự kiến trong nhánh `nhom02-66httt1`.

### 4. Phụ thuộc công việc
- `Depends on #<id>` *(ghi rõ mã Issue tiền đề nếu có; ghi "Không có" nếu độc lập)*.

### 5. Tiêu chí nghiệm thu (Acceptance Criteria)
- [ ] Tiêu chí kiểm tra định lượng / chất lượng số 1
- [ ] Tiêu chí kiểm tra định lượng / chất lượng số 2
- [ ] Đã đẩy kết quả lên nhánh `nhom02-66httt1` và được PM (`A`) duyệt
```

---


