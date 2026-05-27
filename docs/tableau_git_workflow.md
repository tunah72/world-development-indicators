# Hướng dẫn Workflow Hợp tác Tableau & Git/GitHub

Tài liệu này hướng dẫn quy trình làm việc nhóm khi cùng phát triển file Tableau Packaged Workbook (`.twbx`) trong môi trường Git.

> [!IMPORTANT]
> **Vấn đề cốt lõi:**
> File `.twbx` là file nén nhị phân (zip) chứa XML và dữ liệu. Git **không thể tự động merge** các thay đổi từ 2 người sửa cùng một lúc. Nếu hai thành viên sửa cùng một file `.twbx` song song và push lên, Git sẽ báo lỗi **Merge Conflict** và không thể giải quyết bằng cách trộn dòng code thông thường.

Để giải quyết vấn đề này, nhóm chúng ta thống nhất áp dụng một trong hai quy trình (workflow) dưới đây. **Khuyến nghị sử dụng Quy trình 1** để làm việc song song hiệu quả nhất.

---

## 🔄 Quy trình 1: Làm việc Song song (Khuyên dùng)
*Mỗi thành viên làm việc trên file riêng của mình, sau đó Leader hoặc người phụ trách lắp ráp (Trung Kiên) sẽ gộp các file lại.*

### Bước 1: Nhân bản file cá nhân
Mỗi thành viên nhân bản file chính `WDI_Dashboard.twbx` thành một file riêng mang tên mình trong thư mục gốc của dự án:
*   **Tuấn Anh:** `WDI_Dashboard_TuanAnh.twbx`
*   **Xuân Trí:** `WDI_Dashboard_XuanTri.twbx`
*   **Đức Phúc:** `WDI_Dashboard_DucPhuc.twbx`
*   **Trung Kiên:** Làm việc trực tiếp trên file gốc `WDI_Dashboard.twbx` (hoặc `WDI_Dashboard_TrungKien.twbx`)

