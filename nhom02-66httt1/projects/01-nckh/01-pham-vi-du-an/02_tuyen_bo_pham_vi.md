# Tuyên Bố Phạm Vi Dự Án (Project Scope Statement)

- **Tên đề tài NCKH:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Mã dự án:** `01-NCKH-CSE392`
- **Nhóm thực hiện:** `nhom02-66httt1`
- **Học phần:** CSE392 - Quản lý dự án Công nghệ thông tin
- **Giảng viên hướng dẫn:** ThS. Đỗ Cường
- **Tài liệu thuộc nhiệm vụ:** Task 01 - Xác định phạm vi dự án từ đề tài NCKH (gói WBS `1.1.1`)

---

## 1. Mục Tiêu Và Định Hướng Phạm Vi

Tài liệu này xác lập ranh giới chính thức của dự án **Hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên**, làm cơ sở đối chiếu cho toàn bộ quá trình thiết kế, phát triển, kiểm thử và nghiệm thu trong **12 tuần** của đội ngũ **05 thành viên**.

### Các chỉ tiêu cam kết cốt lõi (Scope Baseline)
- **Dữ liệu nền:** Thu thập, làm sạch và chuẩn hóa tối thiểu **5.000 mẫu dữ liệu** tin tuyển dụng và báo cáo thị trường lao động Việt Nam, bao phủ tối thiểu **15 nhóm ngành nghề** trọng điểm.
- **Hiệu năng & Chất lượng AI:** Thời gian phản hồi trung bình của AI Agent đạt **< 6 giây/truy vấn**; các tư vấn có trích dẫn dữ liệu thực tế nhằm hạn chế ảo giác (hallucination).
- **Nghiệm thu thực nghiệm:** Tỷ lệ vượt qua test case chức năng cốt lõi đạt **100%**; khảo sát thử nghiệm (UAT) trên tối thiểu **50 học sinh THPT và sinh viên** đạt mức độ hài lòng **≥ 80%**.

---

## 2. Ba Thành Phần Cốt Lõi Trong Phạm Vi Sản Phẩm

Phạm vi kỹ thuật và sản phẩm của hệ thống được cấu thành từ **03 thành phần cốt lõi** dưới đây:

### 2.1. Thành phần 1: Công nghệ lõi (Core Technology & AI Agent)

Thành phần này đóng vai trò "bộ não" xử lý ngôn ngữ tự nhiên, suy luận và phân tích dữ liệu hướng nghiệp:

| Hạng mục | Công nghệ / Phương pháp áp dụng | Vai trò & Phạm vi triển khai cụ thể |
| :--- | :--- | :--- |
| **Mô hình ngôn ngữ lớn (LLM)** | LLM API (OpenAI / Gemini API) | Thực hiện hiểu ngữ cảnh tiếng Việt, phân tích hồ sơ người dùng, tổng hợp lập luận và sinh câu trả lời tư vấn tự nhiên theo văn phong phù hợp từng đối tượng. |
| **Điều phối tác tử (AI Agent Orchestration)** | LangChain / LangGraph (hoặc ReAct / Tool-Calling Agent) | Điều phối luồng suy luận đa bước: nhận diện ý định người dùng (THPT hay Sinh viên) → quyết định gọi công cụ truy vấn → tổng hợp kết quả → phản hồi. |
| **Truy xuất tăng cường (RAG Pipeline)** | Chunking + Embedding Model + Vector Database (ChromaDB / FAISS / Qdrant) | Chuyển đổi dữ liệu mô tả ngành nghề, kỹ năng và báo cáo thị trường thành vector nhúng; truy xuất top-k ngữ cảnh liên quan nhất để làm căn cứ trả lời (grounding). |
| **Bộ công cụ chuyên biệt (Agent Tools)** | Python Function / Tool Calling | 1. **Tool Thống kê xu hướng:** Truy vấn nhu cầu tuyển dụng, mức lương tham chiếu, độ cạnh tranh theo ngành/khu vực.<br>2. **Tool Phân tích Skill Gap:** So sánh kỹ năng hiện có của sinh viên với bộ kỹ năng chuẩn của vị trí mục tiêu.<br>3. **Tool Gợi ý lộ trình:** Đề xuất tổ hợp môn/ngành học (THPT) hoặc lộ trình học tập – dự án (Sinh viên). |
| **Kiểm soát chất lượng đầu ra** | Prompt Engineering + Grounding Citation + Guardrails | Ép Agent trả lời bám sát dữ liệu đã truy xuất, gắn nguồn tham chiếu, từ chối trả lời các câu hỏi ngoài phạm vi hướng nghiệp/thị trường lao động. |

