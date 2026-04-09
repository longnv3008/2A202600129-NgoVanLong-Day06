# Individual reflection — Ngô Văn Long

## 1. Role cụ thể trong nhóm

Product Owner + AI Architect. Phụ trách định hướng sản phẩm, thiết kế pipeline tổng thể, và là người present chính khi demo.

## 2. Phần phụ trách cụ thể (output rõ ràng)

- **SPEC phần 1 (Canvas), phần 4 (Failure modes), phần 6 (Mini AI spec):** viết toàn bộ nội dung Canvas 3 cột Value/Trust/Feasibility, xác định augmentation thay vì automation, liệt kê 3 failure modes (hallucination, mù bảng biểu đồ, nhầm correlation vs causation), viết mini AI spec 1 trang tóm gọn sản phẩm.
- **Slide nhóm + thuyết trình demo:** thiết kế slide poster cho demo round (Problem → Solution → Auto/Aug → Demo flow), đứng present phần Problem statement + tại sao cắt bỏ plagiarism + giải thích augmentation + failure mode chính. Trả lời câu hỏi từ peer và GV trong phần Q&A.
- **Review SPEC tổng thể + quyết định scope:** sau khi nhận PM review, quyết định cắt Plagiarism Check và Citation Format Checker, đổi hướng sang Deep Extraction + Claim Verification. Rà soát lại toàn bộ SPEC để đảm bảo nhất quán sau khi pivot.

## 3. SPEC phần nào mạnh nhất, phần nào yếu nhất? Vì sao?

**Mạnh nhất: Failure modes (phần 4).**
Nhóm xác định được failure mode nguy hiểm nhất là hallucination khi extract — user có thể tin bảng so sánh mà không kiểm tra câu gốc. Mitigation cụ thể: grounded generation (mỗi cell kèm trích dẫn câu gốc 📎), N/A thay vì bịa. Thêm 2 failure mode ít hiển nhiên hơn: "mù bảng/biểu đồ" (abstract không chứa data chi tiết) và "nhầm correlation vs causation" (AI nói supported nhưng mức độ khác nhau). Cả 3 đều có mitigation thực tế, không phải mitigation lý thuyết.

**Yếu nhất: ROI (phần 5).**
3 kịch bản conservative/realistic/optimistic khác nhau chủ yếu ở số user, chưa tách rõ assumption khác (VD: conservative nên giả sử chỉ dùng abstract, optimistic mới có RAG full-text — khi đó token cost x10–x50 chưa được phản ánh đủ chi tiết trong bảng). Phần "benefit" quy đổi ra tiền ($5/h) khá chủ quan — khó justify con số này cho researcher Việt Nam. Nếu làm lại, sẽ dùng metric phi tiền tệ (số giờ tiết kiệm, số papers quét thêm) thay vì ép quy đổi USD.

## 4. Đóng góp khác (ngoài mục 2)

- Hỗ trợ Phú debug logic extract bảng: extraction ban đầu toàn trả N/A vì regex pattern quá strict — gợi ý mở rộng keyword list (thêm "propose", "introduce", "present" cho method detection, thêm pattern `\d+ images/samples/patients` cho dataset detection).
- Test thử Claim Verification: paste 5 đoạn literature review thật từ bài tập khác, phát hiện AI hay nhầm "correlation" nói thành "supported" → đề xuất thêm logic phân biệt causation vs correlation trong verifyClaimVsAbstract().
- Chuẩn bị backup plan cho demo: chụp screenshot kết quả đã chạy thành công, phòng trường hợp Semantic Scholar API bị rate limit lúc present.

## 5. Điều học được trong hackathon mà trước đó chưa biết

Trước hackathon, mình nghĩ product tốt = nhiều feature. Bản v1 của ScholarAI có 4 features (search, summarize, citation format, plagiarism) — nghe rất "đầy đủ". Nhưng sau khi nhận PM review, mình mới hiểu concept **"Swiss Army Knife trap"**: gom nhiều feature râu ria thì không feature nào làm đủ tốt để user quay lại. 

Bài học cốt lõi: **Cắt feature là một quyết định product, không phải quyết định kỹ thuật.** Cắt plagiarism check không phải vì "khó làm" mà vì "Turnitin đã làm tốt, không có AI-specific value". Cắt citation format không phải vì "không biết code" mà vì "lỗi sai dấu phẩy APA ít nguy hiểm hơn nhiều so với lỗi trích dẫn sai ngữ cảnh". Focus 200% vào 1 feature 10x better > 4 features 2x better.

## 6. Nếu làm lại, đổi gì? (cụ thể)

**Sẽ nhờ PM review SPEC draft trước khi build prototype, không phải sau.** Timeline thực tế: nhóm viết SPEC v1 tối Day 5 → Phú bắt đầu build prototype sáng Day 6 dựa trên SPEC v1 (3 tab: Search/Citation/Plagiarism) → nhận PM feedback trưa Day 6 → phải refactor bỏ 1 tab, đổi hướng 2 tab còn lại → mất ~2 tiếng rebuild. Nếu nhờ review SPEC draft trước 23h59 Day 5, sáng Day 6 đã build đúng hướng từ đầu, tiết kiệm 2 tiếng để polish prototype + prepare demo kỹ hơn.

Ngoài ra, sẽ interview ít nhất 2–3 researcher thật (hỏi giảng viên, anh chị PhD) trước khi viết Canvas. Canvas hiện tại dựa trên giả định của nhóm ("researcher mất 3-5h") — chưa validated bằng user research thực tế.

## 7. AI giúp gì? AI sai/mislead ở đâu?

**AI giúp:**
- Dùng Claude để brainstorm failure modes — AI gợi ý "mù thông tin dạng bảng/biểu đồ" mà nhóm không nghĩ ra (vì nhóm quen đọc abstract, quên rằng data quan trọng thường nằm trong Table/Figure).
- Dùng Claude để draft SPEC v1 nhanh — có bản draft hoàn chỉnh 6 phần trong 30 phút thay vì phải viết từ đầu. Giúp nhóm có base để iterate thay vì blank page.
- Dùng Claude để generate prototype React code — tiết kiệm thời gian build UI đáng kể, nhóm focus vào logic extraction + demo.

**AI sai/mislead:**
- **SPEC v1 bị "Swiss Army Knife":** Claude KHÔNG tự đề xuất cắt feature. Khi mình yêu cầu "viết SPEC cho tool search + summarize + citation check + plagiarism check", Claude viết đầy đủ cả 4 features mà không challenge "bạn có cần 4 features không?". AI rất giỏi thực thi yêu cầu nhưng không giỏi pushback — phải có PM con người mới nhận ra cần focus.
- **Tóm tắt abstract 3 dòng:** Claude viết feature "tóm tắt abstract 3 dòng" rất tự tin, nghe rất hợp lý. Nhưng PM chỉ ra: "abstract vốn đã là tóm tắt rồi — đây là useless feature". AI không hiểu rằng user cần structured extraction (bảng so sánh) chứ không cần thêm 1 layer tóm tắt nữa.
- **ROI quy đổi $5/h:** Claude tự chọn con số $5/h cho researcher wage mà không cảnh báo con số này cần validate. Nếu không review kỹ, nhóm sẽ nộp ROI với assumption sai.

**Bài học:** AI brainstorm + draft rất tốt, nhưng **không biết challenge scope** và **không biết đặt câu hỏi "cái này có thực sự cần không?"**. Product thinking (chọn cái KHÔNG làm) vẫn phải là con người.
