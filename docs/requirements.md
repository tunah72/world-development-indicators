# Đồ án 02: Khai thác và trực quan hóa dữ liệu bằng Tableau (Môn Trực quan hóa dữ liệu)

## Giới thiệu Dataset (World Development Indicators - WDI)
**World Development Indicators (WDI)** là một nguồn dữ liệu do Ngân hàng Thế giới (World Bank) cung cấp, tập trung vào các chỉ số phát triển toàn cầu. Đây là kho dữ liệu toàn diện với **hơn 1.600 chỉ số** về kinh tế, xã hội và môi trường, bao gồm thông tin từ **hơn 200 quốc gia** trên toàn cầu, trải dài qua nhiều năm.

Thông qua việc khai thác và phân tích dữ liệu này, đồ án hướng đến mục tiêu trình bày các xu hướng phát triển, khám phá mối quan hệ giữa các chỉ số, và làm rõ các vấn đề nổi bật như phát triển kinh tế, biến đổi khí hậu, giáo dục, sức khỏe và môi trường.

## 1. Nội dung (Nhiệm vụ đồ án)
* **Phân tích cơ bản về dữ liệu:** Giới thiệu tổng quan dataset, mô tả cấu trúc, số lượng bản ghi/trường dữ liệu. Thực hiện phân tích thống kê cơ bản và tiền xử lý dữ liệu (xử lý thiếu, chuẩn hóa, lọc...) nếu cần.
* **Xác định mục tiêu và lựa chọn trường dữ liệu:** Xác định mục tiêu phân tích, chọn trường dữ liệu liên quan. Giải thích ý nghĩa của các chỉ số (metrics) và lý do lựa chọn. Xem xét mối quan hệ giữa các trường dữ liệu. Số mục tiêu phân tích phải bằng số lượng thành viên trong nhóm.
* **Lựa chọn biểu đồ thích hợp và giải thích:** Chọn biểu đồ phù hợp với tính chất dữ liệu (categorical, numerical, time-series...). Giải thích lý do lựa chọn, đảm bảo biểu diễn chính xác, dễ hiểu, tránh gây hiểu nhầm. Sử dụng đa dạng biểu đồ và cần bao phủ các loại biểu đồ đã học.
* **Phân tích và rút ra kết luận:** Phân tích kết quả từ biểu đồ, trình bày nhận xét, xu hướng và đưa ra các kết luận dựa trên phân tích.

## 2. Yêu cầu
* **Tiền xử lý dữ liệu:** Sử dụng Python (NumPy, pandas...). Toàn bộ code tổ chức trong một file Jupyter Notebook (`.ipynb`). Nếu dùng thư viện Python khác ngoài các thư viện phổ biến cho tiền xử lý, cần giải thích rõ lý do.
* **Trực quan hóa và Dashboard:** Thực hiện bằng Tableau (Desktop hoặc Public). **Không sử dụng** công cụ khác (Power BI, Looker Studio, Python matplotlib/seaborn/plotly...) để minh họa kết quả cuối cùng. Mọi biểu đồ trong báo cáo phải xuất trực tiếp từ Tableau.
* **Tổ chức file Tableau:** Toàn bộ phân tích trực quan tổ chức trong **một file Tableau Packaged Workbook (`.twbx`)** đã đóng gói kèm dữ liệu. File này cần bao gồm dữ liệu đã connect, các worksheet, dashboard có biểu đồ, chú thích, tiêu đề rõ ràng, filter, và dashboard actions (filter/highlight) giữa các biểu đồ.
* **Báo cáo PDF:** Gồm mô tả bài toán, giải thích dữ liệu, nhận xét; mô tả quy trình tiền xử lý bằng Python; ảnh chụp biểu đồ/dashboard từ Tableau kèm giải thích tương ứng. Xuất báo cáo Tableau ra file PDF hiển thị đầy đủ trang/biểu đồ, khớp với file `.twbx`.
* **Dữ liệu:** Chỉ sử dụng dữ liệu được cung cấp bởi **World Development Indicators (WDI)**.

## 3. Tiêu chí đánh giá (Tổng 100%)
* **Xác định bài toán & mục tiêu phân tích của từng thành viên:** 20%
* **Tiền xử lý dữ liệu (quy mô, cấu trúc, chất lượng):** 20%
* **Trình bày báo cáo (bố cục, hình thức, tính khoa học):** 20%
* **Trực quan hóa, phân tích dữ liệu và Interactive Dashboard (40%):**
    * *Lựa chọn biểu đồ phù hợp:* 10%
    * *Trình bày biểu đồ (tiêu đề, nhãn, chú thích, màu sắc hài hòa):* 10%
    * *Chất lượng nhận xét (bám sát dữ liệu, chỉ ra xu hướng, ngoại lai, kết luận ý nghĩa):* 10%
    * *Dashboard - Bố cục và thiết kế (hợp lý, cân đối, không rối mắt):* 5%
    * *Dashboard - Tương tác (có filter, selector giúp tự khám phá dữ liệu):* 5%

## 4. Quy định
* **Quy định chung:** Làm theo nhóm 3-5 người (thành viên không tham gia nhận 0 điểm). Bài giống nhau nhận 0 điểm môn học. Ghi rõ nguồn tài liệu tham khảo. 
* **Quy định nộp bài:** Cử 1 người đại diện nộp. Trước khi nộp cần chạy lại toàn bộ cell trong notebook và **không xóa output**. Nộp file nén `[Tên_Nhóm].zip` gồm: thư mục chứa dữ liệu (hoặc link công khai nếu dữ liệu nặng, giữ public ít nhất 2 năm), file code, file dashboard, và file báo cáo `[Tên_Nhóm].pdf`. File code và báo cáo phải nộp trực tiếp trên Moodle.

## 5. Lưu ý
* Các công cụ AI (ChatGPT, Github Copilot,...) chỉ dùng như công cụ tham khảo. Nội dung phải được kiểm tra và chỉnh sửa phù hợp. Nếu lạm dụng AI tạo nội dung quá nhiều hoặc sai lệch sẽ bị trừ tối đa 50% số điểm.
* Mọi thắc mắc liên hệ qua email: `huyban.han@gmail.com` và `vntan.work@gmail.com`.
