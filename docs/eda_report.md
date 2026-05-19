# Báo cáo EDA — World Development Indicators (WDI)

**Ngày thực hiện:** 19/05/2026  
**Notebook:** `notebooks/WDI_EDA.ipynb` (58 cells, 32 code cells, toàn bộ đã chạy)  
**Mục đích:** Tài liệu này tóm tắt kết quả khám phá dữ liệu, quyết định tiền xử lý và tính chất của hai dataset đầu ra. Đây là căn cứ để viết phần **Tiền xử lý dữ liệu** trong báo cáo đồ án.

---

## 1. Nguồn dữ liệu

**Nguồn:** World Bank — World Development Indicators (WDI), phiên bản tải ngày 09/04/2026.  
**Địa chỉ:** `https://databank.worldbank.org/data/download/WDI_CSV.zip`  
**File chính:** `WDICSV.csv` (187 MB), đi kèm `WDISeries.csv` (metadata chỉ số) và `WDICountry.csv` (metadata quốc gia).

---

## 2. Tính chất dataset gốc (WDICSV.csv)

### 2.1 Cấu trúc

| Thuộc tính | Giá trị |
|---|---|
| Số bản ghi (hàng) | 395,276 |
| Số cột | 70 (4 cột meta + 66 cột năm) |
| Cột meta | `Country Name`, `Country Code`, `Indicator Name`, `Indicator Code` |
| Khoảng năm | 1960–2025 (66 năm) |
| Số Country Code | 266 |
| Số Indicator Code | 1,486 |
| Tổng ô dữ liệu | > 26 triệu (row × year) |
| Định dạng | Wide format (mỗi năm = 1 cột) |

### 2.2 Phân loại Country Code

| Loại | Số lượng | Tỷ lệ | Mô tả |
|---|---|---|---|
| ISO Country | 217 | 81.6% | Quốc gia và vùng lãnh thổ thực sự |
| WB Aggregate | 48 | 18.0% | Khu vực địa lý và nhóm thu nhập do World Bank tổng hợp |
| Unclassified | 1 (INX) | 0.4% | Không phân loại được |

**Lưu ý quan trọng:** WB Aggregate không phải quốc gia riêng lẻ. Tổng hợp (SUM/AVG) trên cả hai nhóm này trong cùng một phép tính sẽ gây double-counting.

WB Aggregate codes dùng trong phân tích: `WLD` (Thế giới), `HIC`, `UMC`, `LMC`, `LIC` (4 nhóm thu nhập), `EAS`, `ECS`, `LCN`, `MEA`, `NAC`, `SAS`, `SSF` (7 khu vực), `OED` (OECD).

---

## 3. Phân tích chất lượng dữ liệu

### 3.1 Tỷ lệ dữ liệu thiếu (NaN) tổng thể

- **Tỷ lệ NaN toàn bộ dataset:** 65.9% (hơn 17 triệu ô trong 26 triệu)
- Năm có ít NaN nhất: **2015** (42.6%)
- Năm có nhiều NaN nhất: **2025** (94.3%)
- Năm 1960: ~90% NaN

**Nguyên nhân tỷ lệ NaN cao:**
1. Nhiều chỉ số chỉ bắt đầu được thu thập từ sau năm 2000 (ví dụ: các chỉ số IEA về năng lượng)
2. Các nước đang phát triển có năng lực thống kê thấp hơn trong giai đoạn đầu
3. Độ trễ báo cáo (data lag): số liệu kinh tế-xã hội thường mất 1–3 năm để được kiểm toán và công bố — giải thích tại sao NaN tăng đột biến từ 2021 trở đi

### 3.2 Tỷ lệ dữ liệu thiếu theo chỉ số

| Nhóm | Ngưỡng NaN | Số indicator |
|---|---|---|
| Tốt (Good) | < 50% | **354** |
| Trung bình | 50–79% | ~580 |
| Thưa (Sparse) | 80–99% | 552 |

Phân phối có hai đỉnh rõ rệt: một nhóm lớn ~100% NaN (chỉ số "chết") và một nhóm nhỏ có coverage cao. Không có General Topic nào mà toàn bộ chỉ số đều đạt ngưỡng tốt — bắt buộc phải lọc ở mức indicator, không lọc ở mức topic.

