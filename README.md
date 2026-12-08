# Bandit Remover AI – Xóa nhạc nền khỏi video

Ứng dụng Windows dùng AI (Bandit v2 + Demucs) để tách và xóa nhạc nền khỏi video, giữ lại lời thoại, hiệu ứng âm thanh và (tùy chọn) giọng hát. Kho này chỉ dùng để phát hành bộ cài; mã nguồn không công khai.

## Tải về

👉 **[Tải bản mới nhất](https://github.com/toantran1007/bandit-remover-ai/releases/latest)** – chọn file `Bandit-Remover-AI-Client-<phiên bản>-Setup.exe` trong mục *Assets*.

## Yêu cầu

- Windows 10/11 64-bit.
- Card NVIDIA hỗ trợ CUDA 12.8 (khuyên dùng RTX 20xx trở lên, đã thử trên RTX 5080) với driver mới.
- Khoảng 12 GB ổ đĩa trống trong lúc cài lần đầu (sau khi cài xong dùng khoảng 5 GB).
- Có mạng ở lần mở đầu tiên. Sau đó ứng dụng chạy offline.

## Cài đặt

1. Chạy file `Setup.exe`. Bộ cài cài cho người dùng hiện tại, không cần quyền quản trị.
2. Nếu Windows SmartScreen báo *"Windows protected your PC"* (bộ cài chưa có chữ ký số), bấm **More info → Run anyway**.
3. Lần đầu mở, ứng dụng hiện màn hình **Tải thành phần AI**:
   - Ứng dụng tự kiểm tra máy và **chỉ tải phần còn thiếu** (Python 3.11, PyTorch CUDA và thư viện, mô hình Bandit v2 và Demucs, tối đa khoảng 3,4 GB) vào `%LOCALAPPDATA%\BanditRemoverAI`.
   - Phần đã có sẵn được dùng lại. Nếu bạn đã có file mô hình (`checkpoint-multi.ckpt`, `04573f0d-f3cf25b2.th`), bấm **Đã có file mô hình trên máy? Chọn thư mục** để khỏi tải lại; file được kiểm tra SHA-256 trước khi dùng.
   - Mất mạng hoặc bấm **Tạm dừng** thì lần sau tải tiếp từ chỗ dừng.
4. Cài xong, chọn video, thư mục đầu ra và bấm xử lý.

## Gỡ cài đặt

Gỡ trong *Settings → Apps*. Trình gỡ sẽ hỏi có xóa luôn thư mục thành phần AI (`%LOCALAPPDATA%\BanditRemoverAI`) hay không.

## Giấy phép bên thứ ba

- **Bandit v2** (https://github.com/kwatcharasupat/bandit-v2) và **bandit-infer** (https://github.com/openmirlab/bandit-infer): Apache-2.0. Mô hình `checkpoint-multi.ckpt` (https://zenodo.org/records/12701995): CC-BY-SA-4.0, tải trực tiếp từ Zenodo (dự phòng Hugging Face).
- **Demucs** (https://github.com/facebookresearch/demucs) và mô hình `htdemucs_ft`: MIT, Copyright (c) Meta Platforms, Inc. and affiliates.
- **Python 3.11.9** embeddable: Python Software Foundation License, tải từ python.org.
- **PyTorch / torchaudio 2.11.0 CUDA 12.8**: BSD-3-Clause (kèm thư viện NVIDIA CUDA theo giấy phép NVIDIA), tải từ download.pytorch.org; các gói Python còn lại tải từ PyPI theo giấy phép riêng của từng gói.
- **pip**: MIT.
- **FFmpeg**: `ffmpeg.exe` và `ffprobe.exe` kèm trong bộ cài là bản FFmpeg 8.0 "essentials" của gyan.dev (https://www.gyan.dev/ffmpeg/builds/), giấy phép **GNU GPL phiên bản 3** (build với `--enable-gpl --enable-version3`). Ứng dụng chạy chúng như chương trình riêng. Mã nguồn tương ứng: https://ffmpeg.org/releases/ffmpeg-8.0.tar.xz; cấu hình build và mã nguồn các thư viện đi kèm liệt kê tại https://www.gyan.dev/ffmpeg/builds/. Văn bản GPLv3: https://www.gnu.org/licenses/gpl-3.0.txt
