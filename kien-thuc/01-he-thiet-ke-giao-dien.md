# Hệ chuyên môn Thiết kế giao diện: quy tắc chung cho mọi web và app

Cập nhật: 22/11/2026 · Hệ chuyên môn: Thiết kế giao diện
Dùng cho skill: he-thiet-ke-giao-dien
Nguồn: repo elayadesign/ai-design-skills tại commit 456d9e0; repo meta/astryx tại commit 9b64eeb; repo MengTo/threeui tại commit 68802d5

## Kết luận

Hệ này áp dụng cho **mọi giao diện Sao làm**: app, Hub quản trị, dashboard, landing page, web bán hàng Haravan, mini app, màn hình trong Figma. Ba repo giữ ba vai khác nhau:

| Repo | Vai | Lấy gì |
| --- | --- | --- |
| ai-design-skills | **Luật thị giác mặc định**: hai skill `landing-page-design` và `figma-designer` | Thang chữ, kiểu chữ có tên, thang khoảng cách, công thức bo góc lồng nhau, màu hai lớp có chế độ sáng và tối, đủ trạng thái, cấu trúc landing page, danh sách kiểm trước khi giao |
| Astryx của Meta | **Nguyên tắc thiết kế có kiểm chứng** và **thư viện component React** hơn 150 component, 7 theme, có template trang và CLI cho agent | Bộ nguyên tắc phân cấp không gian, nhịp điều khiển, phân cấp chữ, điểm nhấn màu, trạng thái người dùng, hệ thống và agent, chuyển động, bố cục template; dùng làm thư viện cho app React |
| ThreeUI | **Hiệu ứng 3D và WebGL** dựng sẵn: nền hero, quả cầu, nút shader, chữ chuyển động, khoảng 160 biến thể miễn phí | Dùng làm điểm nhấn cho landing page và trang giới thiệu, theo luật hiệu năng bên dưới |

## Thứ tự ưu tiên khi luật đụng nhau

1. Yêu cầu rõ của Sao trong lúc làm.
2. Bộ nhận diện của thương hiệu đang làm: deck NEC theo `growthops-deck-design`, brand brief của khách, theme Haravan có sẵn của khách.
3. Hệ mặc định trong tài liệu này.

Các luật mang tính gu như không dùng nền gradient, không dùng Inter, không có nhãn nhỏ trên tiêu đề là **mặc định**, không phải luật cứng. Bộ nhận diện của khách luôn thắng.

## Chọn đường làm theo loại sản phẩm

| Loại | Đường làm |
| --- | --- |
| App, Hub quản trị, dashboard viết bằng React | Astryx làm thư viện component nếu dự án mới. Dự án cũ đã có thư viện khác thì giữ, chỉ áp dụng luật thị giác và nguyên tắc |
| Landing page, trang giới thiệu dịch vụ, trang sự kiện | Cấu trúc và lời theo `landing-page-design`; có thể thêm một hiệu ứng ThreeUI ở hero |
| Web bán hàng Haravan, theme Liquid, HTML thuần | Không dùng thư viện React. Áp dụng token, thang chữ, trạng thái, danh sách kiểm; khối bán hàng theo `haravan-sales-kit` |
| Thiết kế trong Figma | Luật `figma-designer` đặt trên các skill Figma chính thức |
| Mockup Sao muốn xem và sửa | Dựng trên kiểu artifact Design, áp các luật ở đây |

## Hệ token

**Thang chữ:** chỉ dùng các bậc của Tailwind, không để cỡ lẻ như 19px. Cỡ lệch thì làm tròn xuống bậc gần nhất kèm chiều cao dòng của bậc đó.

**Kiểu chữ có tên:** mọi chữ dùng một kiểu có tên, định nghĩa một lần rồi dùng lại.

