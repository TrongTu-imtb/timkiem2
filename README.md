# YouTube Comment Scraper (Embed API key, no Dislikes)

- Không còn cột Dislikes
- API key được gắn trực tiếp trong `index.html` (hằng số `API_KEY`)
- Hãy **thay giá trị `API_KEY`** và **giới hạn bằng HTTP referrer** trên Google Cloud Console để bảo vệ key
- Chạy 100% client-side trên GitHub Pages

## Triển khai
1) Upload `index.html` + `README.md` vào repo public
2) Settings → Pages → Deploy from a branch → main / (root)
3) Truy cập `https://<username>.github.io/<repo>/`

## Ghi chú bảo mật
- Cách an toàn nhất là đặt API key ở server/proxy. Bản này chọn giải pháp đơn giản: nhúng key vào client + hạn chế referrer.
