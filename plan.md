# Kế hoạch Đồ án 2 — Trực quan hoá WDI bằng Tableau

---

## 1. Thông tin nhóm & Bối cảnh

**Môn học:** Trực quan hoá dữ liệu | **Dataset:** WDI — World Bank | **Deadline:** 28/05/2026

| Thành viên | Mục tiêu | Vai trò |
|---|---|---|
| **Tuấn Anh** | MT1 — Xu hướng & phân bố phát thải CO₂ tổng thể | Leader · Viết intro + kết luận · Nộp bài |
| **Xuân Trí** | MT2 — CO₂ per capita theo nhóm thu nhập | Thành viên · Quay Video 1 · Verify `.twbx` |
| **Đức Phúc** | MT3 — CO₂ và tăng trưởng kinh tế | Thành viên · Lắp ráp sơ bộ báo cáo · Chạy lại notebook |
| **Trung Kiên** | MT4 — Chuyển dịch cơ cấu năng lượng tái tạo | Thành viên · Tạo + setup `.twbx` · Lắp ráp `Overview` · Ghép + xuất Video 2 · Xuất PDF |

### Bài toán chung

> "Trong giai đoạn 2000–2020, phát thải CO₂ toàn cầu và cơ cấu sử dụng năng lượng đã thay đổi như thế nào? Sự thay đổi đó phân bổ ra sao giữa các quốc gia, khu vực và nhóm thu nhập? Và mối quan hệ giữa phát thải CO₂ với tăng trưởng kinh tế và chuyển dịch năng lượng được thể hiện như thế nào qua dữ liệu?"

```
                       BÀI TOÁN CHUNG
         "CO₂ và năng lượng thay đổi thế nào 2000–2020?"
                              │
        ┌─────────────────────┼──────────────────┬──────────────────┐
        ▼                     ▼                  ▼                  ▼
      MT1                   MT2                MT3                MT4
 Phát thải tổng        Per capita          CO₂ & GDP         Năng lượng
   "Tổng thể          "Phân tầng          "Tương quan        "Renewable
  thay đổi ra          giữa các           CO₂/GDP            thay đổi
   thế nào?"            nhóm?"            thế nào?"          thế nào?"
```

### Hiện trạng dữ liệu (tính đến 19/05 — đã hoàn tất)

| File | Mô tả |
|---|---|
| `notebooks/WDI_EDA.ipynb` | Pipeline EDA 7 sections (47 cells) + build dataset CO₂/Energy/Economy cho Tableau |
| `data/processed/WDI_CO2_Energy_Economy_2000_2020.csv` | **File chính cho Tableau**: 4.263 dòng × 23 cột |
| `figures/` | 7 figure PNG từ EDA |

**Cấu trúc `WDI_CO2_Energy_Economy_2000_2020.csv` (23 cột):**

| Nhóm | Cột |
|---|---|
| Metadata + Tableau control (10) | `entity_code`, `entity_name`, `entity_level`, `aggregate_type`, `year`, `is_country`, `is_wb_aggregate`, `map_eligible`, `region`, `income_group` |
| Indicator (9) | `co2_total_mt`, `co2_per_capita`, `carbon_intensity_gdp`, `renewable_share`, `renewable_elec`, `energy_per_capita`, `gdp_per_capita`, `gdp_growth`, `population` |
| Phái sinh (4) | `co2_pc_index_2000`, `gdp_pc_index_2000`, `co2_total_index_2000`, `co2_share_world` |

> Carbon intensity dùng indicator thật trong WDI: `EN.GHG.CO2.RT.GDP.KD` → `carbon_intensity_gdp`. Không cần tự tạo field xấp xỉ từ CO₂/người và GDP/người.

### Đặc điểm NaN trong dataset (đã kiểm tra — giữ nguyên, không xử lý)

**Quyết định:** Giữ nguyên toàn bộ NaN. Tableau xử lý NaN tự nhiên trên tất cả loại biểu đồ.

| Cột | NaN (ISO) | Dạng missing | Nguyên nhân | Xử lý trong Tableau |
|---|---|---|---|---|
| `co2_total_mt` | 2.1% — 4 quốc gia | Cấu trúc (21/21 năm) | MNE/SRB tách từ SCG 2006; SSD độc lập 2011; PSE lãnh thổ đặc biệt | Map: hiển thị "No data". WB Aggregate đầy đủ |
| `co2_per_capita` | 2.1% — 4 quốc gia | Cấu trúc | Như trên (cascade từ co2_total_mt) | Như trên |
| `renewable_share` | 0.5% — 3 quốc gia | Tản mạn | Báo cáo không đều | Tableau tự bỏ qua trên Line chart |
| `renewable_elec` | 3.8% — 20 quốc gia | Hỗn hợp (cấu trúc + tản mạn) | 1 quốc gia không báo cáo; 19 quốc gia thiếu 1–20 năm — một số gap nhảy vọt (COG: 28%→93%) không đủ cơ sở nội suy | Bật "Connect Lines" trên Line chart |
| `energy_per_capita` | 20.8% — **16 quốc gia** | Cấu trúc (21/21 năm) | IEA/WB không thu thập năng lượng cho một số đảo quốc nhỏ và LDC | Map: 16 quốc gia hiển thị "No data". Phân tích Income Group dùng WB Aggregate |
| `gdp_per_capita` | 0.6% — 3 quốc gia | Tản mạn cuối chuỗi | Data lag | Tableau tự bỏ qua |
| `gdp_growth` | 1.0% — 5 quốc gia | Tản mạn đầu/cuối | Data lag + quốc gia mới | Tableau tự bỏ qua |
| `co2_pc_index_2000` | 2.6% — 5 quốc gia | Cascade | Thiếu giá trị CO₂/người năm 2000 làm base | Lọc `[co2_pc_index_2000] IS NOT NULL` nếu cần |
| `co2_total_index_2000` | 2.6% — 5 quốc gia | Cascade | Thiếu giá trị CO₂ tổng năm 2000 làm base | Lọc `[co2_total_index_2000] IS NOT NULL` nếu cần |
| `gdp_pc_index_2000` | 0.8% — 3 quốc gia | Cascade | Thiếu gdp_per_capita năm 2000 | Như trên |
| `co2_share_world` | 2.1% — 4 quốc gia | Cascade | Cascade từ co2_total_mt | Như trên |
| `population` | **0%** | — | Đầy đủ toàn bộ | — |

**Lưu ý theo từng MT:**

