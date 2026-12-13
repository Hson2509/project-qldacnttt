# Phân Công Nguồn Lực, Cân Bằng Tải Và Báo Cáo Xử Lý Issue / CR (Task 02)

- **Tên dự án NCKH:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Mã dự án:** `01-NCKH-CSE392`
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Giảng viên hướng dẫn:** ThS. Đỗ Cường
- **Người biên soạn tài liệu:** Nguyễn Quang Thực (MSV: `2451160834` - QA/Tester, `@quangthuc2312-collab`)
- **Người phê duyệt (`A`):** Nguyễn Hữu Hồng Sơn (MSV: `2451160823` - Nhóm trưởng / PM, `@Hson2509`)
- **Kho lưu trữ & GitHub Project đối chiếu:**
  - **Repository:** `Hson2509/project-qldacnttt` (nhánh `nhom02-66httt1`)
  - **GitHub Project (`Nhom_02`):** `https://github.com/users/Hson2509/projects/13`
  - **Tài liệu tham chiếu:** `02_bang_anh_xa_wbs_issues.md`, `../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md`, `../01-pham-vi-du-an/05_kiem_soat_pham_vi.md`

---

## 1. Bảng Cân Bằng Tải Nguồn Lực (Task 02)

Số liệu dưới đây được tổng hợp từ **18 gói WBS Cấp 3** (`1.1.1` – `1.6.3`, tương ứng 18 GitHub Issues [`#3`](https://github.com/Hson2509/project-qldacnttt/issues/3) – [`#20`](https://github.com/Hson2509/project-qldacnttt/issues/20)) trong khung **12 tuần** (`2026-12-12` → `2027-03-05`), đối chiếu giữa phương án sau cân bằng tải tại `03_danh_gia_va_can_bang_nguon_luc.md` và trạng thái thực tế trên `02_bang_anh_xa_wbs_issues.md`.

### 1.1. Bảng phân bổ giờ công & mức độ sử dụng nguồn lực của 5 thành viên

| STT | Thành viên (Vai trò / GitHub) | Các gói WBS & Mã Issue phụ trách (sau cân bằng tải) | Chi tiết giờ phân bổ (`E`) | Quỹ giờ khả dụng | Trước điều chỉnh (`E` / `Util %`) | Sau cân bằng (`E` / `Util %`) | Trạng thái tải |
| :-: | :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | **Nguyễn Hữu Hồng Sơn**<br>*(PM — `@Hson2509`)* | - **`1.1.1`** ([`#3`](https://github.com/Hson2509/project-qldacnttt/issues/3))<br>- **`1.1.2`** ([`#4`](https://github.com/Hson2509/project-qldacnttt/issues/4))<br>- **`1.2.1`** ([`#6`](https://github.com/Hson2509/project-qldacnttt/issues/6) — nhận từ Lâm, Lâm `C`)<br>- **`1.3.1`** ([`#9`](https://github.com/Hson2509/project-qldacnttt/issues/9) — phối hợp Thực)<br>- **`1.6.3`** ([`#20`](https://github.com/Hson2509/project-qldacnttt/issues/20) — chủ trì chính) | `14.0` + `9.0` + `19.0` + `10.0` + `33.0` = **`85.0h`** | `108.0h` | `56.0h` (`51.85%` — Dư tải) | **`85.0h` (`78.70%`)** | **Tối ưu** (`60%–85%`) |
| 2 | **Nguyễn Tuấn Dũng**<br>*(BA — `@nguyentuandung-coder`)* | - **`1.2.2`** ([`#7`](https://github.com/Hson2509/project-qldacnttt/issues/7))<br>- **`1.3.2`** ([`#10`](https://github.com/Hson2509/project-qldacnttt/issues/10))<br>- **`1.3.3`** ([`#11`](https://github.com/Hson2509/project-qldacnttt/issues/11) — chunking & metadata, phối hợp Lâm)<br>- **`1.6.2`** ([`#16`](https://github.com/Hson2509/project-qldacnttt/issues/16) — phối hợp Thực)<br>- *(Tham gia `R/C` gói `1.6.3` [`#20`](https://github.com/Hson2509/project-qldacnttt/issues/20))* | `27.0` + `31.0` + `14.0` + `11.0` = **`83.0h`** | `108.0h` | `81.0h` (`75.00%` — Tối ưu) | **`83.0h` (`76.85%`)** | **Tối ưu** (`60%–85%`) |
| 3 | **Nguyễn Đức Tùng Lâm**<br>*(AI/BE — `@ndtlam25012006-hue`)* | - **`1.2.3`** ([`#8`](https://github.com/Hson2509/project-qldacnttt/issues/8))<br>- **`1.3.3`** ([`#11`](https://github.com/Hson2509/project-qldacnttt/issues/11) — pipeline Embedding/Vector DB, phối hợp Dũng)<br>- **`1.4.1`** ([`#12`](https://github.com/Hson2509/project-qldacnttt/issues/12))<br>- **`1.4.2`** ([`#13`](https://github.com/Hson2509/project-qldacnttt/issues/13))<br>- **`1.4.3`** ([`#14`](https://github.com/Hson2509/project-qldacnttt/issues/14) — `/chat` & AI Agent, phối hợp Hùng) | `23.0` + `3.0` + `25.0` + `34.0` + `13.0` = **`98.0h`** | `126.0h` | `165.0h` (**`130.95%`** — Quá tải) | **`98.0h` (`77.78%`)** | **Tối ưu** (`60%–85%`) |
| 4 | **Giáp Văn Hùng**<br>*(FE/UI — `@hunggiap06`)* | - **`1.4.3`** ([`#14`](https://github.com/Hson2509/project-qldacnttt/issues/14) — CRUD endpoints & Swagger, phối hợp Lâm)<br>- **`1.5.1`** ([`#17`](https://github.com/Hson2509/project-qldacnttt/issues/17))<br>- **`1.5.2`** ([`#18`](https://github.com/Hson2509/project-qldacnttt/issues/18))<br>- **`1.5.3`** ([`#19`](https://github.com/Hson2509/project-qldacnttt/issues/19)) | `10.0` + `19.0` + `27.0` + `31.0` = **`87.0h`** | `108.0h` | `77.0h` (`71.30%` — Tối ưu) | **`87.0h` (`80.56%`)** | **Tối ưu** (`60%–85%`) |
| 5 | **Nguyễn Quang Thực**<br>*(QA — `@quangthuc2312-collab`)* | - **`1.1.3`** ([`#5`](https://github.com/Hson2509/project-qldacnttt/issues/5))<br>- **`1.3.1`** ([`#9`](https://github.com/Hson2509/project-qldacnttt/issues/9) — thu thập dữ liệu, phối hợp Sơn)<br>- **`1.6.1`** ([`#15`](https://github.com/Hson2509/project-qldacnttt/issues/15) — kiểm thử cuốn chiếu)<br>- **`1.6.2`** ([`#16`](https://github.com/Hson2509/project-qldacnttt/issues/16) — điều phối khảo sát, phối hợp Dũng)<br>- *(Đề xuất & theo dõi `[CR-01]` — [`#21`](https://github.com/Hson2509/project-qldacnttt/issues/21))* | `24.0` + `14.0` + `30.0` + `12.0` = **`80.0h`** | `108.0h` | `54.0h` (`50.00%` — Dư tải) | **`80.0h` (`74.07%`)** | **Tối ưu** (`60%–85%`) |
| | **TỔNG TOÀN NHÓM** | **18/18 gói WBS Cấp 3 (`1.1.1` – `1.6.3`)** | **`433.0h`** *(+65.0h dự phòng = 498.0h)* | **`558.0h`** | `433.0h` (`77.60%` — **Lệch 80.95%**) | **`433.0h` (`77.60%` — Lệch 6.49%)** | **0/5 người quá tải** |

### 1.2. Nhận xét mức độ cân bằng tải & đối chiếu đồng bộ thực tế trên GitHub Projects
1. **Hiệu quả cân bằng tải nguồn lực:**
   - **Xử lý triệt để quá tải:** Trước điều chỉnh, AI/BE (`@ndtlam25012006-hue`) quá tải nghiêm trọng ở mức `130.95%` (`165.0h / 126.0h`) trong khi PM (`51.85%`) và QA (`50.00%`) bị dư tải. Sau khi áp dụng *Resource Smoothing* (điều chuyển `67.0h` từ Lâm sang Sơn `+29.0h`, Thực `+26.0h`, Hùng `+10.0h`, Dũng `+2.0h`), toàn bộ **5/5 thành viên** đều nằm gọn trong vùng tối ưu **`74.07% – 80.56%`**.
   - **Thu hẹp chênh lệch tải:** Độ lệch Max–Min giảm từ **`80.95%`** xuống còn **`6.49%`** (`<= 20%`), tổng khối lượng cơ sở vẫn giữ nguyên **`433.0 giờ`** trên tổng quỹ **`558.0 giờ`** khả dụng.
   - **Giãn tải theo thời gian (*Resource Leveling*):** Đẩy sớm Wireframe `1.5.1` (`#17`) sang Tuần 4–5 giúp giảm tải M3 cho FE/UI (`@hunggiap06`); khởi động `1.3.1` (`#9`) từ Tuần 3 và áp dụng kiểm thử cuốn chiếu (*Shift-left Testing*) ở `1.6.1` (`#15`) từ Tuần 8–10 giúp tránh dồn ứ công việc vào giai đoạn M4.
2. **Lưu ý rà soát đồng bộ `Assignees` & trường dữ liệu trên GitHub Projects (`Nhom_02`):**
   - Đối chiếu bảng ánh xạ tại `02_bang_anh_xa_wbs_issues.md`, một số Issue trên GitHub hiện chưa phản ánh đầy đủ `Assignees` sau cân bằng tải: Issue `#6` (`1.2.1`) và `#9` (`1.3.1`) đang gán `@ndtlam25012006-hue` (cần điều chỉnh sang `@Hson2509` cho `#6` và `@quangthuc2312-collab`, `@Hson2509` cho `#9`); Issue `#12` (`1.4.1`) đang gán `@hunggiap06` (cần chuyển về `@ndtlam25012006-hue`); Issue `#11` (`1.3.3`) và `#16` (`1.6.2`) cần bổ sung đồng thực hiện (`@nguyentuandung-coder` ở `#11` và `@quangthuc2312-collab` ở `#16`).
   - Ngoài ra, Issue `#9` (`1.3.1`) và `#17` (`1.5.1`) cần được gắn vào Project `Nhom_02`, Issue `#13` (`1.4.2`) cần sửa `Target Date` thành `2027-02-12`, và đóng/dọn 2 Issue thử nghiệm/trùng lặp (`#1`, `#2`) để danh sách khớp chuẩn 18 gói WBS.

---

## 2. Báo Cáo Chi Tiết 2 Issue Mô Phỏng

Nhằm kiểm chứng quy trình vận hành khép kín trên kho `Hson2509/project-qldacnttt` và GitHub Project `Nhom_02`, QA tổng hợp chi tiết vòng đời của 02 Issue mô phỏng trọng tâm:

### 2.1. Issue mô phỏng vòng đời công việc (`#7` — `WBS-1.2.2`: Thu thập yêu cầu & viết đặc tả SRS)
- **Đường dẫn Issue:** [`https://github.com/Hson2509/project-qldacnttt/issues/7`](https://github.com/Hson2509/project-qldacnttt/issues/7)
- **Thông số thiết lập:** Milestone `1.2 Nghiên cứu tổng quan và Phân tích yêu cầu` · Assignee `@nguyentuandung-coder` (BA) · Labels/Priority `type:docs` · `Medium` · Phụ thuộc `Depends on #3` · `Estimate: 27.0 giờ` · `Start Date: 2026-12-19` → `Target Date: 2027-01-01`.
- **Chi tiết từng bước vòng đời:**
  1. **Bước 1 — Khởi tạo (`Todo`):** Issue `#7` được tạo theo đúng Issue Template 5 phần, gắn đủ Milestone `1.2`, Label `type:docs`, Priority `Medium`, `Estimate: 27`, cặp ngày `2026-12-19` → `2027-01-01` và danh sách Tiêu chí nghiệm thu (*Acceptance Criteria*) cho 2 nhóm đối tượng (THPT & Sinh viên) cùng 3 luồng nghiệp vụ cốt lõi.
  2. **Bước 2 — Đang thực hiện (`In progress`):** Khi BA (`@nguyentuandung-coder`) bắt đầu khảo sát nhu cầu và soạn thảo đặc tả SRS, thẻ Issue `#7` được kéo sang cột `In progress` trên Project `Nhom_02` *(trạng thái ghi nhận hiện tại trên GitHub Project)*.
  3. **Bước 3 — Liên kết Commit (`Refs #7`):** Trong quá trình cập nhật tài liệu SRS hoặc bảng ánh xạ truy vết trên nhánh `nhom02-66httt1`, thành viên gắn từ khóa `Refs #7` vào commit message để GitHub tự động liên kết lịch sử thay đổi về Issue:
     ```bash
     git commit -m "docs(nhom02-66httt1): [task02] cap nhat bang anh xa WBS-1.2.2 sang issue (Refs #7)"
     ```
  4. **Bước 4 — Chờ duyệt (`In review/Testing`):** Sau khi hoàn thành dự thảo SRS và đẩy lên nhánh `nhom02-66httt1`, BA kéo thẻ `#7` sang cột `In review/Testing` để AI/BE (`@ndtlam25012006-hue`), FE/UI (`@hunggiap06`), QA (`@quangthuc2312-collab`) rà soát góp ý (`C`) và PM (`@Hson2509`) thẩm định (`A`).
  5. **Bước 5 — Hoàn thành (`Done` / `Closed`):** PM kiểm tra toàn bộ Tiêu chí nghiệm thu (không mâu thuẫn với `02_tuyen_bo_pham_vi.md`, đủ yêu cầu chức năng/phi chức năng `< 6 giây`), đánh dấu hoàn tất `- [x]` trên checklist của Issue `#7` và chuyển thẻ sang `Done` (`Closed`).

### 2.2. Issue mô phỏng yêu cầu thay đổi phạm vi (`#21` — `[CR-01]`)
- **Đường dẫn Issue:** [`https://github.com/Hson2509/project-qldacnttt/issues/21`](https://github.com/Hson2509/project-qldacnttt/issues/21)
- **Thông số thiết lập:** Tiêu đề `[CR-01] Yêu cầu thay đổi/bổ sung phạm vi kiểm thử và đối chiếu dữ liệu phục vụ đánh giá hệ thống` · Nhãn `type:change-request` · Gói WBS liên quan `1.1.3` / `1.6.1` / `1.6.2` · Người đề xuất `@quangthuc2312-collab` · Người xử lý/đóng `@Hson2509`.
- **Chi tiết từng bước vòng đời:**
  1. **Bước 1 — Khởi tạo (`Todo`):** QA (`@quangthuc2312-collab`) tạo Issue `#21` trên kho `Hson2509/project-qldacnttt`, gắn nhãn `type:change-request`, liên kết 3 gói WBS chịu ảnh hưởng (`1.1.3` / `1.6.1` / `1.6.2`) và đặt ở trạng thái `Todo` *(Chờ PM xử lý)*.
  2. **Bước 2 — Tiếp nhận & đánh giá (`Todo` → `In progress` / `In review/Testing`):** PM (`@Hson2509`) tiếp nhận Issue `#21`, kéo sang `In progress` để phân tích tác động của `CR-01` đến phạm vi, tiến độ và khối lượng kiểm thử/đối chiếu dữ liệu; sau đó chuyển sang `In review/Testing` để rà soát phương án điều chỉnh cùng QA và các thành viên liên quan.
  3. **Bước 3 — Quyết định & cập nhật (`In review/Testing` → `Done`):** PM (`@Hson2509`) chốt quyết định phê duyệt/từ chối/hoãn trên Issue `#21`, đồng bộ tài liệu kiểm soát phạm vi (`05_kiem_soat_pham_vi.md`) và các Issue WBS liên quan (`#5`, `#15`, `#16`), rồi chuyển thẻ sang `Done` (`Closed`).
  4. **Bước 4 — Liên kết commit (`Refs #21`):** Mọi commit cập nhật tài liệu phạm vi, kế hoạch kiểm thử hoặc bảng theo dõi liên quan đến `CR-01` trên nhánh `nhom02-66httt1` sử dụng cú pháp tham chiếu chuẩn `Refs #21`:
     ```bash
     git commit -m "docs(nhom02-66httt1): [task02] cap nhat theo doi xu ly CR-01 (Refs #21)"
     ```

---

## 3. Báo Cáo Chi Tiết Xử Lý Issue Change Request (`[CR-01]` — `#21`)

### 3.1. Hồ sơ ghi nhận Change Request `[CR-01]`

| Hạng mục | Thông tin chi tiết |
| :--- | :--- |
| **Mã Change Request** | `CR-01` |
| **Mã Issue trên GitHub** | [`#21`](https://github.com/Hson2509/project-qldacnttt/issues/21) *(Kho `Hson2509/project-qldacnttt`)* |
| **Tiêu đề Issue** | `[CR-01] Yêu cầu thay đổi/bổ sung phạm vi kiểm thử và đối chiếu dữ liệu phục vụ đánh giá hệ thống` |
| **Nhãn (`Label`)** | `type:change-request` |
| **Gói WBS liên quan** | `1.1.3` ([`#5`](https://github.com/Hson2509/project-qldacnttt/issues/5)) · `1.6.1` ([`#15`](https://github.com/Hson2509/project-qldacnttt/issues/15)) · `1.6.2` ([`#16`](https://github.com/Hson2509/project-qldacnttt/issues/16)) |
| **Người đề xuất** | `@quangthuc2312-collab` *(Nguyễn Quang Thực — QA/Tester)* |
| **Người xử lý / phê duyệt / đóng** | `@Hson2509` *(Nguyễn Hữu Hồng Sơn — PM)* |
| **Trạng thái hiện tại** | **`Todo`** *(`Open` — Chờ PM `@Hson2509` xem xét và ra quyết định)* |

### 3.2. Phân tích tác động sơ bộ từ phía QA
Tham chiếu quy trình 5 bước xử lý CR tại `../01-pham-vi-du-an/05_kiem_soat_pham_vi.md`:
- **Phạm vi công việc chịu ảnh hưởng:**
  - `1.1.3` (`#5` — `24.0h`): Bổ sung đầu mục rà soát tính khớp dữ liệu và phạm vi kiểm thử vào kiểm tra định kỳ hằng tuần.
  - `1.6.1` (`#15` — `30.0h`): Mở rộng kịch bản kiểm thử và đối chiếu dữ liệu đầu ra giữa tập dữ liệu sạch (`>= 5.000` mẫu, `>= 15` ngành), kết quả truy xuất Vector DB / AI Agent với các chỉ tiêu đánh giá hệ thống.
  - `1.6.2` (`#16` — `23.0h`): Điều chỉnh tiêu chí đối chiếu số liệu khảo sát thực nghiệm (`>= 50` người dùng, mức hài lòng `>= 80%`) phục vụ đánh giá tổng thể.
- **Đánh giá sơ bộ tiến độ & nguồn lực:** Nếu được phân loại ở **Mức 1 (Nhỏ)** hoặc **Mức 2 (Trung bình)** trong ngưỡng hấp thụ của quỹ dự phòng (`+65.0h` = `15% E`), nhóm có thể giữ nguyên mốc tổng 12 tuần (`2027-03-05`) mà không làm trễ hạn bàn giao `1.6.3` (`#20`).

### 3.3. Các bước & đề xuất xử lý tiếp theo
1. **Tiếp nhận & phân cấp thẩm quyền (PM `@Hson2509` — Hạn khuyến nghị: 24–48 giờ):**
   - Chuyển Issue `#21` từ `Todo` → `In progress` trên Project `Nhom_02`.
   - Xác định cấp độ CR theo Ma trận CCB (Mức 1: PM duyệt trực tiếp trong 24h; Mức 2: Hội đồng CCB nội bộ 5 thành viên duyệt trong 48h).
2. **Đánh giá tác động kỹ thuật & giờ công (QA `@quangthuc2312-collab` chủ trì cùng BA `@nguyentuandung-coder` & AI/BE `@ndtlam25012006-hue`):**
   - Lượng hóa số test case / tiêu chí đối chiếu dữ liệu bổ sung và kiểm tra xem `Estimate` của `1.1.3` (`24.0h`), `1.6.1` (`30.0h`), `1.6.2` (`23.0h`) có cần điều chỉnh hay giữ nguyên trong phạm vi cân bằng tải hiện tại.
   - Chuyển Issue `#21` sang `In review/Testing` sau khi hoàn tất phần bình luận phân tích tác động.
3. **Ra quyết định & cập nhật hồ sơ đồng bộ (PM `@Hson2509`):**
   - Ghi nhận quyết định chính thức (`Approved` / `Rejected` / `Deferred`) trực tiếp trên Issue `#21`.
   - Nếu `Approved`: cập nhật dòng ghi nhận `CR-01` vào Mục 6 (*Change Request Log*) của `../01-pham-vi-du-an/05_kiem_soat_pham_vi.md`, cập nhật checklist nghiệm thu tại `#5`, `#15`, `#16` và bảng `02_bang_anh_xa_wbs_issues.md` (commit kèm `Refs #21`).
4. **Xác minh hoàn tất & đóng Issue (QA `@quangthuc2312-collab` & PM `@Hson2509`):**
   - QA kiểm tra chéo tài liệu và các Issue liên quan đã được cập nhật nhất quán trên nhánh `nhom02-66httt1`; PM chuyển Issue `#21` sang `Done` (`Closed`).
