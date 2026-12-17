# Gia Phả & Cung Phi

Ứng dụng web tiếng Việt quản lý cây gia phả nhiều thế hệ kết hợp mệnh lý và phong thủy gia trạch tham khảo: ngày giỗ theo Âm lịch Việt Nam, Cung Phi Bát Trạch, Bát Tự, Huyền Không Phi Tinh. Chạy hoàn toàn trong trình duyệt, không cần backend; dữ liệu lưu trong `localStorage` của từng trình duyệt.

> Phong thủy trong ứng dụng là tham khảo văn hóa truyền thống, kèm gợi ý thực tế về ánh sáng, thông gió và công năng kiến trúc.

## Chạy thử

Mở trực tiếp `index.html`, hoặc phục vụ thư mục bằng static server:

```bash
python3 -m http.server 8000
# mở http://localhost:8000
```

Mở lần đầu có sẵn dòng họ mẫu hư cấu 5 đời / 20 thành viên và 2 công trình mẫu.

## Tính năng

- **Gia phả:** cây tương tác pan/zoom, tìm kiếm, lọc đời/chi, thu gọn nhánh, tập trung tổ tiên/hậu duệ, in cây vừa A4 ngang.
- **Thành viên:** ngày sinh/mất Dương hoặc Âm lịch (tháng nhuận, ngày không đầy đủ, khoảng năm), nhiều vợ/chồng theo thứ tự, con nuôi/con riêng, tên húy/tự/hiệu, nơi an táng + hướng mộ, ảnh, nguồn tư liệu + độ tin cậy.
- **Ngày giỗ:** tự sinh theo Âm lịch Việt Nam (UTC+7), chính sách giỗ tháng nhuận riêng từng người, xuất lịch `.ics` nhắc trước 7 ngày và 1 ngày.
- **Nhập/xuất:** JSON, CSV (có file mẫu tiếng Việt), GEDCOM.
- **Cung Phi:** quái số, Đông/Tây tứ mệnh, bảng Du Niên Bát Trạch, cấu hình mốc đổi năm Lập Xuân/Tết.
- **Bát Tự:** 4 trụ (năm đổi tại Lập Xuân, tháng theo 12 tiết), Nạp âm, Ngũ hành, Thập Thần, cấu hình đổi ngày 23h/0h.
- **Nhà & Huyền Không:** nhiều công trình, mặt bằng lưới 9 cung Lạc Thư, tinh bàn Sơn–Hướng–Vận tinh theo 24 sơn, lưu niên, cảnh báo Ngũ Hoàng/Nhị Hắc/Thái Tuế/Tuế Phá/Tam Sát/kiêm hướng, chấm điểm dung hòa, la bàn điện thoại.

## Kiểm chứng thuật toán

Ứng dụng có mục kiểm chứng ngay trong giao diện, 30/30 mốc: Tết 2024/2025, lịch Việt Nam 21/01/1985 = 01/01 Ất Sửu, nhuận tháng 2 năm 2023, Lập Xuân, 6 mốc Cung Phi, Bát Tự trước/sau Lập Xuân, lưu niên 2024–2026, 2 tinh bàn đối chiếu.

## Ghi chú

- Đây là bản đóng gói một file `index.html` chạy ngay, không phải source tách component.
- Dữ liệu dòng họ thật chỉ nằm trong trình duyệt của người dùng; dùng xuất JSON/GEDCOM để sao lưu. Không đưa dữ liệu gia đình thật vào repo công khai.
- Hai tinh bàn đối chiếu là tự tính theo quy ước âm/dương 24 sơn ghi trong app, không trích từ một tài liệu công bố cụ thể.