- **MT1 (Tuấn Anh):** 4 quốc gia (MNE, SRB, PSE, SSD) không có `co2_total_mt` trên map — ghi chú trong nhận xét báo cáo. Dùng WB Aggregate cho phân tích khu vực.
- **MT2 (Xuân Trí):** `co2_per_capita` thiếu cùng 4 quốc gia. Scatter plot GDP vs CO₂: Tableau tự loại điểm NaN.
- **MT3 (Đức Phúc):** `gdp_growth` thiếu 5 quốc gia — không ảnh hưởng trend analysis. Heatmap tự để trống ô NaN.
- **MT4 (Trung Kiên):** `energy_per_capita` thiếu 16 quốc gia (20.8% Country rows) — choropleth map có khoảng trắng nhỏ, chú thích "Coverage: 174/190 quốc gia ISO". Phân tích Income Group dùng WB Aggregate (HIC/UMC/LMC/LIC đầy đủ 21 năm). `renewable_elec`: bật "Connect Lines" trên Line chart để nối qua NaN.

---

## 2. Quy ước chung (Convention)

### 2.1 Quy ước phân tích

| Được phép | Không được phép |
|---|---|
| Nhận xét xu hướng tăng/giảm kèm số liệu cụ thể ("tăng X% từ 2000 đến 2020") | Nhận định nhân quả không có căn cứ trong data ("vì", "do", "nên", "dẫn đến") |
| So sánh giá trị tuyệt đối hoặc tương đối giữa các nhóm | Dẫn chiếu tiêu chuẩn ngoài dataset (IPCC, Paris Agreement, v.v.) |
| Mô tả tương quan quan sát được giữa 2 biến trong cùng dataset | Nhận định đánh giá chủ quan ("đáng lo ngại", "tích cực", "tốt", "xấu") |
| Chỉ ra outlier kèm giá trị cụ thể và ghi chú nghi vấn nếu cần | Dự báo ngoài phạm vi dữ liệu ("sẽ tiếp tục tăng", "xu hướng này cho thấy tương lai") |
| Phân biệt rõ ISO Country và WB Aggregate khi tính tổng/trung bình | Trộn ISO Country và WB Aggregate trong cùng một phép tính (double-counting) |

**Cấu trúc nhận xét chuẩn cho mỗi biểu đồ (3 cấp):**
1. **Xu hướng tổng thể:** Giá trị tăng/giảm/ổn định như thế nào qua thời gian?
2. **Phân bổ:** Sự thay đổi phân bổ ra sao giữa các nhóm (Income Group / Region)?
3. **Điểm đặc biệt:** Outlier, bước nhảy đột biến, hoặc nhóm lệch khỏi pattern chung.

### 2.2 Quy ước code (Python / Notebook)

| Quy ước | Chi tiết |
|---|---|
| Notebook duy nhất | `notebooks/WDI_EDA.ipynb` — không tạo file notebook riêng lẻ |
| Đường dẫn dữ liệu | Raw: `data/raw/` · Processed: `data/processed/` · Figures: `figures/` |
| Biến đường dẫn | Dùng `DATA_DIR`, `PROCESSED_DIR`, `FIGURES_DIR` đã định nghĩa — không hardcode string |
| Sau khi sửa notebook | Restart Kernel → Run All → kiểm tra không có lỗi → KHÔNG xóa output |
| Tên biến | snake_case, tiếng Anh, mô tả rõ nội dung |
| Comment trong code | Chỉ viết khi logic không tự giải thích được; dùng tiếng Việt có dấu |
| Không dùng trong code | Emoji, icon Unicode (✅❌⚠️🎉); ký tự đặc biệt ngoài ASCII trong print strings |

### 2.3 Quy ước thiết kế trực quan (Tableau)

**File:** `WDI_Dashboard.twbx` (Packaged Workbook — kèm dữ liệu)

**Đặt tên:**
- Worksheet: `<Tên>_<số thứ tự 2 chữ số>_<mô tả ngắn>` — ví dụ: `TuanAnh_01_CO2_Trend`
- Dashboard: tên ngắn tiếng Anh theo nội dung phân tích, không dùng tên thành viên

| Dashboard | Tên | Nội dung |
|---|---|---|
| Tổng quan | `Overview` | 4 KPI + map + navigation |
| MT1 | `CO2_Emissions` | Xu hướng phát thải CO₂ tổng thể |
| MT2 | `CO2_Per_Capita` | CO₂ bình quân đầu người & thu nhập |
| MT3 | `Carbon_Intensity` | Cường độ carbon & tăng trưởng kinh tế |
| MT4 | `Renewable_Energy` | Chuyển dịch cơ cấu năng lượng tái tạo |

**Palette màu Income Group (áp dụng nhất quán toàn nhóm):**

| Nhóm | Mã màu | Màu |
|---|---|---|
| High income | `#1F4E79` | Xanh đậm |
| Upper middle income | `#5B9BD5` | Xanh nhạt |
| Lower middle income | `#ED7D31` | Cam |
| Low income | `#C00000` | Đỏ |

**Nguyên tắc bố cục dashboard (5 worksheets trên 1 dashboard):**

Không bố trí 5 chart đồng đều diện tích — áp dụng phân tầng ưu tiên:

| Hàng | Vị trí | Nội dung | Kích thước tương đối |
|---|---|---|---|
| Trên | Trái | Chart xu hướng chính (Line / Bar) | ~40% chiều rộng |
| Trên | Phải | Chart xếp hạng / phân phối | ~60% chiều rộng |
| Giữa | Full width | **Chart trọng tâm** (Map / Heatmap / Bubble) | 100% chiều rộng |
| Dưới | Trái | Chart bổ trợ 1 | ~50% chiều rộng |
| Dưới | Phải | Chart bổ trợ 2 | ~50% chiều rộng |

Chart trọng tâm của từng dashboard: Map (`CO2_Emissions`, `CO2_Per_Capita`) · Heatmap (`Carbon_Intensity`) · Bubble chart (`Renewable_Energy`).

**Yêu cầu bắt buộc cho mỗi worksheet:**
- Tiêu đề biểu đồ rõ ràng, bao gồm giai đoạn thời gian nếu là Time-series
- Nhãn trục đầy đủ kèm đơn vị (Mt CO₂, tấn/người, %, USD, kWh/người)
- Legend hoặc label trực tiếp trên biểu đồ
- Tooltip tùy chỉnh hiển thị tối thiểu: Country/Region + Year + Value + đơn vị

**Filter cần đặt trước khi vẽ bất kỳ worksheet nào:**

| Mục đích | Filter |
|---|---|
| Map / so sánh quốc gia | `[map_eligible] = TRUE` hoặc `[entity_level] = "Country"` |
| So sánh nhóm thu nhập | `[entity_level] = "Income Group"` |
| Baseline toàn cầu | `[entity_code] = 'WLD'` |
| So sánh khu vực | `[entity_level] = "Region"` |
| Giai đoạn phân tích | `[year] BETWEEN 2000 AND 2020` |

