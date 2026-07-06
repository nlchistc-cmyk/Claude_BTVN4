---
name: media-plan-strategy-builder
description: Xây dựng chiến lược media, phân vai trò kênh, chia phase triển khai, mapping KPI và gợi ý budget logic (theo tỷ trọng %) cho proposal.
---

# Skill: Media Plan Strategy Builder

## Mục tiêu

Hỗ trợ xây dựng **chiến lược media** cho proposal: phân vai trò từng kênh
truyền thông theo funnel, chia phase triển khai chiến dịch, mapping KPI theo
mục tiêu kinh doanh, và gợi ý logic phân bổ ngân sách (theo tỷ trọng %, không
đưa số tiền cụ thể nếu chưa được cung cấp).

## Khi nào dùng skill này

- Khi cần xây dựng phần **media strategy** trong một proposal.
- Khi cần giải thích **vai trò từng kênh** (tại sao dùng kênh này, đóng góp gì
  vào funnel).
- Khi cần **chia phase launch** cho một chiến dịch/sản phẩm mới.
- Khi cần viết **channel strategy** hoặc **phased plan** dùng trực tiếp trên
  slide.

Không dùng skill này để viết copy quảng cáo chi tiết (dùng
`google-ads-copywriter`) hay để tóm tắt brief gốc (dùng
`proposal-brief-summarizer`) — skill này tập trung vào **tầng chiến lược
media**, nằm sau bước tóm tắt brief và trước bước viết nội dung thực thi.

## Input cần hỏi người dùng

1. **Ngành hàng**
2. **Sản phẩm/dịch vụ**
3. **Mục tiêu kinh doanh**
4. **Target audience**
5. **Timeline** (thời gian triển khai dự kiến)
6. **Budget** — nếu có, chỉ dùng để tính tỷ trọng %, không bắt buộc phải có
   con số cụ thể
7. **Channel list** — danh sách kênh đang cân nhắc hoặc đã chốt
8. **KPI chính**
9. **Market challenge** — bối cảnh cạnh tranh/rào cản thị trường

Nếu thiếu thông tin, nêu rõ **assumption** thay vì tự bịa, tương tự nguyên tắc
của `proposal-brief-summarizer`.

## Output

1. **Channel Role Mapping** — mỗi kênh gắn với 1 vai trò funnel
   (Awareness/Consideration/Conversion/Retention) + lý do.
2. **Funnel Strategy** — tổng quan cách các kênh phối hợp qua từng tầng phễu.
3. **Phase Plan** — chia 3 phase triển khai (xem
   `templates/phased_media_plan_template.md`).
4. **KPI Mapping** — nối mục tiêu kinh doanh → media objective → KPI (xem
   `templates/kpi_mapping_template.md`).
5. **Budget Allocation Logic** — chỉ gợi ý **tỷ trọng %** giữa các kênh/phase,
   không bịa số tiền tuyệt đối.
6. **Risks & Optimization Notes** — rủi ro khi triển khai và hướng tối ưu.

## Quy tắc

- **Không đưa ngân sách cụ thể** (số tiền tuyệt đối) nếu người dùng chưa cung
  cấp — chỉ nói tỷ trọng phần trăm (ví dụ: "Search 35% / Social 30% /
  Display-Video 20% / Zalo 15%").
- Nếu người dùng **có** cung cấp ngân sách, chỉ gợi ý **tỷ trọng phân bổ theo
  %**, không tự quy đổi ra số tiền cụ thể trừ khi được yêu cầu rõ ràng.
- Luôn phân biệt rõ 4 vai trò funnel: **Awareness, Consideration, Conversion,
  Retention** — mỗi kênh trong Channel Role Mapping phải gắn đúng 1 (hoặc
  nhiều, nếu kênh đa vai trò thì giải thích rõ) trong 4 vai trò này.
- **Không gộp SEO vào Paid Media.** Nếu SEO/GEO phù hợp với case, phải giải
  thích đây là **long-term owned media pillar**, khác bản chất với các kênh
  trả phí ngắn hạn.
- Luôn có mục **"Why this channel matters"** cho mỗi kênh được đề xuất — giải
  thích ngắn gọn lý do chọn kênh đó cho đúng đối tượng/mục tiêu.
- Output phải **ngắn gọn, dùng được ngay cho slide** — ưu tiên gạch đầu dòng
  và bảng, tránh đoạn văn dài.

## Tài nguyên đi kèm

- `templates/channel_strategy_template.md` — khung Channel × Funnel Role ×
  Objective × Audience × Key Message × KPI × Why It Matters.
- `templates/phased_media_plan_template.md` — khung 3 phase triển khai.
- `templates/kpi_mapping_template.md` — khung mapping Business Objective →
  Media Objective → Funnel Stage → KPI.
- `examples/vnpt_esim_media_plan_example.md` — ví dụ đầy đủ cho case ra mắt
  thương hiệu mobile/eSIM digital-first.

## Quy trình thực hiện gợi ý

1. Xác định mục tiêu kinh doanh và audience (thường lấy từ output của
   `proposal-brief-summarizer` nếu đã chạy skill đó trước).
2. Liệt kê channel list, gán vai trò funnel cho từng kênh bằng
   `templates/channel_strategy_template.md`.
3. Chia phase triển khai bằng `templates/phased_media_plan_template.md`.
4. Mapping KPI bằng `templates/kpi_mapping_template.md`.
5. Viết Budget Allocation Logic theo tỷ trọng %.
6. Liệt kê Risks & Optimization Notes.
7. Đối chiếu văn phong/độ chi tiết với
   `examples/vnpt_esim_media_plan_example.md`.
