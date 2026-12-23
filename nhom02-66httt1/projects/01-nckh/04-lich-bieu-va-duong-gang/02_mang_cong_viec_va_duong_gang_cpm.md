# Mạng Công Việc PDM, Tính Toán CPM Và Phân Tích PERT–CPM (Z-Score)

- **Tên dự án:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Mã dự án:** `01-NCKH-CSE392`
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Giảng viên hướng dẫn:** ThS. Đỗ Cường
- **Người biên soạn (Phụ trách chính):** Nguyễn Đức Tùng Lâm (MSV: `2451160802` - Thành viên Dev AI/Backend)
- **Tài liệu tham chiếu đầu vào:**
  - `../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` (Quỹ giờ khả dụng thực tế/tuần của 05 thành viên với `Focus Factor = 0.75`)
  - `../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` (Nỗ lực kỳ vọng $E$ và độ lệch chuẩn $\sigma_E$ cho 18 gói WBS Cấp 3)
  - `../01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md` (Khung thời gian thực hiện 12–14 tuần: `84–98 ngày lịch`)

---

## 1. Quy Đổi Thời Lượng ($E \rightarrow D$) Và Thiết Lập Quan Hệ PDM (Tóm Tắt Đầu Vào)

Áp dụng đúng công thức quy chuẩn của Bài thực hành 04 (không chia cho 8 giờ/ngày như nhân sự toàn thời gian):
$$D_{\text{tuần}} = \frac{E_{\text{gói}}}{\sum \text{Giờ khả dụng/tuần của TV phụ trách}}, \qquad D = \lceil D_{\text{tuần}} \times 7 \rceil \text{ (ngày lịch)}$$

Trong đó quỹ giờ khả dụng thực tế từ tệp `01_co_cau_va_nang_luc_nguon_luc.md`: **Sơn (PM), Dũng (BA), Hùng (FE/UI), Thực (QA)** = `9.0 h/tuần`; **Lâm (AI/BE)** = `10.5 h/tuần`.

*(Ghi chú: Toàn bộ các giá trị $D$ và quan hệ PDM dưới đây đã được đồng bộ 100% với tệp `01_quan_he_phu_thuoc_va_thoi_luong.md`; toàn bộ 18 gói WBS Cấp 3 tạo thành đồ thị có hướng không chu trình — **DAG** hợp lệ, không vòng lặp, không nút mồ côi.)*

---

## 2. Bảng Tính Toán CPM Đầy Đủ Cho 100% (18/18) Gói WBS Cấp 3 (Bước 3)

**Quy ước tính toán:** Mốc khởi đầu tại **Ngày 0** ($ES_{1.1.1} = 0$); duyệt xuôi $EF_i = ES_i + D_i$; tổng thời lượng dự án $T_{\text{dự án}} = \max_i(EF_i) = \mathbf{95\text{ ngày lịch}}$; duyệt ngược $LF_{\text{cuối}} = 95$, $LS_i = LF_i - D_i$; dự trữ toàn phần $TF_i = LS_i - ES_i = LF_i - EF_i$; dự trữ tự do $FF_i = \min_{j \in Succ(i)}(\text{khoảng hở}_{ij})$.