**Bảng biểu đồ toàn nhóm (bắt buộc đạt ≥ 7 loại khác nhau):**

| Loại biểu đồ | Phụ trách |
|---|---|
| Line chart | Tất cả |
| Bar chart (ranked) | Tuấn Anh |
| Choropleth map | Tuấn Anh, Xuân Trí |
| Scatter plot | Xuân Trí, Đức Phúc |
| Box plot | Xuân Trí |
| Heatmap | Đức Phúc |
| Slope chart | Tuấn Anh |
| Dual-axis chart | Đức Phúc |
| Area chart (stacked) | Trung Kiên |
| Bubble chart | Trung Kiên |

---

## 3. Mục tiêu phân tích chi tiết

### MT1 — Tuấn Anh

**Phát biểu:** Tổng phát thải CO₂ toàn cầu thay đổi như thế nào trong 2000–2020, và sự thay đổi đó phân bổ ra sao giữa các khu vực địa lý?

**3 câu hỏi nghiên cứu:**
1. Tổng CO₂ toàn cầu (Mt) có xu hướng tăng, giảm hay ổn định trong 2000–2020?
2. Khu vực nào có phát thải tăng mạnh nhất, khu vực nào giảm hoặc ổn định?
3. Top 10 quốc gia phát thải nhiều nhất năm 2000 và 2020 — thứ hạng thay đổi thế nào?

**Indicators:** `co2_total_mt`, `co2_per_capita`, `co2_share_world`, `population`

**5 biểu đồ:**

| # | Loại | Mô tả |
|---|---|---|
| 1 | Line chart | Tổng CO₂ toàn cầu (WLD) theo năm 2000–2020 |
| 2 | Line chart | CO₂ tổng theo 7 khu vực WB 2000–2020 |
| 3 | Bar chart (ranked) | Top 10 quốc gia phát thải — so sánh 2000 vs 2020 |
| 4 | Choropleth map | CO₂ tổng theo quốc gia (filter năm) |
| 5 | Slope chart | Thay đổi tỷ trọng phát thải theo khu vực 2000→2020 (dùng `co2_share_world`) |

---

### MT2 — Xuân Trí

**Phát biểu:** CO₂ per capita phân bổ như thế nào giữa HIC/UMC/LMC/LIC, và khoảng cách này thay đổi theo hướng nào trong 2000–2020?

**3 câu hỏi nghiên cứu:**
1. CO₂ per capita trung bình của 4 nhóm thu nhập năm 2000 và 2020 là bao nhiêu tấn/người?
2. Khoảng cách tuyệt đối (HIC − LIC) thu hẹp hay nới rộng trong giai đoạn này?
3. GDP per capita và CO₂ per capita có tương quan dương trong data không?

**Indicators:** `co2_per_capita`, `gdp_per_capita`, `population`

**5 biểu đồ:**

| # | Loại | Mô tả |
|---|---|---|
| 1 | Line chart | CO₂ per capita theo 4 Income Group 2000–2020 |
| 2 | Box plot | Phân phối CO₂ per capita trong từng Income Group |
| 3 | Scatter plot | GDP per capita (log, trục X) vs CO₂ per capita (trục Y) |
| 4 | Bar chart | Khoảng cách (HIC − LIC) CO₂ per capita theo năm |
| 5 | Choropleth map | CO₂ per capita theo quốc gia |

---

### MT3 — Đức Phúc

**Phát biểu:** Carbon intensity thay đổi như thế nào trong 2000–2020, và mối tương quan giữa tốc độ tăng GDP với tốc độ tăng CO₂ được quan sát thế nào qua các nhóm quốc gia?

**3 câu hỏi nghiên cứu:**
1. Carbon intensity của các nhóm thu nhập thay đổi như thế nào qua 2000–2020?
2. Trong data, nhóm quốc gia nào quan sát được cả GDP tăng lẫn CO₂ tổng giảm trong giai đoạn 2000–2020?
3. Tốc độ thay đổi carbon intensity có khác nhau giữa các khu vực địa lý không?

**Indicators:** `co2_total_mt`, `co2_per_capita`, `carbon_intensity_gdp`, `gdp_growth`, `gdp_per_capita`, `gdp_pc_index_2000`, `co2_total_index_2000` + **1 Calculated Field trong Tableau:**

```
// % thay đổi CO₂ tổng giai đoạn 2000–2020 (dùng cho scatter CQ2)
co2_total_pct_change =
  (SUM(IF [year]=2020 THEN [co2_total_mt] END)
   - SUM(IF [year]=2000 THEN [co2_total_mt] END))
  / ABS(SUM(IF [year]=2000 THEN [co2_total_mt] END)) * 100
```

**5 biểu đồ:**

| # | Loại | Mô tả |
|---|---|---|
| 1 | Line chart | `carbon_intensity_gdp` theo Income Group 2000–2020 |
| 2 | Scatter plot | % thay đổi GDP per capita 2000→2020 (X) vs % thay đổi CO₂ tổng 2000→2020 (Y) theo quốc gia — dùng `co2_total_pct_change` và `gdp_pc_index_2000` |
| 3 | Heatmap | `carbon_intensity_gdp` theo quốc gia × năm |
| 4 | Bar chart | % thay đổi `carbon_intensity_gdp` 2000→2020 theo khu vực |
| 5 | Dual-axis chart | `co2_total_index_2000` và `gdp_pc_index_2000` theo khu vực (base 2000 = 100) |

---

### MT4 — Trung Kiên

**Phát biểu:** Tỷ trọng năng lượng tái tạo thay đổi như thế nào trong 2000–2020, và sự thay đổi đó phân bổ ra sao giữa các khu vực và nhóm thu nhập?

**3 câu hỏi nghiên cứu:**
1. Renewable share tăng/giảm bao nhiêu điểm % ở mỗi Income Group từ 2000 đến 2020?
2. Tiêu thụ năng lượng per capita tăng có đi kèm tăng tỷ trọng renewable không?
3. Khu vực nào có tốc độ tăng renewable share cao nhất và thấp nhất?

**Indicators:** `renewable_share`, `renewable_elec`, `energy_per_capita` + **1 Calculated Field trong Tableau:**

```
// Phần năng lượng NON-renewable — dùng cho stacked area chart
// Không trộn renewable_share với renewable_elec (khác mẫu số)
non_renewable_share = 100 - [renewable_share]
```

> `renewable_share` và `renewable_elec` có mẫu số khác nhau (final energy vs electricity output) — **không dùng chung trong cùng một stacked chart**. Area stacked chart dùng `renewable_share` + `non_renewable_share` duy nhất.

