# Kế hoạch SEO 90 ngày cho vanhi.id.vn

Vanhi.id.vn là nơi người xem tìm hiểu Văn Hỉ, học cách ứng dụng AI Agent và chọn chương trình thực hành. Ưu tiên những truy vấn có bài viết, video hoặc chương trình thật để đáp ứng. Mảng Speed Reading có website chuyên đề riêng. Trang này giới thiệu các hình thức học và kết nối kỹ năng đọc với việc học, kiểm tra và áp dụng AI.

## Kiểm tra bản đang chạy và mã nguồn

- Website phục vụ HTTPS, có robots.txt và sitemap. Trang chủ cũ hiển thị ngày khai giảng Hermes 05/12/2026 và dùng một URL đăng ký cho hai tên workshop. Bản nâng cấp lấy lịch và học phí tại nơi đăng ký, đồng thời dẫn workshop TP.HCM về trang chương trình tương ứng.
- Sitemap cũ liệt kê trang quản lý link, ba trang chuyển hướng YouTube và hai trang phân loại rỗng. Sitemap mới chọn 48 URL, gồm năm trang chương trình tĩnh. Trang quản lý, dashboard và video phát lại tiếp tục có URL để mở trực tiếp. Noindex chỉ hướng dẫn công cụ tìm kiếm.
- Hai cặp bài có ý định tìm kiếm gần nhau. Các URL cũ được giữ lại và tiêu đề được phân vai theo nội dung. Dùng báo cáo theo trang và truy vấn để quyết định có cần hợp nhất sau khi đủ dữ liệu.
- Link rút gọn /flyhermes trả 404 và đã được gỡ khỏi danh sách công cụ. /nous và /eleven có phản hồi chuyển hướng trên website. Hai liên kết ảnh dạng GitHub redirect đã được đổi sang đường dẫn ảnh gốc.
- Form bài viết có cùng ID với form chân trang. Bản sửa giữ một form trên mỗi trang sử dụng form và thêm thông báo trạng thái có thể đọc bằng công nghệ hỗ trợ. Endpoint FluentCRM hiện chưa trả header CORS cho preflight từ vanhi.id.vn trong kiểm tra công khai. Cần xác thực gửi thật bằng địa chỉ thử nghiệm và kiểm tra contact xuất hiện trong CRM.
- Hai dashboard /10v và /spm là tài liệu làm việc hiện có trên URL công khai. Một số mục lục của chúng có anchor sai. Các dashboard được loại khỏi sitemap và có quy tắc noindex ở Cloudflare. Nếu nội dung chỉ dành cho đội nội bộ, chuyển sang nơi có kiểm soát truy cập. Rà thiết kế quản trị link sử dụng token trình duyệt trong đợt bảo trì riêng.
- Chưa có quyền xem số liệu Search Console, lượng tìm kiếm, thứ hạng thật hoặc dữ liệu chuyển đổi. Ưu tiên dưới đây dựa trên mục đích tìm kiếm và khả năng bổ sung nội dung có bằng chứng.

## Từ khóa và trang đích

