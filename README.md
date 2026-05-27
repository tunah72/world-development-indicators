# Trực quan hoá dữ liệu Chỉ số Phát triển Thế giới (WDI) bằng Tableau

Dự án phân tích và trực quan hoá các chỉ số Phát triển Thế giới (World Development Indicators - WDI) từ Ngân hàng Thế giới (World Bank) giai đoạn 2000–2020, tập trung vào mối quan hệ giữa phát thải khí nhà kính (CO₂), sử dụng năng lượng và phát triển kinh tế toàn cầu.

Đây là Đồ án 2 thuộc môn học **CSC10108 - Trực quan hoá dữ liệu**.

---

## 👥 Thành viên nhóm & Phân công nhiệm vụ

| Thành viên | Vai trò | Mục tiêu nghiên cứu cá nhân |
|:---|:---|:---|
| **Tuấn Anh** | Leader | **MT1:** Phân tích xu hướng & phân bổ phát thải CO₂ tổng thể toàn cầu và theo khu vực địa lý. |
| **Xuân Trí** | Thành viên | **MT2:** Đánh giá phát thải CO₂ per capita theo các nhóm thu nhập và mối tương quan với GDP. |
| **Đức Phúc** | Thành viên | **MT3:** Phân tích Cường độ Carbon (Carbon Intensity) và tương quan với tăng trưởng kinh tế. |
| **Trung Kiên** | Thành viên | **MT4:** Nghiên cứu chuyển dịch cơ cấu năng lượng tái tạo (Renewable Energy) giữa các quốc gia/khu vực. |

---

## 📂 Cấu trúc thư mục dự án

```text
world-development-indicators/
├── data/
│   ├── raw/                  # Thư mục chứa dữ liệu thô (được ignore trên Git để tránh nặng repo)
│   ├── processed/            # Thư mục chứa dữ liệu đã qua tiền xử lý
│   │   ├── WDI_CO2_Analysis.csv
│   │   └── WDI_CO2_Energy_Economy_2000_2020.csv  # Dataset chính sử dụng cho Tableau Dashboard
│   ├── WDICountry.csv        # Metadata thông tin quốc gia
│   └── WDISeries.csv         # Metadata thông tin các chỉ số (indicators)
├── notebooks/
│   └── WDI_EDA.ipynb         # Jupyter Notebook thực hiện Pipeline tiền xử lý và EDA 9 bước
├── figures/                  # 12 biểu đồ trích xuất từ quá trình EDA
├── docs/                     # Tài liệu thiết kế, yêu cầu đồ án và mô tả trường dữ liệu
├── plan.md                   # Kế hoạch chi tiết đồ án của nhóm
├── plan_review.md            # Đánh giá và chỉnh sửa kế hoạch đồ án
├── refact_dataset.md         # Quy trình thiết kế lại dataset và xử lý dữ liệu
├── requirements.txt          # Các thư viện Python cần thiết cho dự án
└── README.md                 # Tài liệu giới thiệu dự án (bản này)
```

---

## 🛠️ Hướng dẫn cài đặt & Chạy Notebook EDA

Để chạy lại quá trình tiền xử lý và phân tích khám phá dữ liệu (EDA), vui lòng thực hiện các bước sau:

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

> 💡 **Lưu ý:** Trước khi chạy toàn bộ notebook, hãy đảm bảo bạn đã tải bộ dữ liệu thô WDI và đặt vào đúng thư mục `data/` như hướng dẫn trong file `plan.md`. Các tệp dữ liệu thô có dung lượng lớn (>100MB) đã được tự động bỏ qua (`.gitignore`) để tránh làm nặng repository Git.

---

## 📊 Dataset Tableau Dashboard (`WDI_CO2_Energy_Economy_2000_2020.csv`)

Tệp dữ liệu tinh gọn phục vụ trực tiếp cho Tableau Dashboard bao gồm 4,263 dòng × 22 cột với các nhóm chỉ số chính:
- **Metadata:** Quốc gia, mã khu vực, phân loại thu nhập (HIC, UMC, LMC, LIC), năm,...
- **Chỉ số Phát thải:** Tổng lượng phát thải CO₂ (`co2_total_mt`), phát thải bình quân đầu người (`co2_per_capita`),...
- **Chỉ số Năng lượng:** Tỷ lệ năng lượng tái tạo (`renewable_share`), lượng tiêu thụ điện bình quân (`elec_per_capita`),...
- **Chỉ số Kinh tế & Dân số:** GDP per capita (`gdp_per_capita`), tốc độ tăng trưởng GDP (`gdp_growth`), tổng dân số (`population`),...

---

## 🎯 Quy ước chung khi Cộng tác
- **Không commit tệp dữ liệu lớn:** Tuyệt đối không commit các file CSV gốc hoặc zip của WDI (>50MB). Chúng đã được cấu hình trong `.gitignore`.
- **Nhất quán mã màu Tableau:** Sử dụng đúng mã màu theo quy ước nhóm tại `plan.md` cho các nhóm thu nhập (Income Groups) trên Tableau.
- **Mã nguồn sạch:** Thực hiện *Restart Kernel & Run All* trước khi commit Jupyter Notebook để tránh lưu các lỗi runtime tạm thời.
- **Quy trình làm việc nhóm với Tableau:** Đọc hướng dẫn cộng tác, chia sẻ file Tableau và tránh xung đột Git (Merge Conflict) tại [tableau_git_workflow.md](file:///d:/monhoc_D/Data%20Visualization/world-development-indicators/docs/tableau_git_workflow.md).

