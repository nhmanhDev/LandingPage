# AGENTS.md

Bản tóm tắt ở gốc repo. Luật chi tiết của app nằm ở `LandingPageMaster/AGENTS.md`. `CLAUDE.md` và `GEMINI.md` ở gốc chỉ trỏ về đây.

## Dự án

Trang thương hiệu AI42E (`ai42e.com`) và trang Trading (`invest.ai42e.com`, `mmo.ai42e.com`).

- Một app Next.js 16 (App Router, React 19, Tailwind 4, TypeScript) trong `LandingPageMaster/`.
- Điểm vào: `src/app/page.tsx` (trang chủ), `src/app/layout.tsx`, `src/middleware.ts` (định tuyến theo host). Đường dẫn trong tệp này tính từ `LandingPageMaster/`.
- Luật chi tiết của app: `LandingPageMaster/AGENTS.md`, đọc trước khi sửa code.

## Lệnh

Chạy trong `LandingPageMaster/`.

| Việc | Lệnh |
|---|---|
| Cài | `npm ci` |
| Dev | `npm run dev` |
| Build | `npm run build` |
| Chạy bản build | `npm run start` |
| Lint | `npm run lint` |
| Unit test | Không có |
| Test UI (cần build và server) | `npm run test:ui`, `npm run test:invest`, `node scripts/ui-test/legal.mjs` |
| Kiểm chuẩn repo | `node scripts/check-standard.mjs .` |

Cách chạy test UI (cổng, công cụ cần cài): `.claude/skills/verify/SKILL.md`.

## Cấu trúc

- `LandingPageMaster/src/app/`: route `/`, `/invest`, `/studio`, `/privacy`, `/terms`, `/blog`, `/admin`, `[domain]`.
- `LandingPageMaster/src/components/`: `brand/` (trang chủ), `trading/`, `ui/`, `react-bits/`.
- `LandingPageMaster/src/lib/`: chữ hiển thị (`brand/content.ts`, `brand/legal.ts`, `trading/content.ts`), Supabase.
- `LandingPageMaster/docs/`: `BRAND-LANDING.md`, `COPYWRITING-SPEC.md`, `FEATURES.md`, `CHANGELOG.md`, `JOURNAL.md`.
- `LandingPageMaster/scripts/`: kiểm chuẩn và test UI.
- `.github/workflows/ci.yml`: kiểm chuẩn (không chặn), gitleaks, build.

## Luật riêng của repo

- Triển khai trên Cloudflare Pages, project `landingpagemaster`. Không Reactivate project `studio` (Inactive có chủ ý).
- Không xoá, không sửa hai tệp `public/tiktok*.txt`: token xác minh domain của TikTok (Production và Sandbox).
- `npm run build` bỏ qua lỗi TypeScript (`ignoreBuildErrors` trong `next.config.ts`): build qua không có nghĩa là đúng kiểu.
- Đổi `src/middleware.ts` phải thử lại: host chính (`ai42e.com`, localhost, `*.pages.dev`), `mmo.`, subdomain khác, và `/privacy`, `/terms` trên subdomain.

## Git và quy ước chung

- Nhánh: `origin/main` (ổn định), `origin/dev` (tích hợp, theo `LandingPageMaster/.ai42e.json`).
- Không commit thẳng vào `main` hay `dev`. Làm trên nhánh riêng tạo từ `dev`, mở PR vào `dev`, không tự merge.
- Tên file, nhánh, dòng đầu commit: tiếng Anh không dấu. Docs: tiếng Việt.
- Không ghi đường dẫn tuyệt đối theo máy. Không commit secret.