---

### 2.2. Thành phần 2: Hạ tầng và Kiến trúc hệ thống (Infrastructure & Architecture)

Hệ thống được thiết kế theo kiến trúc **4 tầng (4-Tier Web + AI Architecture)** tách biệt rõ ràng giữa giao diện, API nghiệp vụ, lõi AI Agent và tầng dữ liệu, đảm bảo dễ phát triển song song và kiểm thử độc lập.

```mermaid
flowchart TB
    subgraph Client["1. Tầng Giao Diện (Frontend Web)"]
        UI["React / Next.js (Responsive Web)<br/>Dashboard Xu Hướng • Form Hồ Sơ • Khung Chat AI"]
    end

    subgraph API["2. Tầng Dịch Vụ & API (Backend)"]
        BE["Python FastAPI / Flask (RESTful API)<br/>Quản lý phiên • Điều hướng • Rate Limit • Swagger"]
    end

    subgraph AI["3. Tầng Lõi AI Agent & RAG"]
        ORCH["Agent Orchestrator (LangChain / LangGraph)"]
        TOOLS["Agent Tools<br/>(Thống kê ngành • Skill Gap • Gợi ý lộ trình)"]
        LLM["LLM API (Gemini / OpenAI)"]
        ORCH <--> TOOLS
        ORCH <--> LLM
    end

    subgraph Data["4. Tầng Dữ Liệu & Hạ Tầng Lưu Trữ"]
        RDB[("CSDL Quan Hệ<br/>(PostgreSQL / SQLite)<br/>Hồ sơ, Lịch sử chat, Danh mục")]
        VDB[("Vector Database<br/>(ChromaDB / Qdrant)<br/>5.000+ mẫu nhúng")]
        ETL["Data Pipeline (Python)<br/>Crawl • Làm sạch • Chuẩn hóa 15 ngành"]
        ETL --> RDB
        ETL --> VDB
    end

    UI <-->|"HTTPS / JSON"| BE
    BE <--> ORCH
    BE <--> RDB
    TOOLS <--> RDB
    TOOLS <--> VDB
```

#### Chi tiết hạ tầng và triển khai trong phạm vi:
- **Backend & API Contract:** Xây dựng bằng Python (**FastAPI** hoặc Flask), cung cấp các RESTful endpoint chuẩn hóa (`POST /api/chat`, `POST /api/profile/analyze`, `GET /api/trends`, `GET /api/industries`) kèm tài liệu **Swagger/OpenAPI** để Frontend và QA tích hợp đồng bộ.
- **Data Pipeline (ETL):** Tập hợp script Python thu thập dữ liệu công khai, loại bỏ trùng lặp, chuẩn hóa tên kỹ năng/ngành nghề theo **15 nhóm ngành chuẩn**, lưu song song vào CSDL quan hệ (dữ liệu có cấu trúc phục vụ vẽ biểu đồ) và Vector Database (phục vụ tìm kiếm ngữ nghĩa).
- **Môi trường & Vận hành:**
  - Quản lý cấu hình, API key và thông số kết nối qua biến môi trường (`.env`, tuyệt đối không commit lên Git).
  - Đóng gói môi trường chạy chuẩn hóa (Python `venv` / `requirements.txt` hoặc Docker Compose) để mọi thành viên và hội đồng nghiệm thu có thể khởi chạy demo ổn định.
  - Theo dõi log truy vấn, độ trễ phản hồi (`< 6 giây`) và kiểm soát hạn mức (quota) gọi LLM API.

---

### 2.3. Thành phần 3: Nghiệp vụ và Giao diện người dùng (Business Logic & UI/UX)

#### A. Ba luồng nghiệp vụ cốt lõi (Core Business Flows)

