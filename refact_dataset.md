# Kế hoạch tinh gọn EDA và xây dựng dataset Tableau-ready

## 1. Quyết định thiết kế

Không cần giữ quy trình 3 giai đoạn:

```text
EDA raw WDI -> WDI_CO2_Analysis.csv -> refactor -> WDI_CO2_Energy_Economy_2000_2020.csv
```

Nên tinh gọn thành 2 giai đoạn:

```text
Giai đoạn 1 — EDA WDI gốc và ra quyết định phân tích
Giai đoạn 2 — Build trực tiếp dataset Tableau-ready từ raw WDI
```

Lý do:

- `WDI_CO2_Analysis.csv` là dataset trung gian đã bộc lộ vấn đề: `country_code` lẫn ISO Country với WB Aggregate, metadata aggregate bị NaN, thiếu `co2_total_index_2000`.
- Nếu đã biết schema cuối cần dùng cho Tableau, tạo file trung gian rồi refactor lại là thừa.
- Đi trực tiếp từ raw WDI sang `WDI_CO2_Energy_Economy_2000_2020.csv` giúp notebook ngắn hơn, ít lỗi hơn, và dễ giải thích hơn trong báo cáo.

Dataset cuối cùng:

```text
data/processed/WDI_CO2_Energy_Economy_2000_2020.csv
```

Dataset này là file chính để connect Tableau.

---

## 2. Cấu trúc notebook đề xuất

`notebooks/WDI_EDA.ipynb` nên có outline:

```text
0. Setup
1. Load raw WDI files

PHASE 1 — EDA & decisions
2. Dataset overview
3. Country Code classification
4. Missing by year
5. Indicator/topic coverage
6. Country coverage
7. Select topic, time range, indicators, entities
8. Define final Tableau schema

PHASE 2 — Build Tableau-ready dataset
9. Filter selected indicators/entities/years
10. Reshape raw WDI to analysis table
11. Build entity metadata
12. Add derived fields
13. Validate dataset
14. Export WDI_CO2_Energy_Economy_2000_2020.csv
```

Output chính:

```text
docs/eda_report.md
docs/WDI_CO2_Energy_Economy_2000_2020_columns.md
data/processed/WDI_CO2_Energy_Economy_2000_2020.csv
figures/eda_missing_by_year.png
figures/eda_missing_by_indicator.png
figures/eda_country_coverage.png
figures/eda_indicator_usability_by_topic.png
```

`WDI_Cleaned_Final.csv` có thể giữ nếu muốn làm archive dữ liệu đã lọc, nhưng không bắt buộc cho Tableau. Nếu giữ, phải ghi rõ:

```text
WDI_Cleaned_Final.csv = output phụ / archive preprocessing
WDI_CO2_Energy_Economy_2000_2020.csv = dataset chính cho Tableau
```

---

## 3. Giai đoạn 1 — EDA WDI gốc và ra quyết định

### 3.1 Mục tiêu EDA

EDA chỉ cần phục vụ các quyết định thiết kế dataset và bài toán:

| Câu hỏi | Quyết định cần rút ra |
|---|---|
| WDI có cấu trúc ra sao? | Hiểu wide format, cột năm, metadata |
| `Country Code` đại diện cho gì? | Phân biệt ISO Country và WB Aggregate |
| Missing phân bố ra sao? | Chọn giai đoạn, indicator, country đủ coverage |
| Topic nào phù hợp? | Chọn `Environment` |
| Indicators nào dùng cho bài toán chung? | Chọn 8 indicators chính |
| Entity nào cần giữ? | 190 ISO Country + 13 WB Aggregate |
| Schema cuối nên như thế nào? | Chốt `entity_*` schema cho Tableau |

Không cần EDA quá rộng. Những phần có thể bỏ hoặc đưa vào phụ lục:

| Có thể bỏ/gộp | Lý do |
|---|---|
| Quá nhiều biểu đồ sub-topic | Không trực tiếp ảnh hưởng đến dataset cuối |
| Indicator prefix analysis quá chi tiết | Không cần cho quyết định Tableau |
| Ví dụ ngoài bài toán CO2 như GDP vs life expectancy | Làm notebook lệch khỏi bài toán chung |
| Nhiều scenario filtering | Chỉ cần 3-4 kịch bản quan trọng |
| Nhận xét dài cho mọi chart EDA | Chỉ giữ kết luận ra quyết định |

### 3.2 Setup và load dữ liệu

