# Tiền nong v6.4: đưa lên GitHub mới và build file APK

Không cần Android Studio. Làm trên máy tính, bằng trình duyệt.

## Trong gói này có gì
- `www/`: ứng dụng (giao diện, tính toán, thư viện đọc Excel đóng gói sẵn để chạy offline).
- `android-res/`: icon app (hình gia đình), khóa ký cố định và icon thông báo.
- `.github/workflows/`: hai quy trình tự động: **Build APK** và **Deploy web**.
- `workflows-copy/`: bản sao hai file trên, dùng khi thư mục `.github` bị bỏ sót lúc tải lên.
- `package.json`, `capacitor.config.json`, `.gitignore`: cấu hình đóng gói Android.

## Bước 1. Tạo kho mới
1. Đăng nhập github.com → dấu **+** góc trên bên phải → **New repository**.
2. Đặt tên `tien-nong`, chọn **Private** nếu bạn không muốn ai thấy icon gia đình, hoặc **Public** nếu muốn có link web chia sẻ (xem mục "Public hay Private" bên dưới). Bấm **Create repository**.

## Bước 2. Tải mã lên
1. Giải nén file zip.
2. Trong kho mới, bấm **uploading an existing file**.
3. Kéo thả TOÀN BỘ nội dung đã giải nén vào (gồm `www`, `android-res`, `.github`, `workflows-copy`, `package.json`, `capacitor.config.json`, `.gitignore`, `HUONG-DAN.md`). Bấm **Commit changes**.
4. Kiểm tra tab **Actions**: phải thấy hai mục **Build APK** và **Deploy web**.
   Nếu không thấy thì thư mục `.github` chưa lên. Bấm **Add file → Create new file**, gõ tên `.github/workflows/build-apk.yml`, dán nội dung từ `workflows-copy/build-apk.yml`, rồi Commit. Làm tương tự với `deploy-web.yml`.

## Bước 3. Build APK
1. Tab **Actions → Build APK → Run workflow**. (Commit ở bước 2 cũng đã tự chạy một lần.) Chờ 5 đến 10 phút đến khi có dấu tích xanh.
2. Mở lần chạy đó, kéo xuống mục **Artifacts**, tải `tien-nong-apk`, giải nén ra `app-debug.apk`.
3. Chép sang điện thoại, mở lên và cài. Android sẽ hỏi cho phép cài từ nguồn không rõ, hãy cho phép.
4. Nếu build lỗi (dấu X đỏ), chép vài dòng lỗi cuối và gửi lại cho Claude.

## Bước 4 (tùy chọn). Link web để chia sẻ
Chỉ dùng được khi kho là **Public**. Vào **Settings → Pages → Source: GitHub Actions**, rồi chạy **Deploy web** trong tab Actions. Link có dạng `https://<tên-đăng-nhập>.github.io/tien-nong/`. Tên đăng nhập là tên trong địa chỉ trang cá nhân `github.com/<tên>`, không phải email.

## Lần đầu mở app
1. Mục **Dữ liệu → Nhập từ file Excel** (file QuanLyTaiSan_TienNong .xlsx), hoặc **Khôi phục từ file sao lưu**.
2. Mục **Dữ liệu → Khóa API DLPL**: dán khóa `DLPL_API_KEY` của bạn, rồi vào **Tài sản → Cập nhật giá**.
3. Mục **Dữ liệu → Nhắc đáo hạn**: kiểm tra giờ nhắc (mặc định 08:30 trước hạn 30, 7, 1 ngày; 09:00 ngày đáo hạn), bấm **Gửi thử thông báo** và cho phép thông báo khi Android hỏi.
4. Bấm **Sao lưu ra file** định kỳ. Dữ liệu chỉ nằm trong điện thoại, gỡ app là mất.

## Public hay Private
- Kho **Public**: ai cũng xem được mã, icon gia đình và khóa ký debug. Có link web chia sẻ.
- Kho **Private**: build APK vẫn chạy bình thường, nhưng GitHub Pages không dùng được (cần gói trả phí). Bạn chia sẻ bằng file APK.
- Dù chọn gì, gói này **không chứa** số dư, số tài khoản hay khóa API của bạn. Đừng tải file sao lưu (`sao-luu-*.json`), file Excel dữ liệu thật hay `sotietkiem-*.json` lên kho.

## Cập nhật sau này
Khóa ký đã cố định trong gói, nên các bản APK sau cài đè được lên bản này mà không mất dữ liệu. Nếu bạn đang dùng app build từ kho cũ (khóa ký khác), lần đầu phải Sao lưu → gỡ app cũ → cài app mới → Khôi phục.

## Lưu ý
- APK này là bản tự ký, dùng cho cá nhân và người quen. Đưa lên CH Play cần khóa ký riêng và thiết lập khác.
- Thông báo chỉ chạy trong app APK, không chạy trong trình duyệt.

## Cập nhật từ v5 lên v6
Chỉ cần thay file `www/index.html` trong kho: mở thư mục `www`, bấm **Add file → Upload files**, kéo file `index.html` mới vào (ghi đè) rồi **Commit**. GitHub tự build lại APK, khóa ký không đổi nên cài đè được và không mất dữ liệu. Vẫn nên Sao lưu ra file trước khi cài.

