# Hướng Dẫn Cài Đặt & Chia Sẻ PengHustVN Launcher 0.3.3 (Linux)

**PengHustVN Launcher** là bản fork nâng cấp từ **PengVIn 0.3.3 hotfix**, đã được **Việt hóa gốc 100%** (nhúng trực tiếp `vi.po` — không cần `LD_PRELOAD`), chuẩn hóa thương hiệu **PengHustVN**, tích hợp các bản vá engine từ **Hustler**, 18 hàm CPU tái biên dịch (tự động nhận AVX2 / AVX-512), bộ tối ưu shader/VRAM, **FSRFIX** (Hybrid Frame Generation) và **Auto-Tune (Quét tất cả mốc · Không xé hình)**.

> **Giấy phép (GPL-3.0-or-later)**: Khi chia sẻ bản binary prebuilt cho cộng đồng, hãy luôn đính kèm cùng gói mã nguồn `PengHustVN-0.3.3-source.tar.zst` (hoặc link repo công khai) để tuân thủ giấy phép GPL-3.0.

---

## Chọn gói phù hợp

| Gói | Dung lượng / Tốc độ | Hệ điều hành hỗ trợ |
|---|---|---|
| `PengHustVN-0.3.3-linux-x86_64-glibc2.44-prebuilt.tar.zst` | Cài đặt tức thì (vài giây) | CPU hỗ trợ AVX2 (`x86-64-v3`) và **glibc ≥ 2.44** (Arch Linux, CachyOS, Manjaro/EndeavourOS mới nhất) |
| `PengHustVN-0.3.3-source.tar.zst` | Tự biên dịch trên máy (5–10 phút) | **Mọi bản Linux** (Fedora, Nobara, Ubuntu, Debian, Linux Mint, Pop!_OS, SteamOS/Distrobox, Arch...) |
| `PengHustVN-0.3.3-over-PengVIn-0.3.3.patch` | Dành cho lập trình viên | Áp dụng trực tiếp lên commit `868b0c8` (PengVIn 0.3.3 hotfix) |

---

## Cách 1: Cài nhanh bằng bản Prebuilt (Arch / CachyOS / glibc ≥ 2.44)

```bash
tar --zstd -xf PengHustVN-0.3.3-linux-x86_64-glibc2.44-prebuilt.tar.zst
cd PengHustVN-0.3.3-linux-x86_64-glibc2.44-prebuilt
chmod +x install-penghustvn.sh uninstall-penghustvn.sh launch-penghustvn.sh
./install-penghustvn.sh
```

Script sẽ tự kiểm tra khả năng tương thích của `bin/penghustvn` với CPU và phiên bản glibc trên máy, rồi cài đặt vào `~/.local/share/PengHustVN/`, tạo lệnh `~/.local/bin/penghustvn` và lối tắt **PengHustVN Launcher** trong menu ứng dụng.

---

## Cách 2: Cài đặt từ Mã nguồn (Khuyên dùng cho mọi Linux distro)

### Bước 1: Cài các gói phụ thuộc dựa trên hệ điều hành

- **Nếu hệ điều hành là Arch Linux / CachyOS / EndeavourOS / Manjaro:**
  ```bash
  sudo pacman -S --needed base-devel git python rustup glslang ninja cmake \
    vulkan-headers vulkan-icd-loader libxcb libx11 libxshmfence libxrandr \
    wayland libpipewire libxcursor libxi libxss libxkbcommon-x11 fontconfig \
    alsa-lib libpulse mesa
  ```
- **Nếu hệ điều hành là Fedora / Nobara:**
  ```bash
  sudo dnf install gcc gcc-c++ make git python3 glslang ninja-build cmake \
    vulkan-headers vulkan-loader-devel libxcb-devel libX11-devel \
    libxshmfence-devel libXrandr-devel wayland-devel pipewire-devel \
    libXcursor-devel libXi-devel libXScrnSaver-devel libxkbcommon-x11-devel \
    fontconfig-devel alsa-lib-devel pulseaudio-libs-devel
  ```
- **Nếu hệ điều hành là Ubuntu / Debian / Linux Mint / Pop!_OS:**
  ```bash
  sudo apt install build-essential git python3 glslang-tools ninja-build cmake \
    libvulkan-dev libxcb1-dev libx11-dev libxshmfence-dev libxrandr-dev \
    libwayland-dev libpipewire-0.3-dev libxcursor-dev libxi-dev libxss-dev \
    libxkbcommon-x11-dev libfontconfig1-dev libasound2-dev libpulse-dev
  ```
