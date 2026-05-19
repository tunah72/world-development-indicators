# Review `plan.md`, `docs/eda_report.md`, `docs/WDI_CO2_Analysis_columns.md`

**Ngày review:** 19/05/2026  
**Phạm vi kiểm chứng:** `plan.md`, `docs/eda_report.md`, `docs/WDI_CO2_Analysis_columns.md`, `notebooks/WDI_EDA.ipynb`, `data/WDICSV.csv`, `data/WDICountry.csv`, `data/WDISeries.csv`, `data/processed/WDI_Cleaned_Final.csv`, `data/processed/WDI_CO2_Analysis.csv`.

**Kết luận ngắn:** Plan đã được cải thiện đáng kể: Top 10 đã thống nhất, MT3 đã chuyển đúng hướng sang CO2 tổng, MT4 đã tách `renewable_share` khỏi `renewable_elec`, và `Overview` đã ghi filter có chọn lọc. Tuy nhiên hai tài liệu mới còn vài lỗi dữ liệu quan trọng, nhất là metadata `region`/`income_group` của WB Aggregate trong `WDI_CO2_Analysis.csv` thực tế đang là NaN, khác với mô tả trong docs. Nếu không sửa, filter/action Tableau theo Region/Income Group có thể không hoạt động như plan.

---

## 1. Findings ưu tiên

### 1. `WDI_CO2_Analysis.csv`: WB Aggregate không có `region` và `income_group`

**Mức độ:** Cao  
**File liên quan:** `docs/WDI_CO2_Analysis_columns.md`, `plan.md`

Docs hiện ghi `region` có `"Aggregates"`/`"World"` cho WB Aggregate và `income_group` có nhóm thu nhập. Thực tế trong CSV:

- 13 WB Aggregate x 21 năm = 273 dòng có `region = NaN`.
- 13 WB Aggregate x 21 năm = 273 dòng có `income_group = NaN`.
- Toàn file có `income_group` NaN = 315 dòng, gồm 273 WB Aggregate + 42 dòng ISO.

Các WB Aggregate hiện chỉ phân biệt được bằng `country_code`: `WLD`, `HIC`, `UMC`, `LMC`, `LIC`, `EAS`, `ECS`, `LCN`, `MEA`, `NAC`, `SAS`, `SSF`, `OED`.

**Tác động:**  
Line chart theo 7 khu vực và 4 nhóm thu nhập vẫn làm được nếu filter bằng `country_code`. Nhưng action/filter theo field `region` hoặc `income_group` sẽ không áp dụng được cho WB Aggregate vì các field này đang rỗng.

**Cần sửa một trong hai hướng:**

1. Sửa pipeline để gán metadata cho 13 WB Aggregate:
   - `WLD`: `region = "World"`
   - `HIC/UMC/LMC/LIC/OED`: `region = "Aggregates"`
   - `EAS/ECS/LCN/MEA/NAC/SAS/SSF`: `region` tương ứng khu vực
   - `HIC/UMC/LMC/LIC`: `income_group` tương ứng nhóm thu nhập
2. Hoặc giữ CSV hiện tại, nhưng sửa docs/plan để nói rõ mọi chart WB Aggregate phải dùng `country_code`, không dùng `region`/`income_group`.

Khuyến nghị: **sửa pipeline/CSV** để Tableau dễ dùng hơn.

### 2. `docs/eda_report.md` mô tả sai `WDI_Cleaned_Final.csv` có 48 WB Aggregate

**Mức độ:** Cao  
**File liên quan:** `docs/eda_report.md`

Docs ghi `WDI_Cleaned_Final.csv` có 190 ISO Country và 48 WB Aggregate. Thực tế file `data/processed/WDI_Cleaned_Final.csv` chỉ có:

| `country_type` | Dòng | Mã country |
|---|---:|---:|
| ISO Country | 1.313.977 | 190 |

Không có dòng nào là `WB Aggregate`.

**Cần sửa trong `docs/eda_report.md`:**

- Mục 5: `WB Aggregate | 48 mã tổng hợp` -> `0 mã trong file này`.
- Mô tả `country_code`: không nên ghi “ISO alpha-3 hoặc WB aggregate code” cho `WDI_Cleaned_Final.csv`; file này chỉ có ISO Country.
- Mục 7 so sánh hai dataset: `WB Aggregate | 48 mã | 13 mã` -> `0 mã | 13 mã`.

### 3. `docs/WDI_CO2_Analysis_columns.md`: `income_group` không phải 0% thiếu