| Luồng nghiệp vụ | Đối tượng phục vụ | Đầu vào (Input) | Xử lý nghiệp vụ (Business Logic) | Đầu ra (Output) |
| :--- | :--- | :--- | :--- | :--- |
| **Luồng 1: Tra cứu & Trực quan hóa xu hướng ngành nghề** | Học sinh THPT & Sinh viên | Bộ lọc: nhóm ngành (15 ngành), khu vực, thời gian, kỹ năng. | Truy vấn dữ liệu thống kê đã chuẩn hóa từ CSDL quan hệ; tổng hợp tỷ lệ nhu cầu, mức lương tham chiếu, top kỹ năng. | Biểu đồ cột/đường tương tác, bảng xếp hạng kỹ năng hot, chỉ số cạnh tranh ngành. |
| **Luồng 2: Khảo sát & Đánh giá hồ sơ năng lực** | Phân nhánh riêng:<br>- **THPT**<br>- **Sinh viên** | - **THPT:** Tổ hợp môn thế mạnh, điểm trung bình, sở thích, định hướng.<br>- **SV:** Chuyên ngành, môn đã học, kỹ năng hiện có, dự án/chứng chỉ. | Chuẩn hóa hồ sơ thành cấu trúc JSON; đối chiếu với khung năng lực ngành/vị trí việc làm; tính mức độ phù hợp và phát hiện **Skill Gap**. | Báo cáo tóm tắt hồ sơ năng lực, danh sách ngành/vị trí phù hợp và các kỹ năng còn thiếu cần bổ sung. |
| **Luồng 3: Hỏi – đáp & Tư vấn lộ trình qua AI Agent** | Học sinh THPT & Sinh viên | Câu hỏi ngôn ngữ tự nhiên kèm ngữ cảnh hồ sơ ở Luồng 2. | Agent phân tích ý định, gọi Tools truy xuất Vector DB + CSDL, tổng hợp lập luận và tạo lộ trình cá nhân hóa. | Câu trả lời chi tiết, lộ trình học tập/kỹ năng theo từng giai đoạn kèm **trích dẫn số liệu thị trường**. |

#### B. Đặc tả Giao diện người dùng (UI/UX Scope)
1. **Màn hình Trang chủ & Chọn đối tượng (Landing / Mode Switcher):**
   - Giới thiệu nhanh mục tiêu hệ thống, cho phép người dùng chọn ngay vai trò **Học sinh THPT** hoặc **Sinh viên đại học** để điều chỉnh ngôn ngữ và biểu mẫu tương ứng.
2. **Màn hình Dashboard Xu hướng ngành nghề:**
   - Bộ lọc trực quan theo 15 nhóm ngành, thanh tìm kiếm kỹ năng.
   - Hệ thống thẻ chỉ số (KPI Cards) và biểu đồ tương tác (nhu cầu tuyển dụng, phân bố mức lương, kỹ năng được yêu cầu nhiều nhất).
3. **Màn hình Khảo sát Hồ sơ cá nhân (Profile Intake Form):**
   - Biểu mẫu từng bước (multi-step hoặc thẻ chọn tag kỹ năng/sở thích) gọn nhẹ, tránh gây quá tải thông tin cho học sinh THPT.
4. **Màn hình Trò chuyện AI Agent (AI Career Advisor Chat):**
   - Khung chat thời gian thực hiển thị trạng thái đang phân tích ("Agent đang tra cứu dữ liệu ngành...").
   - Tích hợp **nút gợi ý câu hỏi nhanh (Quick Prompts)**, hiển thị **nguồn dữ liệu trích dẫn** và hỗ trợ xuất/lưu nội dung tư vấn lộ trình.
5. **Yêu cầu trải nghiệm (UX):** Giao diện Web **Responsive** (tương thích tốt trên màn hình Desktop/Laptop và trình duyệt di động), thiết kế thống nhất theo bộ Wireframe/Prototype của nhóm.

---

## 3. Danh Mục Sản Phẩm Bàn Giao (Deliverables) & Tiêu Chí Nghiệm Thu

