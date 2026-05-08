# 🧠 AI-Augmented Risk Register v2 — AutoClip AI
**Startup:** AutoClip AI
**Founder:** Nguyen Duc Duy
**Ngày lập:** 07/05/2026

*(Tạo ra thông qua AI Vibe Coding, mở rộng từ Risk Register v1)*

---

## 0. Baseline
- **Burn rate:** 70M VNĐ/tháng
- **Runway:** 5.7 tháng (Tiền mặt 400M VNĐ)
- **Quy đổi:** 1 tháng runway = 70M VNĐ.

---

## TOP 10 FINANCIAL SURVIVAL RISKS

### RISK 1: Pexels API Block Đột Ngột
- **Type:** Vendor
- **If:** Pexels phát hiện AutoClip gọi API thương mại liên tục (Commercial use) không có thỏa thuận Enterprise và khóa API key đột ngột,
- **Then:** Chức năng auto-match media chết hoàn toàn 100%. Khách hàng không thể tạo video. Founder phải hối hả cào S3 Local Library (vốn đang nằm ở NEXT phase) trong hoảng loạn.
- **Leading to:** Downtime 5 ngày. Mất 40% paying users. Trả refund + mất doanh thu mới = **1.5 tháng runway**.
- **Likelihood (1-5):** 4 (Pexels ToS cấm rõ ràng việc dùng API free cho tool SaaS thương mại quy mô lớn mà không khai báo).
- **Impact (1-5):** 2 (Sẽ có fallback S3 nhưng tốn thời gian build).
- **Mitigation:**
  1. Giới hạn cache API request.
  2. Kéo ngay 5.000 video stock cơ bản về S3 trong tuần này (Plan B ready).
  3. Đăng ký Pexels API form cho commercial use chính ngạch.

### RISK 2: L&D Video Medical Error
- **Type:** Customer-facing
- **If:** AI Splitter gán sai hình (ảo giác) cho một quy trình y tế/an toàn và khách L&D lười không review,
- **Then:** Video sai kiến thức phát nội bộ. Khách L&D kiện yêu cầu bồi thường do nhân viên làm sai quy trình gây tai nạn nhỏ, đòi hoàn lại tiền. Pipeline bán B2B L&D sập.
- **Leading to:** Mất toàn bộ MRR mảng L&D + legal fee = **3 tháng runway**.
- **Likelihood (1-5):** 4 (LLM hallucination là không thể tránh, khách bận rộn thường skip human-in-the-loop).
- **Impact (1-5):** 3
- **Mitigation:**
  1. Thêm cảnh báo đỏ chót "Must Review" cho các kịch bản chứa keyword y tế/an toàn.
  2. Update ToS: "AutoClip là tool hỗ trợ, không chịu trách nhiệm cho nội dung chuyên môn cuối cùng".
  3. Thêm rule vào Director prompt cấm dùng hình minh họa chung chung cho keyword y tế.

### RISK 3: OpenAI Rate Limit Siết Cổ
- **Type:** Vendor
- **If:** OpenAI bất ngờ siết rate limit cho Tier 1 xuống 500 RPM (Requests Per Minute) không báo trước,
- **Then:** Với kiến trúc Multi-Agent (Splitter gọi OpenAI nhiều lần/video), hệ thống sẽ báo lỗi `429 Too Many Requests` liên tục lúc 8h-10h sáng. Khách hàng VIP trả 399k nhưng render lỗi.
- **Leading to:** 50% churn rate từ Creator trong tháng đầu tiên = **1 tháng runway**.
- **Likelihood (1-5):** 3 (OpenAI thường đổi rate limit tùy capacity).
- **Impact (1-5):** 1
- **Mitigation:**
  1. Nạp thẳng $100 vào OpenAI để lên Tier 2/3 ngay lập tức.
  2. Code retry mechanism với exponential backoff.
  3. Chuẩn bị abstract layer để route sang Claude Haiku khi OpenAI báo 429.

