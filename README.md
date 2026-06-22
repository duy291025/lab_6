# 👁️‍🗨️ Lab 6: Camera as an IoT Sensor

> Biến luồng video trực tiếp thành dữ liệu cảm biến có ý nghĩa cho hệ thống AIoT.

Thay vì dựa vào các cảm biến vật lý truyền thống (nhiệt độ, độ ẩm), dự án này tiếp nhận hình ảnh từ Camera, phân tích chất lượng khung hình, và chuyển hóa chúng thành các sự kiện (events) để giám sát thời gian thực. *Lưu ý: Mọi hình ảnh đạt chuẩn từ bước này sẽ được chuyển tiếp cho model AI nhận diện ở Lab 7.*

---

## 🔄 Luồng xử lý dữ liệu (Data Pipeline)

Toàn bộ hệ thống hoạt động theo một luồng xuyên suốt, tự động hóa từ đầu vào đến đầu ra:

`Input (Camera/Ảnh)` ➔ `Xử lý (Cắt, Lọc màu, Tìm biên)` ➔ `Đánh giá (Độ sáng, Độ mờ)` ➔ `Trích xuất Metadata` ➔ `Cảnh báo & Ghi Log` ➔ `Dashboard`

---

## 📦 Lựa chọn phiên bản triển khai

Repository này cung cấp hai cấp độ tùy thuộc vào nhu cầu thực tế:

### 🟢 1. Cấp độ Cơ bản (Thư mục `lab6_cv_as_iot_sensor`)
Phù hợp để nắm bắt luồng đi của dữ liệu.
* **Xử lý ảnh:** Đi qua 4 bộ lọc cơ bản (Resize, Grayscale, Threshold, Edge).
* **Lưu trữ:** Tự động ghi metadata và lịch sử event ra file CSV.
* **Nhận diện:** Bắt các chuyển động rõ rệt trong khung hình.

### 🔴 2. Cấp độ Nâng cao (Thư mục `lab6_cv_as_iot_sensor_advanced`)
Tập trung vào tinh chỉnh tham số và tối ưu trải nghiệm cảnh báo.
* **Nâng cấp xử lý:** Thêm bộ lọc Mask Combined, khoanh vùng quan tâm (ROI), và chấm điểm Blur Score.
* **Hệ thống cảnh báo:** Báo động ngay trên màn hình (Banner, Toast popup) kèm âm thanh khi có chuyển động.
* **Tối ưu hóa:** Tích hợp cơ chế *Cooldown* để ngăn tình trạng spam cảnh báo liên tục.
* **Ghi nhận thử nghiệm:** Lưu lại mọi thay đổi về cấu hình tham số để dễ dàng đo lường hiệu năng.

---

## 🛠️ Khởi chạy nhanh trong 4 bước

Mở Terminal, di chuyển tới thư mục chứa phiên bản bạn muốn chạy và thực hiện các lệnh sau:

```bash
# Bước 1: Chuẩn bị môi trường (Dành cho Windows)
python -m venv .venv
.\.venv\Scripts\activate

# Bước 2: Cài đặt dependencies
pip install -r requirements.txt

# Bước 3: Chạy test tự động pipeline (Không cần gắn camera)
python run_lab6_demo.py  # Hoặc run_lab6_advanced_demo.py

# Bước 4: Khởi động máy chủ FastAPI
uvicorn app:app --reload --host 0.0.0.0 --port 8000
