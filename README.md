# Fox Noodle Bar 🦊🍜

Game nấu ăn – phục vụ khách (time-management) một tay trên điện thoại. HTML/JS một file, không dùng asset ngoài.

- Chơi: https://fox-noodle-bar.dac2205.workers.dev
- Thiết kế: [docs/GDD.md](docs/GDD.md)
- Android: `android/` (WebView bọc `index.html`). Build: `cd android && gradle assembleRelease`
- Deploy web: `npx wrangler deploy` (Cloudflare Workers static assets)