| Mã WBS | Sản phẩm bàn giao (Deliverable) | Mô tả cụ thể | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :---: | :--- | :--- | :--- |
| `1.1`, `1.2` | **Bộ hồ sơ Phạm vi & Đặc tả (SRS, Kiến trúc)** | Tài liệu phạm vi (`01`–`05`), SRS, sơ đồ kiến trúc 4 tầng, ERD và luồng Agent. | Đầy đủ nội dung, thống nhất giữa các tài liệu, được PM và GVHD thông qua. |
| `1.3` | **Bộ dữ liệu & Vector DB** | Script ETL, dữ liệu sạch (`JSON/CSV`) và kho Vector DB đã nạp chỉ mục. | Đạt **≥ 5.000 mẫu** hợp lệ, phân loại đúng **≥ 15 nhóm ngành**, không có dữ liệu rác/trùng lặp lớn. |
| `1.4` | **Lõi AI Agent & Backend API** | Mã nguồn Python AI Agent, Agent Tools, RAG Pipeline và RESTful API. | Phản hồi trung bình **< 6 giây/truy vấn**; có trích dẫn dữ liệu; Swagger API hoạt động đầy đủ. |
| `1.5` | **Ứng dụng Web Frontend** | Giao diện Dashboard biểu đồ, Form hồ sơ THPT/SV và Khung Chat AI. | Kết nối thông suốt Backend API; hiển thị đúng trên Desktop & Mobile; không lỗi giao diện nghiêm trọng. |
| `1.6` | **Hồ sơ Kiểm thử & Báo cáo NCKH** | Test Plan, Test Cases, Test Report, dữ liệu khảo sát UAT và Báo cáo/Slide NCKH. | **100% test case cốt lõi Pass**; khảo sát **≥ 50 người dùng** đạt mức hài lòng **≥ 80%**. |

---

## 4. Ranh Giới Phạm Vi (In-Scope vs. Out-of-Scope)

| Trong phạm vi (In-Scope) | Ngoài phạm vi (Out-of-Scope) |
| :--- | :--- |
| - Phát triển **Web Prototype Responsive** (chạy trên trình duyệt máy tính & điện thoại).<br>- Phục vụ 02 đối tượng: **Học sinh THPT** và **Sinh viên đại học**.<br>- Tập trung dữ liệu thị trường lao động **Việt Nam** với **≥ 15 nhóm ngành**.<br>- Sử dụng LLM thông qua **API có sẵn** kết hợp RAG & Tool-calling.<br>- Lưu trữ lịch sử phiên làm việc cơ bản phục vụ tư vấn và đánh giá NCKH. | - Xây dựng ứng dụng di động native (**iOS / Android**) hoặc phần mềm **Desktop** riêng.<br>- Tích hợp **cổng thanh toán**, gói thu phí thuê bao (subscription) hoặc thương mại hóa.<br>- Hệ thống quản trị đa vai trò phức tạp cho nhà trường, sở giáo dục hoặc doanh nghiệp tuyển dụng.<br>- Tự huấn luyện (pre-train) hoặc fine-tune mô hình LLM quy mô lớn từ đầu.<br>- Thu thập dữ liệu cá nhân nhạy cảm hoặc dữ liệu từ nền tảng cấm crawl/vi phạm bản quyền.<br>- Thay thế vai trò tư vấn tuyển sinh chính thức hoặc cam kết bảo đảm việc làm. |

---

## 5. Phân Loại Độ Ưu Tiên Yêu Cầu Theo Mô Hình MoSCoW

Để kiểm soát chặt chẽ tiến độ **12 tuần** với đội ngũ **05 thành viên** và tránh phình phạm vi (Scope Creep), toàn bộ tính năng và hạng mục kỹ thuật của hệ thống được phân loại độ ưu tiên theo mô hình **MoSCoW**:

