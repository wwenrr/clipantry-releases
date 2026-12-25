# Clipantry

Ứng dụng tạo video quảng cáo sản phẩm dọc 9:16 từ ảnh sản phẩm.

## Tải về

Vào **[trang bản mới nhất](https://github.com/wwenrr/clipantry-releases/releases/latest)** rồi chọn đúng file trong mục Assets:

| Máy | File |
|---|---|
| Windows 10, 11 (64-bit) | `Clipantry-Setup-….exe` |
| Mac chip Apple (M1 trở lên), macOS 13 trở lên | `Clipantry-…-arm64.dmg` |
| Mac chip Intel, macOS 13 trở lên | `Clipantry-…-x64.dmg` |

Không rõ Mac dùng chip gì: bấm biểu tượng Apple góc trên bên trái, chọn **About This Mac**, xem dòng **Chip** hoặc **Processor**.

Mac còn ở macOS 11 hoặc 12: dùng [bản 1.0.0](https://github.com/wwenrr/clipantry-releases/releases/tag/v1.0.0), các bản sau không mở được. Bản này không có các bản vá bảo mật từ 1.0.1 trở đi, nên cập nhật macOS nếu máy hỗ trợ.

Chỉ tải file cài từ trang này.

## Cài trên Windows

1. Mở file vừa tải. App tự cài và tự mở, có biểu tượng ngoài màn hình.
2. Nếu Windows hiện "Windows protected your PC": bấm **More info**, rồi **Run anyway**.

## Cài trên Mac

1. Mở file `.dmg`, kéo **Clipantry** vào **Applications**.
2. Mở Clipantry trong Applications. Lần đầu máy sẽ báo không xác minh được app: bấm **Done**.
3. Vào **System Settings → Privacy & Security**, kéo xuống dòng nói về Clipantry, bấm **Open Anyway** rồi nhập mật khẩu máy. Chỉ cần làm một lần cho mỗi bản.

Các cảnh báo trên hiện vì file cài chưa có chữ ký số.

## Cập nhật

App tự kiểm tra bản mới. Key và dự án được giữ nguyên.

- **Windows:** app tự tải, xong sẽ hiện nút **Cập nhật** trên thanh đầu trang.
- **Mac:** app hiện nút **Tải bản mới**. Tải file `.dmg`, kéo vào Applications và chọn **Replace**.

## Phần mềm kèm theo

File cài có kèm FFmpeg (GPLv3), bản dựng và nguồn mã liệt kê tại [ffmpeg-static b6.1.1](https://github.com/eugeneware/ffmpeg-static/releases/tag/b6.1.1). Mã nguồn: [6.1.1](https://ffmpeg.org/releases/ffmpeg-6.1.1.tar.xz) cho Windows và Mac Intel, [6.0](https://ffmpeg.org/releases/ffmpeg-6.0.tar.xz) cho Mac chip Apple. Ngoài ra có Chrome Headless Shell và MediaPipe (Apache-2.0). Giấy phép nằm trong thư mục cài đặt.