### RISK 4: Founder Single Point of Failure (SPOF)
- **Type:** Founder-bandwidth
- **If:** Founder (Duy) — người duy nhất hiểu cấu trúc Remotion Lambda và AI Splitter — bị sốt xuất huyết 7 ngày,
- **Then:** Một thư viện dependency (ví dụ Remotion update) bị gãy khiến AWS Lambda crash. 4 người còn lại không biết debug. Hệ thống down 1 tuần.
- **Leading to:** 100% khách không xài được = refund toàn tập = **2 tháng runway**.
- **Likelihood (1-5):** 3 (Tai nạn/ốm đau là ngẫu nhiên nhưng xác suất 100% trong dài hạn).
- **Impact (1-5):** 2
- **Mitigation:**
  1. Viết 1 file `CRASH_PLAYBOOK.md` chỉ rõ các lệnh restart server, check log Helicone.
  2. Training chéo cho Tech Lead biết cách rollback AWS Lambda về bản deploy trước.
  3. Block deploy mới vào thứ 6 để tránh lỗi cuối tuần khi founder đi vắng.

### RISK 5: Vbee TTS Outage Giờ Cao Điểm
- **Type:** Vendor
- **If:** Server Vbee sập hoặc quá tải vào 19h tối (giờ vàng Creator làm video) do AutoClip chưa mua đủ luồng đồng thời,
- **Then:** Video bị treo ở bước Generate Audio. Hàng chục ticket support nổ ra.
- **Leading to:** Uy tín giảm mạnh, phải đền bù credits = **<1 tháng runway** (nhẹ nhưng gây bực mình).
- **Likelihood (1-5):** 4 (Vbee là local vendor, stability không bằng AWS).
- **Impact (1-5):** 1
- **Mitigation:**
  1. Mua dư thêm 10 luồng đồng thời của Vbee.
  2. Implement fallback tự động: Nếu Vbee timeout > 10s → switch sang Edge-TTS miễn phí tạm thời và popup báo khách.
  3. Cache lại các câu audio đã gen để dùng lại nếu trùng.

### RISK 6: Vấn Đề Bản Quyền Stock (Copyright Claim)
- **Type:** Regulatory
- **If:** Video lấy từ Pexels (do user upload qua Local S3) vô tình chứa logo thương hiệu, nhạc bản quyền chìm, hoặc mặt người chưa release,
- **Then:** Video của Content Creator đăng lên YouTube bị đánh gậy bản quyền (Copyright Strike). Họ kiện AutoClip làm hỏng kênh YouTube của họ.
- **Leading to:** Bồi thường danh dự, khủng hoảng PR tồi tệ trong group Creator = **2 tháng runway**.
- **Likelihood (1-5):** 2 (Pexels claim an toàn nhưng vẫn lọt vài video có bản quyền).
- **Impact (1-5):** 2
- **Mitigation:**
  1. Điều khoản miễn trừ trách nhiệm (ToS) rõ ràng về nguồn media.
  2. Không lưu audio từ Pexels video (chỉ lấy hình) để tránh gậy âm thanh.
  3. Lọc bỏ các video có metadata chứa keyword brand.

### RISK 7: AWS Lambda Bill Shock
- **Type:** Vendor / Financial
- **If:** Có bug vòng lặp vô hạn (infinite loop) trong code Remotion lúc render, HOẶC bị đối thủ DDoS spam nút "Render",
- **Then:** AWS Lambda chạy scale vô hạn. Bill AWS cuối tháng nhảy lên $5,000 thay vì $50.
- **Leading to:** Mất trắng **2 tháng runway** chỉ vì bill cloud.
- **Likelihood (1-5):** 3 (Bug infinite loop khi nối video là rất phổ biến).
- **Impact (1-5):** 2
- **Mitigation:**
  1. Set AWS Billing Alarm ở mức $100.
  2. Set timeout cứng (ví dụ: 300s) cho Lambda function.
  3. Giới hạn số lượng render đồng thời (Concurrency limit) trên AWS.

