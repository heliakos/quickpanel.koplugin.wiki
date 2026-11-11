![](https://images.viblo.asia/cb333ed6-38bd-4ff4-bec7-c9450721e10a.jpg)


Kindle Paperwhite 4 của mình dùng được vài năm thì nằm im trong ngăn kéo. Lý do đơn giản: chậm. Mở sách chậm, lật trang chậm, thư viện hơn trăm cuốn thì cuộn mỏi tay. Thêm nữa là reader gốc ko đọc được EPUB, muốn đọc sách ngoài toàn phải gửi qua email cho Amazon convert.

Vừa rồi mình quyết định jailbreak nó để cài [KOReader](https://github.com/koreader/koreader), một reader mã nguồn mở chạy rất ngon trên e-ink. Ở post này mình sẽ chia sẻ lại toàn bộ quá trình, kể cả mấy chỗ mình làm sai để ae đỡ mất công.

> Jailbreak luôn có rủi ro làm hỏng máy. Bạn làm theo bài này là tự chịu trách nhiệm nhé. Các phương pháp jailbreak thay đổi theo từng bản firmware, nên trước khi làm hãy đối chiếu lại với trang [kindlemodding.org](https://kindlemodding.org/jailbreaking/). Bài viết dựa trên thông tin mình kiểm tra vào tháng 11/2026.

### Máy của mình

- Kindle Paperwhite 4 (10th gen, 2018)
- Firmware 5.18.1.1.1 (máy tự update lúc mình lỡ bật Wi-Fi để nhận sách :v)
- Windows 11 + WSL để làm các bước trên máy tính

Để xem firmware: **Settings => Device options => Device info**. Ghi lại đủ mọi dấu chấm, `5.18.1` và `5.18.1.1.1` là hai bản khác nhau, phương pháp jailbreak cũng có thể khác nhau.

### Việc đầu tiên: bật Airplane mode

Nghe hơi buồn cười nhưng đây là bước quan trọng nhất. Chỉ cần máy còn nối mạng là còn nguy cơ Amazon đẩy firmware mới xuống, vá luôn lỗ hổng, và Amazon ko cho hạ firmware. Mình đã bị một lần như vậy rồi (từ 5.18.1 lên 5.18.1.1.1).

Bật Airplane mode ngay, chỉ tắt khi đến bước jailbreak cần Wi-Fi.

### Chọn phương pháp jailbreak

Cách nhanh nhất là dùng [Jailbreak Wizard](https://kindlemodding.org/jailbreak-wizard.html): nhập đời máy và firmware, nó sẽ gợi ý phương pháp. Với PW4 firmware 5.18.1.1.1, mình có 2 lựa chọn:

- **SpiderCat**: hỗ trợ firmware 5.16.3 đến 5.19.5, làm rất đơn giản, chỉ cần mở 1 cuốn sách. Máy chưa đăng ký Amazon vẫn làm được, và nó tự chặn update luôn.
- **Sanctuary**: hỗ trợ đến 5.18.3, phải chờ quét cổng khoảng 20 phút. Mình để làm phương án dự phòng.

Mình chọn SpiderCat. Nếu ko hợp máy, nó chỉ hiện `abort:no-firm` rồi dừng, ko làm hỏng gì.

### Bước 1: Backup

Cắm cáp vào máy tính, PW4 hiện lên như một ổ USB bình thường. Mình nén toàn bộ ổ thành 2 file zip:

- Sách, highlight, vị trí đọc, `My Clippings.txt`
- Từ điển (Oxford, Anh-Việt mình tự nạp)

Lưu vào máy tính là xong. Bước này mất vài phút nhưng giúp mình ngủ ngon hơn hẳn trong lúc làm các bước sau.

### Bước 2: Làm đầy bộ nhớ

Nghe lạ đúng ko? Mục đích là để máy ko còn chỗ tải gói update chen vào giữa lúc jailbreak. Trước khi làm, nhìn vào thư mục gốc của ổ Kindle, nếu có file `update*.bin` hoặc `update.bin.tmp.partial` thì xoá đi, đó là gói update máy đã tải sẵn.

Sau đó dùng script `Filler.ps1` trong thư mục `Scripts` của repo [Kindle-Filler-Disk](https://github.com/bastianmarin/Kindle-Filler-Disk) (trang kindlemodding cũng dẫn tới repo này). Tải file về, chép vào ổ Kindle rồi chạy trong PowerShell, làm theo menu của script:

```none
cd D:\
powershell -ExecutionPolicy Bypass -File .\Filler.ps1
```

> `D:` là ổ Kindle của mình, máy bạn có thể là chữ khác. Phải `cd` vào ổ Kindle trước, script sẽ làm đầy ổ của thư mục hiện tại, đứng ở `C:` là nó đổ rác vào ổ C luôn đó.

> Mình ko khuyến khích kiểu `irm https://... | iex` vì nó tải script về và chạy luôn mà bạn chưa kịp đọc.

Script tạo thư mục `fill_disk` chứa các file rác. Xong thì vào **Device info** kiểm tra, kindlemodding khuyên để trống **50-90 MB**. Lần đầu mình chỉ còn 20 MB, thấp hơn mức đó, nên xoá bớt 1 file 50 MB trong `fill_disk` cho về khoảng 60 MB.

### Bước 3: Jailbreak với SpiderCat

Rút cáp, pin trên 50%, rồi:

1. Tắt Airplane mode, bật Wi-Fi.
2. Mở **Web Browser** trên Kindle, vào `https://kindlemodding.org/spidercat`.
3. Tải cuốn sách về rồi mở nó.

Màn hình sẽ trắng một lúc, chữ chạy dọc màn hình, có thể hiện vài popup "Application error" (kệ nó). Xong thì máy hiện "Restarting Kindle" và tự khởi động lại. Nhập mật khẩu, màn hình chính có thêm 1 cuốn **JAILBROKEN** là thành công.

![](https://images.viblo.asia/f1a83c3c-c4e8-4d74-b483-46abe14a4e76.jpg)

Ngon lành!

### Bước 4: Dọn dẹp sau jailbreak

Cắm cáp lại, theo đúng thứ tự:

1. Xoá các file `.bin` update ở thư mục gốc của Kindle (nếu có).
2. Xoá thư mục `fill_disk` và file `Filler.ps1`.

Đừng xoá `KOReader.sh` ở bước sau nhé, đó là "cuốn sách" để mở KOReader.

### Bước 5: Cài KOReader

Bản jailbreak bây giờ dùng **KPM** (package manager) thay cho KUAL đã lỗi thời. Bật Wi-Fi, gõ thẳng vào ô search ở màn hình chính:

```none
;kpm update
;kpm install koreader
```

KPM sẽ tải gói KOReader (khoảng 41 MB) rồi giải nén, cứ để nó chạy:

![](https://images.viblo.asia/c6526a03-a745-43cd-8655-cb845fd48edd.jpg)


Đợi chút, màn hình chính có thêm cuốn **KOReader**. Bấm vào là chạy.

Mặc định KOReader mở ra file browser chứ ko phải thư viện có bìa như Kindle. Mình vào thư mục sách, nhấn giữ thư mục và chọn **Set as HOME folder** để lần sau vào thẳng.

### Bước 6: Xử lý đống sách KFX

Đây là chỗ mình mất nhiều thời gian nhất. Thư viện của mình có 36 cuốn KFX, hầu hết là sách tự gửi qua email `@kindle.com`, và KOReader ko đọc được KFX. Cách xử lý:

- Cài [Calibre](https://calibre-ebook.com/), vào **Preferences => Plugins => Get new plugins**, cài plugin **KFX Input**.
- Chuyển hàng loạt bằng `ebook-convert`:

```none
$kfx = "D:\documents\Downloads\Items01\KFX"   # thư mục chứa file .kfx trên Kindle của bạn
$out = "$env:USERPROFILE\Documents\kindle-epub"
New-Item -ItemType Directory -Force -Path $out | Out-Null
Get-ChildItem -LiteralPath $kfx -Filter *.kfx | ForEach-Object {
  & "C:\Program Files\Calibre2\ebook-convert.exe" $_.FullName (Join-Path $out ($_.BaseName + ".epub"))
}
```

Mình convert thẳng từ ổ Kindle, để nguyên các thư mục `.sdr` nằm cạnh file `.kfx`.

Kết quả: 35/36 cuốn chuyển ngon, cuốn còn lại là sách mẫu có DRM, bỏ qua.

> Cách này chỉ dùng được với sách bạn tự gửi (ko có DRM). Sách mua trên Amazon có DRM thì cứ đọc bằng reader gốc. Mình ko hướng dẫn gỡ DRM.

Một điểm trừ: sách convert từ KFX bị cắt thành cả nghìn file HTML nhỏ (Dư Tội có 1017 file), lần đầu mở trong KOReader mất gần 30 giây. Mấy cuốn dài mình có gộp lại còn khoảng 60 file. Sách nhiều ảnh thì resize ảnh về 1072x1448 (độ phân giải của PW4) và chuyển grayscale, cuốn truyện tranh 64 MB còn 35 MB.

### Bước 7: Cho máy chạy nhanh hơn với no-framework mode

KOReader có chế độ tắt luôn giao diện Java của Amazon để giải phóng RAM. Đây là thứ làm con PW4 2018 nhanh lên rõ nhất. KPM ko tạo sẵn shortcut cho chế độ này, nên mình tạo thêm 1 file `KOReader (no framework).sh` trong thư mục `documents`:

```none
#!/bin/sh
# Name: KOReader (no framework)
# Author: me
# DontUseFBInk

if command -v setsid >/dev/null 2>&1; then
    setsid /bin/sh /mnt/us/koreader/koreader.sh --framework_stop >/dev/null 2>&1 &
else
    nohup /bin/sh /mnt/us/koreader/koreader.sh --framework_stop >/dev/null 2>&1 &
fi
```

Nó hiện ra như 1 cuốn sách, bấm vào là vào KOReader ở chế độ no-framework. Một vài điều mình rút ra sau khi dùng:

- Đọc nhanh hơn thấy rõ.
- Thoát ra thì chậm vì máy phải khởi động lại toàn bộ giao diện Amazon. Có lần màn hình trắng lâu quá, phải restart(nhấn giữ nguồn), máy lên lại bình thường, ko mất gì. Nên đọc xong mình chỉ bấm nút nguồn cho ngủ, ko thoát.
![](https://images.viblo.asia/ab224c16-592b-45c8-ba64-4d9c4b4cea6c.jpg)

- Trong chế độ này mình thử kết nối Calibre qua Wi-Fi thì báo connection fail, nên khi cần gửi sách thì mở bằng KOReader thường.

### Bước 8: Gửi sách qua Wi-Fi, khỏi cắm cáp

KOReader có sẵn plugin Calibre:

1. Trên Calibre: **Connect/share => Start wireless device connection**, cho phép qua firewall.
2. Trên KOReader (bản thường, ko phải no-framework): **Tools => Calibre => Connect**, lần đầu nó hỏi thư mục nhận sách.
3. Chọn sách trong Calibre, **Send to device**.

KOReader tự dò ra Calibre trong mạng LAN. Ko dò được thì nhập tay IP máy tính, cổng `9090`.

### Bonus: Quick panel kiểu Android

Menu mặc định của KOReader hơi nhiều tầng, nên mình viết thêm 1 plugin nhỏ: vuốt từ mép trên xuống là ra bảng cài đặt nhanh giống Android (độ sáng, Wi-Fi, chế độ đêm, mục lục, cỡ chữ, về thư mục chính, thoát...). Chạm mép trên vẫn mở menu cũ như bình thường.

![](https://raw.githubusercontent.com/heliakos/quickpanel.koplugin/main/docs/screenshot.png)

Repo: [heliakos/quickpanel.koplugin](https://github.com/heliakos/quickpanel.koplugin). Cài bằng cách chép thư mục vào `koreader/plugins/` rồi khởi động lại KOReader.

Trong lúc viết plugin mình có 1 pha "toang" khá vui: vuốt xuống phát là màn hình trắng tinh, KOReader đứng im.

![](koreader-man-hinh-trang.jpg)

Lý do là KOReader truyền vào plugin một biến tên `dialog` trỏ tới chính màn hình chính, plugin mình lại cũng đặt tên bảng là `dialog`, thế là "đóng bảng" thành ra đóng luôn KOReader :v. Từ đó mình test mọi thay đổi trên KOReader emulator (bản Linux chính thức, chạy dưới Xvfb ở độ phân giải PW4) trước khi chép lên máy thật. Script test cũng có trong repo.

### Một số điều cần chú ý

- **Ko bao giờ update firmware** sau khi jailbreak. Thỉnh thoảng vào Device info kiểm tra số firmware vẫn giữ nguyên.
- Muốn **factory reset** hay đổi firmware thì đọc kỹ hướng dẫn trên kindlemodding trước, làm sai có thể khoá máy.
- Cắm cáp mà ko thấy ổ Kindle trên máy tính: thoát KOReader trước rồi cắm lại.
- Sau khi chép hoặc dời nhiều sách, reader gốc của Kindle sẽ index lại, máy chậm một lúc. Cứ để nó chạy xong.
- Highlight và vị trí đọc của KOReader nằm trong các thư mục `.sdr` cạnh từng cuốn sách và trong `koreader/settings`. Nhớ backup định kỳ.

### Kết luận

Sau vài buổi loay hoay, con PW4 từ chỗ nằm ngăn kéo đã dùng lại ngon lành: mở sách nhanh, đọc được EPUB/PDF thoải mái, gửi sách qua Wi-Fi, thư viện xếp gọn theo chủ đề. Nếu bạn cũng có con Kindle cũ đang bám bụi thì thử xem, đáng công lắm.

Hi vọng bài viết này hữu ích với bạn đọc. Thanks for reading and happy reading!!!

### Tham khảo

- [Jailbreaking Your Kindle - KindleModding](https://kindlemodding.org/jailbreaking/)
- [Jailbreak Wizard](https://kindlemodding.org/jailbreak-wizard.html)
- [SpiderCat](https://kindlemodding.org/jailbreaking/SpiderCat/)
- [Getting KOReader](https://kindlemodding.org/jailbreaking/whats-next/getting-koreader/)
- [Kindle-Filler-Disk](https://github.com/bastianmarin/Kindle-Filler-Disk)
- [KOReader](https://github.com/koreader/koreader)
- [quickpanel.koplugin](https://github.com/heliakos/quickpanel.koplugin)

[Kindle](https://viblo.asia/tags/kindle) [KOReader](https://viblo.asia/tags/koreader) [Jailbreak](https://viblo.asia/tags/jailbreak)
