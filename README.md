## BTL_New_York_City_Airbnb_Open_Data

# 1.Giới thiệu đề tài
\-Dự án thực hiện phân tích bộ dữ liệu Airbnb NYC 2019 nhằm tìm hiểu đặc điểm hoạt động cho thuê phòng Airbnb tại New York.

-Thông qua việc sử dụng Python và các thư viện phân tích dữ liệu, nhóm tiến hành khám phá, làm sạch, xử lý, tổng hợp và trực quan hóa dữ liệu để tìm ra những đặc điểm  và xu hướng đáng chú ý

# 2.Thành viên:
1) A53586 - Đinh Đức Toàn
2) A52994 - Cao Thế Duy
3) A53657 - Nguyễn Đàm Phúc

# 3.Bảng phân công và tiến độ
| STT | Mã sinh viên | Họ và tên       | Tài khoản Github   | Công việc được giao                                                                                                                          | Tiến độ    |
|:---:|--------------|-----------------|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------|------------|
|  1  | A53586       | Đinh Đức Toàn   | @DucToann-ex       | Giới thiệu và khám phá dữ liệu, xử lý thiếu,  trùng sai kiểu, giá, ngoại lệ, tạo nhóm giá / số đếm tối thiểu, viết hạn chế của dữ liệu       | Hoàn thiện |
|  2  | A52994       | Cao Thế Duy     | @caoduypt2000-blip | Xây dựng và code ít nhất 10 câu hỏi (lọc, sắp xếp, groupby, pivot),  tổng hợp theo khu vực, loại phòng, phân tích theo hoạt động của chủ nhà | Hoàn thiện |
|  3  | A53657       | Nguyễn Đàm Phúc | @orangecoww        | Vẽ ít nhất 5 biểu đồ có tiêu đề, nhãn, nhận xét, tổng hợp ít nhất 3 phát hiện và đề xuất                                                     | Hoàn thiện |                                                    |         |

## 4. Nguồn dữ liệu:
- Tên bộ dữ liệu: [AB_NYC_2019.csv](./AB_NYC_2019.csv)
- Nguồn: [Kaggle](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data)
- Nội dung: Dữ liệu về hoạt động cho thuê Airbnb tại New York năm 2019
- Số lượng thuộc tính: 16 cột

# 5.Công nghệ và thư viện sử dụng:
- Ngôn ngữ lập trình: Python\
- Thư viện phân tích và xử lý dữ liệu: Pandas, Numpy\
- Thư viện trực quan hóa dữ liệu: Matlibplot, Seaborn\
- Môi trường và công cụ phát triển: Jupyter Notebook, Github

# 6.Hướng dẫn cài đặt:
**Yêu cầu:** Python 3.11 trở lên, Git (hoặc tải repo dạng ZIP).

**Bước 1. Tải dự án về máy**
```bash
git clone https://github.com/DucToann-ex/BTL_New_York_City_Airbnb_Open_Data.git
cd BTL_New_York_City_Airbnb_Open_Data
```
Không dùng Git: bấm **Code > Download ZIP** trên GitHub, giải nén rồi mở terminal tại thư mục đó.

**Bước 2. Cài các thư viện cần thiết**
```bash
pip install numpy pandas matplotlib notebook
```
Nếu đã cài Anaconda thì có thể bỏ qua bước này.

**Bước 3. Mở notebook**
```bash
jupyter notebook BTL_Airbnb.ipynb
```

**Bước 4. Chạy chương trình**

Chọn **Run > Run All Cells** để chạy toàn bộ từ trên xuống dưới. Notebook tự đọc dữ liệu từ GitHub; nếu mất mạng thì dùng file `AB_NYC_2019.csv` trong cùng thư mục.

**Kết quả:** các bảng và biểu đồ hiện ngay trong notebook, đồng thời tạo ra file `AB_NYC_2019_clean.csv` (48.884 dòng, 20 cột).
