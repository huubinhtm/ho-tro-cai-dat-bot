# Ho tro cai dat Bot

Bo file nay dung de ho tro cai dat moi truong chay bot tren Windows.

## Noi dung

- `node-v20.18.0-x64.msi`: bo cai Node.js cho Windows.
- `FFmpeg full build cho Windows/`: bo FFmpeg day du, gom `ffmpeg.exe`, `ffprobe.exe`, `ffplay.exe`.

## Cach tai ve

1. Bam nut **Code** mau xanh tren GitHub.
2. Chon **Download ZIP**.
3. Giai nen file ZIP vua tai ve.

## Cach cai dat

### 1. Cai Node.js

Mo file:

```text
node-v20.18.0-x64.msi
```

Sau do bam Next theo trinh cai dat.

Kiem tra Node.js da cai thanh cong:

```powershell
node -v
npm -v
```

### 2. Su dung FFmpeg

File FFmpeg nam trong thu muc:

```text
FFmpeg full build cho Windows/bin
```

Neu can chay truc tiep, mo PowerShell trong thu muc `bin` roi kiem tra:

```powershell
.\ffmpeg.exe -version
```

## Ghi chu

Repo nay co dung Git LFS vi cac file FFmpeg co dung luong lon hon gioi han mac dinh cua GitHub.
