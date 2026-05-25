# Báo cáo Phân tích Mục tiêu Nghiên cứu Cá nhân (MT4)

**Họ và tên:** Nguyễn Trần Trung Kiên  
**Mục tiêu nghiên cứu (MT4):** Nghiên cứu chuyển dịch cơ cấu năng lượng tái tạo (Renewable Energy) giữa các quốc gia và khu vực giai đoạn 2000–2020.

---

## 1. Phát biểu Mục tiêu & Câu hỏi Nghiên cứu
Mục tiêu này hướng tới phân tích xu hướng dịch chuyển từ năng lượng truyền thống (hóa thạch) sang năng lượng tái tạo sạch trên quy mô toàn cầu, đồng thời đánh giá mối quan hệ giữa mức độ phát triển kinh tế (GDP), lượng tiêu thụ năng lượng tổng thể và tốc độ chuyển dịch này.

### ❓ 3 Câu hỏi nghiên cứu cụ thể:
1.  Tỷ lệ tiêu thụ năng lượng tái tạo (`renewable_share`) tăng hay giảm bao nhiêu điểm phần trăm ở mỗi Nhóm thu nhập (Income Group) từ năm 2000 đến 2020?
2.  Mức độ tiêu thụ năng lượng bình quân đầu người (`energy_per_capita`) tăng lên có đi kèm với sự gia tăng tỷ trọng năng lượng tái tạo hay không?
3.  Khu vực địa lý nào có tốc độ chuyển dịch (tăng trưởng tỷ lệ năng lượng tái tạo) nhanh nhất và chậm nhất?

---

## 2. Giải thích các Chỉ số (Indicators) sử dụng

Dữ liệu được khai thác từ bộ dữ liệu World Development Indicators (WDI) giai đoạn 2000–2020 với các chỉ số chính:

| Tên chỉ số trong báo cáo | Mã chỉ số WDI | Đơn vị tính | Mô tả ý nghĩa | Tỷ lệ khuyết (NaN) trên nhóm Country |
| :--- | :--- | :--- | :--- | :---: |
| **Tỷ lệ Năng lượng Tái tạo** (`renewable_share`) | `EG.FEC.RNEW.ZS` | % | Tỷ lệ tiêu thụ năng lượng tái tạo trong tổng năng lượng tiêu thụ cuối cùng. | 0.5% |
| **Tiêu thụ Năng lượng per capita** (`energy_per_capita`) | `EG.USE.PCAP.KG.OE` | kg dầu quy đổi/người | Tổng năng lượng tiêu thụ bình quân đầu người (1 kg dầu tương đương khoảng 11.63 kWh). | 20.8% (Khuyết hoàn toàn ở 16 quốc gia) |
| **Phát thải $CO_2$ per capita** (`co2_per_capita`) | `EN.GHG.CO2.PC.CE.AR5` | tấn $CO_2eq$/người | Lượng phát thải khí nhà kính bình quân đầu người. | 2.1% |
| **GDP per capita** (`gdp_per_capita`) | `NY.GDP.PCAP.CD` | Current USD | GDP bình quân đầu người đo bằng USD hiện hành. | 0.6% |

---

## 3. Trực quan hoá & Nhận xét dữ liệu

*(Bạn hãy chụp ảnh màn hình các biểu đồ tương ứng từ file Tableau và chèn vào các mục bên dưới)*