| Mức ưu tiên | Ý nghĩa trong dự án | Danh mục tính năng / hạng mục cụ thể | Liên kết thành phần |
| :---: | :--- | :--- | :--- |
| **M – Must Have**<br>*(Bắt buộc)* | Tính năng cốt lõi không thể thiếu; nếu thiếu hệ thống không thể nghiệm thu MVP và NCKH. | - Pipeline thu thập, làm sạch **≥ 5.000 mẫu dữ liệu** thuộc **≥ 15 nhóm ngành** và nạp vào Vector DB + CSDL quan hệ.<br>- Lõi **AI Agent + RAG** kết hợp bộ 3 Tools (Thống kê xu hướng, Phân tích Skill Gap, Gợi ý lộ trình) có trích dẫn dữ liệu, phản hồi **< 6 giây**.<br>- Backend **RESTful API** (`FastAPI/Flask`) kèm Swagger docs cho chat, phân tích hồ sơ và lấy dữ liệu biểu đồ.<br>- **3 luồng nghiệp vụ & UI chính:** Chọn đối tượng (THPT / Sinh viên), Dashboard biểu đồ xu hướng ngành, Form khảo sát hồ sơ và Khung Chat AI Responsive.<br>- Đóng gói môi trường chạy ổn định (`.env`, `venv`/Docker) và hoàn thiện bộ kiểm thử + khảo sát **≥ 50 người dùng**. | Công nghệ lõi, Hạ tầng & Kiến trúc, Nghiệp vụ & UI |
| **S – Should Have**<br>*(Nên có)* | Quan trọng giúp tăng tính trực quan và chiều sâu tư vấn, triển khai ngay khi hoàn tất nhóm Must Have. | - **Quick Prompts** (gợi ý câu hỏi nhanh theo ngữ cảnh THPT/Sinh viên) trên khung Chat AI.<br>- **Xuất/lưu kết quả tư vấn lộ trình** (dạng Markdown/PDF hoặc lưu lịch sử phiên chat để xem lại).<br>- Bộ lọc nâng cao trên Dashboard (lọc chéo theo khu vực địa lý, cấp bậc vị trí thực tập/fresher/junior, mức lương).<br>- So sánh trực tiếp **2–3 ngành nghề hoặc 2 vị trí việc làm** trên cùng một biểu đồ/bảng đối chiếu. | Nghiệp vụ & UI, Công nghệ lõi |
| **C – Could Have**<br>*(Có thể có)* | Tính năng mở rộng giúp nâng cao trải nghiệm nếu còn dư thời gian và quota API ở giai đoạn cuối. | - Tích hợp đọc/phân tích file **CV hoặc bảng điểm PDF** tải lên để tự động điền hồ sơ kỹ năng cho sinh viên.<br>- Cơ chế **đánh giá phản hồi (Thumbs Up / Thumbs Down)** ngay dưới câu trả lời của AI Agent phục vụ thống kê UAT.<br>- Tích hợp cơ chế **Streaming response** (hiển thị chữ chạy theo thời gian thực) và caching câu hỏi phổ biến để giảm chi phí token. | Công nghệ lõi, Nghiệp vụ & UI, Hạ tầng |
| **W – Won't Have**<br>*(Không làm trong kỳ này)* | Hạng mục nằm ngoài ranh giới dự án NCKH hiện tại, hoãn sang các giai đoạn phát triển tiếp theo. | - Ứng dụng di động native (**iOS / Android**) hoặc phần mềm **Desktop**.<br>- Cổng thanh toán, gói thuê bao trả phí (subscription) hoặc hệ thống quản trị đa vai trò cho trường học/doanh nghiệp.<br>- Tự huấn luyện (**pre-train / fine-tune**) mô hình LLM từ đầu.<br>- Thu thập dữ liệu cá nhân nhạy cảm hoặc dữ liệu từ nền tảng cấm crawl. | Ngoài phạm vi (Out-of-Scope) |

---

## 6. Giả Định (Assumptions) Và Ràng Buộc (Constraints)

### 5.1. Giả định (Assumptions)
1. Nguồn dữ liệu tuyển dụng công khai và báo cáo thị trường lao động Việt Nam có thể truy cập hợp pháp để thu thập đủ **≥ 5.000 mẫu** trong giai đoạn phát triển.
2. Dịch vụ LLM API và Embedding API hoạt động ổn định, không gián đoạn kéo dài trong suốt quá trình phát triển và bảo vệ đề tài.
3. Nhóm tiếp cận được tối thiểu **50 học sinh THPT và sinh viên** tham gia khảo sát và trải nghiệm thử nghiệm (UAT) đúng tiến độ.

### 5.2. Ràng buộc (Constraints)
1. **Thời gian:** Tổng thời gian thực hiện cố định trong **12 tuần** theo lịch học phần CSE392 và nghiệm thu NCKH.
2. **Nhân lực:** Đội ngũ gồm **05 thành viên** (`PM`, `BA`, `AI/Backend Dev`, `Frontend/UI Dev`, `QA/Tester`) làm việc bán thời gian song song với lịch học.
3. **Ngân sách & Hạ tầng:** Dự án sử dụng tài nguyên miễn phí hoặc chi phí thấp (free-tier / quota sinh viên cho LLM API, chạy demo trên máy cục bộ hoặc cloud tier miễn phí).
4. **Quy chuẩn Git/GitHub:** Mọi tài liệu và mã nguồn bắt buộc lưu trữ đúng cấu trúc trong thư mục `nhom02-66httt1/` trên nhánh `nhom02-66httt1`, tuân thủ quy trình kiểm soát thay đổi tại `05_kiem_soat_pham_vi.md`.