## Mới trong v6
- Biểu đồ tròn 3D hiển thị đầy đủ, không bị cắt viền.
- Tài sản: bảng kết quả cập nhật giá (thành công / lỗi, giá mua - bán, thời điểm), chi tiết từng tài sản, thêm tài sản tự do (đất, nhà ở, xe...), bán theo % và tăng trưởng theo giá bán gần nhất.
- Tiết kiệm: thẻ mới có thanh tiến độ kỳ hạn, nhãn trạng thái xanh / cam / đỏ, bộ lọc, tổng hợp theo ngân hàng, chi tiết kèm biểu đồ tăng trưởng lãi.
- Mục Dữ liệu có thẻ Giới thiệu (About).

## Mới trong v6.1 (sửa lỗi cập nhật giá)
- Gọi API tuần tự, có khoảng nghỉ, tự thử lại khi gặp lỗi 429 (vượt giới hạn lượt gọi). Mỗi nhà vàng chỉ gọi 1 lần cho cả vàng miếng và vàng nhẫn.
- Mặc định chỉ cập nhật các mã bạn đang giữ; tick "Cập nhật tất cả 12 mã" nếu muốn cập nhật hết.
- Đọc dữ liệu API linh hoạt hơn. Vàng nhẫn không còn lấy nhầm giá vàng miếng; nếu API không có mục khớp thì báo rõ, không ghi giá sai.
- Tự quy đổi giá lượng/chỉ khi API trả sai đơn vị (có ghi chú trong bảng kết quả).
- Bảng kết quả hiện lý do lỗi và mẫu dữ liệu API, có nút "Sao chép chẩn đoán lỗi".

## Mới trong v6.2 (cập nhật giá theo đúng cấu trúc API thật)
- Đọc đúng các trường thật của API (`brand_name`, `product_name`, `buy_price`, `sell_price`, `price_date`). Dòng chỉ có giá mua (giá bán null) vẫn dùng được.
- Với mỗi sản phẩm lấy dòng có ngày mới nhất, không lấy nhầm dòng cũ.
- Lấy giá vàng của mọi hãng chỉ trong vài lượt gọi (đọc nhiều trang, tự hạ số dòng mỗi trang nếu API từ chối), rồi tự ghép theo tên sản phẩm. Nếu danh sách chung rỗng thì mới gọi từng hãng.
- Gặp lỗi 429 thì dừng, giữ giá cũ và không gọi thêm.
- Trong bảng "Kết quả cập nhật giá" mỗi mã có ô **chọn sản phẩm** để bạn tự ghép khi tự động ghép chưa đúng. Lựa chọn được nhớ cho các lần cập nhật sau.
- Nút **Sao chép chẩn đoán lỗi** kèm danh mục sản phẩm API để gửi lại cho Claude khi cần.

## Mới trong v6.3 (khớp với dữ liệu API thật)
- API hiện chỉ trả giá của **SJC** (vàng miếng) và **PNJ**. Các hãng DOJI, Bảo Tín Minh Châu, Phú Quý, Mi Hồng không có dữ liệu; app gom các mã này vào mục riêng "API chưa có dữ liệu", không còn báo như lỗi. Với các mã đó bạn nhập giá tay, hoặc chọn một sản phẩm tương đương (ví dụ giá SJC) bằng ô chọn sản phẩm.
- PNJ vàng miếng được ghép với "Vàng PNJ - Phượng Hoàng", PNJ nhẫn với "Nhẫn Trơn PNJ 999.9".
- SJC không có sản phẩm nhẫn: app dùng giá vàng miếng SJC quy đổi ra chỉ và ghi rõ "Ước tính" trong bảng kết quả.
- Bảng kết quả hiển thị số trang và số dòng API đã đọc, để biết dữ liệu có bị cắt hay không.

## Mới trong v6.4: tự kiểm tra icon gia đình khi build
Quy trình Build APK nay có 2 bước kiểm tra:
- **Trước khi build:** so sánh từng file icon trong thư mục `android-res` với file thực sự được đưa vào ứng dụng. Thiếu hoặc sai file nào thì build **dừng lại và báo lỗi rõ ràng**, thay vì âm thầm ra APK mang icon mặc định.
- **Sau khi build:** liệt kê icon foreground có trong file APK.
Kết quả hiện ở trang của lần chạy (Actions, bấm vào lần chạy, mục **Summary**) với dòng "Icon gia đình đã được áp dụng".

Quy trình cũng bỏ phụ thuộc vào `rsync` và ghi đè cả các thư mục icon theo phiên bản Android khác (nếu mẫu có).

### Cách cập nhật (cần sửa file quy trình, không chỉ index.html)
1. Mở `.github/workflows/build-apk.yml` trong kho, bấm biểu tượng bút chì, xóa hết, dán nội dung file `workflows-copy/build-apk.yml` của gói này, rồi **Commit**.
2. Kiểm tra kho có thư mục `android-res` với các thư mục `mipmap-mdpi`, `mipmap-hdpi`, `mipmap-xhdpi`, `mipmap-xxhdpi`, `mipmap-xxxhdpi`, `mipmap-anydpi-v26`, `values`. Nếu thiếu, tải lại cả thư mục này lên.
3. Thay `www/index.html` rồi Commit để build.

### Nếu icon trên điện thoại vẫn không phải ảnh gia đình
- Xem mục Summary của lần build: có dòng "Icon gia đình đã được áp dụng" và md5 `891fa4c34820` thì APK đã chứa đúng icon.
- Màn hình chính có thể còn lưu icon cũ: khởi động lại điện thoại, hoặc Cài đặt, Ứng dụng, chọn Trình chạy màn hình chính (launcher), Bộ nhớ, Xóa bộ nhớ đệm. Cách chắc chắn nhất là Sao lưu, gỡ app, cài lại, Khôi phục.
