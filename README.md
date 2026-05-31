# Surf Dags Data ETL PipeLine

## **Architecture**


<img width="4896" alt="Surfline App Architecture" src="https://user-images.githubusercontent.com/5299312/169568492-4ada773b-a77b-485e-9c2e-b4538017ef59.png">


## **Overview**

## **Tổng quan dự án (Overview)**

Pipeline này thu thập dữ liệu thời tiết và sóng biển hàng ngày từ Surfline API, sau đó xuất ra file CSV để lưu trữ tại tầng Data Lake (trên ổ cứng máy tính hoặc AWS S3). File dữ liệu mới nhất sẽ được trích xuất (Extract), làm sạch (Transform) và nạp (Load) vào kho dữ liệu Data Warehouse (PostgreSQL).
Toàn bộ quy trình ETL này được điều phối (orchestrate) hoàn toàn tự động bằng Apache Airflow và được đóng gói để chạy độc lập qua Docker Compose. Cuối cùng, dữ liệu được hiển thị trực quan thông qua một Dashboard tương tác xây dựng bằng Plotly và Dash.


## Architecture & Features

- **Automated Data Ingestion:** Tự động gọi API lấy dữ liệu hàng ngày nhờ Apache Airflow.
- **Data Transformation:** Dùng Pandas loại bỏ các trường không cần thiết, chuẩn hoá dữ liệu thời gian.
- **Idempotent Data Loading:** Áp dụng Staging Table và truy vấn SQL thông minh để đảm bảo dữ liệu đưa vào Database không bao giờ bị duplicate.
- **Interactive Dashboard:** Giao diện Plotly/Dash trực quan giúp người dùng cuối lọc và xem biểu đồ dễ dàng.

## Tech Stack

| Category | Technology |
|-----------|------------|
| Ngôn ngữ lập trình | Python |
| Điều phối (Orchestration) | Apache Airflow 2.1.1 |
| Cơ sở dữ liệu (DWH) | PostgreSQL 13 |
| Xử lý dữ liệu | Pandas, Psycopg2 |
| Trực quan hóa | Plotly, Dash |
| Hạ tầng (Infrastructure) | Docker, Docker Compose |
| Cloud Storage | AWS S3 (Hỗ trợ qua Boto3) |

## Project Structure

```text
surfdash_project/
│
├── dags/
│   └── surf_dag/
│       └── main.py              # Logic chính của luồng ETL (Airflow DAG)
│
├── raw_data/                    # Nơi lưu trữ dữ liệu CSV gốc (Mô phỏng Data Lake)
├── processed_data/              # Dữ liệu sạch chuẩn bị nạp vào Database
│
├── docker-compose.yaml          # File cấu hình hạ tầng tối ưu (Chỉ gồm Airflow + Postgres)
├── .env                         # Thông tin bảo mật (DB Credentials, AWS Keys)
├── surfdash.py                  # Mã nguồn của Dashboard trực quan hoá
├── README.md
└── requirements.txt