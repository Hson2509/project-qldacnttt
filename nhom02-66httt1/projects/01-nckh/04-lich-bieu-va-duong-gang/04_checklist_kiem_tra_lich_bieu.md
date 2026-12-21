# Checklist Kiểm Tra, Đối Chiếu Lịch Biểu & Đường Găng (`S01` – `S15`) — Task 04

- **Tên dự án:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Mã dự án:** `01-NCKH-CSE392`
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Giảng viên hướng dẫn:** ThS. Đỗ Cường
- **Người thực hiện kiểm tra & đối chiếu (QA):** Nguyễn Quang Thực (MSV: `2451160834` - `@quangthuc2312-collab`)
- **Người phê duyệt (`A`):** Nguyễn Hữu Hồng Sơn (MSV: `2451160823` - Nhóm trưởng / PM, `@Hson2509`)
- **Ngày thực hiện rà soát:** `2026-12-21`
- **Bộ tài liệu được đối chiếu:**
  - [`01_quan_he_phu_thuoc_va_thoi_luong.md`](01_quan_he_phu_thuoc_va_thoi_luong.md) (Tệp `01` — Bước 0, 1, 2)
  - [`02_mang_cong_viec_va_duong_gang_cpm.md`](02_mang_cong_viec_va_duong_gang_cpm.md) (Tệp `02` — Bước 3, 4, 5)
  - [`03_bieu_do_gantt_va_toi_uu_tien_do.md`](03_bieu_do_gantt_va_toi_uu_tien_do.md) (Tệp `03` — Bước 6, 7, 8)
  - [`images/roadmap_baseline.png`](images/roadmap_baseline.png) (Ảnh chụp GitHub Projects Roadmap View)
  - Tham chiếu TH3 & TH2: [`02_bang_uoc_luong_pert_wbs.md`](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md), [`03_danh_gia_va_can_bang_nguon_luc.md`](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md), [`04_checklist_kiem_tra_uoc_luong.md`](../03-uoc-luong-nguon-luc/04_checklist_kiem_tra_uoc_luong.md), [`02_bang_anh_xa_wbs_issues.md`](../02-github-projects/02_bang_anh_xa_wbs_issues.md), [`danhsachnhom.md`](../../../danhsachnhom.md)

---

## 1. Bảng Tự Kiểm Tra 15 Tiêu Chí (`S01` – `S15`)

- **Tổng số tiêu chí đánh giá:** `15 / 15` (`S01` – `S15`)
- **Kết quả tổng hợp hiện tại:** **`11 PASS`** · **`04 WARN`** · **`0 FAIL`**

