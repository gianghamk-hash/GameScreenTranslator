# GameScreenTranslator (Android)

Ứng dụng dịch màn hình game thời gian thực dành cho điện thoại và máy chơi game cầm tay chạy **Android 13 trở lên** (API 33–37). Hỗ trợ đa ngôn ngữ **Anh / Nhật / Trung / Hàn → Việt**, kết hợp **đa nhà cung cấp AI (Gemini, Groq, OpenRouter, DeepSeek)** với **Google ML Kit Offline** và **Từ điển game 0ms**.

---

## Tính năng chính (v3.5)

### 1. Động cơ dịch & OCR đa tầng
- **Đa ngôn ngữ (OCR + Dịch)**: Hỗ trợ trọn bộ **Tiếng Anh (EN)**, **Tiếng Nhật (JA)**, **Tiếng Trung (ZH)** và **Tiếng Hàn (KO)** sang tiếng Việt.
- **Đa nhà cung cấp AI + Dự phòng chéo chống 429**: Hỗ trợ **Gemini** (`gemini-3.5-flash-lite`), **Groq (~0.2s)**, **OpenRouter**, **DeepSeek**. Không giới hạn số API Key (dán mỗi dòng 1 Key để tự xoay vòng, Key chạm 429 tự nghỉ 35 giây, tự chuyển chéo giữa Gemini ↔ Groq và tự hạ xuống Offline ML Kit khi mất mạng).
- **3 chế độ dịch**: `Tự động (AI + Offline)`, `Chỉ AI`, `Chỉ Offline` (tích hợp tải/xóa gói ML Kit Offline có thanh tiến trình `%` + MB thực tế và từ điển game 220+ cụm `0ms`).
- **Tăng nét OCR (HD 75%)**: Nâng độ phân giải `VirtualDisplay` lên `75%` gốc kèm bộ lọc tăng tương phản `ColorMatrix` giúp đọc chuẩn chữ nhỏ và chữ Kanji/Hán.
- **AI Vision đọc ảnh trực tiếp (Gemini Vision)**: Gửi trực tiếp ảnh nén JPEG (~25–40KB) để Gemini vừa đọc vừa dịch các font pixel/nghệ thuật khó, tự khóa nhịp tối thiểu `1500ms` và nâng ngưỡng chịu rung nền bán trong suốt để chống đốt quota.
- **Trợ lý API Key tự động**: Nút **Lấy Key** mở thẳng trang tạo Key chính chủ, **tự phát hiện & gợi ý dán Key từ Clipboard** (`AIza...`, `gsk_...`, `sk-or-...`) khi quay lại app, kèm nút **Kiểm tra** đo độ trễ thật (`ms`).

### 2. Văn phong, Định dạng & Lọc thông minh
- **4 phong cách dịch + Nhớ ngữ cảnh 4 câu**: `RPG / Giả tưởng`, `Hành động / Hiện đại`, `Visual Novel`, `Sát nghĩa / Menu`, giữ xưng hô nhất quán.
- **Từ điển tên riêng & thay thế cố định (`A=B`)**: Giữ nguyên tên nhân vật/địa danh (vd: `Cloud, Midgar, Guild=Công hội`).
- **Tách dòng bảng chọn đáp án (`Choice Formatter`)**: Tự nhận diện danh sách 2–5 lựa chọn RPG/VN thành `1. / 2. / 3. ...` trên cả AI lẫn Offline.
- **Chế độ chữ dọc Nhật / Trung (`Vertical CJK`)**: Tự sắp xếp cột chữ OCR từ phải sang trái, trên xuống dưới.
- **Bộ lọc chữ rác HUD (`OCR Blacklist`)** & **Chống dịch lặp đa tầng**: Bỏ qua nhãn HUD (`SKIP, AUTO, LOG, MENU, FPS...`), so sánh pixel-diff trên luồng nền, Fuzzy Levenshtein và **LRU Cache 400 mục (`0ms`)**.

