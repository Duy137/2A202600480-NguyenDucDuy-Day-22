# 📋 Risk Register — AutoClip AI
**Startup:** AutoClip AI — Cỗ máy lắp ráp video tự động từ kịch bản
**Founder:** Nguyen Duc Duy
**Ngày lập:** 07/05/2026

---

## 0. Thông số tài chính cơ sở (Baseline)

*(Tham chiếu: Day 18 cost_estimation + Day 20 Investor Package)*

```
Burn rate:      70.000.000 VNĐ/tháng (Lương 40M + Vận hành 10M + Marketing 20M)
Tiền mặt:       400.000.000 VNĐ
Runway hiện tại: 5.7 tháng

Quy đổi nhanh:
  70M VNĐ mất  = 1 tháng runway
  140M VNĐ mất = 2 tháng runway
  210M VNĐ mất = 3 tháng runway
  350M VNĐ mất = 5 tháng runway ≈ end of runway
```

---

## Risk 1 — Vendor Risk: OpenAI tăng giá hoặc siết rate limit

**Type:** Vendor

```
If    OpenAI tăng giá gpt-4o-mini gấp 5x (từ $0.15 lên $0.75/1M input tokens)
      hoặc siết rate limit từ 10K RPM xuống 500 RPM mà không thông báo trước,

Then  giá vốn COGS/video tăng từ 1.600đ lên 1.850đ (LLM cost tăng từ 50đ lên 300đ),
      NHƯNG QUAN TRỌNG HƠN: rate limit thấp khiến hệ thống chỉ xử lý được 
      ~50 video đồng thời thay vì 500, gây nghẽn cổ chai — khách hàng VIP chờ 
      hàng chục phút để tạo 1 video. Churn rate tăng vọt.

Leading to  50% khách hàng trả phí rời bỏ trong 2 tuần đầu (MRR giảm 50%).
            Chi phí khẩn cấp chuyển sang Claude 3.5 Haiku: 0 VNĐ phát sinh tiền API
            nhưng tốn 2 ngày công founder + tech lead = mất 2 tuần doanh thu.
            Tổng thiệt hại ước tính: mất ~50% MRR trong 1 tháng + 70M burn = 
            khoảng 2 THÁNG RUNWAY.
```

*(Tham chiếu: Day 17 PRD — Model Selection "gpt-4o-mini", Day 20 Dependency Map — "Dependency 1: OpenAI API" với Plan B là Claude 3.5 Haiku, tốn 1-2 ngày chuyển đổi)*

**Likelihood:** 3/5
*Lý do: OpenAI đã từng tăng giá và thay đổi rate limit nhiều lần (GPT-4 → GPT-4 Turbo → GPT-4o). Tuy nhiên, xu hướng gần đây là giảm giá. Rate limit siết đột ngột cho tier nhỏ là khả thi hơn.*

**Impact:** 2/5 (mất 1-2 tháng runway)
*Lý do: Có Plan B (Claude Haiku) sẵn qua abstract layer. Thiệt hại chủ yếu đến từ churn trong thời gian chuyển đổi, không phải chi phí trực tiếp.*

**Score:** 3 × 2 = **6** → **Watch / Mitigate** (Đưa vào roadmap, fix gradually)

---

## Risk 2 — Customer-facing AI Risk: AI gán sai hình chuyên môn cho video L&D

**Type:** Customer-facing

```
If    AI Splitter phân tích sai ngữ cảnh kịch bản đào tạo y tế/kỹ thuật của 
      khách hàng L&D (ví dụ: kịch bản nói về "quy trình sơ cứu bỏng" nhưng 
      AI gán hình minh hoạ "người đang nấu ăn"),
      VÀ khách hàng L&D KHÔNG review kỹ từng phân cảnh mà bấm "Xuất video" luôn,

Then  video đào tạo nội bộ chứa hình ảnh sai chuyên môn được phát cho nhân viên.
      Khách hàng L&D phát hiện → yêu cầu refund toàn bộ gói subscription 
      + gửi email khiếu nại chính thức. Nếu 5-10 khách L&D cùng gặp → 
      class action nhỏ hoặc ít nhất đánh giá 1 sao trên các kênh review.

Leading to  Refund 5-10 khách × 399K = 2M-4M VNĐ trực tiếp (nhỏ).
            NHƯNG: Brand damage khiến pipeline khách L&D mới đóng băng hoàn toàn 
            trong 2-3 tháng (L&D rất thận trọng, 1 review xấu = cả phòng HR bỏ).
            Mất 50-70% pipeline L&D = mất nguồn MRR ổn định nhất.
            Tổng thiệt hại ước tính: khoảng 3 THÁNG RUNWAY 
            (2-3 tháng không có khách mới + burn rate 70M/tháng).
```

*(Tham chiếu: Day 17 PRD — Fallback UX "Khi AI ảo giác chọn sai loại cảnh", Day 16 — Need Map "Tính chính xác: Hình ảnh minh hoạ phải khớp chính xác với ngữ cảnh", Day 19 Pitch Memo — "Human-in-the-loop tạo ra Aha moment")*

**Likelihood:** 4/5
*Lý do: LLM hallucination là vấn đề cấu trúc, không thể loại bỏ hoàn toàn. gpt-4o-mini là model nhỏ, khả năng hiểu ngữ cảnh chuyên môn sâu (y tế, kỹ thuật) có giới hạn. Dù có Human-in-the-loop, khách hàng bận rộn sẽ có lúc bỏ qua bước review — nhất là khi đã quen và tin tưởng hệ thống.*

