# CanMaxter

[Download for Windows x64](https://github.com/DOANNGOCHOANG/Can-Maxter/releases/latest) · [English user guide](docs/user-guide.en.md) · [Hướng dẫn tiếng Việt](docs/user-guide.vi.md)

CanMaxter is a Windows application for sending, capturing, decoding, and replaying Classical CAN and CAN FD traffic. It supports PEAK PCAN-USB, Kvaser, and Vector interfaces, with built-in simulation for practice without an adapter.

CanMaxter là ứng dụng Windows để gửi, thu, giải mã và phát lại bản tin Classical CAN và CAN FD. Ứng dụng hỗ trợ thiết bị PEAK PCAN-USB, Kvaser và Vector, với chế độ mô phỏng để thực hành khi chưa có thiết bị thật.

![Illustrated workflow from hardware or simulation through CAN Trace to DBC, UDS, and logs](docs/images/workspace.png)

## Features · Tính năng

| Feature | English | Tiếng Việt |
| --- | --- | --- |
| Hardware and simulation | Configure multiple channels, bit timing, CAN FD and listen-only mode. See bus state, load and frames per second. Try SIM A or SIM B without hardware. | Cấu hình nhiều kênh, bit timing, CAN FD và chế độ chỉ nghe. Xem trạng thái bus, tải bus và số frame mỗi giây. Thử SIM A hoặc SIM B khi chưa có phần cứng. |
| CAN Trace | Watch TX/RX frames in Append or Overwrite, filter traffic, and view absolute time, message period or the delta between frames. | Xem TX/RX theo Append hoặc Overwrite, lọc bản tin và hiển thị thời gian tuyệt đối, chu kỳ bản tin hoặc khoảng cách giữa hai frame. |
| DBC and signals | Import a DBC per channel or set a shared fallback. Decode live TX/RX signals, inspect messages, encode physical values for transmission, and check message periods defined in the DBC. | Import DBC riêng theo kênh hoặc dùng DBC chung. Giải mã signal TX/RX, xem chi tiết bản tin, mã hóa giá trị vật lý khi gửi và kiểm tra chu kỳ theo DBC. |
| Transmit and Cyclic Transmit | Send a raw or DBC-defined frame once, or schedule periodic messages with configurable rolling counters and CRC-8. | Gửi một frame raw hoặc theo DBC, hoặc phát định kỳ với rolling counter và CRC-8 tùy cấu hình. |
| UDS diagnostics | Send UDS requests over ISO-TP, inspect SF/FF/CF/FC frames and decoded responses, and run Tester Present. Licensed Security Access uses the ECU supplier’s supported DLL. | Gửi yêu cầu UDS qua ISO-TP, xem frame SF/FF/CF/FC và nội dung phản hồi, dùng Tester Present. Security Access có license sử dụng DLL được nhà cung cấp ECU hỗ trợ. |
| Logs and Graph | Capture and export CSV, BLF, or ASC. Inspect logs offline, replay selected traffic, or graph live and recorded DBC signals. | Ghi và xuất CSV, BLF hoặc ASC, đọc log offline hoặc phát lại dữ liệu đã lọc. Vẽ signal DBC trực tiếp hoặc từ log. |
| View Bus | Capture a baseline and append new or changed values. Identify rolling counters and CRC fields and export a change log to TXT. | Ghi trạng thái ban đầu, sau đó nối thêm signal hoặc byte mới và thay đổi. Nhận diện rolling counter, CRC và xuất nhật ký TXT. |
| Projects and workspace | Save a `.cm` project with channels, DBCs, transmit lists, UDS settings, and dock layout. Restore panes from **View**. | Lưu project `.cm` gồm kênh, DBC, danh sách gửi, cấu hình UDS và bố cục dock. Mở lại các khung từ **View**. |

## Start here · Bắt đầu

1. Download and run **CanMaxter-Setup-x64.exe** from Releases. / Tải và chạy **CanMaxter-Setup-x64.exe** từ Releases.
2. For simulation, open **System → System Settings → Simulation channels** and click **Apply**. For hardware, install the interface vendor’s driver. / Để mô phỏng, bật **Simulation channels** rồi bấm **Apply**. Nếu dùng thiết bị thật, cài driver của hãng.
3. Open **Hardware Configuration**, enable the channel, click **Apply**, and then click **Connect** in the main window. / Mở **Hardware Configuration**, bật kênh, bấm **Apply** rồi bấm **Connect** ở cửa sổ chính.
4. For simulation, click **Start SIM Traffic** in **CAN Trace**. / Nếu đang mô phỏng, bấm **Start SIM Traffic** trong **CAN Trace**.

For license requests, copy the **CPU ID** from **System → System Settings → License** and email **culun000@gmail.com**. A trial code unlocks all features for 14 days after first activation on the PC. A small contribution for coffee is optional.

Để xin mã license, sao chép **CPU ID** trong **System → System Settings → License** rồi gửi tới **culun000@gmail.com**. Mã dùng thử mở toàn bộ tính năng trong 14 ngày kể từ lần kích hoạt đầu tiên trên máy. Ủng hộ một ly cà phê là tùy tâm.
