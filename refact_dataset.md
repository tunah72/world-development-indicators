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
| Indicators nào dùng cho bài toán chung? | Liệt kê indicator ứng viên theo topic/sub-topic thật, tính missing rate, rồi chọn indicator phù hợp |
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

Mục đích: chọn topic và indicator bằng EDA, không tự đặt trước mã indicator rồi mới đi kiểm tra trong dataset.

Nguyên tắc:

```text
1. Đọc metadata thật từ WDISeries.csv.
2. Parse Topic thành general_topic và sub_topic.
3. Liệt kê các indicator thuộc topic/sub-topic liên quan trực tiếp tới BÀI TOÁN CHUNG.
4. Tính missing rate của từng indicator trong phạm vi phân tích.
5. Chỉ sau đó mới chọn indicator cho dataset Tableau.
```

Không làm:

```text
Tự nghĩ trước một mã indicator mong muốn
-> kiểm tra có tồn tại không
-> nếu không có thì thay bằng field tự chế.
```

Parse topic/sub-topic:

```python
df_series = pd.read_csv(DATA_DIR / "WDISeries.csv", low_memory=False)
df_series.columns = df_series.columns.str.strip()

topic_parts = df_series["Topic"].str.split(":", n=1, expand=True)
df_series["general_topic"] = topic_parts[0].str.strip()
df_series["sub_topic"] = topic_parts[1].str.strip()
```

Tính missing rate theo `Indicator Code` trên phạm vi phân tích:

```python
YEARS_FINAL = [str(y) for y in range(2000, 2021)]

indicator_missing = (
    df_raw
    .loc[df_raw["Country Code"].isin(entity_codes)]
    .groupby("Indicator Code")[YEARS_FINAL]
    .apply(lambda g: g.isna().sum().sum() / g.size * 100)
    .rename("missing_pct")
    .reset_index()
)
```

Trong đó `entity_codes` là:

```text
190 ISO Country đã qua coverage filter
+ 13 WB Aggregate phục vụ Tableau
= 203 entities
```

Candidate pool cho BÀI TOÁN CHUNG:

```text
Environment: Emissions
Environment: Energy production & use
Economic Policy & Debt: National accounts...   # context GDP
Health: Population: Structure                  # context per-capita/KPI
```

Figure cần giữ:

```text
figures/eda_missing_by_indicator.png
figures/eda_indicator_usability_by_topic.png
```

Kết luận cần ghi:

```text
Không chọn indicator bằng cách đoán mã.
Chọn topic/sub-topic từ metadata WDI trước, sau đó lọc theo missing rate và ý nghĩa phân tích.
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

### 3.9 Liệt kê indicator ứng viên theo topic/sub-topic

Missing rate dưới đây tính trên phạm vi:

```text
203 entities x 21 năm = 4.263 entity-year
Giai đoạn 2000-2020
```

#### 3.9.1 Context kinh tế và dân số

Các indicator này không thuộc `Environment`, nhưng cần cho phần GDP, per-capita và KPI của BÀI TOÁN CHUNG.

| Mã WDI | Topic/sub-topic | Missing % | Entity có dữ liệu | Ý nghĩa | Đơn vị |
|---|---|---:|---:|---|---|
| `NY.GDP.MKTP.KD.ZG` | Economic Policy & Debt: National accounts: Growth rates | 0.9% | 203/203 | GDP annual growth | % |
| `NY.GDP.PCAP.CD` | Economic Policy & Debt: National accounts: US$ at current prices: Aggregate indicators | 0.6% | 203/203 | GDP per capita | Current US$ |
| `SP.POP.TOTL` | Health: Population: Structure | 0.0% | 203/203 | Total population | Unit |

#### 3.9.2 Environment: Emissions

| Mã WDI | Missing % | Entity có dữ liệu | Ý nghĩa | Đơn vị |
|---|---:|---:|---|---|
| `EN.ATM.PM25.MC.M3` | 1.0% | 201/203 | PM2.5 air pollution, mean annual exposure | microgram per cubic meter |
| `EN.GHG.ALL.MT.CE.AR5` | 2.0% | 199/203 | Total greenhouse gas emissions excluding LULUCF | Mt CO2eq |
| `EN.GHG.ALL.PC.CE.AR5` | 2.0% | 199/203 | Total greenhouse gas emissions per capita excluding LULUCF | t CO2e/capita |
| `EN.GHG.CH4.AG.MT.CE.AR5` | 2.0% | 199/203 | Methane emissions from Agriculture | Mt CO2eq |
| `EN.GHG.CH4.MT.CE.AR5` | 2.0% | 199/203 | Methane emissions total excluding LULUCF | Mt CO2eq |
| `EN.GHG.CH4.WA.MT.CE.AR5` | 2.0% | 199/203 | Methane emissions from Waste | Mt CO2eq |
| `EN.GHG.CH4.ZG.AR5` | 2.0% | 199/203 | Methane emissions change from 1990 | % |
| `EN.GHG.CO2.IP.MT.CE.AR5` | 2.0% | 199/203 | CO2 emissions from Industrial Processes | Mt CO2eq |
| `EN.GHG.CO2.MT.CE.AR5` | 2.0% | 199/203 | CO2 emissions total excluding LULUCF | Mt CO2eq |
| `EN.GHG.CO2.PC.CE.AR5` | 2.0% | 199/203 | CO2 emissions per capita excluding LULUCF | t CO2e/capita |
| `EN.GHG.N2O.AG.MT.CE.AR5` | 2.0% | 199/203 | Nitrous oxide emissions from Agriculture | Mt CO2eq |
| `EN.GHG.N2O.IP.MT.CE.AR5` | 2.0% | 199/203 | Nitrous oxide emissions from Industrial Processes | Mt CO2eq |
| `EN.GHG.N2O.MT.CE.AR5` | 2.0% | 199/203 | Nitrous oxide emissions total excluding LULUCF | Mt CO2eq |
| `EN.GHG.N2O.WA.MT.CE.AR5` | 2.0% | 199/203 | Nitrous oxide emissions from Waste | Mt CO2eq |
| `EN.GHG.N2O.ZG.AR5` | 2.0% | 199/203 | Nitrous oxide emissions change from 1990 | % |
| `EN.GHG.TOT.ZG.AR5` | 2.0% | 199/203 | Total GHG emissions change from 1990 | % |
| `EN.GHG.CO2.RT.GDP.KD` | 2.5% | 199/203 | Carbon intensity of GDP | kg CO2e per 2021 constant US$ GDP |
| `EN.GHG.CO2.ZG.AR5` | 2.5% | 198/203 | CO2 emissions change from 1990 | % |
| `EN.GHG.CH4.BU.MT.CE.AR5` | 3.4% | 196/203 | Methane emissions from Building energy | Mt CO2eq |
| `EN.GHG.CH4.FE.MT.CE.AR5` | 3.4% | 196/203 | Methane emissions from Fugitive energy | Mt CO2eq |
| `EN.GHG.CH4.IC.MT.CE.AR5` | 3.4% | 196/203 | Methane emissions from Industrial Combustion | Mt CO2eq |
| `EN.GHG.CH4.PI.MT.CE.AR5` | 3.4% | 196/203 | Methane emissions from Power Industry | Mt CO2eq |
| `EN.GHG.CH4.TR.MT.CE.AR5` | 3.4% | 196/203 | Methane emissions from Transport energy | Mt CO2eq |
| `EN.GHG.CO2.BU.MT.CE.AR5` | 3.4% | 196/203 | CO2 emissions from Building energy | Mt CO2eq |
| `EN.GHG.CO2.IC.MT.CE.AR5` | 3.4% | 196/203 | CO2 emissions from Industrial Combustion | Mt CO2eq |
| `EN.GHG.CO2.PI.MT.CE.AR5` | 3.4% | 196/203 | CO2 emissions from Power Industry | Mt CO2eq |
| `EN.GHG.CO2.TR.MT.CE.AR5` | 3.4% | 196/203 | CO2 emissions from Transport energy | Mt CO2eq |
| `EN.GHG.N2O.BU.MT.CE.AR5` | 3.4% | 196/203 | Nitrous oxide emissions from Building energy | Mt CO2eq |
| `EN.GHG.N2O.IC.MT.CE.AR5` | 3.4% | 196/203 | Nitrous oxide emissions from Industrial Combustion | Mt CO2eq |
| `EN.GHG.N2O.PI.MT.CE.AR5` | 3.4% | 196/203 | Nitrous oxide emissions from Power Industry | Mt CO2eq |
| `EN.GHG.N2O.TR.MT.CE.AR5` | 3.4% | 196/203 | Nitrous oxide emissions from Transport energy | Mt CO2eq |
| `EN.GHG.CO2.RT.GDP.PP.KD` | 4.2% | 195/203 | Carbon intensity of GDP, PPP basis | kg CO2e per 2021 PPP $ |
| `EN.GHG.CO2.FE.MT.CE.AR5` | 4.9% | 193/203 | CO2 emissions from Fugitive energy | Mt CO2eq |
| `EN.GHG.CO2.LU.OS.MT.CE.AR5` | 5.4% | 192/203 | CO2 net fluxes from LULUCF organic soil | Mt CO2eq |
| `EN.GHG.CO2.LU.DF.MT.CE.AR5` | 5.9% | 191/203 | CO2 net fluxes from LULUCF deforestation | Mt CO2eq |
| `EN.GHG.CO2.LU.FL.MT.CE.AR5` | 5.9% | 191/203 | CO2 net fluxes from LULUCF forest land | Mt CO2eq |
| `EN.GHG.CO2.LU.MT.CE.AR5` | 5.9% | 191/203 | CO2 net fluxes from LULUCF total | Mt CO2eq |
| `EN.GHG.N2O.FE.MT.CE.AR5` | 5.9% | 191/203 | Nitrous oxide emissions from Fugitive energy | Mt CO2eq |
| `EN.GHG.CO2.LU.OL.MT.CE.AR5` | 6.4% | 190/203 | CO2 net fluxes from LULUCF other land | Mt CO2eq |
| `EN.GHG.ALL.LU.MT.CE.AR5` | 7.4% | 188/203 | Total GHG emissions including LULUCF | Mt CO2eq |
| `EN.GHG.FGAS.IP.MT.CE.AR5` | 18.2% | 166/203 | F-gases emissions from Industrial Processes | Mt CO2eq |
| `EN.GHG.CO2.AG.MT.CE.AR5` | 40.4% | 121/203 | CO2 emissions from Agriculture | Mt CO2eq |
| `EN.GHG.CO2.WA.MT.CE.AR5` | 46.3% | 109/203 | CO2 emissions from Waste | Mt CO2eq |
| `EN.GHG.CH4.IP.MT.CE.AR5` | 47.8% | 106/203 | Methane emissions from Industrial Processes | Mt CO2eq |
| `EN.ATM.PM25.MC.ZS` | 53.6% | 198/203 | Population exposed to PM2.5 above WHO guideline | % population |
| `EN.ATM.PM25.MC.T1.ZS` | 56.6% | 185/203 | Population exposed to PM2.5 above WHO Interim Target 1 | % population |
| `EN.ATM.PM25.MC.T2.ZS` | 56.6% | 185/203 | Population exposed to PM2.5 above WHO Interim Target 2 | % population |
| `EN.ATM.PM25.MC.T3.ZS` | 56.6% | 185/203 | Population exposed to PM2.5 above WHO Interim Target 3 | % population |

#### 3.9.3 Environment: Energy production & use

| Mã WDI | Missing % | Entity có dữ liệu | Ý nghĩa | Đơn vị |
|---|---:|---:|---|---|
| `EG.ELC.ACCS.ZS` | 0.4% | 203/203 | Access to electricity | % population |
| `EG.FEC.RNEW.ZS` | 0.4% | 203/203 | Renewable energy consumption share | % final energy consumption |
| `EG.ELC.RNWX.KH` | 0.5% | 202/203 | Renewable electricity production excluding hydro | kWh |
| `EG.EGY.PRIM.PP.KD` | 0.9% | 202/203 | Primary energy intensity | MJ per 2021 PPP $ GDP |
| `EG.ELC.COAL.ZS` | 0.9% | 202/203 | Electricity production from coal | % electricity production |
| `EG.ELC.HYRO.ZS` | 0.9% | 202/203 | Electricity production from hydro | % electricity production |
| `EG.ELC.NGAS.ZS` | 0.9% | 202/203 | Electricity production from natural gas | % electricity production |
| `EG.ELC.NUCL.ZS` | 0.9% | 202/203 | Electricity production from nuclear | % electricity production |
| `EG.ELC.PETR.ZS` | 0.9% | 202/203 | Electricity production from oil | % electricity production |
| `EG.ELC.RNWX.ZS` | 0.9% | 202/203 | Electricity production from renewable sources excluding hydro | % electricity production |
| `EG.ELC.ACCS.UR.ZS` | 1.1% | 202/203 | Urban access to electricity | % urban population |
| `EG.ELC.FOSL.ZS` | 1.8% | 202/203 | Electricity production from oil, gas and coal | % electricity production |
| `EG.CFT.ACCS.RU.ZS` | 3.0% | 197/203 | Rural access to clean fuels and technologies for cooking | % rural population |
| `EG.CFT.ACCS.UR.ZS` | 3.0% | 197/203 | Urban access to clean fuels and technologies for cooking | % urban population |
| `EG.CFT.ACCS.ZS` | 3.0% | 197/203 | Access to clean fuels and technologies for cooking | % population |
| `EG.ELC.RNEW.ZS` | 3.6% | 202/203 | Renewable electricity output share | % electricity output |
| `EG.ELC.ACCS.RU.ZS` | 5.0% | 202/203 | Rural access to electricity | % rural population |
| `EG.USE.PCAP.KG.OE` | 19.4% | 187/203 | Energy use per capita | kg oil equivalent per capita |
| `EG.GDP.PUSE.KO.PP` | 21.6% | 184/203 | GDP per unit of energy use | PPP $ per kg oil equivalent |
| `EG.USE.COMM.FO.ZS` | 21.9% | 187/203 | Fossil fuel energy consumption | % energy consumption |
| `EG.USE.COMM.CL.ZS` | 22.1% | 159/203 | Alternative and nuclear energy | % energy use |
| `EG.USE.ELEC.KH.PC` | 22.1% | 159/203 | Electric power consumption per capita | kWh per capita |
| `EG.GDP.PUSE.KO.PP.KD` | 22.2% | 180/203 | GDP per unit of energy use, constant PPP | constant 2021 PPP $ per kg oil equivalent |
| `EG.USE.COMM.GD.PP.KD` | 22.2% | 180/203 | Energy use per GDP | kg oil equivalent per $1,000 GDP |
| `EG.USE.CRNW.ZS` | 22.5% | 159/203 | Combustible renewables and waste | % total energy |
| `EG.ELC.LOSS.ZS` | 22.6% | 159/203 | Electric power transmission and distribution losses | % output |
| `EG.IMP.CONS.ZS` | 28.7% | 156/203 | Net energy imports | % energy use |

### 3.10 Chọn indicators cho dataset Tableau

Tiêu chí chọn:

| Tiêu chí | Ý nghĩa |
|---|---|
| Relevance | Trả lời trực tiếp một phần của BÀI TOÁN CHUNG |
| Coverage | Missing đủ thấp cho 2000-2020 và 203 entities; ngoại lệ phải có lý do phân tích rõ |
| Non-duplication | Không đưa quá nhiều biến sector chi tiết nếu mục tiêu chỉ cần xu hướng tổng thể |
| Tableau usability | Dễ dùng cho filter theo `entity_level`, line/bar/map/scatter/dual-axis |

Indicator được chọn:

| Mã WDI | Cột output | Missing % | Lý do chọn | Dùng cho |
|---|---|---:|---|---|
| `EN.GHG.CO2.MT.CE.AR5` | `co2_total_mt` | 2.0% | Đo phát thải CO2 tổng, đúng trọng tâm MT1 | MT1, MT3 |
| `EN.GHG.CO2.PC.CE.AR5` | `co2_per_capita` | 2.0% | Chuẩn hóa theo dân số, phù hợp so sánh quốc gia/nhóm thu nhập | MT1, MT2 |
| `EN.GHG.CO2.RT.GDP.KD` | `carbon_intensity_gdp` | 2.5% | Indicator carbon intensity thật trong WDI, không cần tự tạo bằng công thức xấp xỉ | MT3 |
| `EG.FEC.RNEW.ZS` | `renewable_share` | 0.4% | Đo tỷ trọng năng lượng tái tạo trong final energy consumption | MT4 |
| `EG.ELC.RNEW.ZS` | `renewable_elec` | 3.6% | Đo tỷ trọng điện tái tạo trong electricity output | MT4 |
| `EG.USE.ELEC.KH.PC` | `elec_per_capita` | 22.1% | Missing cao hơn nhưng hữu ích để biểu diễn mức tiêu thụ điện; giữ và ghi chú coverage | MT4 |
| `NY.GDP.PCAP.CD` | `gdp_per_capita` | 0.6% | Context kinh tế và scatter với CO2 per capita | MT2, MT3 |
| `NY.GDP.MKTP.KD.ZG` | `gdp_growth` | 0.9% | Tăng trưởng GDP hằng năm, dùng cho phân tích CO2-GDP | MT3 |
| `SP.POP.TOTL` | `population` | 0.0% | Context dân số, bubble size/KPI, kiểm tra per-capita | Context/KPI |

Indicator không chọn dù có liên quan:

| Nhóm | Lý do không chọn |
|---|---|
| PM2.5 | Là ô nhiễm không khí, lệch khỏi bài toán CO2-năng lượng-GDP |
| CH4/N2O/F-gases | Thuộc GHG rộng hơn, làm dashboard phân tán khỏi trọng tâm CO2 |
| CO2 theo sector chi tiết | Hữu ích cho phân tích sâu, nhưng vượt phạm vi 4 MT hiện tại |
| Electricity mix chi tiết theo coal/oil/gas/hydro/nuclear | Có thể dùng nếu mở rộng MT4, nhưng không cần cho dataset chính |
| Access to electricity/cooking | Đo tiếp cận hạ tầng, không trực tiếp đo chuyển dịch cơ cấu năng lượng |
| `EN.GHG.CO2.RT.GDP.PP.KD` | Carbon intensity theo PPP; chọn `EN.GHG.CO2.RT.GDP.KD` để nhất quán với GDP constant US$ |

### 3.11 Chọn entities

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
| `carbon_intensity_gdp` | kg CO2e per 2021 constant US$ GDP | `EN.GHG.CO2.RT.GDP.KD` |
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
carbon_intensity_gdp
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
4.263 rows x 23 columns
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
indicators = 9 selected indicators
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
    "EN.GHG.CO2.RT.GDP.KD": "carbon_intensity_gdp",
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
assert df_tableau.shape == (4263, 23)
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
| `carbon_intensity_gdp` | Missing thấp; dùng indicator thật của WDI thay cho field xấp xỉ |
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
carbon_intensity_gdp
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
2. Shape là `4.263 x 23`.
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
9. Dataset có 9 indicator được chọn từ candidate list theo topic/sub-topic thật, gồm `carbon_intensity_gdp` từ `EN.GHG.CO2.RT.GDP.KD`.
10. `co2_total_index_2000` được tính đúng.
11. Tableau tạo được các view sau mà không cần calculated filter phức tạp:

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
