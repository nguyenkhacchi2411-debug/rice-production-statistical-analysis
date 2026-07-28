# Rice Production Statistical Analysis

Phân tích các yếu tố ảnh hưởng đến sản lượng lúa của các nông hộ tại Ciwangi, Indonesia bằng **Multiple Linear Regression** và các phương pháp **Statistical Inference**.

## Overview

Dự án phân tích bộ dữ liệu RiceFarms nhằm nghiên cứu mối quan hệ giữa tổng sản lượng lúa và các yếu tố đầu vào trong quá trình sản xuất.

Mục tiêu chính:

- Xác định các yếu tố có ảnh hưởng có ý nghĩa thống kê đến sản lượng lúa.
- Ước lượng mức độ ảnh hưởng của các yếu tố đầu vào khi kiểm soát các yếu tố còn lại.
- Xây dựng mô hình hồi quy tuyến tính bội có khả năng giải thích tốt và kiểm tra các giả định thống kê của mô hình.

## Dataset

Bộ dữ liệu gồm thông tin về hoạt động sản xuất của các nông hộ trồng lúa tại **Ciwangi, Indonesia**.

Một số nhóm biến chính:

- Quy mô canh tác
- Lượng giống và phân bón
- Chi phí thuốc bảo vệ thực vật
- Lao động
- Giá và chi phí đầu vào
- Tổng sản lượng lúa

Dữ liệu sử dụng trong phân tích:

[`data/rice_farms.csv`](data/rice_farms.csv)

## Methodology

Quy trình phân tích:

**Exploratory Data Analysis → Multiple Linear Regression (OLS) → Statistical Inference → Feature Selection → Model Diagnostics → Interpretation**

### 1. Exploratory Data Analysis
- Thống kê mô tả các biến.
- Phân tích phân phối của sản lượng và các yếu tố đầu vào.
- Trực quan hóa mối quan hệ giữa sản lượng và các biến giải thích.

### 2. Multiple Linear Regression
- Xây dựng mô hình hồi quy tuyến tính bội bằng phương pháp **Ordinary Least Squares (OLS)**.
- Đánh giá mức độ phù hợp thông qua **R²** và **Adjusted R²**.

### 3. Statistical Inference
- Kiểm định F đánh giá ý nghĩa thống kê tổng thể của mô hình.
- Kiểm định t đánh giá ý nghĩa của từng hệ số hồi quy.

### 4. Model Selection
- Sử dụng **Backward Elimination** dựa trên ý nghĩa thống kê của các biến.
- Giảm mô hình từ 13 xuống 7 biến giải thích.

### 5. Model Diagnostics
- Phân tích phần dư.
- Residuals vs Fitted.
- Q-Q Plot.
- Kiểm tra các giả định của mô hình hồi quy.

## Key Results

| Metric | Initial Model | Final Model |
|---|---:|---:|
| Number of predictors | 13 | 7 |
| R² | 0.823 | 0.822 |
| Adjusted R² | 0.811 | 0.815 |
| F-statistic | 70.076 | 132.161 |

Mô hình sau lựa chọn biến giảm từ **13 xuống 7 biến**, trong khi khả năng giải thích gần như được giữ nguyên và **Adjusted R² tăng từ 0.811 lên 0.815**.

Kết quả cho thấy **diện tích canh tác** là một trong những yếu tố nổi bật nhất có liên hệ với tổng sản lượng lúa.

## Project Structure

```text
rice-production-statistical-analysis/
│
├── data/
│   └── rice_farms.csv
│
├── notebooks/
│   └── rice_analysis.ipynb
│
├── report/
│   └── statistical_analysis_report.pdf
│
└── README.md
