# Hướng dẫn cập nhật website CLB Hoàng Mai Robotics

Website gồm các file HTML tĩnh, sửa bằng bất kỳ trình soạn thảo văn bản nào (ví dụ VS Code).

| Muốn sửa | File | Vị trí |
|---|---|---|
| Hoạt động CLB | `index.html` | Mục `HOẠT ĐỘNG CLB`, có khối mẫu trong chú thích |
| Thư viện ảnh | `index.html` | Mục `THƯ VIỆN ẢNH`, có khối mẫu trong chú thích |
| Nội dung FAnRoC | `fanroc/index.html` | Mỗi mục có tiêu đề chú thích `==========` |
| Poster / ảnh FAnRoC | `fanroc/index.html` | Mục `HÌNH ẢNH` |
| Màu sắc, cỡ chữ | `assets/css/style.css` | Phần `:root` ở đầu file |
| Nguồn ảnh | `SOURCES.md` | Thêm một dòng cho mỗi ảnh |
| Logo, favicon | `assets/img/brand/` | Thay file cùng tên, giữ ảnh vuông |

## Thêm ảnh

1. Thu nhỏ ảnh còn cạnh dài khoảng 1280–1600 px (ảnh tải từ Facebook thường đã đủ nhỏ, dùng luôn được), lưu dạng `.jpg` (chất lượng khoảng 80%).
2. Đặt tên không dấu, không khoảng trắng, ví dụ `2026-11-20-buoi-lap-rap.jpg`.
3. Ảnh CLB để trong `assets/img/clb/`, ảnh FAnRoC để trong `assets/img/fanroc/`.
4. Ghi đúng `width` và `height` của ảnh, viết `alt` mô tả ảnh bằng tiếng Việt.
5. Chỉ đăng ảnh có học sinh nhận diện được khi đã có sự đồng ý của phụ huynh/nhà trường.
6. Khi mục đã có nội dung, xoá khối `<div class="empty-state">` của mục đó.

## Xem thử trên máy

```
cd thư-mục-dự-án
python3 -m http.server 8000
```
Mở http://localhost:8000/ và http://localhost:8000/fanroc/
