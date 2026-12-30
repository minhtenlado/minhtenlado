<div align="center">

# Phan Huỳnh Văn Đô

### Embedded Systems · PCB Design · Edge AI · Robotics

**From circuit design and embedded firmware to AI systems deployed on real hardware.**

Thiết kế phần cứng, phát triển firmware và xây dựng các hệ thống AI/IoT có thể triển khai trên thiết bị thực tế.

[![Portfolio](https://img.shields.io/badge/Portfolio-phanhuynh.id.vn-0B7285?style=flat-square&logo=googlechrome&logoColor=white)](https://phanhuynh.id.vn/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/v%C4%83n-%C4%91%C3%B4/)
[![Email](https://img.shields.io/badge/Email-Contact-444444?style=flat-square&logo=gmail&logoColor=white)](mailto:phanhuynhvando@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-@minhtenlado-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/minhtenlado)

</div>

---

## Selected hardware projects · KiCad

Ba dự án PCB điều khiển và kết nối gần đây tập trung vào **STM32, ESP32-C3, thiết kế nhiều lớp, nguồn và giao tiếp ngoại vi**. Các hình dưới đây là **ảnh render từ thiết kế KiCad**, không phải ảnh bo đã được sản xuất.

### 01 · [STM32F407 IoT Gateway — 4-Layer PCB](https://github.com/minhtenlado/IoT_Gateway_STM32F407VGTx)

[![STM32F407 IoT Gateway KiCad 3D preview](https://raw.githubusercontent.com/minhtenlado/IoT_Gateway_STM32F407VGTx/main/images/IoT_gateway_STM32F407%281%29.png)](https://github.com/minhtenlado/IoT_Gateway_STM32F407VGTx)

**Industrial IoT gateway hardware** sử dụng STM32F407VGTx, thiết kế **PCB 4 lớp** với kết nối Ethernet 10/100 Mbps, ESP32-C3 Wi-Fi, RS485 cách ly, bốn đầu ra relay, SPI Flash và khối đo lường/giám sát.

`STM32F407` · `KiCad 10` · `6-layer PCB` · `Ethernet / RMII` · `Isolated RS485` · `Relay` · `SPI`

**Tài liệu:** Schematic · PCB layout · 3D renders · BOM · Gerber/Drill · Debug-firmware reference  
**Trạng thái:** Thiết kế PCB / tài liệu đã chuẩn bị; chưa công bố kết quả kiểm thử phần cứng thực tế.  
[Explore the project →](https://github.com/minhtenlado/IoT_Gateway_STM32F407VGTx)

### 02 · [STM32F407VGTx Connect — Wi-Fi & BLE Development Board](https://github.com/minhtenlado/STM32F407VGTx-Connect)

[![STM32F407VGTx Connect KiCad 3D preview](https://raw.githubusercontent.com/minhtenlado/STM32F407VGTx-Connect/main/Images/board_3D%281%29.png)](https://github.com/minhtenlado/STM32F407VGTx-Connect)

**Custom STM32 development board**, PCB **4 lớp**, tích hợp STM32F407, module ESP32-C3 Wi-Fi/Bluetooth LE, USB Type-C, nguồn buck 3.3 V, các header mở rộng và khối **STM32F103 dành cho debug probe dự kiến**.

`STM32F407` · `STM32F103` · `ESP32-C3` · `KiCad 10` · `4-layer PCB` · `USB-C` · `SWD`

**Tài liệu:** Schematic · PCB layout · 3D renders · BOM · Gerber/Drill · Placement data  
**Trạng thái:** Prototype pending; chức năng debug tích hợp cần xác minh bằng firmware và kiểm thử trên bo thật.  
[Explore the project →](https://github.com/minhtenlado/STM32F407VGTx-Connect)

### 03 · [ESP32-C3 MINI — 4-Channel Relay & SHT31 Controller](https://github.com/minhtenlado/esp32-4-channel-relays-temp)

[![ESP32-C3 MINI KiCad 3D preview](https://raw.githubusercontent.com/minhtenlado/esp32-4-channel-relays-temp/main/Images/board_3D%281%29.png)](https://github.com/minhtenlado/esp32-4-channel-relays-temp)

**Compact IoT control board**, thiết kế **PCB 2 lớp** với **ESP32-C3-WROOM-02**, bốn relay SPDT dùng mạch kích **PC817 + MMBT3904**, cảm biến nhiệt độ/độ ẩm **SHT31-DIS**, USB Type-C và chân mở rộng UART/GPIO.

`ESP32-C3` · `KiCad` · `2-layer PCB` · `4 relays` · `SHT31 / I²C` · `USB-C` · `Wi-Fi / BLE`

**Tài liệu:** Schematic · PCB layout · 3D renders · BOM / manufacturing exports  
**Trạng thái:** Đã hoàn thiện hồ sơ thiết kế; chưa có xác nhận kiểm thử đóng cắt tải và an toàn điện trên bo thực tế.  
[Explore the project →](https://github.com/minhtenlado/esp32-4-channel-relays-temp)

> **Hardware note:** Đối với các thiết kế có relay và điện áp AC, thông số relay không đồng nghĩa với định mức an toàn của toàn bộ PCB. Cần xác minh khoảng cách cách điện, độ rộng đường đồng, bảo vệ nguồn và kết quả thử nghiệm trước khi sử dụng với điện lưới. Mã nguồn **CMSIS-DAP/dap42** trong một số dự án là firmware tham khảo, **không phải ST-LINK/V2 chính hãng**.

---

## AI, computer vision & robotics

| Repository | Engineering focus | Core technologies |
| :-- | :-- | :-- |
| **[AutoLabel AI Studio](https://github.com/minhtenlado/autolabel_ai_studio)** | Công cụ hỗ trợ tạo nhãn dữ liệu thị giác máy tính; quy trình detection, review, refinement và xuất nhãn YOLO. | Python, FastAPI, YOLO, Grounding DINO, SAM, SQLite |
| **[training_ga](https://github.com/minhtenlado/training_ga)** | Huấn luyện và đánh giá thuật toán điều khiển robot trong mô phỏng, dùng giải thuật di truyền và mô hình học sâu. | ROS 2 Jazzy, Gazebo Harmonic, Python, PyTorch |
| **[robot_2026](https://github.com/minhtenlado/robot_2026)** | Robot Micromouse: tìm đường, cảm biến khoảng cách, điều khiển chuyển động và bám tường. | Embedded C/C++, Raspberry Pi Pico W, PID, ToF |
| **[EDGE_NODE](https://github.com/minhtenlado/EDGE_NODE)** | Xử lý OCR trên thiết bị biên và tích hợp truyền dữ liệu IoT. | Raspberry Pi, PyTorch, OCR, Firebase, MQTT |
| **[train_ocr](https://github.com/minhtenlado/train_ocr)** | Thử nghiệm mô hình nhận dạng văn bản dựa trên CRNN và attention. | PyTorch, CRNN, BiLSTM, Computer Vision |
| **[face_recognition](https://github.com/minhtenlado/face_recognition)** | Pipeline nhận dạng khuôn mặt với đặc trưng embedding và bộ phân loại. | FaceNet, KNN, OpenCV |
| **[CNN_ban_tay](https://github.com/minhtenlado/CNN_ban_tay)** | Nhận diện cử chỉ bàn tay và đếm ngón tay qua camera. | TensorFlow, MediaPipe, OpenCV |

## Fabricated hardware · NFC energy harvesting

### [ST25DV04KC NFC LED — Battery-Free PCB](https://github.com/minhtenlado/ST25DV04KC-NFC-Energy-Harvesting)

[![Actual fabricated NFC energy-harvesting board](https://raw.githubusercontent.com/minhtenlado/ST25DV04KC-NFC-Energy-Harvesting/main/images/Actual_photo%281%29.jpg)](https://github.com/minhtenlado/ST25DV04KC-NFC-Energy-Harvesting)

**Bo mạch đã gia công, lắp ráp và kiểm thử**: sử dụng chip **ST25DV04KC-JF6L3** cùng anten xoắn ốc tích hợp trên PCB để thu năng lượng từ trường NFC **13.56 MHz** và cấp cho hai LED mà không cần pin hoặc nguồn ngoài. Repository cung cấp dự án KiCad, ảnh thực tế, demo GIF và Gerber.

`ST25DV04KC` · `NFC` · `Energy harvesting` · `PCB antenna` · `KiCad` · `Fabricated & tested`

[View project and live hardware demo →](https://github.com/minhtenlado/ST25DV04KC-NFC-Energy-Harvesting)

---

## Software & web applications

| Repository | Engineering focus | Core technologies |
| :-- | :-- | :-- |
| **[web_vando](https://github.com/minhtenlado/web_vando)** | Portfolio và hệ thống quản trị nội dung cho dự án kỹ thuật. | Next.js, React, TypeScript, Tailwind CSS |
| **[web_traffic](https://github.com/minhtenlado/web_traffic)** | Mã nguồn ứng dụng web giao thông, có lớp dữ liệu và bản đồ; repository hiện chưa có README hướng dẫn riêng. | Next.js, React, TypeScript, Prisma, Leaflet |
| **[CircuitHub](https://github.com/minhtenlado/CircuitHub)** | AquariumControl: giao diện giám sát và điều khiển bể cá, có chế độ demo và tích hợp Firebase. | Vite, JavaScript, Firebase Realtime Database |

**All repositories:** [Browse the complete GitHub repository list](https://github.com/minhtenlado?tab=repositories)

---

## Engineering toolkit

| Area | Technologies |
| :-- | :-- |
| **Embedded hardware & PCB** | KiCad, schematic capture, PCB layout, Gerber, BOM, STM32, ESP32, NFC, Raspberry Pi, SWD, UART, SPI, I²C, RS485, Ethernet |
| **Firmware & embedded Linux** | C/C++, Python, STM32CubeIDE, STM32CubeMX, PlatformIO, Linux, systemd |
| **Machine learning & Edge AI** | PyTorch, TensorFlow / TensorFlow Lite, YOLO, OpenCV, Computer Vision |
| **Robotics & simulation** | ROS 2, Gazebo, PID, path planning, sensor integration |
| **IoT & applications** | MQTT, Firebase, FastAPI, Git, GitHub |

---

## Current focus

- **Embedded hardware:** Thiết kế PCB nhiều lớp, nguồn ổn định, kết nối MCU, giao tiếp công nghiệp, kiểm tra ERC/DRC và chuẩn bị hồ sơ sản xuất.
- **Edge AI:** Tối ưu inference và tích hợp dữ liệu AI trên hệ thống nhúng Linux có giới hạn tài nguyên.
- **Robotics:** Tích hợp cảm biến, điều khiển thời gian thực và kiểm chứng thuật toán từ mô phỏng đến thiết bị thực tế.

## Connect

Open to technical discussions and collaboration on **embedded systems, PCB design, robotics and edge AI**.

**Website:** [phanhuynh.id.vn](https://phanhuynh.id.vn/) · **Email:** [phanhuynhvando@gmail.com](mailto:phanhuynhvando@gmail.com) · **LinkedIn:** [Profile](https://www.linkedin.com/in/v%C4%83n-%C4%91%C3%B4/)

<div align="center">
  <sub>Designed, documented and developed by <a href="https://github.com/minhtenlado">Phan Huỳnh Văn Đô</a>.</sub>
</div>
