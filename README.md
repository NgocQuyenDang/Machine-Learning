# Ứng dụng Học máy trong dự đoán tuổi thọ trung bình của các quốc gia

[![Notebook](https://img.shields.io/badge/Code-Project.ipynb-F37626?logo=jupyter&logoColor=white)](./Project.ipynb)
[![Report](https://img.shields.io/badge/B%C3%A1o%20c%C3%A1o-Report.pdf-B31B1B?logo=adobeacrobatreader&logoColor=white)](./Report.pdf)

> **Báo cáo Bài tập lớn** — Đại học Quốc gia Hà Nội, Trường Đại học Khoa học Tự nhiên  
> **Giảng viên hướng dẫn:** TS. Cao Văn Chung  
> **Nhóm thực hiện:** Đặng Ngọc Quyến · Lâm Đức Long · Đặng Minh Quang  
> **Thời gian:** Tháng 5/2026

---

## 1. Giới thiệu bài toán

Dự án nghiên cứu và ứng dụng các thuật toán học máy để dự đoán **tuổi thọ trung bình (Life Expectancy)** của các quốc gia dựa trên các chỉ báo kinh tế, xã hội, giáo dục, tiêm chủng và sức khỏe cộng đồng (nguồn dữ liệu từ **WHO** và **Liên Hợp Quốc**, giai đoạn 2000–2015).

Bài toán được tiếp cận theo hai hướng:
- **Hồi quy (Regression):** Dự đoán trực tiếp giá trị tuổi thọ trung bình.
- **Phân loại (Classification):** Phân nhóm tuổi thọ thành 3 mức (**Thấp**, **Trung bình**, **Cao**) để khảo sát khả năng phân tách và so sánh các mô hình phân loại.

---

## 2. Cấu trúc dự án

```text
Machine-Learning/
├── Project.ipynb   # Mã nguồn thực nghiệm đầy đủ kèm biểu đồ và kết quả chạy
├── Report.pdf      # Báo cáo bài tập lớn trình bày lý thuyết, phân tích và số liệu chi tiết
└── README.md       # Mô tả tổng quan bài toán và hướng dẫn đọc tài liệu
```

---

## 3. Hướng dẫn đọc tài liệu

> Nên đọc **`Report.pdf`** trước để nắm mạch lý thuyết, phân tích và kết luận; sau đó mở **`Project.ipynb`** để xem cách triển khai mã nguồn và trực quan hóa từng bước.

### Đọc [`Report.pdf`](./Report.pdf) — Nội dung & Phân tích
| Chương | Nội dung chính |
| :--- | :--- |
| **Chương 1** | Đặt vấn đề, mục tiêu, phát biểu bài toán và phương pháp luận nghiên cứu |
| **Chương 2** | Cơ sở lý thuyết về tiền xử lý, giảm chiều (PCA, LDA), phân cụm và các mô hình học máy |
| **Chương 3** | Đặc tả bộ dữ liệu, phân tích khám phá (EDA), tiền xử lý và giảm chiều dữ liệu |
| **Chương 4** | Phân tích phân cụm không giám sát (K-Means, GMM) |
| **Chương 5** | Thực nghiệm, so sánh các mô hình hồi quy (Ridge, MLP, XGBoost) và phân tích phần dư |
| **Chương 6** | Thực nghiệm và thảo luận các mô hình phân loại (Gaussian Naïve Bayes, Logistic Regression) |

### Đọc [`Project.ipynb`](./Project.ipynb) — Mã nguồn & Thực nghiệm
| Mục trong Notebook | Nội dung tương ứng |
| :--- | :--- |
| **1. Kiểm tra dữ liệu thiếu** | Nạp dữ liệu và thống kê các cột bị khuyết |
| **2. Khám phá dữ liệu (EDA)** | Biểu đồ phân phối, boxplot, ma trận tương quan và scatter plot |
| **3. Tiền xử lý dữ liệu** | Nội suy theo quốc gia, `KNNImputer`, mã hóa `Status`, biến đổi `Log_GDP` và loại bỏ đa cộng tuyến |
| **4. Giảm chiều (PCA & LDA)** | Biểu đồ phương sai bảo tồn của PCA và so sánh không gian PCA vs LDA |
| **5. Phân cụm dữ liệu** | Khảo sát số cụm (Elbow & Silhouette), chạy K-Means và GMM |
| **6. Phân tích hồi quy** | Huấn luyện `Pipeline` + `GridSearchCV` cho Ridge, MLP, XGBoost ở các tỷ lệ 7:3, 8:2, 6:4 và vẽ phần dư |
| **7. Phân loại tuổi thọ** | So sánh Gaussian Naïve Bayes và Logistic Regression trên dữ liệu gốc và dữ liệu PCA |

---

## 4. Hướng dẫn chạy lại notebook

Tệp dữ liệu `Life Expectancy Data.csv` không được lưu sẵn trong thư mục này.

- **Trên Google Colab:** Tải `Life Expectancy Data.csv` lên `/MyDrive/hocmay/Life Expectancy Data.csv`, mở [`Project.ipynb`](./Project.ipynb) và chọn **Runtime → Run all**.
- **Trên máy Local (Jupyter / VS Code):**
  1. Cài đặt thư viện:
     ```bash
     pip install numpy pandas matplotlib seaborn scikit-learn xgboost jupyter
     ```
  2. Đặt `Life Expectancy Data.csv` cùng thư mục với notebook.
