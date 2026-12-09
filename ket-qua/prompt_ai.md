# Nhờ trợ lý AI viết quy tắc kiểm Bài 3 (Facial Landmark 50) — Day 23

- **Người thực hiện:** Vũ Hữu Hưng (`2A202603306`) — Thành viên 3
- **Phạm vi quy tắc:** `todo5_bai3_cau_truc(L)` và `tuychon_bai3_vi_tri(L)` trong `src/kiem_cabin.py`
- **Nguyên tắc an toàn dữ liệu:** Không dán ảnh mặt, video, dữ liệu thật hay khóa API vào trợ lý AI. Chỉ cung cấp schema bảng, quy tắc chép từ guideline Day 21–23 và các dòng tọa độ mô phỏng đã giả danh hóa (`syn_s1`–`syn_d5`).

---

## 1. Prompt gửi trợ lý AI (đủ 4 phần)

> ### 1) Dữ liệu vào
> Viết hàm Python kiểm tra chất lượng điểm mặt Bài 3 (Facial Landmark 50) nhận dict `L` đã nạp sẵn gồm:
> - `L["diem"][(clip, frame)]`: danh sách dòng từ `dms/face_points.csv` với các cột `clip, frame, group, skeleton, point_id, x, y, occluded, outside` (`occluded` và `outside` nhận chuỗi `"0"` hoặc `"1"`; `x, y` là tọa độ pixel dạng chuỗi số thực hoặc `""` khi `outside="1"`).
> - `L["frames"][clip]`: danh sách dòng từ `dms/frames.csv` đã sắp theo `frame` (30 fps), gồm các cột `clip, frame, face_x1, face_y1, face_x2, face_y2, eye, mouth, head, gaze, can_review`.
> - Hằng số `SKELETON` từ `src/cabin_chuan.py` gồm 7 skeleton: `longmaytrai` (0–4), `longmayphai` (5–9), `songmui` (10–13), `mattrai` (14–21), `matphai` (22–29), `moingoai` (30–41), `moitrong` (42–49); hàm tiện ích có sẵn `diem_dung_duoc(L, clip, frame)` (chỉ lấy điểm có `x != ""` và `outside == "0"`) và `gop_frame(frames, gap=1)`.
>
> ### 2) Quy tắc (chép từ guideline Day 21 · Bài 3 & bảng mã QC Day 23 — không tự đoán)
> - **Phần cấu trúc bắt buộc (`todo5_bai3_cau_truc`):** với mỗi `(clip, frame)`:
>   1. `trung_point_id` (`muc="cao"`): có `point_id` xuất hiện hơn 1 lần trong cùng `group`.
>   2. `thieu_skeleton` (`muc="cao"`): thiếu hẳn một trong 7 skeleton của `SKELETON` (không có dòng nào của skeleton đó, kể cả dòng `outside="1"`).
>   3. `occ_va_out` (`muc="cao"`): có điểm mang đồng thời `occluded == "1"` và `outside == "1"`. (Lưu ý: chỉ `outside == "1"` như ca đeo khẩu trang là hợp lệ, không được cờ.)
>   4. `dao_trai_phai` (`muc="cao"`): trái/phải tính **theo ảnh** — trung bình `x` của `mattrai` (14–21) phải `<` trung bình `x` của `matphai` (22–29), và `longmaytrai` (0–4) phải `<` `longmayphai` (5–9) trên các điểm dùng được.
> - **Phần vị trí nâng cao (`tuychon_bai3_vi_tri`):**
>   5. `diem_ngoai_hop` (`muc="tb"`): điểm dùng được `(x, y)` nằm ngoài hộp mặt `[face_x1, face_x2] × [face_y1, face_y2]`.
>   6. `nhay_diem` (`muc="tb"`): skeleton nhảy `> 10%` bề rộng mặt (`face_x2 - face_x1`) giữa 2 frame liên tiếp; chỉ xét điểm nằm trong hộp mặt và bỏ qua 4 skeleton trái/phải ở ranh giới bị `dao_trai_phai`.
>   7. `thu_tu_doc` (`muc="thap"`): thứ tự dọc bình thường là `mean_y(mắt) < mean_y(mũi) < mean_y(miệng)`; bỏ qua frame `head == "up"` vì mặt ngửa với camera táp-lô là hợp lệ.
> - Gộp các frame lỗi liên tiếp bằng `gop_frame()` thành khoảng `"start-end"` (tính cả hai đầu).
>
> ### 3) Kết quả ra
> Gọi hàm có sẵn `flag(phan, doi_tuong, vi_tri, quy_tac, muc, bai, chi_tiet)` để ghi vào `ket-qua/report_CAB-B01.csv` với:
> - `phan="dms"`, `doi_tuong=clip`, `vi_tri=f"{start}-{end}"`
> - `quy_tac` đúng 7 mã trong `docs/ma-quy-tac.md`: `trung_point_id`, `thieu_skeleton`, `occ_va_out`, `dao_trai_phai`, `diem_ngoai_hop`, `nhay_diem`, `thu_tu_doc`
> - `bai="Bài 3"` (bắt buộc) hoặc `"Bài 3 (+)"` (nâng cao), `chi_tiet` nêu rõ điểm hoặc skeleton vi phạm.
>
> ### 4) Ràng buộc
> - Chỉ dùng thư viện chuẩn Python (`collections`, `math`, `statistics`, `csv`).
> - Không đọc ảnh/video; tách từng kiểm tra rõ ràng, dễ đọc (~10–15 dòng mỗi nhóm quy tắc).
> - Không sửa dữ liệu gốc và không sinh cờ nhầm trên ca đeo khẩu trang (`outside="1"`) hoặc mặt ngửa (`head="up"`).

