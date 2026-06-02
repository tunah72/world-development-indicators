# Trực quan hoá dữ liệu Chỉ số Phát triển Thế giới (WDI) bằng Tableau

Dự án phân tích và trực quan hoá các chỉ số Phát triển Thế giới (World Development Indicators - WDI) từ Ngân hàng Thế giới (World Bank) giai đoạn 2000–2020, tập trung vào mối quan hệ giữa phát thải khí nhà kính (CO₂), sử dụng năng lượng và phát triển kinh tế toàn cầu.

Đây là Đồ án 2 thuộc môn học **CSC10108 - Trực quan hoá dữ liệu**.

## 🔗 Liên kết & Tài nguyên

- **Video Demo:** [Google Drive](https://drive.google.com/drive/folders/1y6I8LarorTPOAjccBVfmc9r7WtJKev99?usp=sharing)
- **Source Code:** [Github](https://github.com/tunah72/world-development-indicators)
- **Dataset (Raw):** [World Bank WDI](https://databank.worldbank.org/data/download/WDI_CSV.zip)

---

## 📂 Cấu trúc thư mục dự án

```text
world-development-indicators/
├── data/
│   ├── raw/                  # Dữ liệu thô tải từ World Bank (được ignore trên Git)
│   ├── processed/            # Dữ liệu đã qua tiền xử lý
│   │   └── WDI_CO2_Energy_Economy_2000_2020.csv  # Dataset chính dùng cho Tableau (4.263 dòng × 23 cột)
│   ├── WDICountry.csv        # Metadata thông tin quốc gia
│   └── WDISeries.csv         # Metadata thông tin các chỉ số (indicators)
├── notebooks/
│   └── WDI_EDA.ipynb         # Jupyter Notebook thực hiện tiền xử lý và EDA
├── latex_report/             # Mã nguồn LaTeX và hình ảnh cho Báo cáo PDF
├── WDI_Dashboard_TuanAnh_refactored.twbx # Tableau Packaged Workbook chính của nhóm
├── plan.md                   # Kế hoạch thực hiện đồ án
├── requirements.txt          # Các thư viện Python cần thiết cho dự án
└── README.md                 # Tài liệu giới thiệu dự án (bản này)
```

---

## 🛠️ Hướng dẫn cài đặt & Chạy Notebook EDA

Toàn bộ quy trình khám phá và tiền xử lý dữ liệu được thực hiện bằng Python trong notebook `notebooks/WDI_EDA.ipynb`.

### 1. Tạo môi trường ảo & Cài đặt thư viện
Mở Terminal tại thư mục gốc của dự án và chạy các lệnh:

```bash
# Tạo môi trường ảo Python
python -m venv .venv

# Kích hoạt môi trường ảo (macOS / Linux)
source .venv/bin/activate

# Kích hoạt môi trường ảo (Windows - nếu dùng cmd)
# .venv\Scripts\activate

# Cập nhật pip và cài đặt dependencies
pip install --upgrade pip
pip install -r requirements.txt
```

### 2. Chạy Jupyter Notebook
Khởi động Jupyter Lab hoặc Jupyter Notebook để mở file `notebooks/WDI_EDA.ipynb`:

```bash
jupyter lab
# hoặc
jupyter notebook
```

---

## 📊 Dataset Tableau Dashboard (`WDI_CO2_Energy_Economy_2000_2020.csv`)

Tệp dữ liệu tinh gọn phục vụ trực tiếp cho Tableau Dashboard bao gồm 4,263 dòng × 23 cột với các nhóm chỉ số chính:
- **Metadata (10 cột):** Mã/tên quốc gia, cấp dữ liệu (`entity_level`), phân loại thu nhập, khu vực, cờ hỗ trợ bản đồ, v.v.
- **Chỉ số Phát thải:** Tổng lượng phát thải CO₂ (`co2_total_mt`), phát thải bình quân đầu người (`co2_per_capita`), cường độ carbon (`carbon_intensity_gdp`).
- **Chỉ số Năng lượng:** Tỷ lệ năng lượng tái tạo (`renewable_share`, `renewable_elec`), lượng tiêu thụ năng lượng bình quân (`energy_per_capita`).
- **Chỉ số Kinh tế & Dân số:** GDP per capita (`gdp_per_capita`), tốc độ tăng trưởng GDP (`gdp_growth`), tổng dân số (`population`).
- **Chỉ số phái sinh (4 cột):** Các chỉ số tính theo mốc gốc năm 2000 để đánh giá sự tăng trưởng/thay đổi.

---
