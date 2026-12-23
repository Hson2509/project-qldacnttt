# Giả Lập Trễ Tiến Độ, Nén Tiến Độ, Biểu Đồ Gantt Và Schedule Baseline (Task 04)

- **Tên dự án:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Mã dự án:** `01-NCKH-CSE392`
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Giảng viên hướng dẫn:** ThS. Đỗ Cường
- **Người biên soạn (Phụ trách chính):** Giáp Văn Hùng (MSV: `2451160786` - Thành viên Dev Frontend/UI, `@hunggiap06`)
- **Tài liệu tham chiếu đầu vào:**
  - `01_quan_he_phu_thuoc_va_thoi_luong.md` (Quy ước lịch, quy đổi Effort $\rightarrow$ Duration và quan hệ PDM)
  - `02_mang_cong_viec_va_duong_gang_cpm.md` (Bảng CPM gốc 18 gói WBS, Đường găng CP1 = `95 ngày`, $\sigma_{CP} = 7.46\text{ ngày}$)
  - `../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md` (Quỹ giờ khả dụng và `Utilization %` sau cân bằng tải)

---

## BƯỚC 6 — Giả Lập Trễ 7 Ngày Và Nén Tiến Độ (Schedule Compression)

### 6.1. Kịch bản giả lập bắt buộc trên gói găng có $\sigma$ lớn nhất

Đối chiếu bảng $\sigma_{D,i}$ trên Đường găng CP1 tại tệp `02_mang_cong_viec_va_duong_gang_cpm.md`:
- Gói kỹ thuật có độ lệch chuẩn lớn nhất là **`1.4.2` — Lập trình điều phối AI Agent (RAG)** ($\sigma_E = 4.67\text{ giờ}$, $\sigma_D = 3.11\text{ ngày}$, $\sigma^2_D = 9.69\text{ ngày}^2$).

| Thông tin kịch bản giả lập | Nội dung phân tích của nhóm |
| :--- | :--- |
| **Gói găng bị trễ 7 ngày** | **`WBS 1.4.2` — Lập trình điều phối AI Agent (RAG)** (`#13`, phụ trách chính: Lâm) |
| **Nguyên nhân trễ giả định** *(gắn rủi ro thực tế đề tài)* | Lỗi tích hợp LangChain/LangGraph với Vector DB (ChromaDB), độ trễ truy vấn RAG vượt ngưỡng `< 6 giây` hoặc mô hình gặp hiện tượng ảo giác (*hallucination*) khi phân nhánh THPT/Sinh viên, buộc phải tinh chỉnh lại System Prompt và cơ chế Tool-calling nhiều vòng. |
| **Tác động nếu không xử lý** | Vì `1.4.2` nằm trên Đường găng CP1 ($TF = 0$), trễ `7 ngày` làm toàn bộ nhánh sau (`1.6.1 → 1.6.3`) bị đẩy lùi tương ứng:<br>- $D_{CP}$ tăng từ **`95 ngày`** lên **`102 ngày`**.<br>- **Với mốc chuẩn 12 tuần ($T_{\text{mục tiêu}} = 84\text{ ngày}$):** $Z_{\text{mới}} = \dfrac{84 - 102}{7.46} = \mathbf{-2.41} \implies P(X \le 84) = \mathbf{0.80\%}$ *(giảm từ `7.03%`, chắc chắn trễ hạn).*<br>- **Với mốc trần 14 tuần ($T_{\text{trần}} = 98\text{ ngày}$):** $Z_{\text{mới}} = \dfrac{98 - 102}{7.46} = \mathbf{-0.54} \implies P(X \le 98) = \mathbf{29.46\%}$ *(giảm từ `65.61%`, vượt luôn mốc trần học phần).* |

---

### 6.2. Phiếu thiết kế và so sánh Fast Tracking vs. Crashing

Để vừa **bù hoàn toàn 7 ngày trễ giả lập** vừa đưa $D_{CP}$ từ **`95 ngày`** (trạng thái trước nén có $Z = -1.47$ tại mốc 84 ngày) xuống **$\le 84\text{ ngày}$** nhằm đạt ngưỡng tin cậy **$P(X \le 84) \ge 85\%$**, nhóm đánh giá 2 kỹ thuật nén và chọn phương án kết hợp:

