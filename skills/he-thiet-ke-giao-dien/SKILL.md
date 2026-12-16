---
name: "he-thiet-ke-giao-dien"
description: "Hệ thiết kế giao diện chung cho mọi web và app Sao làm: app, Hub, dashboard, landing page, web Haravan, mockup, Figma. Dùng khi Sao nói thiết kế giao diện, UI, UX, landing page, mockup, màn hình, design system, token, theme, Figma, Astryx, ThreeUI, hiệu ứng 3D, làm đẹp giao diện, review giao diện."
---

# Hệ thiết kế giao diện

> **Thuộc bộ 5 skill lõi.** Khi build app hoặc hệ thống có giao diện, skill này nạp cùng `kien-truc-he-thong-van-hanh`, `build-app-van-hanh`, `do-luong-hanh-vi` (Hubdata) và `bao-mat-stress-test`. Xem `sao-home/docs/dieu-phoi.md`.

Áp dụng cho mọi giao diện, không riêng Haravan. Nguồn: luật thị giác của ai-design-skills, nguyên tắc thiết kế và thư viện của Astryx, hiệu ứng 3D của ThreeUI.

## Thứ tự ưu tiên

1. Yêu cầu rõ của Sao.
2. Bộ nhận diện của thương hiệu: `growthops-deck-design` cho NEC, brand brief của khách, theme Haravan có sẵn.
3. Mặc định trong skill này. Các luật gu như không nền gradient, không nhãn nhỏ trên tiêu đề chỉ là mặc định.

## Chọn đường làm

| Loại | Đường làm |
|---|---|
| App, Hub, dashboard React mới | Astryx làm thư viện component. Dự án cũ có thư viện khác thì giữ |
| Landing page, trang dịch vụ, sự kiện | Cấu trúc landing page bên dưới; tối đa một hiệu ứng ThreeUI ở hero |
| Haravan, Liquid, HTML thuần | Không dùng thư viện React; áp token, trạng thái, danh sách kiểm; khối bán hàng theo `haravan-sales-kit` |
| Figma | Luật token dưới đây đặt trên các skill Figma chính thức; tạo khung Foundations bind vào biến |
| Mockup để Sao xem và sửa | Kiểu artifact Design |

## Token

- **Chữ:** chỉ các bậc cỡ chữ của Tailwind. Mọi chữ dùng kiểu có tên: Heading 1 tới 6, Title 1 tới 5, Body 1 tới 6, Button lg md sm Xsm, Caption 1 tới 5. Định nghĩa một lần, dùng lại. Không chữ nghiêng, không độ đậm 900.
- **Khoảng cách chỉ:** 0, 2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96 px. Nút chính đệm 8 dọc, 12 ngang.
- **Bo góc:** chỉ các giá trị Tailwind. Lồng nhau với khe dưới 32px thì bán kính trong bằng bán kính ngoài trừ khe, khi kết quả lớn hơn 2.
- **Màu hai lớp:** lớp gốc gồm các dải Primary, Secondary, Accent, Grayscale, Red, Green, Yellow, mỗi dải 10 sắc độ trở lên; lớp theo vai gồm Border, Surface, Action, Text, Icon, Overlay, có chế độ sáng và tối, trỏ về lớp gốc. Giao diện chỉ dùng lớp theo vai. Một màu nhấn, bão hòa dưới 80%.
- **Tương phản:** chữ thường 4,5:1, chữ lớn và thành phần giao diện 3:1. Trạng thái không chỉ dựa vào màu.

## Nguyên tắc bố cục

- Gần là liên quan; khoảng cách tăng dần từ trong nhóm ra ngoài. Dùng khoảng trống trước khi thêm khung viền.
- Điều khiển đặt cạnh nhau cùng chiều cao, căn thẳng; vùng bấm trên điện thoại ít nhất 44 × 44.
- Mỗi nhóm hành động một nút chính.
- Co màn hình giữ thứ tự đọc, không cắt mất nội dung. Không mặc định ba thẻ bằng nhau một hàng; cân nhắc lưới lệch hoặc bento.
- Trạng thái chờ không làm nhảy bố cục.
- **App có AI:** thể hiện rõ và khác nhau các trạng thái đang suy nghĩ, đang trả lời dần, đang chạy công cụ, đang chờ người dùng, đang đồng bộ. Chờ người dùng phải nổi nhất.

## Trạng thái bắt buộc

