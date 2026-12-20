# Bypasser 1.6 cho Windows x64

Thoát Bypasser bản cũ, giải nén rồi mở **Bypasser.exe**. Có thể đưa riêng EXE ra Desktop. Biểu tượng được nhúng sẵn dựa trên logo B màu xanh và xanh đậm.

- **Ctrl + Shift + Z** chuyển WS1/WS2. Terminal giữ nguyên một dòng nhập lệnh.
- **Ctrl + Shift + 1 / 2** tạm ẩn các cửa sổ đang có ở WS1 hoặc WS2. Workspace vẫn dùng được.
- Gõ **restore1** hoặc **restore2** rồi Enter để hiện lại các cửa sổ đã dọn và sang workspace tương ứng. Hai lệnh này được ẩn khỏi menu tiếng Anh.
- Gõ **exit**, bấm **Ctrl + C** trong terminal hoặc đóng cửa sổ console để thoát bình thường. Bypasser hiện lại các cửa sổ đang ẩn và gửi yêu cầu đóng cửa sổ chính ở workspace kia, giữ cửa sổ của workspace hiện tại. Ứng dụng có thể hỏi lưu, từ chối đóng hoặc thu xuống khay. Bypasser không xóa tệp, lịch sử, hồ sơ ứng dụng hoặc buộc dừng tiến trình.

Nếu Bypasser bị dừng đột ngột, tiến trình phục hồi cố hiện lại các cửa sổ để giữ công việc. Nếu cả hai tiến trình bị dừng, chạy `Bypasser.exe --recover` trong cùng phiên Windows.

Bypasser chia cửa sổ trên desktop Windows hiện tại thành hai nhóm. Tệp, clipboard và âm thanh dùng chung. Những cửa sổ đang hiện lúc khởi động vào WS1, còn WS2 bắt đầu trống. EXE chưa ký số.

Để tự biên dịch, dùng build.cmd cùng Visual Studio 2022, Windows SDK và CMake.