```python
from pathlib import Path
import re

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

DATA_DIR = Path("data")
PROCESSED_DIR = DATA_DIR / "processed"
FIGURES_DIR = Path("figures")

PROCESSED_DIR.mkdir(parents=True, exist_ok=True)
FIGURES_DIR.mkdir(parents=True, exist_ok=True)
```

Input:

```text
data/WDICSV.csv
data/WDICountry.csv
data/WDISeries.csv
```

Validate:

```python
assert (DATA_DIR / "WDICSV.csv").exists()
assert (DATA_DIR / "WDICountry.csv").exists()
assert (DATA_DIR / "WDISeries.csv").exists()
```

### 3.3 Dataset overview

Đọc `WDICSV.csv`, chuẩn hóa tên cột và xác định các cột năm:

```python
df_raw = pd.read_csv(DATA_DIR / "WDICSV.csv", low_memory=False)
df_raw.columns = df_raw.columns.str.strip()

year_cols_all = sorted(
    [c for c in df_raw.columns if re.fullmatch(r"\d{4}", c)],
    key=int,
)
```

Các thông tin cần ghi:

```text
Số dòng
Số cột
Số Country Code
Số Indicator Code
Khoảng năm
```

Kết quả kỳ vọng hiện tại:

```text
395.276 dòng
70 cột
266 Country Code
1.486 Indicator Code
1960-2025
```

### 3.4 Country Code classification

`Country Code` không luôn là quốc gia. Cần phân loại:

| Loại | Ý nghĩa | Ví dụ |
|---|---|---|
| `ISO Country` | Quốc gia/vùng lãnh thổ thật | `VNM`, `CHN`, `USA` |
| `WB Aggregate` | Nhóm tổng hợp World Bank | `WLD`, `HIC`, `EAS` |
| `Unclassified` | Không phân loại được | `INX` |

Logic:

```python
df_country = pd.read_csv(DATA_DIR / "WDICountry.csv", low_memory=False)
df_country.columns = df_country.columns.str.strip()

iso_codes = set(df_country.loc[df_country["Region"].notna(), "Country Code"])

def classify_country_code(code):
    if code in iso_codes:
        return "ISO Country"
    if code == "INX":
        return "Unclassified"
    return "WB Aggregate"
```

Kết quả kỳ vọng:

```text
217 ISO Country
48 WB Aggregate
1 Unclassified
```

Kết luận cần ghi trong notebook:

```text
Không được trộn ISO Country và WB Aggregate trong cùng SUM/AVG,
vì WB Aggregate đã bao gồm nhiều quốc gia.
```

### 3.5 Missing by year

Mục đích: chọn khoảng năm phân tích.

Tính missing rate theo năm:

```python
missing_by_year = df_raw[year_cols_all].isna().mean().mul(100)
```

Figure cần giữ:

```text
figures/eda_missing_by_year.png
```

Kết luận hiện tại:

```text
Chọn 2000-2020.
Trước 2000 missing cao hơn.
Sau 2020 missing tăng do data lag.
2000-2020 đủ dài để phân tích xu hướng.
```

### 3.6 Indicator/topic coverage

Mục đích: chọn topic và indicators.

Tính missing rate theo `Indicator Code` trên raw WDI:

```python
indicator_missing = (
    df_raw
    .groupby("Indicator Code")[year_cols_all]
    .apply(lambda g: g.isna().sum().sum() / g.size * 100)
    .rename("missing_pct")
    .reset_index()
)
```

Gắn topic từ `WDISeries.csv`:

```python
df_series = pd.read_csv(DATA_DIR / "WDISeries.csv", low_memory=False)
df_series.columns = df_series.columns.str.strip()
```

Tính số indicator tốt:

```text
good indicator = missing_pct < 50
```

Figure cần giữ:

```text
figures/eda_missing_by_indicator.png
figures/eda_indicator_usability_by_topic.png
```

Kết luận hiện tại:

```text
354 indicators có missing < 50%.
Environment có 144 indicators, 65 indicators tốt, tỷ lệ khoảng 45%.
Chọn topic Environment cho bài toán CO2 và năng lượng.
```

### 3.7 Country coverage

Mục đích: chọn danh sách ISO Country đủ coverage.

Chỉ xét ISO Country. Tính coverage theo country trên các indicator/năm đã xét.

Quyết định:

```text
Giữ ISO Country có coverage >= 50%.
```

Kết quả kỳ vọng:

```text
190 ISO Country
```

Figure cần giữ:

```text
figures/eda_country_coverage.png
```

