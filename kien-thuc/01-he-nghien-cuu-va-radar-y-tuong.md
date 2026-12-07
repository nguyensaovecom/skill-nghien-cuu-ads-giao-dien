# Hệ chuyên môn Nghiên cứu: nghiên cứu sâu và radar ý tưởng sản phẩm

Cập nhật: 22/11/2026 · Hệ chuyên môn: Nghiên cứu
Dùng cho skill: he-nghien-cuu
Nguồn: repo mvanhorn/last30days-skill tại commit 64b1f00; repo jordan-gibbs/hyperresearch tại commit 8f192b8

## Kết luận

Hai repo bổ sung cho nhau:

| Repo | Thế mạnh | Lấy gì |
| --- | --- | --- |
| last30days | Biết **cộng đồng đang nói gì trong 30 ngày qua**: Reddit, X, YouTube, TikTok, Hacker News, GitHub, Polymarket, trang tuyển dụng, bằng sáng chế và hơn 20 nguồn khác; xếp hạng theo mức tương tác thật, không theo SEO | Cách đọc tín hiệu, cách chấm nguồn theo tương tác, cách gộp cùng một câu chuyện từ nhiều nền tảng, các "tín hiệu ngầm" như tuyển dụng và bằng sáng chế |
| hyperresearch | **Nghiên cứu sâu có kiểm chứng**: 16 bước từ tách câu hỏi tới kiểm trích dẫn; giữ kho nguồn tích lũy qua các lần chạy | Quy trình tách câu hỏi, quét nhiều góc nhìn, tìm mâu thuẫn, phản biện, kiểm trích dẫn, luật "sửa từng chỗ, không viết lại" |

Hệ Nghiên cứu của Sao dùng phương pháp của cả hai, chạy bằng công cụ tìm kiếm và đọc web của Claude. Hai repo là công cụ tùy chọn cài trên Claude Code ở máy khi cần chạy sâu hơn.

## Phương pháp last30days: đọc tín hiệu cộng đồng

1. **Xác định ai và ở đâu:** với một chủ đề, tìm tài khoản X của người sáng lập, repo GitHub, subreddit, hashtag TikTok, kênh YouTube liên quan.
2. **Tìm song song mọi nguồn,** mở rộng nhiều cách hỏi, chấm theo tương tác, độ liên quan, độ mới.
3. **Đọc sâu chứ không đọc tiêu đề:** lời chép video, bình luận hàng đầu kèm số vote, chú thích TikTok, tỷ lệ cược trên thị trường dự đoán.
4. **Gộp cùng một câu chuyện** xuất hiện trên nhiều nền tảng thành một cụm.
5. **Tổng hợp một bản tin** có số liệu cụ thể, có nguồn, xếp theo mức người thật quan tâm.

Tín hiệu đáng giá: một chủ đề Reddit hàng nghìn vote mạnh hơn một bài blog không ai đọc; tin tuyển dụng của một công ty cho thấy họ sắp làm gì; bằng sáng chế mới khác thường là dấu hiệu sản phẩm sắp ra; quảng cáo Meta đang chạy cho thấy thương hiệu đang trả tiền để nói gì.

Chế độ khám phá: hỏi "điều gì đang bùng nổ trong lĩnh vực X" thì quét danh sách nổi bật của Reddit, Hacker News, Digg, X thay vì tìm một từ khóa.

## Phương pháp hyperresearch: nghiên cứu sâu có kiểm chứng

**Hai nguyên tắc chịu lực:**

1. **Câu hỏi gốc là bất di bất dịch.** Lưu nguyên văn câu hỏi của người hỏi; mọi bước và mọi agent con đọc lại nó.
2. **Sửa từng chỗ, không viết lại.** Sau bản tổng hợp, mọi chỉnh sửa là sửa đúng đoạn, không sinh lại cả báo cáo.

**Các bước chính**, bản nhẹ cho câu hỏi giới hạn và bản đầy đủ cho phân tích có lập luận:

| Bước | Việc |
| --- | --- |
| Tách | Câu hỏi thành các ý nguyên tử và ma trận phủ; chọn bản nhẹ hay đầy đủ |
| Quét rộng | Kế hoạch tìm nhiều góc nhìn, nhiều đợt lấy nguồn song song |
| Đồ thị mâu thuẫn | Ghép các nguồn mâu thuẫn thành cụm có xếp hạng |
| Đào sâu | Nhiều agent đào từng điểm then chốt, mỗi agent cam kết một lập trường có bằng chứng |
| Đối chiếu | Hòa giải các lập trường, rút ra bất đồng giữa chuyên gia |
| Phản biện kho nguồn | Hỏi "nguồn nào sẽ lật ngược kết luận này", rồi đi tìm |
| Tổng hợp bằng chứng | Các khẳng định chính kèm trích nguyên văn |
| Viết nháp | Ba bản nháp song song từ ba góc, rồi tổng hợp |
| Phản biện | Bốn agent phê bình độc lập, tìm thêm nguồn cho chỗ hổng |
| Vá | Sửa đúng chỗ theo phê bình |
| Kiểm trích dẫn | Mỗi câu gắn nguồn phải khớp nguồn; câu trích phải có nguyên văn trong nguồn |
| Đánh bóng và kiểm dễ đọc | Bỏ chữ thừa, đề xuất sửa cho dễ đọc |