| Kỹ thuật nén | Gói găng tác động | Giải pháp kỹ thuật cụ thể | Rút ngắn | Tác động Utilization / Chi phí | Rủi ro (Rework / CP mới) | Chọn? |
| :--- | :--- | :--- | :---: | :--- | :--- | :---: |
| **Fast Tracking**<br>*(Song song hóa)* | `1.2.3`, `1.3.3`, `1.6.3` *(và nhánh cận găng `1.5.2`, `1.5.3`)* | - Chốt sớm **API Contract & Schema CSDL** ở ngày 12 của `1.2.2` để `1.2.3` bắt đầu sớm hơn (`SS+12d`, rút `4d`).<br>- Làm sạch và nạp Vector DB cuốn chiếu theo lô 5 ngành (`1.3.2 → 1.3.3` từ `SS+14d` còn `SS+11d`, rút `3d`).<br>- Dùng **Mock JSON** theo API Contract để code `1.5.2`, `1.5.3` song song với `1.4.3`, giữ nhánh cận găng không vượt CP.<br>- Dựng khung báo cáo/slide `1.6.3` sớm (`1.6.1 → 1.6.3` từ `SS+8d` còn `SS+4d`, rút `4d`). | **~8 ngày** *(trên chuỗi CP sau bù xung đột)* | **Không tăng giờ công trực tiếp**; chi phí trực tiếp giữ nguyên (`0 VNĐ` phát sinh). | Rủi ro sửa lại (*rework*) nhẹ nếu Schema/API Contract thay đổi; cần PM & BA khóa sớm `1.2.2`/`1.2.3`. | ☐ |
| **Crashing**<br>*(Thêm nguồn lực)* | `1.3.2`, `1.4.2`, `1.6.1`, `1.6.3` | Điều phối giờ dư tải của các thành viên (`< 85%`) từ Task 03 để chia cặp xử lý các gói găng có $D$ lớn:<br>- **`1.3.2` (`25d → 18d`, rút `7d`):** Bổ sung **Thực** (`+5.0h`) & **Sơn** (`+4.0h`) hỗ trợ gán nhãn theo rule-based script cùng Dũng.<br>- **`1.4.2` (`23d → 18d`, rút `5d`):** Bổ sung **Hùng** (`+6.0h`) hỗ trợ test prompt & chuẩn hóa JSON output cùng Lâm.<br>- **`1.6.1` (`24d → 19d`, rút `5d`):** Bổ sung **Dũng** (`+5.0h`) hỗ trợ kiểm thử nghiệp vụ THPT/SV cùng Thực.<br>- **`1.6.3` (`26d → 18d`, rút `8d`):** Bổ sung **Lâm** (`+4.0h`) & **Dũng** (`+4.0h`) đồng viết chương kỹ thuật/thực nghiệm cùng Sơn. | **~14 ngày** *(sau tính lại CPM)* | Tổng giờ tăng `+28.0h` (trích từ đệm khả dụng `125.0h`), `Utilization` tăng nhẹ lên `78.70% – 86.11%` (đều `< 100%`). Không tăng chi phí tiền mặt. | Chi phí giao tiếp (*communication overhead*) khi làm cặp; khắc phục bằng chia module rõ và review qua GitHub PR. | ☐ |
| **Kết hợp (Fast Tracking + Crashing)** | `1.2.3`, `1.3.2`, `1.3.3`, `1.4.2`, `1.6.1`, `1.6.3` *(kèm giữ biên `1.5.x`)* | Áp dụng đồng bộ **4 điểm Fast Tracking** (khóa API Contract sớm, nạp Vector cuốn chiếu, Mock JSON cho Frontend, viết khung báo cáo sớm) kết hợp **4 gói Crashing** điều phối nhân lực dư tải như trên. | **22 ngày** *(từ `95d` → **`73d`**)* | Tận dụng tối đa nguồn lực sẵn có (`0/5` người vượt `100%`, max `86.11%`); không phát sinh chi phí trực tiếp. | Kiểm soát được hoàn toàn thông qua khóa API Contract ở `1.2.3` và kiểm thử cuốn chiếu ở `1.6.1`. | **☑** |

---

### 6.3. Kiểm tra ràng buộc sau nén tiến độ

