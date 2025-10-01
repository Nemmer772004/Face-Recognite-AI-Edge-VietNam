# Hệ Thống Nhận Diện Khuôn Mặt AI trên Thiết Bị Edge

Dự án xây dựng một hệ thống nhận diện khuôn mặt hoàn chỉnh, có khả năng hoạt động hiệu quả trên các thiết bị có cấu hình thấp (thiết bị edge). Hệ thống cho phép đăng ký, nhận diện, cập nhật và quản lý danh tính khuôn mặt trong thời gian thực.

# Demo
Mô hình có khả năng nhạn diện khuôn mặt. Dưới đây là một ví dụ về kết quả phát hiện trên một ảnh trong tập dữ liệu thử nghiệm.

![Ví dụ phát hiện cháy](database/1.png)

## Tính Năng Chính

- **Nhận diện thời gian thực**: Nhận diện và xác định danh tính nhiều khuôn mặt cùng lúc qua webcam.
- **Quản lý cơ sở dữ liệu**:
    - **Đăng ký**: Thêm người mới vào CSDL từ nhiều nguồn: live webcam, video có sẵn, hoặc thư mục ảnh.
    - **Cập nhật**: Bổ sung thêm hình ảnh/video cho người đã có trong CSDL để cải thiện độ chính xác.
    - **Xóa**: Xóa người dùng khỏi CSDL.
- **Khởi tạo nhanh**: Xây dựng CSDL từ một thư mục chứa các ảnh đã được phân loại sẵn.
- **Lựa chọn Camera**: Cho phép người dùng chọn camera đầu vào nếu có nhiều camera được kết nối.

## Công Nghệ Sử Dụng

- **Ngôn ngữ**: Python
- **Giao diện người dùng**: Tkinter (giao diện chính), Streamlit (có thể cho các thử nghiệm khác)
- **Xử lý ảnh và video**: OpenCV
- **Học sâu (Deep Learning)**:
    - **Trích xuất đặc trưng**: FaceNet (thông qua Keras/TensorFlow).
    - **Phát hiện khuôn mặt**: MTCNN, và có thể là các mô hình từ Ultralytics (YOLO).
- **Cơ sở dữ liệu vector**: Faiss (từ Facebook AI) để tìm kiếm và so khớp vector đặc trưng với tốc độ cao.
- **Tối ưu hóa**: Hỗ trợ ONNX Runtime và OpenVINO để tăng tốc độ thực thi trên các nền tảng khác nhau.

## Cấu Trúc Thư Mục

```
/
├── app_ui.py               # File chạy giao diện chính của ứng dụng
├── requirements.txt        # Các thư viện Python cần thiết
├── database/
│   ├── face_index.faiss    # File chỉ mục của Faiss chứa vector khuôn mặt
│   ├── map_id_name.json    # File map giữa ID và Tên người dùng
│   └── data/               # Thư mục chứa dữ liệu gốc (ảnh, video)
├── models/                 # Chứa các mô hình AI (FaceNet, model phát hiện,...)
├── src/                    # Mã nguồn chính của dự án
│   ├── core/               # Các thành phần cốt lõi (nhận diện, CSDL vector)
│   ├── processing/         # Các hàm xử lý video, ảnh
│   └── utils.py            # Các hàm tiện ích
└── legacy_scripts/         # Các script cũ hơn để thao tác với CSDL
```

## Hướng Dẫn Cài Đặt

1.  **Clone repository về máy**:
    ```bash
    git clone https://github.com/Nemmer772004/Face-Recognite-AI-Edge-VietNam.git
    cd Face-Recognite-AI-Edge-VietNam
    ```

2.  **Tạo môi trường ảo** (khuyến khích):
    ```bash
    python -m venv .venv
    source .venv/bin/activate  # Trên Windows: .venv\Scripts\activate
    ```

3.  **Cài đặt các thư viện cần thiết**:
    ```bash
    pip install -r requirements.txt
    ```
    *Lưu ý: Quá trình cài đặt `tensorflow` và `faiss-cpu` có thể mất một chút thời gian.*

## Hướng Dẫn Sử Dụng

1.  **Chạy ứng dụng**:
    Thực thi file `app_ui.py` để mở giao diện chính.
    ```bash
    python app_ui.py
    ```

2.  **Các chức năng chính trên giao diện**:
    - **Nhận diện khuôn mặt**: Mở camera và bắt đầu quá trình nhận diện trong thời gian thực.
    - **Đăng ký khuôn mặt mới**:
        - Nhập ID (số) và Tên cho người mới.
        - Chọn nguồn dữ liệu:
            - *Live Webcam*: Quay video trực tiếp trong 30 giây.
            - *File Video*: Chọn một file video có sẵn.
            - *Thư mục ảnh*: Chọn một thư mục chứa các ảnh của người đó.
        - Hệ thống sẽ tự động xử lý và thêm vào CSDL.
    - **Cập nhật khuôn mặt đã có**: Tương tự như đăng ký, nhưng chỉ cần nhập ID của người đã có để bổ sung dữ liệu.
    - **Xóa khuôn mặt**: Nhập ID của người cần xóa và xác nhận.
    - **Khởi tạo DB từ ảnh**: (Chức năng nâng cao) Dùng script `legacy_scripts/create_database.py` để tạo CSDL từ một thư mục được tổ chức sẵn.
    - **Cài đặt Camera**: Chọn camera mặc định để sử dụng cho các chức năng live.

### Ví dụ: Đăng ký người dùng mới từ thư mục ảnh

1.  Nhấn nút "Đăng ký khuôn mặt mới".
2.  Nhập ID (ví dụ: `101`) và Tên (ví dụ: `Nguyen Nam`).
3.  Nhấn "Tiếp tục".
4.  Nhấn nút "Từ Thư mục ảnh".
5.  Chọn thư mục chứa các ảnh của "Nguyen Van A".
6.  Hệ thống sẽ xử lý và thông báo khi hoàn tất. Giờ đây, "Nguyen Van A" đã có thể được nhận diện.