> `energy_per_capita` (EG.USE.PCAP.KG.OE — tổng năng lượng per capita, kg dầu quy đổi) có 20,8% NaN ở ISO Country (16/190 quốc gia thiếu toàn bộ chuỗi 2000–2020 do IEA/WB không thu thập). Đủ dùng cho phân tích theo Income Group và map với khoảng trắng nhỏ hơn indicator cũ.

**5 biểu đồ:**

| # | Loại | Mô tả |
|---|---|---|
| 1 | Line chart | Renewable share (%) theo Income Group 2000–2020 |
| 2 | Area chart (stacked %) | Cơ cấu renewable vs non-renewable theo khu vực |
| 3 | Scatter plot | Tiêu thụ năng lượng per capita (kg dầu quy đổi) vs Renewable share (%) |
| 4 | Bar chart (ranked) | Top & Bottom 10 quốc gia tăng renewable share 2000→2020 |
| 5 | Bubble chart | Renewable share × CO₂ per capita × GDP per capita (bubble size) |

---

## 4. Deliverable mỗi thành viên

| # | Hạng mục | Mô tả |
|---|---|---|
| D1 | 5 worksheets Tableau | Trong `WDI_Dashboard.twbx`, đặt tên chuẩn, ≥ 3 loại biểu đồ khác nhau |
| D2 | 1 Dashboard cá nhân | Tên theo nội dung: `CO2_Emissions` / `CO2_Per_Capita` / `Carbon_Intensity` / `Renewable_Energy` — có filter + tooltip tùy chỉnh + action điều hướng |
| D3 | Phần báo cáo (4–6 trang) | Phát biểu MT → Giải thích indicator (bảng tên, đơn vị, % missing) → Ảnh biểu đồ → Nhận xét data-driven → Trả lời 3 câu hỏi nghiên cứu |

> Không tạo file `indicators_<tên>.csv` riêng lẻ. Toàn bộ 9 indicators trong `WDI_CO2_Energy_Economy_2000_2020.csv` đã được chọn lọc từ EDA — mỗi MT dùng tập con khác nhau của cùng 1 dataset. Bảng giải thích indicator đặt trực tiếp trong phần báo cáo cá nhân (D3).

---

## 5. Cấu trúc Tableau Dashboard

### 5.1 Tổng quan file `WDI_Dashboard.twbx`

```
WDI_Dashboard.twbx
│   Data source: WDI_CO2_Energy_Economy_2000_2020.csv (4.263 dòng × 23 cột)
│
├── 24 Worksheets
│   ├── [MT1 — Tuấn Anh]
│   │   ├── TuanAnh_01_CO2_Total_Trend        Line chart — tổng CO₂ toàn cầu
│   │   ├── TuanAnh_02_CO2_Top10_Countries    Bar chart — top 10 quốc gia
│   │   ├── TuanAnh_03_CO2_ByRegion_Line      Line chart — CO₂ theo 7 khu vực
│   │   ├── TuanAnh_04_CO2_Map                Choropleth map — CO₂ tổng
│   │   ├── TuanAnh_05_CO2_Share_Slope        Slope chart — tỷ trọng 2000→2020
│   │   └── KPI_CO2_Emissions                 KPI widget — CO₂ tổng 2020 vs 2000
│   │
│   ├── [MT2 — Xuân Trí]
│   │   ├── XuanTri_01_CO2_PerCapita_IG       Line chart — CO₂/người 4 nhóm thu nhập
│   │   ├── XuanTri_02_GDP_vs_CO2_Scatter     Scatter — GDP vs CO₂ per capita
│   │   ├── XuanTri_03_CO2_PerCapita_BoxPlot  Box plot — phân phối trong nhóm
│   │   ├── XuanTri_04_HIC_LIC_Gap_Bar        Bar chart — khoảng cách HIC−LIC
│   │   ├── XuanTri_05_CO2_PerCapita_Map      Choropleth map — CO₂/người
│   │   └── KPI_CO2_PerCapita                 KPI widget — CO₂/người HIC vs LIC
│   │
│   ├── [MT3 — Đức Phúc]
│   │   ├── DucPhuc_01_CarbonIntensity_Trend  Line chart — carbon intensity 4 nhóm
│   │   ├── DucPhuc_02_GDP_CO2_Scatter        Scatter — GDP growth vs CO₂ growth
│   │   ├── DucPhuc_03_CarbonIntensity_HMap   Heatmap — country × year
│   │   ├── DucPhuc_04_Region_DeltaBar        Bar chart — % thay đổi theo khu vực
│   │   ├── DucPhuc_05_Index_DualAxis         Dual-axis — CO₂ index vs GDP index
│   │   └── KPI_Carbon_Intensity              KPI widget — % thay đổi intensity
│   │
│   └── [MT4 — Trung Kiên]
│       ├── TrungKien_01_Renewable_Trend      Line chart — renewable share 4 nhóm
│       ├── TrungKien_02_Energy_StackedArea   Area stacked — cơ cấu năng lượng
│       ├── TrungKien_03_ElecPC_Renewable_SC  Scatter — tiêu thụ điện vs renewable
│       ├── TrungKien_04_RenewableChange_Bar  Bar chart — top/bottom 10 quốc gia
│       ├── TrungKien_05_Bubble_RE_CO2_GDP    Bubble — renewable × CO₂ × GDP
│       └── KPI_Renewable                     KPI widget — renewable share thay đổi
│
└── 5 Dashboards
    ├── Overview          (Trung Kiên lắp ráp)
    ├── CO2_Emissions     (Tuấn Anh)
    ├── CO2_Per_Capita    (Xuân Trí)
    ├── Carbon_Intensity  (Đức Phúc)
    └── Renewable_Energy  (Trung Kiên)
```

---

### 5.2 Dashboard `Overview` — Tổng quan

**Phụ trách lắp ráp:** Trung Kiên  
**Thành phần:** KPI widgets do từng thành viên xây, Trung Kiên ghép vào bố cục.

```
┌──────────────────────────────────────────────────────────────────┐
│  "CO₂ và Năng lượng Toàn cầu 2000–2020 — WDI Analysis"          │
│  Filter: [ Year ▼ ]  [ Region ▼ ]  [ Income Group ▼ ]            │
├─────────────────┬─────────────────┬────────────────┬─────────────┤
│ KPI_CO2_Emiss.  │ KPI_CO2_PerCap  │ KPI_Carbon_Int │ KPI_Renew.  │
│  Tổng CO₂ 2020  │  CO₂/người      │  Carbon        │  Renewable  │
│  vs 2000 (Mt)   │  HIC vs LIC     │  Intensity     │  Share      │
│  (Tuấn Anh)     │  (Xuân Trí)     │  thay đổi      │  2020 vs    │
│                 │                 │  (Đức Phúc)    │  2000 (TK)  │
├─────────────────┴─────────────────┴────────────────┴─────────────┤
│  TuanAnh_01_CO2_Total_Trend                                       │
│  [Line chart] Tổng CO₂ toàn cầu (WLD) 2000–2020                  │
├──────────────────────────────────────────────────────────────────┤
│  XuanTri_05_CO2_PerCapita_Map                                     │
│  [Choropleth map] CO₂ per capita theo quốc gia (filter Year)      │
├──────────┬───────────────┬───────────────┬───────────────────────┤
│ → MT1    │ → MT2         │ → MT3         │ → MT4                 │
│ CO2_     │ CO2_Per_      │ Carbon_       │ Renewable_            │
│ Emissions│ Capita        │ Intensity     │ Energy                │
└──────────┴───────────────┴───────────────┴───────────────────────┘
```