| Nhóm | Dùng cho | Ví dụ |
| --- | --- | --- |
| Heading 1 tới 6 | Tiêu đề trang và mục | Heading 1 là 60/60 đậm vừa, dùng cho hero |
| Title 1 tới 5 | Tiêu đề thẻ, mục danh sách, nhãn đầu khối, menu | Title 3 là 16/24 vừa |
| Body 1 tới 6 | Chữ đọc | Body 3 là 16/24 thường |
| Button lg, md, sm, Xsm | Chữ trong nút | Nút chính dùng Button md |
| Caption 1 tới 5 | Thông tin phụ, nhãn nhỏ, thời gian, ghi chú | Caption 5 là 12/16 thường |

**Khoảng cách, chỉ các giá trị:** 0, 2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96 px. Nút chính đệm 8px dọc, 12px ngang.

**Bo góc:** chỉ các giá trị của Tailwind. Hình nằm trong hình với khe hở dưới 32px thì bán kính trong bằng bán kính ngoài trừ khe hở, áp dụng khi kết quả lớn hơn 2.

**Màu hai lớp:**

1. Lớp màu gốc: các dải Primary, Secondary, Accent, Grayscale, Red, Green, Yellow, mỗi dải ít nhất 10 sắc độ từ 00 tới 1000, 500 là màu chuẩn.
2. Lớp màu theo vai: Border, Surface, Action, Text, Icon, Overlay, mỗi vai có biến thể Hover, Click, Disabled, Subtle, Inverted, có chế độ sáng và tối. Mọi giá trị trỏ về lớp gốc.

Giao diện chỉ dùng màu theo vai. Đổi thương hiệu thì chỉ đổi lớp gốc. Một màu nhấn duy nhất, độ bão hòa dưới 80%.

**Tương phản:** chữ thường ít nhất 4,5:1; chữ lớn và thành phần giao diện ít nhất 3:1. Không dùng riêng màu để báo trạng thái, luôn kèm biểu tượng hoặc chữ.

## Nguyên tắc bố cục và phân cấp, từ Astryx

| Nguyên tắc | Nội dung |
| --- | --- |
| Gần là liên quan | Phần tử liên quan đặt gần nhau; khoảng cách tăng dần từ trong nhóm ra giữa các nhóm |
| Khoảng trống trước khung viền | Dùng khoảng cách và căn lề để nhóm trước khi phải thêm khung, thẻ, đường kẻ |
| Nhịp điều khiển | Nút, ô nhập, chọn đặt cạnh nhau phải cùng chiều cao và căn thẳng; kích thước nhìn thấy có thể nhỏ nhưng vùng bấm trên điện thoại ít nhất 44 × 44 |
| Điểm nhấn khan hiếm | Mỗi nhóm hành động chỉ một nút chính; khi thu gọn trên điện thoại, nút chính vẫn nổi bật |
| Phân cấp chữ có mục đích | Hai cấp liền nhau phải phân biệt được; đoạn dài giới hạn độ rộng dòng để dễ đọc |
| Đổi bố cục giữ thứ tự đọc | Khi co màn hình, nội dung có thể xếp chồng nhưng không đảo thứ tự và không cắt mất |
| Trạng thái chờ không làm nhảy bố cục | Khung chờ có hình giống nội dung thật, giữ chỗ trước |

**Trạng thái agent**, dùng cho app có AI: đang suy nghĩ, đang trả lời từng phần, đang chạy công cụ, đang chờ người dùng trả lời, đang đồng bộ. Mỗi trạng thái cần nhìn ra được và khác nhau. Trạng thái cần người dùng trả lời phải nổi hơn các trạng thái chờ thụ động. Câu trả lời đang hiện dần phải trông rõ là chưa xong.

## Trạng thái bắt buộc

- Mọi phần tử bấm được: mặc định, rê chuột, đang nhấn, viền tập trung nhìn thấy được, vô hiệu.
- Ô nhập thêm: lỗi, đã điền.
- Vùng dữ liệu: đang tải dạng khung giống bố cục thật, không dùng vòng xoay; trống thì có màn hướng dẫn bắt đầu; lỗi thì nói rõ cái gì hỏng và làm gì tiếp.
- Không có link chết. Trang hiện tại được đánh dấu trên menu.

