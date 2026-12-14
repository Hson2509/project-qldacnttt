# Kiểm Soát Phạm Vi Và Quản Lý Thay Đổi Phạm Vi Dự Án

- **Tên đề tài NCKH:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Mã dự án:** `01-NCKH-CSE392`
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Giảng viên hướng dẫn:** Đỗ Cường
- **Người biên soạn & phụ trách chính:** Nguyễn Quang Thực (MSV: 2451160834 - QA/Tester & Kiểm soát hồ sơ, phụ trách gói WBS `1.1.3`)
- **Người phê duyệt (`A`):** Nguyễn Hữu Hồng Sơn (MSV: 2451160823 - Nhóm trưởng / PM)

---

## 1. Mục Tiêu Và Đường Cơ Sở Phạm Vi (Scope Baseline)

### 1.1. Mục tiêu của kiểm soát phạm vi
Quy trình kiểm soát phạm vi nhằm đảm bảo toàn bộ hoạt động nghiên cứu và phát triển của nhóm `nhom02-66httt1` bám sát phạm vi đã cam kết trong khung thời gian **12 tuần** với đội ngũ **05 thành viên**:
- Ngăn chặn tình trạng **phình phạm vi (Scope Creep)** — tự ý thêm tính năng, mở rộng nguồn dữ liệu hoặc thay đổi yêu cầu ngoài kế hoạch khi chưa đánh giá tác động.
- Đảm bảo mọi điều chỉnh về yêu cầu nghiệp vụ, kiến trúc AI Agent, tập dữ liệu hay giao diện đều được thẩm định minh bạch, có cơ sở kỹ thuật và được phê duyệt đúng thẩm quyền.
- Duy trì tính nhất quán giữa hồ sơ quản lý dự án, mã nguồn trên nhánh `nhom02-66httt1` và sản phẩm nghiệm thu NCKH.

### 1.2. Các thành phần cấu thành Đường cơ sở phạm vi (Scope Baseline)
Đường cơ sở phạm vi của dự án được cố định bởi 03 tài liệu chuẩn trong thư mục `01-pham-vi-du-an/`:

| Thành phần | Tài liệu tham chiếu | Nội dung cốt lõi được khóa làm chuẩn đối chiếu |
| :--- | :--- | :--- |
| **1. Tuyên bố phạm vi & Mục tiêu SMART** | `01_tong_quan_va_muc_tieu.md`<br>`02_tuyen_bo_pham_vi.md` | - **3 luồng nghiệp vụ cốt lõi:** (1) Dashboard tra cứu & trực quan hóa xu hướng ngành nghề; (2) Khảo sát hồ sơ năng lực/sở thích cá nhân cho HS THPT & Sinh viên; (3) Hỏi – đáp và gợi ý lộ trình học tập/kỹ năng qua AI Agent.<br>- **Chỉ tiêu định lượng:** Tập dữ liệu sạch **>= 5.000 mẫu** bao phủ **>= 15 nhóm ngành nghề**; phản hồi AI trung bình **< 6 giây/truy vấn**; khảo sát thực nghiệm trên **>= 50 người dùng** với mức hài lòng **>= 80%**. |
| **2. Cấu trúc phân rã công việc (WBS)** | `03_wbs_phan_ra_cong_viec.md` | **06 nhánh công việc cấp 2** (`1.1` đến `1.6`) và **18 gói công việc cấp 3** (`1.1.1` đến `1.6.3`) kèm đầu ra dự kiến tại Từ điển WBS. |
| **3. Ma trận phân công trách nhiệm (RACI)** | `04_raci.md` | Xác định duy nhất **01 người chịu trách nhiệm phê duyệt (`A`)** là PM Nguyễn Hữu Hồng Sơn và vai trò `R/C/I` của từng thành viên trên 18 gói WBS. |