**Filter — áp dụng có chọn lọc theo từng worksheet:**

| Worksheet | Filter áp dụng | Lý do |
|---|---|---|
| `TuanAnh_01_CO2_Total_Trend` (WLD line) | `Year` only | Dùng WB Aggregate WLD — filter Region/Income Group sẽ làm chart trống |
| `XuanTri_05_CO2_PerCapita_Map` (ISO Map) | `Year`, `Region` | ISO Country — nhận filter địa lý hợp lệ |
| KPI widgets (WB Aggregate) | `Year` only | Giá trị KPI là aggregate — không filter theo quốc gia/khu vực |
| Navigation buttons | Không áp dụng | Chỉ điều hướng |

**Action:** Click navigation button → mở dashboard tương ứng.

---

### 5.3 Dashboard `CO2_Emissions` — MT1

**Phụ trách:** Tuấn Anh  
**Chart trọng tâm:** Choropleth map — phân bổ địa lý CO₂ toàn cầu

```
┌─────────────────────────────────┬──────────────────────────────┐
│ [55%] TuanAnh_01                │ [45%] TuanAnh_02             │
│ Line — CO₂ toàn cầu 2000–2020   │ Bar — Top 10 quốc gia        │
│ Trả lời CQ1: xu hướng tổng thể  │ Trả lời CQ3: thứ hạng        │
│ Filter: Year                    │ Filter: Year (2000 / 2020)   │
├─────────────────────────────────┴──────────────────────────────┤
│                 [TRỌNG TÂM — 40% chiều cao]                     │
│         TuanAnh_04 — Choropleth map CO₂ tổng                   │
│         Filter: Year (slider) — hiển thị phân bổ địa lý        │
├─────────────────────────────────┬──────────────────────────────┤
│ [50%] TuanAnh_03                │ [50%] TuanAnh_05             │
│ Line — CO₂ theo 7 khu vực       │ Slope — tỷ trọng phát thải   │
│ Trả lời CQ2: giá trị tuyệt đối  │ Trả lời CQ2: tỷ trọng %      │
└─────────────────────────────────┴──────────────────────────────┘
Filter: `Year` áp dụng toàn dashboard; `Region` chỉ áp dụng cho Map và Line khu vực
Action: Click khu vực trên TuanAnh_03 (Line 7 khu vực) → highlight quốc gia thuộc khu vực đó trên TuanAnh_04 (Map)
Lý do: Map dùng ISO Country, Line/Slope dùng WB Aggregate — không filter chéo giữa 2 loại
← Back to Overview
```

---

### 5.4 Dashboard `CO2_Per_Capita` — MT2

**Phụ trách:** Xuân Trí  
**Chart trọng tâm:** Choropleth map — phân bổ CO₂/người theo quốc gia

```
┌─────────────────────────────────┬──────────────────────────────┐
│ [55%] XuanTri_01                │ [45%] XuanTri_04             │
│ Line — CO₂/người 4 Income Group │ Bar — Khoảng cách HIC−LIC    │
│ Trả lời CQ1: trend theo nhóm    │ Trả lời CQ2: gap thu hẹp/nới │
│ Filter: Income Group, Year      │ Filter: Year                 │
├─────────────────────────────────┴──────────────────────────────┤
│                 [TRỌNG TÂM — 40% chiều cao]                     │
│         XuanTri_05 — Choropleth map CO₂/người                  │
│         Filter: Year (slider) — hiển thị phân bổ địa lý        │
├─────────────────────────────────┬──────────────────────────────┤
│ [50%] XuanTri_02                │ [50%] XuanTri_03             │
│ Scatter — GDP vs CO₂/người      │ Box plot — phân phối nội bộ  │
│ Trả lời CQ3: tương quan         │ Bổ trợ: biến động trong nhóm │
│ Filter: Year                    │ Filter: Income Group         │
└─────────────────────────────────┴──────────────────────────────┘
Filter: Year, Income Group (áp dụng toàn dashboard)
Action: Click Income Group trên Line → highlight quốc gia trên Map
← Back to Overview
```

---

### 5.5 Dashboard `Carbon_Intensity` — MT3

**Phụ trách:** Đức Phúc  
**Chart trọng tâm:** Heatmap — carbon intensity theo toàn bộ quốc gia × năm

```
┌─────────────────────────────────┬──────────────────────────────┐
│ [55%] DucPhuc_01                │ [45%] DucPhuc_05             │
│ Line — carbon_intensity_gdp     │ Dual-axis —                  │
│ theo Income Group 2000–2020     │ co2_total_index_2000         │
│ Trả lời CQ1: trend theo nhóm    │ + gdp_pc_index_2000 (base=100) │
│ Filter: Income Group, Year      │ Trả lời CQ2: decoupling tổng │
│                                 │ Filter: Region               │
├─────────────────────────────────┴──────────────────────────────┤
│                 [TRỌNG TÂM — 40% chiều cao]                     │
│         DucPhuc_03 — Heatmap carbon_intensity_gdp              │
│         country × year — phát hiện pattern theo khu vực        │
├─────────────────────────────────┬──────────────────────────────┤
│ [50%] DucPhuc_02                │ [50%] DucPhuc_04             │
│ Scatter — % thay đổi GDP (X)    │ Bar — % thay đổi intensity   │
│ vs % thay đổi CO₂ tổng (Y)      │ 2000→2020 theo khu vực       │
│ 2000→2020 (co2_total_pct_change) │ Trả lời CQ3: tốc độ thay đổi│
│ Trả lời CQ2: quốc gia decoupled │                              │
└─────────────────────────────────┴──────────────────────────────┘
Filter: Year, Region (áp dụng toàn dashboard)
Action: Click khu vực trên Bar → Heatmap lọc theo khu vực đó
← Back to Overview
```

---

### 5.6 Dashboard `Renewable_Energy` — MT4