Phần tử bấm được: mặc định, rê chuột, đang nhấn, viền tập trung, vô hiệu. Ô nhập thêm lỗi và đã điền. Vùng dữ liệu: tải bằng khung giống bố cục thật, trống có hướng dẫn bắt đầu, lỗi nói rõ hỏng gì và làm gì tiếp. Không link chết.

## Chuyển động

Đường cong `cubic-bezier(0.22, 1, 0.36, 1)`: 500ms đổi bố cục, 300ms đổi màu và độ mờ, không dưới 200ms. Chỉ animate `transform` và `opacity`. Hiện khi cuộn bằng IntersectionObserver, mỗi mục một lần. Tôn trọng `prefers-reduced-motion`.

## Landing page

Một ưu đãi, một nhóm khách, một hành động chính. Hỏi gom một lần: hành động chính, ưu đãi, khách, ba lý do chưa mua, kênh khách đến, bằng chứng có sẵn. Cấu trúc: hero gồm tiêu đề kết quả cho ai, câu phụ, nút chính, một bằng chứng, hình sản phẩm; vấn đề và giải pháp; 3 tới 5 lợi ích; 3 bước; bằng chứng; 6 tới 12 câu hỏi thường gặp; cam kết giảm rủi ro; nút chính lặp lại. Khách từ quảng cáo thì hero nhắc đúng lời hứa của quảng cáo, nối `he-ads`. Làm từng mục, chụp màn hình sau mỗi mục. Không bịa giá, số khách, lời chứng thực, logo; thiếu thì để `{{giá}}`.

## Hiệu ứng 3D với ThreeUI

Mỗi trang tối đa một hiệu ứng nặng. Nạp khi gần vào màn hình, dừng khi khuất hoặc tab ẩn, có ảnh tĩnh thay thế khi giảm chuyển động hoặc máy yếu, điện thoại dùng bản nhẹ. Không dùng trong Hub và dashboard. Không dùng MCP hosted của ThreeUI.

## Tiếng Việt

- Font phải đủ dấu: kiểm chuỗi `Tiếng Việt: ặ ẫ ợ ữ ỷ Đ đ` ở mọi độ đậm dùng. Geist có bộ tiếng Việt; Be Vietnam Pro là lựa chọn an toàn khi thương hiệu không quy định; font khác kiểm trước.
- Chiều cao dòng tiêu đề không ép sát; chữ hoa có dấu không bị cắt.
- Ngày dd/mm/yyyy, tiền `1.250.000 ₫`, tên người và số liệu mẫu theo bối cảnh Việt Nam.
- Bỏ chữ sáo rỗng như cách mạng hóa, đột phá. Thông báo bình tĩnh, cụ thể.

## Kiểm trước khi giao

Kiểu chữ có tên, khoảng cách đúng thang, bo góc lồng nhau đúng; chỉ màu theo vai, sáng và tối chạy; tương phản đạt; đủ trạng thái; kiểm 1440px và 390px không tràn, hành động chính thấy ngay; font đủ dấu; có chính sách, 404, kiểm form, favicon, mô tả trang, ảnh chia sẻ, chữ thay thế ảnh; không số liệu bịa; hiệu ứng nặng có ảnh thay thế. Chụp màn hình và tự soát trước khi báo xong.

## Cài công cụ gốc

- **Astryx:** cài trong dự án, không cài toàn máy: `npm install --ignore-scripts @astryxdesign/core@0.7.17 @astryxdesign/theme-neutral@0.7.17 @stylexjs/stylex` và `npm install -D --ignore-scripts @astryxdesign/cli@0.7.17`. Đặt `NO_UPDATE_NOTIFIER=1`. `astryx init` ghi vào `AGENTS.md` và `CLAUDE.md`, xem lại trước khi commit. Dùng: `astryx build "<mục đích trang>"`, `astryx template <tên> <đường dẫn>`, `astryx component <Tên>`. Cần React 19.
- **ThreeUI:** `npm install @designcodeio/threeui@1.2.0`, chép tệp chạy từ `lib-dist/assets/` vào public.
- Bản mới hơn phiên bản ghim là mã chưa kiểm: chạy `kiem-tra-repo` trước khi nâng.

## Kho kiến thức

Đọc `kien-thuc/01-he-thiet-ke-giao-dien.md` trong repo `nguyensaovecom/skill-nghien-cuu-ads-giao-dien`; không được thì tìm Google Doc "Thiết kế giao diện 01 · Hệ thiết kế giao diện" trong thư mục Thiết kế giao diện trên Drive. Cập nhật kiến thức: theo `sao-home/docs/cap-nhat-skill.md` (sửa trong repo GitHub, không cập nhật thẻ skill trên claude.ai hay Google Doc).