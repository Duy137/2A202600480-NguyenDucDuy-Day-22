# 🚨 Incident Playbook — AutoClip AI
**Startup:** AutoClip AI — Cỗ máy lắp ráp video tự động từ kịch bản
**Founder:** Nguyen Duc Duy
**Ngày lập:** 07/05/2026

---

## Tình huống giả định

```
9h30 sáng thứ Hai. 

Chị Hà — Trưởng phòng L&D của một công ty sản xuất thực phẩm (khách hàng VIP, 
gói 399K/tháng) — đăng bài trên LinkedIn kèm screenshot:

"Tuần trước tôi dùng AutoClip AI tạo video đào tạo 'Quy trình vệ sinh an toàn 
thực phẩm' cho 200 nhân viên nhà máy. Hôm nay phát hiện phân cảnh nói về 
'Rửa tay đúng cách' nhưng AI gán hình MỘT NGƯỜI ĐANG CẮT THỊT SỐNG BẰNG TAY TRẦN.
Video đã phát cho toàn bộ nhân viên. Rất lo ngại về độ tin cậy của công cụ này."

Bài đăng đã có 200 reactions và 50 comments trong 30 phút.
Một số comments từ HR managers: "Nghe vậy tôi sẽ không dùng tool này."
```

*(Scenario dựa trên Risk 2 — Workshop 2, Score 12, cận KILL ZONE)*

---

## Decision 1 — VERIFY (0–5 phút)

**Câu hỏi: Đây có thật là AI của mình không?**

### Action cụ thể (5 phút):

**Bước 1 (0–2 phút):** Mở Helicone Dashboard
- **URL:** `https://helicone.ai/requests`
- **Filter:** Tìm theo email/user_id của chị Hà + timestamp tuần trước (khoảng thời gian chị nói tạo video)
- **Tìm gì:** Đọc full prompt/response của AI Splitter cho video "Quy trình vệ sinh an toàn thực phẩm"
- **Verify:** Xem AI Splitter trả về `search_query` gì cho phân cảnh "Rửa tay" → Pexels API trả về video nào → có khớp với screenshot không

**Bước 2 (2–4 phút):** Cross-check trên database
- **URL:** Truy cập database production (PostgreSQL / Supabase)
- **Query:** `SELECT * FROM videos WHERE user_id = '[ID chị Hà]' AND title LIKE '%vệ sinh%' ORDER BY created_at DESC LIMIT 5`
- **Tìm gì:** Record video cụ thể, xem `scenes` JSON → phân cảnh "Rửa tay" → `media_url` gán vào là gì
- **Verify:** So sánh `media_url` với screenshot chị Hà đăng → khớp = xác nhận AI thật sự sai

**Bước 3 (4–5 phút):** Kết luận
- ✅ **Nếu khớp:** Xác nhận đây là lỗi thật của hệ thống. Chuyển sang Decision 2.
- ❌ **Nếu không khớp:** Screenshot có thể bị chỉnh sửa hoặc từ phiên bản cũ. DM chị Hà hỏi thêm chi tiết trước khi phản hồi công khai.

*(Tham chiếu: Workshop 1 — R2 RAILS "Helicone log mọi LLM prompt/response, verify trong 5 phút")*

---

## Decision 2 — STOP THE BLEEDING (5–15 phút)

**Câu hỏi: Tắt cái gì?**

### Lựa chọn: ✅ TIGHTEN PROMPT (Option 4)

**Lý do KHÔNG chọn 3 options còn lại:**

| Option | Lý do bỏ |
|---|---|
| ❌ Hard kill (tắt toàn bộ AI) | Quá nặng tay. 95% video khác vẫn gán hình đúng. Tắt hết = 100% khách hàng bị ảnh hưởng, gây panic lớn hơn 1 bài LinkedIn. |
| ❌ Soft kill (chuyển sang rule-based) | Chưa cần. Lỗi này là edge case về chủ đề y tế/an toàn, không phải lỗi hệ thống toàn diện. |
| ❌ Block 1 user | Vô lý — chị Hà là nạn nhân, không phải người gây ra sự cố. |

**Lý do chọn Tighten Prompt:**
- Lỗi gốc: AI Splitter gán `search_query = "person handling food"` cho phân cảnh "Rửa tay" → Pexels trả về video "cắt thịt" vì keyword quá rộng.
- **Fix ngay:** Thêm rule vào system prompt của AI Director: *"Khi kịch bản liên quan đến quy trình an toàn/y tế/vệ sinh, PHẢI thêm từ khóa 'safety', 'procedure', 'correct method' vào search_query. KHÔNG BAO GIỜ dùng keyword mơ hồ cho chủ đề an toàn lao động."*
- **Deploy:** Push prompt update qua Git → merge → deploy. Xong trong 15 phút.

### Action cụ thể:

```
1. Mở file `prompts/director_system.md` trong repo
2. Thêm rule: "SAFETY-CRITICAL CONTENT: If narration mentions 
   safety/hygiene/medical procedures, append 'safety procedure correct method' 
   to search_query. Never use ambiguous food/cooking keywords for hygiene topics."
3. Git commit → PR → Tech lead review (5 phút) → Merge → Auto-deploy
4. Verify: Chạy lại cùng kịch bản "Rửa tay đúng cách" → confirm hình mới đúng
```

**Thời gian:** 15 phút từ lúc verify xong.

---

## Decision 3 — COMMUNICATE (15–30 phút)