**Chỉ số có tỷ lệ thiếu thấp nhất:** `SM.POP.NETM` (Di cư ròng, 0.38%), tiếp theo là các chỉ số `SP.*` (Dân số/nhân khẩu học).

### 3.3 Tỷ lệ dữ liệu thiếu theo chủ đề

| General Topic | Tổng indicator | Indicator tốt (<50%) | Tỷ lệ |
|---|---|---|---|
| Economic Policy & Debt | 360 | 114 | 32% |
| Health | 251 | 89 | 35% |
| **Environment** | 144 | **65** | **45%** |
| Social Protection & Labor | 169 | 3 | 2% |
| Education | 156 | 14 | 9% |
| Poverty | 24 | ~0 | 0% |

→ **Environment là topic có tỷ lệ indicator đạt ngưỡng tốt cao nhất (45%)**, phù hợp cho bài toán phân tích CO₂ và năng lượng.

### 3.4 Coverage theo quốc gia (ISO Country)

| Chỉ số | Giá trị |
|---|---|
| Trung vị coverage | 82.6% |
| Cao nhất | Ghana (GHA): 96.6% |
| Thấp nhất | St. Martin (MAF): 10.2% |

Phân phối coverage lệch phải — hơn 50% quốc gia có coverage trên 82.6%. Các quốc gia có coverage thấp (<40%) chủ yếu là đảo quốc nhỏ, lãnh thổ phụ thuộc hoặc khu vực xung đột.

### 3.5 Khối lượng dữ liệu hợp lệ theo thập kỷ

| Thập kỷ | Data points hợp lệ |
|---|---|
| 1980s | 793,138 |
| 1990s | 1,171,386 |
| **2000s** | **1,567,376** |
| **2010s** | **1,732,265** |
| 2020s (2020–2025) | 760,190 |

Giai đoạn 2000–2020 có mật độ dữ liệu cao nhất và ổn định nhất — đây là cơ sở để chọn giai đoạn phân tích.

---

## 4. Quyết định tiền xử lý

### 4.1 Lọc thời gian

**Chọn 2000–2020 (21 năm).** Lý do:
- Giai đoạn có mật độ dữ liệu cao nhất (1.5–1.7 triệu data points/thập kỷ)
- Loại bỏ phần trước năm 2000 (NaN cao, nhiều chỉ số chưa được thu thập)
- Loại bỏ 2021–2025 (NaN tăng đột biến do data lag)

### 4.2 Lọc indicator

**Ngưỡng:** missing < 50% trên toàn bộ giai đoạn 1960–2025.  
**Kết quả:** Giữ lại 354/1,486 indicators.

*Lưu ý:* Ngưỡng này tính trên toàn bộ lịch sử, dẫn đến một số indicator chỉ được thu thập từ năm 2000 (ví dụ: các chỉ số IEA về năng lượng) bị loại khỏi `WDI_Cleaned_Final.csv`. Các indicator này vẫn được đưa vào `WDI_CO2_Energy_Economy_2000_2020.csv` qua bước xử lý riêng, sau khi xác nhận có missing rate thấp trong giai đoạn 2000–2020.

### 4.3 Lọc quốc gia

**Ngưỡng:** coverage ≥ 50% (có dữ liệu cho ít nhất 50% tổng số chỉ số).  
**Kết quả:** Giữ lại 190/217 ISO Countries. 27 quốc gia bị loại chủ yếu là đảo quốc nhỏ và lãnh thổ phụ thuộc.

### 4.4 Kịch bản lọc đã đánh giá

| Kịch bản | Ngưỡng indicator | Ngưỡng quốc gia | Số dòng | Indicator | Quốc gia |
|---|---|---|---|---|---|
| Lỏng nhất | < 80% | ≥ 20% | ~3.67M | ~800 | ~220 |
| **Đã chọn (sweet spot)** | **< 50%** | **≥ 50%** | **1.31M** | **354** | **190** |
| Chặt hơn | < 30% | ≥ 70% | ~0.5M | ~150 | ~150 |
| Khắt khe nhất | < 20% | ≥ 80% | ~0.09M | 85 | 53 |

Kịch bản đã chọn cân bằng giữa chất lượng và phạm vi phân tích: đủ indicator bao phủ 4 mục tiêu, đủ quốc gia để vẽ choropleth map có ý nghĩa, kích thước phù hợp với Tableau.

