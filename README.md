# Gộp dữ liệu sàn Shopee & TikTok

Trang web thay cho 3 file `.bat` + 3 script Python, chạy hoàn toàn trong trình duyệt:

| Bước | Thư mục đầu vào | File kết quả (trong `ket_qua/`) |
|---|---|---|
| 1. Gộp tiền về ví Shopee | `Tiền về ví shopee/THÁNG N/` | `tien ve vi shopee.xlsx` |
| 2. Gộp doanh thu & phí Shopee | `doanh thu và phí shopee/<thư mục con>/` | `doanh thu va chi phi shopee.xlsx` (sheet Doanh thu + Adjustment) |
| 3. Gộp doanh thu & phí TikTok | `doanh thu và phí tiktok/THÁNG N/` | `doanh thu va chi phi tiktok.xlsx` |

File dữ liệu **không được tải lên máy chủ nào**; mọi xử lý chạy ngay trên máy người dùng. Repo chỉ chứa mã nguồn, không chứa dữ liệu bán hàng.

## Cách dùng

1. Mở trang bằng **Chrome hoặc Edge** trên máy tính.
2. Bấm **Kết nối thư mục**, chọn thư mục lớn chứa dữ liệu (thư mục "GỬI AI"). Trang tự tìm 3 thư mục trên (tên có dấu hay không dấu đều được) và các thư mục tháng bên trong.
3. Bấm **Chạy cả 3 bước** (hoặc chạy từng bước). Kết quả được lưu thẳng vào thư mục `ket_qua` cạnh 3 thư mục dữ liệu, đúng tên file như script Python. Cũng có nút tải về ở từng bước.
4. Lần sau mở trang, bấm **Dùng lại thư mục** là chạy tiếp.

Trình duyệt khác (Safari, Firefox) dùng nút **Chọn thư mục**; kết quả sẽ được tải về máy thay vì lưu vào `ket_qua`.

Ô **Năm cho nhãn tháng** dùng cho cột Tháng của bước 1 và 3 (script cũ cố định 2026). Bước 2 vẫn lấy tháng/năm theo tên file Income như script cũ.

## Giữ đúng quy tắc của script Python

- Bước 1: lấy sheet đang mở, dò dòng tiêu đề "Ngày" trong 30 dòng đầu, lấy 8 cột, bỏ dòng trống, thêm Tháng + Tên Shop (lấy từ đuôi tên file).
- Bước 2: sheet "Doanh thu" và "Adjustment", tiêu đề dò động (ô A = "Mã giao dịch"), "Phí thanh toán" gộp vào "Phí xử lý giao dịch", phí giữ nguyên dấu âm, bỏ dòng không có mã đơn; Adjustment bỏ dòng không có số tiền điều chỉnh. Không tin vùng "dimension" khai báo sai trong file, bỏ qua file tạm `~$`.
- Bước 3: nhận sheet "Order details" hoặc "Chi tiết đơn hàng", gộp về tên cột tiếng Việt.
- Khác biệt duy nhất: script Python bước 2 và 3 chỉ đọc tới dòng 20.000 của mỗi file; trang web đọc đủ và hiện lưu ý nếu có file dài hơn.

Đã kiểm tra trên bộ dữ liệu mẫu cùng cấu trúc: 3 file kết quả trùng khớp từng ô và định dạng với file do script Python tạo ra. File lớn (50.000 dòng) xử lý khoảng 7 giây, trang không bị đơ nhờ Web Worker.

## Đưa lên GitHub Pages

1. Tạo repo mới trên GitHub, tải `index.html` và `README.md` lên.
2. Vào **Settings → Pages**, phần *Build and deployment* chọn **Deploy from a branch**, branch `main`, thư mục `/ (root)`, bấm **Save**.
3. Sau 1-2 phút, link có dạng `https://<tên-tài-khoản>.github.io/<tên-repo>/`.

`index.html` đã gộp sẵn thư viện SheetJS 0.18.5, mở trực tiếp file bằng Chrome/Edge cũng chạy được, không cần mạng. Muốn sửa tên cột hay alias, mở `index.html`, tìm `CẤU HÌNH`.