| Mã WBS | Tên gói công việc | $D$ (ngày) | Tiền nhiệm (PDM + Lag) | $ES$ | $EF$ | $LS$ | $LF$ | $TF$ | $FF$ | Găng ($TF=0$)? |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | Xác định mục tiêu, phạm vi và kế hoạch | 11 | `—` *(Khởi đầu)* | 0 | 11 | 0 | 11 | **0** | **0** | **Có** |
| **1.1.2** | Thiết lập môi trường làm việc nhóm | 7 | `1.1.1 (SS + 4d)` | 4 | 11 | 13 | 20 | 9 | 9 | Không |
| **1.1.3** | Giám sát tiến độ, rủi ro và phạm vi | 19 | `1.1.1 (FS)` | 11 | 30 | 31 | 50 | 20 | 20 | Không |
| **1.2.1** | Nghiên cứu tổng quan & mô hình liên quan | 13 | `1.1.1 (SS + 4d)` | 4 | 17 | 7 | 20 | 3 | 3 | Không |
| **1.2.2** | Thu thập yêu cầu & viết đặc tả SRS | 21 | `1.1.1 (SS + 4d)` | 4 | 25 | 4 | 25 | **0** | **0** | **Có** |
| **1.2.3** | Thiết kế kiến trúc hệ thống & CSDL | 16 | `1.1.2 (FS)`, `1.2.1 (FS)`, `1.2.2 (SS + 16d)` | 20 | 36 | 20 | 36 | **0** | **0** | **Có** |
| **1.3.1** | Xây dựng công cụ thu thập dữ liệu | 16 | `1.2.3 (SS + 4d)` | 24 | 40 | 24 | 40 | **0** | **0** | **Có** |
| **1.3.2** | Làm sạch, chuẩn hóa và gán nhãn dữ liệu | 25 | `1.3.1 (SS + 5d)` | 29 | 54 | 29 | 54 | **0** | **0** | **Có** |
| **1.3.3** | Tạo embedding và nạp Vector Database | 12 | `1.3.2 (SS + 14d)` | 43 | 55 | 43 | 55 | **0** | **0** | **Có** |
| **1.4.1** | Xây dựng các Tools cho AI Agent | 17 | `1.2.3 (FS)` | 36 | 53 | 38 | 55 | 2 | 0 | Không |
| **1.4.2** | Lập trình điều phối AI Agent (RAG) | 23 | `1.3.3 (SS + 5d)`, `1.4.1 (SS + 10d)` | 48 | 71 | 48 | 71 | **0** | **0** | **Có** |
| **1.4.3** | Phát triển RESTful API Backend | 16 | `1.4.1 (SS + 7d)` | 43 | 59 | 45 | 61 | 2 | 0 | Không |
| **1.5.1** | Thiết kế Wireframe và UI/UX Prototype | 15 | `1.2.2 (SS + 10d)` | 14 | 29 | 30 | 45 | 16 | 14 | Không |
| **1.5.2** | Xây dựng Dashboard xu hướng ngành nghề | 21 | `1.3.2 (SS + 14d)`, `1.4.3 (SS)`, `1.5.1 (FS)` | 43 | 64 | 45 | 66 | 2 | 0 | Không |
| **1.5.3** | Xây dựng giao diện Chat AI & tích hợp API | 25 | `1.4.3 (SS + 7d)`, `1.5.2 (SS + 10d)` | 53 | 78 | 55 | 80 | 2 | 2 | Không |
| **1.6.1** | Lập kế hoạch và thực thi kiểm thử | 24 | `1.1.3 (SS + 30d)`, `1.4.2 (FS - 10d)`, `1.5.3 (FF + 5d)` | 61 | 85 | 61 | 85 | **0** | **0** | **Có** |
| **1.6.2** | Khảo sát thực nghiệm người dùng | 18 | `1.6.1 (SS + 10d)` | 71 | 89 | 73 | 91 | 2 | 2 | Không |
| **1.6.3** | Hoàn thiện báo cáo NCKH và bàn giao | 26 | `1.6.1 (SS + 8d)`, `1.6.2 (FF + 4d)` | 69 | **95** | 69 | **95** | **0** | **0** | **Có** |

### Tự kiểm tra toán học CPM (Mục 3.3 Bài thực hành 04)
- [x] $EF_i = ES_i + D_i$ và $LS_i = LF_i - D_i$ đúng 100% trên cả 18 dòng.
- [x] $TF_i = LS_i - ES_i = LF_i - EF_i \ge 0$ đúng 100% trên cả 18 dòng.
- [x] $0 \le FF_i \le TF_i$ thỏa mãn ở mọi gói (không có gói nào $FF > TF$).
- [x] Tổng thời lượng dự án $T_{\text{dự án}} = \max(EF_i) = \mathbf{95\text{ ngày}}$ khớp chính xác với chuỗi Đường găng liên tục từ `1.1.1` đến `1.6.3`.

