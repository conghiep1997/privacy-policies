# Table Snap Privacy Policy / Chính Sách Quyền Riêng Tư

**Last updated / Cập nhật lần cuối:** October 31, 2026  
**Product / Sản phẩm:** Table Snap (Chrome Extension)  
**Support Email / Email hỗ trợ:** [conghiep1810@gmail.com](mailto:conghiep1810@gmail.com)  
**Repository:** [https://github.com/conghiep1997/TableSnap](https://github.com/conghiep1997/TableSnap)

---

## 🇺🇸 English Version

Table Snap is a local-first browser extension for selecting rendered web tables, defining a column schema, validating values, and exporting CSV reports.

### 1. Data Collection and Usage
- **Table Data:** Content captured from web tables is parsed and stored entirely on your local machine using Chrome's local storage and IndexedDB. Your captured table rows are never uploaded, synchronized, or transmitted to any external servers.
- **Zero Telemetry / Zero Tracking:** The extension does not collect or transmit cookies, authentication tokens, credentials, browsing history, HTTP headers, or URL query parameters.
- **Origin Context:** The extension stores only the site origin (scheme and hostname, e.g., `https://example.com`) to associate reusable schemas with familiar websites. Query strings and detailed paths are omitted.
- **Diagnostic Exports:** Generated exclusively upon explicit user action. Diagnostic reports purposefully exclude raw data rows to protect confidentiality.

### 2. Permissions Justification
- `activeTab` & `scripting`: Temporarily inspects the active DOM only when the user triggers the table picker.
- `storage` & `unlimitedStorage`: Persists user-defined schemas and the latest table snapshot inside client-side storage.
- `downloads`: Saves CSV, JSON, or diagnostic report files directly to your device upon user confirmation.

### 3. User Control & Data Deletion
- Users retain full control over stored data at all times.
- You can delete individual schemas or wipe all stored records using the **"Delete all local data"** option in the Studio interface.
- Uninstalling the extension permanently purges all associated local data according to standard browser lifecycle policies.

### 4. Third-Party Sharing
Table Snap does not share, monetize, or transmit any user data to third parties, advertising platforms, or analytics services.

---

## 🇻🇳 Phiên Bản Tiếng Việt

Table Snap là tiện ích mở rộng hoạt động theo nguyên tắc **ưu tiên xử lý nội bộ (Local-First)**. Tiện ích hỗ trợ người dùng trích xuất cấu trúc bảng web, kiểm tra tính hợp lệ của dữ liệu và xuất báo cáo CSV/JSON.

### 1. Thu thập và Xử lý Dữ liệu
- **Nội dung bảng dữ liệu:** Bất kỳ nội dung bảng nào bạn chọn chỉ được phân tích và lưu trữ cục bộ trong trình duyệt của bạn (sử dụng IndexedDB và `chrome.storage.local`). Dữ liệu này không bao giờ được gửi ra ngoài máy tính của bạn.
- **Không thu thập thông tin nhạy cảm:** Tiện ích không đọc, không lưu trữ và không truyền tải cookie, phiên đăng nhập, mật khẩu, tiêu đề HTTP (headers) hoặc tham số truy vấn trên thanh URL (query strings).
- **Nguồn gốc trang web (Origin):** Tiện ích chỉ lưu lại tên miền (Domain/Host) của trang nơi bảng được chọn để phục vụ việc tự động đối chiếu schema khi bạn quay lại trang đó.
- **Báo cáo chẩn đoán (Diagnostics):** File chẩn đoán chỉ được tạo khi bạn chủ động bấm "Xuất file chẩn đoán". Báo cáo này hoàn toàn ẩn danh và không bao gồm các dòng dữ liệu thô (raw rows) của bảng.

### 2. Mục đích sử dụng quyền hạn của tiện ích
- `activeTab` & `scripting`: Chỉ dùng để kích hoạt công cụ chọn bảng trực quan trên trang web bạn đang mở khi bạn bấm "Chọn một bảng".
- `storage` & `unlimitedStorage`: Dùng để lưu trữ các mẫu cấu trúc cột (schema) và dữ liệu bảng chụp gần nhất ngay trên thiết bị của bạn.
- `downloads`: Kích hoạt trình tải xuống của trình duyệt khi bạn chủ động bấm xuất file CSV hoặc JSON.

### 3. Lưu trữ và Xóa bỏ dữ liệu
- Toàn bộ dữ liệu nằm hoàn toàn dưới quyền kiểm soát của bạn.
- Bạn có thể xóa từng mẫu schema hoặc bấm nút **"Xóa toàn bộ dữ liệu nội bộ" (Delete all local data)** trong màn hình Studio bất kỳ lúc nào.
- Khi bạn gỡ cài đặt tiện ích khỏi trình duyệt Chrome, toàn bộ dữ liệu lưu trữ cục bộ sẽ tự động được xóa vĩnh viễn theo cơ chế quản lý dữ liệu của Chrome.

### 4. Dịch vụ của bên thứ ba
Table Snap không sử dụng bất kỳ công cụ phân tích của bên thứ ba nào (như Google Analytics, Mixpanel, v.v.), không chứa mã theo dõi hành vi và không hiển thị quảng cáo.