- **SteamOS / hệ điều hành bất biến (Bazzite, Silverblue...):** chạy các bước trên bên trong container **Distrobox** (Arch hoặc Fedora).
### Bước 2: Cài Rust toolchain (nếu chưa có)
  ```bash
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  rustup toolchain install stable && rustup default stable
  ```
### Bước 3: Giải nén và cài đặt

```bash
tar --zstd -xf PengHustVN-0.3.3-source.tar.zst
cd PengHustVN-0.3.3-source
chmod +x install-penghustvn.sh uninstall-penghustvn.sh launch-penghustvn.sh
./install-penghustvn.sh
```

> Gợi ý: Muốn giữ lại bộ nhớ đệm biên dịch để lần sau build nhanh hơn, chạy: `KEEP_BUILD_DIR=1 ./install-penghustvn.sh`

---

## Sử dụng & Chuyển ngôn ngữ Tiếng Việt

- **Mở launcher**: tìm **PengHustVN Launcher** trong menu ứng dụng, hoặc chạy `penghustvn gui` trong terminal.
- **Kế thừa cấu hình cũ**: lần đầu chạy, `launch-penghustvn.sh` sẽ tự sao chép `~/.config/PengVIn/config.toml` sang `~/.config/PengVIn/penghustvn.toml` để giữ nguyên đường dẫn game/bản lưu mà **không sửa file gốc** của PengVIn.
- **Ngôn ngữ Tiếng Việt**: launcher tự động chọn **Tiếng Việt** khi locale hệ thống là `vi_VN`. Bạn cũng có thể đổi thủ công trong **Cài đặt → Giao diện → Ngôn ngữ → Tiếng Việt** (vẫn có thể chuyển về English / Español / Português (Brasil) / 中文 bất cứ lúc nào).
- **Kiểm tra SHA-256 trước khi cài**:
  ```bash
  sha256sum -c SHA256SUMS.txt
  ```

---

## Các biến môi trường tinh chỉnh (tùy chọn)

| Biến | Mặc định | Ý nghĩa |
|---|---|---|
| `PENGHUSTVN_JOB_LOOK` | `20x4` | Thời gian spin trước khi ngủ (µs) và số worker, đặt `0` để tắt |
| `PENGHUSTVN_SUN_SHARPNESS` | `1.0` | Độ sắc nét bóng mặt trời không tốn GPU (`1.0` gốc, thử `4.0`–`8.0`) |
| `PENGHUSTVN_RECOMP` | `1` | Bật/tắt 18 hàm CPU tái biên dịch AVX2/AVX-512 (`0` để tắt) |
| `PENGHUSTVN_TEAR_FREE` | `1` | Ưu tiên `MAILBOX` (không xé hình, không khựng FIFO), tự lùi `FIFO` |
| `PENGHUSTVN_FSRFIX_SHARPEN` | `0.20` | Độ nét vi mô micro-RCAS của `FSRFIX` (`0.0`..=`0.50`) |
| `PENGHUSTVN_KEPT_SECONDS` | `0` | Tự xả texture nguội quá N giây (`0` = tắt quét khóa định kỳ) |
| `RADV_PERFTEST` | `localbos,sam,nircache` | Cờ tối ưu RADV cho GPU AMD (có thể ghi đè theo máy) |
| `RADV_EXPERIMENTAL` | `transfer_queue` | Hàng đợi truyền async cho DMA/copy trên RADV |

---

## Gỡ cài đặt & An toàn dữ liệu

```bash
~/.local/share/PengHustVN/uninstall-penghustvn.sh
```

Quá trình gỡ bỏ chỉ xóa launcher PengHustVN (`~/.local/share/PengHustVN`, `~/.local/bin/penghustvn`, lối tắt `.desktop`). Bản gốc **PengVIn**, file cấu hình `~/.config/PengVIn/`, **bản lưu (saves)**, **Mod** và **bộ nhớ đệm Shader** đều được giữ nguyên hoàn toàn.

---

## Ghi công (GPL-3.0-or-later)
- **PengVIn** (native Linux Rust/Vulkan/RADV runtime & Slint GUI)
- **CoinTosser / Hustler** (`Hustler-release`), **VODKA / larp**, **aqu1nex**, **Nerr**, **sov87**, **Thanontos**
