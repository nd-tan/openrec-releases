# Nhật ký thay đổi (Changelog)

Mọi thay đổi đáng chú ý của OpenRec được ghi ở đây. Định dạng theo
[Keep a Changelog](https://keepachangelog.com/vi/1.1.0/), số phiên bản theo
[Semantic Versioning](https://semver.org/lang/vi/): `MAJOR.MINOR.PATCH`.

- **MINOR** (0.x.0): có tính năng mới.
- **PATCH** (0.0.x): chỉ sửa lỗi hoặc chỉnh nhỏ.
- Mỗi bản phát hành có một git tag `vX.Y.Z`, một Release trên GitHub và bộ cài
  `OpenRec_X.Y.Z_x64-setup.exe`. Số phiên bản trong app (góc dưới thanh bên), trong bộ cài,
  trong tag và trong file này luôn trùng nhau.

Cách viết: ghi thay đổi mới vào mục **[Chưa phát hành]**. Khi chạy
`scripts/release.ps1 -Bump minor -Title "…"`, mục này được đổi thành
`## [X.Y.Z] - ngày - Tiêu đề`.

## [Chưa phát hành]

## [0.4.0] - 2026-12-09 - Quay nhiều ứng dụng cùng lúc

Bản này cho phép **chỉ quay một số ứng dụng được chọn** thay vì cả màn hình, và bắt đầu
đánh số phiên bản cho mọi bản build.

### Thêm mới
- **Chế độ quay "Selected apps" (quay nhiều ứng dụng cùng lúc).**
  - Danh sách các ứng dụng đang chạy hiện dạng checkbox, mỗi dòng là một chương trình (gom theo
    file `.exe`), kèm tiêu đề cửa sổ hoặc số cửa sổ đang mở. Tick được nhiều app một lúc.
  - Chỉ phần cửa sổ của các app đã tick xuất hiện trong video. Phần còn lại của màn hình
    (desktop, taskbar, app khác) bị **che đen** hoặc **làm mờ**, chọn ở mục "Everything else".
  - Video có kích thước bằng cả màn hình, nên kéo, di chuyển, phóng to cửa sổ trong lúc quay
    vẫn được ghi đúng vị trí.
  - Tính theo thứ tự chồng cửa sổ, cập nhật khoảng 30 lần mỗi giây: app khác đè lên app đã
    chọn thì phần bị đè cũng bị che, tránh lộ nội dung ngoài ý muốn.
  - Danh sách tự làm mới mỗi 5 giây hoặc bấm nút ↻. App đã tick mà đang tắt vẫn được giữ lại
    với nhãn "not running", mở app lên là được quay ngay.
- **Mọi cửa sổ bật lên từ app đã chọn cũng được quay**, không cần tick thêm:
  - cửa sổ chính, cửa sổ mới, popup, hộp thoại (Mở/Lưu file, Cài đặt…), menu chuột phải,
    tooltip của app đó;
  - app chạy nhiều tiến trình như Chrome, Edge, Microsoft Teams được nhận đầy đủ;
  - cửa sổ của **chương trình con** do app đã chọn khởi chạy, kể cả khi đó là một file `.exe`
    khác (nhận ra trong vòng 1 giây sau khi chương trình con mở);
  - cửa sổ phụ gắn với cửa sổ của app đã chọn (ví dụ hộp thoại do tiến trình khác hiển thị).
- **Số phiên bản** hiển thị ở góc dưới thanh bên trái của app (ví dụ `v0.4.0`).

### Thay đổi
- Chế độ quay một cửa sổ cũ đổi tên thành **Single window**. Các chế độ hiện có: Full screen,
  Selected apps, Single window, Screen region.
- Danh sách app chiếm cả chiều ngang khung Capture để dễ đọc tên.

### Sửa lỗi
- File cài đặt `settings.json` được sửa tay bằng Notepad/PowerShell (lưu dạng UTF-8 có BOM)
  trước đây bị coi là hỏng và toàn bộ cài đặt bị đặt lại về mặc định. Nay đọc bình thường.

### Cách dùng
1. Dashboard → **Mode: Selected apps**, chọn **Display** (màn hình) muốn quay.
2. Tick các app cần quay trong danh sách "Apps to record".
3. Chọn **Everything else**: Hidden (black) hoặc Blurred.
4. Bấm **Start** (hoặc F9).

### Hiệu năng (đo trên máy phát triển, 1920×1080, 30 fps, chế độ làm mờ)
- Ghi 65 giây: 0 frame rớt, CPU khoảng 0,6–0,9%, RAM khoảng 160 MB. Việc che và làm mờ chạy
  hoàn toàn trên GPU.

### Hạn chế đã biết
- Phần app đã chọn bị một app khác (không được chọn) đè lên cũng bị che.
- Mỗi lần chỉ quay một màn hình; app đã chọn nằm ở màn hình khác sẽ không có trong video.
- App chạy bằng quyền Administrator có thể cần chạy OpenRec bằng quyền Administrator.
- Chế độ làm mờ là mờ thô (giảm độ phân giải), đủ để không đọc được chữ.

## [0.3.0] - 2026-12-09 - Chọn vùng bằng chuột, chụp màn hình kiểu Snipping

Bản này thêm **chọn vùng quay bằng chuột** và **chụp màn hình kiểu Snipping Tool**.

### Thêm mới
- **Chọn vùng quay bằng chuột** (Mode: Screen region → nút "Select area…"):
  - màn hình được "đóng băng" thành ảnh, phần ngoài vùng chọn bị tối đi;
  - kéo chuột để vẽ khung; kéo bên trong khung để **di chuyển**; kéo 8 tay nắm ở góc và cạnh
    để **đổi kích thước**;
  - phím mũi tên dịch khung 1 px (giữ Ctrl: 10 px), Shift + mũi tên đổi kích thước;
  - cỡ có sẵn: 1920×1080, 1600×900, 1280×720, 1024×768, 854×480, 640×360, 1080×1080 (vuông),
    720×1280 (dọc);
  - nhập chính xác X, Y, rộng, cao bằng số;
  - nút **Use this area** (hoặc Enter) để lưu vùng, nút **● Record** để lưu và bắt đầu quay
    ngay; Esc để hủy;
  - vùng đã chọn được nhớ cho lần sau, tinh chỉnh lại được trong mục "Fine-tune (px)".
- **Chụp màn hình kiểu Snipping Tool** (nút Screenshot, phím F12 hoặc menu khay hệ thống):
  - 3 kiểu: **Area** (kéo chọn vùng), **Window** (rê chuột lên cửa sổ, bấm để chọn),
    **Full screen** (cả màn hình đang có chuột);
  - vẽ chú thích lên ảnh: **Pen** (bút) và **Marker** (bút dạ trong suốt), nhiều màu, **Undo**;
  - lưu kết quả: **Copy** vào clipboard (dán thẳng vào Word, Teams, Zalo…), **Save** thành file
    PNG trong thư mục bản ghi, hoặc **Copy & save**;
  - phím tắt: Enter (copy & save), Ctrl+C (copy), Ctrl+S (save), Ctrl+Z (undo), Esc (hủy).

### Sửa lỗi
- Dashboard bị che mất phần bên phải (khung Audio, xuất hiện thanh cuộn ngang) khi cửa sổ app
  hẹp. Nay các khung tự co giãn và xuống hàng theo độ rộng cửa sổ.

### Hạn chế đã biết
- Khung chọn vùng và công cụ chụp chỉ làm việc trên một màn hình mỗi lần (không chọn vắt qua
  hai màn hình).
- Hiệu ứng chuột không áp dụng cho ảnh chụp màn hình.

## [0.2.0] - 2026-12-09 - Hiệu ứng chuột

Bản này thêm **hiệu ứng chuột** trong video, giúp người xem dễ theo dõi thao tác.

### Thêm mới
- **Tô sáng con trỏ (Highlight):** một vòng tròn màu trong suốt luôn đi theo con trỏ chuột.
  Chỉnh được màu, bán kính và độ đậm.
- **Hiệu ứng click (Click rings):** mỗi lần bấm chuột, một vòng tròn lan ra rồi mờ dần tại vị
  trí bấm. Màu riêng cho chuột trái và chuột phải.
- Bật/tắt nhanh ở Dashboard (mục Mouse effects), chỉnh chi tiết ở **Settings → Mouse effects**.
- Hiệu ứng chỉ được vẽ vào video, không hiện lên màn hình thật, nên không làm phiền khi thao tác.
- Hoạt động với mọi chế độ quay (toàn màn hình, vùng, cửa sổ), vẽ bằng GPU (Direct2D), gần như
  không tốn thêm CPU.

### Hạn chế đã biết
- Thay đổi hiệu ứng có tác dụng từ lần quay tiếp theo, không đổi được giữa lúc đang quay.

## [0.1.0] - 2026-12-09 - Bản đầu tiên

Bản đầu tiên của OpenRec: trình quay màn hình nhẹ cho Windows 10/11, không giới hạn thời
gian, không watermark, không cần tài khoản, không gửi dữ liệu ra ngoài.

### Thêm mới
- **Quay màn hình** ra file MP4:
  - 3 chế độ: toàn màn hình (chọn màn hình nếu có nhiều màn hình), một vùng (nhập tọa độ),
    một cửa sổ ứng dụng;
  - codec H.264 hoặc HEVC (H.265), 15 / 24 / 30 / 60 fps, độ phân giải gốc;
  - chất lượng Low / Medium / High hoặc tự đặt bitrate;
  - ưu tiên mã hóa bằng phần cứng (Intel Quick Sync, NVIDIA, AMD), tự chuyển sang phần mềm
    nếu không có; có thể chọn tay Auto / Hardware / Software;
  - bật/tắt hiện con trỏ chuột trong video.
- **Thu âm thanh:**
  - âm thanh hệ thống (loa/tai nghe) và micro, bật/tắt riêng, chọn thiết bị;
  - trộn chung một track AAC (96–192 kbps), có bộ giới hạn mềm chống vỡ tiếng khi to.
- **Điều khiển:** Start / Pause / Resume / Stop, đồng hồ thời gian, trạng thái và lỗi rõ ràng.
- **Phím tắt toàn cục:** F9 bắt đầu, F10 dừng, F11 tạm dừng/tiếp tục, F12 chụp màn hình; đổi
  hoặc tắt được trong Settings. Biểu tượng ở khay hệ thống có các thao tác tương tự.
- **An toàn dữ liệu:**
  - tự chia file theo đoạn (mặc định 30 phút) để buổi ghi dài không mất hết khi có sự cố;
  - mở lại app sẽ phát hiện phiên ghi bị gián đoạn và đánh dấu file chưa hoàn chỉnh;
  - kiểm tra dung lượng ổ đĩa trước và trong khi ghi, tự dừng an toàn khi ổ gần đầy.
- **Thư viện bản ghi (Recordings):** xem danh sách, phát, mở thư mục, đổi tên, xóa (vào Thùng
  rác).
- **Chụp màn hình** ra file PNG.
- **Bộ cài Windows (NSIS):** cài cho người dùng hiện tại, không cần quyền Administrator.

### Đã kiểm chứng
- Ghi 10 phút bằng bản release: rớt 1 frame / 18 001, âm thanh không hụt, RAM khoảng 160 MB,
  CPU dưới 1%. Hình và tiếng lệch nhau trong khoảng ±50 ms.

### Hạn chế đã biết
- Windows 10 vẽ một viền vàng quanh vùng đang quay (do Windows, chỉ tắt được trên Windows 11).
- Nội dung có bảo vệ bản quyền (video DRM, một số cửa sổ bảo mật) sẽ thành màu đen.
- Chưa hỗ trợ: AV1, MKV, đổi độ phân giải đầu ra, gộp các đoạn thành một file, tách track
  âm thanh riêng.
- Phím F12 có thể đã bị chương trình khác dùng; app sẽ báo và cho đổi phím khác.

[0.4.0]: https://github.com/nd-tan/openrec-releases/releases/tag/v0.4.0
[0.3.0]: https://github.com/nd-tan/openrec-releases/releases/tag/v0.3.0
[0.2.0]: https://github.com/nd-tan/openrec-releases/releases/tag/v0.2.0
[0.1.0]: https://github.com/nd-tan/openrec-releases/releases/tag/v0.1.0