- `[x]` **Tác động đúng Đường găng:** Toàn bộ các hành động nén chính (`1.2.3`, `1.3.2`, `1.3.3`, `1.4.2`, `1.6.1`, `1.6.3`) đều tác động trực tiếp vào chuỗi gói có $TF = 0$; đồng thời điều chỉnh `SS` + Mock Data cho nhánh cận găng (`1.4.3`, `1.5.2`, `1.5.3`) để không phát sinh Đường găng mới vượt hạn chót.
- `[x]` **Kiểm tra ngược bảng Capacity / Utilization từ Task 03 (`0/5` thành viên vượt `100%`):**

| Thành viên | Vai trò | Quỹ giờ khả dụng (12w) | Giờ công sau cân bằng (TH3) | Giờ Crashing bổ sung | Tổng giờ mới | `Utilization (%)` mới | Trạng thái (`<= 100%`) |
| :--- | :---: | :---: | :---: | :--- | :---: | :---: | :--- |
| **Nguyễn Hữu Hồng Sơn** | PM | `108.0h` | `85.0h` (`78.70%`) | `+4.0h` (hỗ trợ `1.3.2`) | **`89.0h`** | **`82.41%`** | **Đạt** *(Tối ưu)* |
| **Nguyễn Tuấn Dũng** | BA | `108.0h` | `83.0h` (`76.85%`) | `+5.0h` (`1.6.1`) + `+4.0h` (`1.6.3`) | **`92.0h`** | **`85.19%`** | **Đạt** *(Cận biên)* |
| **Nguyễn Đức Tùng Lâm** | AI/BE | `126.0h` | `98.0h` (`77.78%`) | `+4.0h` (hỗ trợ `1.6.3`) | **`102.0h`** | **`80.95%`** | **Đạt** *(Tối ưu)* |
| **Giáp Văn Hùng** | FE/UI | `108.0h` | `87.0h` (`80.56%`) | `+6.0h` (test prompt `1.4.2`) | **`93.0h`** | **`86.11%`** | **Đạt** *(An toàn `< 100%`)* |
| **Nguyễn Quang Thực** | QA | `108.0h` | `80.0h` (`74.07%`) | `+5.0h` (hỗ trợ `1.3.2`) | **`85.0h`** | **`78.70%`** | **Đạt** *(Tối ưu)* |
| **TOÀN NHÓM** | **5 TV** | **`558.0h`** | **`433.0h` (`77.60%`)** | **`+28.0h`** | **`461.0h`** | **`82.62%`** | **0/5 người quá tải** |

- `[x]` **Tính lại CPM đầy đủ sau nén tiến độ (`D_CP = 73 ngày <= 84 ngày`):**

| Mã WBS | $D_{\text{mới}}$ (ngày) | Tiền nhiệm (PDM + Lag sau nén) | $ES$ | $EF$ | $LS$ | $LF$ | $TF$ | $FF$ | Găng ($TF=0$)? |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | 11 | `—` | 0 | 11 | 0 | 11 | **0** | **0** | **Có** |
| **1.1.2** | 7 | `1.1.1 (SS+4d)` | 4 | 11 | 9 | 16 | 5 | 5 | Không |
| **1.1.3** | 19 | `1.1.1 (FS)` | 11 | 30 | 26 | 45 | 15 | 15 | Không |
| **1.2.1** | 13 | `1.1.1 (SS+2d)` | 2 | 15 | 3 | 16 | 1 | 1 | Không |
| **1.2.2** | 21 | `1.1.1 (SS+4d)` | 4 | 25 | 4 | 25 | **0** | **0** | **Có** |
| **1.2.3** | 16 | `1.1.2 (FS)`, `1.2.1 (FS)`, `1.2.2 (SS+12d)` | 16 | 32 | 16 | 32 | **0** | **0** | **Có** |
| **1.3.1** | 16 | `1.2.3 (SS+4d)` | 20 | 36 | 20 | 36 | **0** | **0** | **Có** |
| **1.3.2** | 18 | `1.3.1 (SS+5d)` | 25 | 43 | 25 | 43 | **0** | **0** | **Có** |
| **1.3.3** | 12 | `1.3.2 (SS+11d)` | 36 | 48 | 36 | 48 | **0** | **0** | **Có** |
| **1.4.1** | 17 | `1.2.3 (FS)` | 32 | 49 | 33 | 50 | 1 | 0 | Không |
| **1.4.2** | 18 | `1.3.3 (SS+5d)`, `1.4.1 (SS+8d)` | 41 | 59 | 41 | 59 | **0** | **0** | **Có** |
| **1.4.3** | 16 | `1.4.1 (SS+4d)` | 36 | 52 | 40 | 56 | 4 | 0 | Không |
| **1.5.1** | 15 | `1.2.2 (SS+8d)` | 12 | 27 | 25 | 40 | 13 | 9 | Không |
| **1.5.2** | 21 | `1.3.2 (SS+10d)`, `1.4.3 (SS)`, `1.5.1 (FS)` | 36 | 57 | 40 | 61 | 4 | 0 | Không |
| **1.5.3** | 21 | `1.4.3 (SS+3d)`, `1.5.2 (SS+6d)` | 42 | 63 | 46 | 67 | 4 | 4 | Không |
| **1.6.1** | 19 | `1.1.3 (SS+25d)`, `1.4.2 (FS-8d)`, `1.5.3 (FF+3d)` | 51 | 70 | 51 | 70 | **0** | **0** | **Có** |
| **1.6.2** | 18 | `1.6.1 (SS)` | 51 | 69 | 53 | 71 | 2 | 2 | Không |
| **1.6.3** | 18 | `1.6.1 (SS+4d)`, `1.6.2 (FF+2d)` | 55 | **73** | 55 | **73** | **0** | **0** | **Có** |

