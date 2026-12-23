# Noel

Món quà Giáng sinh trên web với cây thông 3D, tuyết rơi, ảnh kỷ niệm và thiệp chúc. Bạn có thể vuốt hoặc kéo ngang để duyệt ảnh, chạm để phóng to, hoặc bật camera để điều khiển bằng cử chỉ tay.

[Mở Noel trên GitHub Pages](https://tran-huu-thanh-tht.github.io/Noel/)

## Chạy trên máy

Chạy lệnh sau trong terminal của thư mục dự án.

```powershell
py -m http.server 5500 --bind 127.0.0.1
```

Sau đó mở [localhost:5500](http://127.0.0.1:5500/). Để dùng camera khi truy cập từ điện thoại qua Internet, hãy mở bản được phục vụ qua HTTPS.

## Triển khai

GitHub Pages xuất bản từ thư mục gốc của nhánh `main`. Đặt `index.html`, `noel.mp3`, `christmas-card.jpg` và các ảnh `image1.jpg` đến `image6.jpg` cùng cấp với nhau. Dự án chạy trực tiếp, không cần bước build.