---

## 3. Sơ Đồ Mạng PDM (Mermaid) Và Phân Tích Đường Găng / Cận Găng (Bước 4)

### 3.1. Sơ đồ mạng PDM (`flowchart LR` tô nổi Đường găng)

```mermaid
flowchart LR
    W111["1.1.1 (11d)<br/>ES:0 EF:11 | TF:0"]:::crit
    W112["1.1.2 (7d)<br/>ES:4 EF:11 | TF:9"]
    W113["1.1.3 (19d)<br/>ES:11 EF:30 | TF:20"]
    W121["1.2.1 (13d)<br/>ES:4 EF:17 | TF:3"]
    W122["1.2.2 (21d)<br/>ES:4 EF:25 | TF:0"]:::crit
    W123["1.2.3 (16d)<br/>ES:20 EF:36 | TF:0"]:::crit
    W131["1.3.1 (16d)<br/>ES:24 EF:40 | TF:0"]:::crit
    W132["1.3.2 (25d)<br/>ES:29 EF:54 | TF:0"]:::crit
    W133["1.3.3 (12d)<br/>ES:43 EF:55 | TF:0"]:::crit
    W141["1.4.1 (17d)<br/>ES:36 EF:53 | TF:2"]
    W142["1.4.2 (23d)<br/>ES:48 EF:71 | TF:0"]:::crit
    W143["1.4.3 (16d)<br/>ES:43 EF:59 | TF:2"]
    W151["1.5.1 (15d)<br/>ES:14 EF:29 | TF:16"]
    W152["1.5.2 (21d)<br/>ES:43 EF:64 | TF:2"]
    W153["1.5.3 (25d)<br/>ES:53 EF:78 | TF:2"]
    W161["1.6.1 (24d)<br/>ES:61 EF:85 | TF:0"]:::crit
    W162["1.6.2 (18d)<br/>ES:71 EF:89 | TF:2"]
    W163["1.6.3 (26d)<br/>ES:69 EF:95 | TF:0"]:::crit

    W111 -->|"SS+4d"| W112
    W111 -->|"FS"| W113
    W111 -->|"SS+4d"| W121
    W111 -->|"SS+4d"| W122
    W112 -->|"FS"| W123
    W121 -->|"FS"| W123
    W122 -->|"SS+16d"| W123
    W122 -->|"SS+10d"| W151
    W123 -->|"SS+4d"| W131
    W123 -->|"FS"| W141
    W131 -->|"SS+5d"| W132
    W132 -->|"SS+14d"| W133
    W132 -->|"SS+14d"| W152
    W133 -->|"SS+5d"| W142
    W141 -->|"SS+10d"| W142
    W141 -->|"SS+7d"| W143
    W143 -->|"SS"| W152
    W143 -->|"SS+7d"| W153
    W151 -->|"FS"| W152
    W152 -->|"SS+10d"| W153
    W142 -->|"FS-10d"| W161
    W153 -->|"FF+5d"| W161
    W113 -->|"SS+30d"| W161
    W161 -->|"SS+10d"| W162
    W161 -->|"SS+8d"| W163
    W162 -->|"FF+4d"| W163

    classDef crit fill:#FEF2F2,stroke:#B91C1C,stroke-width:2.5px,color:#991B1B;
```

### 3.2. Bảng tổng hợp Đường găng và các nhánh cận găng (Near-Critical)