**Luật được ép cứng:** câu trích không có nguyên văn trong nguồn thì không được xuất bản; nguồn đã bị rút lại thì không được trích mà không ghi chú; nhiều bản sao của cùng một thông cáo báo chí chỉ tính một phiếu; mỗi lần chạy có trần chi phí, vượt trần là dừng.

**Chấm chất lượng nguồn:** loại nguồn, mức hữu ích khi đọc, số lần được trích dẫn, có bị rút lại không, độ trung tâm trong mạng liên kết.

**Giọng báo cáo** chọn theo động từ của câu hỏi: dạy, khảo sát toàn cảnh không phán, phân tích có đánh giá, hoặc bảo vệ một luận điểm.

## Radar ý tưởng sản phẩm của Sao

Nhiệm vụ tự chạy lúc 5 giờ 41 sáng giờ Việt Nam, 3 ngày một lần, để kết quả có trong hộp thư trước 6 giờ. Gửi email tới nguyensao.vecom@gmail.com và lưu một Google Doc vào thư mục Drive "Kho kiến thức hệ thống / Nghiên cứu / Radar ý tưởng".

**Quy trình mỗi lần chạy:**

1. Đọc các bản radar trước trong thư mục Drive để không lặp ý tưởng.
2. Quét tín hiệu 30 ngày qua theo phương pháp last30days, ở bốn vùng: công cụ AI và agent; thương mại điện tử và bán hàng đa kênh ở Việt Nam và Đông Nam Á; vận hành và tự động hóa cho SMB; martech và quảng cáo.
3. Nguồn ưu tiên: Hacker News, Reddit, GitHub trending và repo mới tăng sao nhanh, Product Hunt, X, YouTube, báo và diễn đàn công nghệ, kinh doanh Việt Nam, thông báo của TikTok Shop, Shopee, Zalo, Haravan.
4. Rút ra những nỗi đau có bằng chứng: người dùng phàn nàn, hỏi cách làm, trả tiền cho giải pháp tạm.
5. Chấm từng ý tưởng theo bảng dưới, giữ tối đa 5 ý.
6. Kiểm trích dẫn: mọi số liệu và trích dẫn có đường dẫn mở được.

**Bảng chấm ý tưởng, mỗi tiêu chí 1 tới 5:**

| Tiêu chí | Câu hỏi |
| --- | --- |
| Bằng chứng nỗi đau | Có người thật nói về vấn đề này nhiều lần trong 30 ngày không |
| Sẵn lòng trả tiền | Họ đang trả tiền cho cách giải quyết tạm nào không |
| Hợp tài sản của Sao | Dùng được quan hệ NEC, BD Outsource, GrowthOps, OMB, kinh nghiệm Haravan và TMĐT không |
| Dễ build với stack của Sao | Làm được bản đầu trong 2 tuần trên Cloudflare với bộ skill hiện có không |
| Cạnh tranh | Ở Việt Nam đã có ai làm tốt chưa |
| Thời điểm | Vì sao là bây giờ |

**Mỗi ý tưởng trong email gồm:** tên và một câu mô tả; nỗi đau và bằng chứng có link; ai trả tiền và bao nhiêu; bản đầu 2 tuần làm gì; kênh có khách đầu tiên; điểm theo bảng; rủi ro lớn nhất. Cuối email là mục tín hiệu đáng theo dõi và một dòng ghi nguồn nào không truy cập được lần này.

## Khi chạy hai công cụ gốc trên máy

| Công cụ | Cài | Lưu ý an toàn |
| --- | --- | --- |
| last30days | Theo hướng dẫn trong repo, ghim commit 64b1f00 | Có thể **đọc cookie trình duyệt** để tìm trên X và Reddit bằng tài khoản của bạn, và quét lịch sử phiên làm việc của các agent trên máy. Cả hai đều hỏi trước. Mặc định trả lời không, chạy với `--no-browser-cookies`. Khi cấu hình model xếp hạng lại, chủ đề và đoạn trích được gửi tới nhà cung cấp model đó |
| hyperresearch | `pip install hyperresearch` rồi cài vào dự án theo README; ghim bản đã kiểm | Bản đầy đủ chạy 1,5 tới 2,5 giờ và tốn nhiều lượt model; đặt trần chi phí khi khởi tạo lần chạy |

## Kết quả kiểm

| Repo | Kết luận | Ghi chú |
| --- | --- | --- |
| mvanhorn/last30days-skill @ 64b1f00 | Vàng | MIT. Phát hiện nghiêm trọng là gợi ý cài CLI của Grok trong changelog và mẫu kiểm trong test, cùng mẫu chuỗi đào coin trong test chống đào coin. Vàng vì có tính năng đọc cookie trình duyệt, quét lịch sử phiên agent, có hook plugin; tất cả đều cần đồng ý |
| jordan-gibbs/hyperresearch @ 8f192b8 | Xanh | MIT. Phát hiện là địa chỉ IP trong test và cấu hình; có `setup.py` chuẩn của gói Python. README có quảng cáo bản hosted trả phí, không bắt buộc |
