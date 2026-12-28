# TimeTabler — Hệ thống xếp thời khóa biểu học kỳ

Bài tập lớn học phần **Toán rời rạc** (Đề tài 12) — **Nhóm 7 – BCSE2025**  
Trường Đại học Việt Nhật — ĐHQGHN · Giảng viên hướng dẫn: **Phạm Văn Khánh**

---

## 1. Giới thiệu chức năng chính

- Quản lý **Học kỳ**, **Lớp học phần** (hỗ trợ ghép nhiều nhóm sinh viên), **Giảng viên** (tiết báo bận cứng / tiết hạn chế mềm) và **Phòng học** (Lý thuyết, Phòng máy tính, Phòng thí nghiệm, Hội trường).
- Lưới thời khóa biểu **4 góc nhìn** (Tổng quan, Lớp sinh viên, Giảng viên, Phòng học), hỗ trợ kéo–thả buổi học và kiểm tra xung đột tức thì.
- **Xếp lịch tự động** không xung đột và **xếp lại cục bộ** khi giảng viên báo bận đột xuất.
- **Nhập / Xuất dữ liệu**: Excel (`.xlsx`), CSV tiếng Việt (UTF-8), in / lưu PDF khổ ngang và tệp lịch cá nhân `.ics` (dùng cho Google Calendar, Apple Calendar).
- Chạy thử được ngay bằng **dữ liệu mẫu cục bộ** trên trình duyệt (không bắt buộc đăng nhập). Khi đăng nhập Google, dữ liệu có thể đồng bộ qua Firebase / máy chủ API.
- Hỗ trợ cài đặt dạng ứng dụng **PWA** và thông báo **Web Push**.

---

## 2. Yêu cầu trước khi cài đặt

Bạn cần cài sẵn **2 công cụ miễn phí** sau trên máy tính:

1. **Node.js (khuyến nghị bản 20 LTS trở lên)**  
   Tải tại: https://nodejs.org/ → chọn bản **LTS**.
2. **Visual Studio Code (VS Code)**  
   Tải tại: https://code.visualstudio.com/

*(Tùy chọn)* **Git** nếu muốn tải mã nguồn bằng lệnh `git clone`: https://git-scm.com/

> **Lưu ý quan trọng:** Giữ nguyên 2 tệp `firebase-applet-config.json` (kết nối đăng nhập Google) và `.npmrc` (cấu hình giúp `npm install` chạy mượt không lỗi `ERESOLVE`).

---

## 3. Tải mã nguồn về máy

Tải file `.zip` của dự án về máy, giải nén rồi mở thư mục bằng **VS Code** (**File → Open Folder…**). Hoặc dùng lệnh:

```bash
git clone <duong-dan-repo-github-cua-ban>
```

---

## 4. Hướng dẫn chạy chi tiết trên Windows (Windows 10 / 11)