### RISK 8: Rò Rỉ Dữ Liệu L&D (Nghị định 13/2023/NĐ-CP)
- **Type:** Regulatory
- **If:** Kịch bản đào tạo của khách hàng L&D chứa thông tin mật công ty hoặc dữ liệu nhân sự, và AutoClip không mã hóa / lộ API key,
- **Then:** Dữ liệu bị hack hoặc OpenAI đem train. Khách hàng B2B khởi kiện theo Nghị định Bảo vệ Dữ liệu Cá nhân VN.
- **Leading to:** Phạt tiền + bồi thường phá vỡ NDA = **4 tháng runway** (chết mảng B2B).
- **Likelihood (1-5):** 2 (Chỉ xảy ra nếu bảo mật quá lỏng).
- **Impact (1-5):** 4 (Rất nặng nề nếu là khách corporate).
- **Mitigation:**
  1. Cam kết OpenAI Enterprise (Zero Data Retention).
  2. Ký NDA mẫu tự động với khách B2B.
  3. Xóa kịch bản khỏi database sau 30 ngày (Data retention policy).

### RISK 9: User Lạm Dụng Tier Free Tạo Deepfake Rác
- **Type:** Reputational
- **If:** Một nhóm user tạo hàng trăm account ảo, dùng AI Splitter + TTS để sinh hàng ngàn video tin giả (chính trị, bôi nhọ) và có watermark AutoClip AI,
- **Then:** Bộ TT&TT hoặc báo chí điểm mặt AutoClip AI là "công cụ phát tán tin giả".
- **Leading to:** Bị buộc ngưng hoạt động để điều tra, rút giấy phép = **5 tháng runway** (Death).
- **Likelihood (1-5):** 2 (Ít người rảnh làm trò này với startup nhỏ, nhưng nếu làm sẽ rất nguy hiểm).
- **Impact (1-5):** 5 (Kill zone).
- **Mitigation:**
  1. Tích hợp OpenAI Moderation API (miễn phí) vào text input, block từ khóa bôi nhọ/chính trị nhạy cảm.
  2. Giới hạn tier Free bằng số điện thoại OTP thay vì chỉ email rác.
  3. Cho phép gỡ watermark nếu trả phí (tránh rủi ro brand bị dính líu).

### RISK 10: Tỷ Lệ Human-Rejection Cao (Product-Risk)
- **Type:** Customer-facing
- **If:** AI Splitter gán hình sai quá nhiều (độ chính xác < 40%), khách phải bấm Re-search hoặc Upload liên tục,
- **Then:** Giao diện "Human-in-the-loop" biến thành gánh nặng. Khách cảm thấy tốn sức hơn cả tự làm bằng CapCut. Retention Rate 70% rơi thẳng đứng.
- **Leading to:** Churn rate 80%. Tốn tiền CAC 150k nhưng LTV bằng 0. Mất **3 tháng runway** do cạn dòng tiền.
- **Likelihood (1-5):** 3 (Model nhỏ `gpt-4o-mini` có thể không bám sát được các domain ngách).
- **Impact (1-5):** 3
- **Mitigation:**
  1. Dashboard theo dõi % Re-search rate hàng tuần.
  2. Cho phép AI trả về 3 options hình ảnh một lúc thay vì chỉ 1, user chỉ việc click chọn.
  3. Fine-tune system prompt riêng cho các lĩnh vực (Y tế, Tài chính, Giáo dục).

---

## Đối chiếu chất lượng (Quality Gate)

- [x] Có ≥ 10 risks (có 10).
- [x] Cover cả 5 types (Vendor: 1,3,5,7; Customer: 2,10; Founder: 4; Reg: 6,8; Rep: 9).
- [x] Dùng "If-Then-Leading to" + tháng runway.
- [x] ≥ 2 risks bạn không nghĩ ra (Risk 7: AWS Bill Shock, Risk 9: Deepfake tin giả).
- [x] Mitigation founder-implementable <$500/tháng (ví dụ: set billing alarm, thêm rule prompt).
- [x] Có 1+ regulatory risk (Risk 6: Stock copyright, Risk 8: ND13 VN).
