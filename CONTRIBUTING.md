# Hướng dẫn đóng góp

Cảm ơn bạn đã quan tâm đến dự án! Dưới đây là cách để đóng góp.

## Báo lỗi hoặc đề xuất ý tưởng

1. Vào tab **Issues** của repo và kiểm tra xem vấn đề đã có người báo chưa.
2. Nếu chưa, tạo issue mới. Với lỗi, hãy ghi rõ trình duyệt, hệ điều hành, thiết bị và các bước để tái hiện. Ảnh chụp màn hình sẽ rất hữu ích.
3. Với ý tưởng mới, hãy mô tả bạn muốn thêm gì và vì sao nó phù hợp với dự án.

## Gửi code (Pull Request)

1. **Fork** repo về tài khoản của bạn.
2. Tạo nhánh mới từ `main`, đặt tên rõ nghĩa:

   ```bash
   git checkout -b feature/ten-tinh-nang
   ```

3. Sửa code trong `index.html`.
4. Kiểm tra thủ công trước khi gửi:
   - Mở trang trên máy tính và trên điện thoại (hoặc thu nhỏ cửa sổ trình duyệt).
   - Bấm thử từng hộp quà, đóng thiệp bằng nút Close, phím Esc và bấm ra ngoài thiệp.
   - Không có lỗi trong Console của trình duyệt.
5. Commit với thông điệp ngắn gọn, nói rõ bạn đã đổi gì:

   ```bash
   git commit -m "Add snow color option"
   ```

6. Đẩy nhánh lên fork của bạn rồi mở **Pull Request** vào nhánh `main`. Mô tả ngắn gọn thay đổi và đính kèm ảnh hoặc ảnh động nếu có thay đổi về giao diện.

## Quy ước code

- Giữ dự án ở dạng một file `index.html`, không thêm công cụ build.
- Dùng thụt lề 2 dấu cách, đặt tên biến rõ nghĩa.
- Chỉ tải thư viện từ CDN đáng tin cậy và ghim đúng phiên bản.
- Giữ trang hoạt động tốt trên điện thoại và tôn trọng `prefers-reduced-motion`.
- Mỗi Pull Request chỉ nên làm một việc.

## Ý tưởng để bắt đầu

- Thêm nhạc nền có nút bật và tắt.
- Thêm nhiều lời chúc hoặc hỗ trợ đổi ngôn ngữ.
- Thêm ánh sáng nhấp nháy theo nhịp cho các hạt.
- Cho phép người dùng nhập lời chúc riêng.

## Giấy phép

Khi gửi đóng góp, bạn đồng ý để code của mình được phát hành theo giấy phép [MIT](LICENSE) của dự án.
