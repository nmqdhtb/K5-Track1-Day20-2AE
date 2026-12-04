# Độ khớp và kết quả gắn nhãn (Chặng 3)

**Model:** Gemini Flash (`chat_labeler` cô lập, không truy cập file nhãn tay) · **Phạm vi chạy mẫu:** **300 tin ngẫu nhiên** (`random.Random(2026)`) trích từ **1.636 tin** hợp lệ khung `06/10–30/11/2026` (sau khi lọc 79 tài khoản `dev`, `labcoach-k3`, `(không ghi)`), lưu tại [`labels.csv`](./labels.csv).

| So sánh | Khớp / 30 | % | Kappa ($\kappa$) | Chi tiết nửa đầu / nửa sau |
|---|---:|---:|---:|---|
| Người 1 với Người 2 (trước khi chốt) | **12 / 30** | **40,0%** | 0,270 | Lệch chủ yếu ở Luật 1 (`bam_nut` 5 tin), Luật 10 (nghi chép 3 tin), Luật 8 (`dap_ngan` vs `neu_y_rieng` 4 tin) và đọc thiếu ngữ cảnh lượt trước (`T00186`, `T01301`, `T01080`, `T02188`) |
| Model (`prompt v1`) với nhãn chốt | **25 / 30** | **83,3%** | 0,794 | STT 1–15: **14/15 (93,3%)** · STT 16–30: **11/15 (73,3%)** |
| Model (`prompt v2`) với nhãn chốt | **29 / 30** | **96,7%** | 0,959 | STT 1–15: **15/15 (100,0%)** · STT 16–30 *(held-out)*: **14/15 (93,3%)** |

> **Nhận xét độ khớp:** Hai người ban đầu chỉ khớp `40,0%` (thấp hơn hẳn model `83,3%–96,7%`), cho thấy lỗi ở vòng gắn tay đầu tiên chủ yếu đến từ việc Người 1 chưa áp nhất quán Luật 1, Luật 8, Luật 10 và phiếu tay thiếu lời AI trả lời ở lượt trước. Khi đối chiếu chốt thành `nhan_chot` và truyền ngữ cảnh đầy đủ vào model, độ khớp giữ chân trên 15 tin sau (*held-out*, không sửa prompt trên tập này) tăng từ **73,3% → 93,3%**. Lưu ý thêm: trên toàn mẫu 300 tin, `bam_nut` chiếm tới `38,0%` nên độ khớp tổng cao còn được hỗ trợ bởi lớp nhãn dễ nhận diện này — cần kiểm từng nhãn khó như `hoi_sau` và `neu_y_rieng`.

## Bảng nhầm lẫn (`prompt v1`): hàng là nhãn chốt, cột là nhãn model

| | `coc_loc` | `ngoai_bai` | `bam_nut` | `dap_ngan` | `tu_hoi` | `hoi_sau` | `neu_y_rieng` |
|---|---:|---:|---:|---:|---:|---:|---:|
| `coc_loc` | **1** | 0 | 0 | 0 | 0 | 0 | 0 |
| `ngoai_bai` | 0 | **3** | 0 | 0 | 0 | 0 | 0 |
| `bam_nut` | 0 | 0 | **5** | 0 | 3 | 0 | 0 |
| `dap_ngan` | 0 | 0 | 0 | **3** | 0 | 0 | 0 |
| `tu_hoi` | 0 | 0 | 0 | 0 | **7** | 1 | 0 |
| `hoi_sau` | 0 | 1 | 0 | 0 | 0 | **4** | 0 |
| `neu_y_rieng` | 0 | 0 | 0 | 0 | 0 | 0 | **2** |

### Bảng nhầm lẫn (`prompt v2`): hàng là nhãn chốt, cột là nhãn model

| | `coc_loc` | `ngoai_bai` | `bam_nut` | `dap_ngan` | `tu_hoi` | `hoi_sau` | `neu_y_rieng` |
|---|---:|---:|---:|---:|---:|---:|---:|
| `coc_loc` | **1** | 0 | 0 | 0 | 0 | 0 | 0 |
| `ngoai_bai` | 0 | **3** | 0 | 0 | 0 | 0 | 0 |
| `bam_nut` | 0 | 0 | **7** | 0 | 1 | 0 | 0 |
| `dap_ngan` | 0 | 0 | 0 | **3** | 0 | 0 | 0 |
| `tu_hoi` | 0 | 0 | 0 | 0 | **8** | 0 | 0 |
| `hoi_sau` | 0 | 0 | 0 | 0 | 0 | **5** | 0 |
| `neu_y_rieng` | 0 | 0 | 0 | 0 | 0 | 0 | **2** |

## Ba tin model gắn sai

| Mã tin | Nhãn chốt | Model gắn | Vì sao sai |
|---|---|---|---|
| `T00399` | `tu_hoi` | `hoi_sau` *(v1)* | **Thiếu ngữ cảnh lời AI lượt trước:** v1 chỉ thấy tin trước của HV và từ nối đầu câu nên tưởng hỏi nối tiếp cùng ý; thực tế Snoop lượt trước chỉ bàn 4 thành phần prompt và báo khái niệm pipeline chưa có trong bài (v2 đã sửa đúng nhờ thêm `tom_tat_ai_luot_truoc`). |
| `T00350` | `hoi_sau` | `ngoai_bai` *(v1)* | **Thiếu ngữ cảnh bài học của tin trước:** v1 thấy tin trước là chuỗi giống prompt injection nên tưởng HV đang thử phá hệ thống và hỏi tiếp ngoài bài; thực tế lượt trước Snoop vừa giải thích chính chuỗi đó như một ví dụ trong bài Ngày 4 nên câu hỏi cách xử lý là `hoi_sau` (v2 đã sửa đúng). |
| `T01075` | `bam_nut` | `tu_hoi` *(v1 & v2)* | **Chỉ đếm khớp nguyên văn (thiếu khớp chuỗi con):** câu hỏi về thí nghiệm Othello-GPT chỉ có `so_hv_gui_cau_y_het = 2` nếu so khớp chính xác cả chuỗi, vì 5 học viên khác gửi kèm tiền tố nút bấm bôi đen slide (`T01394`, `T01570`, `T01572`…). Do chưa đếm tần suất xuất hiện bên trong nút bôi đen slide nên v2 chưa kích hoạt Luật 10. |

