# ZVE10-Plugin Installer (bản thử nghiệm)

Công cụ cài [ZVE10-Plugin](https://github.com/nolan2628/ZVE10-Plugin) trên Windows.

**Không chính thức. Bạn tự chịu mọi rủi ro.**

## Yêu cầu
- Sony ZV-E10 đời 1, firmware 2.02 hoặc 2.03 (không hỗ trợ ZV-E10 II)
- Windows 10 bản 2004 trở lên, có Internet, cáp USB truyền dữ liệu

## Cách dùng
Cắm cáp USB vào ZV-E10, trên máy ảnh bật chế độ **Mass Storage**, nếu đã được bật rồi, ZV-E10 sẽ tự động hiển thị mỗi khi cắm cáp USB.

Sau đó, bấm đúp `ZVE10-Plugin-Installer.bat`, chọn **Yes** khi hỏi quyền admin, rồi chọn theo các mục trong menu. Mục 2 chỉ khôi phục **driver trên máy tính**, không gỡ plugin trên máy ảnh. Cách gỡ plugin xem hướng dẫn trên repo [ZVE10-Plugin](https://github.com/nolan2628/ZVE10-Plugin).

Log nằm trong thư mục `ZVE10-Plugin-Installer\logs`. Log có thể chứa tên người dùng Windows, hãy xem lại trước khi gửi.

Plugin được đặt tự nạp mỗi lần bật máy ảnh.

## Cảnh báo

Quét trên virustotal.com, trong 70 engine, duy nhất Microsoft phát cảnh báo `Microsoft Trojan:Win32/Wacatac.B!ml`, có đuôi !ml, tức là do mô hình máy học đoán theo đặc điểm. Kiểu này hay báo nhầm với các exe mới, chưa ký số. Engine báo là của Microsoft nên ZVE10-Plugin Installer có thể bị Defender chặn. Trong tình huống ấy, tạm thời tắt Windows Defender. Nếu chưa yên tâm, có thể lựa chọn cài trong môi trường máy ảo (VMWare, Virtualbox).

## Ghi công
- [ZVE10-Plugin](https://github.com/nolan2628/ZVE10-Plugin) của nolan2628
- [libwdi (Zadig)](https://github.com/pbatard/libwdi) của pbatard
- [UV](https://github.com/astral-sh/uv), [MinGit](https://github.com/git-for-windows/git)
