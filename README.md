# 🎄 Christmas Tree

Cây thông Giáng Sinh 3D chạy ngay trên trình duyệt, viết bằng HTML, CSS và [three.js](https://threejs.org/). Chỉ có một file `index.html`, không cần cài đặt hay build.

**Demo:** https://Vinvin-29.github.io/christmas-tree/

## Tính năng

- Cây thông xoay chậm, gồm hàng nghìn hạt sáng vàng, đèn đỏ nhấp nháy và các hạt quà nhỏ.
- Dòng chữ **MERRY CHRISTMAS** phát sáng và ngôi sao quay trên đỉnh cây.
- Tuyết 3D rơi quanh cây.
- 7 hộp quà 3D ở gốc cây. Bấm vào hộp nào thì nắp bật ra và hiện một lời chúc Giáng Sinh bằng tiếng Anh.
- Tự co giãn theo màn hình điện thoại và máy tính, tôn trọng chế độ giảm chuyển động của hệ thống.

## Cách chạy

Cách đơn giản nhất: tải repo về và mở `index.html` bằng trình duyệt (cần có kết nối mạng để tải three.js từ CDN).

Hoặc chạy bằng máy chủ cục bộ:

```bash
git clone https://github.com/Vinvin-29/christmas-tree.git
cd christmas-tree
python3 -m http.server 8000
```

Sau đó mở http://localhost:8000.

Trình duyệt cần hỗ trợ WebGL (Chrome, Edge, Firefox, Safari bản mới đều được).

## Tùy chỉnh

Mọi thứ nằm trong `index.html`:

| Muốn đổi | Tìm trong code |
|---|---|
| Số hạt vàng, đỏ, quà và kích thước cây | đối tượng `CFG` |
| Lời chúc trong các hộp quà | mảng `wishes` |
| Màu và kích cỡ hộp quà | mảng `gcol` và `gsz` |
| Dòng chữ trên đỉnh cây | `fillText('MERRY CHRISTMAS', ...)` |
| Số bông tuyết | biến `SN` |

## Công nghệ

- [three.js](https://threejs.org/) r128, tải từ cdnjs.
- HTML, CSS và JavaScript thuần, không cần bước build.

## Đóng góp

Mọi đóng góp đều được chào đón. Xem hướng dẫn trong [CONTRIBUTING.md](CONTRIBUTING.md).

## Giấy phép

Phát hành theo giấy phép [MIT](LICENSE).