### Bước 2: Thực hiện công việc cá nhân
1.  Mở file cá nhân bằng Tableau Public.
2.  Tạo các Worksheet và Dashboard của mục tiêu (MT) mình phụ trách.
3.  **Bắt buộc tuân thủ quy ước đặt tên** (Xem lại [plan.md](file:///d:/monhoc_D/Data%20Visualization/world-development-indicators/plan.md#L108-L162)):
    *   Worksheet: `<Tên>_<số thứ tự>_<mô tả ngắn>` (ví dụ: `XuanTri_01_CO2_PerCapita_IG`).
    *   Dashboard cá nhân: Tên ngắn tiếng Anh (ví dụ: `CO2_Per_Capita`).
4.  Lưu và xuất file `.twbx` cá nhân đè lên file cá nhân của mình trong thư mục dự án (tham khảo cách xuất trong [tableau_public_guide.md](file:///d:/monhoc_D/Data%20Visualization/world-development-indicators/docs/tableau_public_guide.md#L77-L98)).

### Bước 3: Commit và Push file cá nhân lên GitHub
Mỗi người tự commit và push file của riêng mình lên GitHub. Vì tên các file khác nhau, Git sẽ không bao giờ báo xung đột!
```bash
# Ví dụ đối với Xuân Trí:
git add WDI_Dashboard_XuanTri.twbx
git commit -m "feat(tableau): add worksheets and dashboard for MT2"
git push origin main
```

### Bước 4: Lắp ráp (Import) vào file chính (Trung Kiên phụ trách)
Khi mọi người đã push xong file cá nhân lên GitHub, người lắp ráp thực hiện gộp dữ liệu:
1.  Chạy `git pull` để lấy tất cả các file `.twbx` cá nhân mới nhất về máy.
2.  Mở file chính `WDI_Dashboard.twbx` bằng Tableau.
3.  Trên thanh Menu chọn **File** ➔ **Import Workbook...** (Nhập bảng tính...).
4.  Chọn file cá nhân (ví dụ: `WDI_Dashboard_XuanTri.twbx`) và click **Open**. Tableau sẽ tự động copy toàn bộ các Worksheet, Dashboard và các Calculated Field từ file của Trí sang file chính!
5.  Lặp lại bước trên cho các file của Tuấn Anh và Đức Phúc.
6.  **Xử lý trùng lặp Data Source (nếu có):**
    *   Khi import, Tableau có thể tạo ra các bản sao Data Source giống nhau.
    *   Để tối ưu dung lượng, click chuột phải vào Data Source mới import ➔ Chọn **Replace Data Source...**.
    *   Thay thế bằng Data Source gốc của file chính, sau đó click chuột phải vào Data Source phụ và chọn **Close**.
7.  Tiến hành lắp ráp các KPI widget vào trang `Overview` và thiết lập các Action điều hướng.
8.  Lưu file chính `WDI_Dashboard.twbx` và push lên GitHub. Xóa hoặc giữ lại các file cá nhân trên Git tùy theo thống nhất (khuyên giữ lại làm backup).

---

## 🔒 Quy trình 2: Làm việc Tuần tự (Cơ chế Khóa file)
*Tất cả mọi người cùng sửa trên file duy nhất `WDI_Dashboard.twbx`, nhưng tại một thời điểm chỉ có 1 người được phép sửa.*

### Bước 1: Kiểm tra và thông báo Khóa file (Lock)
1.  Trước khi mở Tableau, chạy `git pull` để đảm bảo đang có bản mới nhất.
2.  Nhắn tin lên nhóm chat (Zalo/Messenger): **"Trí đang sửa file WDI_Dashboard.twbx nha, mọi người đừng đụng vào"** để lock file.

### Bước 2: Thực hiện chỉnh sửa
1.  Mở file chính `WDI_Dashboard.twbx` và làm việc.
2.  Sau khi hoàn thành, xuất và lưu đè lên chính file `WDI_Dashboard.twbx`.

### Bước 3: Commit, Push & Mở khóa (Unlock)
1.  Chạy các lệnh Git để push file lên:
    ```bash
    git add WDI_Dashboard.twbx
    git commit -m "feat(tableau): add worksheets for MT2 - Xuan Tri"
    git push origin main
    ```
2.  Nhắn tin lên nhóm: **"Trí push xong rồi, file đã được unlock, mọi người vào làm nha"**.

---

## 🛠️ Cách xử lý khi gặp Xung đột Git (Merge Conflict)

Nếu vô tình có 2 người cùng sửa file `WDI_Dashboard.twbx` song song và push lên, người push sau sẽ bị Git từ chối (`Rejected / Merge Conflict`). Hãy xử lý bình tĩnh theo các bước sau:

1.  **Backup file hiện tại của bạn:** Copy file `WDI_Dashboard.twbx` hiện tại trên máy của bạn ra màn hình Desktop và đổi tên thành `WDI_Dashboard_Backup.twbx`.
2.  **Khôi phục file từ server:** Chạy lệnh để lấy file sạch từ nhánh `main` về máy:
    ```bash
    # Khôi phục file WDI_Dashboard.twbx về trạng thái commit gần nhất
    git checkout -- WDI_Dashboard.twbx
    # Pull code mới nhất từ server về
    git pull origin main
    ```
3.  **Gộp thay đổi bằng Import:**
    *   Mở file `WDI_Dashboard.twbx` vừa pull về.
    *   Vào **File** ➔ **Import Workbook...** ➔ Chọn file `WDI_Dashboard_Backup.twbx` trên Desktop của bạn.
    *   Tableau sẽ import phần bài làm của bạn vào lại file chính.
4.  **Lưu và Push lại:** Lưu file `WDI_Dashboard.twbx` và tiến hành commit, push như bình thường.

---

## 📌 Nhắc nhở nhanh về Quy ước thiết kế (từ `plan.md`)

*   **Bảng màu nhóm thu nhập (Income Group):**
    *   🔴 Low income: `#C00000`
    *   🟠 Lower middle income: `#ED7D31`
    *   🔵 Upper middle income: `#5B9BD5`
    *   ⚫ High income: `#1F4E79`
*   **Calculated Field:**
    *   MT3 (Đức Phúc): `co2_total_pct_change`
    *   MT4 (Trung Kiên): `non_renewable_share = 100 - [renewable_share]`