### 3.8 Chọn bài toán chung

Từ EDA, chốt:

```text
Topic = Environment
Giai đoạn = 2000-2020
Scope = 190 ISO Country + 13 WB Aggregate
```

Bài toán chung:

```text
Trong giai đoạn 2000-2020, phát thải CO2 toàn cầu và cơ cấu sử dụng
năng lượng đã thay đổi như thế nào? Sự thay đổi đó phân bổ ra sao giữa
các quốc gia, khu vực và nhóm thu nhập? Mối quan hệ giữa phát thải CO2,
tăng trưởng kinh tế và chuyển dịch năng lượng thể hiện ra sao qua dữ liệu?
```

4 mục tiêu:

| MT | Nội dung | Entity chính |
|---|---|---|
| MT1 | CO2 tổng thể và phân bổ địa lý | World, Region, Country |
| MT2 | CO2 per capita theo nhóm thu nhập | Income Group, Country |
| MT3 | Carbon intensity và GDP/CO2 | Income Group, Region, Country |
| MT4 | Renewable energy | Income Group, Region, Country |

### 3.9 Chọn indicators

Chọn trực tiếp từ EDA và yêu cầu của bài toán:

| Mã WDI | Cột output | Dùng cho |
|---|---|---|
| `EN.GHG.CO2.MT.CE.AR5` | `co2_total_mt` | MT1, MT3 |
| `EN.GHG.CO2.PC.CE.AR5` | `co2_per_capita` | MT1, MT2, MT3 |
| `EG.FEC.RNEW.ZS` | `renewable_share` | MT4 |
| `EG.ELC.RNEW.ZS` | `renewable_elec` | MT4 |
| `EG.USE.ELEC.KH.PC` | `elec_per_capita` | MT4 |
| `NY.GDP.PCAP.CD` | `gdp_per_capita` | MT2, MT3 |
| `NY.GDP.MKTP.KD.ZG` | `gdp_growth` | MT3 |
| `SP.POP.TOTL` | `population` | Context/KPI |

Hai indicator không có trong raw WDI hiện tại:

| Indicator | Xử lý |
|---|---|
| `EN.ATM.CO2E.KT` | Không có, dùng `co2_total_mt` |
| `EN.ATM.CO2E.PP.GD` | Không có, tính `carbon_intensity_approx` trong Tableau hoặc notebook |

### 3.10 Chọn entities

Giữ:

```text
190 ISO Country đã qua country coverage filter
13 WB Aggregate cần cho phân tích nhóm/khu vực
```

13 WB Aggregate:

```text
WLD
HIC, UMC, LMC, LIC
EAS, ECS, LCN, MEA, NAC, SAS, SSF
OED
```

---

## 4. Giai đoạn 2 — Build trực tiếp dataset Tableau-ready

## 4.1 Mục tiêu

Tạo trực tiếp:

```text
data/processed/WDI_CO2_Energy_Economy_2000_2020.csv
```

Không tạo `WDI_CO2_Analysis.csv` trung gian.

Yêu cầu dataset cuối:

```text
1 entity x 1 year
203 entities x 21 years = 4.263 rows
```

Bao gồm:

```text
190 Country
1 World
4 Income Group
7 Region
1 OECD
```

---

## 5. Schema `WDI_CO2_Energy_Economy_2000_2020.csv`

### 5.1 Metadata

| Cột | Kiểu | Ý nghĩa | Ví dụ |
|---|---|---|---|
| `entity_code` | string | Mã định danh entity | `VNM`, `HIC`, `WLD`, `EAS` |
| `entity_name` | string | Tên hiển thị | `Vietnam`, `High income`, `World` |
| `entity_level` | string | Cấp dữ liệu | `Country`, `World`, `Income Group`, `Region`, `OECD` |
| `aggregate_type` | string | Loại aggregate | `None`, `World`, `Income`, `Region`, `OECD` |
| `year` | integer | Năm | `2000` ... `2020` |
| `is_country` | boolean | Có phải country/vùng lãnh thổ thật không | `TRUE/FALSE` |
| `is_wb_aggregate` | boolean | Có phải WB Aggregate không | `TRUE/FALSE` |
| `map_eligible` | boolean | Có được dùng cho map không | `TRUE` chỉ với Country |
| `region` | string/null | Khu vực địa lý | `East Asia & Pacific` |
| `income_group` | string/null | Nhóm thu nhập | `Lower middle income` |

### 5.2 Indicators

