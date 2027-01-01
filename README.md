# Tools HTML

Bộ sưu tập các công cụ HTML nhỏ gọn, được xây dựng với AI để hỗ trợ công việc và cuộc sống hằng ngày. Miễn phí, mã nguồn mở, chạy trực tiếp trên trình duyệt máy tính và điện thoại, không cần cài đặt. Hoan nghênh mọi người đóng góp công cụ, ý tưởng và cùng phát triển kho tiện ích cho cộng đồng.

## Sử dụng

Trang chủ: [Tools HTML](https://spritenguyen.github.io/tools-html/) (sẽ hoạt động sau khi GitHub Pages được bật).

Khi một công cụ được phát hành, nó sẽ xuất hiện trên trang chủ và trong thư mục `tools/`. Anh/chị cũng có thể tải file HTML về để mở trên trình duyệt tương thích.

## Công cụ hiện có

| Công cụ | Phiên bản | Mô tả |
| --- | --- | --- |
| [Image Prompt Builder](tools/image-prompt-builder.html) | **v1.0.0-beta.1** | Ghép prompt tạo ảnh theo brief, preset và 6 profile model; hoạt động tại trình duyệt, không API. |

**Image Prompt Builder — Public Beta:** Nhập ý tưởng, gợi ý preset, chọn model rồi sao chép prompt. Có thể tải file HTML và mở bằng trình duyệt tương thích; công cụ không tự dịch hoặc tạo ảnh. Bản beta chưa được kiểm thử trên mọi trình duyệt và chưa đánh giá ảnh sinh ra ở từng model. Vui lòng [báo lỗi hoặc góp ý](https://github.com/spritenguyen/tools-html/issues). Tuân thủ quyền sử dụng nội dung, chính sách model và khai báo nội dung AI khi áp dụng.

## Cấu trúc

```text
tools-html/
├── index.html          # Trang tổng hợp
├── tools/
│   └── image-prompt-builder.html
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── LICENSE             # MIT
└── .nojekyll           # Triển khai website tĩnh
```

Không cần backend, database hoặc cài đặt npm để sử dụng các công cụ HTML độc lập.

## Đóng góp

- Gửi ý tưởng hoặc báo lỗi tại [Issues](https://github.com/spritenguyen/tools-html/issues).
- Nếu muốn đóng góp mã nguồn, xem [CONTRIBUTING.md](CONTRIBUTING.md) và mở Pull Request.

## Giấy phép

Mã nguồn và tài liệu được công bố theo [MIT License](LICENSE), trừ khi một thành phần có giấy phép riêng được nêu rõ.

Mỗi công cụ có thể có giới hạn về thiết bị, trình duyệt và dữ liệu. Kiểm tra đầu ra trước khi sử dụng cho công việc quan trọng.
