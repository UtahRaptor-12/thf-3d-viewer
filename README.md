# THF 3D Viewer (Cloudflare Pages + GitHub)

Cổng xem & quản lý mô hình 3D công khai theo giao diện **Autodesk Viewer** kết hợp kiến trúc **EduToolsVTS** (cập nhật ZIP OTA, Gmail Admin).

## 1. Đưa lên GitHub
1. Tạo repo mới tên **`thf-3d-viewer`** trên GitHub (Public hoặc Private đều được).
2. Tải toàn bộ các file trong thư mục này lên nhánh `main`:
   - `index.html`
   - `version.json`
   - `_headers`
   - `data/models.json`
   - `data/firebase-config.js`
   - `firestore.rules`
   - `storage.rules`

## 2. Kết nối Cloudflare Pages
1. Vào **Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git**.
2. Chọn repo **`thf-3d-viewer`**.
3. Cấu hình build (web tĩnh thuần HTML nên để trống lệnh build):
   - **Project name:** `thf-3d-viewer`
   - **Production branch:** `main`
   - **Framework preset:** `None`
   - **Build command:** *(để trống)*
   - **Build output directory:** `/` (hoặc để trống)
4. Bấm **Save and Deploy**. Sau khoảng 30 giây bạn sẽ có link dạng `https://thf-3d-viewer.pages.dev/`.

## 3. Bật đăng nhập Gmail Admin & Lưu file 3D Cloud (Firebase)
1. Mở Firebase Console → vào dự án của bạn (hoặc tạo dự án mới).
2. Bật **Authentication → Google**, thêm `thf-3d-viewer.pages.dev` vào **Authorized domains**.
3. Bật **Cloud Firestore** và dán nội dung file `firestore.rules`.
4. Bật **Storage** và dán nội dung file `storage.rules`.
5. Mở `data/firebase-config.js`, dán cấu hình Firebase Web App rồi commit lại lên GitHub — Cloudflare Pages sẽ tự deploy lại trong vài giây!
