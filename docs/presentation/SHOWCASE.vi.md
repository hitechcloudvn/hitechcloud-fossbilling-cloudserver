<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud Cloud Server cho FOSSBilling"></p>

# Showcase: HiTechCloud Cloud Server cho FOSSBilling

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Loại sản phẩm FOSSBilling giao Cloud Server của HiTechCloud khi kích hoạt đơn.

Tải về: [PowerPoint](hitechcloud-fossbilling-cloudserver-vi.pptx) · [PDF](hitechcloud-fossbilling-cloudserver-vi.pdf)

## Bán máy chủ đám mây ngay trên bảng đang dùng

| Trước đây | Với dự án này |
| --- | --- |
| Khách trả tiền xong vẫn phải chờ nhân viên đặt máy ở cổng khác | Bước kích hoạt tự đặt đơn và trả bằng số dư của bạn |
| Thanh toán lỗi dễ thành đặt trùng đơn | Chạy lại chỉ trả hoá đơn còn mở, không đặt lần hai |
| Khách phải gửi ticket để khởi động lại máy ảo | Nút bật, tắt, khởi động lại ở trang khách FOSSBilling |

## Module FOSSBilling làm được gì

<img src="images/features-vi.png" alt="Đặt đơn khi kích hoạt; Bật tắt máy ảo; Gia hạn; Nhập sản phẩm; Tạm ngưng thật; Huỷ và xoá">

## Từ hoá đơn đã trả đến máy chủ chạy được

<img src="images/flow-vi.png" alt="Kích hoạt đơn → Gửi đơn → Trả bằng số dư → Bàn giao máy chủ">

## Bên trong module FOSSBilling

| Thành phần | Nhiệm vụ |
| --- | --- |
| Service.php | Lớp loại sản phẩm, dựa trên BaseService của lõi |
| Api/Admin.php | Kiểm tra kết nối, nhập sản phẩm, thông tin, thao tác, đổi gói |
| Api/Client.php | Thông tin và thao tác; khách chỉ truy cập được đơn của mình |
| templates/ | Trang Twig cho cài đặt, cấu hình sản phẩm, trang quản trị và trang khách |
| manifest.json | Tên, phiên bản và yêu cầu của extension |

## Cài lên FOSSBilling

1. Giải nén zip phát hành vào modules/
2. Kích hoạt HiTechCloud Cloud Server trong Extensions
3. Đặt OTE sandbox, token, markup rồi bấm Test connection
4. Nhập sản phẩm, soát lại rồi bật những gì bạn bán

```bash
cd /path/to/fossbilling
unzip hitechcloud-fossbilling-cloudserver-vX.Y.Z.zip \
  -d modules/

# Admin > Extensions > activate
#   HiTechCloud Cloud Server
# module settings: OTE sandbox, token, markup
# Test connection, then Import products
```

## Cần kiểm tra trước khi bán

- **Đã thử trên FOSSBilling 0.8.9 với OTE.** Đã chạy nhập, kích hoạt, gia hạn, đổi gói, huỷ, xoá. Riêng nguồn máy ảo mới kiểm bằng giả lập
- **Yêu cầu.** FOSSBilling 0.8.x, PHP 8.3+, tài khoản HiTechCloud có token cá nhân và đủ số dư
- **Đổi gói qua API.** FOSSBilling không có hook nâng cấp: gọi phương thức change_package trong admin API của module
- **OTE chưa mô phỏng máy ảo.** Lệnh tạm ngưng nhận 501 ote_not_simulated và được báo là lỗi; chưa kiểm trên production

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-fossbilling-cloudserver-vi.pdf)