**Mức độ:** Trung bình-Cao  
**File liên quan:** `docs/WDI_CO2_Analysis_columns.md`

Docs tóm tắt cuối file ghi `income_group` NaN = 0%. Thực tế:

- ISO Country thiếu `income_group`: 42 dòng, tương ứng 2 mã: `ETH` và `VEN`.
- WB Aggregate thiếu `income_group`: 273 dòng, tương ứng 13 mã.
- Tổng toàn file thiếu `income_group`: 315 dòng.

**Cần sửa:** phần `income_group` nên ghi:

```text
ISO Country: 188/190 có income_group; ETH và VEN thiếu.
WB Aggregate: field income_group đang NaN trong CSV hiện tại; dùng country_code HIC/UMC/LMC/LIC để lọc nhóm thu nhập.
```

Nếu sửa pipeline theo finding 1, cập nhật lại số liệu sau khi xuất CSV mới.

### 4. `co2_share_world`: tổng ISO không xấp xỉ 100%

**Mức độ:** Trung bình  
**File liên quan:** `docs/WDI_CO2_Analysis_columns.md`

Docs ghi tổng `co2_share_world` của tất cả ISO Country xấp xỉ 100% mỗi năm. Thực tế trên 190 ISO Country đã lọc:

- Năm 2000: tổng ISO = 95,104%.
- Năm 2020: tổng ISO = 96,197%.
- Min/max theo năm: 95,104% đến 96,197%.

Nguyên nhân hợp lý: `WLD` gồm cả các nước/vùng lãnh thổ không có trong 190 ISO đã giữ lại, hoặc sai khác do coverage/lọc quốc gia.

**Cần sửa wording:** “Tổng ISO xấp xỉ 95-96% trong giai đoạn 2000-2020 do dataset chỉ giữ 190 ISO Country đã qua lọc coverage.”

### 5. `plan.md`: một số label vẫn còn text cũ “Top 15” và “GDP growth vs CO2 growth”

**Mức độ:** Trung bình  
**File liên quan:** `plan.md`

Plan đã thống nhất Top 10 ở MT1, nhưng mục 5.1 vẫn có:

```text
TuanAnh_02_CO2_Top10_Countries    Bar chart — top 15 quốc gia
```

Ngoài ra MT3 đã đổi scatter thành `% thay đổi GDP per capita` vs `% thay đổi CO2 tổng`, nhưng mục 5.1 vẫn ghi:

```text
DucPhuc_02_GDP_CO2_Scatter        Scatter — GDP growth vs CO₂ growth
```

**Cần sửa label cho đồng bộ:**

- `top 15 quốc gia` -> `top 10 quốc gia`
- `GDP growth vs CO2 growth` -> `% change GDP per capita vs % change total CO2, 2000-2020`

### 6. `plan.md`: công thức Tableau cho MT3 cần chống lỗi filter năm và LOD

**Mức độ:** Trung bình  
**File liên quan:** `plan.md`

`co2_total_pct_change` hiện dùng:

```text
SUM(IF [year]=2020 THEN [co2_total_mt] END)
- SUM(IF [year]=2000 THEN [co2_total_mt] END)
```

Công thức này sẽ dễ rỗng nếu worksheet/dashboard đang có filter `Year` chỉ chọn một năm. Ngoài ra scatter X đang ghi dùng `gdp_index_2000`, nhưng `% thay đổi GDP per capita 2000->2020` chính xác là `gdp_index_2000(2020) - 100`, không phải index 2020 nguyên bản.

**Khuyến nghị:** tạo calculated fields cố định theo country và không phụ thuộc filter Year:

```text
gdp_pc_pct_change =
({FIXED [country_code] : SUM(IF [year] = 2020 THEN [gdp_per_capita] END)}
 - {FIXED [country_code] : SUM(IF [year] = 2000 THEN [gdp_per_capita] END)})
/ ABS({FIXED [country_code] : SUM(IF [year] = 2000 THEN [gdp_per_capita] END)}) * 100

co2_total_pct_change =
({FIXED [country_code] : SUM(IF [year] = 2020 THEN [co2_total_mt] END)}
 - {FIXED [country_code] : SUM(IF [year] = 2000 THEN [co2_total_mt] END)})
/ ABS({FIXED [country_code] : SUM(IF [year] = 2000 THEN [co2_total_mt] END)}) * 100
```

Sau đó scatter dùng `gdp_pc_pct_change` ở X và `co2_total_pct_change` ở Y.

### 7. `docs/WDI_CO2_Analysis_columns.md`: vài giá trị tham chiếu CO2 tổng cần cập nhật