---

## 5. Dataset trung gian — `WDI_Cleaned_Final.csv`

| Thuộc tính | Giá trị |
|---|---|
| Đường dẫn | `data/processed/WDI_Cleaned_Final.csv` |
| Định dạng | Long format (mỗi dòng = 1 quốc gia × 1 indicator × 1 năm) |
| Shape | 1,313,977 dòng × 9 cột |
| Giai đoạn | 2000–2020 (21 năm) |
| Indicator | 354 (missing < 50% trên toàn bộ dataset) |
| ISO Country | 190 quốc gia (coverage ≥ 50%) |
| WB Aggregate | 48 mã tổng hợp |
| Encoding | UTF-8 BOM (tương thích Tableau) |

**Cấu trúc 9 cột:**

| Cột | Kiểu | Mô tả |
|---|---|---|
| `country_code` | string | Mã ISO 3166 alpha-3 hoặc WB aggregate code |
| `country_name` | string | Tên đầy đủ |
| `indicator_code` | string | Mã chỉ số WDI |
| `indicator_name` | string | Tên đầy đủ chỉ số |
| `Year` | integer | Năm (2000–2020) |
| `Value` | float | Giá trị đo |
| `country_type` | string | `"ISO Country"` hoặc `"WB Aggregate"` |
| `topic` | string | General Topic (12 nhóm từ WDISeries.csv) |
| `sub_topic` | string | Sub-topic chi tiết |

**Mục đích:** File nền lưu trữ toàn bộ dữ liệu đã lọc chất lượng. Được yêu cầu trong cấu trúc nộp bài.

---

## 6. Dataset phân tích Tableau-ready — `WDI_CO2_Energy_Economy_2000_2020.csv`

### 6.1 Tổng quan

| Thuộc tính | Giá trị |
|---|---|
| Đường dẫn | `data/processed/WDI_CO2_Energy_Economy_2000_2020.csv` |
| Định dạng | Wide format (1 dòng = 1 entity × 1 năm) |
| Shape | 4,263 dòng × 23 cột |
| Giai đoạn | 2000–2020 (21 năm) |
| ISO Country | 190 quốc gia |
| WB Aggregate | 13 mã tổng hợp |
| Encoding | UTF-8 BOM |
| Kích thước | 0.90 MB |

Dataset này thay thế `WDI_CO2_Analysis.csv` trong quy trình chính. Điểm thay đổi quan trọng là không còn dùng `country_code`/`country_type` chung chung, mà chuyển sang nhóm cột `entity_*` để biểu diễn rõ:

- `Country`: quốc gia/vùng lãnh thổ thật, dùng cho map.
- `Region`: aggregate khu vực World Bank, dùng cho so sánh theo khu vực.
- `Income Group`: aggregate nhóm thu nhập, dùng cho phân tích HIC/UMC/LMC/LIC.
- `World` và `OECD`: aggregate tham chiếu.

### 6.2 Cấu trúc 23 cột

**Metadata và Tableau control (10 cột):**

| Cột | Kiểu | Mô tả |
|---|---|---|
| `entity_code` | string | ISO alpha-3 hoặc WB aggregate code |
| `entity_name` | string | Tên đầy đủ |
| `entity_level` | string | `Country`, `Region`, `Income Group`, `World`, `OECD` |
| `aggregate_type` | string | `None`, `Region`, `Income`, `World`, `OECD` |
| `year` | integer | Năm (2000–2020) |
| `is_country` | boolean | TRUE nếu là quốc gia ISO |
| `is_wb_aggregate` | boolean | TRUE nếu là aggregate WB |
| `map_eligible` | boolean | TRUE cho các entity có thể dùng trên choropleth map |
| `region` | string | Khu vực địa lý WB cho quốc gia hoặc tên khu vực aggregate |
| `income_group` | string | Nhóm thu nhập WB cho quốc gia hoặc aggregate nhóm thu nhập |

**Indicator (9 cột) — Mã gốc WDI:**