### 1.3. Ranh giới ngoài phạm vi (Out-of-Scope) cần bảo vệ
Mọi đề xuất liên quan đến các hạng mục sau mặc định **nằm ngoài phạm vi dự án** và sẽ bị từ chối hoặc hoãn sang giai đoạn phát triển sau NCKH (trừ khi có Change Request cấp cao được Giảng viên hướng dẫn phê duyệt):
- Xây dựng ứng dụng di động native (iOS/Android) hoặc ứng dụng desktop riêng biệt (dự án chỉ phát triển Web Prototype responsive).
- Tích hợp cổng thanh toán, mô hình thu phí thuê bao, hệ thống quản trị đa vai trò phức tạp cho nhà trường/doanh nghiệp.
- Thu thập dữ liệu cá nhân nhạy cảm hoặc dữ liệu tuyển dụng từ các nền tảng cấm thu thập tự động/vi phạm bản quyền.
- Thay thế vai trò tư vấn tuyển sinh chính thức của cơ sở giáo dục hoặc cam kết bảo đảm việc làm cho người dùng.

---

## 2. Cơ Cấu Thẩm Quyền Phê Duyệt Thay Đổi (Change Control Board - CCB)

Để xử lý linh hoạt theo quy mô thay đổi nhưng vẫn giữ chặt kỷ luật tiến độ 12 tuần, quyền thẩm định và phê duyệt được phân thành **03 cấp độ**:

| Cấp độ thay đổi | Tiêu chí nhận diện | Tác động dự kiến | Thẩm quyền thẩm định & phê duyệt | Thời hạn xử lý tối đa |
| :--- | :--- | :--- | :--- | :---: |
| **Mức 1 – Nhỏ (Minor)** | Điều chỉnh chi tiết kỹ thuật nội bộ, giao diện UI nhỏ, tinh chỉnh prompt/tham số trong phạm vi 1 gói WBS cấp 3. | Không làm thay đổi mục tiêu SMART, không trễ cột mốc tuần, không phát sinh gói WBS mới. | - **Kiểm tra & ghi nhận:** QA (`Nguyễn Quang Thực`)<br>- **Phê duyệt:** PM (`Nguyễn Hữu Hồng Sơn`) | **24 giờ** |
| **Mức 2 – Trung bình (Moderate)** | Thay đổi API contract giữa Backend & Frontend, điều chỉnh cấu trúc dữ liệu/nguồn dữ liệu hoặc phân bổ lại nhân lực giữa các gói WBS cấp 3. | Ảnh hưởng từ 02 thành viên/module trở lên hoặc làm dịch chuyển lịch trình nội bộ dưới 01 tuần (vẫn giữ mốc tổng 12 tuần). | **Hội đồng CCB nội bộ nhóm:** PM (Chủ trì/`A`), QA (Thư ký kiểm soát/`R`), BA (`Nguyễn Tuấn Dũng`), AI/BE (`Nguyễn Đức Tùng Lâm`), FE/UI (`Giáp Văn Hùng`). | **48 giờ** |
| **Mức 3 – Lớn (Major)** | Thêm/bớt luồng nghiệp vụ cốt lõi, thay đổi mục tiêu định lượng (`< 15` ngành, `< 5.000` mẫu, `< 50` người khảo sát), thêm/xóa gói WBS cấp 2–3 hoặc kéo dài tiến độ vượt quá 12 tuần. | Thay đổi trực tiếp Đường cơ sở phạm vi đã báo cáo. | Nhóm họp phân tích tác động và trình **Giảng viên hướng dẫn (ThS. Đỗ Cường)** xem xét, phê duyệt chính thức. | **3 – 5 ngày** |

---

## 3. Quy Trình 5 Bước Xử Lý Yêu Cầu Thay Đổi (Change Request - CR)

Mọi thay đổi phát sinh trong quá trình thực hiện phải tuân thủ quy trình 5 bước khép kín dưới đây:

```mermaid
flowchart LR
    B1["Bước 1: Đề xuất CR<br/>(Người đề xuất lập phiếu)"] --> B2["Bước 2: Phân tích tác động<br/>(QA + BA + Dev đánh giá)"]
    B2 --> B3{"Bước 3: Thẩm định<br/>& Phê duyệt (CCB)"}
    B3 -- "Phê duyệt (Approved)" --> B4["Bước 4: Cập nhật Baseline<br/>& Triển khai thực hiện"]
    B3 -- "Từ chối / Hoãn" --> B5A["Cập nhật Change Log<br/>& Đóng CR"]
    B4 --> B5B["Bước 5: QA Xác minh<br/>& Đóng CR"]
```

