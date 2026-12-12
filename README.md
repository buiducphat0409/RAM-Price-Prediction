# RAM Price Prediction

Ứng dụng Streamlit dự đoán giá một bộ RAM bằng Ridge Regression,
Random Forest, Gradient Boosting, SVR và XGBoost.
Các model đã huấn luyện nằm trong thư mục `models/`.

## Chạy trong Git Bash trên Windows

Cài Python 3.12 rồi chạy từ thư mục gốc của repo.

    py -3.12 -m venv .venv
    source .venv/Scripts/activate
    python -m pip install -r requirements.txt
    python -m streamlit run app.py

Mở địa chỉ Streamlit hiển thị, chọn cấu hình RAM rồi bấm **Dự đoán giá RAM**.

## Huấn luyện lại

Đặt ba CSV sau vào thư mục `data/` cạnh `app.py`.

- `ram-price-observations.csv`
- `ram_pricing_intelligence_2026.csv`
- `costinflation-ddr5-ram-retail-prices-raw-2026-07-13-to-2026-08-10.csv`

Chạy `python kiem_tra_du_lieu.py` để kiểm tra dữ liệu,
`python train_models.py` để huấn luyện lại và
`python market_trend.py` để cập nhật dữ liệu kịch bản giá.