---

## 2. Kết quả thử trước khi tin (5 ca SAI cố ý & 5 ca ĐÚNG)

Toàn bộ 10 ca thử được xây dựng bằng tọa độ mô phỏng giả danh (`syn_s1`–`syn_s5` và `syn_d1`–`syn_d5`, hộp mặt chuẩn `[510, 260, 760, 500]`, bề rộng `w = 250 px`), chạy trực tiếp qua `todo5_bai3_cau_truc(L)` và `tuychon_bai3_vi_tri(L)` trong `src/kiem_cabin.py`.

### Bộ A — 5 ca SAI cố ý (kỳ vọng: ra đủ 5 cờ)

| Mã ca | Mô tả dữ liệu sai cố ý | Kỳ vọng | Kết quả thực tế | Đánh giá |
| --- | --- | --- | --- | --- |
| `S1` | Clip `syn_s1`, frame `10–12`: trong group `F1`, gán `point_id=20` lặp 2 lần (thiếu `21`) | 1 cờ `trung_point_id` (`10-12`) | **1 cờ**: `10-12` · `trung_point_id` (`trùng point_id: 20`) | **Đạt** |
| `S2` | Clip `syn_s2`, frame `20–24`: xóa toàn bộ 5 điểm của skeleton `longmayphai` | 1 cờ `thieu_skeleton` (`20-24`) | **1 cờ**: `20-24` · `thieu_skeleton` (`thiếu skeleton: longmayphai`) | **Đạt** |
| `S3` | Clip `syn_s3`, frame `30–32`: điểm `33` (`moingoai`) đặt `occluded=1`, `outside=1` | 1 cờ `occ_va_out` (`30-32`) | **1 cờ**: `30-32` · `occ_va_out` (`vừa occluded vừa outside ở điểm: 33`) | **Đạt** |
| `S4` | Clip `syn_s4`, frame `40–45`: đảo tọa độ `x` của `mattrai` (`+100 px`) và `matphai` (`-100 px`) | 1 cờ `dao_trai_phai` (`40-45`) | **1 cờ**: `40-45` · `dao_trai_phai` (`đảo trái/phải theo ảnh: mattrai>=matphai`) | **Đạt** |
| `S5` | Clip `syn_s5`, frame `51`: dịch cả 8 điểm `mattrai` thêm `+40 px` (`16% > 10%` bề rộng `250 px`), frame `52` quay về cũ | 1 cờ `nhay_diem` (`51-51`) | **1 cờ**: `51-51` · `nhay_diem` (`skeleton nhảy >10% bề rộng mặt: mattrai`) | **Đạt** |

- **Tổng kết bộ SAI:** **5/5 cờ** (100% đúng mã quy tắc và khoảng frame, không phát sinh cờ phụ ngoài mong muốn).

### Bộ B — 5 ca ĐÚNG (kỳ vọng: ra 0 cờ)