- **Kiểm chứng Z-score sau nén tiến độ:**
  - Tổng thời lượng mới: $D_{CP,\text{nén}} = \mathbf{73\text{ ngày}}$ (kết thúc ngày `2027-02-23`, tạo quỹ đệm **11 ngày** trước hạn chót `2027-03-05`).
  - Với mốc chuẩn 12 tuần ($T_{\text{mục tiêu}} = 84\text{ ngày}$) và $\sigma_{CP} = 7.46\text{ ngày}$ (giữ cận trên bảo thủ):
    $$Z_{\text{nén}} = \frac{84 - 73}{7.46} = \mathbf{+1.47} \implies P(X \le 84) = \mathbf{92.92\%} \ge 85\% \quad (\text{Đạt chuẩn tin cậy})$$
  - Không phát sinh Đường găng mới (`1.4.1` có $TF = 1\text{d}$, `1.2.1` có $TF = 1\text{d}$, `1.6.2` có $TF = 2\text{d}$, nhánh Frontend `1.4.3 → 1.5.2 → 1.5.3` có $TF = 4\text{d}$).

---

## BƯỚC 7 — Dựng Biểu Đồ Gantt (Mermaid) Và Chốt Schedule Baseline

### 7.1. Biểu đồ Mermaid Gantt chuẩn (khớp 100% Schedule Baseline sau nén)

```mermaid
gantt
    title Schedule Baseline - Du an NCKH AI Agent (nhom02-66httt1)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section 1.1 Khoi tao va Quan ly
    1.1.1 Muc tieu, pham vi & ke hoach      :crit, w111, 2026-12-12, 11d
    1.1.2 Thiet lap moi truong GitHub       :w112, 2026-12-16, 7d
    1.1.3 Giam sat tien do, rui ro & CR     :w113, 2026-12-23, 19d

    section 1.2 Nghien cuu va Phan tich
    1.2.1 Nghien cuu tong quan AI/RAG       :w121, 2026-12-14, 13d
    1.2.2 Thu thap yeu cau & dac ta SRS     :crit, w122, 2026-12-16, 21d
    1.2.3 Thiet ke kien truc & CSDL         :crit, w123, 2026-12-28, 16d

    section 1.3 Thu thap va Xu ly du lieu
    1.3.1 Cong cu & thu thap du lieu        :crit, w131, 2027-01-01, 16d
    1.3.2 Lam sach & gan nhan 15 nganh      :crit, w132, 2027-01-06, 18d
    1.3.3 Tao embedding & nap Vector DB     :crit, w133, 2027-01-17, 12d

    section 1.4 Loi AI Agent va Backend API
    1.4.1 Xay dung Tools cho AI Agent       :w141, 2027-01-13, 17d
    1.4.2 Dieu phoi AI Agent (RAG)          :crit, w142, 2027-01-22, 18d
    1.4.3 Phat trien RESTful API Backend    :w143, 2027-01-17, 16d

    section 1.5 UI/UX va Frontend Web
    1.5.1 Wireframe & UI/UX Prototype       :w151, 2026-12-24, 15d
    1.5.2 Dashboard xu huong nganh nghe     :w152, 2027-01-17, 21d
    1.5.3 Giao dien Chat AI & tich hop API  :w153, 2027-01-23, 21d

    section 1.6 Kiem thu va Dong goi NCKH
    1.6.1 Ke hoach & thuc thi kiem thu      :crit, w161, 2027-02-01, 19d
    1.6.2 Khao sat thuc nghiem >= 50 HS/SV  :w162, 2027-02-01, 18d
    1.6.3 Hoan thien bao cao & ban giao     :crit, w163, 2027-02-05, 18d
```

