# Thêm ảnh cho e-magazine “Nếp gấp của gió”

Trang web đã có sẵn bố cục cho 17 khung ảnh. Ảnh chưa được đưa vào repo; các ô sẽ tạm hiển thị nhãn hướng dẫn cho đến khi bạn thêm ảnh đúng tên.

## Cách thêm ảnh

1. Tải repo về máy hoặc mở repo bằng GitHub Desktop / VS Code.
2. Chép ảnh vào thư mục `assets/images/`.
3. Đổi tên ảnh theo danh sách bên dưới (đuôi file phải đúng là `.jpg`; nếu ảnh của bạn là `.png` hoặc `.webp`, sửa đường dẫn tương ứng trong `index.html`).
4. Commit/push thay đổi lên GitHub. Mở `index.html` trên trình duyệt để xem hoặc bật GitHub Pages để xuất bản.

| Khung | Tên file | Nội dung gợi ý |
|---|---|---|
| 01 | `01-bia.jpg` | Quạt mở, ánh sáng xuyên qua giấy |
| 02 | `02-san-phoi.jpg` | Sân phơi quạt buổi sớm |
| 03 | `03-bot-tre.jpg` | Bó tre hoặc nan tre thô |
| 04 | `04-vot-nan.jpg` | Dao vót nan, phoi tre |
| 05 | `05-nan-soi-sang.jpg` | Nan tre trước ánh sáng |
| 06 | `06-thu-do-deo.jpg` | Nghệ nhân thử độ dẻo của nan |
| 07 | `07-phiet-ho.jpg` | Phết hồ lên giấy |
| 08 | `08-dan-giay.jpg` | Dán giấy lên khung |
| 09 | `09-quat-khep.jpg` | Trạng thái quạt khép (thanh kéo) |
| 10 | `10-quat-mo.jpg` | Trạng thái quạt mở (thanh kéo) |
| 11 | `11-hoa-van.jpg` | Hoa văn trên giấy quạt |
| 12 | `12-phoi-nang.jpg` | Hàng quạt phơi nắng |
| 13 | `13-ban-tay.jpg` | Bàn tay vót nan |
| 14 | `14-vet-xuoc.jpg` | Vết xước/băng quấn — chỉ khi có tư liệu thật |
| 15 | `15-nghe-nhan.jpg` | Chân dung nghệ nhân |
| 16 | `16-soi-quat.jpg` | Soi quạt lên đèn |
| 17 | `17-khep-lai.jpg` | Quạt khép lại, ảnh kết |

**Lưu ý:** Có 17 khung kể chuyện nhưng khung tương tác số 09 cần hai ảnh (quạt khép và quạt mở), nên danh sách gồm 18 file ảnh nếu muốn hiệu ứng kéo chuyển trạng thái. Nếu chỉ có 17 ảnh, có thể dùng tạm một ảnh cho cả hai trạng thái hoặc bỏ một trong hai trạng thái; không cần đổi thứ tự các khung khác.

## Sửa nội dung

Mở `index.html` để thay câu chữ, tên nhóm/tác giả và các câu trích dẫn tạm bằng lời nghệ nhân đã ghi nhận. Chỉ điền tên, số năm làm nghề, chi tiết kỹ thuật hoặc vết thương khi đã xác minh thực tế. Ảnh 14 là tùy chọn biên tập; nếu không có ảnh phù hợp, hãy bỏ cả khung ảnh đó trong `index.html` thay vì dựng hoặc mô phỏng chi tiết.

## Tương tác đã dựng

- Bìa mờ dần khi cuộn.
- Khung nan tre có vùng sáng theo con trỏ/chạm.
- Thanh kéo chuyển giữa ảnh quạt khép và mở.
- Chạm/nhấn vào chân dung để hiện lời nghệ nhân.
- Hiệu ứng xuất hiện khi cuộn và thanh tiến trình đọc.
- Bố cục thích ứng điện thoại; hỗ trợ cài đặt giảm chuyển động.
