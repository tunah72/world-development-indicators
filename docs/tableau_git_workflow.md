# Quy trình Hợp tác Tableau qua Git/GitHub (Cơ chế Lock file)

Tài liệu này hướng dẫn chi tiết **Quy trình làm việc Tuần tự (Sequential Workflow) dựa trên cơ chế Khóa file (Lock file)** — quy trình đã được nhóm thống nhất lựa chọn để cùng phát triển file Tableau Packaged Workbook (`WDI_Dashboard.twbx`) mà không bị ghi đè dữ liệu hoặc gặp xung đột Git (Merge Conflict).

---

## 🔒 Quy trình Chính: Làm việc Tuần tự (Lock-file)
*Tất cả thành viên làm việc trực tiếp trên file duy nhất `WDI_Dashboard.twbx`. Tại một thời điểm, chỉ duy nhất **01 thành viên** được quyền sửa file.*

### 📋 Checklist các bước thực hiện:

```mermaid
graph TD
    A[Bắt đầu] --> B[1. Chạy git pull]
    B --> C[2. Nhắn nhóm chat xin LOCK file]
    C --> D[3. Thực hiện sửa trên file chính]
    D --> E[4. Lưu & xuất file .twbx]
    E --> F[5. Chạy git add, commit, push]
    F --> G[6. Nhắn nhóm chat UNLOCK file]
    G --> H[Hoàn thành]
```

### Chi tiết từng bước:

#### 1. Cập nhật code mới nhất
Trước khi mở Tableau, bạn **bắt buộc** phải kéo phiên bản mới nhất từ GitHub về máy để tránh ghi đè lên bài của người trước:
```bash
git pull origin main
```

#### 2. Thông báo Khóa file (LOCK) trên nhóm chat
Nhắn tin lên nhóm chat chung (Zalo/Messenger) theo cú pháp:
> **"🔒 [Tên] đang sửa file WDI_Dashboard.twbx, mọi người vui lòng không mở/sửa file nhé."**
*Ví dụ: "🔒 Trí đang sửa file WDI_Dashboard.twbx, mọi người vui lòng không mở/sửa file nhé."*

#### 3. Thực hiện công việc cá nhân
1.  Mở file `WDI_Dashboard.twbx` bằng phần mềm Tableau.
2.  Tạo Worksheet và Dashboard của mục tiêu (MT) mình phụ trách.
3.  **Bắt buộc tuân thủ quy ước đặt tên** (Xem lại [plan.md](file:///d:/monhoc_D/Data%20Visualization/world-development-indicators/plan.md#L108-L162)):
    *   Worksheet: `<Tên>_<số thứ tự 2 chữ số>_<mô tả ngắn>` (ví dụ: `XuanTri_01_CO2_PerCapita_IG`).
    *   Dashboard cá nhân: Tên ngắn tiếng Anh (ví dụ: `CO2_Per_Capita`).

#### 4. Lưu và Xuất file
Sau khi hoàn thành, bạn thực hiện lưu workbook lên Tableau Public rồi tải về (để đóng gói dữ liệu), sau đó **lưu đè lên chính file** `WDI_Dashboard.twbx` cũ trong thư mục dự án (Xem chi tiết cách xuất tại [tableau_public_guide.md](file:///d:/monhoc_D/Data%20Visualization/world-development-indicators/docs/tableau_public_guide.md#L77-L98)).

#### 5. Commit và Push lên GitHub ngay lập tức
Đóng Tableau và chạy các lệnh Git sau ở Terminal để cập nhật file lên GitHub:
```bash
git add WDI_Dashboard.twbx
git commit -m "feat(tableau): add worksheets and dashboard for MT2 - Xuan Tri"
git push origin main
```

#### 6. Thông báo Mở khóa (UNLOCK)
Sau khi push thành công, nhắn tin lên nhóm chat chung để giải phóng file cho các thành viên khác:
> **"🔓 [Tên] đã push xong và UNLOCK file WDI_Dashboard.twbx. Mọi người có thể vào làm tiếp!"**
*Ví dụ: "🔓 Trí đã push xong và UNLOCK file WDI_Dashboard.twbx. Mọi người có thể vào làm tiếp!"*

---

## 🛠️ Cách xử lý khi gặp Xung đột Git (Merge Conflict)

Nếu vô tình có hai thành viên cùng sửa file `WDI_Dashboard.twbx` song song (do quên lock file hoặc quên pull bản mới nhất), người push sau sẽ bị Git báo lỗi `Rejected / Conflict`. Vì `.twbx` là file nhị phân, Git không thể tự gộp dòng. 

Hãy bình tĩnh xử lý theo các bước sau để **không bị mất bài làm**:

1.  **Backup file hiện tại của bạn:** Copy file `WDI_Dashboard.twbx` hiện tại trên máy của bạn ra màn hình Desktop và đổi tên thành `WDI_Dashboard_Backup.twbx`.
2.  **Khôi phục file chuẩn trên GitHub về máy:**
    ```bash
    # Khôi phục file WDI_Dashboard.twbx về trạng thái sạch trước khi sửa
    git checkout -- WDI_Dashboard.twbx
    # Kéo bản mới nhất (có chứa bài của thành viên khác) từ server về
    git pull origin main
    ```
3.  **Gộp bài làm của bạn vào lại file chính:**
    *   Mở file `WDI_Dashboard.twbx` vừa pull về bằng Tableau.
    *   Trên thanh Menu, chọn **File** ➔ **Import Workbook...** (Nhập bảng tính...).
    *   Chọn file `WDI_Dashboard_Backup.twbx` ngoài Desktop của bạn.
    *   Tableau sẽ tự động import toàn bộ các Worksheet, Dashboard và Calculated Field của bạn vào file chính một cách hoàn hảo mà không làm mất bài của người khác.
4.  **Lưu và Push lại:** Thực hiện xuất file `.twbx` đè lên file chính, sau đó chạy `git add`, `git commit`, `git push` và thông báo UNLOCK file.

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
