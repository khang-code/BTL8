1. Tên đề tài
Ứng dụng Graph Neural Network trên đồ thị tri thức y sinh để dự đoán liên kết thuốc – bệnh
2. Mô tả đề tài
Đề tài xây dựng mô hình Graph Neural Network để khai thác đồ thị tri thức y sinh và dự đoán các liên kết thuốc – bệnh tiềm năng. Dữ liệu dự kiến sử dụng là PrimeKG, trong đó các thực thể như thuốc, bệnh và gen được biểu diễn thành các nút; những mối quan hệ giữa chúng được biểu diễn thành các cạnh.

Mô hình Relational Graph Convolutional Network (R-GCN) được sử dụng để học đặc trưng của các thực thể từ nhiều loại quan hệ. Kết hợp với kỹ thuật Negative Sampling, mô hình sẽ học cách phân biệt các liên kết có trong dữ liệu với những liên kết giả định, sau đó dự đoán các cạnh thuốc – bệnh còn thiếu.

Kết quả được đánh giá bằng AUROC và AUPRC, đồng thời trình bày danh sách các liên kết thuốc – bệnh có điểm dự đoán cao cùng một số đường liên kết trung gian, chẳng hạn Thuốc → Gen → Bệnh, để giải thích kết quả. Các dự đoán chỉ mang ý nghĩa tham khảo trong nghiên cứu dữ liệu, không thay thế cho đánh giá hoặc khuyến nghị y khoa.