### 📊 3.1. Biểu đồ 01: Tỷ lệ Năng lượng Tái tạo theo Nhóm Thu nhập (2000 - 2020)
*   **Loại biểu đồ:** Line Chart (Biểu đồ đường).
*   **Hình ảnh:** `[Chèn ảnh chụp màn hình sheet TrungKien_01_Renewable_Trend]`
*   **Nhận xét 3 cấp:**
    1.  **Xu hướng tổng thể:** Tỷ lệ năng lượng tái tạo có sự phân tầng rõ rệt và trái ngược giữa các nhóm thu nhập. Nhóm thu nhập thấp (Low income) luôn giữ tỷ trọng cao nhất nhưng có xu hướng biến động nhẹ, trong khi nhóm thu nhập cao (High income) tuy có tỷ trọng thấp nhất nhưng tăng trưởng ổn định qua các năm.
    2.  **Phân bổ:** 
        *   Nhóm **Low income** duy trì tỷ lệ rất cao, dao động từ **61.9% (năm 2000)** giảm nhẹ xuống **58.6% (năm 2008)** rồi tăng lại lên **69.2% (năm 2020)**. 
        *   Nhóm **Lower middle income** có xu hướng giảm liên tục từ **51.5% (năm 2000)** xuống **41.7% (năm 2020)**.
        *   Nhóm **Upper middle income** cũng ghi nhận xu hướng giảm từ **24.9% (năm 2000)** xuống mức đáy **14.3% (năm 2013)** trước khi phục hồi nhẹ lên **16.6% (năm 2020)**.
        *   Nhóm **High income** tăng trưởng bền vững qua từng năm, tăng từ **6.9% (năm 2000)** lên **12.9% (năm 2020)** (tăng gần gấp đôi).
    3.  **Điểm đặc biệt:** Nhóm thu nhập thấp (Low income) có tỷ lệ tái tạo cao bất thường (>60%) không phải do họ sử dụng công nghệ sạch hiện đại, mà do phần lớn người dân ở các nước nghèo vẫn phụ thuộc vào năng lượng sinh học truyền thống (như củi đốt, than củi thô sơ). Ngược lại, nhóm thu nhập cao (High income) đang chuyển dịch sang năng lượng tái tạo hiện đại (gió, mặt trời) một cách bài bản và liên tục.

---

### 📊 3.2. Biểu đồ 02: Cơ cấu Năng lượng Tái tạo vs Không Tái tạo theo Khu vực (2000 - 2020)
*   **Loại biểu đồ:** Stacked Area Chart % (Biểu đồ miền chồng 100%).
*   **Hình ảnh:** `[Chèn ảnh chụp màn hình sheet TrungKien_02_Energy_StackedArea]`
*   **Nhận xét 3 cấp:**
    1.  **Xu hướng tổng thể:** Cơ cấu năng lượng toàn cầu vẫn đang bị thống trị bởi năng lượng không tái tạo (năng lượng hóa thạch). Tỷ lệ chuyển dịch sang năng lượng sạch diễn ra với tốc độ rất chậm ở hầu hết các khu vực, ngoại trừ một số điểm sáng cụ thể.
    2.  **Phân bổ:**
        *   Khu vực **Sub-Saharan Africa** có tỷ lệ năng lượng tái tạo cao vượt trội (luôn giữ mức trên **60-70%** trong suốt giai đoạn).
        *   Khu vực **Latin America & Caribbean** duy trì tỷ lệ năng lượng tái tạo tương đối ổn định và khá cao ở mức quanh **25% đến 28%** nhờ nguồn thủy điện dồi dào.
        *   Khu vực **North America** và **Europe & Central Asia** có tỷ trọng năng lượng sạch ban đầu rất thấp (dưới **10%** năm 2000) nhưng đang có xu hướng cải thiện liên tục lên mức **12-18%** vào năm 2020.
    3.  **Điểm đặc biệt:** Khu vực **Middle East & North Africa** (Trung Đông và Bắc Phi) là vùng có tỷ trọng năng lượng tái tạo thấp nhất thế giới (luôn ở mức dưới **2%** suốt 20 năm) do đây là rốn dầu mỏ của thế giới, nguồn năng lượng hóa thạch cực kỳ rẻ khiến việc dịch chuyển sang năng lượng sạch hầu như không đáng kể.

---

