# LAB 6: AN TOÀN MẠNG VÀ GIÁM SÁT HỆ THỐNG

- **Học phần:** Thực hành Bảo mật thông tin nâng cao
- **Sinh viên thực hiện:** Võ Anh Kiệt
- **MSSV:** 1150080143
- **Lớp:** 11_ĐH_CNPM2
- **Link youtube:** https://youtu.be/tkjfBzf6HO4
- **Môi trường thực hành:** Windows 10/11, Python 3.12+ (3.14), Visual Studio Code, Npcap

---

## 1. Mục tiêu bài thực hành

Sử dụng Python để xây dựng dịch vụ HTTP Web Server, khảo sát và phân tích các giao thức mạng tầng liên kết/mạng/giao vận (**ARP, TCP, ICMP**), kiểm tra trạng thái cổng TCP, giám sát tài nguyên hệ thống theo thời gian thực và xây dựng cơ chế gửi cảnh báo qua Telegram Bot API (kèm kịch bản kiểm thử ngoại tuyến).

---

## 2. Cấu trúc thư mục mã nguồn

```text
Lab06/
├── requirements.txt             # Danh sách thư viện phụ thuộc (scapy, requests, psutil, python-telegram-bot)
├── hello.py                     # Chương trình kiểm tra nhập/xuất cơ bản
├── python_co_ban.py             # Ôn tập biến, điều kiện, vòng lặp, hàm, từ điển và ngoại lệ
├── kiem_tra_moi_truong.py       # Kiểm tra phiên bản Python, 4 thư viện, driver Npcap và card Loopback
├── webserver/                   # Bài 01: Xây dựng Web Server qua 3 bậc
│   ├── webserver_b1.py          # Bậc 1: Máy chủ HTTP trả văn bản thuần túy (HTTP 200)
│   ├── webserver.py             # Bậc 2: Phân nhánh đường dẫn (/, /admin) và phân biệt mã HTTP 200/404
│   ├── webserver-html.py        # Bậc 3: Đọc và phục vụ tệp HTML tĩnh (UTF-8)
│   ├── index.html               # Giao diện trang chủ
│   └── admin.html               # Giao diện trang quản trị (thử nghiệm)
├── netscanner/                  # Bài 02: Đối chiếu IP và MAC của gateway
│   └── network_scanner.py       # Gửi ARP request tới gateway trên mạng riêng và đối chiếu arp -a
├── netcapture/                  # Bài 03: Bắt gói TCP trên giao diện Loopback
│   └── network_capture.py       # Bắt gói TCP trên 127.0.0.1, phân tích cổng nguồn/đích và cờ S/SA/A/PA
├── portscanner/                 # Bài 04: Kiểm tra trạng thái cổng TCP
│   └── port_scanner.py          # Kiểm tra trạng thái OPEN, CLOSED (refused), UNKNOWN trên 127.0.0.1
├── icmp/                        # Bài 05: Quan sát Ping và chỉnh sửa bản sao ICMP ngoại tuyến
│   ├── icmp_listen.py           # Bắt cặp Echo Request (Type 8) / Echo Reply (Type 0) và lưu PCAP gốc
│   └── icmp_change.py           # Đọc gói gốc, sửa payload trên bản sao, tính lại len & checksum (không phát lên mạng)
├── monitor/                     # Bài 06: Giám sát hệ thống và gửi thông báo
│   ├── monitor_b1.py            # Đo nhanh mức sử dụng CPU và RAM
│   ├── monitor.py               # Thu thập CPU, RAM, OS, Python, Disk, Network, Processes (3 mẫu) và ghi log
│   ├── get_chat_id.py           # Lấy Chat ID từ cập nhật Telegram bằng token nhập ẩn (getpass)
│   ├── send_test.py             # Gửi tin nhắn thử nghiệm tới Telegram
│   ├── monitor-bot.py           # Gửi định kỳ 3 mẫu CPU/RAM qua Telegram
│   ├── monitor-bot-offline.py   # Tạo bản tin giám sát cục bộ ngoại tuyến (không gọi API Telegram)
│   └── monitor-bot-disk.py      # Bản mở rộng bổ sung thông số phần trăm sử dụng ổ đĩa (Disk)
└── mo_rong/                     # Phần 2: Bài tập mở rộng
    └── port_gui.py              # Giao diện đồ họa Tkinter kiểm tra trạng thái các cổng trên 127.0.0.1
