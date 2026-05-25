# Hướng dẫn Tableau Public cho Nguyễn Trần Trung Kiên

Tài liệu này được biên soạn riêng để giúp bạn cài đặt, thiết lập ban đầu và xuất file đóng gói `.twbx` phục vụ đồ án Lab 2 bằng **Tableau Public** (phiên bản hoàn toàn miễn phí).

---

## 📥 Bước 1: Tải và Cài đặt Tableau Public

1.  **Tải bộ cài đặt:**
    *   Truy cập trang chủ: [Tableau Public Download](https://public.tableau.com/en-us/s/download)
    *   Nhập địa chỉ email của bạn (có thể dùng email sinh viên) và click nút **"DOWNLOAD THE APP"**.
    *   Trang web sẽ tự động tải xuống file cài đặt (dạng `.exe` cho Windows, dung lượng khoảng 400–500 MB).
2.  **Cài đặt:**
    *   Mở file vừa tải xuống.
    *   Tích chọn *"I have read and accept the terms of the license agreement"* (Tôi đã đọc và đồng ý với các điều khoản).
    *   Click **Install** (hoặc đồng ý với quyền Administrator nếu Windows yêu cầu).
    *   Chờ quá trình cài đặt hoàn tất (khoảng 2–3 phút). Phần mềm sẽ tự động khởi động.

---

## 🔌 Bước 2: Kết nối Dữ liệu (Connect Data)

Sau khi cài đặt xong, hãy mở Tableau Public lên. Giao diện trang chủ sẽ xuất hiện.

1.  Tại bảng bên trái, dưới mục **Connect** (Kết nối) ➔ chọn **To a File** ➔ click chọn **Text file** (vì file dữ liệu của chúng ta là định dạng `.csv`).
2.  Tìm và chọn đường dẫn đến file dữ liệu chính đã qua xử lý trong repo của bạn:
    `world-development-indicators/data/processed/WDI_CO2_Energy_Economy_2000_2020.csv`
3.  Tableau sẽ hiển thị bảng dữ liệu xem trước (Data Preview) ở phía dưới. 
    *   Hãy kiểm tra cột `year`: Nếu ở đầu tiêu đề cột có biểu tượng `#` (số), nghĩa là Tableau đã nhận diện đúng kiểu dữ liệu Số nguyên.
    *   Kiểm tra cột `entity_code` và `entity_name`: Có biểu tượng `Abc` (chữ), nghĩa là kiểu Dữ liệu chuỗi.

---

## 🌍 Bước 3: Thiết lập Geographic Role (Bản đồ)

Để vẽ được Bản đồ nhiệt (Choropleth Map), Tableau cần hiểu rằng cột `entity_code` chứa các mã quốc gia (như VNM, CHN, USA).

1.  Tại giao diện Data Source (hoặc ở góc dưới bên trái click vào **Sheet 1** để vào màn hình làm việc).
2.  Ở cột danh sách dữ liệu bên trái (Data Pane), tìm trường `entity_code`.
3.  Click vào biểu tượng chữ `Abc` nhỏ nằm ngay trước chữ `entity_code`.
4.  Chọn **Geographic Role** ➔ Chọn **Country/Region**.
5.  Bạn sẽ thấy biểu tượng của cột `entity_code` chuyển từ `Abc` thành **biểu tượng Quả địa cầu** 🌐. Bây giờ Tableau đã có thể vẽ bản đồ tự động bằng cột này.

---

## 🎨 Bước 4: Thiết lập Bảng màu Income Group

Theo quy ước của nhóm, các Nhóm thu nhập (Income Groups) phải sử dụng màu sắc nhất quán:
*   🔴 Low income: `#C00000`
*   🟠 Lower middle income: `#ED7D31`
*   🔵 Upper middle income: `#5B9BD5`
*   ⚫ High income: `#1F4E79`

Cách gán màu trong Tableau:
1.  Kéo trường dữ liệu `income_group` thả vào ô **Color** trên thẻ **Marks** ở giữa màn hình.
2.  Một bảng chú thích màu sắc (Legend) sẽ xuất hiện ở góc phải. Double-click vào bảng màu này để mở hộp thoại **Edit Colors**.
3.  Double-click vào từng nhóm thu nhập (ví dụ: *High income*) và nhập mã màu Hex tương ứng (hoặc chọn màu gần giống trong bảng màu mặc định).
4.  Click **OK** để lưu lại. Tableau sẽ nhớ bảng màu này cho các worksheet tiếp theo.

---

## 🧮 Bước 5: Tạo Calculated Field (Trường tính toán)

Bạn cần tạo cột `non_renewable_share` (tỷ lệ năng lượng không tái tạo) để vẽ biểu đồ miền (Area Chart).

1.  Tại cột danh sách dữ liệu bên trái, click chuột phải vào một vùng trống bất kỳ hoặc click dấu mũi tên nhỏ ở góc trên bên phải của khung Search ➔ chọn **Create Calculated Field...**
2.  Đặt tên cho trường dữ liệu mới (ô phía trên): `non_renewable_share`
3.  Nhập công thức sau vào khung soạn thảo:
    ```sql
    100 - [renewable_share]
    ```
4.  Nhìn xuống góc dưới hộp thoại thấy dòng chữ màu xanh lá *"The calculation is valid."* (Công thức hợp lệ) ➔ click **OK**.
5.  Cột dữ liệu mới sẽ xuất hiện ở danh sách bên trái dưới dạng số (`#`).

---

## 💾 Bước 6: Cách lưu và xuất file đóng gói `.twbx` từ Tableau Public

> [!WARNING]
> **Điểm đặc thù của Tableau Public:**
> Phiên bản Public **không cho phép** bạn lưu file trực tiếp xuống máy tính của bạn dưới dạng `.twbx` ngay từ đầu. Bạn bắt buộc phải đăng tải lên tài khoản Cloud của Tableau Public trước, sau đó mới tải xuống file `.twbx`.

Các bước thực hiện lưu và chia sẻ file đóng gói:

1.  **Đăng ký tài khoản Tableau Public (nếu chưa có):**
    *   Truy cập [Tableau Public Sign Up](https://public.tableau.com/en-us/s/signup) để tạo tài khoản miễn phí.
2.  **Lưu Workbook từ phần mềm:**
    *   Trên menu trên cùng của Tableau Public, chọn **File** ➔ **Save to Tableau Public As...**
    *   Đăng nhập bằng tài khoản vừa tạo.
    *   Đặt tên cho Workbook: `WDI_Dashboard` và click **Save**.
    *   Tableau sẽ tải workbook lên cloud và tự động mở trang web hiển thị dashboard của bạn trên trình duyệt.
3.  **Tải xuống file `.twbx` về máy tính:**
    *   Tại trang web dashboard trên trình duyệt của bạn, cuộn xuống góc dưới bên phải biểu đồ.
    *   Click vào nút **Download** (biểu tượng mũi tên đi xuống 📥).
    *   Chọn định dạng tải xuống là **Tableau Workbook** ➔ Chọn phiên bản phù hợp và tải về máy.
    *   File tải về chính là file đóng gói dạng `.twbx` (đã bao gồm sẵn file dữ liệu `.csv` bên trong). 
    *   Bạn lấy file `.twbx` này gửi cho nhóm qua Git hoặc Google Drive để các thành viên khác làm việc tiếp theo chuỗi luân phiên.