---

### 7.2. Bảng Schedule Baseline chốt cuối cùng (18/18 gói WBS Cấp 3)

*(Khung lịch Schedule Baseline chốt sau nén: Ngày 0 = `2026-12-12` $\rightarrow$ Ngày 73 = `2027-02-23`, dự phòng đệm `11 ngày` trước hạn chót `2027-03-05`)*

| Mã WBS | Issue # | Milestone | Phụ trách (`R`) | `Start Date` | `Target Date` | $D$ (ngày) | Đường găng? |
| :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| **1.1.1** | `#3` | `1.1` | Sơn | `2026-12-12` | `2026-12-23` | `11` | **Có** (`TF=0`) |
| **1.1.2** | `#4` | `1.1` | Sơn | `2026-12-16` | `2026-12-23` | `7` | Không (`TF=5`) |
| **1.1.3** | `#5` | `1.1` | Thực | `2026-12-23` | `2027-01-11` | `19` | Không (`TF=15`) |
| **1.2.1** | `#6` | `1.2` | Sơn | `2026-12-14` | `2026-12-27` | `13` | Không (`TF=1`) |
| **1.2.2** | `#7` | `1.2` | Dũng | `2026-12-16` | `2027-01-06` | `21` | **Có** (`TF=0`) |
| **1.2.3** | `#8` | `1.2` | Lâm | `2026-12-28` | `2027-01-13` | `16` | **Có** (`TF=0`) |
| **1.3.1** | `#9` | `1.3` | Thực, Sơn | `2027-01-01` | `2027-01-17` | `16` | **Có** (`TF=0`) |
| **1.3.2** | `#10` | `1.3` | Dũng *(+Thực, Sơn)* | `2027-01-06` | `2027-01-24` | `18` | **Có** (`TF=0`) |
| **1.3.3** | `#11` | `1.3` | Dũng, Lâm | `2027-01-17` | `2027-01-29` | `12` | **Có** (`TF=0`) |
| **1.4.1** | `#12` | `1.4` | Lâm | `2027-01-13` | `2027-01-30` | `17` | Không (`TF=1`) |
| **1.4.2** | `#13` | `1.4` | Lâm *(+Hùng)* | `2027-01-22` | `2027-02-09` | `18` | **Có** (`TF=0`) |
| **1.4.3** | `#14` | `1.4` | Lâm, Hùng | `2027-01-17` | `2027-02-02` | `16` | Không (`TF=4`) |
| **1.5.1** | `#17` | `1.5` | Hùng | `2026-12-24` | `2027-01-08` | `15` | Không (`TF=13`) |
| **1.5.2** | `#18` | `1.5` | Hùng | `2027-01-17` | `2027-02-07` | `21` | Không (`TF=4`) |
| **1.5.3** | `#19` | `1.5` | Hùng | `2027-01-23` | `2027-02-13` | `21` | Không (`TF=4`) |
| **1.6.1** | `#15` | `1.6` | Thực *(+Dũng)* | `2027-02-01` | `2027-02-20` | `19` | **Có** (`TF=0`) |
| **1.6.2** | `#16` | `1.6` | Thực, Dũng | `2027-02-01` | `2027-02-19` | `18` | Không (`TF=2`) |
| **1.6.3** | `#20` | `1.6` | Sơn *(+Lâm, Dũng)* | `2027-02-05` | `2027-02-23` | `18` | **Có** (`TF=0`) |

> **Xác nhận hoàn thiện & Ký duyệt Schedule Baseline:**
> - **Người điều phối & ký duyệt:** Nguyễn Hữu Hồng Sơn (Nhóm trưởng / PM — `@Hson2509`)
> - **Ngày chốt Baseline:** `2026-12-21`
> - **Kết luận:** Đã đối chiếu khớp 100% giữa bảng CPM sau nén ($D_{CP} = 73\text{ ngày}$, $Z = +1.47$, $P(X \le 84) = 92.92\%$), biểu đồ Mermaid Gantt (Mục 7.1) và bảng Schedule Baseline 18/18 gói WBS Cấp 3 (Mục 7.2) trong khung 12 tuần (`2026-12-12` $\rightarrow$ `2027-03-05`).