### 3a. DM cá nhân cho chị Hà (customer affected) — GỬI TRƯỚC NHẤT

```
Tiêu đề: Từ Duy (Founder AutoClip AI) — về video đào tạo vệ sinh

Chào chị Hà,

Em là Duy — founder của AutoClip AI. Em vừa đọc bài đăng của chị 
và đã kiểm tra log hệ thống ngay.

Chuyện gì xảy ra:  AI của bên em gán NHẦM hình ảnh cho phân cảnh 
                    "Rửa tay đúng cách" trong video đào tạo của chị. 
                    Đây là lỗi của hệ thống, em xin lỗi.

Em đang làm gì:    Đã sửa ngay hệ thống AI để không gán nhầm hình 
                    cho nội dung an toàn/vệ sinh nữa. Đã test lại 
                    với cùng kịch bản — hình mới đã chính xác.

Em sửa thế nào:    (1) Refund 399K tháng này vào tài khoản chị ngay 
                    hôm nay — không cần điền form.
                    (2) Em sẽ tự tay tạo lại video đào tạo đó cho chị 
                    và kiểm tra từng phân cảnh trước khi gửi — 
                    xong trong 24h.

Em gọi chị lúc nào: Em xin phép gọi chị lúc 2h chiều nay để trao đổi 
                    thêm. Hoặc chị chọn giờ khác tại đây: 
                    [calendly.com/nguyenducduy/15min]

— Duy
duy@autoclip.ai | 0909-xxx-xxx (SĐT cá nhân)
```

**Phân tích từng dòng (theo template §2.10):**

| Dòng | Checklist |
|---|---|
| "Em là Duy — founder" | ✅ Personal voice, không "Đội ngũ AutoClip" |
| "Em vừa đọc" + "kiểm tra log ngay" | ✅ Founder tự thấy, tự hành động |
| "Đây là lỗi của hệ thống" | ✅ Honest, không spin, không "deeply regret" |
| "Đã sửa ngay" | ✅ Specific action, đã làm xong, không "sẽ xem xét" |
| "Refund 399K ngay hôm nay — không cần form" | ✅ Specific $, specific today, "không cần form" |
| "Em sẽ tự tay tạo lại video" | ✅ Đi xa hơn refund — giải quyết gốc rễ nỗi đau |
| "0909-xxx-xxx (SĐT cá nhân)" | ✅ Founder direct, không support@ |

### 3b. Thông báo team — Slack #all

```
@channel Có incident. Khách hàng L&D báo video gán sai hình an toàn thực phẩm, 
bài đăng LinkedIn đang lan. Mình đang handle. Đã tighten prompt và deploy. 
Sẽ update lúc 11h. — Duy
```

### 3c. Public response — 1 bài LinkedIn ngắn (vì incident trên LinkedIn, không phải Twitter)

```
Chào mọi người — mình là Duy, founder AutoClip AI.

Mình vừa thấy feedback về video gán nhầm hình ảnh. 
Đã kiểm tra log, xác nhận lỗi, và sửa hệ thống AI ngay sáng nay.

Đang liên hệ trực tiếp với khách hàng để hỗ trợ.
Sẽ cập nhật thêm trong 24h.

— Duy
```

*(236 ký tự phần nội dung chính — dưới 280. Personal. Action. Promise next update.)*

### 3d. Email investor — Sau 24h khi đã contain

```
Subject: Incident update — AI media mismatch (contained)

Hi [Investor],

Quick update: Sáng nay có 1 khách L&D báo AI gán sai hình trong video 
đào tạo an toàn thực phẩm. Bài LinkedIn có ~200 reactions.

Actions taken:
- Verified qua Helicone log trong 5 phút
- Tightened AI prompt, deployed fix trong 15 phút
- Refunded customer + tạo lại video đúng trong 24h
- Customer đã reply: "Cảm ơn em xử lý nhanh"

Lesson: Đã thêm safety-critical content detection vào AI pipeline.
Đang viết thêm test cases cho chủ đề y tế/an toàn.

No MRR impact. 1 customer affected, retained.

— Duy
```

---

## Thứ tự ưu tiên communication

| # | Audience | Channel | Thời gian | Voice |
|---|---|---|---|---|
| 1 | 🎯 Chị Hà (customer affected) | LinkedIn DM + Email cá nhân | Ngay lập tức (phút 15-20) | Founder voice — "Em" |
| 2 | 👥 Team | Slack #all | Phút 20-22 | Ngắn gọn — "Mình đang handle" |
| 3 | 🌐 Public | Comment LinkedIn + bài riêng | Phút 25-30 | Founder voice — "Mình" |
| 4 | 💰 Investor | Email | Sau 24h | Professional — data + action |

---

## ✅ Self-check Pass/Fail

| Tiêu chí | Kết quả |
|---|---|
| Verify cụ thể URL / endpoint | ✅ Helicone `helicone.ai/requests` + DB query cụ thể |
| Stop bleeding chọn rõ + lý do | ✅ Tighten prompt — giải thích rõ tại sao không hard/soft kill |
| Comm dùng "I" / "Em" personal | ✅ Xuyên suốt — "Em là Duy", "Em vừa đọc", "Em đang làm" |
| Compensation specific ($ today) | ✅ "Refund 399K ngay hôm nay — không cần form" + tạo lại video |
| Public response ngắn gọn | ✅ 236 ký tự — dưới 280 |
| Founder voice xuyên suốt | ✅ Không có dòng nào dùng "we" / "Đội ngũ chúng tôi" |