### 📊 3.3. Biểu đồ 03: Mối Tương quan giữa Tiêu thụ Năng lượng bình quân đầu người và Tỷ lệ Năng lượng Tái tạo (năm 2015)
*   **Loại biểu đồ:** Scatter Plot (Biểu đồ phân tán).
*   **Hình ảnh:** `[Chèn ảnh chụp màn hình sheet TrungKien_03_ElecPC_Renewable_SC]`
*   **Nhận xét 3 cấp:**
    1.  **Xu hướng tổng thể:** Tồn tại một mối tương quan nghịch (ngược chiều) rõ rệt giữa lượng tiêu thụ năng lượng bình quân đầu người và tỷ trọng năng lượng tái tạo. Các quốc gia tiêu thụ nhiều năng lượng trên mỗi đầu người thường phụ thuộc chủ yếu vào năng lượng hóa thạch.
    2.  **Phân bổ:**
        *   **Góc trên bên trái** (Tiêu thụ năng lượng thấp, Tỷ lệ tái tạo cao): Tập trung chủ yếu các quốc gia thu nhập thấp (màu đỏ - các nước châu Phi). Lượng tiêu thụ năng lượng của họ chỉ dưới **500 kg dầu quy đổi/người** nhưng tỷ lệ tái tạo đạt trên **70%**.
        *   **Góc dưới bên phải** (Tiêu thụ năng lượng cao, Tỷ lệ tái tạo thấp): Tập trung toàn bộ các quốc gia thu nhập cao (màu xanh đậm - các nước Bắc Âu, Bắc Mỹ, các nước xuất khẩu dầu). Mức tiêu thụ năng lượng lên tới **4,000 - 8,000 kg dầu quy đổi/người** nhưng tỷ lệ tái tạo chỉ dưới **15%**.
    3.  **Điểm đặc biệt (Outliers):** 
        *   **Iceland** là outlier cực kỳ đặc biệt: Tiêu thụ năng lượng khổng lồ vượt trội (lên tới hơn **16,000 kg dầu quy đổi/người** - cao nhất thế giới) nhưng vẫn duy trì tỷ trọng năng lượng tái tạo cực cao (gần **80%**). Điều này đạt được nhờ nguồn địa nhiệt và thủy điện tự nhiên vô cùng phong phú của đảo quốc này.

---

### 📊 3.4. Biểu đồ 04: Top 10 và Bottom 10 Quốc gia về Thay đổi Tỷ lệ Năng lượng Tái tạo (2020 vs 2000)
*   **Loại biểu đồ:** Ranked Bar Chart (Biểu đồ cột xếp hạng ngang).
*   **Hình ảnh:** `[Chèn ảnh chụp màn hình sheet TrungKien_04_RenewableChange_Bar]`
*   **Nhận xét 3 cấp:**
    1.  **Xu hướng tổng thể:** Mức độ thay đổi tỷ lệ năng lượng tái tạo giữa các quốc gia có sự phân hóa cực kỳ sâu sắc, với những nước bứt phá tăng gần 30% và những nước sụt giảm nghiêm trọng đến gần 40%.
    2.  **Phân bổ:**
        *   **Top 10 tăng mạnh nhất (màu xanh lá):** Dẫn đầu là **Denmark** (Đan Mạch, tăng **+28.7%**), theo sau là **Uruguay** (tăng **+22.9%**), **Iceland** (tăng **+22.4%**), và **Estonia** (tăng **+20.8%**). Nhóm này chủ yếu là các quốc gia phát triển ở châu Âu đã chủ động thực hiện chính sách chuyển dịch năng lượng rất mạnh mẽ.
        *   **Bottom 10 giảm nhiều nhất (màu đỏ):** Nước sụt giảm nghiêm trọng nhất là **Equatorial Guinea** (giảm **-39.4%**), theo sau là **Viet Nam** (giảm **-37.1%**), **Bangladesh** (giảm **-33.1%**), và **Lao PDR** (giảm **-29.7%**).
    3.  **Điểm đặc biệt:** Việt Nam nằm trong nhóm giảm tỷ trọng năng lượng tái tạo nhiều nhất thế giới (giảm 37.1%). Lý do là trong giai đoạn 2000-2020, Việt Nam trải qua quá trình công nghiệp hóa và đô thị hóa thần tốc, nhu cầu điện sản xuất tăng vọt vượt quá khả năng cung cấp của thủy điện, buộc quốc gia phải xây dựng lượng lớn các nhà máy nhiệt điện than và khí. Do đó, dù tổng sản lượng năng lượng tái tạo có tăng, nhưng tỷ trọng (%) của nó lại sụt giảm mạnh so với tốc độ tăng của năng lượng hóa thạch.

---