| Mã ca | Mô tả dữ liệu hợp lệ (gồm ca biên) | Kỳ vọng | Kết quả thực tế | Đánh giá |
| --- | --- | --- | --- | --- |
| `D1` | Clip `syn_d1`, frame `0–4`: đủ 50 điểm / 7 skeleton, đúng thứ tự trái/phải và trong hộp mặt | 0 cờ | **0 cờ** | **Đạt** |
| `D2` | Clip `syn_d2`, frame `0–4`: đeo khẩu trang — 20 điểm `moingoai`, `moitrong` đặt `outside=1, occluded=0, x="", y=""` | 0 cờ | **0 cờ** | **Đạt** |
| `D3` | Clip `syn_d3`, frame `0–4`: che khuất một phần mắt (`15, 16, 17` đặt `occluded=1, outside=0`) | 0 cờ | **0 cờ** | **Đạt** |
| `D4` | Clip `syn_d4`, frame `0–4`: mặt ngửa `head="up"` với camera táp-lô khiến `y_mat > y_mui` | 0 cờ | **0 cờ** | **Đạt** |
| `D5` | Clip `syn_d5`, frame `0–4`: đầu di chuyển `18 px/frame` (`7.2% < 10%` bề rộng `250 px`), hộp mặt dịch theo | 0 cờ | **0 cờ** | **Đạt** |

- **Tổng kết bộ ĐÚNG:** **0/5 cờ** (0 cờ nhầm).

### Kiểm chứng bổ sung trên lô luyện `luyen/CAB-L01`
Chạy `python src/kiem_cabin.py luyen/CAB-L01` và đối chiếu bằng `src/cham_report.py`:
- Bắt đủ **3/3 lỗi bắt buộc Bài 3** (`dao_trai_phai`, `trung_point_id`, `occ_va_out`) và **2/2 lỗi điểm cộng Bài 3** (`nhay_diem`, `diem_ngoai_hop`).
- **0 cờ nhầm** ở toàn bộ phần Bài 3 (không cờ nhầm ca hợp lệ `CAB-L01-012` đeo khẩu trang).

---

## 3. Các chỗ đã rà soát và tự sửa từ code AI viết

1. **Không lọc `outside="1"` trước khi kiểm `thieu_skeleton`:**
   - *Vấn đề ở bản AI viết đầu tiên:* lọc sẵn `outside == "0"` rồi mới lấy tập `skeleton`, khiến ca đeo khẩu trang (`D2` và `CAB-L01-012`) bị cờ nhầm thiếu `moingoai` và `moitrong`.
   - *Cách sửa:* kiểm tra `trung_point_id`, `thieu_skeleton`, `occ_va_out` trên toàn bộ dòng thô của `(clip, frame)`; chỉ dùng `diem_dung_duoc()` cho các phép tính tọa độ.
2. **Tránh cờ nhầm `nhay_diem` tại ranh giới đoạn `dao_trai_phai`:**
   - *Vấn đề:* khi `mattrai`/`matphai` bị đảo trong một đoạn (ví dụ `cab_9002` frame `160–190`), so sánh frame `159→160` và `190→191` làm sinh thêm 2 cờ nhầm `nhay_diem`.
   - *Cách sửa:* tách helper `_cap_dao_trai_phai(diem)` và bỏ qua so sánh `nhay_diem` cho 4 skeleton trái/phải tại các cặp frame có `dao_trai_phai`.
3. **Dùng trung vị dịch chuyển trên điểm trong hộp mặt & xử lý frame phục hồi ở `nhay_diem`:**
   - *Vấn đề:* khi chỉ 1 điểm rơi ra ngoài hộp mặt (như điểm `12` ở `cab_9004` frame `260`), tính trung bình cộng cả skeleton kéo tâm lệch `> 10%` gây cờ nhầm `nhay_diem`; ngoài ra xung nhảy 1 frame (`f`) làm frame hồi về (`f+1`) cũng bị cờ thành `f-(f+1)`.
   - *Cách sửa:* lọc điểm nằm trong hộp mặt và dùng `statistics.median` độ dịch chuyển điểm; lưu vị trí ổn định `last_ok` để không cờ nhầm frame phục hồi `f+1` (nhờ đó `S5` báo đúng `51-51`).
4. **Loại trừ ngoại lệ `head="up"` cho quy tắc `thu_tu_doc`:**
   - *Vấn đề:* kiểm tra `mean_y(mắt) < mean_y(mũi)` trên mọi frame sẽ cờ nhầm khi tài xế ngửa mặt với camera táp-lô (`D4` và đoạn `cab_1006` frame `122–188`).
   - *Cách sửa:* bỏ qua kiểm `thu_tu_doc` khi `head == "up"` và giữ mức `thap` cho các cảnh báo thứ tự dọc còn lại để người kiểm mở ảnh xác nhận.
