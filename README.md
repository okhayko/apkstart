# ApkStart

[Ngôn ngữ giao diện / Interface translations](docs/I18N.md) · 简体中文 / English / Português (Brasil) / Русский / Tiếng Việt / Español / 日本語 / 한국어

<p align="center"><img src="docs/images/logo.png" alt="Logo ApkStart" width="160" /></p>

[![CI](https://github.com/okhayko/apkstart/actions/workflows/ci.yml/badge.svg)](https://github.com/okhayko/apkstart/actions/workflows/ci.yml)
[![Release (bản gốc)](https://img.shields.io/github/v/release/RoutineMiku/apkstart?include_prereleases&sort=semver)](https://github.com/RoutineMiku/apkstart/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6.svg)](#)

**Trình chạy app Android trên Windows — cài và mở app Android tự nhiên như phần mềm Windows.**

> **Giao diện Tiếng Việt**: Vào **Cài đặt → Ngôn ngữ giao diện → Tiếng Việt** (đổi ngay lập tức, đã dịch đủ giao diện, thông báo lỗi, bộ cài Windows và sổ tay hướng dẫn `manual.vi.html`).

Ghi chú từ tác giả gốc: Dự án được phát triển miễn phí, mã nguồn mở, không quảng cáo, làm ngoài giờ rảnh rỗi nên vẫn đang hoàn thiện dần.

- 🖱️ **Bấm đúp file `.apk` là cài ngay**: Khi bật gắn đuôi `.apk`, chỉ cần bấm đúp file APK trong File Explorer để tự đọc thông tin → cài app → tạo biểu tượng ngoài Desktop, không cần mở màn hình giả lập rườm rà.
- 🧩 **Mỗi app một biểu tượng riêng**: Tự lấy biểu tượng từ bên trong file APK, chuyển thành file ICO nhiều kích thước; bấm đúp ngoài Desktop là mở thẳng app như phần mềm Windows.
- 🪟 **Mỗi app là một cửa sổ riêng**: Runtime Android chạy ở chế độ có cửa sổ (chế độ ẩn hoàn toàn không xuất VSYNC nên màn hình bị trống). ApkStart tự đổi tiêu đề, thay biểu tượng thật của app và canh tỷ lệ dọc chuẩn; chế độ **Toàn màn hình** kéo cao hết màn hình và căn giữa, còn **Cửa sổ** cho kéo thả, đổi cỡ và nhớ kích thước riêng theo từng app.
- 🔍 **Tìm được trong Windows Search**: Sau khi cài sẽ tạo shortcut ở cả Desktop và Start Menu (`Programs\ApkStart\`), gõ tên app trong Start là mở ngay, thanh Taskbar nhóm riêng theo từng app.
- 📁 **Chia sẻ file hai chiều**: Thư mục `%USERPROFILE%\ApkStartShared` trên Windows đồng bộ liên tục với `/sdcard/ApkStartShared` trong Android, lưu file ở Android là thấy ngay trên máy tính.
- 🪶 **Siêu nhẹ**: Phần vỏ không dùng thêm thư viện nặng bên ngoài (đến cả phần đọc ZIP / PNG / ICO / AXML cũng tự viết tay), tự bật runtime khi cần và tự nghỉ khi rảnh; hoặc dùng chung runtime Android có sẵn mà không tốn thêm dung lượng.

![Màn hình chính](docs/images/app.png)

```
┌────────────────────────────────────────────────────────────┐
│  Biểu tượng Desktop (shortcut .lnk dùng icon thật của app) │
│      │  Bấm đúp                                            │
│      ▼                                                     │
│  ApkStart.exe --launch <tên-gói>                           │
│      │  Runtime chưa chạy? → Tự bật (Android Emulator API34)│
│      ▼                                                     │
│  Mở đúng cổng LAUNCHER hệ thống (không đoán bừa Activity)  │
│      │  Theo dõi 18 giây, tự mở lại / đặt lại / cấp quyền  │
│      ▼                                                     │
│  Cửa sổ giả lập = Cửa sổ app (đổi tên, đổi icon, canh cỡ)  │
└────────────────────────────────────────────────────────────┘
```

## Tải về dùng ngay (không cần tự build)

Có thể tải bản phát hành từ repo gốc (hai nguồn giống hệt nhau):

- GitHub (bản gốc): [github.com/RoutineMiku/apkstart/releases](https://github.com/RoutineMiku/apkstart/releases)
- Gitee (bản gốc): [gitee.com/daily-miku/apkstart/releases](https://gitee.com/daily-miku/apkstart/releases)

Các dạng bản cài (cùng tính năng và số phiên bản):

| Dạng bản cài | Tên file | Khi nào nên chọn |
|---|---|---|
| Bản Microsoft Store | `ApkStart_<4-số-phiên-bản>_x64.msix` | Cài từ Microsoft Store. Gói sẵn toàn bộ runtime Android, không cần tải thêm; tự cập nhật qua Store |
| Bản chạy liền đầy đủ | `ApkStart-v*-win64-full.zip` (~830 MB, giải nén ~1.3 GB) | **Không muốn cài, không muốn chờ tải**: giải nén là chạy, có sẵn cả runtime (emulator + image hệ thống) |
| Bản cài đặt EXE | `ApkStart-v*-Setup.exe` (~1.3 GB) | Muốn có bộ cài chuẩn, shortcut Desktop / Start Menu và mục gỡ cài đặt |
| Bản chạy liền gọn nhẹ | `ApkStart-v*-win64-portable.zip` (96 MiB, giải nén ~227 MB) | Muốn tải nhanh để thử trước, lần mở đầu mới tự tải runtime từ mạng |

> Mọi bản `ApkStart.exe` đều được gắn **biểu tượng và thông tin phiên bản riêng** (FileDescription = `ApkStart`,
> CompanyName = `RoutineMiku`, phiên bản đồng bộ theo `package.json`), không còn dùng icon mặc định của Electron.
> Khi tự đóng gói từ mã nguồn: `npm run pack` (bản gọn) / `npm run pack:full` (bản đầy đủ) / `npm run build:msix` (gói Store).

### Cách làm màn hình khớp tỷ lệ, không viền đen

**Hướng khung hình vật lý** của giả lập (`hw.lcd.width/height`) quyết định hình dạng thật của màn hình Android. Nếu hướng khung hình lệch với thuộc tính `screenOrientation` mà app khai báo, Android sẽ ép app vào một dải hẹp ở giữa kèm viền đen hai bên — dù có kéo cửa sổ hay đổi `wm size` cũng không lấp đầy được (chi tiết xem ghi chú trong `src/core/apk.js`).

Vì vậy, khi cài APK, ApkStart **đọc sẵn `AndroidManifest.xml` ngay trên máy** để xác định app mặc định nằm ngang hay dọc (ưu tiên Activity mở chính; app xoay tự do `sensor` / `fullSensor` sẽ hỏi lại Android ở lần chạy đầu), lưu vào `apps.json` để chọn đúng khung hình khi mở:

- App màn hình dọc (như Hongguo Short Drama) → khung dọc 720×1280, đứng thẳng, kín màn hình, mật độ 190 dpi (`sw606dp`) giúp hiện bố cục máy tính bảng;
- App màn hình ngang → khung ngang 1280×720, nằm ngang chuẩn, kín màn hình.

Chỉ lần nào chuyển giữa app dọc và app ngang thì runtime Android mới cần khởi động lại (khoảng 40 giây, thanh tiêu đề sẽ báo rõ); mở tiếp các app cùng hướng sau đó sẽ vào ngay tức thì. Nút xoay trên thanh tiêu đề sẽ **nhớ riêng** hướng xoay của app đó (không ảnh hưởng app khác), hoặc bạn chỉnh cố định trong **Cài đặt → Cửa sổ app → Hướng màn hình**.

Bố cục giao diện phụ thuộc vào mật độ logic: chiều rộng 720 ở 190 dpi cho ra **606 dp**, vượt mốc 600 dp của máy tính bảng Android nên hiện giao diện chia cột gọn gàng (mặc định 320 dpi của image gốc chỉ được 360 dp kiểu điện thoại). Tùy chọn **Bố cục máy tính bảng** mặc định bật sẵn trong Cài đặt; tắt đi sẽ về kiểu điện thoại chữ to hơn.

### Cập nhật trực tuyến (tự chọn máy chủ nhanh nhất)

Vào **Cài đặt → Cập nhật phần mềm → Kiểm tra cập nhật**, hoặc bấm chuột phải biểu tượng khay hệ thống → **Kiểm tra cập nhật**. Có bản mới chỉ cần bấm **Cập nhật ngay**.

- Bản cài đặt EXE sẽ tải `ApkStart-v*-Setup.exe` và tự cài đè êm;
- Bản gọn nhẹ tải `ApkStart-v*-win64-portable.zip`, giải nén đè vào **thư mục chạy app** — còn thư mục runtime (`%APPDATA%\apkstart\runtime`), app đã cài và bản lưu nhanh nằm tách riêng nên không bị mất dữ liệu;
- Việc thay file do một script PowerShell riêng lo (chờ app chính đóng → chép đè → mở lại), **không hiện hộp thoại bắt tự tắt app** và không làm sót cửa sổ giả lập.

Mỗi lần cập nhật đều đo tốc độ thật để chọn nguồn tốt nhất:

1. Hỏi đồng thời phiên bản mới nhất trên GitHub và Gitee, lấy bản mới hơn (một nguồn chậm hay bị chặn không làm hỏng nguồn kia);
2. Xếp danh sách địa chỉ tải (tải thẳng GitHub / Gitee / link gương tăng tốc), tải thử 256 KB ở mỗi nguồn và chỉ tính tốc độ sau khi nhận byte đầu tiên;
3. Xếp theo tốc độ thực tế, chia luồng tải song song từ nguồn nhanh nhất; nếu đứt giữa chừng tự chuyển sang nguồn kế tiếp.

Trong Cài đặt có mục **Nguồn tải & cập nhật** cho phép ép dùng một nguồn cố định (hữu ích khi mạng công ty chặn tên miền), tắt gương công cộng hoặc tự nhập địa chỉ gương riêng. Gói portable dùng 7-Zip deflate (`-mx=9`) nén xuống còn **95.0 MB** nên nằm gọn trong giới hạn 100 MB của Gitee thành 1 file duy nhất, không cần cắt nhiều phần như trước.

Cả hai kho phát hành đều mở công khai, không cần điền token (trừ khi Gitee giới hạn lượt tải trả mã 403/429 mới cần thêm token chỉ đọc trong Cài đặt).

**Các tính năng mặc định bật sẵn** (không cần chỉnh tay):

- Tự chạy cùng Windows, thu gọn dưới khay hệ thống; bấm đúp shortcut ngoài Desktop để mở thẳng app.
- Cài APK xong tự tạo cả **shortcut Desktop + Start Menu**, gõ tên app trong Windows Search là thấy; shortcut bị thiếu từ bản cũ sẽ tự tạo bù khi mở app.
- Cửa sổ app hiển thị trực tiếp (không qua stream màn hình): chế độ **Toàn màn hình** kéo cao kín màn hình và căn giữa giữ đúng tỷ lệ; chế độ **Cửa sổ** giữ khung đứng, kéo đổi cỡ tự do và nhớ riêng từng app. Nhấn `F11` hoặc chuột phải khay hệ thống để đổi nhanh.
- Tự cấp quyền cơ bản cho app mới cài để không bị kẹt hộp thoại xin quyền; nếu app bị văng khi mở sẽ tự thử lại hoặc tự đặt lại dữ liệu app khi cần.
- **Dùng thẳng mạng máy tính**: Android đi qua NAT của QEMU trên card mạng thật của Windows, **không cài thêm card mạng ảo hay switch ảo**, không cần driver mạng và không cần chỉnh cấu hình mạng Windows.

## Trang Cài đặt: chia nhóm rõ ràng, tìm kiếm nhanh

Từ bản 0.6.0, trang Cài đặt được chia thành 8 nhóm bên cột trái:

| Nhóm | Nội dung bên trong |
|---|---|
| Chung & cài app | Runtime & môi trường, cài tự động, mở cùng Windows, dung lượng & dọn dẹp |
| Hiển thị & cửa sổ | Kiểu hiển thị, tự toàn màn hình, hướng màn hình, tự xoay, bố cục máy tính bảng, kiểu cửa sổ, cài đặt Android |
| Điều khiển & nhập liệu | Phím chuột, gán phím bàn phím (tay cầm chơi game) |
| Tốc độ & bộ nhớ | Mức dùng tài nguyên, chất lượng hình, phân vùng dữ liệu, ngôn ngữ Android, bộ gõ, bản lưu nhanh, mở sẵn khi bật máy, tham số nâng cao |
| Mạng & tải xuống | Nguồn cập nhật & tải về, gương tăng tốc công cộng, số luồng tải |
| Kiểm tra & sửa lỗi | Kiểm tra máy & tự chỉnh, driver & bản vá tương thích, tự kiểm tra lỗi thông minh |
| Tích hợp & file | Shortcut Desktop & app, chia sẻ file hai chiều, gắn vào Windows |
| Cập nhật & giới thiệu | Cập nhật phần mềm, giới thiệu |

Ô tìm kiếm ở trên cùng cho phép gõ từ khóa như `ngang`, `RAM`, `proxy` để lọc kết quả **xuyên suốt cả 8 nhóm**. App cũng nhớ nhóm bạn mở gần nhất để lần sau quay lại đúng chỗ cũ.

## Tự kiểm tra lỗi thông minh (Auto Debug)

Vào **Cài đặt → Kiểm tra & sửa lỗi → Tự kiểm tra lỗi thông minh**. Hệ thống chạy ngầm định kỳ và gom lỗi theo nhóm:

- **Runtime Android**: nguyên nhân mở lỗi lần trước, kẹt lúc khởi động, file khóa còn sót, tiến chạy giả lập bị treo ngầm, bản lưu nhanh bị rỗng, chưa bật tăng tốc phần cứng
- **Kết nối thiết bị**: ADB chưa được cho phép (hộp thoại "Cho phép gỡ lỗi USB?" trên Android chưa được bấm), máy ngoại tuyến, runtime đang chạy nhưng ADB không thấy thiết bị
- **Lưu trữ**: dung lượng ổ đĩa sắp đầy, kích thước phân vùng dữ liệu thực tế lệch cấu hình (do đĩa sai khác chặn tăng dung lượng), thư mục chia sẻ không ghi được
- **Cài đặt**: hướng màn hình xung đột với khung hình vật lý, bật tự toàn màn hình khi dùng cửa sổ tách rời
- **Mạng / File log**: bên Android mất mạng, nguồn tải không thông, lỗi mới ghi trong file log

Mỗi mục lỗi đều có nút xử lý ngay (mở lại runtime, xóa file khóa, tắt giả lập treo, hủy bản lưu hỏng, dọn ổ đĩa, đặt lại mạng Android…) rồi tự kiểm tra lại.

Hai nguyên tắc hoạt động: **không báo nhầm khi chưa đọc được trạng thái** (chỉ ghi nhận "chưa rõ" thay vì đoán mò), và **chỉ nhắc 1 lần khi xuất hiện lỗi mới** (không làm phiền lặp lại). Mặc định kiểm tra 10 phút/lần, có thể tắt hoặc đổi chu kỳ ngay trên trang đó.

## Tự build từ mã nguồn

```powershell
# 1. Cài các gói phụ thuộc (bao gồm Electron)
npm install

# 2. Chạy app và thiết lập runtime Android (tự tải adb / Android Emulator / image hệ thống lần đầu)
npm start

# 3. (Tùy chọn) Gắn bấm đúp file .apk để cài thẳng
npm run assoc:on

# 4. Đóng gói bản chạy liền gọn nhẹ (không cần cài, mang đi đâu cũng chạy)
npm run pack
# File tạo ra: dist/ApkStart-win64-portable/ApkStart.exe

# 5. Nén thành file zip để phát hành (nên dùng script này thay cho Compress-Archive để giảm ~5 MB)
node build/zip.js dist/ApkStart-win64-portable ApkStart-win64-portable.zip
```

### Đóng gói file EXE cài đặt trọn bộ (gói sẵn runtime, không cần mạng sau khi cài)

Nếu muốn gửi cho người khác 1 file cài duy nhất để cài xong là chạy ngay không cần tải thêm:

```powershell
# Chuẩn bị runtime để đóng gói (nén system.img bằng xz/LZMA2 từ 3.1 GB xuống ~1.1 GB;
# lược bỏ thành phần thừa của emulator như QEMU arm64, Vulkan, gói ngôn ngữ thừa, công cụ VR)
npm run runtime

# Đóng gói file cài đặt EXE (NSIS, cài vào thư mục người dùng hiện tại)
npm run build:exe
# File tạo ra: dist/release/ApkStart-<phiên-bản>-Setup.exe
```

Dung lượng thực tế: Electron ~180 MB, emulator sau khi thu gọn ~480 MB, image hệ thống nén xz ~1.1 GB, tổng file cài đặt khoảng ~1.32 GB (nhẹ hơn ~490 MB so với nén gzip). Phần `system.img` là lõi hệ điều hành Android có khóa kiểm tra toàn vẹn verity nên không thể cắt bớt GMS từ bên ngoài.

Lần đầu mở app, file image xz được giải nén vào `%APPDATA%\apkstart\system-images` (~20 giây, làm 1 lần duy nhất) rồi dùng lại về sau. Dữ liệu AVD và app đã cài nằm cố định tại `%APPDATA%\apkstart\avd`, nên đổi thư mục bản chạy liền cũng không mất dữ liệu.

## Về runtime Android: tự chủ hoàn toàn, không phụ thuộc giả lập khác

ApkStart là dự án **tự quản lý runtime** (`%APPDATA%\apkstart\runtime`). Bản gọn nhẹ ưu tiên tải gói runtime tổng hợp (`ApkStart-runtime-*.zip`) từ GitHub Release của bản gốc, nếu không có sẽ tự tải từ nguồn chính thức của Google:

| Thành phần | Nguồn tải | Dung lượng | Vai trò |
|---|---|---|---|
| `adb` (platform-tools) | `dl.google.com` chính thức | ~8 MB | Cài đặt, mở app, đồng bộ file |
| Android Emulator | `dl.google.com` chính thức (tải 8 luồng) | ~440 MB | Bộ chạy máy ảo (kèm giả lập thiết bị & dựng hình GPU) |
| Image Android 14 đa năng (Google Play x86_64) | `dl.google.com` chính thức | Gốc ~3.1 GB (nén xz ~1.1 GB) | Chạy cả app x86, app chỉ có thư viện ARM và dịch vụ Google |
| Driver AEHD (tùy chọn) | `dl.google.com` chính thức | ~0.2 MB | Tăng tốc phần cứng (hoặc dùng tính năng WHPX có sẵn của Windows) |

Lần đầu mở, màn hình thiết lập sẽ tự tải và bật máy lần đầu tự động:
1. Tải `adb`, engine emulator và image hệ thống;
2. Cài xong tự khởi động sẵn, sau đó chỉ cần bấm đúp icon app ngoài Desktop là chạy.

![Trình hướng dẫn cài đặt runtime](docs/images/setup.png)

**Tự thích nghi theo cấu hình máy**

- Không có tăng tốc phần cứng sẽ tự lùi về chạy bằng CPU; nếu mở lỗi sẽ tự thử tối đa 4 bộ tham số (cách dựng hình → kiểu tăng tốc → mức RAM / mở lại từ đầu).
- Tự chọn cờ `-gpu` theo phiên bản emulator (`software` cho bản 37.x, `swiftshader_indirect` cho bản cũ).
- Tự tính RAM / số nhân CPU theo máy (2–4 GB / 2–4 nhân), giảm phân vùng dữ liệu mặc định từ 16 GB xuống 4 GB, tự chọn cổng trống, tự đổi đường dẫn có dấu sang tên ngắn 8.3 (nếu bật) và tự dọn file khóa AVD.
- Thông báo lỗi đã Việt hóa kèm gợi ý sửa; có nút **Xuất báo cáo lỗi** trong Cài đặt.
- Tải file lớn mặc định **chia 8 luồng + tải tiếp khi đứt mạng**, tự lùi về 1 luồng nếu máy chủ không hỗ trợ Range.
- **Tách biệt hoàn toàn với giả lập khác**: ApkStart không dò, không đụng vào MuMu / LDPlayer / BlueStacks / WSA nếu máy bạn đang cài sẵn.
- **Kiểm tra máy & tự chỉnh**: kiểm tra ảo hóa CPU (VT-x / SVM), Windows Hypervisor Platform, card màn hình, VRAM, RAM và bản Windows; phần nào tự chỉnh được sẽ lưu sẵn thành cấu hình tối ưu, phần nào cần quyền Admin có nút bấm, phần nào phải bật trong BIOS sẽ chỉ rõ cách làm (xem [docs/preflight.md](docs/preflight.md)).
- **Bản vá tương thích (Driver JSON)**: cho phép nhập/xuất file JSON chỉnh tham số mở cho máy dùng card cũ hoặc lỗi driver cụ thể; chỉ sửa danh sách tham số cho phép, không chạy mã lạ (xem [docs/drivers.md](docs/drivers.md)).

**Chạy gọn nhẹ kiểu container**

- **Lớp hệ thống chỉ đọc**: `system-images/` dùng chung một bản cho cả máy.
- **Lớp ghi mỏng & bản lưu nhanh**: lưu sai khác dữ liệu người dùng và chụp RAM thành bản lưu nhanh khi tắt app cuối cùng, lần sau mở lên tiếp nối trạng thái cũ thay vì bật từ đầu.
- **Mở sẵn khi bật máy (mặc định bật)**: vừa mở ApkStart là khởi động ngầm sẵn Android để bấm app là mở ngay; tốn khoảng ~1 GB RAM khi rảnh (tắt được trong Cài đặt).
- **Tăng tốc khởi động từ đầu**: lưu cache kết quả kiểm tra tăng tốc, bỏ quét thừa qua `wmic`, gộp lệnh chuẩn bị bên Android thành 1 lượt ADB giúp rút ngắn 5–10 giây mỗi lần bật.
- **Tự tạo phân vùng `/data`**: tự dựng ext4 chuẩn (block 4 KB, hỗ trợ mã hóa file `ENCRYPT` và nhãn SELinux `ext_attr`) rồi mở rộng bằng `qemu-img` + `resize2fs`, tránh lỗi kẹt recovery khi chạy thẳng `emulator.exe`. Đo thực tế: bật từ đầu ~23 giây, dùng bản lưu nhanh ~10 giây.
- **Kiểm tra toàn vẹn bản lưu nhanh**: tự nhận cả `ram.bin` (emulator mới) và `ram.img` (bản cũ), chỉ dọn các bản lưu rỗng hỏng vài chục byte.
- **Ẩn hoàn toàn cửa sổ đen console**: chặn sẵn cửa sổ `conhost.exe` của QEMU và `netsimd` ngay trước lúc bật giả lập.
- **Chỉ hiện cửa sổ app**: cửa sổ gốc của emulator luôn được ẩn hoặc ghép vào cửa sổ app bằng `SetParent`, tránh bật nhầm cửa sổ đen ra Desktop khi đóng app.
- **Tải bổ sung khi cần & hỗ trợ gói tách**: tự cài nhiều phần với `.apks` / `.xapk` qua `install-multiple`; có tùy chọn dọn image cũ, bản lưu nhanh và file khóa trong Cài đặt.

## Cấu trúc thư mục

```
apkstart/
├─ src/
│  ├─ main.js              Nhân chính Electron: cửa sổ / khay hệ thống / đơn thể / CLI / IPC
│  ├─ preload.js           Cầu nối an toàn giữa nhân chính và giao diện
│  ├─ ui/                  Giao diện (HTML/CSS/JS thuần, kèm sổ tay manual.vi.html)
│  ├─ i18n/                Từ điển dịch theo chuỗi gốc (có sẵn vi.json đầy đủ)
│  ├─ locales/             Danh mục thông báo theo mã khóa (có sẵn vi.json 1.422 khóa)
│  └─ core/
│     ├─ zip.js            Trình đọc ZIP gọn nhẹ (giải nén theo nhu cầu)
│     ├─ axml.js           Đọc XML nhị phân của Android
│     ├─ arsc.js           Đọc bảng tài nguyên resources.arsc (tên app / đường dẫn icon)
│     ├─ apk.js            Đọc thông tin APK: tên gói / phiên bản / Activity / icon / ABI
│     ├─ png.js            Mã hóa PNG và vẽ icon app
│     ├─ shortcut.js       Tạo icon ICO nhiều cỡ + shortcut .lnk
│     ├─ assoc.js          Gắn đuôi file .apk (HKCU, không cần quyền Admin)
│     ├─ adb.js            Giao tiếp ADB (cài / mở / đồng bộ / chụp màn hình / …)
│     ├─ engine.js         Quản lý runtime: dò cấu hình / bật tắt giả lập / nghỉ khi rảnh
│     ├─ sharer.js         Đồng bộ hai chiều thư mục chia sẻ Windows ↔ Android
│     ├─ installer.js      Luồng cài đặt APK
│     └─ store.js          Lưu danh sách app và cài đặt người dùng
├─ engine/                 Thư mục tải runtime (emulator / system-images / platform-tools)
├─ tools/platform-tools/   Chỗ đặt ADB rời
├─ test/                   Kiểm thử đơn vị + kiểm thử Electron + kiểm tra giao diện đa ngôn ngữ
├─ build/                  Script đóng gói, tài nguyên Store và cấu hình bộ cài NSIS
└─ scripts/assoc.js        Lệnh bật/tắt gắn đuôi .apk
```

## Dòng lệnh (CLI)

```
ApkStart.exe                      Mở màn hình chính
ApkStart.exe <đường-dẫn\app.apk>  Cài đặt file APK
ApkStart.exe --launch <tên-gói>   Mở thẳng app (shortcut Desktop dùng cờ này)
```

## Kiểm thử (Test)

```powershell
npm test                                   # Toàn bộ kiểm thử Node + kiểm thử luồng engine (không cần mạng)
npm run test:i18n                          # Kiểm tra đủ khóa & placeholder cho 5 bộ ngôn ngữ chính
npm run i18n:check                         # Kiểm tra nhất quán từ điển i18n
npm run test:i18n:ui                       # Mở Electron kiểm tra chuyển 8 ngôn ngữ, không tràn giao diện
npm run test:boot                          # Thử khởi động QEMU thật bằng image Alpine 61 MB
npm run selftest                           # Tự kiểm tra sau khi cài xong Android: cài → mở → chụp hình → chia sẻ file
electron test/electron-integration.js      # Kiểm thử tạo ICO và shortcut .lnk
electron . --smoke test\shot.png           # Mở app và chụp ảnh màn hình giao diện
```

Lệnh `npm run selftest` dùng để kiểm tra tổng thể sau khi đã thiết lập xong Android — tự kiểm tra kết nối ADB, bản Android, chế độ cửa sổ tự do và đồng bộ hai chiều (thêm `--apk app.apk` để thử trọn quy trình cài và mở app).

## Những giới hạn thực tế

- **Không tự viết hypervisor từ con số 0**: Dự án đứng trên nền AOSP / QEMU / ADB và tập trung tối ưu trải nghiệm mở app như phần mềm Windows.
- **Thư mục chia sẻ dùng đồng bộ thay vì gắn ổ trực tiếp**: Do Windows không mount thẳng NTFS vào Android khi chưa có quyền đặc biệt, app dùng cơ chế đồng bộ hai chiều liên tục.
- **App chỉ có thư viện ARM (ARM-only)**: Bật **Chế độ tương thích ARM** trong Cài đặt để dùng **Android 14 (API 34) Google Play** (có sẵn bộ dịch mã `ndk_translation` mới), chạy được cả các app chỉ biên dịch cho ARM. Một số app kiểm tra chống giả lập quá gắt (đòi cảm biến thật / baseband) vẫn có thể bị chặn; khi lỗi ApkStart sẽ hiện thông báo hướng dẫn bằng tiếng Việt.

| Chạy app ARM ở chế độ tương thích (Android 14 · Tăng tốc AEHD) |
|:---:|
| ![App chạy ở chế độ tương thích trên ApkStart](docs/images/compat-hongguo-playing.png) |

### Cách xử lý khi báo "Chưa bật tăng tốc phần cứng"

Trên Windows, giả lập Android có 2 cách tăng tốc:

| Cách | Là gì | Khi nào cần quyền Admin | Có cần khởi động lại máy không |
|---|---|---|---|
| **WHPX** | Tính năng có sẵn của Windows ("Windows Hypervisor Platform") | Lúc bật tính năng | Có |
| **AEHD** | Driver nhân do Google phát hành | Lúc cài driver | Không |

- **Bản cài đặt EXE / Bản chạy liền**: Vào **Cài đặt → Kiểm tra & sửa lỗi**, bấm **Sửa** cạnh mục báo chưa bật tăng tốc phần cứng — app sẽ xin quyền UAC để tự bật WHPX, nếu máy không hỗ trợ sẽ tự chuyển sang cài driver AEHD.
- **Bản Microsoft Store (MSIX)**: App từ Store không tự xin quyền Admin được, nên nút **Sửa** sẽ mở bảng **Turn Windows features on or off**; bạn chỉ cần tick **Windows Hypervisor Platform**, bấm OK rồi **khởi động lại máy**.

  Hoặc tự chạy bằng PowerShell (quyền Administrator):

  ```powershell
  dism /online /enable-feature /featurename:HypervisorPlatform /all /norestart
  dism /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
  ```

> Lưu ý đừng chỉ bật mỗi `Virtual Machine Platform` (cái đó của WSL2); giả lập cần **Windows Hypervisor Platform** (`HypervisorPlatform`). Nếu máy không có tăng tốc vẫn chạy được bằng CPU thuần, chỉ là lúc bật máy ảo sẽ mất vài phút.

### Cách xử lý khi shortcut ngoài Desktop bị mất hoặc sai biểu tượng

Mỗi app cài xong đều lưu icon riêng tại `%APPDATA%\apkstart\icons\<tên-gói>.ico`. Nếu thấy shortcut đổi thành icon của ApkStart hoặc bị trắng (thường do di chuyển thư mục bản chạy liền sang chỗ khác):

1. Vào **Cài đặt → Tích hợp & file → Tạo lại shortcut** (tạo lại đầy đủ shortcut ở Desktop và Start Menu kèm icon và định danh Taskbar);
2. Nếu vẫn lỗi, xóa shortcut cũ rồi chuột phải vào app trong ApkStart chọn tạo lại shortcut hoặc cài lại APK.

> Mỗi shortcut mang mã `AppUserModelID` riêng nên khi ghim lên Taskbar, nút app sẽ đứng tách biệt và giữ đúng icon của app đó.

### Vì sao gõ `adb devices` ở máy lại không thấy thiết bị của ApkStart

Dịch vụ ADB của ApkStart chạy ở **cổng riêng 5044**, tách biệt hoàn toàn với cổng mặc định `5037` của Windows để không đụng độ với Android Studio hay `scrcpy`.

Muốn kết nối bằng dòng lệnh:

```powershell
$env:ANDROID_ADB_SERVER_PORT = 5044
adb devices              # Sẽ thấy emulator-5554
```

⚠️ **Không** chạy tay `adb connect` vào cổng `5555`: image Google Play sẽ bật hộp thoại hệ thống "Cho phép gỡ lỗi USB?" che ngay lên màn hình app đang chạy.

## Tác giả & Bản Việt hóa

- **Tác giả gốc**: **RoutineMiku** — GitHub: <https://github.com/RoutineMiku/apkstart>
- **Kho lưu trữ & bản Việt hóa này**: <https://github.com/okhayko/apkstart>

<p align="center"><img src="docs/images/brand.png" alt="Thông tin tác giả gốc và mã QR" width="560" /></p>

<p align="center"><i>Powered by <b>RoutineMiku</b></i></p>

## Đóng góp

Hoan nghênh mọi Issue và Pull Request. Phần vỏ Electron giữ nguyên nguyên tắc không phụ thuộc thư viện ngoài nặng; trước khi gửi PR hãy chạy `npm test` (xem thêm [CONTRIBUTING.md](CONTRIBUTING.md)).

## Giấy phép

Phát hành theo giấy phép [MIT](LICENSE). Gói phát hành chỉ chứa mã nguồn ApkStart và runtime Electron, không phân phối sẵn file image Android, file nhị phân QEMU hay thành phần của Google — các thành phần này được tải trực tiếp từ nguồn chính thức ở lần chạy đầu tiên và tuân theo điều khoản riêng của từng bên.
