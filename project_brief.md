# Tóm tắt Context Đồ án 2: Trực quan hoá WDI bằng Tableau

Tài liệu này tóm tắt toàn bộ bối cảnh, yêu cầu, input/output và kế hoạch chi tiết của Đồ án 2 môn **Trực quan hoá dữ liệu (CSC10108)**, được chuẩn bị riêng cho thành viên **Nguyễn Trần Trung Kiên**.

---

## 👥 1. Bối cảnh & Phân công Nhóm

*   **Đề tài:** Phân tích mối quan hệ giữa phát thải khí nhà kính ($CO_2$), sử dụng năng lượng và phát triển kinh tế toàn cầu giai đoạn 2000–2020 dựa trên dữ liệu World Development Indicators (WDI).
*   **Deadline nộp bài:** **28/05/2026** (rất gấp, còn khoảng 2-3 ngày).
*   **Thành viên & Phân công vai trò:**

| Thành viên | Vai trò chung | Mục tiêu nghiên cứu cá nhân (MT) |
| :--- | :--- | :--- |
| **Tuấn Anh** (Leader) | Viết Intro + Kết luận; Đóng gói & nộp bài | **MT1:** Xu hướng & phân bổ phát thải $CO_2$ tổng thể toàn cầu và khu vực địa lý. |
| **Xuân Trí** | Quay Video 1 (HDSD); Kiểm thử file `.twbx` | **MT2:** Đánh giá $CO_2$ per capita theo nhóm thu nhập & tương quan với GDP. |
| **Đức Phúc** | Lắp ráp báo cáo; Chạy lại Notebook EDA | **MT3:** Phân tích Cường độ Carbon (Carbon Intensity) & tương quan tăng trưởng kinh tế. |
| **Trung Kiên** *(Bạn)* | **Setup file `.twbx` ban đầu**; **Lắp ráp Dashboard Overview**; **Ghép & xuất Video 2**; **Xuất báo cáo PDF** | **MT4:** Nghiên cứu chuyển dịch cơ cấu năng lượng tái tạo (Renewable Energy) giữa các quốc gia/khu vực. |

---

## 📥 2. Chi tiết Input (Dữ liệu)

