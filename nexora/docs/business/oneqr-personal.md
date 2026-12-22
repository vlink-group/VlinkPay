---
id: oneqr.personal
title: One QR cho cá nhân theo vai trò đang chọn
group: oneqr
type: business
status: review
audience: [product, dev, qc, support]
owner: null
last_updated: 2026-12-22
code_verified: 2026-12-22
related: []
tickets: [2420]
---

## One QR cho cá nhân theo vai trò đang chọn

**Trạng thái:** PO đã duyệt định hướng mở One QR và quảng cáo cho cá nhân. Tài liệu mô tả yêu cầu triển khai theo hai giai đoạn. Thiết kế chi tiết đang được rà soát.

**Bản chia sẻ:** [Tài liệu trên GitHub](https://github.com/vlink-group/VlinkPay/blob/docs/1599-oneqr-earnings-points/nexora/docs/business/oneqr-personal.md)

**Ticket:** [#2420 — Mở One QR và quảng cáo kiếm tiền cho Personal](https://github.com/vlink-group/vlink-nexora/issues/2420)

### Tóm tắt nhanh

**One QR đi theo vai trò đang chọn** trong menu **Chuyển vai trò**. Cùng một tài khoản có thể quản lý hai mã riêng.

| Vai trò đang chọn | Khi mở One QR |
|---|---|
| Hộ kinh doanh | Người dùng quản lý One QR Business của hộ kinh doanh. |
| Cá nhân | Người dùng quản lý One QR Personal của mình, kể cả khi sở hữu doanh nghiệp hoặc chưa liên kết tiệm. |
| Khách hàng | Người dùng tiếp tục sử dụng ứng dụng khách như hiện tại. |

**Giai đoạn 1 tập trung vào One QR cho cá nhân.** Người dùng cấu hình, lưu và chia sẻ mã mà không cần bật quảng cáo. Sang giai đoạn 2, cá nhân có thể bật quảng cáo.

### Tổng quan

One QR Personal giúp người dùng chia sẻ thông tin và liên kết cá nhân mà vẫn quản lý riêng trang của hộ kinh doanh. Khi đổi vai trò, người dùng có thể quay lại từng mã và tiếp tục với nội dung đã lưu.

| Thứ tự triển khai | Phạm vi | Thứ tự mục con trên giao diện tiếng Anh của Cá nhân |
|---|---|---|
| 1. One QR cho cá nhân | Người dùng quản lý và chia sẻ mã cá nhân. Các công cụ nhận tip, nhận thanh toán và giới thiệu dùng lại chức năng hiện có. | One QR → Tip QR → Payment QR → Referral Link |
| 2. Cá nhân bật quảng cáo | Người dùng chủ động tham gia quảng cáo theo C12. Hệ thống ghi nhận kết quả theo A2. | One QR → Tip QR → Advertising → Payment QR → Referral Link |

Bản mẫu HTML minh họa các mục của cả hai giai đoạn trong vai trò Cá nhân. Phụ lục giải thích giới hạn của bản mẫu và phần cần điều chỉnh trên sản phẩm.

### Khái niệm chính

| Thuật ngữ | Ý nghĩa |
|---|---|
| Vai trò đang chọn | Mục có dấu chọn trong menu Chuyển vai trò. Vai trò Cá nhân tương ứng với Personal, Hộ kinh doanh tương ứng với Business. |
| One QR Business | Mã dẫn đến trang công khai của hộ kinh doanh. |
| Personal chưa liên kết tiệm | Người dùng ở vai trò Cá nhân chưa có liên kết tiệm có hiệu lực. |
| Personal đã liên kết tiệm | Người dùng ở vai trò Cá nhân có thể dùng các công cụ làm việc theo quyền được tiệm cấp. |
| One QR cá nhân | Mã dẫn đến trang thông tin và các liên kết của chủ tài khoản. |
| Danh thiếp cá nhân | Nơi quản lý tên hiển thị, giới thiệu và thông tin muốn công khai trên trang QR. |
| Tip QR | Mục dùng lại chức năng QR nhận tip trong My QR hiện có của thợ. |
| Payment QR | Mục quản lý QR nhận thanh toán cá nhân và các phương thức nhận tiền. |
| Referral Link | Mục sử dụng liên kết giới thiệu hiện có của tài khoản. |
| Advertising | Mục tham gia hiển thị nội dung tài trợ và xem kết quả kiếm tiền của chủ QR. |
| Prototype | Bản mô phỏng giao diện và thao tác để duyệt thiết kế, dùng dữ liệu mẫu. |

### Vai trò

| Người dùng | Trách nhiệm |
|---|---|
| Người dùng ở vai trò Cá nhân | Quản lý nội dung, chọn thông tin công khai và chia sẻ mã cá nhân. Giai đoạn 2 bổ sung quyền bật quảng cáo. |
| Người dùng ở vai trò Hộ kinh doanh | Quản lý mã của hộ kinh doanh theo quyền hiện có. |
| Người dùng ở vai trò Khách hàng | Tiếp tục dùng ứng dụng khách. Luồng quản lý mã cá nhân và mã doanh nghiệp thuộc hai vai trò trên. |
| Người quét mã | Xem trang cá nhân, chọn liên kết hoặc chia sẻ lại thông tin liên hệ. |
| PO | Duyệt thiết kế, câu chữ và các điểm còn mở trong phụ lục. |
| Người thiết kế và đội phát triển | Dùng prototype để đối chiếu giao diện và xác định phần cần dùng lại hoặc mở rộng. |

#### Nhóm One QR trên thanh bên

#### Cấu trúc và màn hình đích

Trong vai trò Cá nhân, menu và tiêu đề màn hình dùng cùng nhãn theo ngôn ngữ giao diện. Giai đoạn 1 hiển thị bốn mục. Giai đoạn 2 thêm Advertising sau Tip QR. Cấu trúc đầy đủ dưới đây cũng là cấu trúc trong bản mẫu.

```text
One QR
  One QR
  Tip QR
  Advertising
  Payment QR
  Referral Link
```

| Nhãn tiếng Anh | Nhãn tiếng Việt | Màn hình đích | Chưa liên kết tiệm | Đã liên kết tiệm |
|---|---|---|---|---|
| One QR | One QR | Quản lý trang One QR cá nhân | Sử dụng được | Cùng chức năng cá nhân |
| Tip QR | Mã nhận Tip | QR nhận tip dùng lại từ My QR của thợ | Hiển thị tình trạng và hướng dẫn theo B7 | Hiển thị QR theo tiệm và quyền hợp lệ |
| Advertising | Quảng cáo | Giai đoạn 2. Kích hoạt và xem kết quả quảng cáo kiếm tiền | Sử dụng được | Cùng chức năng cá nhân |
| Payment QR | QR Thanh toán | QR nhận thanh toán và cấu hình phương thức nhận tiền | Màn hình mở được và hướng dẫn bổ sung khi thiếu cấu hình. | Dùng thông tin nhận tiền của chính cá nhân |
| Referral Link | Link giới thiệu | Liên kết giới thiệu và công cụ chia sẻ | Sử dụng được khi đã có liên kết hợp lệ | Dùng liên kết thuộc tài khoản |

#### Hai trạng thái liên kết tiệm trên thanh bên

| Vị trí | Personal chưa liên kết tiệm | Personal đã liên kết tiệm |
|---|---|---|
| Đầu menu | Dashboard, Community | Dashboard, Community |
| Nhóm bổ sung | One QR theo giai đoạn triển khai | One QR theo cùng thứ tự |
| Công cụ làm việc | Hiển thị theo quyền hiện có | My Workspace gồm My Salons, My Earnings, My Reviews, Report; tiếp theo là My Tickets, My Calendar, Tips, Transactions |
| Cuối menu | Profile, Sign Out | Profile, Sign Out |

Nhóm mới được đặt sau Community. Vị trí các menu ngoài One QR là bố cục để review, không mở rộng quyền quản lý tiệm. Cách chuyển các lối vào cũ thực hiện theo B8; cách đánh dấu và thu gọn menu thực hiện theo B9.

#### Thiết kế One QR cá nhân

#### Bố cục giữ từ One QR Business

Màn hình **One QR** giữ bố cục quản lý hiện có và thay nội dung cho phù hợp với cá nhân.

| Khu vực | Nội dung và thao tác |
|---|---|
| Hoạt động hôm nay | Lượt quét QR, lượt bấm liên kết và lượt lưu liên hệ. Prototype ghi rõ dữ liệu minh hoạ. |
| Thẻ QR cá nhân | Tên One QR, mã QR, đường dẫn; các nút Xem QR, Sao chép URL và Xem bản in. |
| Nội dung hiển thị | Danh sách nội dung với biểu tượng, tên, URL, bật hoặc tắt, đổi thứ tự và xoá; có ô thêm liên kết, Thêm nội dung và Khôi phục mẫu. |
| Cấu hình | Tên One QR, Lời chào và nút Lưu thay đổi. |
| Xem trước | Trang cá nhân trên điện thoại, cập nhật theo nội dung đang chỉnh. |
| Thông tin dùng chung | Danh thiếp cá nhân được dùng cho trang QR, vCard, thẻ trong ví điện thoại và thông tin liên hệ. |
| Hiệu quả One QR | Lượt quét, lượt bấm và lượt lưu liên hệ trong 30 ngày; phân bố lượt bấm theo nội dung. |
| Liên hệ nhận được | Danh sách người chủ động gửi thông tin qua trang QR; có trạng thái trống. |

Ba cột chỉnh sửa gồm **Nội dung hiển thị – Cấu hình – Xem trước**. Trên màn hình nhỏ, các phần xếp lại để đọc và thao tác được.

#### Thành phần chỉ dành cho giao diện Business

- Bỏ bước chọn ngành và liên kết **Change industry**.
- Bỏ toàn bộ tab **Customer, Staff, Owner** ở phần chỉnh sửa và bản xem trước.
- Bỏ trường **Identity** và các lựa chọn đi kèm.
- Bỏ nội dung mặc định dành cho tiệm: giờ mở cửa, địa chỉ tiệm, Station, danh sách nhân viên, dịch vụ, đánh giá tiệm và luồng sau khi làm dịch vụ.

Thông tin tiệm đã liên kết có thể xuất hiện trong phần giới thiệu của thợ; đây không phải một trang cấu hình Business khác.

#### Thông tin cá nhân và câu chữ

| Nội dung | Cách dùng trong thiết kế |
|---|---|
| Tiêu đề trang quản lý | “One QR”. |
| Mô tả | “Một mã QR để chia sẻ thông tin và các liên kết của bạn.” |
| Tên One QR | Tên để chủ tài khoản nhận biết QR, ví dụ “NGUYỄN MINH AN — One QR”. |
| Tên hiển thị | Tên cá nhân từ hồ sơ; chủ tài khoản có thể chỉnh trong Danh thiếp cá nhân. |
| Ảnh đại diện | Dùng ảnh hồ sơ hoặc ảnh mặc định khi chưa có ảnh. |
| Lời chào | Nội dung ngắn do cá nhân tự viết, ví dụ “Xin chào, mình là An. Rất vui được kết nối với bạn!”. |
| Giới thiệu | Đoạn “Đôi nét về tôi”; bỏ phần này trên trang công khai nếu để trống. |
| Danh sách nội dung | Dùng tiêu đề “Các liên kết của tôi”; từng nội dung có tên và URL. |
| Email và số điện thoại | Tuỳ chọn; có lựa chọn công khai riêng trong Danh thiếp cá nhân, theo C11. |
| Thông tin không có dữ liệu | Bỏ thành phần tương ứng trên trang công khai; màn hình quản lý hướng dẫn bổ sung khi cần. |

Prototype dùng nhãn tiếng Anh cho menu One QR và tiêu đề các màn hình tương ứng. Nội dung minh họa dùng tiếng Việt để review.

#### Hai mẫu nội dung

Các liên kết dưới đây là nội dung mẫu để review, người dùng có thể chỉnh hoặc bỏ theo C10.

| Thành phần | Personal chưa liên kết tiệm | Thợ đã liên kết tiệm |
|---|---|---|
| Giới thiệu | Giới thiệu bản thân và các kênh cá nhân | Giới thiệu bản thân, có thể kèm tên tiệm đang làm việc |
| Liên kết mẫu | Hồ sơ cá nhân, Instagram của tôi, Gửi thanh toán, Tham gia cùng tôi | Gửi tip cho tôi, Đặt lịch với tôi tại tiệm, Instagram của tôi, Gửi thanh toán |
| Liên kết đặt lịch | Chủ tài khoản có thể tự thêm URL hợp lệ | Dùng liên kết đặt lịch tại tiệm đã có; không tạo chức năng đặt lịch riêng cho thợ trong phạm vi này |
| Nội dung nhận tip | Áp dụng B7 | Dùng lại QR nhận tip của cá nhân theo tiệm hợp lệ |

#### Trang công khai và bản xem trước

| Thành phần | Nội dung |
|---|---|
| Đầu trang | Ảnh đại diện, tên hiển thị và lời chào. |
| Thao tác liên hệ | Lưu liên hệ, Thêm vào ví, Gửi liên hệ và Chia sẻ; nút gọi hoặc nhắn tin chỉ có khi đủ thông tin công khai. |
| Các liên kết | Chỉ hiển thị nội dung đang bật và đủ dữ liệu theo C10. |
| Giới thiệu | Đoạn giới thiệu của cá nhân; thông tin tiệm theo mẫu đã liên kết nếu được sử dụng. |
| Nội dung tài trợ ở giai đoạn 2 | Có nhãn rõ ràng và áp dụng C12. |
| Cuối trang | Lối thêm trang cá nhân vào màn hình chính. |

Trang công khai ưu tiên hiển thị trên điện thoại. Thông tin riêng và thông tin được phép chia sẻ thực hiện theo C11.

#### Quảng cáo và các công cụ dùng lại

| Màn hình | Phạm vi |
|---|---|
| Advertising | Giải thích tham gia kiếm tiền, lựa chọn đồng ý, nút kích hoạt, trạng thái và khu vực kết quả và thu nhập. |
| Tip QR | Dùng lại My QR nhận tip của thợ; có hướng dẫn khi chưa đủ điều kiện theo B7. |
| Payment QR | QR nhận tiền của cá nhân và danh sách phương thức nhận tiền trong cùng màn hình. |
| Referral Link | Liên kết giới thiệu của tài khoản, thao tác sao chép và thêm liên kết này vào One QR. |

### Luồng nghiệp vụ

#### Luồng 1. Chuyển vai trò và mở One QR

Người dùng bắt đầu từ menu **Chuyển vai trò**. Sau khi chọn vai trò, người dùng mở One QR từ thanh bên của vai trò đó.

- Là người quản lý cả hai mã, tôi muốn chia sẻ đúng đường dẫn cho từng đối tượng.
- Là cá nhân, tôi muốn giữ nội dung đã lưu khi chuyển sang Hộ kinh doanh rồi quay lại.
- Là cá nhân chưa liên kết tiệm, tôi muốn dùng được One QR ngay cả khi chưa có Tip QR.

| Bước | Người thực hiện | Thao tác | Phản hồi của hệ thống |
|---|---|---|---|
| 1 | Chủ tài khoản | Chọn Cá nhân và mở One QR | Hệ thống mở mã cá nhân theo A1. Các mục khác hiển thị theo B6–B9. |
| 2 | Chủ tài khoản | Lưu lời chào và sao chép đường dẫn | Hệ thống lưu nội dung cho mã cá nhân theo A1b. |
| 3 | Chủ tài khoản | Chọn Hộ kinh doanh rồi mở One QR | Hệ thống hiển thị mã và nội dung của hộ kinh doanh. |
| 4 | Chủ tài khoản | Chọn lại Cá nhân rồi mở One QR | Hệ thống hiển thị lại mã, đường dẫn và lời chào đã lưu ở bước 2. |

```mermaid
flowchart TD
    A([Mở Chuyển vai trò]) --> B{Chọn vai trò nào?}
    B -- Cá nhân --> C[Mở One QR Personal]
    B -- Hộ kinh doanh --> D[Mở One QR Business]
    B -- Khách hàng --> E([Mở ứng dụng khách])
    C --> F{Tải được mã tương ứng?}
    D --> F
    F -- Có --> G([Quản lý đúng mã])
    F -- Chưa --> H([Thông báo và thử lại])
```

#### Luồng 2. Cấu hình và chia sẻ One QR

**Người thực hiện:** Người dùng ở vai trò Cá nhân.

**Bắt đầu:** Người dùng chọn One QR → One QR.

**Kết quả:** Người dùng lưu nội dung và xem mã hoặc đường dẫn để chia sẻ.

**Nhu cầu người dùng:**

- Là cá nhân, tôi muốn sửa danh thiếp và các liên kết để người quét mã thấy đúng nội dung tôi muốn chia sẻ.
- Là cá nhân, tôi muốn được chỉ rõ thông tin chưa hợp lệ để sửa trước khi lưu.

| Bước | Ai | Hành động | Phản hồi hệ thống |
|---|---|---|---|
| 1 | Chủ tài khoản | Sửa Danh thiếp cá nhân, tên One QR và lời chào | Hệ thống cập nhật bản xem trước. |
| 2 | Chủ tài khoản | Thêm, sửa, bật hoặc tắt, đổi biểu tượng, đổi thứ tự hoặc xoá nội dung | Hệ thống phản ánh thay đổi theo C10. |
| 3 | Chủ tài khoản | Chọn Lưu thay đổi | Hệ thống kiểm tra tên và URL; báo lỗi hoặc xác nhận lưu. |
| 4 | Chủ tài khoản | Chọn Xem QR, Sao chép URL hoặc Xem bản in | Prototype cung cấp phản hồi tương ứng; giới hạn theo D14. |

```mermaid
flowchart TD
    A([Mở One QR cá nhân]) --> B[Sửa danh thiếp và nội dung]
    B --> C[Xem trước và lưu]
    C --> D{Thông tin hợp lệ?}
    D -- Không --> E[Chỉ rõ chỗ cần sửa]
    E --> B
    D -- Có --> F[Xem mã hoặc chép link]
    F --> G([Sẵn sàng chia sẻ])
```

#### Luồng 3. Kích hoạt quảng cáo kiếm tiền ở giai đoạn 2

**Người thực hiện:** Người dùng ở vai trò Cá nhân.

**Bắt đầu:** Người dùng mở Advertising trong nhóm One QR.

**Kết quả:** Hệ thống thể hiện lựa chọn tham gia và trạng thái đã kích hoạt.

**Nhu cầu người dùng:**

- Là cá nhân, tôi muốn hiểu việc tham gia trước khi đồng ý hiển thị quảng cáo.
- Là cá nhân chưa muốn tham gia, tôi muốn quay lại quản lý QR mà không bị buộc kích hoạt.

| Bước | Ai | Hành động | Phản hồi hệ thống |
|---|---|---|---|
| 1 | Chủ tài khoản | Mở Advertising và đọc nội dung tham gia | Hệ thống mở thẳng phần giải thích và điều khoản theo C12. |
| 2 | Chủ tài khoản | Chọn đồng ý và kích hoạt, hoặc quay lại | Hệ thống giữ trạng thái chưa kích hoạt hoặc chuyển sang đã kích hoạt. |
| 3 | Chủ tài khoản | Xem kết quả và bản xem trước | Hệ thống trình bày nội dung tài trợ, dữ liệu và trạng thái trống theo C12–C13. |

```mermaid
flowchart TD
    A([Mở phần Quảng cáo]) --> B[Đọc nội dung tham gia]
    B --> C{Đồng ý kích hoạt?}
    C -- Chưa --> D([Quay lại quản lý QR])
    C -- Có --> E[Hiển thị đã kích hoạt]
    E --> F([Xem nội dung và kết quả])
```

#### Luồng 4. Người quét mã mở trang cá nhân

**Người thực hiện:** Người quét QR hoặc mở đường dẫn.

**Bắt đầu:** Người dùng truy cập One QR của cá nhân.

**Kết quả:** Người dùng xem thông tin công khai và chọn nội dung cần mở.

**Nhu cầu người dùng:**

- Là người quét mã, tôi muốn nhận biết cá nhân sở hữu QR và chọn đúng liên kết cần dùng.
- Là người quét mã, tôi muốn phân biệt nội dung tài trợ với liên kết cá nhân.

| Bước | Ai | Hành động | Phản hồi hệ thống |
|---|---|---|---|
| 1 | Người quét mã | Quét QR hoặc mở đường dẫn | Hệ thống hiển thị trang cá nhân theo A1b và C10–C11. |
| 2 | Người quét mã | Chọn liên kết, thao tác liên hệ hoặc nội dung tài trợ | Prototype thể hiện đích đến hoặc phản hồi mẫu theo D14. |
| 3 | Người quét mã | Chủ động gửi thông tin liên hệ | Prototype thêm liên hệ mẫu vào phần Liên hệ nhận được của chủ QR. |

```mermaid
flowchart TD
    A([Quét mã hoặc mở link]) --> B[Xem trang cá nhân]
    B --> C{Chọn nội dung nào?}
    C -- Liên kết hoặc tài trợ --> D[Mở nội dung tương ứng]
    C -- Thông tin liên hệ --> E[Chọn thao tác liên hệ]
    E --> F{Chủ động gửi liên hệ?}
    F -- Có --> G[Hiển thị trong liên hệ nhận được]
    F -- Không --> H[Hiển thị phản hồi tương ứng]
    D --> I([Hoàn tất])
    G --> I
    H --> I
```

#### Luồng 5. Cập nhật khi thay đổi liên kết tiệm

**Người thực hiện:** Hệ thống và người dùng ở vai trò Cá nhân.

**Bắt đầu:** Máy chủ xác nhận thay đổi liên kết tiệm theo luồng hiện có.

**Kết quả:** Menu làm việc và Tip QR cập nhật; dữ liệu cá nhân được giữ theo B5.

**Nhu cầu người dùng:**

- Là cá nhân đã liên kết tiệm, tôi muốn thấy chức năng làm việc đúng quyền của mình.
- Là cá nhân rời tiệm, tôi muốn tiếp tục sử dụng One QR của mình.

| Bước | Ai | Hành động | Phản hồi hệ thống |
|---|---|---|---|
| 1 | Hệ thống | Đọc lại liên kết và quyền có hiệu lực | Hệ thống cập nhật menu làm việc và trạng thái Tip QR theo B6–B7. |
| 2 | Hệ thống | Kiểm tra màn hình theo tiệm đang mở | Hệ thống đưa người dùng về vị trí hợp lệ nếu đã mất quyền và thông báo rõ. |
| 3 | Chủ tài khoản | Tiếp tục dùng nhóm One QR | Hệ thống giữ dữ liệu cá nhân theo B5. |

```mermaid
flowchart TD
    A([Liên kết tiệm thay đổi]) --> B[Đọc lại quyền có hiệu lực]
    B --> C[Cập nhật menu và Tip QR]
    C --> D{Trang đang mở còn quyền?}
    D -- Không --> E[Chuyển về vị trí hợp lệ]
    D -- Có --> F[Giữ màn hình đang mở]
    E --> G([Tiếp tục dùng One QR])
    F --> G
```

### Cấu hình hệ thống

- Là người thiết kế, tôi muốn dùng cùng một bố cục One QR cho hai trạng thái Personal để review phần khác nhau theo tiệm.
- Là đội phát triển, tôi muốn dùng lại các màn hình trong B8 để giữ một nguồn dữ liệu cho mỗi công cụ.
- Là PO, tôi muốn xem các điểm còn mở trong một danh sách ở phụ lục để duyệt thiết kế.

### Vòng đời

Việc đổi vai trò chỉ thay đổi mã đang quản lý. Trạng thái liên kết tiệm do máy chủ xác nhận. Trạng thái quảng cáo áp dụng từ giai đoạn 2.

| Đối tượng | Trạng thái hiện tại | Sự kiện | Trạng thái sau |
|---|---|---|---|
| Liên kết tiệm | Chưa liên kết | Máy chủ xác nhận có liên kết hợp lệ | Đã liên kết |
| Liên kết tiệm | Đã liên kết | Máy chủ xác nhận không còn tiệm hợp lệ | Chưa liên kết |
| Quảng cáo | Chưa kích hoạt | Người dùng chưa đồng ý hoặc quay lại | Chưa kích hoạt |
| Quảng cáo | Chưa kích hoạt | Người dùng đồng ý và kích hoạt | Đã kích hoạt |

```mermaid
stateDiagram-v2
    state "Chưa liên kết tiệm" as ChuaLienKet
    state "Đã liên kết tiệm" as DaLienKet
    [*] --> ChuaLienKet : Mở mẫu chưa liên kết
    ChuaLienKet --> DaLienKet : Máy chủ xác nhận liên kết
    DaLienKet --> ChuaLienKet : Không còn liên kết hợp lệ
```

```mermaid
stateDiagram-v2
    state "Chưa kích hoạt" as ChuaBat
    state "Đã kích hoạt" as DaBat
    [*] --> ChuaBat : Mở phần quảng cáo
    ChuaBat --> ChuaBat : Chưa đồng ý hoặc quay lại
    ChuaBat --> DaBat : Đồng ý và kích hoạt
```

### Quy tắc nghiệp vụ

#### A. Phạm vi One QR Personal

- **A1. Chọn mã theo vai trò.** Hệ thống mở One QR Personal khi người dùng chọn Cá nhân và One QR Business khi người dùng chọn Hộ kinh doanh. Lựa chọn lúc đăng ký chỉ xác định vai trò ban đầu. Việc sở hữu doanh nghiệp hoặc liên kết tiệm không thay thế lựa chọn hiện tại.
- **A1a. Quyền sử dụng độc lập.** Người dùng ở vai trò Cá nhân có thể quản lý mã của mình mà không cần tạo doanh nghiệp, trở thành thợ, liên kết tiệm hoặc tham gia quảng cáo.
- **A1b. Tách dữ liệu của hai mã.** Mỗi mã có đường dẫn, nội dung và cấu hình riêng. Hệ thống chỉ đọc và lưu dữ liệu của mã tương ứng với vai trò đã chọn và quyền của người dùng. Khi chủ tài khoản đổi vai trò, đường dẫn đã chia sẻ vẫn mở đúng trang của mã gốc.
- **A2. Quảng cáo kiếm tiền.** Từ giai đoạn 2, hệ thống ghi nhận kết quả và thu nhập từ One QR Personal cho đúng cá nhân sở hữu mã, kể cả khi người đó đang dùng vai trò Hộ kinh doanh.
- **A3. Bộ lọc ngành:** Personal không áp dụng bộ lọc chặn đối thủ theo ngành. Chính sách kiểm duyệt và phân phối chung vẫn áp dụng; Business tiếp tục xử lý ngành theo phạm vi riêng.
- **A4. Giao diện cá nhân.** Hệ thống hiển thị các thành phần dành cho cá nhân theo phần Thiết kế One QR cá nhân. Tên và thứ tự mục con áp dụng theo từng giai đoạn ở phần Tổng quan.

#### B. Dùng lại chức năng và quyền theo tiệm

- **B5. Dữ liệu cá nhân:** Liên kết hoặc rời tiệm không tự tạo One QR mới, đổi mã giới thiệu, xoá phương thức nhận tiền hay gộp thu nhập với tiệm. Quyền xem lịch sử làm việc tiếp tục theo chính sách của dữ liệu đó.
- **B6. Kiểm tra quyền:** Chức năng làm việc và QR theo tiệm chỉ sử dụng khi máy chủ xác nhận có quyền hợp lệ. Liên kết đang chờ hoặc lỗi tải quyền không được coi là đã liên kết.
- **B7. Tip QR:** Mục này luôn xuất hiện trong nhóm. Khi chưa có QR hợp lệ, màn hình nêu rõ tình trạng và hướng dẫn liên kết hoặc chờ xác nhận; có nhiều tiệm thì chọn trong các tiệm được phép. Hệ thống không dùng QR của người hoặc tiệm khác để thay thế.
- **B8. Một nơi quản lý:** Tip QR dùng lại My QR của thợ. Payment QR dùng lại QR thanh toán và cấu hình phương thức nhận tiền. Referral Link dùng lại liên kết giới thiệu. Chuyển các lối vào này sang nhóm mới và bỏ mục sidebar trùng, gồm My QR và Payout Methods cũ. Hệ thống giữ hoặc chuyển hướng đường dẫn cũ đến màn hình tương ứng.
- **B9. Điều hướng:** Nhóm cha cho mở hoặc thu gọn; mục đang chọn được đánh dấu rõ. Menu trên máy tính và điện thoại dùng cùng cấu trúc và quyền.

#### C. Nội dung, thông tin công khai và quảng cáo

- **C10. Nội dung hiển thị:** Chủ tài khoản được thêm, sửa, xoá, đổi thứ tự và bật hoặc tắt liên kết. Nội dung muốn hiển thị cần có tên và URL hợp lệ. Chức năng thanh toán hoặc nhận tip trên trang chỉ xuất hiện khi có cấu hình phù hợp; mã QR giữ nguyên khi sửa nội dung.
- **C11. Công khai dữ liệu:** Trang QR chỉ đưa ra thông tin chủ tài khoản chọn chia sẻ. Email đăng nhập, số điện thoại và địa chỉ riêng không được tự công khai. Thu nhập, lịch sử giao dịch, hồ sơ xác minh và thông tin nhận tiền chi tiết thuộc khu vực riêng; trang nhận thanh toán chỉ hiển thị dữ liệu cần thiết theo cấu hình nhận tiền.
- **C12. Kích hoạt quảng cáo:** Người dùng ở vai trò Cá nhân không cần chọn ngành chính hoặc ngành phụ để bật quảng cáo. Người dùng đọc điều khoản và chủ động chọn đồng ý. Ô đồng ý ban đầu để trống và nút kích hoạt chỉ dùng được sau khi người dùng đồng ý. Nội dung quảng cáo mang nhãn tài trợ. Khi chưa có quảng cáo phù hợp, trang vẫn dùng được và ẩn vị trí quảng cáo.
- **C13. Kết quả hoạt động:** Chỉ chủ tài khoản xem khu vực kết quả và thu nhập. Prototype dùng dữ liệu minh hoạ hoặc trạng thái chưa có dữ liệu; không trình bày số mẫu như số dư thật.

#### D. Giới hạn prototype

- **D14. Mô phỏng thao tác:** Prototype dùng dữ liệu mẫu và phản hồi trong bản xem trước; không thực hiện thanh toán, gửi tip, thay đổi số dư, liên kết tiệm hoặc tạo chiến dịch thật.
- **D15. Ghi nhận thu nhập:** Quét QR, mở trang hoặc bấm nội dung không tự chứng minh đã được trả tiền. Cơ chế điểm, điều kiện hợp lệ và rút tiền được tham chiếu ở tài liệu liên quan; tài liệu này không đặt mức thưởng hoặc tỷ lệ quy đổi mới.
- **D16. Phạm vi quảng cáo:** Tab Advertising trong mẫu này phục vụ hiển thị quảng cáo để kiếm tiền. Việc tạo chiến dịch quảng cáo trả phí thuộc phạm vi khác.

### Tiêu chí nghiệm thu

#### Giai đoạn 1. One QR cho cá nhân

Dùng cùng một tài khoản có cả hai vai trò để kiểm tra A1 và A1b, sau đó kiểm tra riêng trường hợp chưa liên kết tiệm.

- [ ] Khi chọn Cá nhân, chủ doanh nghiệp mở được mã cá nhân.
- [ ] Khi chọn Hộ kinh doanh, người dùng mở được mã doanh nghiệp.
- [ ] Sau khi đổi vai trò, màn hình không hiển thị mã cũ trong lúc tải mã mới.
- [ ] Khi sửa lời chào cá nhân, lời chào của hộ kinh doanh vẫn giữ nguyên.
- [ ] Khi sửa nội dung doanh nghiệp rồi quay lại Cá nhân, người dùng thấy lại cấu hình cá nhân đã lưu.
- [ ] Người quét mã cá nhân đã chia sẻ vẫn thấy trang cá nhân sau khi chủ mã chuyển sang Hộ kinh doanh.
- [ ] Người quét mã doanh nghiệp vẫn thấy trang doanh nghiệp sau khi chủ mã chuyển sang Cá nhân.
- [ ] Khi chọn Khách hàng, người dùng tiếp tục vào ứng dụng khách như trước.
- [ ] Cá nhân chưa liên kết tiệm có thể lưu và chia sẻ One QR theo A1a.
- [ ] Menu và tab cá nhân hiển thị đúng bốn mục của giai đoạn 1 theo A4.

#### Sidebar và hai trạng thái Personal

- [ ] Cả hai mẫu có nhóm menu theo A1 và A4.
- [ ] Tip QR thể hiện đúng trường hợp chưa có tiệm theo B7.
- [ ] Các lối vào cũ được xử lý theo B8.
- [ ] Mục đang chọn và menu trên điện thoại đáp ứng B9.
- [ ] Thay đổi liên kết tiệm giữ dữ liệu theo B5.

#### Màn hình One QR

- [ ] Bố cục và các thành phần bị loại bỏ đúng A4.
- [ ] Danh thiếp cá nhân chỉnh được thông tin mẫu.
- [ ] Các thao tác quản lý liên kết đáp ứng C10.
- [ ] Bản xem trước cập nhật khi người dùng sửa nội dung.
- [ ] Lưu thay đổi chỉ rõ tên hoặc URL chưa hợp lệ.
- [ ] Xem QR, sao chép URL và xem bản in có phản hồi.
- [ ] Trang công khai xử lý thông tin theo C11.
- [ ] Bản xem trên điện thoại không tràn ngang.

#### Giai đoạn 2. Cá nhân bật quảng cáo

- [ ] Màn Advertising của Personal mở thẳng phần điều khoản theo C12.
- [ ] Yêu cầu kích hoạt của Personal hợp lệ khi đã đồng ý điều khoản và không gửi thông tin ngành, theo C12.
- [ ] Kết quả và thu nhập đáp ứng C13.
- [ ] Nội dung tài trợ được nhận biết rõ.
- [ ] Mọi thao tác trong prototype tuân theo D14–D16.

### Tình huống ngoại lệ

| Tình huống | Phản hồi mong muốn | Người xử lý |
|---|---|---|
| Chưa tải được mã của vai trò mới | Hệ thống báo lỗi và cho thử lại. Hệ thống không hiển thị hoặc cho phép lưu vào mã của vai trò trước. | Hệ thống |
| Phản hồi của vai trò cũ đến sau khi đổi vai trò | Hệ thống giữ đúng nội dung của vai trò mới theo A1b. | Hệ thống |
| Thiếu tên hoặc URL không hợp lệ | Hệ thống chỉ rõ trường cần sửa và giữ nội dung đang nhập. | Chủ tài khoản |
| Chưa thêm liên kết | Trang công khai vẫn hiển thị phần đủ dữ liệu; phần quản lý nhắc thêm nội dung. | Chủ tài khoản |
| Chưa cấu hình nhận thanh toán | Payment QR hướng dẫn bổ sung. Liên kết trên trang công khai áp dụng C10. | Chủ tài khoản |
| Chưa có liên kết giới thiệu | Referral Link thông báo chưa có dữ liệu và cho thử lại. | Hệ thống và chủ tài khoản |
| Đang chờ tiệm xác nhận | Tip QR thể hiện tình trạng chờ theo B6–B7. | Tiệm và chủ tài khoản |
| Không tải được quyền theo tiệm | Hệ thống cho thử lại; việc mở chức năng tuân theo B6. | Hệ thống |
| Chưa đồng ý quảng cáo | Hệ thống giữ trạng thái chưa kích hoạt theo C12. | Chủ tài khoản |
| Đã kích hoạt nhưng chưa có quảng cáo hoặc thu nhập | Trang xử lý theo C12–C13. | Hệ thống |

### Câu hỏi thường gặp

**Tôi đã đăng ký Hộ kinh doanh, tôi có dùng One QR cá nhân được không?**

Có. Bạn mở **Chuyển vai trò**, chọn **Cá nhân** rồi mở One QR. Khi cần quản lý mã của tiệm, bạn chọn lại **Hộ kinh doanh** theo A1.

**One QR và Tip QR có cùng mục đích không?**
One QR mở trang thông tin và liên kết của cá nhân. Tip QR mở chức năng nhận tip đã có; cách dùng lại thực hiện theo B8.

**Cá nhân có cần nhập thông tin dài như doanh nghiệp không?**
Danh thiếp và cấu hình dùng các trường tại phần Thiết kế One QR cá nhân. Các thành phần riêng của Business được loại bỏ theo A4.

**Đã có thể coi đây là thiết kế được PO duyệt toàn bộ chưa?**
PO đã duyệt định hướng mở Personal và quảng cáo kiếm tiền. Thiết kế đang được review; các nội dung còn cần chốt nằm trong phụ lục.

### Tính năng liên quan

- [OneQR — Tham gia, tích luỹ, đổi điểm và rút tiền](https://github.com/vlink-group/VlinkPay/blob/docs/1599-oneqr-earnings-points/nexora/docs/business/business-oneqr-earnings.md) mô tả cơ chế điểm, số dư và rút tiền cho D15. Quy tắc chọn ngành khi bật quảng cáo cho Personal áp dụng theo C12 trong tài liệu này. Bộ lọc ngành áp dụng theo A3.
- **One QR Business:** Nguồn bố cục chỉnh nội dung, cấu hình và xem trước; chưa có tài liệu giao diện riêng đi kèm trong phạm vi gộp này.
- **My QR và phương thức nhận tiền của thợ:** Nguồn chức năng dùng lại theo B8; các màn hình code được dẫn trong phụ lục.

### Phụ lục

#### Những điểm cần duyệt

| Nội dung | Cần chốt | Người quyết định |
|---|---|---|
| Câu chữ và trường cá nhân | Nội dung mặc định, trường bắt buộc, tuỳ chọn ảnh đại diện và cách chọn công khai thông tin liên hệ. | Người dùng và PO |
| Các menu ngoài One QR | Vị trí các công cụ làm việc trong hai mẫu sidebar. | Người dùng và PO |
| Tip QR và Payment QR | Cách hướng dẫn khi chưa liên kết tiệm và bố trí phần QR cùng phương thức nhận tiền. | Người dùng và PO |
| Điều khoản quảng cáo ở giai đoạn 2 | PO cần duyệt nội dung điều khoản, cách ghi nhận đồng ý và cách trình bày kết quả. | PO |
| Các thao tác bổ sung | Có bổ sung tải QR, tạm dừng hoặc mở lại QR và thao tác tắt quảng cáo trong phạm vi tiếp theo hay không. | Người dùng và PO |
| Phạm vi phát hành | Chốt thiết kế sau khi review prototype, trước khi triển khai sản phẩm. | Người dùng và PO |

#### Prototype và cách mở

- Người dùng tải [prototype sidebar và One QR Personal](assets/oneqr-personal/oneqr-personal-prototype.html) rồi mở bằng trình duyệt có kết nối Internet.
- Hai nút mũi tên và danh sách chọn tài khoản chỉ đổi giữa hai trạng thái liên kết tiệm trong vai trò Cá nhân. Bộ chuyển nằm ở đầu bản mẫu trên máy tính và cuối bản mẫu trên thiết bị cảm ứng. Bản mẫu chưa mô phỏng menu Chuyển vai trò trong luồng 1.
- Có thể thử sửa danh thiếp, thêm, sửa, bật, tắt và sắp xếp liên kết, lưu thay đổi, xem QR và kích hoạt quảng cáo.
- Bản mẫu có màn hình phụ cho năm mục menu. Một số thao tác như bản in, ví điện thoại và liên kết đích được thể hiện bằng phần xem trước.
- Các thao tác bổ sung trong danh sách Những điểm cần duyệt chưa phải chức năng đã có trong prototype.

#### Tham chiếu nghiệp vụ và kỹ thuật

| Nguồn | Nội dung đối chiếu |
|---|---|
| [Ticket #2420](https://github.com/vlink-group/vlink-nexora/issues/2420) và [HTML tham khảo trong ticket](https://github.com/vlink-group/vlink-nexora/issues/2420#issuecomment-6463034406) | Yêu cầu mở One QR và quảng cáo kiếm tiền cho Personal, miễn lọc đối thủ theo ngành và dùng lại giao diện Business với các điều chỉnh dành cho cá nhân. |
| [Ticket #1599](https://github.com/vlink-group/vlink-nexora/issues/1599) và [phản hồi về phạm vi triển khai](https://github.com/vlink-group/vlink-nexora/issues/1599#issuecomment-6461158796) | Nguồn đối chiếu về kích hoạt, ngành và phạm vi của đợt triển khai quảng cáo kiếm tiền. |
| Xác nhận của người dùng ngày 21 tháng 12 năm 2026 | Personal không cần chọn ngành khi bật quảng cáo, theo C12. |
| Xác nhận của người dùng ngày 22 tháng 12 năm 2026 | Menu Chuyển vai trò quyết định mã đang quản lý theo A1. Giai đoạn 1 làm One QR cho cá nhân trước, giai đoạn 2 mới triển khai quảng cáo. |
| [Chuyển vai trò trên frontend](https://github.com/vlink-group/vlink-nexora-fe/blob/90be601947ea7eb50ac5ebb5d694b939d1474307/src/data/hooks/useRoleSwitch.ts) và [truy vấn One QR](https://github.com/vlink-group/vlink-nexora-fe/blob/90be601947ea7eb50ac5ebb5d694b939d1474307/src/data/hooks/useMerchantOneQr.ts) | Trên `master`, giao diện đã chuyển được vai trò. Truy vấn cấu hình đang dùng chung khóa bộ nhớ đệm. Khi đổi vai trò, giao diện cần tải đúng mã và tránh dùng lại dữ liệu của vai trò trước. |
| [Chọn chủ sở hữu mã trên backend](https://github.com/vlink-group/vlink-nexora/blob/0d19d6912b8ca9c5e10dbe59be8171887012c3b8/backend/src/Application/Features/Merchant/OneQr/OneQrBusinessResolver.cs#L16-L38) và [lưu vai trò gần nhất](https://github.com/vlink-group/vlink-nexora/blob/0d19d6912b8ca9c5e10dbe59be8171887012c3b8/backend/src/Application/Features/UserProfile/Commands/SetActiveRole/SetActiveRoleCommand.cs) | Trên `master`, hệ thống ưu tiên doanh nghiệp do người dùng sở hữu. Vai trò gần nhất phục vụ điều hướng. Khi triển khai A1b, các thao tác đọc và ghi tại `/api/v1/merchant/oneqr` cần xác định đúng mã và kiểm tra quyền sở hữu. |
| [Kiểm tra ngành trong API bật quảng cáo](https://github.com/vlink-group/vlink-nexora/blob/38282d13e95aeb0340c399d930a9fae32e09ffaa/backend/src/Application/Features/OneQrEarnings/Participation/Shared/OneQrIndustryChoiceValidator.cs#L13-L19) | `POST /api/v1/oneqr-earnings/participation/activate` ở bản tham chiếu bắt buộc `primaryIndustryId`. Khi triển khai C12, API cần chấp nhận tài khoản Personal đã đồng ý điều khoản mà không gửi ngành. Business tiếp tục chọn ngành theo luồng hiện có. |
| Yêu cầu trực tiếp ngày 28 tháng 10 năm 2026, được ghi lại trong tài liệu | Nhóm sidebar, dùng lại My QR, thêm Quảng cáo, giữ bố cục Business và loại bỏ các thành phần tại phần thiết kế. |
| [Sidebar One QR Business trên staging](https://github.com/vlink-group/vlink-nexora-fe/blob/abbca74b7665d301be28ce647b424517ead7f223/src/components/dashboard/layout/ownerNavigation.ts#L182-L192) | Tham chiếu thứ tự các mục tương ứng của Personal. Business mở Referral Link từ trang One QR. Personal có mục Referral Link trong sidebar theo thiết kế ở trên. |
| HTML tham chiếu `html/pages/qr-stations.html` của bộ mẫu Taxiq | Nguồn bố cục thẻ QR, ba cột chỉnh sửa, thông tin dùng chung, hiệu quả và liên hệ nhận được. File tham chiếu hiện chỉ có ở local, chưa được chia sẻ kèm. |
| [Frontend tham chiếu](https://github.com/vlink-group/vlink-nexora-fe/commit/6506048c31d9e82dadd20837e77c6ab111d4d55f) | `origin/staging` ở thời điểm lập bản mẫu. Phần cấu hình và bản xem trước One QR nằm tại `src/components/touchpoints/oneqr/OneQrConfigForm.tsx` và `OneQrPreview.tsx`. |
| Cùng commit frontend | `src/components/staff-dashboard/constants.tsx` và `layout/StaffSidebar.tsx` thể hiện menu hiện có; `views/StaffMyQR.tsx` chứa nhận tip, thanh toán và giới thiệu; `views/StaffPay.tsx` quản lý phương thức nhận tiền. |
| Cùng commit frontend | `src/app/AppRouter.tsx` và `src/app/RequireStaffReady.tsx` thể hiện khu vực Personal đang dùng chung với thợ. Khi mở rộng cần đáp ứng A1 và B6. |
| [Backend tham chiếu](https://github.com/vlink-group/vlink-nexora/commit/9089c1b780b1836ce1e81918565c30cab5de4f6b) | `origin/staging` ở thời điểm lập bản mẫu. `backend/src/Application/Features/Merchant/OneQr/OneQrBusinessResolver.cs` và `backend/src/Domain/Entities/BusinessOneQr.cs` mô tả cách lưu mã của doanh nghiệp ở bản cũ. Quy tắc chọn mã mới áp dụng theo A1. |
| Cùng commit backend | `backend/src/Application/Features/Staff/Commands/SetupStaffProfile/SetupStaffProfileCommandHandler.cs` cho phép có hồ sơ thợ trước khi liên kết tiệm; sự tồn tại của hồ sơ không thay cho quyền làm việc. |
| Glossary VlinkPay | Đã đối chiếu tên nghiệp vụ; các khái niệm riêng của Nexora được giải thích tại phần Khái niệm chính. |

Các tham chiếu trên `master` được đối chiếu ngày 22 tháng 12 năm 2026 bằng cách đọc mã nguồn. Các bản `staging` cũ chỉ dùng để tham khảo bố cục và chức năng đã có. Người đọc cần quyền truy cập GitHub tương ứng.
