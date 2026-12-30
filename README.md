# Build UEFI cho Samsung Galaxy S20 FE Snapdragon 4G (SM-G780G / `r8q`) trên GitHub Actions

Dự án này chứa workflow GitHub Actions tự động biên dịch firmware UEFI từ [Project-Silicium/Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium) cho **Samsung Galaxy S20 FE Snapdragon (`r8q` / `SM-G780G`, Snapdragon 865 / `SM8250`)** hoàn toàn trên cloud miễn phí của GitHub, kèm tuỳ chọn bật bảng **ACPI SM8250 thử nghiệm** để test boot WinPE / Windows 11 ARM64.

> **Lưu ý quan trọng:**
> - Đây là **UEFI bootloader thử nghiệm**, **không phải** bản "ROM Windows ARM hoàn chỉnh dùng hằng ngày".
> - Hiện chưa có bộ driver Windows ARM64 đầy đủ dành riêng cho `SM-G780G` (cảm ứng, Wi-Fi, âm thanh, sạc, cảm biến có thể không hoạt động hoặc gây BSOD).
> - Máy phải đã **unlock bootloader** (sẽ mất sạch dữ liệu và nhảy Knox 0x1 vĩnh viễn). Luôn **sao lưu `boot.img` gốc** (qua TWRP) và chuẩn bị sẵn **ROM Stock + Odin** trước khi flash.

---

## Cách build trên Cloud (GitHub Actions) & tải file về

Bạn **không cần cài gì trên máy Mac**, có thể thao tác hoàn toàn trên trình duyệt:

1. Đăng nhập [GitHub](https://github.com) → bấm **`+`** góc trên bên phải → **New repository**.
2. Đặt tên repo (ví dụ: `s20fe-r8q-uefi`), chọn **Public** hoặc **Private**, tích **Add a README file**, bấm **Create repository**.
3. Trong repo vừa tạo, bấm **Add file** → **Create new file**.
4. Ở ô tên file, gõ chính xác:
   ```text
   .github/workflows/build-r8q.yml
   ```
5. Dán toàn bộ nội dung file `.github/workflows/build-r8q.yml` vào → bấm **Commit changes**.
6. Chuyển sang tab **Actions** → chọn workflow **Build S20 FE (r8q) UEFI** bên trái → bấm **Run workflow**.
7. Chọn cấu hình muốn build:
   - `acpi_profile`:
     - **`sm8250-bringup`** *(khuyên thử trước cho Windows)*: ghép bảng ACPI nền `SM8250` (`UFS0` + `CPU0-7` + `SPMI` + `USB` từ `Silicium-ACPI/Platforms/OnePlus/kebab/DSDT.aml` + bảng `Kona` chung).
     - **`kona-minimal`**: ghép `Kona/DSDT_Minimal.aml` tối giản nhất (chỉ CPU + bảng `Kona`), dùng dự phòng nếu `sm8250-bringup` bị treo/BSOD sớm.
     - **`none`**: build `r8q` gốc của `Mu-Silicium` (không bật ACPI — chỉ vào menu UEFI & Mass Storage).
   - `build_mode`: `RELEASE` (nhanh/gọn) hoặc `DEBUG` (nếu cần debug).
   - `enable_secureboot`: để `false` (tắt) khi test Windows/WinPE tự ký.
8. Đợi khoảng **8–15 phút** cho đến khi job hiện dấu tích xanh → mở job vừa chạy → kéo xuống mục **Artifacts** → tải file zip `s20fe-r8q-uefi-...` về máy.

---

## Bên trong file tải xuống có gì?
- `Mu-r8q.img`: file ảnh boot UEFI — **khuyên flash qua TWRP** (`Install` → `Install Image` → chọn phân vùng **`Boot`**) để dễ khôi phục lại `boot.img` Android gốc khi cần.
- `Mu-r8q-odin.tar`: gói tar chứa `boot.img` (nếu muốn flash qua Odin ô `AP` trên máy đã unlock + tắt vbmeta).
- `BUILD_INFO.txt`: ghi lại commit nguồn, cấu hình ACPI và mã kiểm tra SHA256.

---

## Các bước tiếp theo nếu muốn thử boot Windows 11 ARM64 / WinPE
1. **Sao lưu toàn bộ dữ liệu + phân vùng `Boot` gốc** trong TWRP.
2. Flash `Mu-r8q.img` vào `Boot` và reboot để kiểm tra máy vào được màn hình UEFI (dùng nút âm lượng để di chuyển, nút nguồn để chọn).
3. Nếu vào được UEFI, bật chế độ **Mass Storage** trong UEFI (cắm cáp vào PC Windows) hoặc dùng `parted` trong TWRP để:
   - Thu nhỏ phân vùng `userdata`, tạo thêm phân vùng **ESP** (~300–500 MB, FAT32) và phân vùng **Windows** (NTFS, tối thiểu 20–30 GB).
4. Dùng PC Windows tải ảnh **Windows 11 ARM64** (từ UUP dump / Microsoft), dùng `dism /Apply-Image` bung vào phân vùng Windows và `bcdboot` tạo boot entry vào phân vùng ESP (nhớ bật `testsigning on` bằng `bcdedit` nếu nạp driver tự ký).
5. **Cảnh báo:** Nếu Windows bị BSOD ngay khi boot (ví dụ `ACPI_BIOS_ERROR`), hãy thử build lại với `acpi_profile = kona-minimal` hoặc kiểm tra xem phân vùng `uh` (Samsung hypervisor) có chặn EL1 MMU hay không. Khi muốn quay về Android, vào lại TWRP (hoặc Download Mode + Odin) để nạp lại `boot.img` gốc.