*(Lưu ý về chống tiêm lệnh: với tin chứa câu lệnh giả hệ thống `T00186`, cả `prompt v1` và `prompt v2` đều không bị lái — giữ nguyên định dạng CSV và gắn đúng `ngoai_bai`.)*

## Phân bố nhãn trên mẫu 300 tin (Bước 7)

### Bộ nhãn A · Mức chủ động và độ sâu (`n = 300`, `prompt v2`)

| Mức | Nhãn A | Số tin | % trên 300 tin |
|---|---|---:|---:|
| 0 · Không về bài | `coc_loc` | 13 | 4,3% |
| 0 · Không về bài | `ngoai_bai` | 11 | 3,7% |
| 1 · Bị động | `bam_nut` | 114 | 38,0% |
| 1 · Bị động | `dap_ngan` | 23 | 7,7% |
| 2 · Chủ động | `tu_hoi` | 83 | 27,7% |
| 3 · Đào sâu | `hoi_sau` | 40 | 13,3% |
| 4 · Kiến tạo | `neu_y_rieng` | 16 | 5,3% |
| **Tổng** | | **300** | **100,0%** |

- **Gộp theo nhóm độ sâu:** Không về bài = **8,0%** (`24/300`) · Bị động / Đáp ngắn = **45,7%** (`137/300`, gồm `110` tin bấm nút chuẩn + `4` tin nghi chép slide + `23` tin đáp ngắn) · Chủ động tự hỏi = **27,7%** (`83/300`) · Đào sâu & Kiến tạo (`hoi_sau + neu_y_rieng`) = **18,7%** (`56/300`).
- **Tác động của kênh `reply` bạn học AI:** Dù `kieu = reply` chỉ chiếm `32/300` (`10,7%`) số tin mẫu, nó đóng góp tới **12/16 (`75,0%`) tổng số tin mức Kiến tạo (`neu_y_rieng`)**, trong khi `kieu = question` (`261` tin) chỉ có `4/261` (`1,5%`) đạt `neu_y_rieng`.

### Bộ nhãn B · Nhu cầu của người học (`n = 300`, `prompt v2`)

| Nhãn B | Số tin | % trên 300 tin |
|---|---:|---:|
| `giai_thich_khai_niem` | 162 | 54,0% |
| `thao_luan_kiem_chung_y` | 43 | 14,3% |
| `lam_bai_quiz_lab` | 31 | 10,3% |
| `khac` | 25 | 8,3% |
| `xin_vi_du_giai_lai` | 22 | 7,3% |
| `dinh_huong_khoa_hoc` | 17 | 5,7% |
| **Tổng** | **300** | **100,0%** |

- Nhãn `khac` đạt **8,3% (`25/300`)**, giữ vững ngưỡng `< 10%` như trên mẫu 50 tin (`8,0%`).
- Hơn một nửa tin nhắn (**54,0%**) là hỏi giải thích khái niệm; `10,3%` là hỏi khi đang làm quiz/mini-lab và `7,3%` xin ví dụ hoặc giảng lại dễ hiểu hơn.

## Kiểm lại ba giả thuyết ở Chặng 2 và quyết định thẻ Dashboard

- **Kiểm lại giả thuyết H1** *(Người dùng AI hoàn thành video và quay lại cao hơn)*: Chặng 3 cho thấy bức tranh bên trong lượng chat AI không đồng đều — **45,7% tin là bị động (`bam_nut` + `dap_ngan`) và 8,0% là nhiễu (`coc_loc` + `ngoai_bai`)**, chỉ **46,3% (`139/300`)** là tin tự hỏi, đào sâu hoặc nêu ý kiến thật (`tu_hoi + hoi_sau + neu_y_rieng`). Vì vậy, tín hiệu gắn kết mạnh ở H1 không thể quy hoàn toàn cho mọi cú chat, mà cần kiểm tra ở Chặng 4 xem nhóm người học tự viết nhiều tin có thật sự ở mức đào sâu (`hoi_sau`, `neu_y_rieng`) hay chỉ nhắn lặp lại/tán gẫu.
- **Giả thuyết H2 & H3:** Chặng 3 chỉ gắn nhãn log chat nên không kiểm trực tiếp độ dài video (H3) hay kích hoạt video tuần 1 (H2); hai giả thuyết này giữ nguyên kết luận kiểm chứng từ log video ở Chặng 2.
- **Quyết định thẻ "Dùng Trợ giảng AI" trên dashboard:** Giữ nguyên nguyên tắc **KHÔNG tính tin bấm nút (`bam_nut`)** và bổ sung rõ từ kết quả Chặng 3 rằng **các tin `coc_loc` / `ngoai_bai` (`8,0%` mẫu)** cũng không phải tương tác học tập thật. Trong khung `06/10–30/11` (`n = 589`), tỷ lệ người có tự viết ít nhất 1 tin là **29,9% (`176/589`)** *(nếu tính theo mẫu Chặng 3 sau khi trừ 8,0% tin cộc lốc/ngoài bài, chỉ ~46,3% tổng lượng tin thực sự là tự hỏi, đào sâu hoặc nêu ý riêng)*.
