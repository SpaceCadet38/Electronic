# Lộ trình kiến thức Điện – Vật lý để bắt đầu với STM32 và Robot

Tài liệu gợi ý những kiến thức nền tảng và sách nên đọc cho người muốn học vi điều khiển STM32 để làm robot.

> Nguyên tắc: **học đến đâu, làm mạch/code đến đó**. Đọc lý thuyết mà không đo bằng đồng hồ/oscilloscope thì rất nhanh quên.

---

## 1. Bức tranh tổng thể

Một con robot dùng STM32 thường gồm các khối sau, và mỗi khối đòi hỏi kiến thức riêng:

| Khối | Chức năng | Kiến thức cần |
|---|---|---|
| Nguồn | Pin, mạch hạ áp, bảo vệ | Mạch DC, điện áp/dòng/công suất, linear regulator, buck/boost |
| Vi điều khiển | STM32 chạy chương trình | Điện tử số, C, kiến trúc ARM Cortex-M, ngoại vi |
| Cảm biến | Encoder, IMU, siêu âm, ADC | Mạch tương tự, op-amp, lọc, ADC, giao tiếp I2C/SPI/UART |
| Chấp hành | Động cơ DC, BLDC, servo, bước | Từ trường, động cơ, H-bridge/MOSFET, PWM |
| Điều khiển | PID, cân bằng, bám quỹ đạo | Toán, cơ học, lý thuyết điều khiển |

---

## 2. Kiến thức Điện – Điện tử

### Mức 1: Nền tảng (làm trước, khoảng 1–2 tháng)
- Điện áp, dòng điện, điện trở, công suất; **định luật Ohm**, **định luật Kirchhoff** (KCL, KVL)
- Mạch nối tiếp/song song, cầu phân áp, nguồn áp/nguồn dòng
- Tụ điện và cuộn cảm: nạp/xả, hằng số thời gian RC, RL
- Diode (thường, Zener, Schottky), LED và cách tính điện trở hạn dòng
- Transistor BJT và **MOSFET** (dùng làm công tắc để đóng cắt tải như động cơ)
- Dùng thành thạo **đồng hồ vạn năng**, đọc datasheet linh kiện

### Mức 2: Cần cho STM32 (1–2 tháng)
- **Điện tử số**: mức logic, 3.3 V so với 5 V (STM32 thường là 3.3 V, chú ý chân chịu 5 V hay không), logic cổng, flip-flop, bộ đếm
- Pull-up/pull-down, open-drain, push-pull; chống dội phím (debounce)
- **Nguồn cấp cho MCU**: tụ lọc/decoupling 100 nF gần chân VDD, LDO, buck converter, nhiễu nguồn
- Giao tiếp: **UART, I2C, SPI, CAN**, mức điện áp, tốc độ, điện trở pull-up của I2C
- **ADC/DAC**: độ phân giải, tần số lấy mẫu, nhiễu lượng tử, điện áp tham chiếu
- **PWM**: tần số, duty cycle, giá trị trung bình, dead-time
- Dùng **oscilloscope** và logic analyzer để xem tín hiệu

### Mức 3: Cho robot (2–3 tháng)
- **Op-amp**: mạch khuếch đại đảo/không đảo, đệm, lọc tích cực, đo dòng bằng shunt
- **Mạch lọc**: thông thấp/cao, tần số cắt, lọc anti-aliasing trước ADC
- **Điều khiển động cơ**: H-bridge, MOSFET driver, diode flyback, EMI, dòng khởi động
- **Nguồn xung (SMPS)**: buck, boost, chọn cuộn cảm, hiệu suất
- **Pin Li-ion/LiPo**: dung lượng, C-rate, BMS, an toàn khi sạc/xả
- **Thiết kế PCB cơ bản** (KiCad): nối đất, đường nguồn, tách mass số/mass công suất, ghép lớp
- Tương thích điện từ (EMC), che chắn, chống nhiễu từ động cơ

---

## 3. Kiến thức Vật lý

### Điện từ học
- Điện trường, từ trường, **lực Lorentz**, cảm ứng điện từ (định luật Faraday, Lenz)
- Đây là nền tảng để hiểu **động cơ**, **encoder từ**, **cảm biến Hall**, và nhiễu điện từ

### Cơ học (rất quan trọng cho robot)
- Động học và động lực học chất điểm, định luật Newton
- **Mô-men lực, mô-men quán tính, chuyển động quay**
- Công, năng lượng, công suất cơ; ma sát; truyền động bánh răng, hiệu suất
- Dao động và cộng hưởng (tránh rung khi điều khiển)
- Cân bằng tĩnh và động (robot hai bánh tự cân bằng, tay máy)

