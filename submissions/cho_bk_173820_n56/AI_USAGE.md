# Báo cáo sử dụng AI — Chợ BK (173820_n56 / CS-13)

> **Vị trí file:** Gốc thư mục submission (`submissions/cho_bk_173820_n56/AI_USAGE.md`)  
> **Phạm vi đối chiếu:** PR #68 — commit tham chiếu `e38c6a5`  
> **Cam kết ẩn danh (Zero PII/PHI):** Toàn bộ thành viên được mã hóa theo `173820_n56_tv*`; không đưa họ tên thật, MSSV, email `@sis.hust.edu.vn` thật, mật khẩu thật hoặc API key/secret vào prompt AI hay repo công khai.

## 1. Công cụ AI đã sử dụng & thời điểm
| Công cụ AI | Phiên bản / Nhà cung cấp | Thời điểm sử dụng | Mục đích chính |
|---|---|---|---|
| **ChatGPT** | OpenAI | Tuần 10–16 | Gợi ý dàn ý SRS, User Stories, kịch bản BDD, RTM; gợi ý cấu trúc component React và rà soát diễn đạt báo cáo. |
| **Gemini** | Google | Tuần 10–16 | Chuyển đổi/gợi ý mã Mermaid (C4, DFD, lưu đồ quy trình) sang draw.io; biên tập `README.md`, `AI_USAGE.md`, `PHAN_BIEN.md`. |
| **Claude** | Anthropic | Tuần 12–16 | Rà soát logic mã nguồn `src/index.html`, góp ý tối ưu giao diện/UX, kiểm tra bảo mật cơ bản (XSS, phân quyền) và xử lý lỗi kết nối Firebase REST API. |

- **Thành viên sử dụng (ẩn danh):** `173820_n56_tv1`, `173820_n56_tv2`, `173820_n56_tv3`.

## 2. Phạm vi sử dụng & cách nhóm kiểm chứng/chỉnh sửa
| Hạng mục | AI hỗ trợ | Cách nhóm tự kiểm chứng & chỉnh sửa trước khi nộp |
|---|---|---|
| **Tài liệu phân tích & sơ đồ (SRS, C4, ERD, DFD, Use Case)** | Đề xuất cấu trúc mục, viết nháp BDD/test case, chuyển đổi mã sơ đồ Mermaid. | Đối chiếu trực tiếp với hệ thống thật, vẽ/chỉnh lại toàn bộ trên 1 file `draw.io` nhiều tab có đánh số; đối khớp số liệu khảo sát thật (`n = 34` nhu cầu ban đầu, `n = 21` đánh giá MVP). |
| **Mã nguồn (`src/index.html`)** | Gợi ý component React 18, class Tailwind CSS, xử lý gọi Firebase Realtime Database REST API. | Cả nhóm đọc hiểu và duyệt chéo trước khi ghép code; chạy thử trên máy sạch bằng `python -m http.server 8000` và kiểm thử thực tế **15 Test Case** trên bản demo Netlify. |
| **Kiểm thử, bảo mật & ẩn danh** | Gợi ý checklist kiểm tra bảo mật (XSS, validate input, phân quyền). | Tự rà soát thủ công toàn bộ repo công khai, gỡ bỏ MSSV/email thật, chỉ giữ tài khoản mẫu giả (`synthetic`). |
| **Báo cáo cuối kỳ, Slide & Phản biện** | Gợi ý bố cục, rà soát chính tả và chuẩn hóa diễn đạt `README.md`, `PHAN_BIEN.md`. | Đọc duyệt chéo để đảm bảo báo cáo khớp 100% với bản demo và không phóng đại tính năng. |