### Bước 1: Cài Node.js và kiểm tra
1. Chạy tệp cài đặt Node.js LTS vừa tải về, cứ bấm **Next** theo mặc định đến khi **Finish**.
2. Mở **VS Code** → chọn **File → Open Folder…** → chọn thư mục dự án vừa giải nén.
3. Mở cửa sổ gõ lệnh trong VS Code: bấm menu **Terminal → New Terminal** (hoặc phím tắt `` Ctrl + ` ``).
4. Gõ 2 lệnh sau để kiểm tra đã cài Node.js thành công chưa:
   ```cmd
   node -v
   npm -v
   ```
   Nếu hiện ra số phiên bản (ví dụ `v20.x.x` hoặc `v22.x.x`) là đã sẵn sàng. Nếu báo lỗi *"is not recognized"*, hãy **đóng hẳn VS Code rồi mở lại** (hoặc khởi động lại máy).

### Bước 2: Cài đặt thư viện
Trong cửa sổ Terminal của VS Code, chạy:
```cmd
npm install
```
Đợi khoảng 30 giây – 2 phút đến khi chạy xong không báo lỗi đỏ.

> **Mẹo trên Windows:** Nếu PowerShell báo lỗi màu đỏ *"running scripts is disabled on this system"*, bạn bấm biểu tượng mũi tên nhỏ cạnh dấu `+` ở góc phải thanh Terminal → chọn **Command Prompt** rồi chạy lại `npm install`.

### Bước 3: *(Tùy chọn)* Tạo tệp cấu hình `.env`
**Không bắt buộc** để chạy thử ứng dụng. Chỉ làm nếu bạn muốn cấu hình thêm PostgreSQL hoặc khóa Web Push:
- Nếu dùng **Command Prompt**:
  ```cmd
  copy .env.example .env
  ```
- Nếu dùng **PowerShell**:
  ```powershell
  Copy-Item .env.example .env
  ```

### Bước 4: Khởi động ứng dụng
Chạy lệnh:
```cmd
npm run dev
```
Khi thấy dòng chữ:
```text
TimeTabler đang chạy tại: http://localhost:3000
```
là ứng dụng đã chạy thành công!

### Bước 5: Mở ứng dụng trên trình duyệt
- Giữ phím **`Ctrl`** rồi **click chuột trái** vào link **`http://localhost:3000`** ngay trong Terminal → trình duyệt mặc định (Chrome, Cốc Cốc, Edge...) sẽ tự mở.
- Hoặc tự mở trình duyệt rồi gõ: `http://localhost:3000`
- **Không đóng** cửa sổ Terminal khi đang sử dụng app.
- Khi muốn dừng app: bấm **`Ctrl + C`** trong Terminal (nếu hỏi `Terminate batch job (Y/N)?` thì gõ `Y` rồi `Enter`).

---

## 5. Hướng dẫn chạy chi tiết trên macOS (MacBook Intel / Apple Silicon M1–M4)

### Bước 1: Cài Node.js và kiểm tra
1. Mở tệp `.pkg` của Node.js LTS vừa tải tại https://nodejs.org/ → bấm **Continue → Install** và nhập mật khẩu máy khi được hỏi.
2. Mở **VS Code** → chọn **File → Open Folder…** (hoặc **File → Open…**) → chọn thư mục dự án đã giải nén.
3. Mở Terminal trong VS Code: menu **Terminal → New Terminal** (hoặc phím tắt `` Control + ` ``).
4. Kiểm tra phiên bản Node.js và npm:
   ```bash
   node -v
   npm -v
   ```
   Nếu hiện số phiên bản (ví dụ `v20.x.x` trở lên) là đạt. Nếu báo *"command not found"*, hãy thoát hẳn VS Code (**`Cmd + Q`**) rồi mở lại.

### Bước 2: Cài đặt thư viện
Trong Terminal của VS Code, chạy:
```bash
npm install
```
Đợi đến khi cài xong toàn bộ gói.

### Bước 3: *(Tùy chọn)* Tạo tệp cấu hình `.env`
**Không bắt buộc** để chạy thử ứng dụng. Chỉ cần nếu bạn muốn cấu hình PostgreSQL hoặc khóa Web Push:
```bash
cp .env.example .env
```

### Bước 4: Khởi động ứng dụng
```bash
npm run dev
```
Chờ thấy dòng thông báo:
```text
TimeTabler đang chạy tại: http://localhost:3000
```

### Bước 5: Mở ứng dụng trên trình duyệt
- Giữ phím **`Cmd` (`⌘`)** rồi **click chuột trái** vào link **`http://localhost:3000`** trong Terminal → trình duyệt mặc định (Safari, Chrome, Cốc Cốc...) sẽ tự mở.
- Hoặc tự mở trình duyệt và truy cập `http://localhost:3000`.
- Để dừng server khi không dùng nữa: bấm **`Control + C`** trong Terminal.

---

## 6. Xử lý các lỗi thường gặp

| Tình huống / Lỗi | Nguyên nhân | Cách khắc phục |
| --- | --- | --- |
| `'node' is not recognized` / `command not found: node` | Chưa cài Node.js hoặc chưa khởi động lại VS Code sau khi cài. | Cài Node.js LTS tại nodejs.org, sau đó thoát hẳn VS Code rồi mở lại. |
| `'tsx' is not recognized` / `command not found: tsx` | Chưa cài thư viện (`node_modules/`). | Chạy `npm install` trước, đợi cài xong rồi mới chạy `npm run dev`. |
| `running scripts is disabled on this system` (Windows) | Chính sách bảo mật mặc định của PowerShell. | Chuyển Terminal sang **Command Prompt**, hoặc chạy trong PowerShell: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`. |
| `EADDRINUSE: address already in use :::3000` | Cổng `3000` đang bị một chương trình khác hoặc lần chạy cũ chiếm giữ. | Tắt Terminal cũ đang chạy app. Hoặc chạy tạm cổng khác: **macOS:** `PORT=3001 npm run dev` · **Windows CMD:** `set PORT=3001 && npm run dev` · **PowerShell:** `$env:PORT=3001; npm run dev` rồi mở `http://localhost:3001`. |
| `Firebase: Error (auth/unauthorized-domain)` | Đang mở bằng tên miền chưa được cấp phép (`0.0.0.0`, `127.0.0.1` hoặc domain mới). | Mở đúng **`http://localhost:3000`**, hoặc thêm tên miền đó vào **Firebase Console → Authentication → Settings → Authorized domains**. |
| `auth/popup-blocked` | Trình duyệt chặn cửa sổ bật lên (pop-up). | Bấm biểu tượng chặn pop-up trên thanh địa chỉ, chọn **Luôn cho phép** với `localhost:3000`, rồi đăng nhập lại. |
| `npm error code ERESOLVE` (xung đột `esbuild` / peer deps) | npm kiểm tra ràng buộc phiên bản phụ khắt khe hơn (ví dụ `esbuild` với `drizzle-kit`). | Chạy `npm install --legacy-peer-deps` rồi chạy lại `npm run dev` (hoặc đảm bảo đã giữ tệp `.npmrc` trong thư mục dự án). |
| Lỗi thiếu gói / `npm install` báo lỗi | Mạng bị gián đoạn hoặc cache npm cũ. | Xóa thư mục `node_modules` (nếu có), chạy `npm cache clean --force`, sau đó chạy lại `npm install --legacy-peer-deps`. |
| Chạy trên Mac/Linux báo thiếu quyền | Thư mục giải nén bị hạn chế quyền. | Đặt dự án trong thư mục cá nhân (như `~/Documents/TimeTabler`) rồi chạy lại. |
| Mở bằng `Ctrl + Click` không vào Chrome / Cốc Cốc | Trình duyệt mặc định của máy đang đặt khác. | Vào cài đặt **Default apps / Default browser** trên Windows hoặc macOS và chọn Chrome / Cốc Cốc. |

---

## 7. Các lệnh hữu ích khác

| Lệnh | Mục đích |
| --- | --- |
| `npm run dev` | Khởi chạy ứng dụng ở chế độ phát triển tại `http://localhost:3000` |
| `npm run lint` | Kiểm tra lỗi kiểu dữ liệu TypeScript (`tsc --noEmit`) |
| `npm run build` | Đóng gói bản chạy thực tế (production) vào thư mục `dist/` |
| `npm start` | Chạy máy chủ `server.ts` |
| `npx tsx --test src/lib/algorithms.test.ts src/lib/ilp-t6.test.ts src/lib/extensions.test.ts src/lib/pwa-xlsx.test.ts` | Chạy toàn bộ bộ kiểm thử tự động |

---

## 8. Cấu trúc thư mục

- `src/` — Giao diện React 19 + TypeScript + Tailwind CSS, lõi thuật toán xếp lịch và các tệp kiểm thử đơn vị.
- `server.ts` — Máy chủ API Express và tích hợp Vite middleware.
- `public/` — Biểu tượng PWA, `manifest.webmanifest` và `sw-push.js`.
- `firebase-applet-config.json` — Thông tin cấu hình kết nối Firebase (Authentication / Firestore).
- `firestore.rules` — Quy tắc phân quyền bảo mật dữ liệu Firebase Firestore.
- `scripts/benchmark_cpsat.py` — Kịch bản đối chứng Python OR-Tools CP-SAT (chạy độc lập, không bắt buộc khi chạy web).
- `.env.example` — Mẫu biến môi trường tùy chọn cho PostgreSQL và Web Push.
- `.npmrc` — Cấu hình `legacy-peer-deps=true` giúp `npm install` không gặp lỗi xung đột `ERESOLVE`.
