# Bàn giao phiên làm việc (cập nhật 2026-11-23)

File này giúp một phiên Claude Code mới tiếp tục dự án mà không cần lịch sử chat cũ, kể cả khi dùng tài khoản hoặc máy khác. Phiên mới đọc theo thứ tự: `CLAUDE.md` → file này → `docs/decision-log.md`.

Không có mật khẩu, token hay key nào trong file này, và không được thêm vào.

## 1. Người dùng và cách làm việc
- Người dùng viết tiếng Việt; trả lời bằng tiếng Việt.
- Người dùng tự stage, commit, push và merge PR. Agent không commit hay push, và không bao giờ đụng `main` hoặc `deploy`.
- Kiến trúc agent: Main Agent cộng 6 subagent trong `.claude/agents/`. Vì subagent không gọi được subagent khác, Main Agent chạy general-purpose agent và bảo nó làm theo file `.claude/agents/<tên>.md`. Mỗi việc có task file trong `tasks/active/`, xong thì chuyển sang `tasks/completed/`. Báo cáo theo 7 mục.
- Máy không có `gh` CLI. PR mở bằng trình duyệt.

## 2. Quy trình deploy
1. Làm trên nhánh `content/home-and-category-seo-2026-11-05`, rồi push nhánh đó.
2. Mở PR trên GitHub (`1412370/united-autism-therapy`) và merge vào `main`.
3. GitHub Actions build, chạy audit, rồi publish `dist/` sang nhánh `deploy`.
4. Vào GoDaddy cPanel → Git Version Control → Manage → Pull or Deploy. Bấm "Update from Remote", rồi "Deploy HEAD Commit". Code được deploy vào `public_html` (IP 132.148.177.135).

Lệnh kiểm tra:
- `npm run build`: phải ra 0 errors. Có 1 hint ServiceCard đã biết từ trước.
- `npm run audit`: phải ra "no issues". Gần nhất là 69 trang.

Xem thử trên máy: `E:\project autims therapy\.claude\launch.json`, cấu hình "uat-preview", chạy astro preview ở cổng 4321.

## 3. Form tư vấn và Google Sheet
- Form có ở trang chủ (`#consultation`) và `/contact/`. Component: `src/components/ContactForm.astro`. Các trường giống form của Spectrum.
- Form gửi tới một Google Apps Script web app. Script ghi vào tab "Intake Requests" và gửi email. Bản lưu của script là `docs/google-apps-script/Code.gs`, hướng dẫn trong `SETUP.md`.
- Email nhận thông báo (`NOTIFY_EMAIL`): 3 địa chỉ. Bản trong repo đã cập nhật, nhưng **cần xác nhận người dùng đã dán vào Apps Script và deploy New version chưa**.
- Khi cập nhật script: Deploy → Manage deployments → Edit → New version. Không bấm "New deployment", vì như vậy URL đổi.
- Rủi ro: form thu thông tin y tế trên Google thường, không có BAA. Khuyến nghị chuyển sang Workspace có BAA. Google Ads enhanced conversions tự động phải tắt.

## 4. Trạng thái hiện tại
- Bản ngày 18/11 có:
  - form trên trang chủ và map hiện thẳng
  - từ khóa ABA/autism
  - bài autism-treatment-options
  - mở rộng 2 bài bcba-vs-rbt và what-age
  - các sửa lỗi từ audit SEO

  Bản này đã commit ("New update") và push lên nhánh content. **Lần kiểm tra cuối (20/11), nó chưa được merge vào main nên chưa lên trang live.** Cần kiểm tra lại bằng `git log origin/main` và xem trang live có `id="consultation"` chưa.