**Phụ trách:** Trung Kiên  
**Chart trọng tâm:** Bubble chart — tổng hợp 3 chiều (renewable × CO₂ × GDP)

```
┌─────────────────────────────────┬──────────────────────────────┐
│ [55%] TrungKien_01              │ [45%] TrungKien_02           │
│ Line — Renewable share (%)      │ Area stacked — cơ cấu        │
│ theo Income Group 2000–2020     │ renewable_share (%)          │
│ Trả lời CQ1: trend theo nhóm    │ vs non_renewable_share (%)   │
│ Filter: Income Group, Year      │ = 100 − renewable_share      │
│                                 │ theo khu vực / Filter: Region│
├─────────────────────────────────┴──────────────────────────────┤
│                 [TRỌNG TÂM — 40% chiều cao]                     │
│         TrungKien_05 — Bubble chart                            │
│         X: Renewable share | Y: CO₂/người | Size: GDP/người   │
│         Color: Income Group — Filter: Year (slider)            │
├─────────────────────────────────┬──────────────────────────────┤
│ [50%] TrungKien_03              │ [50%] TrungKien_04           │
│ Scatter — tiêu thụ điện         │ Bar — Top & Bottom 10 quốc   │
│ vs renewable share              │ gia tăng renewable 2000→2020 │
│ Trả lời CQ2: điện ↑ renewable ↑?│ Trả lời CQ3: khu vực nhanh  │
│ Lưu ý: 174/190 quốc gia có data │ nhất / chậm nhất             │
└─────────────────────────────────┴──────────────────────────────┘
Filter: Year, Region (áp dụng toàn dashboard)
Action: Click quốc gia trên Bubble → highlight trên Bar và Scatter
← Back to Overview
```

---

### 5.7 Luồng điều hướng

```
           ┌─────────────────────────────────┐
           │           Overview              │
           │  (trang chủ — entry point)       │
           └──┬───────┬────────┬──────┬──────┘
              │       │        │      │
              ▼       ▼        ▼      ▼
        CO2_        CO2_    Carbon_  Renewable_
      Emissions  Per_Capita Intensity  Energy
              │       │        │      │
              └───────┴────────┴──────┘
                          │
                          ▼ (Back button)
                       Overview
```

---

### 5.8 Phân công thiết kế `WDI_Dashboard.twbx`

**Trung Kiên** chịu trách nhiệm setup file `.twbx` ban đầu (Phase 1) và thiết kế `Renewable_Energy` dashboard (Phase 4).  
**Các thành viên khác** mở file chung, tự xây worksheets và dashboard của MT mình.

| Hạng mục | Phụ trách |
|---|---|
| Tạo file `.twbx`, connect data source | Trung Kiên |
| Kiểm tra kiểu dữ liệu, gán Geographic Role | Trung Kiên |
| Thiết lập palette màu Income Group | Trung Kiên |
| Chia sẻ `.twbx` cho nhóm | Trung Kiên |
| 5 worksheets + dashboard `CO2_Emissions` | Tuấn Anh |
| 5 worksheets + dashboard `CO2_Per_Capita` | Xuân Trí |
| 5 worksheets + dashboard `Carbon_Intensity` | Đức Phúc |
| 5 worksheets + dashboard `Renewable_Energy` | Trung Kiên |
| KPI widgets (mỗi người xây widget MT của mình) | Tất cả |
| Lắp ráp `Overview` (ghép 4 KPI + 2 chart + nav) | Trung Kiên |

---

> **Cập nhật review 01/06/2026:** Đã kiểm tra `WDI_Dashboard_TuanAnh_refactored.twbx` — toàn bộ worksheet (33), 5 dashboard, KPI, calculated field, action, palette Income Group đã dựng xong (Phase 1–4 đánh dấu hoàn thành bên dưới). Phần còn lại là **đồng bộ phong cách trình bày** (font/màu/size tiêu đề), chi tiết tại `refact_plan.md`.

## 6. Timeline theo phase

### Phase 1 — Setup & Dữ liệu | 19/05 | [HOÀN TẤT]

**Nhóm chung:**
- [x] Pipeline dữ liệu: `notebooks/WDI_EDA.ipynb` (7 sections, 47 cells, chạy không lỗi)
- [x] `data/processed/WDI_CO2_Energy_Economy_2000_2020.csv` — 4.263 dòng × 23 cột
- [x] `figures/` — 7 PNG từ EDA
- [x] Raw data đặt tại `data/raw/`, extracted CSV trong `data/raw/`

**Tuấn Anh:**
- [x] Cài Tableau Public/Desktop
- [x] Mở `.twbx` sau khi Trung Kiên chia sẻ, kiểm tra data load đúng

**Xuân Trí / Đức Phúc:**
- [x] Cài Tableau Public/Desktop
- [x] Mở `.twbx`, kiểm tra data load đúng và filter hoạt động

**Trung Kiên:**
- [x] Tạo `WDI_Dashboard.twbx`, connect `data/processed/WDI_CO2_Energy_Economy_2000_2020.csv`
- [x] Kiểm tra kiểu dữ liệu Tableau: `entity_code` = String, `year` = Number (whole)
- [x] Gán Geographic Role cho `entity_code` → Country/Region; chỉ dùng `map_eligible = TRUE` cho map
- [x] Thiết lập palette màu Income Group trong Tableau (4 màu theo quy ước 2.3)
- [x] Chia sẻ file `.twbx` cho các thành viên

---

### Phase 2 — Xác nhận indicator & Biểu đồ đầu | 20/05

**Tuấn Anh:**
- [x] Worksheet `TuanAnh_01_CO2_Total_Trend`: Line chart tổng CO₂ toàn cầu 2000–2020
- [x] Worksheet `TuanAnh_02_CO2_Top10_Countries`: Bar chart top 10 quốc gia phát thải nhiều nhất (2000 vs 2020)

**Xuân Trí:**
- [x] Worksheet `XuanTri_01_CO2_PerCapita_IncomeGroup`: Line chart CO₂ per capita 4 nhóm
- [x] Worksheet `XuanTri_02_GDP_vs_CO2_Scatter`: Scatter plot GDP vs CO₂ per capita

**Đức Phúc:**
- [x] Tạo Calculated Field: `co2_total_pct_change` (công thức trong Section 3 — MT3). `carbon_intensity_gdp` và `co2_total_index_2000` đã có sẵn trong dataset.
- [x] Worksheet `DucPhuc_01_CarbonIntensity_Trend`: Line chart `carbon_intensity_gdp` theo Income Group
- [x] Worksheet `DucPhuc_02_GDP_CO2_Scatter`: Scatter — % thay đổi GDP per capita (X) vs % thay đổi CO₂ tổng (Y) 2000→2020 theo quốc gia (dùng `co2_total_pct_change`)