## Chuyển động

- Đường cong chuẩn `cubic-bezier(0.22, 1, 0.36, 1)`: 500ms cho đổi bố cục, 300ms cho đổi màu và độ mờ, không dưới 200ms.
- Chỉ animate `transform` và `opacity`.
- Nội dung hiện ra khi cuộn: nhô lên 32px và hiện dần trong 600 tới 800ms, mỗi mục chỉ một lần, dùng IntersectionObserver.
- Tôn trọng `prefers-reduced-motion`: thay chuyển động bằng đổi độ mờ, hoặc hiện ngay.
- Hiện khi rê chuột như tooltip, menu phải có độ trễ ngắn khi vào và có vùng đệm khi ra để không nhấp nháy; bàn phím thì hiện ngay.

## Landing page

**Một ưu đãi, một nhóm khách, một hành động chính.**

1. Hỏi trước, gom một lần: hành động chính, ưu đãi, khách là ai, ba lý do họ chưa mua, khách đến từ kênh nào, bằng chứng có sẵn. Thiếu thì giả định, ghi một dòng, làm tiếp.
2. Cấu trúc: hero gồm tiêu đề nói kết quả cho ai, câu phụ, nút chính, một bằng chứng, hình sản phẩm; rồi vấn đề và giải pháp, 3 tới 5 lợi ích, 3 bước cách hoạt động, bằng chứng, câu hỏi thường gặp 6 tới 12 câu, cam kết giảm rủi ro, nút chính lặp lại.
3. Khách đến từ quảng cáo thì tiêu đề hero nhắc lại đúng lời hứa của quảng cáo. Nối với `he-ads` để tracking.
4. Nút ghi động từ kèm thứ khách nhận được, không dùng "Tìm hiểu thêm".
5. Làm từng mục, chụp màn hình sau mỗi mục, không dựng lại cả trang mỗi lần sửa.
6. Trang chỉ chạy quảng cáo hoặc ưu đãi ngắn hạn đặt `noindex`.

**Không bịa số liệu:** giá, cam kết, số khách, lời chứng thực, logo khách phải lấy từ Sao hoặc nguồn thật. Thiếu thì để chỗ trống đánh dấu như `{{giá}}`.

## Hiệu ứng 3D và WebGL với ThreeUI

- Mỗi trang tối đa một hiệu ứng nặng, thường ở hero.
- Tải chậm: chỉ nạp khi gần vào màn hình; dừng vẽ khi ra khỏi màn hình hoặc tab bị ẩn.
- Luôn có ảnh tĩnh thay thế khi người dùng giảm chuyển động, máy yếu, hoặc trình duyệt không hỗ trợ WebGL.
- Trên điện thoại giảm độ phân giải hoặc dùng ảnh tĩnh.
- Đo trước khi giao: hero không làm chậm điểm hiện nội dung chính của trang, cuộn vẫn mượt trên điện thoại tầm trung.
- Không đặt hiệu ứng nặng trong Hub quản trị và dashboard.

## Điều chỉnh cho tiếng Việt

- **Font phải có đủ dấu tiếng Việt.** Kiểm bằng chuỗi `Tiếng Việt: ặ ẫ ợ ữ ỷ Đ đ` ở mọi độ đậm sẽ dùng. Geist có bộ ký tự tiếng Việt. Font khác phải kiểm trước khi chọn. Be Vietnam Pro là lựa chọn an toàn khi thương hiệu không quy định.
- Chữ tiếng Việt có dấu chồng lên trên và dưới, nên chiều cao dòng cho tiêu đề không được ép quá sát; kiểm chữ hoa có dấu như Ấ, Ỗ không bị cắt.
- Ngày viết dd/mm/yyyy, tiền viết `1.250.000 ₫`, số điện thoại theo định dạng Việt Nam.
- Tên người, thương hiệu, số liệu mẫu là tên và bối cảnh Việt Nam.
- Tránh chữ sáo rỗng như "cách mạng hóa", "đột phá", "tối ưu toàn diện"; nói thẳng sản phẩm làm gì.
- Thông báo hệ thống bình tĩnh, cụ thể: "Đã gửi báo giá cho chị Lan", "Tải lên thất bại. Tệp lớn hơn 20 MB."

