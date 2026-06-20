# Hỗ trợ cài đặt Bot

Bộ file này dùng để hỗ trợ cài đặt môi trường chạy bot trên Windows.

## Nội dung

- `node-v20.18.0-x64.msi`: bộ cài Node.js cho Windows.
- `xampp-windows-x64-8.2.12-0-VS16-installer.exe`: bộ cài XAMPP cho Windows.
- `FFmpeg full build cho Windows/`: bộ FFmpeg đầy đủ, gồm `ffmpeg.exe`, `ffprobe.exe`, `ffplay.exe`.

## Cách tải về

1. Bấm nút **Code** màu xanh trên GitHub.
2. Chọn **Download ZIP**.
3. Giải nén file ZIP vừa tải về.

## Cách cài đặt

### 1. Cài Node.js

Mở file:

```text
node-v20.18.0-x64.msi
```

Sau đó bấm Next theo trình cài đặt.

Kiểm tra Node.js đã cài thành công:

```powershell
node -v
npm -v
```

### 2. Sử dụng FFmpeg

File FFmpeg nằm trong thư mục:

```text
FFmpeg full build cho Windows/bin
```

Nếu cần chạy trực tiếp, mở PowerShell trong thư mục `bin` rồi kiểm tra:

```powershell
.\ffmpeg.exe -version
```

### 3. Cài XAMPP

Mở file:

```text
xampp-windows-x64-8.2.12-0-VS16-installer.exe
```

Sau đó bấm Next theo trình cài đặt.

## Ghi chú

Các file đã được tải lên đầy đủ. Repo sử dụng Git LFS để lưu các file cài đặt dung lượng lớn.
