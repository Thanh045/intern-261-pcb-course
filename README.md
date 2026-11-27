# intern-261-pcb-course-
4-Layer STM32F407 Development Board designed using KiCad 10
# STM32F407 – Bo mạch phát triển PCB 4 lớp

Dự án thiết kế bo mạch phát triển sử dụng vi điều khiển **STM32F407**, được thực hiện bằng phần mềm **KiCad 10** trong khuôn khổ khóa học `intern-261-pcb-course`.

Dự án tập trung vào thiết kế sơ đồ nguyên lý, bố trí linh kiện, đi dây PCB nhiều lớp, phân phối nguồn và tích hợp các module ngoại vi phục vụ ứng dụng nhúng.

## 1. Tổng quan dự án

Bo mạch sử dụng vi điều khiển STM32F407VETx làm bộ xử lý trung tâm, tích hợp mạch nạp và gỡ lỗi ST-Link, kết nối USB, các khối nguồn và nhiều giao tiếp ngoại vi.

**Thông số thiết kế:**

- Vi điều khiển chính: STM32F407VETx
- Số lớp PCB: 4 lớp đồng
- Kích thước PCB: khoảng 109.3 × 81.6 mm
- Phần mềm thiết kế: KiCad 10
- Các đường nguồn chính: USB_5V và các miền nguồn 3.3V
- Giao tiếp nạp và gỡ lỗi: SWD

## 2. Các linh kiện chính

| Linh kiện | Chức năng |
|---|---|
| STM32F407VETx | Vi điều khiển trung tâm |
| STM32F103CBTx | Vi điều khiển trong mạch nạp ST-Link |
| AMS1117-3.3 | Bộ ổn áp 3.3V |
| LD3985M33R | Bộ ổn áp 3.3V |
| FE1.1s | IC điều khiển USB Hub 2.0 |
| CH340C | Chuyển đổi USB sang UART |
| PCF8574AT | IC mở rộng I/O giao tiếp I2C, điều khiển LCD |
| MCP3208 | ADC 12-bit, 8 kênh, giao tiếp SPI |
| LSM6DS3 | Cảm biến gia tốc và con quay hồi chuyển 6 trục |
| SN65HVD230 | Bộ thu phát CAN |
| MCP23017 | IC mở rộng 16 chân GPIO qua I2C |
| 24LC256 | EEPROM giao tiếp I2C |

## 3. Các module ngoại vi

Bo mạch tích hợp các module chức năng sau:

- **USB Hub và USB-UART:** Cung cấp kết nối USB, giao tiếp UART và hỗ trợ kết nối với máy tính.
- **ST-Link / SWD:** Phục vụ nạp chương trình và gỡ lỗi cho STM32F407.
- **IMU:** Đo gia tốc và vận tốc góc thông qua cảm biến LSM6DS3.
- **EEPROM:** Lưu trữ dữ liệu không mất khi ngắt nguồn thông qua giao tiếp I2C.
- **CAN Bus:** Hỗ trợ truyền thông vi sai với các thiết bị CAN bên ngoài.
- **ADC ngoài:** MCP3208 cung cấp 8 kênh đầu vào analog với độ phân giải 12-bit.
- **MicroSD:** Hỗ trợ lưu trữ dữ liệu trên thẻ nhớ thông qua giao tiếp SDIO.
- **LCD 16×2:** Hiển thị thông tin, sử dụng IC PCF8574AT để điều khiển qua I2C.
- **GPIO mở rộng:** MCP23017 cung cấp thêm các chân vào/ra số.
- **LED, Buzzer và nút nhấn:** Cung cấp tín hiệu hiển thị, âm thanh và tương tác với người dùng.

## 4. Kỹ thuật thiết kế PCB

### 4.1. Thiết kế PCB 4 lớp

PCB sử dụng cấu trúc 4 lớp đồng:

| Lớp | Tên lớp |
|---|---|
| Lớp 1 | F.Cu |
| Lớp 2 | In1.Cu |
| Lớp 3 | In2.Cu |
| Lớp 4 | B.Cu |

Việc sử dụng PCB 4 lớp giúp tăng không gian đi dây, hỗ trợ phân phối nguồn và GND, đồng thời thuận tiện hơn trong việc bố trí các module ngoại vi.

### 4.2. Phân phối nguồn

