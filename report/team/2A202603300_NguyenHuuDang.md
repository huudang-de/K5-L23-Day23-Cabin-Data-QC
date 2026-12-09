# Báo cáo cá nhân · Day 23

- MSSV: 2A202603300
- Họ và tên: Nguyễn Hữu Đăng
- Tên nhóm: DTH

## Phần việc và bằng chứng

- Setup môi trường, cập nhật `TEAM.md`, tích hợp và chạy kiểm thử script `src/kiem_cabin.py` trên `luyen/CAB-L01` (`src/cham_report.py`) và `lo/CAB-B01`.
- Hoàn thành **TODO-1** (kiểm tra phiếu đồng ý cho `source=real`) và **TODO-2** (kiểm tra `chia_tap.csv` và ma trận phủ `nguoi_tham_gia.csv` × `light`).
- Xác nhận các cờ phần `hoso` trong `ket-qua/issue_list.csv` (ghi tên bảng, khoá dòng, cột).
- Tổng hợp số liệu, viết Ô 4 và quyết định lô trong `report/team/group_report.md`, soát hồ sơ trên fork public trước khi nộp.

## Điều rút ra

- Khi chạy `hoso_danh_tinh_co_ban` trên `CAB-B01`, cờ `danh_tinh` báo cho `cab_2019.mp4` (`I-028`) là **cờ nhầm (hợp lệ)** vì cột `ghi_chu` chỉ ghi `"GPS tắt khi thu"` chứ không hề lộ tọa độ thực; trong khi `cab_2252.mp4` (`I-030`) ghi `"GPS 21.0285,105.8542 bãi thử"` mới là **lỗi thật** cần xóa tọa độ.
- Qua đó thấy rõ nguyên tắc "mỗi dòng report là một câu hỏi": phải mở bảng `manifest.csv` / `phieu_dong_y.csv` kiểm tra giá trị thực tế trước khi xóa hay sửa dữ liệu, tránh lọc mù theo từ khóa.
- Về lỗi có thể bỏ lọt: các quy tắc regex cơ bản có thể sót tên thật viết thường không dấu hoặc biển số xe; ngoài ra cần luôn rà soát chéo `nguoi_tham_gia.csv` và `chia_tap.csv` để tránh rò rỉ người giữa `train` và `test`.