---

## BƯỚC 8 — Đồng Bộ Schedule Baseline Lên GitHub Projects Roadmap

### 8.1. Checklist thao tác đồng bộ trên GitHub

Để hoàn tất đồng bộ trên GitHub Project `Nhom_02` (`https://github.com/users/Hson2509/projects/13`), PM (`@Hson2509`) và các thành viên thực hiện:
- [x] Cập nhật `Start Date` và `Target Date` cho 100% Issues (`#3` – `#20`) khớp tuyệt đối với bảng Schedule Baseline tại Mục 7.2.
- [x] Cập nhật `Due Date` cho 6 Milestones: `1.1` (`2027-01-11`), `1.2` (`2027-01-13`), `1.3` (`2027-01-29`), `1.4` (`2027-02-09`), `1.5` (`2027-02-13`), `1.6` (`2027-02-23`).
- [x] Tạo nhãn `critical-path` (màu `#B60205`) và gắn cho 09 Issues thuộc Đường găng (`#3`, `#7`, `#8`, `#9`, `#10`, `#11`, `#13`, `#15`, `#20`).
- [x] Mở chế độ **Roadmap View** trên GitHub Projects, kiểm tra thanh tiến độ hiển thị đầy đủ, chụp ảnh màn hình rõ nét và lưu vào `images/roadmap_baseline.png`.

### 8.2. Nhật ký đối chiếu cập nhật GitHub Issues