### Nhiệt học
- Tản nhiệt cho MOSFET, driver, bộ nguồn; điện trở nhiệt; sụt áp theo nhiệt độ

### Quang học và sóng (tùy cảm biến)
- Cảm biến hồng ngoại, siêu âm, lidar: nguyên lý thời gian bay (ToF), phản xạ

---

## 4. Toán và Lý thuyết điều khiển

- **Đại số tuyến tính**: ma trận, vector, phép quay (cần cho động học robot và lọc Kalman)
- **Giải tích**: đạo hàm, tích phân (nền tảng của PID), phương trình vi phân
- **Biến đổi Laplace, hàm truyền**, đáp ứng bước, ổn định
- **PID**: P, I, D, chống bão hòa tích phân (anti-windup), cách chỉnh tham số
- **Xử lý tín hiệu**: lấy mẫu, Nyquist, lọc số (trung bình, IIR, FIR), **bộ lọc bổ sung/Kalman** cho IMU
- Xác suất và thống kê cơ bản để hiểu nhiễu cảm biến

---

## 5. Kiến thức riêng về STM32

- **Ngôn ngữ C** vững (con trỏ, struct, bit manipulation, volatile) rồi mới tới C++ nhúng
- Kiến trúc **ARM Cortex-M**: thanh ghi, bộ nhớ, vector ngắt, NVIC, SysTick
- Công cụ: **STM32CubeIDE**, **STM32CubeMX**, thư viện **HAL** và **LL**, debugger ST-Link, SWD
- Ngoại vi theo thứ tự nên học: **GPIO → Timer/PWM → UART → ADC → I2C/SPI → ngắt (EXTI) → DMA → Timer encoder mode → CAN**
- Đọc cho được **Reference Manual** và **Datasheet** của chip bạn dùng (đây là kỹ năng quan trọng nhất)
- Hệ điều hành thời gian thực **FreeRTOS** khi dự án có nhiều tác vụ
- Chiến lược: nên học bằng **board Nucleo** (có ST-Link sẵn) hoặc Blue Pill/Black Pill

---

## 6. Sách đề xuất

### 6.1. Điện – Điện tử

| Sách | Tác giả | Dành cho | Lý do |
|---|---|---|---|
| **Make: Electronics** | Charles Platt | Người mới | Học bằng thí nghiệm thực hành, dễ vào |
| **Practical Electronics for Inventors** | Paul Scherz, Simon Monk | Mới tới trung cấp | Bao quát rộng, giống sổ tay tra cứu |
| **The Art of Electronics** (bản 3) | Paul Horowitz, Winfield Hill | Trung cấp tới nâng cao | Kinh điển, thiên về thiết kế thực tế. Đọc dần, không cần đọc hết |
| **Fundamentals of Electric Circuits** | Alexander, Sadiku | Sinh viên | Giáo trình mạch điện bài bản, nhiều bài tập |
| **Electronic Principles** | Albert Malvino, David Bates | Trung cấp | Giải thích bán dẫn, op-amp rõ ràng |
| **Op Amps for Everyone** | Ron Mancini (Texas Instruments) | Trung cấp | Tài liệu op-amp thực dụng, có bản miễn phí từ TI |
| **Fundamentals of Power Electronics** | Erickson, Maksimović | Nâng cao | Chuyên sâu nguồn xung và điện tử công suất |
| **Electric Motors and Drives** | Austin Hughes | Trung cấp | Giải thích động cơ DC, BLDC, bước dễ hiểu |

### 6.2. Vật lý

| Sách | Tác giả | Lý do |
|---|---|---|
| **Fundamentals of Physics** | Halliday, Resnick, Walker | Giáo trình đại cương chuẩn, đủ cơ và điện từ |
| **Physics for Scientists and Engineers** | Serway, Jewett | Tương tự, hướng kỹ thuật |
| **The Feynman Lectures on Physics** (tập 1, 2) | Richard Feynman | Để hiểu sâu bản chất, đọc bổ sung |

> Nếu bạn đang học ở trường, giáo trình Vật lý đại cương tiếng Việt của trường cũng đủ cho phần nền.

### 6.3. STM32 và hệ thống nhúng