**Mức độ:** Thấp-Trung bình  
**File liên quan:** `docs/WDI_CO2_Analysis_columns.md`

Docs ghi:

- WLD 2020 = 36.219 Mt
- HIC 2020 = 13.500 Mt

Thực tế:

- WLD 2020 = 36.209,861637 Mt, nên làm tròn là **36.210 Mt**.
- HIC 2020 = 13.377,0749 Mt, nên làm tròn là **13.377 Mt**.

CHN 2020 = 11.964 Mt và share 33,0% là đúng.

---

## 2. Các phần đã kiểm chứng đúng

### 2.1 Dataset gốc `WDICSV.csv`

Các con số chính trong `docs/eda_report.md` khớp:

| Thuộc tính | Kết quả kiểm chứng |
|---|---:|
| Số dòng | 395.276 |
| Số cột | 70 |
| Cột năm | 1960-2025, 66 cột |
| Country Code | 266 |
| Indicator Code | 1.486 |
| NaN toàn dataset | 65,90% |
| Năm ít NaN nhất | 2015, 42,6% |
| Năm nhiều NaN nhất | 2025, 94,3% |
| Indicator missing < 50% | 354 |
| Indicator missing 50-79% | 580 |
| Indicator missing 80-99% | 552 |
| Indicator missing thấp nhất | `SM.POP.NETM`, 0,376% |

Phân loại country code cũng đúng:

| Loại | Kết quả kiểm chứng |
|---|---:|
| ISO Country | 217 |
| WB Aggregate | 48 |
| Unclassified | 1 (`INX`) |

Topic Environment cũng đúng:

| Topic | Total indicators | Good indicators | Tỷ lệ |
|---|---:|---:|---:|
| Environment | 144 | 65 | 45,1% |

### 2.2 Notebook

`notebooks/WDI_EDA.ipynb` hiện có:

| Thuộc tính | Kết quả |
|---|---:|
| Tổng cell | 58 |
| Markdown cell | 26 |
| Code cell | 32 |
| Code cell đã chạy | 32 |
| Output | 55 |
| Error output | 0 |

Notebook đáp ứng yêu cầu “không xóa output”. Lần review trước đã chạy `nbconvert --execute` thành công ra notebook tạm.

### 2.3 `WDI_CO2_Analysis.csv`

Các con số chính trong plan/docs đúng:

| Thuộc tính | Kết quả kiểm chứng |
|---|---:|
| Shape | 4.263 dòng x 17 cột |
| ISO Country | 190 mã, 3.990 dòng |
| WB Aggregate | 13 mã, 273 dòng |
| Năm | 2000-2020, 21 năm |
| Population NaN ISO | 0 |
| `co2_total_mt` NaN ISO | 84 dòng, 2,11%, 4 quốc gia thiếu toàn bộ |
| `co2_per_capita` NaN ISO | 84 dòng, 2,11%, 4 quốc gia thiếu toàn bộ |
| `renewable_share` NaN ISO | 19 dòng, 0,48% |
| `renewable_elec` NaN ISO | 152 dòng, 3,81%, 20 quốc gia có thiếu |
| `elec_per_capita` NaN ISO | 941 dòng, 23,58%, 46 quốc gia có thiếu |
| `gdp_per_capita` NaN ISO | 24 dòng, 0,60% |
| `gdp_growth` NaN ISO | 40 dòng, 1,00% |
| `co2_index_2000` NaN ISO | 105 dòng, 2,63% |
| `gdp_index_2000` NaN ISO | 32 dòng, 0,80% |
| `co2_share_world` NaN ISO | 84 dòng, 2,11% |

Các outlier/range trong `docs/WDI_CO2_Analysis_columns.md` phần lớn đúng:

| Cột | Kiểm chứng |
|---|---|
| `co2_total_mt` max | CHN 2020 = 11.964,1285 Mt |
| `co2_per_capita` max | PLW 2012 = 202,865 tấn/người |
| `renewable_share` max | COD 2001 = 98,3% |
| `renewable_elec` max | 100%, ví dụ BDI 2000 |
| `elec_per_capita` max | ISL 2015 = 55.085 kWh/người |
| `gdp_per_capita` max | LUX 2014 = 123.679 USD |
| `gdp_growth` max/min | LBY 2012 = +86,83%; MAC 2020 = -54,40% |
| `population` max/min | CHN 2020 = 1,411 tỷ; TUV 2000 = 9.544 |
| `co2_index_2000` max/min | LAO 2018 = 1.619,48; YEM 2017 = 37,01 |
| `gdp_index_2000` max/min | GNQ 2008 = 1.224,39; VEN 2020 = 31,53 |