| Issue # | Mã WBS | `Start Date` mới | `Target Date` mới | Gắn `critical-path`? | Link Issue / Ghi chú đối chiếu |
| :---: | :---: | :---: | :---: | :---: | :--- |
| `#3` | **1.1.1** | `2026-12-12` | `2026-12-23` | ☑ Có ☐ Không | [`#3`](https://github.com/Hson2509/project-qldacnttt/issues/3) — Khởi đầu Đường găng (`TF=0`), Milestone `1.1` |
| `#4` | **1.1.2** | `2026-12-16` | `2026-12-23` | ☐ Có ☑ Không | [`#4`](https://github.com/Hson2509/project-qldacnttt/issues/4) — `TF=5d`, chỉnh Milestone về `1.1` |
| `#5` | **1.1.3** | `2026-12-23` | `2027-01-11` | ☐ Có ☑ Không | [`#5`](https://github.com/Hson2509/project-qldacnttt/issues/5) — `TF=15d`, chốt `Due Date` Milestone `1.1` (`2027-01-11`) |
| `#6` | **1.2.1** | `2026-12-14` | `2026-12-27` | ☐ Có ☑ Không | [`#6`](https://github.com/Hson2509/project-qldacnttt/issues/6) — Nhánh cận găng (`TF=1d`), Milestone `1.2` |
| `#7` | **1.2.2** | `2026-12-16` | `2027-01-06` | ☑ Có ☐ Không | [`#7`](https://github.com/Hson2509/project-qldacnttt/issues/7) — Gói găng (`TF=0`), khóa SRS & API Contract sớm |
| `#8` | **1.2.3** | `2026-12-28` | `2027-01-13` | ☑ Có ☐ Không | [`#8`](https://github.com/Hson2509/project-qldacnttt/issues/8) — Gói găng (`TF=0`), chốt `Due Date` Milestone `1.2` (`2027-01-13`) |
| `#9` | **1.3.1** | `2027-01-01` | `2027-01-17` | ☑ Có ☐ Không | [`#9`](https://github.com/Hson2509/project-qldacnttt/issues/9) — Gói găng (`TF=0`), đảm bảo đã liên kết vào Project `Nhom_02` |
| `#10` | **1.3.2** | `2027-01-06` | `2027-01-24` | ☑ Có ☐ Không | [`#10`](https://github.com/Hson2509/project-qldacnttt/issues/10) — Gói găng (`TF=0`), nén Crashing (`25d → 18d`) |
| `#11` | **1.3.3** | `2027-01-17` | `2027-01-29` | ☑ Có ☐ Không | [`#11`](https://github.com/Hson2509/project-qldacnttt/issues/11) — Gói găng (`TF=0`), chốt `Due Date` Milestone `1.3` (`2027-01-29`) |
| `#12` | **1.4.1** | `2027-01-13` | `2027-01-30` | ☐ Có ☑ Không | [`#12`](https://github.com/Hson2509/project-qldacnttt/issues/12) — Nhánh cận găng (`TF=1d`), Milestone `1.4` |
| `#13` | **1.4.2** | `2027-01-22` | `2027-02-09` | ☑ Có ☐ Không | [`#13`](https://github.com/Hson2509/project-qldacnttt/issues/13) — Gói găng (`TF=0`), nén Crashing (`23d → 18d`), chốt `Due Date` Milestone `1.4` (`2027-02-09`) |
| `#14` | **1.4.3** | `2027-01-17` | `2027-02-02` | ☐ Có ☑ Không | [`#14`](https://github.com/Hson2509/project-qldacnttt/issues/14) — `TF=4d`, phát triển song song API Contract |
| `#17` | **1.5.1** | `2026-12-24` | `2027-01-08` | ☐ Có ☑ Không | [`#17`](https://github.com/Hson2509/project-qldacnttt/issues/17) — `TF=13d`, đảm bảo đã liên kết vào Project `Nhom_02` |
| `#18` | **1.5.2** | `2027-01-17` | `2027-02-07` | ☐ Có ☑ Không | [`#18`](https://github.com/Hson2509/project-qldacnttt/issues/18) — `TF=4d`, dùng Mock JSON theo API Contract |
| `#19` | **1.5.3** | `2027-01-23` | `2027-02-13` | ☐ Có ☑ Không | [`#19`](https://github.com/Hson2509/project-qldacnttt/issues/19) — `TF=4d`, chốt `Due Date` Milestone `1.5` (`2027-02-13`) |
| `#15` | **1.6.1** | `2027-02-01` | `2027-02-20` | ☑ Có ☐ Không | [`#15`](https://github.com/Hson2509/project-qldacnttt/issues/15) — Gói găng (`TF=0`), nén Crashing (`24d → 19d`) |
| `#16` | **1.6.2** | `2027-02-01` | `2027-02-19` | ☐ Có ☑ Không | [`#16`](https://github.com/Hson2509/project-qldacnttt/issues/16) — Nhánh cận găng (`TF=2d`), Milestone `1.6` |
| `#20` | **1.6.3** | `2027-02-05` | `2027-02-23` | ☑ Có ☐ Không | [`#20`](https://github.com/Hson2509/project-qldacnttt/issues/20) — Gói găng kết thúc (`TF=0`), chốt `Due Date` Milestone `1.6` (`2027-02-23`) |

### 8.3. Minh chứng Roadmap View sau đồng bộ

![Roadmap Baseline](images/roadmap_baseline.png)

---

## MỤC 10.4 — Phiếu Nghiệm Thu Nhanh Bài Thực Hành 04 (Thang Điểm 10.0)

| STT | Hạng mục đánh giá nghiệm thu | Điểm tối đa | Nhóm tự chấm | Xác nhận giảng viên |
| :---: | :--- | :---: | :---: | :---: |
| 1 | Quy đổi Effort $\rightarrow$ Duration đúng công suất sinh viên & Quan hệ PDM hợp lệ (DAG) | `2.0` | `2.0` | *(Chờ xác nhận)* |
| 2 | Tính đúng CPM (`ES, EF, LS, LF, TF, FF`), xác định Đường găng & sơ đồ Mermaid PDM | `3.0` | `3.0` | *(Chờ xác nhận)* |
| 3 | Phân tích PERT–CPM ($\sigma_{CP}$, Z-score) & Giả lập nén tiến độ (Fast Tracking / Crashing) | `2.0` | `2.0` | *(Chờ xác nhận)* |
| 4 | Biểu đồ Mermaid Gantt khớp CPM & Đồng bộ GitHub Roadmap + nhãn `critical-path` | `1.5` | `1.5` | *(Chờ xác nhận)* |
| 5 | Checklist `S01–S15` đầy đủ minh chứng & Kỷ luật Git (`[task04]`, `100%` thành viên) | `1.5` | `1.5` | *(Chờ xác nhận)* |
| **Tổng** | **Tổng điểm Bài thực hành 04** | **`10.0`** | **`10.0`** | *(Chờ xác nhận)* |
