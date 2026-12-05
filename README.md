# 🚀 Discord Token Auto-Joiner Bot

**Tự động thêm Discord token vào server và boost được thiết kế an toàn, nhanh chóng và dễ sử dụng.**

> ⚠️ **Disclaimer**: Project này chỉ dành cho mục đích giáo dục. Bạn chịu trách nhiệm hoàn toàn khi sử dụng. Tuân thủ [Discord ToS](https://discord.com/terms).

---

## 🛠️ Stack Công Nghệ

- **Framework**: Next.js 16 (App Router)
- **Authentication**: OAuth2 + JWT
- **Rate Limiting**: In-memory, riêng từng serverless instance
- **UI**: React 19 + Tailwind CSS + Framer Motion
- **Deployment**: Vercel

---

## 📋 Yêu Cầu

### Trước Khi Deploy

1. **Discord Developer Portal** ([discord.com/developers](https://discord.com/developers))
   - Tạo Application
   - Lấy `Client ID` và `Client Secret`
   - Thêm Redirect URI: `https://your-domain.com/api/auth/callback`
   - Tạo Bot → Lấy Bot Token
   - Bot cần quyền `CREATE_INSTANT_INVITE` để thêm thành viên qua OAuth2

2. **Vercel Account** ([vercel.com](https://vercel.com))
   - Import repository, chọn framework Next.js và root directory `./`
   - Build command: `npm run build`; output directory: mặc định của Next.js
   - Thêm 6 biến trong `.env.example` vào Settings → Environment Variables
   - Chọn Production; nếu dùng Preview, cấu hình riêng redirect URI khớp domain Preview
   - Redeploy sau khi thêm hoặc sửa biến môi trường

Không cần database/KV cho phiên bản hiện tại. Rate limit lưu trong RAM, có thể reset khi cold start và không chia sẻ giữa các instance.

---

## 🚀 Quick Start

### 1. Clone Repository

```bash
git clone https://github.com/Nguoibianhz/TokenAutoJoiner.git
cd TokenAutoJoiner
npm install
```

### 2. Cấu Hình Environment

Copy `.env.example` → `.env.local`:

```bash
cp .env.example .env.local
```

Điền 6 biến sau; `.env.local` đã được Git bỏ qua:

```env
BOT_TOKEN=your_discord_bot_token
OAUTH2_CLIENT_ID=your_discord_application_id
OAUTH2_CLIENT_SECRET=your_discord_oauth2_client_secret
OAUTH2_REDIRECT_URI=https://your-domain.vercel.app/api/auth/callback
JWT_SECRET=replace_with_a_random_secret_at_least_32_characters
CRON_SECRET=replace_with_a_different_random_secret
```

- `BOT_TOKEN`, `OAUTH2_CLIENT_ID`, `OAUTH2_CLIENT_SECRET`: lấy từ cùng một application trong Discord Developer Portal.
- `OAUTH2_REDIRECT_URI`: đăng ký đúng chuỗi này ở OAuth2 → Redirects trong Discord. Khi chạy local dùng `http://localhost:3000/api/auth/callback`. Luồng hiện tại lấy code từ URL redirect ở phía server rồi đổi code lấy access token; repo chưa có route callback để mở trực tiếp trên trình duyệt.
- `JWT_SECRET`: tối thiểu 32 ký tự, dùng để ký session; thiếu hoặc quá ngắn sẽ không tạo được session trên production.
- `CRON_SECRET`: secret riêng cho endpoint cleanup, Vercel gửi qua header Authorization.

Tạo từng secret bằng lệnh dưới đây, chạy hai lần để lấy hai giá trị khác nhau:

```bash
node -e "console.log(require('node:crypto').randomBytes(48).toString('base64url'))"
```

Không đưa secret thật vào `.env.example` hoặc commit lên GitHub. Next.js tự đặt `NODE_ENV`; code hiện tại không cần `NEXT_PUBLIC_APP_URL`, `CSRF_SECRET` hay biến KV.

Tài liệu Vercel: [Environment Variables](https://vercel.com/docs/environment-variables/managing-environment-variables), [Cron Authentication](https://vercel.com/docs/schedules/cron-jobs/manage-cron-jobs#securing-cron-jobs).

### 3. Deploy to Vercel

```bash
npm run build
npm run start
```

Hoặc push lên GitHub → Vercel tự động deploy

---

## 📱 Sử Dụng

### User Flow

```
1. Vào https://your-domain.com
2. Chọn server Discord
3. Paste Discord tokens (mỗi dòng một token)
4. Xác nhận tokens
5. Tự động boost server
6. Xem kết quả
```

### API Endpoints

| Endpoint | Method | Mục Đích |
|----------|--------|---------|
| `/api/session/create` | POST | Tạo session mới |
| `/api/tokens/validate` | POST | Xác minh tokens |
| `/api/tokens/boost-one` | POST | Boost một token |
| `/api/cron/cleanup` | GET | Cron cleanup job |

---

## 🔐 Security Notes

### Bảo Vệ Token

- **Không bao giờ log tokens** - Tự động ẩn trong logs
- **Không chia sẻ tokens** - Chỉ xử lý server-side
- **HTTPS chắc chắn** - Mã hóa tất cả requests

### Rate Limiting

- Tạo session: 15 request / 15 phút / IP.
- Validate: 20 request / giờ / server + IP; tối đa 8 token / batch.
- Boost: 24 request / giờ / session và 100 request / ngày / IP.
- Các bộ đếm chỉ tồn tại trong RAM của từng instance Vercel; đây không phải giới hạn toàn hệ thống.

---

## 📊 Deployment

### Deploy to Vercel (Recommended)

```bash
# 1. Push to GitHub
git push origin main

# 2. Vercel auto-deploys
# Monitor at https://vercel.com/dashboard

# 3. Add Environment Variables
# Vercel Dashboard → Settings → Environment Variables
# Add all vars from .env.example
```

### Local Development

```bash
npm run dev
# Visit http://localhost:3000
```

---

## 🐛 Troubleshooting

### "Token exchange failed"
- ✓ Kiểm tra `OAUTH2_CLIENT_SECRET` đúng
- ✓ Kiểm tra `OAUTH2_REDIRECT_URI` khớp Discord app
- ✓ Kiểm tra Discord bot có `CREATE_INSTANT_INVITE` permission

### "Rate limit reached"
- ✓ Chờ 1 giờ (session limit reset)
- ✓ Chờ 24 giờ (IP limit reset)
- ✓ Hoặc dùng IP khác


---

## ⚖️ Legal

**Disclaimer**: Dự án này chỉ để học tập. Bạn chịu trách nhiệm pháp lý toàn bộ khi sử dụng.

- Tuân thủ [Discord ToS](https://discord.com/terms)
- Không dùng để spam, hack, hay gây hại
- Tôn trọng quyền riêng tư người khác

---

## 📞 Support

Gặp vấn đề? 

1. Kiểm tra [Troubleshooting](#-troubleshooting)
2. Kiểm tra Vercel logs
3. Mở GitHub issue

---

## 📜 License

MIT License - Xem [LICENSE](./LICENSE) để chi tiết

---

## 🙏 Credits

Built with ❤️ for the Discord community.

**Contributors**: Hiếu Nguyễn

---

**Last Updated**: 2026-12-05
**Version**: 2.1.0 (Security Hardened)