**Trung Kiên:**
- [x] Worksheet `TrungKien_01_Renewable_Trend`: Line chart renewable share 4 nhóm
- [x] Worksheet `TrungKien_02_Energy_StackedArea`: Area chart stacked cơ cấu năng lượng

---

### Phase 3 — Hoàn thiện 5 worksheets | 21–22/05

**Tuấn Anh:**
- [x] Worksheet `TuanAnh_03_CO2_ByRegion_Line`: Line chart CO₂ theo 7 khu vực
- [x] Worksheet `TuanAnh_04_CO2_Map`: Choropleth map CO₂ tổng theo quốc gia
- [x] Worksheet `TuanAnh_05_CO2_Share_Slope`: Slope chart tỷ trọng phát thải 2000→2020
- [x] Worksheet `KPI_CO2_Emissions`: KPI widget "Tổng CO₂ 2020 vs 2000" cho Overview

**Trung Kiên (thêm):**
- [x] Skeleton `Overview`: tạo layout khung, giữ 4 chỗ trống cho KPI của từng thành viên

**Xuân Trí:**
- [x] Worksheet `XuanTri_03_CO2_PerCapita_BoxPlot`: Box plot phân phối CO₂ per capita
- [x] Worksheet `XuanTri_04_HIC_LIC_Gap_Bar`: Bar chart khoảng cách HIC−LIC theo năm
- [x] Worksheet `XuanTri_05_CO2_PerCapita_Map`: Choropleth map CO₂ per capita
- [x] Kiểm tra: tooltip hiển thị Country + Year + Value + đơn vị (tấn/người)
- [x] Worksheet `KPI_CO2_PerCapita`: KPI widget "CO₂ per capita HIC vs LIC 2020" cho Overview

**Đức Phúc:**
- [x] Tạo Calculated Field trong Tableau: `co2_total_pct_change` (công thức trong Section 3 — MT3).
- [x] Worksheet `DucPhuc_03_CarbonIntensity_Heatmap`: Heatmap `carbon_intensity_gdp` country × year
- [x] Worksheet `DucPhuc_04_Region_DeltaIntensity_Bar`: Bar chart % thay đổi `carbon_intensity_gdp` theo khu vực
- [x] Worksheet `DucPhuc_05_Index_DualAxis`: Dual-axis `co2_total_index_2000` + `gdp_pc_index_2000`
- [x] Kiểm tra: trục Y dual-axis có nhãn và đơn vị riêng biệt
- [x] Worksheet `KPI_Carbon_Intensity`: KPI widget "% thay đổi `carbon_intensity_gdp` 2000→2020" cho Overview

**Trung Kiên:**
- [x] Worksheet `TrungKien_03_EnergyPC_vs_Renewable_Scatter`: Scatter tiêu thụ năng lượng per capita vs renewable share
- [x] Worksheet `TrungKien_04_RenewableChange_Bar`: Bar top/bottom 10 quốc gia
- [x] Worksheet `TrungKien_05_Bubble_Renewable_CO2_GDP`: Bubble chart 3 chiều
- [x] Lưu ý: `energy_per_capita` NaN 20,8% (16/190 quốc gia trắng) — chú thích Coverage trên biểu đồ
- [x] Worksheet `KPI_Renewable`: KPI widget "Renewable share 2020 vs 2000" cho Overview

---

### Phase 4 — Xây dựng Dashboard | 23–24/05

**Tuấn Anh:**
- [x] `CO2_Emissions`: 5 worksheet MT1, filter Year + Region, action điều hướng
- [x] Hoàn thiện `KPI_CO2_Emissions`, gửi worksheet cho Trung Kiên tích hợp vào Overview

**Xuân Trí:**
- [x] `CO2_Per_Capita`: 5 worksheet MT2, filter Year + Income Group
- [x] Tooltip tùy chỉnh: Country + Year + CO₂ per capita (tấn/người) + Income Group
- [x] Action: Click Income Group trên Line chart → highlight quốc gia tương ứng trên Map
- [x] Hoàn thiện `KPI_CO2_PerCapita`, gửi worksheet cho Trung Kiên tích hợp vào Overview

**Đức Phúc:**
- [x] `Carbon_Intensity`: 5 worksheet MT3, filter Region + Year
- [x] Tooltip trên Heatmap: Country + Year + `carbon_intensity_gdp` (kg CO₂e / 2021 constant US$ GDP)
- [x] Action: Filter từ Bar chart → Heatmap cập nhật theo khu vực được chọn
- [x] Hoàn thiện `KPI_Carbon_Intensity`, gửi worksheet cho Trung Kiên tích hợp vào Overview

**Trung Kiên:**
- [x] `Renewable_Energy`: 5 worksheet MT4, filter Year + Region
- [x] Tooltip Bubble chart: Country + Year + renewable_share (%) + CO₂ per capita + GDP per capita
- [x] Chú thích trên worksheet `energy_per_capita`: "Coverage: 174/190 quốc gia ISO"
- [x] Hoàn thiện `KPI_Renewable`
- [x] `Overview` lắp ráp hoàn chỉnh: ghép 4 KPI widget từ các thành viên + Line chart CO₂ toàn cầu + Choropleth map CO₂ per capita + navigation buttons sang 4 Dashboard cá nhân
- [x] Filter `Year`, `Region`, `Income Group` hoạt động xuyên suốt Overview

---

### Phase 5 — Viết báo cáo | 25–26/05

**Cấu trúc báo cáo cá nhân (4–6 trang):**

```
1. Phát biểu mục tiêu (0.5 trang)
   - Câu hỏi nghiên cứu 1/2/3
2. Giải thích indicator (0.5 trang)
   - Tên, mã, đơn vị, % missing 2000–2020
3. Trực quan hoá & Nhận xét (3–4 trang)
   - Mỗi biểu đồ: ảnh chụp + nhận xét 3 cấp (xu hướng → phân bổ → điểm đặc biệt)
   - Nhận xét bám sát số liệu từ data — không nhận định chủ quan
4. Trả lời 3 câu hỏi nghiên cứu (1 trang)
   - Mỗi câu hỏi: 1 đoạn, kèm số liệu dẫn chứng từ biểu đồ
```

---

### Phase 6 — Quay video | 27/05

#### Video 1 — Hướng dẫn sử dụng Tableau (~3–5 phút)

**Người quay:** Xuân Trí (dùng màn hình demo trên `WDI_Dashboard.twbx`)

**Nội dung (kịch bản):**