| Cột | Indicator gốc | Đơn vị | Phục vụ |
|---|---|---|---|
| `co2_total_mt` | `EN.GHG.CO2.MT.CE.AR5` | Mt CO₂eq | MT1 |
| `co2_per_capita` | `EN.GHG.CO2.PC.CE.AR5` | tấn CO₂eq/người | MT1, MT2 |
| `carbon_intensity_gdp` | `EN.GHG.CO2.RT.GDP.KD` | kg CO₂eq / 2021 constant US$ GDP | MT3 |
| `renewable_share` | `EG.FEC.RNEW.ZS` | % | MT4 |
| `renewable_elec` | `EG.ELC.RNEW.ZS` | % | MT4 |
| `elec_per_capita` | `EG.USE.ELEC.KH.PC` | kWh/người | MT4 |
| `gdp_per_capita` | `NY.GDP.PCAP.CD` | USD hiện hành | MT2, MT3 |
| `gdp_growth` | `NY.GDP.MKTP.KD.ZG` | % hàng năm | MT3 |
| `population` | `SP.POP.TOTL` | người | MT1 (bubble size) |

**Cột phái sinh (4 cột) — Tính từ indicator:**

| Cột | Công thức | Dùng cho |
|---|---|---|
| `co2_pc_index_2000` | `co2_per_capita(t) / co2_per_capita(2000) × 100` | MT3 dual-axis |
| `gdp_pc_index_2000` | `gdp_per_capita(t) / gdp_per_capita(2000) × 100` | MT3 dual-axis |
| `co2_total_index_2000` | `co2_total_mt(t) / co2_total_mt(2000) × 100` | MT3 decoupling GDP–CO₂ tổng |
| `co2_share_world` | `co2_total_mt(entity) / co2_total_mt(WLD) × 100` | MT1 slope chart |

### 6.3 Entity coverage

| `entity_level` | Số entity | Số dòng |
|---|---:|---:|
| `Country` | 190 | 3,990 |
| `Region` | 7 | 147 |
| `Income Group` | 4 | 84 |
| `World` | 1 | 21 |
| `OECD` | 1 | 21 |

Các rule dùng trong Tableau:

- Chỉ dùng `map_eligible = TRUE` cho choropleth map để tránh đưa aggregate vào bản đồ.
- Khi tính tổng/trung bình theo quốc gia, lọc `entity_level = "Country"` để tránh double-counting.
- Khi phân tích theo khu vực, dùng `entity_level = "Region"`.
- Khi phân tích nhóm thu nhập, dùng `entity_level = "Income Group"`.

### 6.4 Chất lượng dữ liệu trong dataset cuối

**Tỷ lệ NaN theo cột indicator/phái sinh (chỉ Country — 3,990 dòng):**

| Cột | NaN % | NaN count | Dạng missing |
|---|---|---|---|
| `population` | 0.0% | 0 | — |
| `renewable_share` | 0.5% | 19 | Tản mạn |
| `gdp_per_capita` | 0.6% | 24 | Tản mạn cuối chuỗi |
| `gdp_growth` | 1.0% | 40 | Tản mạn đầu/cuối |
| `co2_total_mt` | 2.1% | 84 | **Cấu trúc** |
| `co2_per_capita` | 2.1% | 84 | **Cấu trúc** |
| `co2_share_world` | 2.1% | 84 | Cascade từ co2_total_mt |
| `co2_pc_index_2000` | 2.6% | 105 | Cascade từ co2_per_capita |
| `co2_total_index_2000` | 2.6% | 105 | Cascade từ co2_total_mt |
| `renewable_elec` | 3.8% | 152 | Hỗn hợp |
| `gdp_pc_index_2000` | 0.8% | 32 | Cascade từ gdp_per_capita |
| `elec_per_capita` | **23.6%** | 941 | **Cấu trúc (46 quốc gia)** |

**Phân loại NaN và nguyên nhân:**

| Loại | Cột | Quốc gia/Lý do | Xử lý |
|---|---|---|---|
| Cấu trúc — thay đổi lãnh thổ | `co2_total_mt`, `co2_per_capita` | MNE, SRB (tách từ SCG 2006); SSD (độc lập 2011); PSE (lãnh thổ đặc biệt) | Giữ NaN. WB Aggregate đủ dữ liệu |
| Cấu trúc — nguồn không thu thập | `elec_per_capita` | 46 quốc gia (đảo quốc nhỏ, LDC) không báo cáo cho IEA | Giữ NaN. Phân tích Income Group dùng WB Aggregate |
| Tản mạn — gap trong chuỗi | `renewable_elec` | 19 quốc gia thiếu 1–20 năm; một số gap nhảy vọt (COG: 28%→93%) không đủ cơ sở nội suy | Giữ NaN. Bật "Connect Lines" trên Line chart |
| Tản mạn — data lag | `gdp_per_capita`, `gdp_growth` | Cuối chuỗi hoặc quốc gia mới thành lập | Giữ NaN |