### Chi tiết từng bước thực hiện

#### Bước 1: Tiếp nhận và lập phiếu đề xuất thay đổi (Submit CR)
- **Người thực hiện:** Bất kỳ thành viên nào trong nhóm (`nhom02-66httt1`) hoặc tiếp nhận từ phản hồi của Giảng viên hướng dẫn / người dùng khảo sát.
- **Hành động:** Điền đầy đủ thông tin vào **Biểu mẫu đề xuất thay đổi (Mục 5)**, nêu rõ gói WBS liên quan và lý do cần thay đổi, gửi cho QA (`Nguyễn Quang Thực`) để cấp mã theo dõi (`CR-XXX`).
- **Đầu ra:** Phiếu đề xuất thay đổi ở trạng thái `Đang xem xét`.

#### Bước 2: Sàng lọc và phân tích tác động (Impact Analysis)
- **Người thực hiện:** QA (`Nguyễn Quang Thực`) chủ trì phối hợp với BA (`Nguyễn Tuấn Dũng`) và trưởng mảng kỹ thuật liên quan (`Nguyễn Đức Tùng Lâm` / `Giáp Văn Hùng`).
- **Nội dung phân tích bắt buộc trên 04 khía cạnh:**
  1. **Tác động phạm vi (WBS):** Có làm thêm/bớt gói công việc hoặc thay đổi đầu ra trong Từ điển WBS không?
  2. **Tác động tiến độ:** Làm chậm bao nhiêu ngày so với kế hoạch 12 tuần? Có ảnh hưởng đường găng (Critical Path) không?
  3. **Tác động kỹ thuật & chất lượng:** Ảnh hưởng đến kiến trúc RAG/AI Agent, schema CSDL, API contract hoặc độ ổn định của prototype không?
  4. **Tác động rủi ro:** Phát sinh rủi ro mới nào (quá tải thành viên, thiếu dữ liệu, chi phí LLM API tăng, lỗi tích hợp)?
- **Đầu ra:** Báo cáo đánh giá tác động đính kèm trên phiếu CR và phân loại mức độ (Mức 1, 2 hoặc 3).

#### Bước 3: Thẩm định và ra quyết định (Review & Approval)
- **Người thực hiện:** Theo phân cấp thẩm quyền CCB tại Mục 2 (PM hoặc Hội đồng nhóm hoặc Giảng viên hướng dẫn).
- **Các trạng thái quyết định hợp lệ:**
  - `Đã duyệt (Approved)`: Chấp thuận triển khai theo phương án đã phân tích.
  - `Từ chối (Rejected)`: Không thực hiện do vượt quá năng lực, gây trễ hạn hoặc đi ngược mục tiêu NCKH.
  - `Hoãn (Deferred)`: Ghi nhận là hướng phát triển mở rộng sau khi nghiệm thu học phần CSE392.
- **Nguyên tắc:** Không thành viên nào được phép tự ý viết code hoặc sửa tài liệu theo yêu cầu mới trước khi phiếu CR chuyển sang trạng thái `Đã duyệt`.

#### Bước 4: Cập nhật Đường cơ sở và triển khai (Baseline Update & Implementation)
- **Người thực hiện:** PM/BA/QA cập nhật đồng bộ tài liệu phạm vi; thành viên `R` tương ứng triển khai công việc.
- **Hành động:**
  - Nếu thay đổi làm biến động phạm vi/công việc, cập nhật lại phiên bản mới cho các tệp `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci.md`.
  - Cập nhật thẻ công việc trên bảng theo dõi (Trello/Notion) và triển khai thay đổi trên nhánh `nhom02-66httt1` theo đúng quy chuẩn commit của học phần (`feat(nhom02-66httt1): ...` hoặc `docs(nhom02-66httt1): ...`).

