# Ý nghĩa các cột trong `WDI_CO2_Energy_Economy_2000_2020.csv`

**File:** `data/processed/WDI_CO2_Energy_Economy_2000_2020.csv`  
**Mục đích:** Dataset chính để trực quan hóa bằng Tableau cho bài toán CO2, năng lượng tái tạo và kinh tế giai đoạn 2000-2020.  
**Shape:** 4.263 dòng x 23 cột  
**Đơn vị dòng:** 1 entity x 1 year

---

## 1. Entity scope

Dataset dùng khái niệm `entity` thay cho `country`, vì không phải mọi mã đều là quốc gia.

| `entity_level` | Số entity | Số dòng | Dùng cho |
|---|---:|---:|---|
| `Country` | 190 | 3.990 | Map, top country, scatter, box plot |
| `World` | 1 | 21 | Baseline toàn cầu |
| `Income Group` | 4 | 84 | So sánh HIC/UMC/LMC/LIC |
| `Region` | 7 | 147 | So sánh khu vực World Bank |
| `OECD` | 1 | 21 | Tham chiếu phụ nếu cần |

WB Aggregate được giữ trực tiếp từ WDI, không tự tính lại từ 190 country.

---

## 2. Metadata columns

| Cột | Kiểu | Ý nghĩa | Ví dụ |
|---|---|---|---|
| `entity_code` | string | Mã định danh entity | `VNM`, `CHN`, `WLD`, `HIC`, `EAS` |
| `entity_name` | string | Tên hiển thị | `Vietnam`, `World`, `High income` |
| `entity_level` | string | Cấp dữ liệu | `Country`, `World`, `Income Group`, `Region`, `OECD` |
| `aggregate_type` | string | Loại aggregate | `None`, `World`, `Income`, `Region`, `OECD` |
| `year` | integer | Năm quan sát | 2000-2020 |
| `is_country` | boolean | Entity là country/vùng lãnh thổ thật | `TRUE/FALSE` |
| `is_wb_aggregate` | boolean | Entity là WB Aggregate | `TRUE/FALSE` |
| `map_eligible` | boolean | Có thể dùng trên choropleth map | `TRUE` chỉ với `Country` |
| `region` | string | Khu vực địa lý hoặc nhóm tổng hợp | `East Asia & Pacific`, `Aggregates`, `World` |
| `income_group` | string/null | Nhóm thu nhập | `High income`, `Lower middle income` |

### Lưu ý metadata

- `map_eligible = TRUE` chỉ áp dụng cho 190 `Country`.
- 13 WB Aggregate đều có `region` sau refactor.
- 4 Income Group (`HIC`, `UMC`, `LMC`, `LIC`) đều có `income_group`.
- Một số `Country` có thể thiếu `income_group` theo metadata WDI, hiện gồm `ETH` và `VEN`.

---

## 3. WB Aggregate mapping

| `entity_code` | `entity_name` | `entity_level` | `aggregate_type` | `region` | `income_group` |
|---|---|---|---|---|---|
| `WLD` | World | World | World | World | null |
| `HIC` | High income | Income Group | Income | Aggregates | High income |
| `UMC` | Upper middle income | Income Group | Income | Aggregates | Upper middle income |
| `LMC` | Lower middle income | Income Group | Income | Aggregates | Lower middle income |
| `LIC` | Low income | Income Group | Income | Aggregates | Low income |
| `EAS` | East Asia & Pacific | Region | Region | East Asia & Pacific | null |
| `ECS` | Europe & Central Asia | Region | Region | Europe & Central Asia | null |
| `LCN` | Latin America & Caribbean | Region | Region | Latin America & Caribbean | null |
| `MEA` | Middle East, North Africa, Afghanistan & Pakistan | Region | Region | Middle East & North Africa | null |
| `NAC` | North America | Region | Region | North America | null |
| `SAS` | South Asia | Region | Region | South Asia | null |
| `SSF` | Sub-Saharan Africa | Region | Region | Sub-Saharan Africa | null |
| `OED` | OECD members | OECD | OECD | Aggregates | null |

---

## 4. Indicator columns