### 2.1. File dữ liệu chính
*   **Đường dẫn:** [WDI_CO2_Energy_Economy_2000_2020.csv](file:///d:/monhoc_D/Data%20Visualization/world-development-indicators/data/processed/WDI_CO2_Energy_Economy_2000_2020.csv)
*   **Quy mô:** 4,263 dòng × 23 cột.
*   **Đơn vị dòng:** 1 thực thể (Entity) × 1 năm (2000–2020).

### 2.2. Phân cấp Thực thể (Entity levels)
Để tránh tính toán trùng lặp (double-counting), dữ liệu được chia thành các cấp độ thực thể rõ ràng. **Bắt buộc phải filter theo cột `entity_level` tương ứng trước khi trực quan hóa:**

| `entity_level` | Số lượng | Cột filter tương ứng trong Tableau | Ứng dụng |
| :--- | :---: | :--- | :--- |
| **Country** | 190 | `[map_eligible] = TRUE` hoặc `[entity_level] = "Country"` | Vẽ bản đồ, top quốc gia, scatter, box plot phân phối. |
| **World** | 1 | `[entity_code] = "WLD"` | Làm đường baseline toàn cầu. |
| **Income Group** | 4 | `[entity_level] = "Income Group"` | So sánh xu hướng giữa HIC, UMC, LMC, LIC. |
| **Region** | 7 | `[entity_level] = "Region"` | So sánh xu hướng giữa 7 khu vực của World Bank. |
| **OECD** | 1 | `[entity_level] = "OECD"` | Phân tích tham chiếu phụ nếu cần. |

### 2.3. Các trường thông tin (Schema)

*   **Metadata (10 cột):** `entity_code`, `entity_name`, `entity_level`, `aggregate_type`, `year`, `is_country`, `is_wb_aggregate`, `map_eligible`, `region`, `income_group`.
*   **Chỉ số gốc WDI (9 cột):**
    1.  `co2_total_mt`: Tổng phát thải $CO_2$ ($Mt\ CO_2eq$) — *dùng cho MT1, MT3*.
    2.  `co2_per_capita`: Phát thải bình quân đầu người (tấn $CO_2eq$/người) — *dùng cho MT1, MT2, MT3*.
    3.  `carbon_intensity_gdp`: Cường độ carbon ($kg\ CO_2e$ trên mỗi 2021 constant USD GDP) — *dùng cho MT3*.
    4.  `renewable_share`: Tỷ lệ tiêu thụ năng lượng tái tạo (% trong tổng năng lượng tiêu thụ cuối cùng) — *dùng cho MT4*.
    5.  `renewable_elec`: Tỷ lệ điện năng tái tạo (% trong tổng sản lượng điện) — *dùng cho MT4*.
    6.  `energy_per_capita`: Tổng năng lượng tiêu thụ bình quân đầu người ($kg$ dầu quy đổi/người) — *dùng cho MT4*.
    7.  `gdp_per_capita`: GDP bình quân đầu người (Current USD) — *dùng cho MT2, MT3*.
    8.  `gdp_growth`: Tốc độ tăng trưởng GDP (% hàng năm) — *dùng cho MT3*.
    9.  `population`: Tổng dân số (người) — *dùng làm kích thước bong bóng hoặc ngữ cảnh*.
*   **Chỉ số phái sinh (4 cột):**
    *   `co2_pc_index_2000`, `gdp_pc_index_2000`, `co2_total_index_2000` (Chỉ số quy về mốc năm 2000 = 100).
    *   `co2_share_world` (Tỷ trọng phát thải so với toàn cầu cùng năm).

### 2.4. Lưu ý về Dữ liệu thiếu (NaN)
*   **Quyết định chung:** Giữ nguyên NaN để Tableau tự động xử lý (không tự ý nội suy).
*   **Đặc biệt lưu ý đối với MT4 của Trung Kiên:** 
    *   `energy_per_capita` thiếu dữ liệu của **16 quốc gia** (chiếm 20.8% số dòng của Country) do World Bank/IEA không thu thập ở một số đảo quốc nhỏ. Bản đồ năng lượng sẽ có các khoảng trắng nhỏ. Cần ghi chú: *"Coverage: 174/190 quốc gia ISO"*.
    *   `renewable_elec` bị thiếu tản mạn ở 19 quốc gia. Khi vẽ biểu đồ đường (Line chart), hãy bật tùy chọn **"Connect Lines"** trong Tableau để nối các điểm qua khoảng thiếu.

---

## 📤 3. Chi tiết Output (Sản phẩm cần nộp)

Khi nộp bài, đại diện nhóm sẽ nộp một file nén đặt tên dạng `[Tên_Nhóm].zip` chứa cấu trúc như sau:

```text
[Tên_Nhóm]/
├── data/
│   ├── raw/                      # Chứa WDICSV.csv, WDICountry.csv, WDISeries.csv...
│   └── processed/
│       └── WDI_CO2_Energy_Economy_2000_2020.csv
├── notebooks/
│   └── WDI_EDA.ipynb             # Đã chạy lại toàn bộ cells và giữ nguyên output
├── figures/                      # 7 biểu đồ dạng PNG xuất từ quá trình EDA
├── WDI_Dashboard.twbx            # File Tableau Packaged Workbook chính của nhóm
├── video_01_tableau_huongdan.mp4 # Video 1: Hướng dẫn sử dụng Tableau (3-5 phút - Xuân Trí phụ trách)
├── video_02_ketqua_phantich.mp4  # Video 2: Trình bày kết quả (8-12 phút - Trung Kiên ghép từ cả nhóm)
└── [Tên_Nhóm].pdf                # File báo cáo PDF được xuất và ráp từ Tableau + Word
```

---

## 📐 4. Yêu cầu & Quy ước Kỹ thuật (Bắt buộc)

### 4.1. Quy ước phân tích dữ liệu (Rất nghiêm ngặt)
*   **Được phép:** So sánh số liệu cụ thể giữa các nhóm/năm; mô tả tương quan quan sát được; chỉ ra outlier.
*   **KHÔNG được phép:** Nhận định mối quan hệ nhân quả chủ quan (tránh dùng *"do", "vì", "dẫn đến"* nếu không được chứng minh bằng dữ liệu); không dùng tiêu chuẩn ngoài (ví dụ: Hiệp định Paris); không dùng các từ cảm tính như *"đáng lo ngại", "tích cực", "tốt", "xấu"*; không dự báo tương lai.
*   **Nhận xét biểu đồ theo 3 cấp:** 
    1.  *Xu hướng tổng thể* (tăng/giảm/ổn định).
    2.  *Phân bổ* (sự khác biệt giữa các nhóm thu nhập hoặc khu vực).
    3.  *Điểm đặc biệt* (outlier, điểm nhảy vọt).

### 4.2. Quy ước Thiết kế trên Tableau
*   **Đặt tên Worksheet:** `<TênThànhViên>_<ThứTựBiểuĐồ>_<MôTảNgắn>` (Ví dụ: `TrungKien_01_Renewable_Trend`).
*   **Bảng màu nhất quán cho Nhóm thu nhập (Income Groups):**
    *   🔴 **Low income:** `#C00000` (Đỏ)
    *   🟠 **Lower middle income:** `#ED7D31` (Cam)
    *   🔵 **Upper middle income:** `#5B9BD5` (Xanh nhạt)
    *   ⚫ **High income:** `#1F4E79` (Xanh đậm)
*   **Bao phủ biểu đồ:** Cả nhóm phải sử dụng ít nhất **7 loại biểu đồ khác nhau**.
*   **Bố cục Dashboard cá nhân (5 worksheets/dashboard):** Áp dụng phân tầng diện tích:
    *   Hàng trên: Trái (Xu hướng chính, ~40% rộng) | Phải (Xếp hạng/Phân phối, ~60% rộng)
    *   Hàng giữa: Chart trọng tâm (Map/Heatmap/Bubble, 100% rộng)
    *   Hàng dưới: Trái (Bổ trợ 1, ~50% rộng) | Phải (Bổ trợ 2, ~50% rộng)

---

## 🎯 5. Nhiệm vụ Chi tiết của Nguyễn Trần Trung Kiên

### 5.1. Mục tiêu Nghiên cứu cá nhân (MT4)
**Đề tài:** Nghiên cứu chuyển dịch cơ cấu năng lượng tái tạo (Renewable Energy) giữa các quốc gia và khu vực.

#### ❓ 3 Câu hỏi nghiên cứu:
1.  Tỷ lệ năng lượng tái tạo (`renewable_share`) tăng hay giảm bao nhiêu điểm phần trăm ở mỗi Nhóm thu nhập (Income Group) từ năm 2000 đến 2020?
2.  Việc tăng lượng tiêu thụ năng lượng bình quân đầu người (`energy_per_capita`) có đi kèm với việc gia tăng tỷ trọng năng lượng tái tạo hay không?
3.  Khu vực địa lý nào có tốc độ chuyển dịch (tăng trưởng tỷ lệ năng lượng tái tạo) nhanh nhất và chậm nhất?

#### 📊 5 Biểu đồ cần vẽ cho Dashboard `Renewable_Energy`:

| Thứ tự | Tên Worksheet | Loại biểu đồ | Mô tả chi tiết |
| :--- | :--- | :--- | :--- |
| **01** | `TrungKien_01_Renewable_Trend` | **Line chart** | Tỷ lệ năng lượng tái tạo (`renewable_share`) theo 4 Income Group qua các năm. |
| **02** | `TrungKien_02_Energy_StackedArea` | **Area chart (stacked %)** | So sánh cơ cấu năng lượng tái tạo (`renewable_share`) và năng lượng không tái tạo (`non_renewable_share`) theo 7 khu vực địa lý. |
| **03** | `TrungKien_03_ElecPC_Renewable_SC` | **Scatter plot** | Mối tương quan giữa Tổng tiêu thụ năng lượng per capita (Trục X) và Tỷ trọng năng lượng tái tạo (Trục Y). *Lưu ý chú thích thiếu dữ liệu cho 16 quốc gia.* |
| **04** | `TrungKien_04_RenewableChange_Bar` | **Bar chart (ranked)** | Xếp hạng Top 10 và Bottom 10 quốc gia có mức độ thay đổi tỷ lệ năng lượng tái tạo nhiều nhất từ 2000 đến 2020. |
| **05** | `TrungKien_05_Bubble_RE_CO2_GDP` | **Bubble chart (Trọng tâm)** | Biểu đồ 3 chiều: Trục X là `renewable_share`, Trục Y là `co2_per_capita`, Kích thước bong bóng (Size) là `gdp_per_capita`. Màu sắc đại diện cho Income Group. Có slider chọn năm. |

*   **Calculated Field cần tạo:**
    ```sql
    // Tỷ lệ năng lượng không tái tạo
    // Lưu ý: Không trộn renewable_share với renewable_elec vì khác mẫu số
    non_renewable_share = 100 - [renewable_share]
    ```

---

### 5.2. Vai trò Lắp ráp & Điều phối Kỹ thuật

#### A. Setup ban đầu file `.twbx` (Phase 1)
Bạn cần khởi tạo file và thiết lập nền tảng để chia sẻ cho các thành viên khác:
1.  Tạo file Tableau mới, connect với [WDI_CO2_Energy_Economy_2000_2020.csv](file:///d:/monhoc_D/Data%20Visualization/world-development-indicators/data/processed/WDI_CO2_Energy_Economy_2000_2020.csv).
2.  Đặt Geographic Role cho cột `entity_code` thành Country/Region để Tableau hiểu tọa độ bản đồ.
3.  Tạo palette màu tùy chỉnh cho 4 Nhóm thu nhập (Income Groups) theo mã màu đã quy ước.
4.  Lưu file dưới định dạng **Tableau Packaged Workbook (`.twbx`)** và gửi cho nhóm qua Git/Drive.

#### B. Thiết kế Dashboard `Overview` (Tổng quan)
Bạn là người lắp ráp Dashboard trang chủ của cả nhóm. Dashboard này chứa:
*   **4 thẻ KPI** tương ứng với 4 mục tiêu của 4 thành viên (mỗi thành viên tự vẽ worksheet KPI riêng của mình và gửi cho bạn kéo vào).
    *   *KPI của bạn:* `KPI_Renewable` thể hiện mức độ thay đổi tỷ lệ năng lượng tái tạo toàn cầu 2020 vs 2000.
*   **1 Line chart** tổng quan về phát thải $CO_2$ toàn cầu (`TuanAnh_01_CO2_Total_Trend`).
*   **1 Bản đồ** phân bổ $CO_2$ per capita thế giới (`XuanTri_05_CO2_PerCapita_Map`).
*   **4 nút điều hướng (Navigation buttons)** liên kết trực tiếp sang 4 dashboard chuyên đề cá nhân.
*   **Hệ thống Filter chung:** `Year`, `Region`, `Income Group` để người dùng tương tác. (Cần cấu hình filter cẩn thận để tránh lỗi mất hiển thị trên các chart sử dụng dữ liệu Aggregate toàn cầu).

#### C. Lắp ráp và Đóng gói cuối kỳ
1.  **Ghép Video 2:** Thu thập phần ghi hình trình bày dashboard cá nhân của từng thành viên (khoảng 2-3 phút mỗi người), ghép nối thành video phân tích hoàn chỉnh dài 8-12 phút, xuất ra định dạng MP4.
2.  **Xuất báo cáo PDF:** Hỗ trợ ráp các phần báo cáo cá nhân thành tài liệu hoàn chỉnh. Xuất các dashboard/biểu đồ từ Tableau ra PDF sao cho khớp hình ảnh và không bị lỗi định dạng hoặc trang trắng.

---

## 📅 6. Lộ trình Hành động Gợi ý cho Trung Kiên

Do thời gian đến hạn nộp bài rất gấp (28/05), dưới đây là lộ trình đề xuất để bạn nhanh chóng hoàn thành nhiệm vụ của mình:

### 🟢 Bước 1: Khởi tạo và Đồng bộ hóa Dữ liệu (Hôm nay - 25/05)
*   [ ] Khởi tạo file `WDI_Dashboard.twbx`, cấu hình Geographic Role và bảng màu Income Group.
*   [ ] Gửi file `.twbx` này lên repository hoặc nhóm chat để 3 thành viên còn lại có thể tải về và tự kéo thả các worksheet của họ.
*   [ ] Thiết lập khung layout cho Dashboard `Overview` và Dashboard `Renewable_Energy`.

### 🟡 Bước 2: Thiết kế Worksheets cá nhân & Overview (25 - 26/05)
*   [ ] Hoàn thành 5 Worksheets cho MT4 của bạn (`TrungKien_01` đến `TrungKien_05`) và KPI widget `KPI_Renewable`.
*   [ ] Tự thiết kế và căn chỉnh Dashboard `Renewable_Energy` đảm bảo đúng quy tắc phân tầng diện tích và có tooltip tùy chỉnh đầy đủ.
*   [ ] Thu thập các worksheet KPI và biểu đồ từ các thành viên khác khi họ hoàn thành để kéo vào Dashboard `Overview`. Thiết lập các interaction filters và navigation links.

### 🟠 Bước 3: Hoàn thiện Báo cáo & Video (26 - 27/05)
*   [ ] Viết phần báo cáo cá nhân của MT4 (khoảng 4-6 trang) theo đúng cấu trúc chuẩn: Phát biểu mục tiêu ➔ Giải thích chỉ số ➔ Ảnh chụp biểu đồ kèm phân tích 3 cấp ➔ Trả lời 3 câu hỏi nghiên cứu.
*   [ ] Ráp phần báo cáo của mình với các thành viên khác. Xuất PDF từ Tableau và kiểm tra định dạng.
*   [ ] Quay clip demo Dashboard `Renewable_Energy` của bạn (2-3 phút) và ghép nối video thuyết trình nhóm (Video 2).

### 🔴 Bước 4: Review chéo & Đóng gói (27 - 28/05)
*   [ ] Đọc review chéo phần báo cáo MT2 của Xuân Trí để đảm bảo không có nhận định chủ quan hay lỗi số liệu.
*   [ ] Giao file PDF và video đã hoàn thiện cho Tuấn Anh đóng gói nộp bài.

---

## ❓ 7. Câu hỏi cần làm rõ với Leader/Nhóm (Gợi ý hỏi qua `/grill-me` hoặc thảo luận trực tiếp)

Để tránh sai sót trong quá trình triển khai, bạn nên thảo luận hoặc làm rõ với nhóm những điểm sau:
1.  **Cách thức chia sẻ và merge file `.twbx`:** Tableau không hỗ trợ merge code tự động như Git. Nếu 4 người cùng làm trên 4 file độc lập, việc gộp 24 worksheets và 5 dashboards vào một file duy nhất vào cuối kỳ sẽ rất phức tạp và dễ lỗi định nghĩa màu sắc/calculated fields.
    *   *Đề xuất:* Bạn tạo file setup gốc, sau đó phân chia lịch làm việc (hoặc gửi file lần lượt theo chuỗi) để các thành viên vẽ đè lên cùng một file, tránh việc gộp thủ công.
2.  **Kịch bản phân cảnh cụ thể cho Video 2:** Thống nhất rõ ràng thời lượng và nội dung tối thiểu của từng người để khi ghép video không bị lệch tông hoặc quá dài/quá ngắn.
3.  **Kiểm tra tính nhất quán của Calculated Fields:** Các chỉ số như tỷ trọng phát thải hay tốc độ tăng trưởng GDP đã có sẵn hay cần thống nhất công thức tính chung để tránh sai số giữa các dashboard.
