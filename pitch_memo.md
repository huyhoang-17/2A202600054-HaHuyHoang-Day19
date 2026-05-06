PITCH MEMO — ShopBot AI  [v2 — post AI critique]
Audience: Seed VC

1. THE PROBLEM (1-2 câu)
   500,000 chủ shop online Việt Nam bán hàng qua Zalo và Facebook nhận 80–120 tin nhắn/ngày,
   mất 3 giờ trả lời thủ công — bỏ lỡ 3–4 đơn hàng mỗi tuần vì không reply kịp trong 10 phút
   đầu. 60% xác suất mất khách sau 10 phút không trả lời (Meta Business data); 68% chủ shop
   coi đây là lý do số 1 mất khách (Sapo 2023).

2. THE INSIGHT (1 câu)
   Không phải chủ shop chưa thử chatbot — 82% trong số họ cập nhật hàng ít nhất 1 lần/tuần
   (Pancake survey) và tool rule-based nào cũng đòi reconfigure thủ công mỗi lần đó; insight
   thực: chatbot thất bại ở VN SME market không phải vì accuracy kém, mà vì chi phí VẬN HÀNH
   chatbot cao hơn reply tay — thứ không tool nào trên Zalo/Facebook đang giải quyết.

3. THE SOLUTION (3 câu)
   - ShopBot AI tự train trên catalog từng shop (ảnh sản phẩm, bảng giá, tồn kho) và tự động
     trả lời 3 câu hỏi lặp lại nhất ngay trong Zalo và Facebook — không config, không code,
     setup 15 phút, tự cập nhật khi catalog thay đổi, mỗi reply tag "🤖 Tự động" để giữ trust.
   - Moat 3 lớp: (1) dữ liệu hội thoại bán lẻ tiếng Việt (emoji, viết tắt, ngữ điệu thương lượng)
     tích lũy riêng qua từng shop — OpenAI/ManyChat không có corpus này; (2) first-mover trên
     Zalo Official Account API (mở Q3/2024, 70M+ user VN, window hẹp trước khi Zalo build native
     AI reply); (3) switching cost tăng dần khi catalog + workflow đã map vào hệ thống — CAC
     của đối thủ tăng gấp đôi sau 90 ngày shop đã onboard.
   - Claude Haiku 4.5: latency <2 giây, COGS ~$0.001/hội thoại — gross margin >70% ở 199K VND/tháng.

4. WHY NOW (1-2 câu)
   Chi phí AI API giảm 10× trong 18 tháng (GPT-3.5 tier xuống Haiku tier) — lần đầu tiên có thể
   serve SME ở <200K VND/tháng còn margin dương; Zalo vừa mở Official Account API cho third-party
   Q3/2024, tạo ra 500K shop chưa có tool nào phục vụ đúng — trước khi Zalo build native feature
   hoặc ManyChat thuê team VN.

5. TRACTION / PROOF (số cụ thể)
   - Concierge MVP 5 shop, 3 ngày: 1.463 tin nhắn xử lý, auto-resolution 64% (vượt target 60%),
     coverage rate 89%, precision rate 91% — 0 tin nhắn sai về giá hoặc tồn kho thực tế.
     0 shop tắt AI sau khi gặp ít nhất 1 câu trả lời sai (validates core trust hypothesis).
   - Chị Nguyễn Thị Mai (chủ shop thời trang HCMC, ~100 messages/ngày): "Tối qua ngủ được rồi —
     sáng dậy thấy 3 đơn AI đã chốt giúp, tôi không làm gì cả."
   - Pricing signal: 3/5 shop pilot cam kết trả 199K VND/tháng ngay sau 3 ngày dùng.
   - Unit economics (projected từ pilot pricing signal + organic CAC estimate): CAC ~500K VND ($20)
     qua Facebook Group + word-of-mouth; LTV/CAC ~5x, payback 2.5 tháng — chưa đo từ cohort thực,
     sẽ validate ở 30-shop cohort tiếp theo.

6. THE ASK (1-2 câu)
   Gọi 2.5 tỷ VND (~$100K) seed: 40% engineering (Zalo/Facebook API integration chính thức, Q1 2027),
   30% onboarding 500 shop first cohort, 30% team mở rộng (1 engineer + 1 customer success).
   Milestone 12 tháng: 2.000 shop paying → $192K ARR, proof of repeatable acquisition trước khi
   gọi Series A với unit economics đã validate qua cohort thực.