## 3. Giới hạn & lỗi của AI nhóm đã phát hiện và xử lý (3 ví dụ cụ thể)
1. **Mô tả sai tính năng vượt quá phạm vi MVP (Hallucination):**
   - *Lỗi phát hiện:* Trong bản nháp tài liệu, AI từng tự thêm mô tả rằng hệ thống có *"chức năng giỏ hàng"*, *"thanh toán trung gian"* và đã hoàn tất *"gửi mã OTP tự động qua email `@sis.hust.edu.vn`"*.
   - *Cách xử lý:* Nhóm đối chiếu với mã nguồn `src/index.html` và bản demo Netlify, xóa bỏ hoàn toàn nội dung về giỏ hàng/thanh toán trung gian (đưa vào mục *Ngoài phạm vi / Out of scope*), đồng thời ghi nhận trung thực **`TC04` (OTP tự động) là Không đạt** — là giới hạn hiện tại của MVP.
2. **Đề xuất công nghệ cũ không còn khớp kiến trúc thật:**
   - *Lỗi phát hiện:* AI đôi khi sinh hướng dẫn/cấu trúc dữ liệu theo **Google Sheets & AppSheet** (giai đoạn thử nghiệm ban đầu) hoặc dùng thư viện ngoài không tương thích khi đóng gói single-file HTML.
   - *Cách xử lý:* Nhóm loại bỏ các gợi ý cũ, chuẩn hóa toàn bộ tài liệu và code theo đúng kiến trúc thực tế: **Single-Page App (`src/index.html` — React 18 UMD + Tailwind CSS CDN) + Firebase Realtime Database (REST API) + Netlify**.
3. **Thiếu cảnh báo rủi ro bảo mật phía server khi gọi Firebase từ client:**
   - *Lỗi phát hiện:* Đoạn mã AI gợi ý gọi trực tiếp REST API Firebase từ Frontend nhưng không nhắc đến rủi ro vượt quyền hoặc chèn mã độc XSS qua tiêu đề/mô tả/tin nhắn.
   - *Cách xử lý:* Nhóm bổ sung kiểm tra dữ liệu đầu vào ở tầng ứng dụng, ghi nhận rõ rủi ro bảo mật tại **mục 9.5** của báo cáo và `PHAN_BIEN.md`, đồng thời chỉ dùng dữ liệu giả lập (`synthetic`) khi demo.

## 4. Đánh giá chất lượng đầu ra AI & đối chiếu lịch sử commit/PR *(bổ sung Mức Xuất sắc)*
- **Đối chiếu commit/PR:** Các đợt cập nhật tài liệu, sơ đồ và hoàn thiện mã nguồn có sự hỗ trợ của AI đều được rà soát và đưa vào **PR #68** (commit tham chiếu: `e38c6a5`, nhánh `submit/cho_bk-173820_n56`).
- **Đánh giá hiệu quả & tỷ lệ chỉnh sửa thực tế:**
  - *Kiểm thử sau khi tích hợp code có AI hỗ trợ:* Đạt **14/15 Test Case (93,3%)** trên bản demo Netlify; phản hồi thao tác `< 3 giây`, thời gian đăng tin `< 1 phút`.
  - *Khối lượng rà soát thủ công:* Ước tính nhóm phải **chỉnh sửa hoặc loại bỏ khoảng 20–30%** đầu ra nháp của AI (chủ yếu ở phần đặc tả tính năng để khớp MVP thật, sửa đường dẫn/tên node Firebase và tinh chỉnh bố cục sơ đồ/giao diện).

## 5. Trách nhiệm cuối cùng
Mọi nội dung mã nguồn, sơ đồ, số liệu khảo sát, kết quả kiểm thử và tài liệu nộp trong repo đều đã được các thành viên đọc duyệt, kiểm chứng trực tiếp và **chịu trách nhiệm 100%**:
- **`173820_n56_tv1`** (Frontend / QA Engineer, hỗ trợ Backend): Kiểm chứng giao diện, luồng người dùng và kết quả `TC01–TC15`.
- **`173820_n56_tv2`** (Business Analysis / Architect): Kiểm chứng tài liệu SRS, sơ đồ draw.io, `README.md`, `AI_USAGE.md`, `PHAN_BIEN.md` và rà soát Zero PII/PHI.
- **`173820_n56_tv3`** (Backend Dev / Data Engineer, hỗ trợ FE/QA): Kiểm chứng ánh xạ ERD – Firebase Realtime Database, dữ liệu mẫu (`synthetic`) và bảo mật.