| Sách | Tác giả | Lý do |
|---|---|---|
| **The C Programming Language** | Kernighan, Ritchie | Nền tảng C |
| **Mastering STM32** | Carmine Noviello | Sách chuyên về STM32, dùng CubeMX/HAL, có cả FreeRTOS |
| **The Definitive Guide to ARM Cortex-M3 and Cortex-M4 Processors** | Joseph Yiu | Hiểu kiến trúc lõi Cortex-M |
| **Embedded Systems with ARM Cortex-M Microcontrollers in Assembly Language and C** | Yifeng Zhu | Học thanh ghi và lập trình mức thấp |
| **Making Embedded Systems** | Elecia White | Tư duy thiết kế phần mềm nhúng, rất thực tế |
| **Test Driven Development for Embedded C** | James Grenning | Nâng cao: viết code nhúng dễ kiểm thử |

Ngoài sách: **Reference Manual (RM)**, **Datasheet** và **Application Notes (AN)** của ST là nguồn quan trọng nhất.

### 6.4. Robot và Điều khiển

| Sách | Tác giả | Lý do |
|---|---|---|
| **Feedback Systems: An Introduction for Scientists and Engineers** | Åström, Murray | Nhập môn điều khiển hiện đại, có bản PDF miễn phí từ tác giả |
| **Modern Control Engineering** | Katsuhiko Ogata | Giáo trình điều khiển kinh điển (PID, hàm truyền, ổn định) |
| **Modern Robotics: Mechanics, Planning, and Control** | Kevin Lynch, Frank Park | Động học, động lực học robot, có bản miễn phí và video bài giảng |
| **Introduction to Robotics: Mechanics and Control** | John J. Craig | Giáo trình tay máy nổi tiếng |
| **Signals and Systems** | Oppenheim, Willsky | Nền tảng xử lý tín hiệu |
| **Probabilistic Robotics** | Thrun, Burgard, Fox | Nâng cao: lọc Kalman, định vị, SLAM |

### 6.5. Toán

| Sách | Tác giả | Lý do |
|---|---|---|
| **Introduction to Linear Algebra** | Gilbert Strang | Dễ hiểu, kèm bài giảng MIT OpenCourseWare |
| **Calculus** | James Stewart | Giải tích đại cương |

---

## 7. Lộ trình gợi ý và dự án thực hành

| Giai đoạn | Thời gian | Nội dung | Dự án thực hành |
|---|---|---|---|
| 1 | Tháng 1–2 | Mạch DC, linh kiện cơ bản, C | Nhấp nháy LED, đo bằng đồng hồ, mạch cầu phân áp |
| 2 | Tháng 3–4 | STM32: GPIO, Timer, UART, ADC | Điều khiển độ sáng LED bằng PWM, đọc biến trở bằng ADC, gửi dữ liệu lên máy tính |
| 3 | Tháng 5–6 | I2C/SPI, ngắt, DMA, động cơ | Đọc cảm biến IMU/siêu âm, điều khiển động cơ DC bằng H-bridge |
| 4 | Tháng 7–9 | Encoder, PID, lọc tín hiệu | **Điều khiển tốc độ/vị trí động cơ bằng PID** (dự án quan trọng nhất) |
| 5 | Tháng 10–12 | FreeRTOS, CAN, PCB | Robot hai bánh bám line hoặc tự cân bằng, thiết kế PCB riêng |
| 6 | Sau đó | Động học robot, Kalman, ROS | Tay máy nhiều khớp, robot tự hành |

---

## 8. Tài nguyên miễn phí

- **MIT OpenCourseWare**: Physics (8.01, 8.02), Linear Algebra (18.06), Circuits and Electronics (6.002)
- **Khan Academy**: mạch điện và điện từ cơ bản
- **ST Wiki và ST Community**: tài liệu, ví dụ và diễn đàn STM32
- **Phần mềm mô phỏng**: LTspice (mạch), Proteus/Wokwi (mạch và MCU), KiCad (thiết kế PCB)
- **Video**: kênh tham khảo như GreatScott!, EEVblog (điện tử); Brian Douglas (lý thuyết điều khiển)

---

## 9. Lời khuyên

1. **Đừng cố đọc hết sách trước khi làm.** Học đủ để làm dự án nhỏ, gặp vướng thì quay lại sách.
2. **Mua dụng cụ sớm**: đồng hồ vạn năng, board Nucleo, breadboard, ST-Link, nguồn lab. Oscilloscope/logic analyzer rẻ cũng rất đáng.
3. **Đọc datasheet từ ngày đầu**, đây là thói quen phân biệt người làm thực tế.
4. **Chú ý an toàn**: pin LiPo, nguồn mạng, mạch công suất.
5. **Ghi chép dự án lên repo này** (code, sơ đồ mạch, nhật ký lỗi và cách sửa).
