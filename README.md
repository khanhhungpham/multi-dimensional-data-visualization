# 📊 Trực quan hóa Dữ liệu Đa chiều – Báo cáo

## Cấu trúc dự án

```text
multi-dimensional-data-visualization/
├── data/
│   ├── weather_data.csv          # Thời tiết hàng ngày của nhiều thành phố (2016–2017)
│   ├── global_temp.csv           # Dị thường nhiệt độ toàn cầu NASA GISTEMP (1880–2025)
│   └── minnesota_weather.csv     # Thời tiết tháng tại 6 địa điểm Minnesota (1927–1936)
├── src/
│   └── create_visualizations.py  # Script sinh toàn bộ 4 biểu đồ
└── output/
    ├── weather_heatmap.png
    ├── weather_scatter.png
    ├── global_temp_heatmap.png
    └── minnesota_precip_line.png
```

## Cách chạy

```bash
pip install pandas matplotlib seaborn numpy
python src/create_visualizations.py
```

Bốn tệp `.png` (300 DPI) sẽ được lưu vào thư mục `output/`.

---

## Tiền xử lý dữ liệu

| Bộ dữ liệu | Bước tiền xử lý chính |
|---|---|
| `weather_data.csv` | Nhóm theo `city` + `month` → tính trung bình `avg_temp`; chuyển đổi `precip` sang số (coerce), điền giá trị vết (`T`) bằng `0.0` |
| `global_temp.csv` | Bỏ hàng tiêu đề mô tả (`skiprows=1`); thay thế `***` bằng `pd.NA`; chuyển toàn bộ cột tháng sang `float` |
| `minnesota_weather.csv` | Tạo cột `date` từ `year` + `mo` bằng `pd.to_datetime` để vẽ trục thời gian liên tục |

---

## Mô tả và nhận xét khoa học từng biểu đồ

### 1. Heatmap – Nhiệt độ trung bình hàng tháng theo thành phố (`weather_heatmap.png`)

**Phương pháp:** Pivot table `city × month` với giá trị là nhiệt độ trung bình (°F), hiển thị bằng bảng màu phân kỳ `coolwarm` và ghi chú số trực tiếp lên ô.

**Nhận xét khoa học:**
- Bắc Kinh và Chicago thể hiện **dao động mùa cực lớn** (chênh lệch ~50 °F giữa mùa đông và mùa hè), phản ánh khí hậu lục địa điển hình.
- Auckland duy trì dải nhiệt độ hẹp (~50–70 °F), đặc trưng của **khí hậu hải dương ôn hòa** ở bán cầu Nam (mùa đảo ngược so với bán cầu Bắc).
- Mumbai luôn duy trì nhiệt độ trên 70 °F quanh năm – dấu hiệu của **khí hậu nhiệt đới ven biển** không có mùa đông.
- San Diego nằm ở mức trung gian ổn định, minh họa **hiệu ứng điều hòa của đại dương Thái Bình Dương** đối với khí hậu ven biển California.

---

### 2. Scatter Plot – Nhiệt độ vs Độ ẩm với Lượng mưa (`weather_scatter.png`)

**Phương pháp:** Mỗi điểm là một ngày quan trắc; trục x = độ ẩm tương đối trung bình, trục y = nhiệt độ trung bình (°F), màu = thành phố, kích thước điểm = lượng mưa.

**Nhận xét khoa học:**
- Tồn tại **tương quan âm yếu** giữa nhiệt độ và độ ẩm ở Auckland: những ngày mát hơn thường kèm theo độ ẩm cao hơn – phù hợp với đặc điểm gió tây ẩm ướt mùa đông.
- Mumbai tập trung ở **góc phải trên** (độ ẩm cao + nhiệt độ cao) với nhiều điểm kích thước lớn (mưa nhiều), phản ánh gió mùa Ấn Độ Dương.
- Chicago và Bắc Kinh trải dài theo **trục dọc** (nhiệt độ biến thiên lớn) nhưng ít điểm mưa lớn, cho thấy lượng mưa phân bố đều hơn theo mùa.
- Các sự kiện mưa lớn (điểm kích thước lớn) **không tập trung ở độ ẩm cực cao** mà xuất hiện rải rác trong khoảng 60–90% – gợi ý lượng mưa phụ thuộc vào nhiều yếu tố hơn chỉ là độ ẩm tương đối.

---

### 3. Heatmap – Dị thường nhiệt độ toàn cầu (`global_temp_heatmap.png`)

**Phương pháp:** Chuyển từ wide sang long (`melt`), ánh xạ tháng → số thứ tự, pivot lại thành ma trận `Year × MonthNum`, vẽ heatmap với thang màu `coolwarm` cố định ±1.5 °C.

**Nhận xét khoa học:**
- **Xu hướng ấm lên toàn cầu** hiện ra rõ ràng: từ màu xanh lam chủ đạo (1880–1920) → màu trung tính (1940–1970) → màu đỏ áp đảo (từ 1980 đến nay).
- Thập kỷ 2010–2020 có **mật độ màu đỏ đậm cao nhất**, đặc biệt năm 2016 và 2023 nổi bật là các năm dị thường nóng kỷ lục (liên quan đến El Niño mạnh).
- **Không có tín hiệu theo mùa rõ ràng** ở quy mô toàn cầu (các cột tháng khá đồng đều), cho thấy dị thường nhiệt độ là tín hiệu năm hơn là tín hiệu mùa.
- Giai đoạn 1940–1970 có phần **giảm nhẹ hoặc bình ổn** – phù hợp với giai đoạn làm lạnh do aerosol công nghiệp được ghi nhận trong nghiên cứu khí hậu.

---

### 4. Line Chart – Lượng mưa hàng tháng theo địa điểm Minnesota (`minnesota_precip_line.png`)

**Phương pháp:** Tạo cột `date` từ `year` + `mo`, vẽ đường theo thời gian với `hue = site` bằng `seaborn.lineplot`.

**Nhận xét khoa học:**
- Lượng mưa **đạt đỉnh vào mùa hè (tháng 5–8)** tại tất cả 6 địa điểm, phản ánh khí hậu lục địa ẩm của vùng Trung Tây nước Mỹ.
- Waseca và St. Paul có xu hướng nhận **lượng mưa cao hơn** so với Crookston và Morris – gradient mưa theo chiều Bắc–Nam trong vùng Minnesota.
- Biểu đồ thể hiện **sự biến động năm mạnh**: có những mùa hè cực ẩm (1933–1935) xen kẽ với giai đoạn khô hạn – tương ứng với thời kỳ Dust Bowl ở vùng Great Plains.
- Các đường không liên tục (khoảng trống) ở một số địa điểm phản ánh **dữ liệu khuyết** trong hồ sơ khí tượng lịch sử, cho thấy cần xử lý cẩn thận khi phân tích chuỗi thời gian.

---

## Thư viện sử dụng

- **pandas** – đọc CSV, `groupby`, `pivot`, `melt`, tạo cột datetime
- **seaborn** – `heatmap`, `scatterplot`, `lineplot` với theme nhất quán
- **matplotlib** – tùy chỉnh legend, axes, lưu file 300 DPI
- **numpy** – `np.interp` để ánh xạ kích thước điểm trong scatter plot