| Mã | Tiêu chí kiểm tra chất lượng lịch biểu | Đạt? | Trạng thái | Minh chứng / Vị trí đối chiếu | Ghi chú kiểm tra chi tiết |
| :---: | :--- | :---: | :---: | :--- | :--- |
| **S01** | `100%` gói WBS Cấp 3 In-Scope có mặt trong bảng quy đổi Duration và bảng CPM; không chứa Out-of-Scope. | `[x]` | **`PASS`** | [`01` (L57–L78, L89–L110)](01_quan_he_phu_thuoc_va_thoi_luong.md#L57-L110); [`02` (L31–L50)](02_mang_cong_viec_va_duong_gang_cpm.md#L31-L50); [`03` (L59–L78, L135–L154)](03_bieu_do_gantt_va_toi_uu_tien_do.md#L59-L78) | Bao phủ đủ **18/18 gói WBS Cấp 3** (`1.1.1`–`1.6.3`, `#3`–`#20`), tổng nỗ lực gốc `433.0h` khớp TH3; không có hạng mục Out-of-Scope. |
| **S02** | Quy đổi Effort $E$ sang Duration dùng quỹ giờ khả dụng thực tế (không chia cho `8h/ngày` toàn thời gian). | `[!]` | **`WARN`** | [`01` (L45–L78)](01_quan_he_phu_thuoc_va_thoi_luong.md#L45-L78); [`02` (L16–L50)](02_mang_cong_viec_va_duong_gang_cpm.md#L16-L50); [`03_danh_gia...md`](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) | Công thức $D = \lceil (E / \text{Quỹ giờ/tuần}) \times 7 \rceil$ áp dụng đúng quy chuẩn TH4 (không chia `8h/ngày`). **Cảnh báo:** `01` và `02` tính `D` khác nhau ở **5 gói** (`1.2.1`, `1.3.1`, `1.3.3`, `1.4.3`, `1.6.2`) do `01` dùng quỹ giờ *sau cân bằng tải* (`15d, 10d, 7d, 9d, 9d`), còn `02` dùng quỹ giờ *đơn lẻ trước chia tải* (`13d, 16d, 12d, 16d, 18d`). |
| **S03** | Đã tính đến ảnh hưởng của tuần thi/tuần bận khi quy đổi Duration và bố trí lịch. | `[x]` | **`PASS`** | [`01` (L36–L43, L59–L78)](01_quan_he_phu_thuoc_va_thoi_luong.md#L36-L43); [`01_co_cau...md` (Mục 3.1–3.2)](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md) | Khai báo rõ 4 khung tuần trong `01` Mục 1.1, đánh dấu Tuần 4–5 (thi giữa kỳ) và Tuần 11–12 (thi/bảo vệ), đồng thời sử dụng quỹ giờ đã khấu trừ `2–4h/tuần` và nhân `Focus Factor = 0.75`. |
| **S04** | Mọi quan hệ PDM (`FS/SS/FF/SF`, `Lead/Lag`) có giải trình kỹ thuật; mạng là DAG (không vòng lặp, không nút mồ côi). | `[!]` | **`WARN`** | [`01` (L84–L115)](01_quan_he_phu_thuoc_va_thoi_luong.md#L84-L115); [`02` (L23, L31–L50, L64–L113)](02_mang_cong_viec_va_duong_gang_cpm.md#L23-L113) | Cả hai đồ thị ở `01` và `02` đều là DAG hợp lệ (0 chu trình, 0 nút mồ côi). **Cảnh báo:** Quan hệ tiền nhiệm và `Lead/Lag` giữa `01` (Mục 2.2) và `02` (Mục 2) **chưa đồng bộ** trên nhiều gói (`1.1.2`, `1.1.3`, `1.2.1`, `1.2.3`, `1.3.3`, `1.4.1`, `1.4.2`, `1.5.1`–`1.6.3`), như đã ghi chú tạm ở `02` L23. |
| **S05** | Duyệt xuôi ($ES$, $EF$) tính đúng `100%` cho toàn bộ các gói công việc. | `[x]` | **`PASS`** | [`02` (L29–L50)](02_mang_cong_viec_va_duong_gang_cpm.md#L29-L50); [`03` (L59–L78)](03_bieu_do_gantt_va_toi_uu_tien_do.md#L59-L78) | Kiểm tra toán học độc lập 18/18 dòng trên cả `02` ($T_{\text{dự án}} = 95\text{ ngày}$) và `03` sau nén ($T_{\text{dự án}} = 73\text{ ngày}$): `EF = ES + D` và `ES = max(...)` chính xác 100%. |
| **S06** | Duyệt ngược ($LS$, $LF$) tính đúng `100%` cho toàn bộ các gói công việc. | `[x]` | **`PASS`** | [`02` (L29–L50)](02_mang_cong_viec_va_duong_gang_cpm.md#L29-L50); [`03` (L59–L78)](03_bieu_do_gantt_va_toi_uu_tien_do.md#L59-L78) | Kiểm tra toán học độc lập 18/18 dòng trên cả `02` ($LF_{\text{cuối}} = 95$) và `03` ($LF_{\text{cuối}} = 73$): `LS = LF - D` và `LF = min(...)` chính xác 100%. |
| **S07** | Tính đúng Total Float ($TF$) và Free Float ($FF$); thỏa `0 <= FF <= TF` ở mọi gói. | `[x]` | **`PASS`** | [`02` (L31–L56)](02_mang_cong_viec_va_duong_gang_cpm.md#L31-L56); [`03` (L59–L78)](03_bieu_do_gantt_va_toi_uu_tien_do.md#L59-L78) | Kiểm tra toàn bộ 18 gói trước nén (`02`) và 18 gói sau nén (`03`): mọi gói đều thỏa `TF = LS - ES = LF - EF >= 0` và `0 <= FF <= TF`, không có gói nào `FF > TF`. |
| **S08** | Xác định đúng Đường găng (`TF = 0`) liên tục từ đầu đến cuối và tô nổi bật trên sơ đồ Mermaid PDM. | `[x]` | **`PASS`** | [`02` (L64–L113, L117–L119)](02_mang_cong_viec_va_duong_gang_cpm.md#L64-L119); [`03` (L59–L78, L135–L154)](03_bieu_do_gantt_va_toi_uu_tien_do.md#L59-L78) | Đường găng CP1 gồm 9 gói (`1.1.1 → 1.2.2 → 1.2.3 → 1.3.1 → 1.3.2 → 1.3.3 → 1.4.2 → 1.6.1 → 1.6.3`), liên tục từ Ngày 0 đến Ngày 95 (sau nén còn 73 ngày). Khối Mermaid `flowchart LR` tô nổi đủ 9 nút bằng `:::crit` (`#FEF2F2`/`#B91C1C`) và đủ 26 cạnh khớp bảng CPM `02`. |
| **S09** | Tính đúng $D_{CP}$, $\sigma_{CP} = \sqrt{\sum \sigma^2_{D,i}\text{ trên CP}}$ và xác suất $P(X \le T_{\text{mục tiêu}})$ qua Z-score. | `[x]` | **`PASS`** | [`02` (L128–L158)](02_mang_cong_viec_va_duong_gang_cpm.md#L128-L158); [`03` (L23–L27, L80–L83)](03_bieu_do_gantt_va_toi_uu_tien_do.md#L23-L27) | `02` chỉ cộng phương sai 9 gói CP1 ($\sum \sigma_D^2 = 55.71\text{ ngày}^2$, $\sigma_{CP} = 7.46\text{ ngày}$), tính đúng $Z_{84} = -1.47$ (`7.03%`), $Z_{98} = +0.40$ (`65.61%`), giả lập trễ `+7d` ($102\text{d}$: $Z_{84} = -2.41$), và sau nén $73\text{d}$ ($Z_{84} = +1.47 \Rightarrow 92.92\% \ge 85\%$). *(Lưu ý nhỏ: [`01` L29](01_quan_he_phu_thuoc_va_thoi_luong.md#L29) ghi $\sigma_{\text{tổng}} = 13.16\text{h}$, lệch `0.01h` so với `13.15h` ở TH3).* |
| **S10** | Biểu đồ Mermaid Gantt khớp `100%` ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM. | `[x]` | **`PASS`** | [`03` (L92–L127, L59–L78, L135–L154)](03_bieu_do_gantt_va_toi_uu_tien_do.md#L92-L127) | Khối `gantt` gồm 6 section và 18 tác vụ (`w111`–`w163`) khớp 100% `Start Date`, `D` và gắn `:crit` đúng 9 gói găng với bảng CPM sau nén & Schedule Baseline; cú pháp chuẩn Mermaid trên GitHub. |
| **S11** | Phương án nén tiến độ (`Fast Tracking` & `Crashing`) tác động đúng gói găng; có phân tích rework, tải nguồn lực và CP mới. | `[x]` | **`PASS`** | [`03` (L31–L84)](03_bieu_do_gantt_va_toi_uu_tien_do.md#L31-L84) | Tác động trực tiếp các gói trên CP1 (`1.2.3, 1.3.2, 1.3.3, 1.4.2, 1.6.1, 1.6.3`) và giữ biên nhánh cận găng (`1.5.2, 1.5.3`); nêu rõ rủi ro rework; tính lại toàn bộ CPM (`D_CP = 73d`, không phát sinh CP mới); `Utilization` mới của 5/5 thành viên đều `<= 100%` (`78.70%` – `86.11%`, TB `82.62%`). *(Lưu ý nhẹ: ngưỡng `85.19%` của Dũng ở [`03` L51](03_bieu_do_gantt_va_toi_uu_tien_do.md#L51) nên gọi là `Cận biên` theo TH3 thay vì `Cận tối ưu`).* |
| **S12** | Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp các mốc Milestone. | `[x]` | **`PASS`** | [`03` (L131–L159, L169)](03_bieu_do_gantt_va_toi_uu_tien_do.md#L131-L159) | Khung Schedule Baseline `2026-12-12` → `2027-02-23` (`73` ngày) nằm trọn trong hạn 12 tuần (`2027-03-05`, `84` ngày, dư đệm `11` ngày) và mốc trần 14 tuần (`98` ngày); `Due Date` 6 Milestones (`1.1`–`1.6`) khớp đúng `Target Date` gói cuối cùng thuộc từng Milestone. |
| **S13** | `100%` Issues trên GitHub Projects khớp `Start/Target Date` với Baseline; gắn nhãn `critical-path`; có ảnh `roadmap_baseline.png`. | `[!]` | **`WARN`** | [`03` (L165–L198)](03_bieu_do_gantt_va_toi_uu_tien_do.md#L165-L198); [`images/roadmap_baseline.png`](images/roadmap_baseline.png) | Tệp ảnh `images/roadmap_baseline.png` tồn tại, nhúng hợp lệ tại `03` L198 và bảng 8.2 đối chiếu đủ 18 Issues (`#3`–`#20`). **Cảnh báo (cần xác nhận tay/ảnh bổ sung từ GitHub):** Ảnh chụp mới hiển thị 12 dòng đầu (`#3`–`#14`), 6 gói cuối (`#11, #13, #15, #16, #19, #20`) nằm dưới cuộn nên chưa xác minh trực quan được trên ảnh; chế độ Roadmap cũng chưa hiển thị nhãn `critical-path` trực tiếp, và `#17` hiển thị biểu tượng đỏ cần xác nhận tay trạng thái trên GitHub. |
| **S14** | `100%` thành viên tham gia xây dựng/rá soát lịch biểu của mình và có ít nhất `01` commit mang mã `[task04]`. | `[!]` | **`WARN`** | `git log` nhánh `nhom02-66httt1`; Mục 3 bên dưới | Hiện **4/5 thành viên** đã có commit `[task04]` (`4bae899` Sơn, `50a4d63` Lâm, `b1c94f7` Hùng, `03ad5c9` Dũng). Còn **Nguyễn Quang Thực (`@quangthuc2312-collab` - QA)** chưa commit bản checklist này (sẽ đạt `5/5 PASS` ngay sau khi QA thực hiện commit chuẩn bên dưới). |
| **S15** | Không commit lên `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác (`~$*`, `zip`, `build`). | `[x]` | **`PASS`** | `git log`, `git status` | Toàn bộ lịch sử commit của Task 04 nằm trên nhánh `nhom02-66httt1`, không thao tác trên `main`, không sửa `README.md` gốc hay `_template_nhom/`, không có tệp rác. |

---

## 2. Nhật Ký Đối Chiếu Chéo (`01` / `02` / `03` / TH3 / GitHub Issues & Roadmap)

### 2.1. Bảng đối chiếu chỉ số trọng yếu giữa các tệp

| Hạng mục đối chiếu | Tệp `01` (TH4) | Tệp `02` (TH4) | Tệp `03` (TH4) | Hồ sơ TH3 (`02`, `03`, `04`) | Kết luận |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Số gói WBS Cấp 3 In-Scope** | `18 gói` (`1.1.1`–`1.6.3`) | `18 gói` (`1.1.1`–`1.6.3`) | `18 gói` (`#3`–`#20`) | `18 gói` (`C03` Đạt) | **Khớp 100%** |
| **Tổng Effort gốc ($\sum E$)** | `433.0h` | `433.0h` | `433.0h` → `461.0h` *(Crashing `+28h`)* | `433.0h` (quỹ `558.0h`) | **Khớp 100%** |
| **Tổng $\sigma_{\text{tổng}}$ của bảng PERT** | `13.16h` *(L29)* | — | — | `13.15h` ($\sqrt{173.00}$) | **Lệch làm tròn `0.01h`** |
| **Thời lượng $D$ của 18 gói** | Tính theo tải sau CB (`1.2.1=15d`, `1.3.1=10d`, `1.3.3=7d`, `1.4.3=9d`, `1.6.2=9d`) | Tính theo TV đơn lẻ (`1.2.1=13d`, `1.3.1=16d`, `1.3.3=12d`, `1.4.3=16d`, `1.6.2=18d`) | Kế thừa `D` từ `02` rồi nén `1.3.2 (18d)`, `1.4.2 (18d)`, `1.6.1 (19d)`, `1.6.3 (18d)` | Bảng cân bằng tải tại `03` Mục 4–5 | **Lệch 5 gói giữa `01` và `02`** |
| **Quan hệ PDM & Lead/Lag** | Bảng Mục 2.2 (DAG hợp lệ) | Bảng Mục 2 (DAG hợp lệ, khác tiền nhiệm/lag ở 15 dòng) | Bám theo mạng `02` rồi rút ngắn `Lag` bằng Fast Tracking | — | **Cần đồng bộ `01` ↔ `02`** |
| **Đường găng & Độ bất định CP1** | — | 9 gói, $D_{CP} = 95\text{d}$, $\sigma_{CP} = 7.46\text{d}$ | Nén `95d → 73d` (giữ bảo thủ $\sigma_{CP} = 7.46\text{d}$) | 6 gói $\sigma_E > 3.50\text{h}$ | **Khớp logic `02` ↔ `03`** |
| **Xác suất đúng hạn ($T = 84\text{d}$)** | — | $Z = -1.47$ (`7.03%`); trễ 7d: $Z = -2.41$ (`0.80%`) | Sau nén: $Z = +1.47$ (`92.92% >= 85%`) | Quỹ đệm TH3 `15%` | **Chính xác (sai số làm tròn $\le 0.06\%$)** |
| **`Utilization` sau Crashing** | — | — | `78.70% – 86.11%` (TB `82.62%`, `0/5 > 100%`) | Trước Crashing `74.07% – 80.56%` | **Khớp quỹ `558.0h` TH3** |

### 2.2. Kiểm tra toán học CPM, DAG & khả năng render Mermaid
- **Toán học CPM (`02` Mục 2 & `03` Mục 6.3):** Đã kiểm toán độc lập toàn bộ 18 dòng trước nén (`T = 95d`) và 18 dòng sau nén (`T = 73d`). Tất cả dòng đều thỏa:
  - $EF_i = ES_i + D_i$, $LS_i = LF_i - D_i$
  - $TF_i = LS_i - ES_i = LF_i - EF_i \ge 0$
  - $0 \le FF_i \le TF_i$ (không có bất kỳ dòng nào có $FF > TF$ hay $TF < 0$)
- **Kiểm tra đồ thị DAG (`01` Mục 2.2 & `02` Mục 2):** Toàn bộ các cạnh hướng xuôi từ `1.1` → `1.2` → `1.3` → `1.4/1.5` → `1.6`, không có chu trình khép kín, không có nút mồ côi.
- **Kiểm tra Mermaid (`02` Mục 3.1 & `03` Mục 7.1):**
  - `02` (`flowchart LR`, L64–L113): Đủ 18 nút (`W111`–`W163`), nhãn bọc ngoặc kép `"..."` hợp lệ, dùng `:::crit` đúng 9 nút găng, đủ 26 cạnh khớp 100% cột Tiền nhiệm ở bảng CPM `02`.
  - `03` (`gantt`, L92–L127): Khai báo `dateFormat YYYY-MM-DD`, `axisFormat %d/%m`, 6 section, 18 tác vụ không chứa ký tự `:` gây lỗi phân tách, gắn `:crit` đúng 9 gói găng, ngày bắt đầu và thời lượng khớp 100% bảng Schedule Baseline (Mục 7.2).

### 2.3. Đối chiếu với GitHub Issues & Roadmap View (`Nhom_02`)
- **Ảnh minh chứng `images/roadmap_baseline.png`:** File nhị phân PNG tồn tại tại `nhom02-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/images/roadmap_baseline.png` và nhúng hợp lệ ở `03` L198 (`![Roadmap Baseline](images/roadmap_baseline.png)`).
- **Quan sát thực tế từ ảnh chụp:**
  - Hai Issue `#9` (`1.3.1`) và `#17` (`1.5.1`) đã được gắn vào Project `Nhom_02` (khắc phục tồn đọng từ TH2).
  - Các gói `#9` (`Thực, Sơn`), `#14` (`Lâm, Hùng`), `#6` (`Sơn`), `#12` (`Lâm`) hiển thị đúng `Assignees` sau cân bằng tải.
  - Khung nhìn chụp được hiển thị 12 dòng đầu (`#3, #6, #7, #4, #5, #17, #8, #9, #10, #12, #18, #14`); **6 dòng cuối** (`#11, #13, #15, #16, #19, #20`) bị khuất dưới thanh cuộn và chế độ Roadmap chưa hiển thị nhãn `critical-path` trên từng thanh bar.
  - Issue `#17` (`1.5.1`) hiển thị biểu tượng vòng tròn đỏ bên trái tiêu đề (cần xác nhận tay trạng thái Issue trên GitHub không bị đóng nhầm dạng `Not planned`).
- **Đối chiếu với bảng ánh xạ TH2 (`02_bang_anh_xa_wbs_issues.md`):** Khi chuyển sang TH4, lịch Schedule Baseline đã rút từ `84` ngày xuống `73` ngày (`2026-12-12` → `2027-02-23`), dẫn đến ngày `Start/Target Date` trên GitHub tại bảng `03` Mục 8.2 là **mốc hiệu lực mới nhất** (khác ngày gốc trước nén ở tài liệu TH2).

---

## 3. Bảng Tổng Hợp Commit `[task04]` Của 5 Thành Viên

*(Trích xuất từ `git log` trên nhánh `nhom02-66httt1` tại thời điểm `2026-12-21`)*

| STT | Họ và tên thành viên | GitHub username | Có `[task04]`? | Thông điệp commit chính | Commit SHA / Link |
| :-: | :--- | :--- | :---: | :--- | :--- |
| 1 | **Nguyễn Hữu Hồng Sơn** *(PM)* | `@Hson2509` | `[x]` | `docs(nhom02-66httt1): [task04] quy doi Effort sang Duration va thiet lap mang PDM` | [`4bae899`](https://github.com/Hson2509/project-qldacnttt/commit/4bae899) |
| 2 | **Nguyễn Đức Tùng Lâm** *(AI/BE)* | `@ndtlam25012006-hue` | `[x]` | `docs(nhom02-66httt1): [task04] tinh toan CPM, ve so do Mermaid PDM va tinh Z-score` | [`50a4d63`](https://github.com/Hson2509/project-qldacnttt/commit/50a4d63) |
| 3 | **Giáp Văn Hùng** *(FE/UI)* | `@hunggiap06` | `[x]` | `docs(nhom02-66httt1): [task04] gia lap tre 7 ngay, nen tien do va ve bieu do Mermaid Gantt` | [`b1c94f7`](https://github.com/Hson2509/project-qldacnttt/commit/b1c94f7) |
| 4 | **Nguyễn Tuấn Dũng** *(BA)* | `@nguyentuandung-coder` | `[x]` | `docs(nhom02-66httt1): [task04] dong bo Schedule Baseline len GitHub Projects va bo sung bang 8.2` | [`03ad5c9`](https://github.com/Hson2509/project-qldacnttt/commit/03ad5c9) |
| 5 | **Nguyễn Quang Thực** *(QA)* | `@quangthuc2312-collab` | `[ ]` *(Chờ commit)* | `docs(nhom02-66httt1): [task04] hoan thien checklist 15 tieu chi S01-S15 va doi chieu` | *Chờ QA tự chạy lệnh commit chuẩn bên dưới* |

- **Dòng commit chuẩn của Nguyễn Quang Thực (QA):**
  ```bash
  git commit -m "docs(nhom02-66httt1): [task04] hoan thien checklist 15 tieu chi S01-S15 va doi chieu"
  ```

---

## 4. Danh Sách Lỗi / Cảnh Báo Cần Sửa

| Mã | Mức độ ưu tiên | Tệp & Dòng liên quan | Mô tả lỗi / cảnh báo phát hiện | Đề xuất khắc phục |
| :-: | :---: | :--- | :--- | :--- |
| **W01** | **Nghiêm trọng** *(Cao)* | [`01_quan_he_phu_thuoc_va_thoi_luong.md`](01_quan_he_phu_thuoc_va_thoi_luong.md#L64-L77) vs [`02_mang_cong_viec_va_duong_gang_cpm.md`](02_mang_cong_viec_va_duong_gang_cpm.md#L36-L49) | **Lệch Duration ($D$) ở 5 gói** (`1.2.1`, `1.3.1`, `1.3.3`, `1.4.3`, `1.6.2`) do `01` tính theo quỹ giờ sau cân bằng tải ở TH3, còn `02` tính theo quỹ giờ trước chia tải (ảnh hưởng cả `1.3.1`, `1.3.3` trên CP1 khi tính $\sigma_{D,i}$ ở `02` L138, L140). | PM (`@Hson2509`) và AI/BE (`@ndtlam25012006-hue`) chốt chuẩn chung: giữ `D` theo bảng CPM ở `02` hoặc tính lại `02` & `03` theo `D` sau cân bằng của `01` để khớp 100% giữa hai tệp. |
| **W02** | **Nghiêm trọng** *(Cao)* | [`01_quan_he_phu_thuoc_va_thoi_luong.md`](01_quan_he_phu_thuoc_va_thoi_luong.md#L91-L110) vs [`02_mang_cong_viec_va_duong_gang_cpm.md`](02_mang_cong_viec_va_duong_gang_cpm.md#L31-L50) | **Lệch quan hệ Tiền nhiệm & Lead/Lag ở 15/18 dòng** giữa `01` (Mục 2.2) và `02` (Mục 2), ví dụ `1.1.2`, `1.1.3`, `1.2.1`, `1.2.3`, `1.3.3`, `1.4.1`, `1.4.2`, `1.5.x`, `1.6.x`. | Cập nhật lại Bảng 2.2 trong `01` khớp 100% với bộ quan hệ PDM & Lead/Lag thực tế đã dùng tính CPM trong `02`. |
| **W03** | **Trung bình** | [`03_bieu_do_gantt_va_toi_uu_tien_do.md`](03_bieu_do_gantt_va_toi_uu_tien_do.md#L165-L198) & [`images/roadmap_baseline.png`](images/roadmap_baseline.png) | Ảnh `roadmap_baseline.png` mới hiện 12/18 dòng đầu (chưa thấy 6 gói cuối `#11, #13, #15, #16, #19, #20` và nhãn `critical-path` trên Roadmap View); Issue `#17` hiển thị biểu tượng tròn đỏ cần xác nhận tay trên GitHub. | Xác nhận trạng thái Issue `#17` trên GitHub; chụp bổ sung ảnh cuộn đủ 6 dòng cuối và ảnh Table View có cột `Labels` (`critical-path`) nếu cần đối chiếu đủ 100%. |
| **W04** | **Trung bình** | `git log` (Thành viên 5 — QA) | Nguyễn Quang Thực (`@quangthuc2312-collab`) chưa có commit mang mã `[task04]` trên nhánh `nhom02-66httt1`. | QA thực hiện `git add`, `git commit` theo dòng lệnh chuẩn ở Mục 3 và `git push origin nhom02-66httt1`. |
| **W05** | **Nhẹ** | [`01_quan_he_phu_thuoc_va_thoi_luong.md`](01_quan_he_phu_thuoc_va_thoi_luong.md#L29) & [`03_bieu_do_gantt_va_toi_uu_tien_do.md`](03_bieu_do_gantt_va_toi_uu_tien_do.md#L51) | (1) `01` L29 ghi $\sigma_{\text{tổng}} = 13.16\text{h}$ thay vì `13.15h` ($\sqrt{173.00} = 13.1529$); (2) `03` L51 ghi `85.19%` của Dũng là *"Cận tối ưu"* thay vì *"Cận biên"* theo ngưỡng `> 85% – 100%` của TH3. | Chỉnh `13.16h → 13.15h` ở `01` L29 và *"Cận tối ưu" → "Cận biên"* ở `03` L51 khi nhóm rà soát chỉnh sửa đồng bộ. |
