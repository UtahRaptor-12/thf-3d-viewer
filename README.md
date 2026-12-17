# THF 3D Viewer v1.1.0 (Miễn phí 100% — Cloudflare Pages + GitHub + Google Auth)

- **Xem công khai:** Đọc thẳng danh mục `data/models.json` và file `.STL`/`.OBJ` từ Raw GitHub (`https://raw.githubusercontent.com/UtahRaptor-12/thf-3d-viewer/main/...`).
- **Admin đăng nhập Google thật:** Qua Firebase Auth (`thf-3d-viewer`), chỉ Gmail `ngocduy200199@gmail.com` có quyền.
- **Lưu file 3D miễn phí không cần thẻ:** Admin nhập **GitHub Fine-Grained Token (PAT)** (quyền *Contents: Read and write* cho riêng repo `thf-3d-viewer`) trong mục **ZIP OTA → GitHub Storage & Admin**. Mỗi lần tải file 3D lên, web sẽ đẩy thẳng lên GitHub repo và cập nhật `data/models.json` ngay lập tức!
