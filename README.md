# AutoBuild (Fabric 1.21.1)

Mod client tự đặt block theo file `.litematic` (kiểu schematic printer), có HUD tiến độ theo từng tầng Y.

## Build ra file .jar
**Cách 1 - trên điện thoại (không cần máy tính):**
1. Tạo repo GitHub, upload toàn bộ thư mục này (giữ nguyên `.github/workflows/build.yml`).
2. Vào tab Actions -> chạy workflow `build` -> tải artifact `autobuild-jar`.
3. Lấy file `autobuild-1.0.0.jar` (không phải `-sources`).

**Cách 2 - máy tính:** cài JDK 21 + Gradle 8.10+, chạy `gradle build`, file nằm ở `build/libs/`.

## Cài
Cần Fabric Loader + **Fabric API** cho 1.21.1. Bỏ jar vào thư mục `mods` của instance (ZalithLauncher).

## Dùng
1. Đặt file `.litematic` vào `<thư mục game>/schematics/`
2. `/autobuild list` rồi `/autobuild load ten_file`
3. Đứng ở **góc thấp nhất** của vị trí muốn xây, gõ `/autobuild origin` (hoặc `/autobuild origin x y z`)
4. `/autobuild start` (hoặc phím K). Dừng: `/autobuild stop`
5. `/autobuild speed 1-20` chỉnh số block mỗi tick (mặc định 2)

Mod đặt block trong tầm với của bạn, từ tầng thấp lên cao; hãy di chuyển/bay dọc công trình.
Creative: tự lấy block. Survival: cần có block trong túi đồ.

## Lưu ý
- Chỉ đặt block, không phá block sai chỗ. Block sai được tính vào "Lỗi".
- Chỉ dùng ở thế giới đơn hoặc server cho phép; nhiều server cấm.
- Mã chưa được biên dịch thử. Nếu build lỗi (tên class đổi theo bản yarn), gửi log cho mình để sửa.