**Quyết định xử lý NaN:** Giữ nguyên toàn bộ NaN. Không nội suy. Tableau xử lý NaN tự nhiên trên tất cả loại biểu đồ.

### 6.5 Chỉ số CO2 combustion không có trong dataset

| Indicator Code | Tên cột dự kiến | Xử lý thay thế |
|---|---|---|
| `EN.ATM.CO2E.KT` | `co2_combustion_kt` | Không tồn tại trong WDICSV.csv phiên bản này. Dùng `co2_total_mt` thay thế |

Carbon intensity không cần tính xấp xỉ vì dataset cuối đã dùng indicator thật `EN.GHG.CO2.RT.GDP.KD` dưới tên cột `carbon_intensity_gdp`.

### 6.6 Lưu ý đặc thù cho từng mục tiêu phân tích

| MT | Lưu ý |
|---|---|
| MT1 | 4 quốc gia (MNE, SRB, PSE, SSD) không có dữ liệu CO₂ — cần ghi chú trên map |
| MT2 | `co2_per_capita` của WB Aggregate (HIC/LIC) đầy đủ 21 năm — dùng cho so sánh nhóm |
| MT3 | Có sẵn cả `co2_pc_index_2000`, `gdp_pc_index_2000` và `co2_total_index_2000`; không cần tạo thêm Calculated Field cho index cơ bản |
| MT4 | `elec_per_capita`: 144/190 quốc gia có chuỗi đầy đủ 2000–2020; 146/190 có ít nhất 1 năm. `renewable_share` và `renewable_elec` có mẫu số khác nhau — không dùng chung trong stacked chart |

---

## 7. So sánh hai dataset đầu ra

| Tiêu chí | `WDI_Cleaned_Final.csv` | `WDI_CO2_Energy_Economy_2000_2020.csv` |
|---|---|---|
| Mục đích | Dataset nền lưu trữ, nộp bài | Dataset phân tích trực tiếp trên Tableau |
| Định dạng | Long format | Wide format |
| Kích thước | 196 MB — 1,313,977 dòng | 0.90 MB — 4,263 dòng |
| Indicator | 354 (tất cả topic) | 9 (Environment + context) |
| Cột | 9 | 23 |
| Phái sinh | Không | 4 cột index/share |
| Metadata địa lý | `country_type`, `topic`, `sub_topic` | `entity_level`, `aggregate_type`, `region`, `income_group`, flags Tableau |
| WB Aggregate | 48 mã | 13 mã (được chọn lọc) |

---

## 8. Tóm tắt quy trình tiền xử lý

```
WDICSV.csv (raw, 395K dòng, wide format)
    │
    ├─[Section 1–7]─────────────────────────────────────────────────
    │  EDA: phân tích missing, country code, topic, time series
    │
    ├─[Section 7]───────────────────────────────────────────────────
    │  Lọc: indicator < 50% NaN, quốc gia ≥ 50% coverage, năm 2000–2020
    │  Melt wide → long, gắn country_type, topic, sub_topic
    │  → WDI_Cleaned_Final.csv (354 indicators, 190 quốc gia)
    │
    ├─[Section 8]───────────────────────────────────────────────────
    │  Quyết định: chọn Topic Environment
    │  Kiểm kê 10 indicator mục tiêu → 8/10 có sẵn trong dataset
    │
    └─[Section 9]───────────────────────────────────────────────────
       Lọc 8 indicator, 190 ISO Country + 13 WB Aggregate, năm 2000–2020
       Melt → long, pivot → wide
       Gắn entity_level, aggregate_type, region, income_group
       Tính 4 cột phái sinh
       → WDI_CO2_Energy_Economy_2000_2020.csv (4.263 dòng × 23 cột)
```

---

*Tài liệu này được tổng hợp từ `notebooks/WDI_EDA.ipynb`. Mọi con số có thể kiểm chứng bằng cách chạy lại notebook.*