**Impact:** 3/5 (mất khoảng 3 tháng runway)
*Lý do: L&D là phân khúc khách hàng có lifetime value cao nhất. Mất niềm tin của nhóm này = mất nguồn MRR ổn định. Tuy nhiên, vẫn còn phân khúc Content Creators để duy trì doanh thu tối thiểu.*

**Score:** 4 × 3 = **12** → **Watch / Mitigate** (Cận KILL ZONE — ưu tiên cao)

---

## Risk 3 — Founder-bandwidth Risk: Founder ốm/bận 1 tuần, hệ thống sập không ai handle

**Type:** Founder-bandwidth

```
If    Founder (Duy) — người DUY NHẤT hiểu toàn bộ kiến trúc Multi-Agent 
      (Splitter + Director) + pipeline Remotion Lambda + cấu hình Helicone — 
      bị ốm hoặc bận việc cá nhân không thể làm việc trong 5-7 ngày,
      VÀ trong thời gian đó xảy ra sự cố: OpenAI rate limit hit 
      HOẶC AWS Lambda timeout hàng loạt HOẶC Vbee TTS sập,

Then  không ai trong team (4 người còn lại) có đủ context để debug và fix 
      trong vòng 24h. Hệ thống down 3-5 ngày. Khách hàng VIP trả phí 
      không tạo được video = mất credits = yêu cầu refund + churn.

Leading to  Refund 20 khách × 399K = 8M VNĐ trực tiếp.
            Downtime 5 ngày = mất toàn bộ video creation trong 1 tuần → 
            khách hàng chuyển sang Canva/CapCut và không quay lại.
            Brand damage: "startup 1 người, không đáng tin" lan truyền 
            trong cộng đồng Creator Việt Nam (nhỏ, tin đồn chạy nhanh).
            Tổng thiệt hại ước tính: mất 30-40% paying users + 1 tháng 
            burn rate không có doanh thu = khoảng 2 THÁNG RUNWAY.
```

*(Tham chiếu: Day 20 Critical Path — toàn bộ 5 task CRITICAL đều đi qua Founder, Day 17 PRD — kiến trúc Multi-Agent là core IP chỉ Founder nắm rõ)*

**Likelihood:** 3/5
*Lý do: Founder ốm 5-7 ngày trong 1 quý là hoàn toàn khả thi (COVID, tai nạn, việc gia đình). Đây là single point of failure kinh điển của startup 5 người. Xác suất = "chắc chắn xảy ra trong 12 tháng", câu hỏi chỉ là "khi nào".*

**Impact:** 2/5 (mất 1-2 tháng runway)
*Lý do: Nếu không có sự cố kỹ thuật trùng thời điểm founder vắng, thiệt hại sẽ nhỏ. Impact cao nhất khi founder vắng + sự cố vendor xảy ra đồng thời (compounding risk).*

**Score:** 3 × 2 = **6** → **Watch / Mitigate** (Đưa vào roadmap)

---

## Tổng hợp Risk Scoring

| # | Risk | Type | L | I | **Score** | Quadrant |
|---|---|---|---:|---:|---:|---|
| 2 | AI gán sai hình chuyên môn (L&D) | Customer-facing | 4 | 3 | **12** | ⚠️ Cận KILL ZONE |
| 1 | OpenAI tăng giá / siết rate limit | Vendor | 3 | 2 | **6** | Watch / Mitigate |
| 3 | Founder vắng + sự cố hệ thống | Founder-bandwidth | 3 | 2 | **6** | Watch / Mitigate |

---

## Ma trận 2x2 (KILL ZONE Matrix)

```
                        Likelihood
                Low (1-2)         High (3-5)
              ┌───────────────┬─────────────────────┐
  High (≥3mo) │   Watch       │   ⚠️ CẬN KILL ZONE │
  Impact      │   Plan B sẵn  │   [Risk 2: AI gán   │
              │               │    sai hình L&D]     │
              │               │    Score: 12         │
              ├───────────────┼─────────────────────┤
  Low (<2mo)  │   Accept      │   Mitigate           │
  Impact      │   Bỏ qua      │   [Risk 1: OpenAI]   │
              │               │    Score: 6           │
              │               │   [Risk 3: Founder]   │
              │               │    Score: 6           │
              └───────────────┴─────────────────────┘
```

**KILL ZONE (Score ≥ 15):** Không có risk nào đạt ngưỡng KILL ZONE, nhưng **Risk 2 (Score 12)** nằm sát ngưỡng và là ưu tiên cao nhất cho Workshop 3 (Incident Playbook).

> **Lý do Risk 2 nguy hiểm nhất:** Đây là risk duy nhất mà Likelihood = 4 (gần như chắc chắn xảy ra) VÀ Impact ảnh hưởng đến phân khúc khách hàng sinh lời cao nhất (L&D). Nếu Likelihood tăng lên 5 → Score = 15 → vào KILL ZONE. Cần mitigate ngay.

---

## Mitigation Priority (cho Workshop 3)

**Risk 2 được chọn làm scenario cho Incident Playbook** vì:
1. Score cao nhất (12)
2. Likelihood cao nhất (4/5) — hallucination không thể tránh 100%
3. Impact lên phân khúc L&D là không thể phục hồi nhanh (trust-based)
4. Liên kết trực tiếp với USP "Human-in-the-loop" — nếu thất bại ở đây = mất lý do tồn tại
