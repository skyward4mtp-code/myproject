# Skyward Fund (Level2) – Cách chạy

## 1) Cài dependencies (bắt buộc)
Mở Terminal/PowerShell tại thư mục dự án (nơi có `package.json`), rồi chạy:

```bash
npm install
```

## 2) Chạy web
```bash
npm start
```

Mặc định chạy ở: http://localhost:3000

> Lý do phải chạy bằng server: các trang dùng `fetch()` để include partials (`partials/topbar.html`, `partials/footer.html`), nên mở file HTML trực tiếp bằng `file://` sẽ dễ lỗi CORS/không load được partials.

## Nếu chỉ muốn chạy nhanh mà không dùng Node
Bạn có thể dùng một server tĩnh bất kỳ:
- Python:
  ```bash
  cd public
  python -m http.server 3000
  ```
- Hoặc:
  ```bash
  npx serve public -l 3000
  ```

