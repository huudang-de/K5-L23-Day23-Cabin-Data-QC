# Hồ sơ gói dữ liệu cabin GĐ2 — Ô 4: QC tự động (lô CAB-B01)

Người lập: Nguyễn Hữu Đăng (2A202603300) · Nhóm DTH (L2B)   Ngày: 2026-12-09   Guideline: Day21-DMS Gán nhãn và kiểm tra · Day22-OMS và kiểm tra

## 1. Máy quét gì
| Phần | Số mục quét | Số cờ | Cờ mức cao |
|---|---|---|---|
| Hồ sơ (manifest, phiếu, chia tập, ma trận) | 354 dòng manifest (cùng phiếu đồng ý, chia tập, ma trận) | 27 | 24 |
| DMS (frame, sự kiện, Bài 3) | 8 clip / 2880 frame | 24 | 18 |
| OMS (Bài 1, 2, 4) | 40 ảnh / 264 nhãn (cùng pose & sơ đồ ghế) | 23 | 11 |

## 2. Người xem gì
- Đã mở ảnh/video/hồ sơ: 33 cờ (cách chọn: toàn bộ 11 cờ OMS mức cao + 4 mẫu OMS đối chứng + 12 cờ DMS/Bài 3 + 6 cờ hồ sơ; lưu trong `ket-qua/issue_list.csv` `I-001`–`I-033`).
- Trong số đã mở: 31 lỗi thật (30 `loi_that` + 1 `loi_diem_landmark`), 2 hợp lệ (`I-027` ghế trẻ em trống ở ảnh 10; `I-028` ghi chú `GPS tắt khi thu` ở `cab_2019.mp4`) -> precision ước lượng = 93.9% (31/33).
- Mẫu kiểm tay ngoài cờ (ảnh/clip KHÔNG bị cờ): kiểm tra đối chứng các ảnh OMS có ghế trẻ em trống (ảnh 10, 18, 37, 39) và rà soát các dòng `manifest.csv` không bị cờ, không phát hiện thêm lỗi danh tính rõ ràng; chưa mở kiểm thủ công toàn bộ 2880 frame DMS nên vẫn có rủi ro sót nhãn tinh tế ở đoạn không bị cờ.

## 3. Rủi ro đã biết (nói thật phần còn lọt)
- Loại lỗi script không thấy được: box vẽ lỏng/lệch nhẹ không chạm ngưỡng, gán nhầm hành động tinh tế (ngáp hoặc nhìn lệch chưa đủ ngưỡng số frame liên tiếp), hoặc đối tượng bị thiếu hoàn toàn cả box lẫn skeleton.
- Quy tắc còn báo nhầm nhiều: `hoso_danh_tinh_co_ban` bắt nhầm từ khóa `"GPS"` khi không có tọa độ (`cab_2019.mp4`); `ghe_tre_khong_tre` ở mức `thap` cờ cả ghế trẻ em trống hợp lệ (`I-027`); một số cờ `dms`/`oms` nâng cao có thể phát hiện đúng bản chất lỗi nhưng trỏ nhầm quy tắc phụ (ví dụ `I-023` cờ `thieu_mat_na` ở S4 do người ở S3 nghiêng đầu sang S4). Cần giữ bước người mở ảnh xác nhận trước khi sửa hàng loạt.

## 4. Quyết định lô: Release / Hold / Rework
- Quyết định: **Rework** (tạm **Hold**, không Release cho khách hàng).
- Lý do (dẫn mã issue):
  - **Hồ sơ (`I-029`–`I-033`):** Có file lộ tên thật (`Nguyen_Van_An_ngap.mp4`), lộ tọa độ GPS (`cab_2252.mp4`), thiếu phiếu đồng ý (`cab_2033.mp4`, `cab_2275.mp4`), dùng phiếu đã rút `C021` (`cab_2042.mp4`...), sai chủ thể phiếu (`cab_2094.mp4`), ảnh synthetic nằm ở `test` (`syn_0001..0003.png`), rò rỉ `P002` giữa `train`/`test`, và ma trận phủ thiếu 3 ô (`khau_trang|nang_gat`: 0/10, `khau_trang|dem_ir`: 7/10, `khau_trang|ham`: 8/10).
  - **DMS (`I-001`–`I-012`):** Lệch sự kiện với frame, `ear_vs_nhan` (mắt nhắm nhưng nhãn `open`), đảo trái/phải landmark mặt, trùng `point_id`, điểm vừa `occluded=1` vừa `outside=1`, điểm ngoài hộp mặt.
  - **OMS (`I-013`–`I-026`):** Nhiều lỗi mức `cao` như `belt=fastened` thiếu mặt nạ dây chéo, mặt nạ phủ tay, đảo L/R pose, thiếu `UNCERTAIN_SCOPE` khi < 6 điểm Visible, thiếu box `person age=child` trong `child_seat`, lệch `seat` theo hông.
- Việc phải xong trước khi gửi khách:
  1. Ẩn danh tên file `Nguyen_Van_An_ngap.mp4` và xóa tọa độ khỏi `cab_2252.mp4`; gỡ toàn bộ clip thuộc phiếu đã rút `C021`, bổ sung hoặc loại clip thiếu/sai phiếu (`cab_2033.mp4`, `cab_2275.mp4`, `cab_2094.mp4`).
  2. Chuyển `syn_0001..0003.png` ra khỏi `test`, gom `P002` về một tập duy nhất, và thu bổ sung đủ chỉ tiêu ma trận phủ (đặc biệt `khau_trang × nang_gat`).
  3. Sửa toàn bộ nhãn DMS và OMS đã xác nhận trong `ket-qua/issue_list.csv` (`I-001`–`I-026`), sau đó chạy lại `python src/kiem_cabin.py lo/CAB-B01` để xác nhận hết lỗi mức `cao` trước khi Release.