| Cột | Mã WDI | Đơn vị | Dùng cho |
|---|---|---|---|
| `co2_total_mt` | `EN.GHG.CO2.MT.CE.AR5` | Mt CO2eq | MT1, MT3 |
| `co2_per_capita` | `EN.GHG.CO2.PC.CE.AR5` | tấn CO2eq/người | MT1, MT2, MT3 |
| `carbon_intensity_gdp` | `EN.GHG.CO2.RT.GDP.KD` | kg CO2e per 2021 constant US$ GDP | MT3 |
| `renewable_share` | `EG.FEC.RNEW.ZS` | % final energy consumption | MT4 |
| `renewable_elec` | `EG.ELC.RNEW.ZS` | % electricity output | MT4 |
| `energy_per_capita` | `EG.USE.PCAP.KG.OE` | kg dầu quy đổi/người | MT4 |
| `gdp_per_capita` | `NY.GDP.PCAP.CD` | current USD | MT2, MT3 |
| `gdp_growth` | `NY.GDP.MKTP.KD.ZG` | % hằng năm | MT3 |
| `population` | `SP.POP.TOTL` | người | Context/KPI |

### Lưu ý indicator

- `renewable_share` và `renewable_elec` khác mẫu số. Không dùng chung trong một stacked chart.
- `energy_per_capita` (EG.USE.PCAP.KG.OE) đo tổng năng lượng tiêu thụ per capita, không phải riêng điện. Cặp tự nhiên với `renewable_share` (cùng mẫu số final energy). Đơn vị: kg oil equivalent (1 kg OE ≈ 11.63 kWh).
- Nếu cần stacked renewable vs non-renewable, dùng:

```text
renewable_share
non_renewable_share = 100 - renewable_share
```

- `gdp_per_capita` là current USD, không phải PPP và không loại lạm phát.

---

## 5. Derived columns

| Cột | Công thức | Ý nghĩa |
|---|---|---|
| `co2_pc_index_2000` | `co2_per_capita(t) / co2_per_capita(2000) * 100` | CO2/người, base 2000 = 100 |
| `gdp_pc_index_2000` | `gdp_per_capita(t) / gdp_per_capita(2000) * 100` | GDP/người, base 2000 = 100 |
| `co2_total_index_2000` | `co2_total_mt(t) / co2_total_mt(2000) * 100` | CO2 tổng, base 2000 = 100 |
| `co2_share_world` | `co2_total_mt(entity) / co2_total_mt(WLD) * 100` | Tỷ trọng CO2 so với WLD cùng năm |

Quy tắc:

- Nếu base year 2000 thiếu hoặc bằng 0 thì index = NaN.
- `WLD` có `co2_share_world = 100` mỗi năm.
- Tổng `co2_share_world` của 190 `Country` không bằng 100%; hiện khoảng 95-96% vì dataset chỉ giữ 190 country qua lọc coverage.

---

## 6. Filter chuẩn trong Tableau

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

Quy tắc quan trọng:

```text
Không trộn Country và WB Aggregate trong cùng SUM/AVG.
Luôn filter entity_level trước khi phân tích.
```

---

## 7. Missing data tóm tắt

Các NaN indicator được giữ nguyên, không nội suy:

| Cột | Lưu ý |
|---|---|
| `co2_total_mt` | 4 country thiếu toàn bộ chuỗi |
| `co2_per_capita` | Cascade từ `co2_total_mt` |
| `carbon_intensity_gdp` | Missing thấp; là indicator thật trong WDI cho carbon intensity |
| `energy_per_capita` | 16/190 quốc gia thiếu toàn bộ chuỗi (IEA/WB không thu thập). Thay thế `EG.USE.ELEC.KH.PC` vốn có 44/190 quốc gia trắng. WB Aggregate (WLD, HIC, EAS…) đầy đủ 0% missing |
| `income_group` | Thiếu ở một số country theo metadata WDI; không thiếu ở 4 Income Group aggregate |

---

## 8. Dataset validation

Dataset đạt yêu cầu khi:

```text
shape = 4.263 rows x 23 columns
entity_code = 203
Country = 190
World = 1
Income Group = 4
Region = 7
OECD = 1
map_eligible TRUE only for Country
13 WB Aggregate have region
4 Income Group have income_group
```

File hiện tại đã được xuất từ raw WDI theo các tiêu chí trên.
