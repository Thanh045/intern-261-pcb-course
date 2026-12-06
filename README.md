# Bo mạch phát triển STM32F407 – PCB 4 lớp

Dự án thiết kế bo mạch phát triển STM32F407 bằng KiCad 10, thuộc khóa học Intern 261 PCB Course. Bo mạch tích hợp vi điều khiển ARM, mạch nạp và gỡ lỗi, kết nối USB, cảm biến, bộ nhớ và các giao tiếp ngoại vi trên PCB 4 lớp.

## 1. Tổng quan phần cứng

| Chức năng | Linh kiện / phương án triển khai |
| --- | --- |
| Vi điều khiển chính | STM32F407VETx (LQFP-100) |
| Nạp chương trình và gỡ lỗi | Mạch ST-LINK sử dụng STM32F103CBTx, giao tiếp SWD |
| Bộ chia USB | FE1.1s, cổng Mini-USB |
| Chuyển đổi USB sang UART | CH340C |
| Bộ chuyển đổi ADC ngoài | MCP3208, giao tiếp SPI |
| Cảm biến chuyển động | LSM6DS3, giao tiếp I2C |
| Giao tiếp CAN | Bộ thu phát SN65HVD230 |
| Mở rộng GPIO | MCP23017 |
| Giao tiếp LCD | Đầu nối LCD 16 chân, PCF8574AT, biến trở chỉnh độ tương phản |
| Lưu trữ dữ liệu | Khe thẻ MicroSD, giao tiếp SDIO |
| Bộ nhớ EEPROM | 24LC256, giao tiếp I2C |
| Báo hiệu âm thanh | Footprint buzzer SMD, mạch điều khiển MOSFET AO3400A |
| Báo trạng thái và điều khiển | LED và nút nhấn |
| Ổn áp | AMS1117-3.3 và LD3985M33R |
| Nguồn xung nhịp | Hai thạch anh 8 MHz và một thạch anh 12 MHz |

## 2. Thông số thiết kế PCB

| Thông số | Giá trị thiết kế |
| --- | --- |
| Kích thước PCB | 107,5 × 75,325 mm |
| Độ dày PCB danh định | 1,6 mm |
| Số lớp đồng | 4 |
| Vật liệu điện môi | FR-4 (theo cấu hình stackup) |
| Độ dày đồng | 35 µm mỗi lớp (theo cấu hình) |
| Độ rộng đường mạch mặc định / tối thiểu | 0,20 mm |
| Độ rộng đường mạch đã đi | 0,20–0,80 mm |
| Khoảng cách cách ly mặc định của net class | 0,20 mm |
| Khoảng cách từ đồng đến mép PCB | 0,50 mm |
| Đường kính via xuyên lỗ / lỗ khoan | 0,60 / 0,30 mm |
| Số footprint trên PCB | 125 |

### Phân bố các lớp đồng

| Lớp | Chức năng |
| --- | --- |
| F.Cu | Đi dây mặt trên và đổ đồng GND |
| In1.Cu | Đổ đồng GND và đi dây |
| In2.Cu | Phân phối nguồn và đi dây; các vùng USB_5V, TARGET_3V3, HUB_3V3 và STLINK_3V3 |
| B.Cu | Đi dây mặt dưới và đổ đồng GND |

Thiết kế sử dụng các vùng đổ đồng (copper zone) và via xuyên lỗ để phân phối nguồn và GND. Độ rộng đường mạch được tăng ở những vị trí phù hợp. Các thông số trên phản ánh cấu hình thiết kế đã lưu, không phải cam kết về khả năng sản xuất; cần xác nhận stackup thực tế và giới hạn gia công với nhà sản xuất PCB.

## 3. Cấu trúc các file dự án

| File | Nội dung |
| --- | --- |
| `STMF407.kicad_pro` | File dự án KiCad và quy tắc thiết kế |
| `STMF407.kicad_sch` | Schematic chính, vi điều khiển, nguồn và các sơ đồ phân cấp |
| `STMF407.kicad_pcb` | Layout PCB 4 lớp |
| `SWD.kicad_sch` | Mạch nạp và gỡ lỗi |
| `USB_HUB.kicad_sch` | Bộ chia USB và mạch chuyển đổi USB sang UART |
| `ADC_sch.kicad_sch` | Mạch ADC ngoài |
| `IMU_sch.kicad_sch` | Mạch cảm biến chuyển động |
| `CAN_sch.kicad_sch` | Mạch thu phát CAN |
| `GPIO_sch.kicad_sch` | Mạch mở rộng GPIO |
| `LCD_sch.kicad_sch` | Mạch giao tiếp LCD |
| `MICROSD_sch.kicad_sch` | Mạch giao tiếp thẻ MicroSD |
| `EEPROM_sch.kicad_sch` | Mạch giao tiếp EEPROM |
| `LED_sch.kicad_sch` | Mạch LED báo trạng thái |
| `BUZZER_sch.kicad_sch` | Mạch điều khiển buzzer |
| `STLINK_V2_1.kicad_sch` | File schematic bổ sung được lưu trong repository, không được schematic chính tham chiếu dưới dạng sheet |

## 4. Hướng dẫn mở dự án

1. Cài đặt [KiCad 10](https://www.kicad.org/download/) cùng các thư viện symbol và footprint tiêu chuẩn.
2. Tải repository về máy bằng Git:

   ```bash
   git clone https://github.com/Thanh045/intern-261-pcb-course.git
   cd intern-261-pcb-course
   ```

3. Mở file `STMF407.kicad_pro` bằng KiCad.
4. Mở Schematic Editor để xem sơ đồ nguyên lý phân cấp.
5. Mở PCB Editor để xem layout, các đường mạch, vùng đổ đồng và stackup. Nhấn `Alt+3` để xem mô hình PCB 3D.

## 5. Tiến độ thiết kế và kiểm tra

Sơ đồ nguyên lý và layout PCB 4 lớp đã được hoàn thành. Dự án đã thực hiện kiểm tra quy tắc thiết kế (DRC) và kiểm tra đồng bộ giữa sơ đồ nguyên lý và PCB (Schematic Parity).

### Kết quả kiểm tra

Theo kết quả kiểm tra của tác giả:

| Hạng mục kiểm tra | Kết quả |
| --- | --- |
| Errors (lỗi) | 0 |
| Unconnected Items (kết nối còn thiếu) | 0 |
| Schematic Parity (đồng bộ schematic và PCB) | Đã kiểm tra |
| Warnings (cảnh báo) | 192 – liên quan đến Silkscreen |

Các cảnh báo còn lại liên quan đến lớp chữ và hình in trên PCB (Silkscreen), không phải lỗi kết nối điện. Cần rà soát khả năng đọc ký hiệu linh kiện và các nội dung in trước khi sản xuất.

### Các công việc cần thực hiện trước khi sản xuất

- Rà soát các cảnh báo Silkscreen còn lại và kiểm tra lại ERC/DRC nếu có thay đổi thiết kế.
- Đối chiếu footprint linh kiện, vị trí đầu nối, khả năng chịu dòng của đường nguồn và trở kháng vi sai USB với stackup sản xuất đã chọn.
- Xuất và kiểm tra file Gerber, file khoan; chuẩn bị danh sách linh kiện (BOM) và file tọa độ linh kiện nếu cần lắp ráp.

Bản dự án được cung cấp chưa bao gồm kết quả gia công, lắp ráp, firmware hoặc thử nghiệm phần cứng. Khả năng hoạt động thực tế của bo mạch vẫn chưa được xác nhận.

## 6. Tác giả

[Thanh045](https://github.com/Thanh045) — Intern 261 PCB Course.