## Danh sách kiểm trước khi giao

- [ ] Mọi chữ dùng kiểu có tên, mọi khoảng cách thuộc thang, bo góc lồng nhau đúng công thức
- [ ] Màu chỉ dùng lớp theo vai; chế độ sáng và tối đều chạy
- [ ] Tương phản đạt; trạng thái không chỉ dựa vào màu
- [ ] Đủ trạng thái bấm, nhập, tải, trống, lỗi
- [ ] Kiểm ở 1440px và 390px: không tràn ngang, nút không tràn chữ, hành động chính thấy ngay màn đầu
- [ ] Font hiện đủ dấu tiếng Việt
- [ ] Có link chính sách và điều khoản, trang 404, kiểm form, favicon, tiêu đề và mô tả trang, ảnh chia sẻ, chữ thay thế cho ảnh
- [ ] Không số liệu bịa; chỗ thiếu có đánh dấu
- [ ] Hiệu ứng nặng có ảnh thay thế và dừng khi khuất

## Cài công cụ gốc khi cần

| Công cụ | Cách cài an toàn |
| --- | --- |
| Astryx | Trong thư mục dự án: `npm install --ignore-scripts @astryxdesign/core@0.7.17 @astryxdesign/theme-neutral@0.7.17 @stylexjs/stylex` và `npm install -D --ignore-scripts @astryxdesign/cli@0.7.17`. Không cài toàn máy. Tắt kiểm tra cập nhật bằng biến môi trường `NO_UPDATE_NOTIFIER=1`. Lệnh `astryx init` ghi một khối hướng dẫn vào `AGENTS.md` và `CLAUDE.md` của dự án; xem lại thay đổi trước khi commit. Cách dùng với agent: `astryx build "<trang dùng để làm gì>"` để chọn template, `astryx template <tên> <đường dẫn>` để dựng, `astryx component <Tên>` để đọc thuộc tính. Cần React 19 trở lên |
| ThreeUI | `npm install @designcodeio/threeui@1.2.0`; chép tệp chạy cần thiết từ `node_modules/@designcodeio/threeui/lib-dist/assets/` vào thư mục public. Không dùng MCP hosted của ThreeUI vì cần đăng nhập và phục vụ bản Pro |
| ai-design-skills | Không cần cài, luật đã nằm trong skill `he-thiet-ke-giao-dien`. Khi cần bản gốc cho một dự án Claude Code, chép hai thư mục skill tại commit 456d9e0 vào `.claude/skills/` của dự án, không dùng `npx skills add -g` |

## Kết quả kiểm

| Repo | Kết luận | Ghi chú |
| --- | --- | --- |
| elayadesign/ai-design-skills @ 456d9e0 | Xanh | MIT. 9 tệp: hai SKILL.md, một script kiểm định dạng skill, test. Không có gì tự chạy |
| meta/astryx @ 9b64eeb | Vàng | MIT, của Meta, đang beta bản 0.7.17, cập nhật mỗi ngày. Hai phát hiện nghiêm trọng là lệnh cài nvm và pnpm trong tài liệu đóng góp. Các phát hiện cao nằm trong test và CI. Gói npm có script chạy sau khi cài, đã đọc: chỉ in một dòng nhắc chạy `astryx init`. CLI tự kiểm tra bản mới với registry npm, tắt được. Plugin Claude chỉ có một SKILL.md, không hook |
| MengTo/threeui @ 68802d5 | Xanh | MIT cho mã và ảnh của bản Community; font theo giấy phép SIL; ảnh xem trước tải từ threeui.com không thuộc MIT. Gói npm không có script khi cài, phụ thuộc là Three.js. README có quảng cáo tài trợ và bản Pro trả phí |
