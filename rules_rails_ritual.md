# 🛡️ Rules / Rails / Ritual — AutoClip AI
**Startup:** AutoClip AI — Cỗ máy lắp ráp video tự động từ kịch bản
**Founder:** Nguyen Duc Duy
**Last updated:** 07/05/2026

---

## Risk được chọn (1 risk lớn nhất)

> **AI Splitter phân tích sai ngữ cảnh kịch bản → Auto-match gán hình ảnh sai chuyên môn → Khách hàng L&D xuất bản video đào tạo nội bộ chứa thông tin sai lệch.**

Đây là risk kiểu **Air Canada** nhưng nguy hiểm hơn: AutoClip AI không chỉ nói sai 1 câu mà **nhúng trực tiếp hình ảnh sai vào video kiến thức** — thứ mà nhân viên khách hàng xem và hành động theo. Nếu 1 video đào tạo y tế gán nhầm hình minh hoạ quy trình → khách L&D kiện + churn hàng loạt.

*(Tham chiếu: Day 17 PRD — Fallback UX "Khi AI ảo giác chọn sai loại cảnh", Day 16 Need Map — "Tính chính xác: Hình ảnh minh hoạ phải khớp chính xác với ngữ cảnh")*

---

## R1 — RULES (1 trang Notion — Founder viết)

### ❌ KHÔNG được làm
- **KHÔNG** deploy thay đổi system prompt của AI Splitter/Director lên production mà chưa qua pre-launch review với ít nhất 1 người khác (founder hoặc tech lead).
- **KHÔNG** paste kịch bản, nội dung đào tạo, hoặc dữ liệu nội bộ của khách hàng L&D vào ChatGPT public, Claude public, hoặc bất kỳ LLM nào không có Enterprise agreement (data sẽ bị train).
- **KHÔNG** tắt bước Review Human-in-the-loop trong luồng tạo video — dù khách hàng xin bỏ qua để "nhanh hơn". Đây là phanh Brembo duy nhất ngăn AI gán sai hình.

### ✅ Được làm (alternatives cụ thể)
- **DÙNG** OpenAI Enterprise API (`gpt-4o-mini` via API key riêng, data không train) cho mọi tác vụ xử lý kịch bản khách hàng. Cost: $0.15/1M input tokens — đã tính vào COGS 50 VNĐ/video.
    → Endpoint: `https://api.openai.com/v1/chat/completions` (API key lưu trong AWS Secrets Manager)
- **DÙNG** Cursor + GitHub Copilot trong IDE để code. Cost: $20/user/tháng — đã setup.
- **DÙNG** Notion workspace riêng của team (không share external) để lưu trữ tài liệu nội bộ.

### ⚠️ Hậu quả vi phạm
- **Lần 1:** Founder gọi 1-1 trong ngày, giải thích rõ lý do, ghi note vào Notion.
- **Lần 2:** Let go. Không thương lượng. Startup 5 người không có chỗ cho risk lặp lại.

### 📞 Câu hỏi?
- Slack `#ai-safety` hoặc DM trực tiếp Founder (Duy).
- Update rule: Founder chịu trách nhiệm. Mỗi khi thay đổi vendor hoặc prompt → update trang Notion trong ngày.

---

## R2 — RAILS (Stack tự động chặn — dưới $300/tháng)

> *Don't trust humans to remember rules. Build cheap rails.*

