# Trang cá nhân — Lý Trần Quốc Tín

Website giới thiệu bản thân của Lý Trần Quốc Tín, sinh viên ngành **Sư phạm Tin học — Trường Đại học Sư phạm TP.HCM (HCMUE)**. Trang được viết bằng HTML/CSS/JavaScript thuần, triển khai tự động lên GitHub Pages.

## Nội dung

- **Thông tin cá nhân** — giới thiệu ngắn và liên kết.
- **Thành tích tiêu biểu** — các mốc học tập và hoạt động.
- **Kinh nghiệm giảng dạy** — quá trình đi dạy, trợ giảng.
- **Liên hệ** — các kênh liên lạc.

## Công nghệ

- HTML, CSS, JavaScript thuần, không dùng framework.
- Tối ưu tìm kiếm: `sitemap.xml`, `robots.txt`, thẻ meta Open Graph và xác minh Yandex.
- Triển khai tự động bằng GitHub Actions (`.github/workflows/deploy.yml`) lên GitHub Pages.

## Chạy thử tại máy

Mở trực tiếp `index.html` bằng trình duyệt, hoặc chạy một máy chủ tĩnh ở thư mục gốc:

```bash
python -m http.server 8000
# rồi mở http://localhost:8000
```

## Cấu trúc

```
├── index.html      # nội dung trang
├── style.css       # giao diện
├── script.js       # tương tác
├── avatar.jpg      # ảnh đại diện
├── robots.txt
├── sitemap.xml
└── .github/workflows/deploy.yml   # tự động triển khai GitHub Pages
```