#### Bước 5: Xác minh đầu ra, nghiệm thu và đóng CR (Verification & Closure)
- **Người thực hiện:** QA (`Nguyễn Quang Thực`) kiểm tra thực tế; PM (`Nguyễn Hữu Hồng Sơn`) xác nhận đóng.
- **Hành động:** Kiểm thử lại chức năng hoặc rà soát tài liệu vừa điều chỉnh để bảo đảm không làm hỏng các luồng nghiệp vụ hiện có (Regression Check). Ghi nhận kết quả cuối cùng vào **Sổ theo dõi thay đổi phạm vi (Mục 6)** và chuyển trạng thái CR sang `Đã đóng`.

---

## 4. Giám Sát Phạm Vi, Phòng Chống Scope Creep Và Nghiệm Thu (Validate Scope)

### 4.1. Cơ chế giám sát định kỳ (Control Scope)
1. **Rà soát hằng tuần (Weekly Scope Check):** Trong buổi họp tuần thuộc gói WBS `1.1.3`, QA (`Nguyễn Quang Thực`) và PM (`Nguyễn Hữu Hồng Sơn`) đối chiếu tiến độ thực tế trên GitHub / bảng công việc với 18 gói WBS để phát hiện sớm các tác vụ phát sinh ngoài kế hoạch.
2. **Kiểm soát qua Pull Request / Commit:** Mọi phần mã nguồn hoặc tài liệu đẩy lên nhánh `nhom02-66httt1` phải ánh xạ được về một mã WBS (`1.1.1` – `1.6.3`) hoặc một mã `CR-XXX` đã duyệt.
3. **Danh sách dấu hiệu cảnh báo sớm Scope Creep:**
   - Thêm mới màn hình, biểu đồ hoặc luồng chat ngoài 03 luồng nghiệp vụ cốt lõi khi chưa hoàn thành MVP.
   - Mở rộng thu thập dữ liệu vượt quá 15 nhóm ngành mục tiêu trong khi dữ liệu cốt lõi chưa được làm sạch đạt chuẩn `>= 5.000` bản ghi.
   - Chạy theo các kỹ thuật AI phức tạp (ví dụ: fine-tune mô hình nặng, tích hợp giọng nói/avatar) gây chậm mốc tích hợp RESTful API và kiểm thử.
   - Thay đổi thiết kế UI/UX liên tục sau khi đã chốt Wireframe ở gói `1.5.1`.

### 4.2. Tiêu chí nghiệm thu phạm vi sản phẩm (Validate Scope / Definition of Done)
Một gói công việc WBS chỉ được PM (`A`) ký xác nhận hoàn thành phạm vi khi thỏa mãn đầy đủ các tiêu chí sau:

| Nhóm đầu ra | Gói WBS liên quan | Tiêu chí xác nhận hoàn thành phạm vi (DoD) | Người xác minh |
| :--- | :---: | :--- | :--- |
| **Hồ sơ phạm vi & SRS** | `1.1.1`, `1.2.2`, `1.2.3` | Tài liệu đầy đủ cấu trúc, không mâu thuẫn giữa Mục tiêu – WBS – RACI – SRS, được 5/5 thành viên thống nhất. | PM & BA |
| **Dữ liệu & Vector DB** | `1.3.1` – `1.3.3` | Đạt tối thiểu **5.000 bản ghi sạch**, gán nhãn đủ **>= 15 nhóm ngành**, không trùng lặp dữ liệu rác, Vector DB truy xuất được ngữ nghĩa. | BA & AI/BE |
| **AI Agent & Backend API** | `1.4.1` – `1.4.3` | Hỗ trợ đủ 02 đối tượng (THPT & Sinh viên), trả lời có dẫn nguồn từ dữ liệu, thời gian phản hồi trung bình **< 6 giây**, có tài liệu Swagger/OpenAPI. | AI/BE & QA |
| **Giao diện Web Frontend** | `1.5.1` – `1.5.3` | Hiển thị đầy đủ Dashboard biểu đồ xu hướng, biểu mẫu hồ sơ cá nhân và khung chat AI; kết nối thông suốt Backend trên máy tính & di động. | FE/UI & QA |
| **Kiểm thử & Thực nghiệm NCKH** | `1.6.1` – `1.6.3` | **100% test case** chức năng cốt lõi đạt (`Pass`), khảo sát đủ **>= 50 người dùng** (hài lòng **>= 80%**), hoàn thiện báo cáo & slide NCKH. | QA & PM |