### 3. Giao diện phụ đề, Giọng đọc & Thao tác trong game
- **Phụ đề không nháy & Viền đen chuẩn rạp phim (`StrokeTextView`)**: Vị trí mặc định **Sát trên Eng-Sub (0% nháy)**, hỗ trợ **Đè kín Eng-Sub**, **Tự tiệp màu nền hộp thoại game**, **Phụ đề trong suốt viền đen không nền**, **Tự co chữ chống tràn** và **Tự ẩn phụ đề sau 1–15 giây**.
- **3 chế độ quét linh hoạt**:
  - **1 chạm nút `🎯`** (hoặc `⚡`): Khoanh lại vùng thoại (hoặc dịch ngay ở chế độ 0% nháy).
  - **Chạm đúp nút `🎯`**: Dịch toàn màn hình Menu / Kho đồ trong 1 lần gọi lô.
  - **Nhấn giữ nút `🎯`**: Mở Menu nhanh (Quét nhanh 1 vùng tạm không mất khung chính, AI Vision, Viền đen, Khóa vị trí nút `🎯`, Đọc thoại, Chữ dọc, Đổi ngôn ngữ, Đổi Profile, Lịch sử 50 câu thoại).
- **Nhớ vị trí nút `🎯`** theo tỷ lệ `%` màn hình qua các lần mở và khi xoay ngang/dọc.
- **Đọc phụ đề tiếng Việt Offline (`SubtitleSpeaker`)**: Miễn phí 0ms qua Android TTS, chọn giọng, nghe thử và chỉnh tốc độ `0.8x–1.8x`.

### 4. Tối ưu cho tay cầm, Handheld & Tự động hóa
- **Phím tắt tay cầm (`GamepadHotkeyService`)**: Gán `R3`, `L3`, `Select` dịch thoại hoặc dịch toàn màn hình không cản phím game.
- **Profile theo từng game + Tự đổi Profile + Tự tạm dừng ngoài game**: Lưu trọn bộ ngôn ngữ, vùng khoanh, văn phong, từ điển, HD OCR, AI Vision, Chữ dọc, Viền đen; liên kết với từng game/giả lập để tự đổi Profile khi mở game và tự tạm dừng (`💤`, 0% CPU) khi thoát ra màn hình chính/app khác.
- **Ô bật/tắt nhanh trên thanh trạng thái (`TranslatorTileService`)**: Bật/tắt dịch ngay từ Quick Settings.
- **Sao lưu & Khôi phục 1 chạm (`.json`)**: Xuất/Nhập toàn bộ API Key, cài đặt và Game Profiles để đồng bộ nhanh giữa điện thoại và máy handheld Android (và dùng chung được với bản PortMaster).
- **Ổn định nền & Tự cập nhật OTA**: Watchdog tự hồi phục `VirtualDisplay`, miễn tối ưu hóa pin, `CrashGuard` ghi log chẩn đoán, thống kê tốc độ & `%` tiết kiệm AI, và cập nhật OTA trực tiếp từ GitHub Releases có tự kiểm tra chữ ký APK.

---

## Yêu cầu hệ thống

- **Android 13 trở lên** (`minSdk = 33`, `targetSdk = 37`).
- Quyền cần cấp khi sử dụng: *Xuất hiện trên cùng (Overlay)*, *Chụp màn hình (MediaProjection)*, *Thông báo* và tùy chọn *Trợ năng (Accessibility)* cho phím tay cầm / tự đổi Profile.

---

## Cài đặt nhanh (APK)

1. Vào mục **Releases** bên phải repo và tải file `GameScreenTranslator-v*.apk` mới nhất.
2. Cài đặt APK trên máy Android 13+.
3. Mở app → **Dịch & AI** → bấm **Lấy Key** (hoặc tải gói **Offline**) → bấm **BẬT DỊCH** và khoanh vùng phụ đề trong game.

---

## Tự build & phát hành OTA tự động (GitHub Actions)

Workflow `.github/workflows/release.yml` sử dụng **JDK 21** và hỗ trợ ký số **Signed Release** cố định để các bản OTA cài đè giữ nguyên 100% dữ liệu.

### Cấu hình 4 Repository Secrets (làm 1 lần duy nhất)
Vào **Settings → Secrets and variables → Actions → Repository secrets** và thêm:

| Secret | Mô tả |
|---|---|
| `KEYSTORE_BASE64` | Chuỗi Base64 của file `release.jks` |
| `KEYSTORE_PASSWORD` | Mật khẩu Keystore |
| `KEY_ALIAS` | Tên alias của khóa ký (vd: `gametranslator`) |
| `KEY_PASSWORD` | Mật khẩu alias |

### Xuất bản phiên bản mới
Vào tab **Actions → Build & Release OTA APK → Run workflow**, nhập tag phiên bản (vd: `v3.5`). Workflow sẽ tự tăng `versionCode`, biên dịch **Signed Release APK** và đăng lên **GitHub Releases** để app trên máy tự phát hiện và cập nhật OTA.