| Thời lượng | Nội dung |
|---|---|
| 0:00–0:30 | Giới thiệu: tên nhóm, dataset WDI, file `WDI_CO2_Energy_Economy_2000_2020.csv` |
| 0:30–1:30 | Kết nối dữ liệu: Connect → Text File → kiểm tra kiểu cột, gán Geographic Role |
| 1:30–2:30 | Tạo worksheet cơ bản: kéo thả dimension/measure, thêm filter, đổi kiểu biểu đồ |
| 2:30–3:30 | Dùng filter Income Group + Year trên Dashboard, click action điều hướng giữa các tab |
| 3:30–4:30 | Demo tooltip tùy chỉnh và Calculated Field `co2_total_pct_change` |
| 4:30–5:00 | Xuất workbook `.twbx` (Packaged Workbook) |


**Xuân Trí:**
- [ ] Chuẩn bị kịch bản chi tiết và thực hành trước khi quay
- [ ] Quay video, kiểm tra âm thanh và chất lượng màn hình
- [ ] Xuất file video (MP4, ≥ 1080p) đặt tên `video_01_tableau_huongdan.mp4`

---

#### Video 2 — Trình bày kết quả phân tích (~8–12 phút)

**Hình thức:** Mỗi thành viên trình bày phần mục tiêu của mình (2–3 phút/người), Tuấn Anh mở đầu và kết thúc.

**Cấu trúc video:**

| Thời lượng | Nội dung | Người trình bày |
|---|---|---|
| 0:00–1:00 | Giới thiệu: bài toán chung, dataset, phương pháp | Tuấn Anh |
| 1:00–3:30 | MT1: xu hướng & phân bố CO₂ tổng thể — demo CO2_Emissions | Tuấn Anh |
| 3:30–5:30 | MT2: CO₂ per capita theo nhóm thu nhập — demo CO2_Per_Capita | Xuân Trí |
| 5:30–7:30 | MT3: carbon intensity & tăng trưởng GDP — demo Carbon_Intensity | Đức Phúc |
| 7:30–9:30 | MT4: chuyển dịch năng lượng tái tạo — demo Renewable_Energy | Trung Kiên |
| 9:30–10:30 | Kết luận: tổng hợp findings từ 4 MT, liên kết với bài toán chung | Tuấn Anh |

**Yêu cầu nội dung (áp dụng quy ước phân tích 2.1):**
- Mỗi thành viên trình bày ≥ 2 findings cụ thể kèm số liệu từ data
- Không đưa ra nhận định ngoài phạm vi quan sát được từ biểu đồ
- Demo trực tiếp trên Dashboard (không dùng slide)

---

### Phase 7 — Review & Nộp | 27–28/05

**Tuấn Anh:**
- [ ] Nhận báo cáo lắp ráp từ Đức Phúc → final check + fix lỗi định dạng
- [ ] Đóng gói `[Tên_Nhóm].zip` theo cấu trúc mục 7
- [ ] Giải nén zip ở thư mục mới, xác nhận đủ file, không có `.DS_Store` / `__pycache__`
- [ ] Nộp lên Moodle trước deadline 28/05

**Xuân Trí:**
- [ ] Mở `.twbx` trên máy khác (khác máy người tạo): xác nhận tất cả worksheet load đúng, filter và action hoạt động
- [ ] Review chéo: đọc phần báo cáo MT4 (Trung Kiên) — kiểm tra nhận xét có kèm số liệu cụ thể, không nhận định chủ quan

**Đức Phúc:**
- [ ] Chạy lại `notebooks/WDI_EDA.ipynb`: Restart Kernel → Run All → không lỗi → KHÔNG xóa output
- [ ] Review chéo: đọc phần báo cáo MT1 (Tuấn Anh)

**Trung Kiên:**
- [ ] Xuất PDF từ Tableau: kiểm tra ảnh trong PDF khớp với biểu đồ trong `.twbx`, không có trang trắng
- [ ] Gửi PDF cho Tuấn Anh để đóng gói
- [ ] Review chéo: đọc phần báo cáo MT2 (Xuân Trí)

---

## 7. Cấu trúc nộp `[Tên_Nhóm].zip`

```
[Tên_Nhóm]/
├── data/
│   ├── raw/
│   │   ├── WDI_CSV.zip                   (raw — giữ nguyên)
│   │   ├── WDICSV.csv
│   │   ├── WDISeries.csv
│   │   ├── WDICountry.csv
│   │   └── ...                           (các file WDI khác)
│   └── processed/
│       └── WDI_CO2_Energy_Economy_2000_2020.csv  (output Section 7 của notebook)
├── notebooks/
│   └── WDI_EDA.ipynb                     (đã chạy lại, KHÔNG xóa output)
├── figures/                              (7 PNG từ EDA)
├── WDI_Dashboard.twbx
├── video_01_tableau_huongdan.mp4
├── video_02_ketqua_phantich.mp4
└── [Tên_Nhóm].pdf
```

---

## 8. Checklist tiêu chí chấm điểm

| Tiêu chí | Điểm | Kiểm tra | Xong |
|---|---|---|---|
| 4 mục tiêu riêng, đóng góp vào bài toán chung | 20% | Mỗi MT có phát biểu mục tiêu + 3 câu hỏi + 5 biểu đồ | [ ] |
| Tiền xử lý đầy đủ trong notebook | 20% | Chạy lại không lỗi, output còn nguyên | [ ] |
| Báo cáo bố cục khoa học | 20% | Mỗi nhận xét trỏ được về ≥ 1 con số trong biểu đồ | [ ] |
| Biểu đồ phù hợp tính chất dữ liệu | 10% | Bao phủ ≥ 7 loại toàn nhóm | [x] |
| Biểu đồ có tiêu đề / nhãn trục + đơn vị / legend / tooltip | 10% | Kiểm tra từng worksheet | [~] đang đồng bộ — xem `refact_plan.md` |
| Nhận xét bám sát số liệu, chỉ ra xu hướng + outlier | 10% | Không có nhận định chủ quan | [ ] |
| Dashboard bố cục hợp lý, dễ đọc | 5% | Kiểm tra 1920×1080 | [ ] |
| Filter + action hoạt động xuyên suốt | 5% | Test Year, Region, Income Group | [ ] |

---

## 9. Tài liệu tham khảo

| File | Nội dung |
|---|---|
| `docs/requirements.md` | Yêu cầu đồ án gốc |
| `docs/eda_report.md` | Kết quả EDA: missing rate, coverage, khuyến nghị indicator |
| `docs/WDI_CO2_Energy_Economy_2000_2020_columns.md` | Tài liệu schema dataset chính cho Tableau |
| `notebooks/WDI_EDA.ipynb` | Pipeline đầy đủ: EDA (Section 1–5) → quyết định indicator (Section 6) → build dataset (Section 7) |
| `data/processed/WDI_CO2_Energy_Economy_2000_2020.csv` | Dataset chính cho Tableau |
