# 🇻🇳 Tiếng Việt
## EncyPass – Trình quản lý mật khẩu

**EncyPass** là ứng dụng web hiện đại (**PWA**) mã nguồn mở theo giấy phép **MIT**, giúp bạn lưu trữ và quản lý mật khẩu an toàn với quyền riêng tư tối đa. Được xây dựng dựa trên kiến trúc **Zero-Knowledge** (không lưu vết dữ liệu), toàn bộ thông tin nhạy cảm của bạn sẽ được mã hóa trực tiếp ngay trên trình duyệt bằng **Web Crypto API** trước khi đồng bộ lên đám mây — đảm bảo không một ai (kể cả nhà phát triển hay quản trị viên máy chủ) có thể đọc được dữ liệu.

🌐 **Trải nghiệm bản chính thức:** [https://encypass.web.app/](https://encypass.web.app/)  
📦 **Tải gói phát hành mới nhất:** [GitHub Releases](https://github.com/encypass/encypass.github.io/releases/latest)  
📖 **Hướng dẫn tự triển khai (Máy tính):** [https://encypass.web.app/deployment-guide](https://encypass.web.app/deployment-guide)  
📱 **Hướng dẫn tự triển khai (Termux / Android):** [https://encypass.web.app/deploy-termux](https://encypass.web.app/deploy-termux)

---

## ✨ Tính năng nổi bật

- 🔐 **Bảo mật Zero-Knowledge đa lớp:** Mã hóa đầu cuối bằng chuẩn **AES-GCM 256-bit**, tạo khóa bảo mật từ Mật khẩu chính thông qua thuật toán **PBKDF2** (800.000 vòng lặp) kết hợp cùng **Khóa mã hóa dữ liệu (DEK)**; tự động xóa khóa khỏi bộ nhớ (RAM) sau 3 phút không thao tác.
- 🌍 **Hỗ trợ đa ngôn ngữ:** Tích hợp sẵn 12 gói ngôn ngữ (Tiếng Việt, English, 日本語, ไทย, 한국어, Français, Dansk, 中文, ភាសាខ្មែរ, ລາວ, हिन्दी, Русский), ghi nhớ ngôn ngữ đã chọn ngay cả khi đăng xuất và hỗ trợ chuyển đổi hoàn toàn ngoại tuyến.
- 📶 **Hoạt động ngoại tuyến (Offline-First):** Lưu trữ tạm thời (cache) tài nguyên bằng Service Worker và dữ liệu đã mã hóa qua IndexedDB (kết hợp Persistent Storage API). Bạn có thể xem, thêm hoặc sửa mật khẩu ngay cả khi mất mạng; dữ liệu sẽ tự động đồng bộ khi có kết nối lại.
- ☁️ **Đồng bộ & Sao lưu đám mây:** Đồng bộ hóa thời gian thực qua Cloud Firestore và quản lý các bản sao lưu mã hóa trên Firebase Cloud Storage (hỗ trợ xem, tải về và khôi phục chéo giữa các thiết bị).
- 📱 **Trải nghiệm liền mạch đa nền tảng:** Cài đặt trực tiếp lên màn hình chính trên iOS, Android và máy tính để sử dụng mượt mà như một ứng dụng gốc (native app).
- 🛠 **Bộ công cụ tích hợp:** Trình tạo mật khẩu ngẫu nhiên có độ bảo mật cao, cảnh báo mật khẩu lâu chưa thay đổi, cùng tính năng xuất/nhập tệp sao lưu cục bộ (`EncyPass_*.json`) có kiểm tra tính hợp lệ của dữ liệu.
- 🛡 **Chống dò mật khẩu (Anti Brute-Force):** Tự động khóa kho lưu trữ và đồng bộ thời gian chờ đếm ngược từ máy chủ thông qua Firestore Security Rules nếu phát hiện nhập sai Mật khẩu chính nhiều lần.

---

## 🛠 Công nghệ sử dụng

- **Giao diện (Frontend):** HTML5, Vanilla JavaScript (ES6+ Modules), Tailwind CSS (cục bộ), Lucide Icons (cục bộ), chính sách bảo mật nội dung Content-Security-Policy (CSP) nghiêm ngặt.
- **Hệ thống (Backend & Cơ sở dữ liệu):** Firebase Authentication (Đăng nhập bằng Google), Cloud Firestore, Firebase Cloud Storage, Firebase Hosting.
- **Nền tảng (PWA):** Service Worker (`sw.js`), Web App Manifest (`manifest.webmanifest`).
- **Mật mã học:** Web Crypto API (`PBKDF2-SHA256`, `AES-GCM 256-bit`).

---

## 🚀 Tự triển khai trên máy chủ riêng (Self-Hosted)

Bạn hoàn toàn có thể tự lưu trữ và vận hành EncyPass trên tài khoản Firebase cá nhân của mình:

1. Tải gói mã nguồn mới nhất tại **[GitHub Releases](https://github.com/encypass/encypass.github.io/releases/latest)**.
2. Làm theo hướng dẫn cấu hình chi tiết từng bước (Firebase Console, API Keys, OAuth 2.0, Firestore & Storage Security Rules, Firebase Hosting) trên máy tính tại **[Hướng dẫn triển khai EncyPass](https://encypass.web.app/deployment-guide)** hoặc trực tiếp trên điện thoại Android tại **[Hướng dẫn triển khai bằng Termux](https://encypass.web.app/deploy-termux)**.

---

## ⚠️ Lưu ý bảo mật quan trọng

- Hệ thống **TUYỆT ĐỐI KHÔNG** lưu trữ hay gửi *Mật khẩu chính (Master Password)* lên máy chủ.
- Nếu quên Mật khẩu chính, bạn sẽ **mất quyền truy cập vĩnh viễn** vào toàn bộ kho dữ liệu đã mã hóa. Hãy ghi nhớ thật kỹ hoặc lưu giữ mật khẩu này ở một nơi an toàn ngoại tuyến trước khi sử dụng.

---

## 📚 Tài liệu & Liên kết

- ℹ️ **Giới thiệu kiến trúc bảo mật:** [https://encypass.web.app/about](https://encypass.web.app/about)
- 📋 **Lịch sử cập nhật (Changelog):** [https://encypass.web.app/changelog](https://encypass.web.app/changelog)
- ❓ **Câu hỏi thường gặp (FAQ):** [https://encypass.web.app/faq](https://encypass.web.app/faq)
- 🔒 **Chính sách bảo mật:** [https://encypass.web.app/policy](https://encypass.web.app/policy)
- 📜 **Điều khoản dịch vụ:** [https://encypass.web.app/terms](https://encypass.web.app/terms)
- 👨‍💻 **Tác giả:** [Hoàng Đợi](https://encypass.web.app/author)

---

## 📄 Giấy phép (License)

Dự án được phát hành theo giấy phép mã nguồn mở **[MIT License](LICENSE)**. Bạn được tự do sử dụng, sao chép, chỉnh sửa và tự triển khai theo các điều khoản của giấy phép này.

---

# 🇺🇸 English Overview
## EncyPass – Password Manager

**EncyPass** is an open-source (**MIT License**) modern web application (**PWA**) that helps you store and manage your passwords securely with maximum privacy. Built on a **Zero-Knowledge** architecture, all your sensitive data is encrypted directly in your browser using the **Web Crypto API** before syncing to the cloud — ensuring that no one (not even the developer or server administrators) can read your information.

🌐 **Live App:** [https://encypass.web.app/?lang=en](https://encypass.web.app/?lang=en)  
📦 **Latest Release:** [GitHub Releases](https://github.com/encypass/encypass.github.io/releases/latest)  
📖 **Self-Hosting Guide (Desktop PC):** [https://encypass.web.app/deployment-guide?lang=en](https://encypass.web.app/deployment-guide?lang=en)  
📱 **Self-Hosting Guide (Termux / Android):** [https://encypass.web.app/deploy-termux?lang=en](https://encypass.web.app/deploy-termux?lang=en)

---

## ✨ Key Features

- 🔐 **Multi-Layer Zero-Knowledge Security:** End-to-end encryption using **AES-GCM 256-bit**, deriving encryption keys from your Master Password via **PBKDF2** (800,000 iterations) combined with a **Data Encryption Key (DEK)**; automatically wipes keys from memory (RAM) after 3 minutes of inactivity.
- 🌍 **Multi-Language Support:** Built-in 12 language packs (Tiếng Việt, English, 日本語, ไทย, 한국어, Français, Dansk, 中文, ភាសាខ្មែរ, ລາວ, हिन्दी, Русский), preserving your selected language even after logging out with 100% offline switching.
- 📶 **Offline-First Architecture:** Caches static assets via Service Worker and encrypted vault data via IndexedDB (paired with the Persistent Storage API). View, add, or edit passwords even without an internet connection, with automatic sync once you are back online.
- ☁️ **Cloud Sync & Backup:** Real-time synchronization via Cloud Firestore and encrypted backup management on Firebase Cloud Storage (view, download, and restore across devices).
- 📱 **Seamless Cross-Platform Experience:** Install directly onto the home screen on iOS, Android, and desktop for a smooth, native-like app experience.
- 🛠 **Built-in Toolkit:** High-strength random password generator, outdated password alerts, and local backup export/import (`EncyPass_*.json`) with schema validation.
- 🛡 **Anti Brute-Force Protection:** Automatically locks the vault and enforces server-synced cooldown timers via Firestore Security Rules after multiple failed Master Password attempts.

---

## 🛠 Tech Stack

- **Frontend:** HTML5, Vanilla JavaScript (ES6+ Modules), Tailwind CSS (local), Lucide Icons (local), strict Content-Security-Policy (CSP)
- **Backend & Database:** Firebase Authentication (Google Sign-In), Cloud Firestore, Firebase Cloud Storage, Firebase Hosting
- **PWA Platform:** Service Worker (`sw.js`), Web App Manifest (`manifest.webmanifest`)
- **Cryptography:** Web Crypto API (`PBKDF2-SHA256`, `AES-GCM 256-bit`)

---

## 🚀 Self-Hosting on Your Own Server

You can completely self-host and run EncyPass on your own personal Firebase account:

1. Download the latest source package from **[GitHub Releases](https://github.com/encypass/encypass.github.io/releases/latest)**.
2. Follow the step-by-step configuration instructions (Firebase Console, API Keys, OAuth 2.0, Firestore & Storage Security Rules, Firebase Hosting) on a computer in the **[EncyPass Deployment Guide](https://encypass.web.app/deployment-guide?lang=en)** or directly on an Android phone in the **[Deploy via Termux Guide](https://encypass.web.app/deploy-termux?lang=en)**.

---

## ⚠️ Important Security Notice

- The system **NEVER** stores or transmits your *Master Password* to any server.
- If you forget your Master Password, you will **permanently lose access** to your encrypted vault. Make sure to memorize it carefully or store a backup in a secure offline location before using the app.

---

## 📚 Documentation & Links

- ℹ️ **Security Architecture Overview:** [https://encypass.web.app/about?lang=en](https://encypass.web.app/about?lang=en)
- 📋 **Changelog:** [https://encypass.web.app/changelog?lang=en](https://encypass.web.app/changelog?lang=en)
- ❓ **Frequently Asked Questions (FAQ):** [https://encypass.web.app/faq?lang=en](https://encypass.web.app/faq?lang=en)
- 🔒 **Privacy Policy:** [https://encypass.web.app/policy?lang=en](https://encypass.web.app/policy?lang=en)
- 📜 **Terms of Service:** [https://encypass.web.app/terms?lang=en](https://encypass.web.app/terms?lang=en)
- 👨‍💻 **Author:** [Hoàng Đợi](https://encypass.web.app/author?lang=en)

---

## 📄 License

This project is licensed under the open-source **[MIT License](LICENSE)**. You are free to use, copy, modify, and self-host it under the terms of the MIT License.
