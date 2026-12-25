# <img src="icon.png" width="48" alt="" align="center"> LeoPhim cho Android TV

App xem phim cho Android TV / Google TV (Android 8 trở lên). Phiên bản 1.1.0.

Link tải bản mới nhất (bấm nút ở góc ô để sao chép):

```
https://github.com/Leo23k/LeoPhim-TV/releases/latest/download/LeoPhimTV.apk
```

[Tải LeoPhimTV.apk](https://github.com/Leo23k/LeoPhim-TV/releases/latest/download/LeoPhimTV.apk)

## Cài đặt

Chọn một trong ba cách.

### Cách 1: Dùng app Downloader trên tivi

1. Trên tivi, mở Google Play, tìm và cài app **Downloader** (của AFTVnews).
2. Mở Downloader, nhập link ở trên rồi bấm **Go**. Để khỏi gõ bằng điều khiển, dùng bàn phím của app **Google TV** trên điện thoại để dán link.
3. Tải xong, bấm **Install**. Nếu tivi chặn, vào **Cài đặt**, tìm mục **Cài đặt ứng dụng không xác định** (Install unknown apps), bật cho **Downloader**, quay lại và bấm **Install** lần nữa.
4. Bấm **Open**, hoặc mở **LeoPhim** trong danh sách ứng dụng.

### Cách 2: Dùng USB

1. Trên máy tính, tải `LeoPhimTV.apk` và chép vào USB.
2. Cắm USB vào tivi.
3. Trên tivi, cài một app quản lý tệp từ Google Play, mở app đó và chọn `LeoPhimTV.apk` trong USB.
4. Nếu tivi chặn, bật **Cài đặt ứng dụng không xác định** cho app quản lý tệp, rồi mở lại tệp.

### Cách 3: Dùng máy tính (adb)

Máy tính cần có `adb` (Android SDK Platform-Tools) và ở cùng mạng với tivi.

1. Trên tivi, vào phần thông tin của tivi trong **Cài đặt**, bấm 7 lần vào **Số bản dựng** (Build) để bật tuỳ chọn cho nhà phát triển.
2. Trong **Tuỳ chọn cho nhà phát triển**, bật **Gỡ lỗi USB** hoặc **Gỡ lỗi qua mạng**.
3. Xem địa chỉ IP của tivi trong phần cài đặt mạng.
4. Trên máy tính, mở cửa sổ lệnh tại thư mục chứa tệp đã tải:

```
adb connect <IP tivi>
adb install -r LeoPhimTV.apk
```

Khi tivi hỏi có cho phép gỡ lỗi không, chọn **Cho phép**, rồi chạy lại lệnh nếu cần.

## Cập nhật

Tải bản mới từ link trên và cài đè, không cần gỡ bản cũ. Lịch sử xem và phim đã lưu vẫn còn. Nếu gỡ app thì lịch sử và phim đã lưu sẽ mất.

## Điều khiển khi xem

| Phím | Việc |
|---|---|
| OK, Play/Pause | Dừng hoặc phát |
| Trái / Phải, tua | Tua 10 giây; giữ lâu thì 30 rồi 60 giây |
| Xuống | Tập trước, tập sau, danh sách tập, âm thanh |
| CH + / - | Tập sau / tập trước |
| Back | Ẩn thanh điều khiển, rồi thoát |

Điều khiển không có nút CH thì bấm **Xuống** để chọn tập.

## Tìm phim

Gõ bằng bàn phím trên màn hình, không cần dấu. Chỉ cần vài chữ đầu, ví dụ `vst` cho Vua Sư Tử: tên phim hiện ngay trên bàn phím, bấm **Lên** để chọn rồi **OK** để mở phim. Muốn dùng bàn phím của tivi, chọn **Bàn phím tivi, giọng nói**. Có nhập được bằng giọng nói hay không tuỳ bàn phím của tivi.

## Lỗi thường gặp

- **Play Protect cảnh báo:** do app không đến từ Google Play. Nếu bạn tải từ đúng link trên, chọn **Vẫn cài đặt**.
- **Báo "App not installed" (Không cài được ứng dụng):** nếu trên tivi đang có bản LeoPhim ký bằng khoá khác, hãy gỡ bản đó rồi cài lại. Gỡ app sẽ mất lịch sử và phim đã lưu.
- **Tivi chạy Android thấp hơn 8:** không cài được.
- **Tivi Samsung (Tizen) và LG:** không cài được tệp APK.
- **Một phim không phát được:** app tự đổi sang nguồn khác. Chờ một lúc; nếu vẫn báo lỗi thì bấm OK để thử lại hoặc chọn phim khác.