| Loại nhánh | Chuỗi mã WBS liên tiếp | Tổng thời lượng (ngày) | $TF$ nhỏ nhất | Nhận xét mức rủi ro tiến độ |
| :--- | :--- | :---: | :---: | :--- |
| **Đường găng 1 (CP1)** | `1.1.1 → 1.2.2 → 1.2.3 → 1.3.1 → 1.3.2 → 1.3.3 → 1.4.2 → 1.6.1 → 1.6.3` | **95 ngày** | **0 ngày** | **Rủi ro tối đa:** Bất kỳ gói nào trên chuỗi này trễ 1 ngày đều đẩy hạn chót toàn dự án trễ tương ứng 1 ngày. Trong đó gói `1.4.2` ($\sigma_E = 4.67$h) và `1.6.1` ($\sigma_E = 4.00$h) có độ bất định cao nhất. |
| **Nhánh cận găng 1** | `1.4.1 → 1.4.3 → 1.5.2 → 1.5.3` | 93 ngày *(tính đến giao điểm `1.6.1`)* | **2 ngày** | **Rất dễ thành đường găng mới:** Chỉ cần tích hợp API Backend (`1.4.3`) hoặc Chat AI Frontend (`1.5.3`) trễ > 2 ngày thì toàn bộ nhánh Frontend/API sẽ trở thành đường găng mới. |
| **Nhánh cận găng 2** | `1.6.2` *(Khảo sát thực nghiệm ≥ 50 HS/SV)* | 93 ngày *(tới `1.6.3`)* | **2 ngày** | Nếu chậm thu thập đủ 50 phiếu khảo sát UAT quá 2 ngày sẽ làm trễ mốc hoàn thiện báo cáo `1.6.3`. |
| **Nhánh cận găng 3** | `1.2.1` *(Nghiên cứu tổng quan & mô hình liên quan)* | 92 ngày | **3 ngày** | Cần hoàn tất tổng hợp mô hình RAG/Agent đúng hạn để không cản trở thiết kế kiến trúc `1.2.3`. |

---

## 4. Kết Hợp PERT + CPM: Tính Độ Lệch Chuẩn Đường Găng Và Z-Score (Bước 5)

### 4.1. Bảng quy đổi độ lệch chuẩn thời lượng (chỉ 09 gói thuộc Đường găng CP1)

Áp dụng công thức quy chuẩn (chỉ cộng phương sai $\sigma^2_{D,i}$ của các gói có $TF = 0$):
$$\sigma_{D,i} = \frac{\sigma_{E,i}}{\text{Quỹ giờ khả dụng/tuần}} \times 7 \text{ (ngày lịch)}$$

| Mã WBS (thuộc CP1) | Tên gói công việc | $E$ (h) | $\sigma_E$ (h) | Quỹ giờ/tuần (h/w) | $D_i$ (ngày) | $\sigma_{D,i}$ (ngày) | Phương sai $\sigma^2_{D,i}$ ($\text{ngày}^2$) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | Xác định mục tiêu, phạm vi và kế hoạch | 14.0 | 1.33 | 9.0 | 11 | 1.03 | 1.07 |
| **1.2.2** | Thu thập yêu cầu & viết đặc tả SRS | 27.0 | 3.00 | 9.0 | 21 | 2.33 | 5.44 |
| **1.2.3** | Thiết kế kiến trúc hệ thống & CSDL | 23.0 | 3.00 | 10.5 | 16 | 2.00 | 4.00 |
| **1.3.1** | Xây dựng công cụ thu thập dữ liệu | 24.0 | 4.00 | 10.5 | 16 | 2.67 | 7.11 |
| **1.3.2** | Làm sạch, chuẩn hóa và gán nhãn dữ liệu | 31.0 | 3.67 | 9.0 | 25 | 2.85 | 8.15 |
| **1.3.3** | Tạo embedding và nạp Vector Database | 17.0 | 2.33 | 10.5 | 12 | 1.55 | 2.41 |
| **1.4.2** | Lập trình điều phối AI Agent (RAG) | 34.0 | 4.67 | 10.5 | 23 | **3.11** | **9.69** |
| **1.6.1** | Lập kế hoạch và thực thi kiểm thử | 30.0 | 4.00 | 9.0 | 24 | **3.11** | **9.68** |
| **1.6.3** | Hoàn thiện báo cáo NCKH và bàn giao | 33.0 | 3.67 | 9.0 | 26 | 2.85 | 8.15 |
| **Tổng trên CP1** | **09 gói thuộc Đường găng** | — | — | — | $D_{CP} = \mathbf{95}$ | — | $\sum \sigma^2_{D,i} = \mathbf{55.71}$ |