| Cột | Đơn vị | Nguồn |
|---|---|---|
| `co2_total_mt` | Mt CO2eq | `EN.GHG.CO2.MT.CE.AR5` |
| `co2_per_capita` | tấn CO2eq/người | `EN.GHG.CO2.PC.CE.AR5` |
| `renewable_share` | % final energy consumption | `EG.FEC.RNEW.ZS` |
| `renewable_elec` | % electricity output | `EG.ELC.RNEW.ZS` |
| `elec_per_capita` | kWh/người | `EG.USE.ELEC.KH.PC` |
| `gdp_per_capita` | current USD | `NY.GDP.PCAP.CD` |
| `gdp_growth` | % năm | `NY.GDP.MKTP.KD.ZG` |
| `population` | người | `SP.POP.TOTL` |

### 5.3 Derived fields

| Cột | Công thức | Ghi chú |
|---|---|---|
| `co2_pc_index_2000` | `co2_per_capita(t) / co2_per_capita(2000) * 100` | Đổi tên rõ từ `co2_index_2000` |
| `gdp_pc_index_2000` | `gdp_per_capita(t) / gdp_per_capita(2000) * 100` | Đổi tên rõ từ `gdp_index_2000` |
| `co2_total_index_2000` | `co2_total_mt(t) / co2_total_mt(2000) * 100` | Dùng cho MT3 |
| `co2_share_world` | `co2_total_mt(entity) / co2_total_mt(WLD) * 100` | Dùng cho MT1 |

Output column order:

```text
entity_code
entity_name
entity_level
aggregate_type
year
is_country
is_wb_aggregate
map_eligible
region
income_group
co2_total_mt
co2_per_capita
renewable_share
renewable_elec
elec_per_capita
gdp_per_capita
gdp_growth
population
co2_pc_index_2000
gdp_pc_index_2000
co2_total_index_2000
co2_share_world
```

Shape kỳ vọng:

```text
4.263 rows x 22 columns
```

---

## 6. Entity mapping

### 6.1 Country

Điều kiện:

```text
Country Code thuộc 190 ISO Country đã chọn
```

Mapping:

| Cột | Giá trị |
|---|---|
| `entity_code` | `Country Code` |
| `entity_name` | `Country Name` |
| `entity_level` | `Country` |
| `aggregate_type` | `None` |
| `is_country` | `TRUE` |
| `is_wb_aggregate` | `FALSE` |
| `map_eligible` | `TRUE` |
| `region` | từ `WDICountry.csv` |
| `income_group` | từ `WDICountry.csv` |

### 6.2 World

| Code | entity_level | aggregate_type | region | income_group |
|---|---|---|---|---|
| `WLD` | `World` | `World` | `World` | null |

### 6.3 Income Group

| Code | entity_name | entity_level | aggregate_type | region | income_group |
|---|---|---|---|---|---|
| `HIC` | High income | Income Group | Income | Aggregates | High income |
| `UMC` | Upper middle income | Income Group | Income | Aggregates | Upper middle income |
| `LMC` | Lower middle income | Income Group | Income | Aggregates | Lower middle income |
| `LIC` | Low income | Income Group | Income | Aggregates | Low income |

### 6.4 Region

| Code | entity_name | entity_level | aggregate_type | region | income_group |
|---|---|---|---|---|---|
| `EAS` | East Asia & Pacific | Region | Region | East Asia & Pacific | null |
| `ECS` | Europe & Central Asia | Region | Region | Europe & Central Asia | null |
| `LCN` | Latin America & Caribbean | Region | Region | Latin America & Caribbean | null |
| `MEA` | Middle East & North Africa | Region | Region | Middle East & North Africa | null |
| `NAC` | North America | Region | Region | North America | null |
| `SAS` | South Asia | Region | Region | South Asia | null |
| `SSF` | Sub-Saharan Africa | Region | Region | Sub-Saharan Africa | null |

### 6.5 OECD

| Code | entity_name | entity_level | aggregate_type | region | income_group |
|---|---|---|---|---|---|
| `OED` | OECD members | OECD | OECD | Aggregates | null |

---

## 7. Build steps

### 7.1 Filter raw WDI

Từ `WDICSV.csv`, lọc:

```text
years = 2000-2020
indicators = 8 selected indicators
entities = 190 ISO Country + 13 WB Aggregate
```

### 7.2 Reshape wide -> long -> wide

Raw WDI đang là wide theo năm:

```text
Country Code x Indicator Code x year columns
```

Chuyển sang long:

```text
Country Code
Country Name
Indicator Code
year
value
```