| Ưu tiên | Truy vấn tiếng Việt | Nhu cầu | Trang đích | Nội dung cần bổ sung |
| --- | --- | --- | --- | --- |
| P1 | Văn Hỉ, Văn Hỉ AI Agent | Tìm người dạy và chương trình | [Trang chủ](https://vanhi.id.vn/) | Giữ hồ sơ tác giả nhất quán với YouTube và các trang chương trình |
| P1 | AI Agent cho doanh nghiệp nhỏ, triển khai AI Agent | Xây quy trình đầu tiên | [7 bước triển khai](https://vanhi.id.vn/blog/7-buoc-trien-khai-ai-agent-cho-doanh-nghiep-nho/) | Thêm sơ đồ quy trình và mẫu đánh giá từ một lần triển khai thật |
| P1 | học AI Agent cho người mới, bắt đầu với AI Agent | Tự học theo lộ trình | [Lộ trình 7 ngày](https://vanhi.id.vn/blog/bat-dau-voi-ai-agent-tu-dau-lo-trinh-7-ngay/) | Thêm một bài tập nhỏ mỗi ngày và tiêu chí hoàn thành |
| P1 | AI Agent Zalo OA, tự động trả lời khách trên Zalo OA | Tích hợp kênh chăm sóc khách | [Hướng dẫn Zalo OA](https://vanhi.id.vn/blog/tich-hop-ai-agent-voi-zalo-oa/) | Minh họa một luồng thật, quyền cần thiết, lỗi thường gặp và bước chuyển cho nhân viên |
| P1 | khóa học Hermes Agent, đào tạo Hermes Agent | So sánh và chọn lớp | [Giải pháp Hermes](https://vanhi.id.vn/giai-phap/hermes-agent/) | Bổ sung mục tiêu đầu ra, điều kiện tham gia và liên kết IQPLUS |
| P1 | workshop AI Agent TP.HCM, workshop nhân viên ảo miễn phí | Xem lịch và đăng ký | [Workshop TP.HCM](https://vanhi.id.vn/off) | Duy trì lịch, địa điểm và điều kiện tham gia đã xác nhận |
| P2 | Hermes Agent là gì | Tìm hiểu công cụ | [Hồ sơ công cụ Hermes](https://vanhi.id.vn/cong-cu-ai/hermes-agent/) | Ví dụ công việc, giới hạn, chi phí mô hình và nguồn Nous Research |
| P2 | học Hermes Agent miễn phí, hướng dẫn Hermes Agent tiếng Việt | Xem hướng dẫn thực hành | [Lộ trình video miễn phí](https://vanhi.id.vn/tt) | Thêm bài tập, mục lục rõ và nội dung tóm tắt bên dưới video |
| P2 | dịch vụ cài đặt Hermes Agent | Tìm người hỗ trợ triển khai | [Dịch vụ cài đặt](https://vanhi.id.vn/sp) | Sơ đồ bàn giao, phạm vi hỗ trợ và tình huống phù hợp |
| P2 | chi phí triển khai AI Agent | Dự trù ngân sách | [Chi phí triển khai](https://vanhi.id.vn/blog/chi-phi-setup-ai-agent-cho-doanh-nghiep-nho/) | Chú thích nguồn và thời điểm khảo sát, thêm cấu hình mẫu có chi phí định kỳ |
| P2 | AI Agent viết bài blog, tự động hóa blog | Thiết kế quy trình nội dung | [AI Agent viết và đăng blog](https://vanhi.id.vn/blog/ai-agent-viet-bai-blog-dang-len-website/) | Minh họa quy trình có bước duyệt, phân biệt với trang giới thiệu dịch vụ |
| P2 | kinh doanh một người với AI Agent, one-person business | Vận hành doanh nghiệp một người | [One-Human Business](https://vanhi.id.vn/blog/one-human-business-kinh-doanh-1-nguoi-voi-ai-agent/) | Checklist giao việc đầu tiên và cách đo thời gian thực tế |
| P2 | đọc nhanh để kiểm tra nội dung AI, học đọc nhanh cùng Văn Hỉ | Tìm kỹ năng đọc và mô hình học | [Bài liên kết Speed Reading và AI](https://vanhi.id.vn/blog/vi-sao-hoc-doc-nhanh-truoc-khi-giao-viec-cho-ai-agent/) | Bài tập đo tốc độ và mức hiểu. Trang đích đăng ký học là [Speed Reading](https://speedreading.vn/sp-online) |

Khảo sát kết quả tìm kiếm cho thấy nhóm Hermes có tài liệu tiếng Việt và khóa đào tạo, còn nhóm doanh nghiệp nhỏ có trang giải pháp lẫn khóa học. Vì vậy, dùng bài thực hành có ví dụ và dữ liệu kiểm thử để phục vụ truy vấn cụ thể trước khi mở rộng sang cụm ngắn như “AI Agent”.

## Lịch triển khai và cách đo

| Thời điểm | Công việc | Kết quả kiểm tra |
| --- | --- | --- |
| Tuần 1–2 | Xác minh tài sản Search Console; gửi sitemap; Inspect trang chủ và các trang P1; ghi mốc dữ liệu Việt Nam 28 ngày gần nhất. Kiểm tra form CRM và giờ workshop thực tế. | Google nhận sitemap; ghi nhận trạng thái lập chỉ mục, canonical và số nhấp/hiển thị theo URL. Có lần đăng ký thử xuất hiện trong CRM. |
| Tuần 3–4 | Bổ sung ví dụ thật vào bài 7 bước và lộ trình 7 ngày. Hoàn thiện trang Hermes và workshop. Dẫn từ mô tả video YouTube liên quan về trang đích phù hợp. | Mỗi trang P1 có tác giả, một hành động tiếp theo và ít nhất một minh họa hoặc bài tập có thể làm theo. |
| Tuần 5–8 | Cập nhật bài Zalo OA, chi phí và viết blog. Thêm mẫu kiểm thử với dữ liệu giả, ảnh thao tác và điều kiện cần chuyển cho người xử lý. Rà giá và lịch trên landing page. | Theo dõi truy vấn dài bắt đầu có hiển thị. Đọc báo cáo theo cặp truy vấn–URL để phát hiện bài cạnh tranh nhau. |
| Tuần 9–12 | So sánh hai kỳ 28 ngày; chỉnh tiêu đề/mô tả cho trang có hiển thị nhưng ít lượt nhấp. Xem các truy vấn có vị trí trung bình 8–20 để bổ sung nội dung đúng nhu cầu. | Báo cáo số URL ưu tiên đã được lập chỉ mục, số truy vấn xuất hiện trong 10 kết quả đầu và số lượt nhấp/chuyển đổi theo trang. |

Đo CTR và vị trí trung bình trong Search Console qua bộ lọc Việt Nam, rồi kiểm tra theo trang và nhóm truy vấn. Khi có tài khoản Analytics hoặc dữ liệu CRM, đo riêng lượt nhấp Zalo, lượt chuyển sang trang đăng ký khóa học và đăng ký email thành công. Chỉ ghi nhận đăng ký khi có xác nhận từ bên nhận. Dùng chỉ số thực tế sau 28 ngày để đặt mục tiêu tăng trưởng và chọn trang có cơ hội vào top 10.

Khi cập nhật nội dung, giữ URL hoạt động. Nếu có dữ liệu cho thấy hai bài trả lời cùng một câu hỏi, chọn bài chính, hợp nhất phần hữu ích và triển khai chuyển hướng vĩnh viễn tại nền tảng đang phục vụ domain trước khi xóa bài cũ.

## Nguồn tham chiếu

- [Google Search Central — Hướng dẫn SEO](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Google Search Central — Tạo và gửi sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
- [Google Search Central — Chọn URL chuẩn](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)
- [Tài liệu Hermes Agent của Nous Research](https://hermes-agent.nousresearch.com/docs/)
- [Ví dụ kết quả tìm kiếm nhóm AI Agent cho SME](https://pm.spo2x.com/courses/course/agent-sme-vietnam)
- [Ví dụ kết quả tìm kiếm nhóm khóa học Hermes Agent](https://mcivietnam.com/course-detail/khoa-hoc-hermes-agent-xay-dung-he-thong-ai-tu-dong-hoa-toan-dien/)