---

## 5. Biểu Mẫu Đề Xuất Thay Đổi Phạm Vi (Change Request Form)

Khi có nhu cầu thay đổi phạm vi, thành viên sao chép biểu mẫu dưới đây để trình duyệt:

```markdown
### PHIẾU ĐỀ XUẤT THAY ĐỔI PHẠM VI (CHANGE REQUEST)

- **Mã CR:** CR-___
- **Ngày đề xuất:** DD/MM/YYYY
- **Người đề xuất:** [Họ và tên - Vai trò]
- **Gói WBS bị ảnh hưởng:** [Ví dụ: 1.3.2, 1.4.2...]
- **Mức độ đề xuất:** [ ] Mức 1 (Nhỏ)  |  [ ] Mức 2 (Trung bình)  |  [ ] Mức 3 (Lớn)

#### 1. Mô tả nội dung thay đổi
- **Hiện trạng theo Baseline:** ...
- **Nội dung đề xuất điều chỉnh:** ...

#### 2. Lý do và sự cần thiết
- ...

#### 3. Phân tích tác động (Do QA/BA/Dev phối hợp đánh giá)
- **Tác động đến Phạm vi (WBS / Deliverables):** ...
- **Tác động đến Tiến độ (12 tuần):** [Không đổi / Trễ ... ngày]
- **Tác động đến Kỹ thuật & Chất lượng:** ...
- **Rủi ro phát sinh & Biện pháp giảm thiểu:** ...

#### 4. Phương án thay thế (nếu CR bị từ chối)
- ...

#### 5. Phê duyệt của CCB
- **Quyết định:** [ ] Phê duyệt (Approved)  |  [ ] Từ chối (Rejected)  |  [ ] Hoãn (Deferred)
- **Người phê duyệt:** [Nguyễn Hữu Hồng Sơn / ThS. Đỗ Cường]
- **Ngày quyết định:** DD/MM/YYYY
- **Ghi chú điều kiện kèm theo (nếu có):** ...
```

---

## 6. Sổ Theo Dõi Thay Đổi Phạm Vi (Change Request Log)

Nhật ký này do **Nguyễn Quang Thực (QA/Tester)** lưu giữ và cập nhật xuyên suốt 12 tuần thực hiện dự án:

| Mã CR | Ngày gửi | Người đề xuất | Gói WBS liên quan | Tóm tắt nội dung thay đổi | Mức độ | Trạng thái | Người phê duyệt | Ngày đóng & Ghi chú |
| :---: | :---: | :--- | :---: | :--- | :---: | :---: | :--- | :--- |
| `CR-000` | — | Nguyễn Hữu Hồng Sơn (PM) | `1.1.1` – `1.6.3` | Khóa Đường cơ sở phạm vi (Scope Baseline) phiên bản 1.0 gồm các tài liệu `01` đến `05`. | Chuẩn gốc | `Đã duyệt` | Nguyễn Hữu Hồng Sơn | Gốc đối chiếu toàn dự án. |
| `CR-001` *(Mẫu minh họa)* | — | Nguyễn Đức Tùng Lâm (AI/BE) | `1.3.1`, `1.3.2` | Bổ sung nguồn dữ liệu báo cáo nhân lực công khai để bù thiếu hụt mẫu cho 02 nhóm ngành mới nổi. | Mức 2 | `Mẫu tham khảo` | Hội đồng CCB / PM | *Dòng mẫu hướng dẫn cách ghi nhận CR khi phát sinh thực tế.* |
| `CR-01` | 14/12/2026 | Nguyễn Quang Thực (QA) | `1.1.3`, `1.6.1`, `1.6.2` | Bổ sung tiêu chí kiểm thử và đối chiếu dữ liệu (`>= 5.000` mẫu, `15` ngành, Vector DB) phục vụ đánh giá hệ thống (GitHub Issue `#21`). | Mức 1 | `Đã đóng (Approved)` | Nguyễn Hữu Hồng Sơn | 14/12/2026 — Giữ nguyên `Estimate` và mốc 12 tuần (`2027-03-05`). |