### 2.4 Hai indicator không có trong raw WDI

Docs/plan ghi đúng:

| Indicator | Có trong `WDICSV.csv`? | Xử lý |
|---|---|---|
| `EN.ATM.CO2E.KT` | Không | Dùng `co2_total_mt` |
| `EN.ATM.CO2E.PP.GD` | Không | Tính `carbon_intensity_approx` |

---

## 3. Review `plan.md`

### Điểm đã sửa tốt

- MT1 đã chuyển Top 15 thành Top 10 ở phần mục tiêu, biểu đồ và timeline.
- MT3 đã bổ sung `co2_total_mt`, `co2_total_index_2000`, `co2_total_pct_change`; hướng này giải quyết lỗi cũ “CO2 tổng vs CO2 per capita”.
- MT4 đã ghi rõ `renewable_share` và `renewable_elec` khác mẫu số; stacked area dùng `renewable_share` + `100 - renewable_share`.
- `Overview` đã sửa filter theo hướng có chọn lọc, không còn áp `Region`/`Income Group` đồng loạt cho WLD line.
- Tài liệu tham khảo đã đổi từ `docs/eda_result.md` sang `docs/eda_report.md`, đúng với file hiện có.
- Phase 7 đã sửa “cấu trúc mục 6” thành “cấu trúc mục 7”.

### Điểm còn cần chỉnh trong plan

1. Sửa dòng ở mục 5.1:

```text
TuanAnh_02_CO2_Top10_Countries    Bar chart — top 15 quốc gia
```

thành:

```text
TuanAnh_02_CO2_Top10_Countries    Bar chart — top 10 quốc gia
```

2. Sửa mô tả MT3 ở mục 5.1:

```text
DucPhuc_02_GDP_CO2_Scatter        Scatter — GDP growth vs CO₂ growth
```

thành:

```text
DucPhuc_02_GDP_CO2_Scatter        Scatter — % change GDP per capita vs % change total CO2, 2000-2020
```

3. Nếu không sửa CSV metadata WB Aggregate, mọi chart/worksheet theo WB Aggregate phải ghi rõ filter bằng `country_code`, không dùng `region`/`income_group`.

4. Action “Click khu vực trên `TuanAnh_03` -> highlight quốc gia thuộc khu vực trên map” chỉ hoạt động thuận lợi nếu Tableau có field chung để nối region aggregate với region ISO. Với CSV hiện tại, WB rows không có `region`, nên cần:

- sửa CSV để gán region cho WB aggregate, hoặc
- tạo parameter/action riêng, hoặc
- bỏ action này và chỉ dùng filter Region trực tiếp trên map.

5. MT2 action “Click Income Group trên Line -> highlight quốc gia trên Map” gặp vấn đề tương tự: line dùng WB aggregate `HIC/UMC/LMC/LIC` nhưng WB rows không có `income_group`. Nếu muốn action này hoạt động, cần field/parameter trung gian.

---

## 4. Review `docs/eda_report.md`

### Đúng

- Thông tin raw dataset đúng: 395.276 dòng, 70 cột, 1960-2025, 266 country codes, 1.486 indicators.
- Tỷ lệ NaN tổng thể và theo năm đúng.
- Phân loại 217 ISO, 48 WB Aggregate, 1 INX đúng.
- Indicator quality theo ngưỡng missing < 50% đúng: 354 good indicators.
- Environment có 144 indicators, 65 good indicators, tỷ lệ 45,1% đúng.
- `WDI_CO2_Analysis.csv` shape, cột, missing rate theo ISO, 13 WB Aggregate đúng.
- Phần lưu ý MT3 và MT4 ở mục 6.5 đúng hướng.

### Cần sửa

1. Mục 5 ghi `WDI_Cleaned_Final.csv` có 48 WB Aggregate là sai. Thực tế chỉ có 190 ISO Country.

2. Mô tả cột `country_code`/`country_type` trong `WDI_Cleaned_Final.csv` nên sửa để phản ánh file hiện tại:

```text
country_type hiện chỉ có "ISO Country" trong file output.
```

3. Mục 7 so sánh dataset cần sửa `WB Aggregate` của `WDI_Cleaned_Final.csv` từ 48 mã thành 0 mã.