### 📊 3.5. Biểu đồ 05: Chuyển dịch Năng lượng Tái tạo vs Phát thải CO2 và GDP bình quân đầu người (2015)
*   **Loại biểu đồ:** 3D Bubble Chart (Biểu đồ bong bóng 3 chiều).
*   **Hình ảnh:** `[Chèn ảnh chụp màn hình sheet TrungKien_05_Bubble_RE_CO2_GDP]`
*   **Nhận xét 3 cấp:**
    1.  **Xu hướng tổng thể:** Thể hiện rõ mối quan hệ ba chiều: Những nước có thu nhập cao (GDP per capita lớn - bóng to) thường phát thải lượng CO2 khổng lồ (vị trí trục Y cao) và có tỷ lệ năng lượng sạch rất hạn chế (lệch về trái trục X).
    2.  **Phân bổ:**
        *   Các bóng to màu xanh đậm (High income) tập trung dày đặc ở góc dưới bên trái (Y từ **5 - 15 tấn CO2/người**, X từ **0 - 20% Renewable**).
        *   Các bóng nhỏ màu đỏ và cam (Low & Lower middle income) rải rác ở phía dưới cùng, trải dài sang bên phải (Y sát **0**, X đạt từ **50% - 98%**).
    3.  **Điểm đặc biệt:** Một số quốc gia vùng Vịnh xuất khẩu dầu mỏ (như Qatar hoặc UAE) có bóng rất to ở trên cùng (phát thải CO2 cực đoan lên tới **45 - 67 tấn/người**) nhưng tỷ lệ năng lượng tái tạo tiệm cận mức **0%**, thể hiện sự phụ thuộc hoàn toàn vào dầu mỏ và khí đốt.

---

## 📝 4. Trả lời các Câu hỏi Nghiên cứu

### 📌 Câu hỏi 1: Tỷ lệ tiêu thụ năng lượng tái tạo (`renewable_share`) tăng hay giảm bao nhiêu điểm phần trăm ở mỗi Nhóm thu nhập (Income Group) từ năm 2000 đến 2020?
*   **Trả lời:** 
    *   **High income:** Tăng **+6.0%** (từ 6.9% lên 12.9%). Đây là nhóm duy nhất chuyển dịch tích cực nhờ hạ tầng và tài chính phát triển công nghệ sạch.
    *   **Low income:** Tăng **+7.3%** (từ 61.9% lên 69.2%). Tăng do gia tăng sử dụng năng lượng sinh khối thô sơ truyền thống ở các nước nghèo.
    *   **Lower middle income:** Giảm **-9.8%** (từ 51.5% xuống 41.7%).
    *   **Upper middle income:** Giảm **-8.3%** (từ 24.9% xuống 16.6%).
    *   *Nhận xét:* Hai nhóm thu nhập trung bình (Lower & Upper middle) bị sụt giảm mạnh nhất do áp lực tăng trưởng kinh tế nhanh chóng, buộc phải ưu tiên các nguồn năng lượng hóa thạch giá rẻ và ổn định (than, khí) để phục vụ sản xuất công nghiệp.

### 📌 Câu hỏi 2: Mức độ tiêu thụ năng lượng bình quân đầu người (`energy_per_capita`) tăng lên có đi kèm với sự gia tăng tỷ trọng năng lượng tái tạo hay không?
*   **Trả lời:** **Không.** Dữ liệu phân tán trên Scatter plot chỉ ra điều ngược lại. Ngoại trừ các trường hợp địa hình đặc biệt như Iceland, hầu hết các quốc gia có mức tiêu thụ năng lượng lớn (>3,000 kg dầu/người) đều có tỷ lệ năng lượng tái tạo rất thấp (<15%). Lý do là khi nhu cầu năng lượng của một quốc gia vượt qua một ngưỡng nhất định để phục vụ các ngành công nghiệp nặng và giao thông vận tải lớn, các nguồn năng lượng tái tạo hiện tại (gió, mặt trời) chưa đủ quy mô và độ ổn định để đáp ứng, buộc họ phải duy trì lượng lớn năng lượng hóa thạch.

### 📌 Câu hỏi 3: Khu vực địa lý nào có tốc độ chuyển dịch (tăng trưởng tỷ lệ năng lượng tái tạo) nhanh nhất và chậm nhất?
*   **Trả lời:**
    *   **Tốc độ chuyển dịch nhanh nhất:** Khu vực **Europe & Central Asia** và **North America**. Dù xuất phát điểm thấp (~7-9% năm 2000), hai khu vực này đã chuyển dịch ổn định và bền vững, tăng lần lượt lên **18.2%** và **12.4%** vào năm 2020.
    *   **Tốc độ chuyển dịch chậm nhất/Trì trệ nhất:** Khu vực **Middle East & North Africa** (luôn giữ tỷ lệ cực thấp dưới **2%** suốt 20 năm) và khu vực **South Asia** (sụt giảm mạnh tỷ lệ năng lượng tái tạo do tăng tốc phát triển nhiệt điện than).
