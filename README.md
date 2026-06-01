# SCC-SIS-FE

## 📌 Lưu ý

* Repo **không** chứa file cấu hình môi trường cá nhân (ví dụ `.env`). Mỗi người cần tạo file cấu hình riêng theo hướng dẫn bên dưới.
* Các cấu hình chạy dev/build: nằm trong `vite.config.ts` và biến môi trường bắt đầu bằng `VITE_`.

---

## ⚙️ Cấu hình Vite / Môi trường (mẫu)

Tạo file `.env.local` (hoặc `.env`) với các biến cần thiết. Ví dụ tối thiểu:

```env
VITE_API_BASE_URL=http://localhost:7000/api
VITE_KEYCLOAK_URL=http://localhost:8080
VITE_APP_TITLE=SCC SIS
```

Ghi chú:

- Các biến bắt đầu bằng `VITE_` sẽ được nhúng vào bundle ở thời điểm build.
- Nếu FE chạy cùng máy với BE ở chế độ dev, thường để `VITE_API_BASE_URL=http://localhost:7000`.

---

## 🧭 Chạy ở chế độ phát triển

1. Cài dependencies:

```bash
npm install
# hoặc: pnpm install
```

2. Chạy dev server (Vite):

```bash
npm run dev
# hoặc: pnpm dev
```

Mặc định Vite chạy ở port `5173` — truy cập http://localhost:5173

---

## 🏗️ Build & Deploy

Build sản phẩm để deploy:

```bash
npm run build
```

Thư mục output: `dist/` (hoặc theo cấu hình `vite.config.ts`).

---

## 🐳 Chạy bằng Docker / Nginx (sơ lược)

Repo có `Dockerfile` và `nginx.conf` mẫu để phục vụ file tĩnh.

Ví dụ build image và chạy container:

```bash
# build image
docker build -t scc-sis-fe:latest .

# chạy container (ví dụ dùng nginx serve trên port 8080)
docker run --rm -p 8080:80 scc-sis-fe:latest
```

---

## 🔧 CORS & Kết nối tới BE

Khi phát triển local, nếu gặp lỗi CORS, đảm bảo BE cho phép origin của Vite (mặc định http://localhost:5173). Với cấu hình production, FE và BE nên được cấu hình origin tương ứng trên môi trường deploy.

---

## 🧩 Quy trình phát triển

1. Pull code mới từ repo.
2. Tạo branch feature theo chuẩn (ví dụ `feature/XXX`).
3. Viết code, chạy local, chạy unit tests (nếu có).
4. Tạo PR, mô tả rõ thay đổi + cách chạy.

---

## 📎 Tài liệu liên quan

- Backend (API): [SCC-SIS-BE](../SCC-SIS-BE/README.md)
- Cấu hình Keycloak / Auth: xem `src/keycloak.ts`

---

Nếu bạn muốn, tôi có thể điều chỉnh nội dung README này cho phù hợp hơn với cấu hình thực tế của dự án (liệt kê đầy đủ biến `VITE_`, scripts trong `package.json`, hoặc hướng dẫn deploy chi tiết).