### Tool 1: Helicone — Log mọi LLM prompt/response
| | Chi tiết |
|---|---|
| **Mục đích** | Ghi log 100% prompt gửi đến OpenAI API (Splitter + Director). Khi xảy ra sự cố "AI gán sai hình", founder mở Helicone → search theo `user_id` + `timestamp` → biết ngay prompt nào gây ra lỗi trong vòng 5 phút. |
| **Vendor** | [Helicone.ai](https://helicone.ai) — Free tier 100K requests/tháng |
| **Cost** | **$0/tháng** (Free tier đủ cho 500 user × 100 video × 2 LLM calls = 100K req/tháng) |
| **Setup** | Thêm 1 dòng header `Helicone-Auth` vào OpenAI SDK. Xong trong 30 phút. |
| **Crisis value** | Khi khách L&D báo "video sai hình" → mở `helicone.ai/requests` → filter `user_id` → đọc full prompt/response → verify AI thật sự sai hay user hiểu nhầm. Không có log = không verify được (bài học DPD). |

### Tool 2: GitHub Branch Protection + Pre-commit hooks
| | Chi tiết |
|---|---|
| **Mục đích** | (a) Chặn push trực tiếp vào `main` — mọi thay đổi prompt/code phải qua Pull Request + 1 reviewer. (b) Chặn API keys, secrets bị commit vào Git. |
| **Vendor** | GitHub (đã có) + `git-secrets` OSS (Amazon) |
| **Cost** | **$0/tháng** |
| **Setup** | Enable branch protection rule trên GitHub repo. Cài `git-secrets` + pre-commit hook. Xong trong 1 giờ. |
| **Crisis value** | Ngăn 1 dev vội vàng push prompt mới lên production mà không ai review — đây chính là nguyên nhân gốc rễ của nhiều sự cố AI hallucination. |

### Tổng cost RAILS stack

| Tool | Cost/tháng |
|---|---:|
| Helicone (Free tier) | $0 |
| GitHub Branch Protection | $0 |
| `git-secrets` pre-commit | $0 |
| OpenAI Enterprise API | (đã tính vào COGS) |
| **TỔNG** | **$0/tháng** |

> ✅ **Self-check:** Tổng cost RAILS = $0/tháng. Dưới ngưỡng $500/tháng. PASS.

---

## R3 — RITUAL (Hành vi founder + team — Cheap nhất nhưng quan trọng nhất)

> *Rules là giấy. Rails là code. Ritual là behavior — thay đổi văn hóa.*

### Ritual hàng tuần: "Friday Media Accuracy Review" (30 phút)

| | Chi tiết |
|---|---|
| **Ai tham gia** | Founder (Duy) + Tech Lead |
| **Khi nào** | Mỗi thứ Sáu, 4:30 PM – 5:00 PM |
| **Làm gì** | Mở Helicone dashboard → filter 10 video được tạo trong tuần có nhiều lần user bấm "Re-search" hoặc "Upload Media" nhất (đây là signal AI gán sai hình). Đọc prompt/response của 10 video đó → ghi note pattern lỗi → quyết định có cần tighten prompt không. |
| **Output** | 1 note Notion: "Tuần X — Y/10 video có lỗi gán hình. Pattern: [mô tả]. Action: [sửa prompt / thêm rule / chấp nhận]." |

### Câu hỏi cụ thể founder hỏi mỗi tuần

**Hỏi team (Friday Review):**
> *"Tuần này có video nào mà AI gán hình sai đến mức khách hàng phải upload lại hơn 3 phân cảnh trong cùng 1 video không? Nếu có, prompt nào gây ra? Đã tighten chưa?"*

**Hỏi khách hàng (Customer Friday — 1 cuộc gọi/tuần, 10 phút):**
> *"Anh/chị có bao giờ thấy AutoClip gán hình ảnh sai chuyên môn mà anh/chị phải tự đổi không? Lần đó anh/chị xử lý bằng cách nào — bấm Re-search hay Upload ảnh riêng? Anh/chị có lo video sai hình mà mình không nhận ra không?"*

*(Tham chiếu: Day 19 Pitch Memo — Retention Rate tái tạo >2 video/tuần đạt 70% trong pilot. Nếu user phải sửa quá nhiều → Retention sẽ rơi xuống dưới ngưỡng PMF.)*

---

## ✅ Self-check cuối cùng

| Câu hỏi | Trả lời |
|---|---|
| Tổng cost RAILS dưới $500/tháng? | ✅ **$0/tháng** — toàn bộ Free tier + OSS |
| RITUAL implement được trong 1 tuần? | ✅ Chỉ cần setup Helicone (30 phút) + tạo Notion template (15 phút) + block lịch Friday (5 phút) |
| RULES có vendor name + cost cụ thể? | ✅ OpenAI Enterprise API, Cursor, GitHub — có giá cụ thể |
| RULES có hậu quả concrete? | ✅ "Founder talk 1-1 → let go" |
| RITUAL có câu hỏi cụ thể founder hỏi? | ✅ 2 câu hỏi — 1 cho team, 1 cho khách hàng |