Bo mạch sử dụng các miền nguồn riêng biệt, bao gồm:

- USB_5V
- TARGET_3V3
- STLINK_3V3
- HUB_3V3
- HUB_1V8

Sử dụng copper zone và via để phân phối nguồn đến các khối chức năng. Các miền điện áp được phân biệt theo net nhằm tránh kết nối nhầm giữa các đường nguồn.

### 4.3. Đi dây tín hiệu

Các kỹ thuật được sử dụng:

- Đi dây trên cả F.Cu và B.Cu.
- Sử dụng via để chuyển đổi giữa các lớp đồng.
- Đi dây cho các tín hiệu SWDIO, SWCLK và NRST.
- Kết nối các tín hiệu USB.
- Đi dây các giao tiếp I2C, SPI, UART, SDIO và CAN.
- Ưu tiên đường đi ngắn cho các kết nối thạch anh.

### 4.4. Tụ lọc và nối đất

- Bố trí tụ decoupling gần chân cấp nguồn của IC.
- Sử dụng tụ lọc ở cả hai mặt PCB khi phù hợp với bố trí linh kiện.
- Sử dụng các vùng đồng GND và via để kết nối mass.
- Phân biệt các net nguồn để đảm bảo đúng điện áp cấp cho từng module.

## 5. Cấu trúc thư mục dự án

Dự án bao gồm các file thiết kế sau:

| File | Nội dung |
|---|---|
| `STMF407.kicad_pro` | File cấu hình project KiCad |
| `STMF407.kicad_sch` | Sơ đồ nguyên lý chính |
| `STMF407.kicad_pcb` | Layout PCB 4 lớp |
| `ADC_sch.kicad_sch` | Sơ đồ module ADC |
| `BUZZER_sch.kicad_sch` | Sơ đồ module Buzzer |
| `CAN_sch.kicad_sch` | Sơ đồ module CAN |
| `EEPROM_sch.kicad_sch` | Sơ đồ module EEPROM |
| `GPIO_sch.kicad_sch` | Sơ đồ module GPIO |
| `IMU_sch.kicad_sch` | Sơ đồ module IMU |
| `LCD_sch.kicad_sch` | Sơ đồ module LCD |
| `LED_sch.kicad_sch` | Sơ đồ module LED |
| `MICROSD_sch.kicad_sch` | Sơ đồ module MicroSD |
| `STLINK_V2_1.kicad_sch` | Sơ đồ mạch ST-Link |
| `SWD.kicad_sch` | Sơ đồ giao tiếp SWD |
| `USB_HUB.kicad_sch` | Sơ đồ module USB Hub |

## 6. Hình ảnh thiết kế

### 6.1. Layout PCB

![PCB Layout](images/pcb-layout.png)

### 6.2. Mô hình PCB 3D

![PCB 3D](images/pcb-3d.png)

### 6.3. Sơ đồ nguyên lý

![Schematic](images/schematic.png)

*Các hình ảnh sẽ được hiển thị sau khi tải ảnh tương ứng lên thư mục `images` trong repository.*

## 7. Hướng dẫn mở project

1. Cài đặt KiCad 10.
2. Clone hoặc tải repository về máy.
3. Giữ các file schematic phân cấp trong cùng thư mục.
4. Mở file `STMF407.kicad_pro`.
5. Mở Schematic Editor để xem sơ đồ nguyên lý.
6. Mở PCB Editor để xem thiết kế bo mạch 4 lớp.

## 8. Trạng thái dự án

Dự án bao gồm sơ đồ nguyên lý và thiết kế layout PCB phục vụ quá trình học tập và phát triển phần cứng nhúng.

Các nội dung thiết kế tập trung vào:

- Thiết kế PCB nhiều lớp.
- Tích hợp các module ngoại vi.
- Phân phối nguồn và nối đất.
- Đi dây tín hiệu giữa các khối chức năng.
- Thiết kế mạch nạp và gỡ lỗi vi điều khiển.

Việc sản xuất PCB, lắp ráp linh kiện và kiểm thử phần cứng thực tế chưa được xác nhận trong tài liệu này.

## 9. Công cụ sử dụng

- KiCad 10
- Git và GitHub
- Nền tảng vi điều khiển STM32

---

**Khóa học:** intern-261-pcb-course

**Dự án:** Thiết kế bo mạch phát triển STM32F407 PCB 4 lớp