- `Code.gs` (thêm 2 email) có thể vẫn chưa commit.
- Audit SEO ngày 17/11 đạt 77/100. Báo cáo ở `E:\project autims therapy\unitedautismtherapy.org-audit\` (ACTION-PLAN.md, FULL-AUDIT-REPORT.md).
- Kế hoạch SEO 12 tháng (23/11) ở `E:\project autims therapy\unitedautismtherapy.org-seo-plan\`, gồm 5 file: SEO-STRATEGY, COMPETITOR-ANALYSIS, SITE-STRUCTURE, CONTENT-CALENDAR, IMPLEMENTATION-ROADMAP. Các file này nằm ngoài repo; muốn giữ khi đổi máy thì phải sao chép.

## 5. Việc còn mở
**Người dùng làm trong các tài khoản:**
- Merge PR, deploy, rồi kiểm tra form và map trên trang live.
- Dán `Code.gs` mới vào Apps Script và deploy New version.
- 301 `unitedautismthereapy.com`: thêm alias trong cPanel (share document root), đổi DNS A về 132.148.177.135, chạy AutoSSL. Hiện domain này vẫn phục vụ site GoHighLevel. `unitedautismcenter.com` đã 301 xong.
- Search Console: Change of Address cho các domain cũ.
- Tắt enhanced conversions tự động trong Google Ads.
- Đo lại PageSpeed sau khi deploy, để xem LCP có xuống dưới 2,5 s không.

**Cần khách hàng cung cấp** (7 câu hỏi ở cuối IMPLEMENTATION-ROADMAP.md):
- thành phố đang phục vụ
- danh sách bảo hiểm thật (form đang liệt kê 8 hãng chưa xác minh)
- BCBA có tên
- ảnh thật
- độ tuổi nhận trẻ
- ngôn ngữ của nhân viên
- vị trí đang tuyển

Thêm: URL GBP (trong `site.ts` đang là placeholder), và vùng "Orange" có phải là một cơ sở thật không.

**Nội dung:**
- Ảnh đại diện riêng cho bài autism-treatment-options.
- Nguồn AAP, DDS, DHCS trong bài what-age chưa kiểm tra lại được.
- Cập nhật mục 3 của `ARTICLE_BRIEF.md` theo `docs/research/2026-11-18-keyword-content-sources.md`.

## 6. Dự án liên quan
- Site Avalon (`avalonnailsheadspa.com`) được tạo trong một phiên riêng, làm addon domain trên cùng gói GoDaddy Deluxe. Không thuộc repo này.

## 7. Cập nhật 2026-11-30 (thay thế các mục trạng thái cũ ở trên nếu mâu thuẫn)

### Đã xong và đang chạy
- Ba bài mới đã merge (PR #12) và có trên trang live: `what-happens-after-early-start-at-age-3`, `echolalia-in-autism`, `stimming-in-autism`. Nghiên cứu nguồn ở `docs/research/2026-11-26-three-articles-sources.md`. Back-link từ 8 bài cũ, keyword map và calendar đã cập nhật. Bài chưa có chuyên viên duyệt, ảnh đại diện đang dùng tạm ảnh có sẵn.
- Lỗi CI ngày 26/11 do quên commit file mới (`git add -u` bỏ sót file chưa theo dõi). Dùng `git add -A` rồi kiểm tra `git status` trước khi commit.
- `Code.gs`: NOTIFY_EMAIL có 3 địa chỉ (nntnhan96@gmail.com, kellyavalon8@gmail.com, support@unitedautismtherapy.org). Cần xác nhận người dùng đã dán vào Apps Script và deploy "New version", và hộp thư support@ đã tạo trong cPanel chưa.
- Kế hoạch SEO 12 tháng (23/11) ở `E:\project autims therapy\unitedautismtherapy.org-seo-plan\` (ngoài repo): SEO-STRATEGY, COMPETITOR-ANALYSIS, SITE-STRUCTURE, CONTENT-CALENDAR, IMPLEMENTATION-ROADMAP.

### Google Ads và theo dõi chuyển đổi (làm trong tài khoản, không ở repo)
- Website gửi `generate_lead` (khi gửi form) và `click_to_call` qua gtag; tag Google Ads trong `site.ts` (`googleAdsId`).
- GA4 (tài sản 563914024, "United Autism Therapy", ngành Sức khỏe) đã liên kết với tài khoản Ads tên "Avalon Nail Bar" (839-680-7084). Tài khoản này thấy tag của site autism nên là đúng tài khoản. Cần tắt "Quảng cáo được cá nhân hóa" trong liên kết (đang Đã bật): dịch vụ y tế.
- Đã nhập `generate_lead` vào Ads (danh mục Lượt gửi biểu mẫu khách hàng tiềm năng, Chính, Số lượng Một, nên chọn không dùng giá trị). Trạng thái "Cần chú ý/Đang chờ" bình thường tới khi có đơn thật.
- Đã chuyển "Giới thiệu về chúng tôi" (xem trang About) sang Phụ. Hai chiến dịch trước đây dùng Lượt xem trang làm mục tiêu cụ thể; nay lead form và cuộc gọi đã 2/2 chiến dịch.
- Còn phải làm: đặt "Cuộc gọi từ quảng cáo" thành Chính (cả hai hành động gọi đang là Phụ, sai) và để "Calls from ads" là Phụ; gỡ mục tiêu "Xem đường đi" khỏi 2 chiến dịch; đánh dấu sao `generate_lead` thành sự kiện chính trong GA4 nếu chưa (cần có ít nhất 1 lượt sự kiện, xem ở tab Sự kiện gần đây); tắt "Mục tiêu mặc định" của Lượt xem trang; thêm từ khóa phủ định (tên đối thủ, adult, jobs, certification, los angeles...) ở cấp tài khoản; đặt vị trí nhắm "Sự hiện diện" (ở hoặc thường xuyên ở), bán kính khoảng 15–20 km quanh Westminster; kiểm tra lại bảng Search term sau 1–2 tuần.
- Search terms ngày 25/11: khoảng 74% chi phí đi vào tên đối thủ, 22% vào "adult autism centers", chỉ khoảng 2% đúng nhu cầu, 0 chuyển đổi.
- Đã soạn danh sách Search themes (~40 mục) cho Performance Max và danh sách chú thích (callout ≤25 ký tự) chỉ dùng thông tin đã xác minh.

### Quy trình giao việc cho agent
- Người dùng chỉ nói yêu cầu, Main Agent chọn agent theo `docs/agent-workflows.md`: content-strategist (viết), research-analyst (nguồn), web-developer (code), qa-specialist (kiểm), seo-specialist (rà SEO), marketing-specialist (kế hoạch quảng cáo, chỉ ghi `docs/marketing/`). Task file ở `tasks/active/` rồi chuyển `tasks/completed/`.
- Chưa có agent cho: thao tác trực tiếp trên Ads/GBP/GoDaddy/Search Console, thiết kế ảnh, nhân sự. Người dùng hỏi về "hệ thống nhân sự" nhưng không tìm thấy gì trong dự án; chưa rõ họ chỉ cái gì.

### Việc mở
- Hai ý chính còn từ trước: 301 cho `unitedautismthereapy.com`, tắt enhanced conversions tự động, Change of Address trong Search Console.
- Dữ liệu cần khách hàng (7 câu hỏi cuối `IMPLEMENTATION-ROADMAP.md`): thành phố phục vụ, danh sách bảo hiểm, BCBA có tên, ảnh thật, độ tuổi nhận trẻ, ngôn ngữ nhân viên, vị trí đang tuyển.
- Ảnh: 3 bài mới cần ảnh riêng; đã đề nghị làm ảnh OG, ảnh Google Ads, ảnh mạng xã hội bằng HTML/SVG; không tạo ảnh giả người thật.
- Kiểm tra gói DDS Early Start bản 08/2025 trong trình duyệt (bài Early Start dùng bản 2023); nhờ chuyên viên ngôn ngữ trị liệu và OT duyệt bài echolalia và stimming.