### 4.2. Phiếu tính Z-score và kết luận khả thi tiến độ

Theo tệp `01_tong_quan_va_muc_tieu.md` và `01_co_cau_va_nang_luc_nguon_luc.md`, nhóm đối chiếu cả **mốc chuẩn 12 tuần ($T_{\text{mục tiêu}} = 84\text{ ngày}$)** và **mốc trần học phần 14 tuần ($T_{\text{trần}} = 98\text{ ngày}$)**:

| Thông số thống kê | Biểu thức thay số | Mốc chuẩn 12 tuần ($T = 84$ ngày) | Mốc trần 14 tuần ($T = 98$ ngày) |
| :--- | :--- | :---: | :---: |
| **Tổng thời lượng Đường găng ($D_{CP}$)** | $T_{\text{dự án}}$ trên chuỗi CP1 | **95 ngày** | **95 ngày** |
| **Tổng phương sai trên Đường găng** | $\sum_{i \in CP1} \sigma^2_{D,i}$ | **55.71 $\text{ngày}^2$** | **55.71 $\text{ngày}^2$** |
| **Độ lệch chuẩn Đường găng ($\sigma_{CP}$)** | $\sqrt{55.71}$ | **7.46 ngày** | **7.46 ngày** |
| **Hạn chót mục tiêu ($T_{\text{mục tiêu}}$)** | Số ngày lịch từ Ngày 0 đến hạn nộp | **84 ngày** | **98 ngày** |
| **Chỉ số chuẩn hóa $Z$** | $Z = \dfrac{T_{\text{mục tiêu}} - D_{CP}}{\sigma_{CP}}$ | $Z = \dfrac{84 - 95}{7.46} = \mathbf{-1.47}$ | $Z = \dfrac{98 - 95}{7.46} = \mathbf{+0.40}$ |
| **Xác suất hoàn thành đúng hạn $P(X \le T)$** | Tra bảng phân phối chuẩn chuẩn hóa | **7.03%** | **65.61%** |
| **Kết luận hành động** | So sánh với ngưỡng chuẩn $P \ge 85\%$ ($Z \ge +1.04$) | **Không khả thi ($Z < 0$)** → Bắt buộc nén tiến độ ở Bước 6 | **Chưa đạt chuẩn ($65.61\% < 85\%$)** → Cần nén tiến độ ở Bước 6 |

> **Đề xuất chuyển tiếp sang Bước 6 (`03_bieu_do_gantt_va_toi_uu_tien_do.md`):** Gói kỹ thuật có độ bất định $\sigma_D$ lớn nhất trên Đường găng là **`1.4.2` — Lập trình điều phối AI Agent (RAG)** ($\sigma_{D} = 3.11\text{ ngày}$, $\sigma_E = 4.67\text{ giờ}$). Với hiện trạng $D_{CP} = 95\text{ ngày}$ chưa đạt ngưỡng tin cậy $P \ge 85\%$ ở cả hai mốc 84 và 98 ngày, nhóm cần áp dụng **Fast Tracking / Crashing** ở Bước 6 (đặc biệt điều phối nhân lực dư tải `< 60%` như Sơn/Thực hỗ trợ các gói thuộc Đường găng) để rút ngắn $D_{CP}$ xuống mức an toàn trước khi chốt Schedule Baseline.
