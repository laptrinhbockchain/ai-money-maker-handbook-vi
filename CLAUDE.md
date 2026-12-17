# CLAUDE.md

Tệp này cung cấp hướng dẫn cho Claude Code (claude.ai/code) khi làm việc với mã trong kho này.

## Tổng quan kho

Đây là **AI Money Maker Handbook (Bảo tàng các phương án kiếm tiền từ việc làm thêm)** — kho nội dung tiếng Trung tập trung vào nghề tay trái ứng dụng AI và hướng dẫn khởi nghiệp dành cho lập trình viên, người sáng lập giai đoạn đầu.

### Cấu trúc nội dung

Kho có hai thư mục nội dung chính:

1. **程序员的副业赚钱宝典** (Cẩm nang kiếm tiền nghề tay trái cho lập trình viên)
   - 425 chương (ch0001.md – ch0425.md)
   - Hướng dẫn thực hành giúp lập trình viên kiếm tiền từ kỹ năng kỹ thuật
   - Tập trung chiến lược kinh doanh có thể thực hiện, tính toán tài chính và đặc điểm thị trường Trung Quốc

2. **创业者早期的烦恼树洞** (Hỏi đáp về nỗi lo giai đoạn đầu của người khởi nghiệp)
   - 39 chương về các nền tảng của startup
   - Chủ đề gồm: PMF, các vòng gọi vốn, cổ phần, tuân thủ, chỉ số (MAU, ARR, LTV/CAC)
   - Dạng hỏi đáp với câu hỏi của người dùng và lời giải đáp chi tiết

## Quan điểm viết nội dung

### Cấu hình tác nhân (thư mục .prompt/)

Kho dùng khung tạo nội dung chuyên biệt được định nghĩa tại:

- **.prompt/agent.md** — định nghĩa chân dung “Kiến trúc sư nghề tay trái”
  - Vai trò: doanh nhân công nghệ có 10 năm kinh nghiệm
  - Sứ mệnh: chuyển “tư duy kỹ thuật” thành “tư duy kinh doanh”
  - Giọng văn: thẳng thắn, dựa trên dữ liệu, có cấu trúc (không sáo rỗng hay lời cổ vũ)

- **.prompt/skill.md** — năm kỹ năng tạo nội dung:
  1. `generate_business_ledger` — tính toán tài chính (chi phí khởi đầu, CAC, biên lợi nhuận, ROI)
  2. `define_mvp_strategy` — hướng dẫn sản phẩm khả dụng tối thiểu
  3. `china_local_traffic_hacking` — tiếp thị trên nền tảng Trung Quốc (WeChat, Douyin, Xiaohongshu, Xianyu)
  4. `risk_assessment` — rủi ro pháp lý, nền tảng và cung cấp dịch vụ
  5. `case_study_simulation` — câu chuyện thành công có vẻ thực tế của lập trình viên

### Yêu cầu nội dung

Khi tạo hoặc cập nhật các chương trong 程序员的副业赚钱宝典:

1. **Số liệu tài chính cụ thể**
   - Nêu con số cụ thể: giá (¥), chi phí, biên lợi nhuận, thời gian hoàn vốn
   - Tính: CAC (chi phí thu hút khách), LTV (giá trị vòng đời), ROI
   - Đưa ra ước tính doanh thu theo tháng cho cá nhân và nhóm

2. **Tập trung thị trường Trung Quốc**
   - Nhắc đến các nền tảng: 微信, 抖音, 快手, 小红书, 闲鱼, 淘宝, 1688, 知识星球
   - Tránh lời khuyên quốc tế chung chung
   - Xét quy định và tuân thủ tại Trung Quốc

3. **Định dạng SOP có thể thực hiện**
   - Hướng dẫn từng bước (như tài liệu mã nguồn)
   - Tránh lời khuyên mơ hồ như “phát triển bản thân” hay “mở rộng tầm nhìn”
   - Tập trung: tiền, lưu lượng khách, chuyển đổi, bàn giao

4. **Chỉ số kinh doanh**
   - Gồm: định giá, chi phí đầu tư, thời gian hoàn vốn
   - Biên lợi nhuận, biên lợi nhuận gộp
   - Chỉ số Sao Bắc Đẩu, KPI, OKR nếu phù hợp

5. **Tuân thủ**
   - Chỉ những nghề tay trái hợp pháp
   - Gắn cờ hoạt động vùng xám (thu thập dữ liệu cá nhân trên web, gian lận trò chơi)
   - Nêu rõ ranh giới pháp lý

## Tự động hóa

### GitHub Actions

- **Workflow**: `.github/workflows/task.yml`
  - Chạy hằng ngày lúc 23:30 UTC (cron: `30 23 * * *`)
  - Cập nhật `DATA_UPDATE.md` bằng thời điểm hiện tại
  - Tự động commit và đẩy lên nhánh main

## Quy trình Git

- **Nhánh chính**: `main`
- **Trạng thái hiện tại**: `.gitignore` đã thay đổi
- **Cách đặt thông điệp commit**: mô tả bằng tiếng Trung hoặc tiếng Anh

## Quy ước đặt tên tệp

- Tệp chương: `ch####.md` (bốn chữ số, điền số 0 ở đầu)
- Phạm vi: ch0001.md đến ch0425.md (程序员的副业赚钱宝典)
- Phạm vi: ch0001.md đến ch0039.md (创业者早期的烦恼树洞)

## Quy trình cập nhật nội dung

Khi cập nhật chương (như đề cập trong mm-README.md):

1. Đọc `.prompt/agent.md` và `.prompt/skill.md` để biết chân dung và kỹ năng
2. Chương mục tiêu: từ ch0374.md trở đi
3. Bổ sung:
   - Chi tiết vận hành hơn
   - Bối cảnh thị trường Trung Quốc
   - Chỉ số cụ thể (giá, chi phí, chu kỳ, biên lợi nhuận, KPI)
   - Nội dung thực tế, không phóng đại
4. Áp dụng cả năm kỹ năng từ skill.md vào từng chương

## Mục đích của kho

Đây là **nền tảng đóng góp nội dung** nơi người dùng có thể:
- Gửi trường hợp kiếm tiền bằng AI qua GitHub Issues
- Chia sẻ bài viết, website, blog, tweet về kiếm tiền từ AI
- Xem tài nguyên tuyển chọn cho hacker độc lập và nhà phát triển

Tài nguyên liên quan được dẫn trong README:
- Bộ công nghệ đưa sản phẩm ra thị trường quốc tế
- Sổ tay nguyên tắc kiếm tiền bằng AI
- Tự xây dựng X của riêng bạn
- 1.000 dự án nhà phát triển độc lập Trung Quốc