4. Mục 3.5 “Khối lượng dữ liệu hợp lệ theo thập kỷ” cần ghi rõ tập tính toán. Các số trong docs không khớp nếu tính trên toàn bộ raw dataset. Nếu đây là số sau một bước lọc country/coverage, cần ghi rõ “sau lọc country coverage” hoặc xuất lại số từ notebook.

---

## 5. Review `docs/WDI_CO2_Analysis_columns.md`

### Đúng

- Shape 4.263 x 17 đúng.
- Danh sách 17 cột đúng.
- 13 WB Aggregate codes đúng.
- Row count `ISO Country = 3.990`, `WB Aggregate = 273` đúng.
- Region counts cho 190 ISO đúng: 48 SSF, 48 ECS, 33 LCN, 30 EAS, 23 MEA, 6 SAS, 2 NAC.
- Income counts cho ISO có group đúng: 61 HIC, 53 UMC, 50 LMC, 24 LIC, nhưng còn thiếu 2 ISO không được ghi.
- Missing rate các indicator đúng ở mức làm tròn.
- Mô tả khác biệt `renewable_share` và `renewable_elec` đúng và quan trọng.
- Cảnh báo không dùng `renewable_share` chung mẫu số với `renewable_elec` đúng.

### Cần sửa

1. Phần `region` nói WB Aggregate được gắn `"Aggregates"`/`"World"` là sai với CSV hiện tại. WB Aggregate `region` đang NaN.

2. Phần `income_group` nói field chỉ có 4 giá trị là thiếu. Thực tế:

```text
ISO Country: 188/190 có 4 nhóm, ETH và VEN thiếu.
WB Aggregate: 13/13 đang NaN trong field income_group.
```

3. Tóm tắt cuối file ghi `region` và `income_group` NaN = 0% là sai:

- `region` NaN toàn file = 273 dòng WB Aggregate; ISO = 0.
- `income_group` NaN toàn file = 315 dòng; ISO = 42, WB = 273.

4. `co2_share_world` không nên ghi “Tổng ISO xấp xỉ 100% mỗi năm”. Với 190 ISO đã lọc, tổng là khoảng 95-96%.

5. Giá trị WLD/HIC CO2 tổng 2020 nên cập nhật:

```text
WLD 2020 = 36.210 Mt
HIC 2020 = 13.377 Mt
```

6. `elec_per_capita` wording “46 quốc gia còn lại không có giá trị toàn bộ giai đoạn” chưa chính xác tuyệt đối. Thực tế:

- 46 quốc gia có thiếu ít nhất một năm.
- 44 quốc gia thiếu toàn bộ 21 năm.
- 144/190 đủ chuỗi 21 năm.
- 146/190 có ít nhất một giá trị.

Nên dùng wording này để tránh sai.

---

## 6. Kết luận và việc nên làm tiếp

### Nên sửa ngay trước khi dựng Tableau

1. Quyết định xử lý metadata WB Aggregate trong `WDI_CO2_Analysis.csv`: sửa pipeline để gán `region`/`income_group`, hoặc sửa toàn bộ docs/plan để dùng `country_code` cho WB charts.
2. Sửa `docs/eda_report.md` về `WDI_Cleaned_Final.csv`: không có WB Aggregate.
3. Sửa `docs/WDI_CO2_Analysis_columns.md` về NaN của `region`/`income_group`.
4. Sửa 2 label cũ trong `plan.md`: `top 15` và `GDP growth vs CO2 growth`.
5. Sửa công thức MT3 trong plan để có `gdp_pc_pct_change` riêng và dùng LOD `{FIXED [country_code] : ...}` cho các thay đổi 2000-2020.

### Trạng thái chung

| Hạng mục | Trạng thái |
|---|---|
| EDA/notebook | Đạt |
| Dataset processed | Đạt, nhưng metadata WB Aggregate nên được cải thiện |
| `plan.md` | Khá tốt, còn vài label/công thức/action cần sửa |
| `docs/eda_report.md` | Hữu ích, nhưng có lỗi về `WDI_Cleaned_Final.csv` |
| `docs/WDI_CO2_Analysis_columns.md` | Hữu ích, nhưng có lỗi metadata `region`/`income_group` và `co2_share_world` |
| Tableau `.twbx`/PDF/video | Chưa có artifact trong repo để review |

**Nhận định cuối:** Nền dữ liệu và hướng phân tích đã đủ mạnh để triển khai. Rủi ro lớn nhất hiện không nằm ở EDA mà nằm ở việc docs/plan mô tả metadata WB Aggregate khác với CSV thực tế; cần xử lý điểm này trước khi nhóm dựng dashboard để tránh filter/action bị rỗng hoặc sai logic.
