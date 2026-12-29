# Hướng dẫn sử dụng CanMaxter

[Trang chính](../README.md) · [English](user-guide.en.md) · [Tải bộ cài](https://github.com/DOANNGOCHOANG/Can-Maxter/releases/latest)

Hướng dẫn áp dụng cho CanMaxter v1.0.0. Tên nút và menu giữ theo giao diện tiếng Anh để dễ tìm. Các sơ đồ dùng dữ liệu ví dụ để minh họa cách thao tác.

- [Cài đặt và chạy mô phỏng](#cài-đặt-và-chạy-mô-phỏng)
- [Kết nối thiết bị thật và đọc CAN Trace](#kết-nối-thiết-bị-thật-và-đọc-can-trace)
- [Import DBC và xem signal](#import-dbc-và-xem-signal)
- [Gửi bản tin đơn và bản tin định kỳ](#gửi-bản-tin-đơn-và-bản-tin-định-kỳ)
- [Chẩn đoán UDS](#chẩn-đoán-uds)
- [Ghi log, phát lại và vẽ đồ thị](#ghi-log-phát-lại-và-vẽ-đồ-thị)
- [Theo dõi thay đổi với View Bus](#theo-dõi-thay-đổi-với-view-bus)
- [Lưu project, chỉnh giao diện và kích hoạt](#lưu-project-chỉnh-giao-diện-và-kích-hoạt)
- [Xử lý lỗi thường gặp](#xử-lý-lỗi-thường-gặp)

## Cài đặt và chạy mô phỏng

Tải **CanMaxter-Setup-x64.exe** dành cho Windows x64 từ Releases và chạy bộ cài. Bộ cài đã có .NET runtime mà ứng dụng cần. Cài driver của hãng nếu sử dụng thiết bị CAN thật. Chế độ mô phỏng tích hợp chạy được khi chưa có phần cứng.

1. Mở **System → System Settings**, bật **Simulation channels** rồi bấm **Apply**.
2. Mở **Hardware Configuration**. Bật **SIM A** để thử Classical CAN hoặc **SIM B** để thử CAN FD. Bấm **Apply**.
3. Bấm **Connect** trên thanh công cụ. Trong **CAN Trace**, bấm **Start SIM Traffic**. Chọn **Append** để xem luồng frame, hoặc **Overwrite** để giữ frame mới nhất của từng bản tin.
4. Để thử gửi trên SIM A, mở **Transmit** và chọn kênh SIM A đã kết nối. Chọn ID chuẩn `321`, Classical CAN, nhập data `D2 04 01 00 00 00 00 00` và bấm **Send**. Tìm dòng TX có ID `321` trong **CAN Trace**.

![Sơ đồ cấu hình kênh, kết nối và quan sát lưu lượng CAN](images/workspace.png)

## Kết nối thiết bị thật và đọc CAN Trace

1. Kết nối PEAK PCAN-USB, Kvaser hoặc Vector và cài driver của hãng. Mở **Hardware Configuration → Scan Hardware**, rồi bật các kênh cần dùng.
2. Chọn **Classical CAN** hoặc **CAN FD**. Đặt nominal bit rate đúng với mạng. Với FD, cấu hình thêm timing cho pha dữ liệu. Có thể chọn preset hoặc nhập CAN clock, BRP, TSEG1, TSEG2 và SJW theo cấu hình của mạng.
3. Bật **Listen-only Mode** nếu chỉ cần nghe. Kênh ở chế độ này nhận dữ liệu, không phát hoặc ACK. Bấm **Apply** rồi **Connect**. Bấm **Disconnect** trước khi sửa cấu hình của kênh đang hoạt động.

Thiết bị PEAK được hiển thị theo **Device ID và cổng**. Nếu hai thiết bị trùng Device ID, đặt ID khác nhau bằng phần mềm PEAK rồi quét lại. Tên kênh Vector có model, số serial và cổng. Ô trạng thái phía trên hiển thị trạng thái controller, tải bus ước tính và số frame mỗi giây. Khi thấy **Error Active**, kiểm tra thêm CAN Trace để biết bus đã có lưu lượng hay chưa.

| Chế độ CAN Trace | Cách sử dụng |
| --- | --- |
| **Append** | Xem từng frame theo thứ tự ghi nhận. |
| **Overwrite** | Giữ frame mới nhất cho mỗi kênh, chiều TX/RX, CAN ID và loại frame. |
| **Absolute Time** | Xem giờ máy tính khi ghi nhận frame. |
| **Cycle Time** | Xem khoảng thời gian từ frame trước của cùng bản tin. |
| **Delta Time** | Xem khoảng thời gian từ frame được ghi nhận liền trước. |
| **Pause / Resume** | Dừng cập nhật trên màn hình. Ứng dụng vẫn thu frame vào bộ đệm. |
| **Frame Details** | Xem dữ liệu và các signal giải mã từ frame đang chọn. |

Có thể lọc theo kênh, TX/RX, loại frame, dạng ID và cặp ID/mask. Ví dụ, ID chuẩn `100` với mask `700` hiển thị dải hex `100`–`1FF`. Bấm **Reset Filter** để xem lại toàn bộ. Với bus có nhiều lưu lượng, dùng **System Settings** để chỉnh bộ đệm Trace, hàng đợi nhận và chu kỳ cập nhật màn hình.

## Import DBC và xem signal

1. Trong **DBC**, chọn kênh rồi bấm **Import DBC**. Lặp lại với các mạng dùng DBC khác nhau. Kênh chưa có DBC riêng sẽ dùng DBC trong **All Channels** nếu đã import file chung.
2. Tìm theo tên bản tin, CAN ID hoặc tên signal. Xem **Cycle Time** từ `GenMsgCycleTime`, đơn vị vật lý và các tên trạng thái nếu DBC có định nghĩa. **Remove DBC** gỡ file ở phạm vi kênh đang chọn.
3. Sau khi import, **CAN Trace** chuyển sang **Overwrite** và hiển thị tên bản tin. Trong chế độ **Messages**, nhấp đúp vào dòng đã giải mã để mở cửa sổ signal cập nhật trực tiếp.
4. Trong chế độ **Signals**, bấm **Select Signals…**. Mở rộng một bản tin để chọn từng signal, chọn cả bản tin hoặc chọn toàn bộ. Dòng signal chỉ xuất hiện khi có dữ liệu TX hoặc RX tương ứng. Vị trí dòng được giữ khi giá trị cập nhật.
5. Trong **Cycle Times**, so chu kỳ RX đo được với các chu kỳ trong DBC. Theo dõi bản tin đến nhanh, chậm, bị mất hoặc chưa từng xuất hiện. Mức dung sai chỉnh trong **System Settings**.

CAN ID, dạng ID, loại frame và chiều dài dữ liệu phải khớp với DBC. Nếu file có `VAL_`, ứng dụng có thể hiện tên trạng thái kèm giá trị. Với bản tin multiplexed, giá trị của multiplexer quyết định signal nào đang hoạt động.

![Sơ đồ dùng DBC theo kênh để giải mã byte CAN thành giá trị signal](images/dbc-signals.png)

### Thử với một DBC mẫu trên SIM A

Lưu đoạn sau thành `CanMaxterDemo.dbc` và import cho **SIM A**. Gửi `D2 04 01 00 00 00 00 00` với ID chuẩn `321` trên Classical CAN. Trong DBC, ID `801` ở hệ thập phân tương ứng với `321` hệ hex.

```dbc
VERSION "CanMaxter demonstration"

NS_ :
BS_:
BU_: Demo Tester

BO_ 801 DemoStatus: 8 Demo
 SG_ Speed : 0|16@1+ (0.01,0) [0|655.35] "km/h" Tester
 SG_ Lamp : 16|1@1+ (1,0) [0|1] "" Tester

BA_DEF_ BO_ "GenMsgCycleTime" INT 0 10000;
BA_ "GenMsgCycleTime" BO_ 801 100;
VAL_ 801 Lamp 0 "Off" 1 "On";
```

Kết quả dự kiến là `Speed = 12.34 km/h` và `Lamp = 1 (On)`. Gửi tiếp `E8 03 00 00 00 00 00 00` trên cùng ID để quan sát `Speed = 10 km/h` và `Lamp = 0 (Off)`.

## Gửi bản tin đơn và bản tin định kỳ

### Gửi một lần

1. Mở **Transmit**, chọn kênh TX đã kết nối, rồi chọn ID chuẩn 11 bit hoặc ID mở rộng 29 bit. Nhập ID và dữ liệu theo hex. Chọn Classical CAN, CAN FD hoặc remote frame Classical CAN theo mục đích.
2. Với FD, bật **BRS** nếu mạng dùng tốc độ riêng ở pha dữ liệu. **DLC Padding** chèn byte `00` đến chiều dài FD hợp lệ kế tiếp. Remote frame có DLC và không mang payload.
3. Bấm **Send** để gửi, hoặc **Add to List** để giữ bản tin trong danh sách. Nút **Send** trên dòng gửi lại một lần. Dùng **Edit** và **Update** để sửa. Chọn dòng và nhấn **Delete** khi danh sách đang có focus để xóa.
4. Để gửi theo signal, bấm **DBC Message…** sau khi chọn kênh TX, hoặc mở **DBC** rồi bấm **Load into Transmit** từ bản tin đã chọn. Để gửi lại frame trong Trace, dùng **Frame Details → Load into Transmit**. Kiểm tra kênh và dữ liệu trước khi gửi.

### Gửi theo chu kỳ

1. Mở **Cyclic Transmit**, nhập kênh, frame và chu kỳ theo ms. Có thể dùng **Load into Cyclic** từ tab DBC để lấy bản tin và `GenMsgCycleTime` nếu có. Chu kỳ vẫn sửa được.
2. Bấm **Add** để thêm vào danh sách, hoặc **Add and Start** để bắt đầu phát ngay. Dùng **Start**, **Stop** hoặc **Stop All** để điều khiển. Chọn dòng và nhấn **Delete** để dừng và xóa bản tin đó.
3. Với bản tin DBC, mở **Signals…**, chỉnh giá trị vật lý rồi bấm **Apply**. Nếu bản tin đang chạy, bản tin phát tiếp theo sẽ dùng giá trị đã áp dụng. Counter và CRC được tính tự động nên không chỉnh như signal thông thường.
4. Dùng **Name** cho tên tự đặt và **Message** cho tên từ DBC. Nhấp đúp ô **Name** hoặc nhấn **F2** để đổi tên. Nhấp đúp dòng bản tin để mở trình chỉnh sửa.

**Rolling counter và CRC-8.** Với layout 8 byte, đặt **Start Bit `8`, Length `4`, Max `15`**, và chọn **Data Byte `0`** cho CRC-8. Bốn bit thấp của byte thứ hai đếm từ `0` đến `15` rồi quay về `0`. CRC tính trên bảy byte dữ liệu còn lại theo thứ tự. Chọn **SAE J1850**, **AUTOSAR** hoặc **SMBUS** theo yêu cầu của bên nhận. Phạm vi tính không gồm CAN ID và Data ID bổ sung. Preset **AUTOSAR** đặt tham số tính CRC. Kiểm tra đặc tả ECU nếu giao thức yêu cầu thêm trường E2E.

Khi nạp từ DBC, ứng dụng có thể nhận vị trí counter/CRC theo tên signal. Kiểm tra lại thuật toán trước khi phát. Counter và CRC cần license. Các dòng cyclic mở từ project ở trạng thái dừng.

## Chẩn đoán UDS

1. Mở **UDS** và chọn kênh đã kết nối. Đặt **Addressing**, **TX ID** của yêu cầu và **RX ID** của phản hồi theo ECU. Các kiểu địa chỉ gồm Normal, Normal Fixed, Extended và Mixed. Nhập trường địa chỉ bổ sung khi kiểu đã chọn yêu cầu.
2. Chọn định dạng frame. Đặt padding, **P2** và **P2\*** theo ECU. Với FD, kiểm tra **TX_DL** theo byte và **BRS**. P2 là thời gian chờ phản hồi đầu. P2\* áp dụng sau NRC `78` (Response Pending).
3. Nhập payload từ SID rồi bấm **Send Request**. Với yêu cầu `10 03`, nhập `10 03`. Lớp ISO-TP tự thêm header frame. Trên SIM A, thử **Normal 11-bit**, TX `7E0`, RX `7E8` và `10 03`. Phản hồi dương bắt đầu bằng `50 03`. Có thể thử `22 F1 90` để đọc VIN mô phỏng.
4. **ISO-TP Trace** hiện các frame TX/RX và loại frame trong phiên. **Diagnostic Response** hiện payload sau khi ráp frame. Phản hồi dương có màu xanh, phản hồi âm có màu đỏ kèm **NRC** và ý nghĩa.

| Loại frame ISO-TP | Ý nghĩa |
| --- | --- |
| **SF** | Single Frame, toàn bộ payload nằm trong một frame. |
| **FF** | First Frame, frame đầu của payload nhiều frame. |
| **CF** | Consecutive Frame, mang phần dữ liệu tiếp theo. |
| **FC** | Flow Control, chỉ dẫn cho phía gửi khi truyền nhiều frame. |

**Common Requests** có đọc/xóa DTC, đọc/ghi DID và Routine Control. **Tester Present** gửi `3E 00` một lần hoặc lặp theo chu kỳ đã nhập. Bấm **Stop Cyclic** khi kết thúc. Xóa DTC và ghi dữ liệu có thể thay đổi trạng thái ECU. Kiểm tra kênh và payload trước khi thao tác. Khi cần nạp firmware, dùng quy trình do nhà cung cấp ECU hỗ trợ.

**Security Access** dùng kênh, kiểu địa chỉ, định dạng frame và timeout đang cấu hình trong UDS. Mở **Security Access Configuration** và nhập level theo tài liệu hãng. Khi dùng kênh thật, chọn DLL Vector Seed & Key do bên có thẩm quyền cung cấp. Nhập variant nếu DLL yêu cầu. Bấm **Apply** rồi **Run Security Access** trên ECU bạn được phép thao tác. Hỗ trợ DLL 32 bit và 64 bit. Kênh mô phỏng có thể thử quy trình này mà không cần DLL. Chức năng tự động cần license.

![Sơ đồ thiết lập UDS, trace ISO-TP và phản hồi dương hoặc âm](images/uds.png)

## Ghi log, phát lại và vẽ đồ thị

| Công việc | Thao tác |
| --- | --- |
| Ghi lưu lượng mới | Trong **CAN Trace**, chọn một kênh hoặc tất cả, rồi bấm **Start Logging**. Chọn nơi lưu và định dạng trước khi bắt đầu. **CSV** là mặc định, có thể chọn **BLF** hoặc **ASC**. Bấm **Stop Logging** để kết thúc. |
| Xuất Trace hiện tại | Bấm **Export…** trong **CAN Trace** để lưu dữ liệu tương ứng với kiểu hiển thị và bộ lọc đang dùng. |
| Xem log offline | Mở **Log Replay → Open Log…**, chọn CSV, BLF hoặc ASC, rồi lọc theo kênh, TX/RX hoặc CAN ID. Chọn DBC cho các kênh trong log nếu cần giải mã. |
| Phát lại | Ở **Replay to Bus**, ánh xạ kênh trong log sang kênh đích đã kết nối và cho phép TX. Chọn tốc độ, **Repeat** hoặc **Start at Selected Frame** nếu cần. Bấm **Start Replay**, rồi **Stop** khi xong. Có thể bắt đầu trên kênh mô phỏng hoặc bus kiểm thử riêng. |
| Vẽ signal | Trong **Graph**, chọn kênh trực tiếp hoặc kênh từ log đang mở, rồi bấm **Select Signals…**. Vẽ tối đa tám signal, phóng to, so sánh bằng các công cụ trên đồ thị hoặc xuất CSV. Graph cần license. |

## Theo dõi thay đổi với View Bus

1. Mở **View → View Bus**, rồi bấm **Config**. Chọn kênh và chiều RX, TX hoặc cả hai. Dùng **All CAN Frames** hoặc **Selected DBC Messages**. Với lựa chọn thứ hai, tích từng bản tin hoặc **All**.
2. Chọn **Capture Window** với số giây mong muốn, hoặc **First Frame**. Nếu bật **Auto Detect Counter / CRC**, phải dùng **Capture Window**. Mặc định là **2 giây**. Với bản tin có chu kỳ khoảng 1 giây, tăng cửa sổ để hệ thống quan sát nhiều lần lặp. Kết quả nhận diện phụ thuộc vào mẫu dữ liệu thu được.
3. Bấm **Start**. Có thể bật trước khi bus bắt đầu phát. Cửa sổ lấy mẫu tính từ frame đầu tiên qua bộ lọc kênh, chiều và bản tin. Phần **Start** ghi mẫu ban đầu cùng thời điểm, ID, tên, payload, loại bản tin, chu kỳ, counter và loại CRC nếu xác định được.
4. Phần **Continuous** nối thêm dòng khi có bản tin mới hoặc giá trị thay đổi. Ứng dụng ghi signal vật lý nếu giải mã được bằng DBC, hoặc ghi các byte thay đổi. Counter và CRC đã nhận diện được loại khỏi phép so sánh thay đổi.
5. Bấm **Stop**, rồi **Export** để lưu hai phần vào file `.txt`. Bắt đầu phiên mới sẽ xóa kết quả phiên trước trên màn hình, nên xuất file trước nếu muốn giữ. Cấu hình và kết quả của View Bus nằm ngoài project. Nút **Start** cần license.

![Sơ đồ View Bus lấy mẫu từ frame hợp lệ đầu tiên và nối thêm các thay đổi](images/view-bus.png)

## Lưu project, chỉnh giao diện và kích hoạt

- Dùng **File → Save** hoặc **Save As** để lưu project `.cm`. File chứa cấu hình kênh, danh sách Transmit và Cyclic, bản sao DBC, signal đã chọn, cấu hình UDS và Security Access, tùy chọn Trace, tham chiếu Log Replay và bố cục dock. Giữ các file log gốc nếu chuyển project sang máy khác. Ứng dụng vẫn mở được `.pcanproj` cũ.
- Dùng **View** để bật hoặc ẩn các khung. Kéo tab để đổi vị trí hoặc tách thành cửa sổ, kéo thanh chia để đổi kích thước. Dùng **System → Reset Window Layout** để về bố cục mặc định. **System Settings** có tùy chọn theme, tỉ lệ, cỡ chữ và bộ đệm. Chế độ có license có thể nạp project dùng lần trước lúc mở app. Các kênh và bản tin cyclic chờ người dùng bắt đầu.
- Mở **Help → Keyboard Shortcuts** (`F1`) để xem danh sách đầy đủ. `Ctrl+H` mở Hardware Configuration, `Ctrl+Shift+C` kết nối, `Ctrl+Shift+D` ngắt kết nối, `Ctrl+F6` và `Ctrl+Shift+F6` chuyển tab. `Delete` xóa dòng đang chọn khi danh sách Transmit hoặc Cyclic Transmit có focus. `F5` thực hiện hành động theo tab đang mở.
- Để kích hoạt, sao chép **CPU ID** từ **System → System Settings → License**, gửi đến **culun000@gmail.com** rồi nhập mã nhận được vào **License Code**. Mã được lưu trên máy. Mã dùng thử mở toàn bộ tính năng trong **14 ngày** kể từ lần kích hoạt đầu tiên. Chế độ giới hạn kết nối được một kênh và mở được project có sẵn. Lưu project, Graph, nút Start của View Bus, Security Access tự động và counter/CRC trong Cyclic cần license.

## Xử lý lỗi thường gặp

| Hiện tượng | Cách kiểm tra |
| --- | --- |
| Không thấy kênh | Cài driver, cắm lại thiết bị và bấm **Scan Hardware**. Nếu cần SIM, bật **Simulation channels**. |
| Không nhận được CAN FD | Chọn CAN FD ở cấu hình kênh, xác nhận thiết bị có hỗ trợ FD và kiểm tra timing nominal/data, dây và termination. Bỏ bộ lọc Trace và so sánh với công cụ hãng trên đúng kênh. |
| Error Passive hoặc Bus Off | Kiểm tra dây, termination, bit timing và node đang ACK trên bus. Xử lý nguyên nhân rồi kết nối lại. |
| Không gửi được | Xác nhận kênh đã kết nối, kiểm tra **Listen-only Mode**, và xem có bản tin cyclic đang dùng cùng ID hay không. |
| UDS timeout | Xem frame TX/RX trong **CAN Trace**. So TX ID, RX ID, dạng ID, kiểu địa chỉ, padding và chiều dài frame với cấu hình đã hoạt động. Nếu ECU cần đủ 8 byte với padding `00`, đặt **Padding** là `00`. Chỉnh P2 sau khi đã xác nhận có phản hồi từ ECU. |
| Thiếu signal | Kiểm tra DBC của đúng kênh, CAN ID, định dạng Classical/FD, chiều dài payload, lựa chọn signal và multiplexer. |
| Trace báo rớt frame | Tăng hàng đợi nhận hoặc chỉnh chu kỳ làm mới trong **System Settings**. Kết nối lại sau khi đổi hàng đợi nhận. |
| View Bus vẫn chờ | Kiểm tra kênh, chiều, lưu lượng đang đến và bộ lọc các bản tin DBC đã chọn. |