Sau đó pivot thành wide theo indicators:

```text
entity_code x year x indicator columns
```

### 7.3 Rename indicators

Mapping:

```python
FOCUS_INDICATORS = {
    "EN.GHG.CO2.MT.CE.AR5": "co2_total_mt",
    "EN.GHG.CO2.PC.CE.AR5": "co2_per_capita",
    "EG.FEC.RNEW.ZS": "renewable_share",
    "EG.ELC.RNEW.ZS": "renewable_elec",
    "EG.USE.ELEC.KH.PC": "elec_per_capita",
    "NY.GDP.PCAP.CD": "gdp_per_capita",
    "NY.GDP.MKTP.KD.ZG": "gdp_growth",
    "SP.POP.TOTL": "population",
}
```

### 7.4 Build entity metadata

Tạo các cột:

```text
entity_level
aggregate_type
is_country
is_wb_aggregate
map_eligible
region
income_group
```

Không để WB Aggregate thiếu metadata cần thiết.

### 7.5 Add derived fields

Tính theo từng `entity_code`:

```text
co2_pc_index_2000
gdp_pc_index_2000
co2_total_index_2000
```

Tính theo `WLD`:

```text
co2_share_world
```

Quy tắc:

```text
Nếu base năm 2000 thiếu hoặc bằng 0 -> index = NaN.
Không nội suy dữ liệu thiếu.
```

### 7.6 Export

```python
df_tableau.to_csv(
    PROCESSED_DIR / "WDI_CO2_Energy_Economy_2000_2020.csv",
    index=False,
    encoding="utf-8-sig",
)
```

---

## 8. Validation

### 8.1 Shape/entity checks

```python
assert df_tableau.shape == (4263, 22)
assert df_tableau["entity_code"].nunique() == 203
assert df_tableau["year"].min() == 2000
assert df_tableau["year"].max() == 2020
assert df_tableau["year"].nunique() == 21
```

Expected entity counts:

| `entity_level` | Entity count | Row count |
|---|---:|---:|
| Country | 190 | 3.990 |
| World | 1 | 21 |
| Income Group | 4 | 84 |
| Region | 7 | 147 |
| OECD | 1 | 21 |
| **Total** | **203** | **4.263** |

### 8.2 Tableau metadata checks

```python
assert df_tableau.loc[df_tableau["map_eligible"], "entity_level"].eq("Country").all()
assert df_tableau.loc[df_tableau["map_eligible"], "entity_code"].nunique() == 190

wb = df_tableau[df_tableau["is_wb_aggregate"]]
assert wb["region"].notna().all()
assert df_tableau[df_tableau["entity_level"].eq("Income Group")]["income_group"].notna().all()
assert df_tableau[df_tableau["entity_level"].eq("Region")]["region"].notna().all()
```

### 8.3 Derived field checks

Với entity có base hợp lệ:

```text
co2_pc_index_2000 at 2000 = 100
gdp_pc_index_2000 at 2000 = 100
co2_total_index_2000 at 2000 = 100
```

Kiểm tra `co2_share_world`:

```text
WLD co2_share_world = 100 mỗi năm
Country share sum không nhất thiết = 100 vì chỉ giữ 190 ISO Country.
```

### 8.4 Missing checks cần báo cáo

Không xử lý NaN bằng nội suy. Chỉ báo cáo missing:

| Cột | Lưu ý |
|---|---|
| `co2_total_mt` | 4 ISO Country thiếu toàn bộ |
| `co2_per_capita` | Cascade từ CO2 total |
| `elec_per_capita` | Missing cao, chủ yếu do IEA không thu thập |
| `income_group` | Một số ISO Country có thể thiếu theo metadata WDI |

---

## 9. Cách dùng trong Tableau

| Mục đích | Filter |
|---|---|
| Choropleth map | `map_eligible = TRUE` |
| Top quốc gia | `entity_level = "Country"` |
| Scatter quốc gia | `entity_level = "Country"` |
| Box plot theo income group | `entity_level = "Country"` và `income_group` not null |
| World trend | `entity_code = "WLD"` |
| 4 nhóm thu nhập | `entity_level = "Income Group"` |
| 7 khu vực WB | `entity_level = "Region"` |
| OECD | `entity_level = "OECD"` |
| Không double-count | Luôn chọn đúng `entity_level` trước khi SUM/AVG |

Theo dashboard:

| Dashboard | Entity nên dùng |
|---|---|
| `Overview` | `WLD` line + `Country` map + KPI từ `World`/`Income Group` |
| `CO2_Emissions` | `World`, `Region`, `Country` |
| `CO2_Per_Capita` | `Income Group`, `Country` |
| `Carbon_Intensity` | `Income Group`, `Region`, `Country` |
| `Renewable_Energy` | `Income Group`, `Region`, `Country` |

---

## 10. Documentation updates

Sau khi tạo `WDI_CO2_Energy_Economy_2000_2020.csv`, cập nhật:

### 10.1 `plan.md`

Thay dataset chính:

```text
WDI_CO2_Analysis.csv -> WDI_CO2_Energy_Economy_2000_2020.csv
```

Cập nhật filter convention:

```text
Map / so sánh quốc gia: map_eligible = TRUE
So sánh nhóm thu nhập: entity_level = "Income Group"
Baseline toàn cầu: entity_code = "WLD"
So sánh khu vực: entity_level = "Region"
```

### 10.2 `docs/WDI_CO2_Energy_Economy_2000_2020_columns.md`

Tạo tài liệu mới cho schema cuối:

```text
docs/WDI_CO2_Energy_Economy_2000_2020_columns.md
```

Giải thích rõ:

```text
entity_code
entity_level
aggregate_type
map_eligible
co2_pc_index_2000
gdp_pc_index_2000
co2_total_index_2000
```

### 10.3 `docs/eda_report.md`

Cập nhật vai trò file:

```text
WDI_CO2_Energy_Economy_2000_2020.csv = dataset chính cho Tableau
WDI_CO2_Analysis.csv = không dùng nữa / bản thử nghiệm cũ nếu còn giữ
```

---

## 11. Acceptance criteria

Dataset mới đạt yêu cầu khi:

1. Có file `data/processed/WDI_CO2_Energy_Economy_2000_2020.csv`.
2. Shape là `4.263 x 22`.
3. Có 203 `entity_code`.
4. Có đủ 5 `entity_level`:

```text
Country
World
Income Group
Region
OECD
```

5. `map_eligible = TRUE` chỉ xuất hiện ở 190 Country.
6. 13 WB Aggregate không thiếu `region`.
7. 4 Income Group không thiếu `income_group`.
8. Không tự tính lại WB Aggregate từ Country; dùng trực tiếp WDI aggregate.
9. `co2_total_index_2000` được tính đúng.
10. Tableau tạo được các view sau mà không cần calculated filter phức tạp:

```text
World trend
Income group trend
Region trend
Country map
Top 10 country bar chart
Country scatter
```

---

## 12. Lưu ý quan trọng

### 12.1 Không tự tính lại WB Aggregate

Không cộng/trung bình 190 Country để tạo `WLD`, `HIC`, `EAS`, vì World Bank Aggregate có phương pháp tính riêng.

Quy tắc:

```text
Phân tích nhóm -> dùng trực tiếp WB Aggregate từ WDI.
Phân tích quốc gia -> dùng Country.
Không trộn hai tầng trong cùng phép tính.
```

### 12.2 `renewable_share` và `renewable_elec` khác mẫu số

Không dùng chung hai chỉ số này trong cùng stacked chart.

Nếu cần stacked area renewable vs non-renewable:

```text
renewable_share
non_renewable_share = 100 - renewable_share
```

### 12.3 `co2_share_world` của Country không cộng đúng 100%

Vì chỉ giữ 190 ISO Country sau lọc coverage:

```text
Tổng co2_share_world của Country khoảng 95-96%, không phải 100%.
```

Trong báo cáo cần diễn đạt:

```text
190 Country trong dataset chiếm khoảng 95-96% tổng phát thải WLD.
```

### 12.4 Action giữa aggregate và country

Click `HIC` hoặc `EAS` không tự động filter country map nếu chưa thiết kế parameter/action riêng.

Khuyến nghị:

- Dùng aggregate rows cho trend/KPI.
- Dùng `income_group` hoặc `region` trên Country rows để filter map/scatter/box plot.
- Không kỳ vọng aggregate row là parent object của country rows trong Tableau.

---

## 13. Kết luận

Nên bỏ dataset trung gian `WDI_CO2_Analysis.csv` khỏi quy trình chính.

Quy trình cuối nên là:

```text
Raw WDI
  -> EDA decisions
  -> direct build WDI_CO2_Energy_Economy_2000_2020.csv
  -> Tableau dashboard
```

Thiết kế này ngắn hơn, rõ hơn và giảm lỗi khi dựng Tableau.
