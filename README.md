# Apartment Fee Management

## 1. Tổng quan dự án

Ứng dụng quản lý phí chung cư (Apartment Fee Management) là một SPA React + TypeScript chạy trên Vite. Mục tiêu: hỗ trợ ban quản lý theo dõi thanh toán, dịch vụ kỹ thuật, cư dân, thông báo và báo cáo.

## 2. Tính năng chính

- Đăng nhập/đăng xuất (AuthPage)
- Dashboard hiển thị tổng quan phí, cư dân, thông báo
- Quản lý cư dân (ResidentList, ResidentModal) CRUD
- Quản lý hóa đơn/ phí (FeeTable, FeeModal)
- Quản lý hoạt động kỹ thuật & lịch (TechnicalService, ActivityManagement, InteractiveCalendar)
- Thông báo nội bộ (NotificationList)
- Hồ sơ người dùng (ProfilePage)
- Sidebar điều hướng
- Biểu đồ số liệu (StatCard + Recharts)
- Hòm góp ý (FeedbackBox)

## 3. Công nghệ sử dụng

- React 19
- TypeScript
- Vite 6
- Tailwind CSS / PostCSS / Autoprefixer
- Recharts
- Express, CORS, body-parser (backend mock)
- npm / npx

## 4. Cấu trúc thư mục

- `src/`
  - `index.tsx` entrypoint
  - `App.tsx` component chính
  - `components/` chứa UI components
  - `services/` chứa service (db, gemini)
  - `types.ts` định nghĩa kiểu
  - `server/index.js` backend API mock
  - `metadata.json` thông tin dự án
- `src/package.json` cấu hình scripts/dependencies
- `src/vite.config.ts`, `tsconfig.json`
- `README.md`

## 5. Scripts quan trọng

- `npm run dev`: chạy frontend Vite
- `npm run server`: chạy backend Express trên `http://localhost:4000`
- `npm run start`: chạy cả backend + frontend đồng thời (concurrently)
- `npm run build`: build sản xuất

## 6. Hướng dẫn chạy

1. `cd src`
2. `npm install`
3. Nếu chạy chung backend:
   - `npm run start`
   - vào `http://localhost:3001` (hoặc port có sẵn của Vite)
4. Nếu chỉ frontend:
   - `npm run server` (port 4000)
   - `npm run dev -- --port 3001`
   - vào `http://localhost:3001`

## 7. Kết nối frontend -> backend

- API backend: `http://localhost:4000/api/...`
- API routes:
  - `POST /api/auth/login`
  - `GET/POST/PUT/DELETE /api/fees`
  - `GET/POST/PUT/DELETE /api/residents`
  - `GET/POST /api/notifications`

- Trong `src/services/db.ts`, hiện tại dùng `LocalDB`. Có thể chuyển sang `fetch('/api/...')` khi cần tương tác backend.

## 8. Triển khai và kiểm tra

1. Chạy dev + backend
2. Mở console DevTools để kiểm tra network
3. Kiểm tra các chức năng: login, thống kê, thêm/xóa sửa cư dân phí, thông báo

## 9. Phát triển tiếp theo (roadmap)

1. Cơ sở dữ liệu thật: MongoDB/PostgreSQL + ORM
2. Authentication JWT + phân quyền (admin, nhân viên, cư dân)
3. Xây API thực tế, validate, paging, search, filter
4. Bảo mật, logging, audit trail
5. Responsive mobile, dark mode, theme
6. Xuất báo cáo Excel/PDF, email/SMS reminder, dashboard KPI



