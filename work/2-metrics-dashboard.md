# Chặng 2 · Đo và dựng dashboard

## Bộ metric (Bước 1)

| # | Metric | Định nghĩa | Tính từ file và cột nào | Output hay outcome | Vì sao chọn |
|---|---|---|---|---|---|
| 1 | **Chu trình Học Chủ động (North Star)** | % học viên hoạt động (`06/10–30/11`) vừa xem hết ≥ 1 video (độ phủ gộp trùng ≥ 80%) **vừa** có ≥ 1 hành vi kiểm chứng hiểu bài chủ động (tự viết hỏi AI hoặc viết ≥ 1 ý trong Sổ hiểu bài) | `04_video_events.csv` (`cac_doan_da_xem`), `03_videos.csv` (`do_dai_giay`), `05_tutor_chat.csv` (`cau_hoc_vien_viet`), `07_notebook_entries.csv` (`hoc_vien_viet`) | **Outcome** | Gắn trực tiếp với Core Action của cả Preclass: đo người học thật sự tiếp nhận bài và tự kiểm chứng hiểu bài, tránh bị thổi phồng bởi lượt mở app hay bấm nút thụ động. |
| 2 | **Tỷ lệ Kích hoạt 7 ngày (Activation 7d · Chỉ báo sớm)** | % học viên mới hoàn thành ≥ 1 video (độ phủ gộp trùng ≥ 80%) trong vòng 7 ngày kể từ ngày hoạt động đầu tiên (trên nhóm có ngày đầu ≤ `23/11`) | `02`, `04`, `05`, `08` (`thoi_diem_vn`); `04` (`cac_doan_da_xem`), `03` (`do_dai_giay`) | **Outcome** | Đo lần đầu người học thật sự nhận giá trị từ bài giảng trước buổi lớp; là chỉ báo sớm mạnh cho giữ chân tuần sau (`67,1%` vs `34,0%`). |
| 3 | **Tỷ lệ Hoàn thành Video (Xem video)** | % cặp `(ma_hv, video)` có độ dài hợp lệ đạt tổng độ phủ các đoạn đã phát sau khi gộp trùng ≥ 80% `do_dai_giay` (kèm tỷ lệ cấp người xem hết ≥ 1 video) | `04_video_events.csv` (`ma_hv`, `video`, `cac_doan_da_xem`), `03_videos.csv` (`do_dai_giay`) | **Outcome** | Tránh bẫy đếm sự kiện `video_opened` lặp lại, tránh tính trùng đoạn tua xem lại (>100%) và tránh `video_ended` ảo do tua thẳng tới cuối. |
| 4 | **Tỷ lệ Tự viết hỏi Trợ giảng AI (Trợ giảng AI)** | % học viên hoạt động (`06/10–30/11`) có ít nhất 1 tin nhắn tự gõ gửi AI (đã tách riêng tin tự điền do bấm nút trên slide hoặc sau câu chọn sai) | `05_tutor_chat.csv` (`ma_hv`, `thoi_diem_vn`, `cau_hoc_vien_viet`) chia người hoạt động từ `02`, `04`, `05`, `08` | **Output (proxy chủ động)** | Tách tương tác chủ động khỏi thao tác bấm nút có sẵn (`32,1%` lượng tin); sẽ tiếp tục tinh chỉnh độ sâu ở Chặng 3 bằng bộ nhãn A. |
| 5 | **Tỷ lệ Viết Sổ hiểu bài sau ra mắt (Sổ hiểu bài)** | % học viên hoạt động từ `17/11–30/11` có viết ít nhất 1 ý chính có nội dung trong Sổ hiểu bài (kèm tỷ lệ mở tab và tỷ lệ viết lại nhờ Snoop nhận xét ≥ 2 lần) | `07_notebook_entries.csv` (`ma_hv`, `hoc_vien_viet`, `so_lan_nho_nhan_xet`), `08_notebook_events.csv` (`su_kien`, `thoi_diem_vn`) | **Outcome** | Dùng mẫu số công bằng từ ngày ra mắt `17/11` và đo hành vi tự diễn đạt lại bài bằng lời mình (active recall), không chỉ đo lượt mở tab xem thử. |
| 6 | **Mức độ gắn kết (Engagement · Tần suất & Độ sâu)** | Số ngày có hoạt động học tập trung bình/trung vị và số video xem hết (≥ 80%) trung bình trên mỗi học viên hoạt động khung `06/10–30/11` (`n = 589`) | `02`, `04`, `05`, `08` (`ma_hv`, `thoi_diem_vn`); `04` (`cac_doan_da_xem`), `03` (`do_dai_giay`) | **Output + Outcome** | Nắm đồng thời tần suất quay lại theo buổi học (`3,48` ngày TB, trung vị `2` ngày) và độ sâu hoàn thành nội dung (`3,56` video TB, p75 = `2`). |
| 7 | **Tỷ lệ Giữ chân Tuần 1 (W1 Weekly Retention)** | % học viên có tuần hoạt động đầu tiên `W0 ≤ W47` quay lại phát sinh hoạt động học tập ở tuần ISO kế tiếp (`W0 + 1`) | `02`, `04`, `05`, `08` (`ma_hv`, `thoi_diem_vn`) | **Outcome** | Khớp nhịp tự nhiên theo tuần/đợt buổi học đã kiểm chứng ở Chặng 1; đo giá trị lặp lại thay vì lượt ghé qua một lần. |
| 8 | **Chỉ số Canh chừng (Guardrails)** | (a) Tỷ lệ tin bấm nút tự điền trên tổng tin chat AI; (b) Độ trễ phản hồi AI P90 (`do_tre_ms`); (c) Tỷ lệ `video_ended` ảo (độ phủ gộp trùng `< 80%`) | `05_tutor_chat.csv` (`cau_hoc_vien_viet`, `do_tre_ms`), `04_video_events.csv` (`su_kien`, `cac_doan_da_xem`), `03_videos.csv` | **Guardrail (Counter-metric)** | Chặn rủi ro "gian" chỉ số: gắn nút spam đẩy số tin AI, làm chậm phản hồi AI khi tải tăng, hoặc người học tua nhanh để lấy trạng thái hoàn thành. |

**Activation:**
- **Sự kiện bắt đầu:** Ngày phát sinh hoạt động học tập đầu tiên của học viên trong khung chuẩn `06/10–30/11/2026` (không dùng `ngay_tao_tai_khoan` vì tài khoản được nhập hàng loạt ngày `10/09` và `05/11`).
- **Sự kiện activation:** Hoàn thành ít nhất **1 video bài giảng** với độ phủ các đoạn đã phát gộp trùng `≥ 80%` `do_dai_giay`.
- **Khung thời gian:** Trong vòng **7 ngày** kể từ thời điểm hoạt động đầu tiên (mẫu số đủ khung 7 ngày là học viên có ngày đầu `≤ 23/11/2026`, `n = 534` → **169 / 534 = 31,6%**).

**Retention (6 thành phần):**
1. **Ai:** Học viên thuộc các nhóm lớp chính thức (đã lọc `dev`, `labcoach-k3`, `(không ghi)`) có hoạt động đầu tiên từ `06/10/2026` đến hết tuần ISO W47 (`22/11/2026`, `n = 531`).
2. **Mốc bắt đầu:** Tuần ISO đầu tiên học viên có hoạt động học tập (`W0`).
3. **Hành vi tính là quay lại:** Có ít nhất 1 dấu vết hoạt động ở bất kỳ file hành vi nào (`02`, `04`, `05`, `08`) trong tuần ISO kế tiếp.
4. **Nhịp:** Theo tuần (ISO week — phù hợp nhịp học theo lịch buổi học đã rút ra ở Chặng 1).
5. **Kỳ đo:** Tuần thứ nhất kế tiếp (`W1 = W0 + 1`).
6. **Mẫu số:** Toàn bộ học viên đủ điều kiện có `W0 ≤ W47` để đảm bảo ai cũng có trọn tuần kế tiếp để quay lại (`n = 531`) → **227 / 531 = 42,7%**.

**North Star:** Chu trình Học Chủ động (`19,5%` = `115/589`) · **Chỉ báo sớm:** Kích hoạt 7 ngày (`31,6%` = `169/534`) · **Chỉ số canh chừng:** Tỷ lệ tin bấm nút (`32,1%`), Độ trễ AI P90 (`4,73s`), Tỷ lệ `video_ended` ảo `< 80%` (`4,4%`).

## Ba giả thuyết
1. **H1 (Trợ giảng AI ↔ Hoàn thành & Giữ chân):** Người học tự viết câu hỏi/trao đổi với Trợ giảng AI thì hoàn thành nhiều video và quay lại tuần sau cao hơn người không dùng AI, vì AI giúp tháo gỡ chỗ vướng ngay lúc học thay vì bỏ dở.
2. **H2 (Kích hoạt tuần đầu ↔ Giữ chân tuần sau):** Người học xem hết ít nhất 1 video (≥ 80%) ngay trong tuần đầu tiên (W0) thì có tỷ lệ quay lại tuần sau (W1 Retention) cao hơn rõ rệt nhóm chưa xem hết video nào, vì họ đã cảm nhận được giá trị trực tiếp trước buổi lớp.
3. **H3 (Độ dài video ↔ Tỷ lệ xem hết):** Video càng dài (trên 5 phút) thì tỷ lệ xem hết càng giảm mạnh so với video ngắn dưới 5 phút, vì người học thường tranh thủ học trước giờ lên lớp theo các khung giờ ngắn (tối muộn hoặc sát giờ học).

## Lọc tài khoản (Bước 2)

Trong `01_learners.csv` có tổng **2.115 tài khoản**. Kiểm tra cả cột `nhom_lop`, `ngay_tao_tai_khoan` lẫn hành vi trên toàn bộ 6 file log, nhóm lọc bỏ **79 tài khoản (3,7%)** không phải học viên lớp chính thức:
- **`dev` (5 tài khoản, 3 hoạt động):** Tài khoản đội kỹ sư/sản phẩm. Riêng 2 tài khoản `HV11B9E8` (81 tin chat, 128 dòng session từ `16/09–05/11`) và `HV3A97C8` (53 tin chat, 873 video events, 23 notebook events) tạo tới **134 tin chat (6,1% toàn bộ file 05)** và **1.278 video events**.
- **`labcoach-k3` (21 tài khoản, 0 hoạt động):** Tài khoản coach/hỗ trợ khoá K3, không phải đối tượng học viên.
- **`(không ghi)` (53 tài khoản, 9 hoạt động):** Không gắn lớp, tạo lẻ theo các mốc kiểm thử (`47` TK ngày `15/09` ngay trước đợt pilot chat `16/09`, `2` TK ngày `13/10`, `1` TK ngày `17/11` đúng ngày ra mắt Sổ hiểu bài chỉ gõ `"hi"` và lưu bản sổ trống, `1` TK ngày `26/11` gõ thử ngắn vào Sổ hiểu bài, `1` TK ngày `29/11`). Nhóm bỏ `(không ghi)` để tập trung vào tập lớp học sạch và trình bày đối chiếu khi giữ lại ở N1.

Còn lại **2.036 tài khoản học viên lớp chính thức** (`AI20K Level 3-4`: 721, `AI20K Level 2`: 362, `3A`: 329, `3B`: 328, `2A`: 148, `2B`: 148). Trong đó có **1.362 / 2.036 tài khoản (66,9%) chưa từng có bất kỳ dấu vết nào** — đặc biệt các lớp `2A` (`0/148`), `2B` (`1/148`), `AI20K Level 2` (`17/362 = 4,7%`) gần như chưa triển khai Preclass; phần lớn hoạt động tập trung ở `AI20K Level 3-4` (`487/721 = 67,5%`), `3A` (`108/329 = 32,8%`) và `3B` (`61/328 = 18,6%`).

**Ảnh hưởng của việc lọc tới các chỉ số chính:**

| Mức lọc tài khoản | Tổng TK | Active toàn kỳ | Active `≥ 06/10` | Tổng tin chat (file 05) | Người chat AI (file 05) | Người viết Sổ (file 07) |
|---|---:|---:|---:|---:|---:|---:|
| Chưa lọc (toàn bộ) | 2.115 | 686 | 599 | 2.213 | 299 | 28 |
| Lọc tối thiểu (bỏ `dev`, `labcoach-k3`) | 2.089 | 683 | 596 | 2.079 (`-6,1%`) | 297 | 27 |
| **Lọc chặt (bỏ thêm `(không ghi)`) — ĐÃ CHỌN** | **2.036** | **674** | **589** | **2.049 (`-7,4%`)** | **291** | **25 (`-10,7%`)** |

## Năm ngã rẽ (Bước 3)

| # | Ngã rẽ | Phương án chọn | Số | Phương án bỏ | Số | Vì sao chọn |
|---|---|---|---|---|---|---|
| N1 | Lọc tài khoản | Lọc chặt: bỏ `dev` (5), `labcoach-k3` (21) và `(không ghi)` (53) → giữ **2.036 TK** lớp chính thức | Active `≥06/10`: **589**; Chat toàn kỳ: **2.049 tin** (**1.636** từ `06/10`); Viết Sổ: **25 HV** | (a) Không lọc (**2.115 TK**) hoặc (b) Chỉ bỏ `dev` + `labcoach-k3` (**2.089 TK**) | (a) **599** active, **2.213** tin, **28** viết Sổ; (b) **596** active, **2.079** tin, **27** viết Sổ | 79 TK bị loại chỉ chiếm 3,7% tổng TK nhưng gánh 7,4% lượng tin chat và 10,7% người viết Sổ (gồm cả bản ghi thử/trống ngay ngày ra mắt 17/11). Loại sạch giúp tránh nhiễu ở nhóm pro user và Sổ hiểu bài. |
| N2 | Ai là người hoạt động, trong khoảng thời gian nào | Có dấu vết ở bất kỳ file hành vi (`02`, `04`, `05`, `08`) trong **khung giao nhau `06/10–30/11/2026`** (lúc cả session, video, chat đều ghi) | **589** người hoạt động; dùng AI chat: **205/589 = 34,8%** (tự viết: **176/589 = 29,9%**) | Tính **toàn kỳ `16/09–30/11/2026`** (cộng gộp 73 người lớp 3A/3B chỉ có chat ngày `16–19/09` khi file 02 và 04 chưa ghi) | **674** người hoạt động; dùng AI chat: **291/674 = 43,2%** (tự viết: **262/674 = 38,9%**) | Nếu tính toàn kỳ, tử số chat ghi sớm hơn mẫu số session/video tới 20 ngày, đẩy tỷ lệ dùng AI chat lên giả tạo thêm **+8,4 đ%**. Khung giao nhau `06/10–30/11` đảm bảo tử số và mẫu số cùng tập người, cùng thời gian. |
| N3 | Thế nào là xem hết (và một lượt xem là gì) | Đơn vị là **cặp `(ma_hv, video)`** có `do_dai_giay` hợp lệ (`4.931` cặp); luật **độ phủ các đoạn đã phát gộp trùng ≥ 80%** | **2.095 / 4.931 = 42,5%** cặp (cấp người xem video: **208 / 584 = 35,6%**) | (a) Theo sự kiện `video_ended / video_opened`; (b) Theo cặp có `video_ended`; (c) Cộng thô không gộp trùng ≥ 80% | (a) **2.225 / 9.661 = 23,0%**; (b) **1.977 / 4.931 = 40,1%** (cấp người **36,0%**); (c) **2.140 / 4.931 = 43,4%** (`946` cặp vượt >100%) | Sự kiện mở/hết (`23,0%`) bị sai do 1 người mở lại nhiều lần. Dùng `video_ended` dính **87 cặp** tua thẳng tới cuối có độ phủ `< 80%` (**61 cặp `< 50%`**) và bỏ sót **205 cặp** xem ≥ 80% nhưng tắt ở giây cuối. Gộp trùng tránh cộng đúp khi tua lại. |
| N4 | Ai dùng Sổ hiểu bài, mẫu số | Người **viết ≥ 1 ý chính có nội dung** (`07_notebook_entries.csv`), chia cho **người hoạt động từ ngày ra mắt `17/11–30/11`** (`n = 314`) | **25 / 314 = 8,0%** (chuyển đổi Mở → Viết: **25 / 113 = 22,1%**) | (a) Tính người **mở tab sổ** (`so_hieu_bai_opened`) trên `314`; (b) Chia số người viết cho toàn bộ `2.036` TK hoặc `674` active toàn kỳ | (a) **113 / 314 = 36,0%** (gấp 4,5 lần); (b) **25 / 2.036 = 1,2%** hoặc **25 / 674 = 3,7%** | Sổ hiểu bài mới ra mắt `17/11` (14 ngày), lấy mẫu số toàn bộ hoặc toàn kỳ là bất công cho tính năng mới. Đồng thời mở tab mới là tò mò giao diện; phải viết ít nhất 1 ý mới tạo giá trị active recall. |
| N5 | Thế nào là quay lại | Đếm **số ngày có hoạt động học tập** từ tổng hợp các file `02 + 04 + 05 + 08` (và đo W1 Retention theo tuần ISO) | Quay lại ≥ 2 ngày: **400 / 589 = 67,9%**; W1 Retention (`W0 ≤ W47`): **227 / 531 = 42,7%** | Đếm số sự kiện `session_started ≥ 2` trong `02_app_sessions.csv` (và W1 Retention chỉ dựa trên `session_started`) | `≥ 2` phiên: **327 / 589 = 55,5%**; W1 qua `session_started`: **143 / 531 = 26,9%** | Có tới **95 học viên** hoạt động trên ≥ 2 ngày khác nhau nhưng chỉ ghi nhận `≤ 1` sự kiện `session_started` do mở sẵn tab trình duyệt qua nhiều ngày. Đếm phiên làm hụt oan **12,4 đ%** tỷ lệ quay lại và **15,8 đ%** W1 Retention. |

## Kiểm tay 10 cặp người × video (Bước 4)

Chọn ngẫu nhiên 10 cặp `(ma_hv, video)` từ tập `4.931` cặp hợp lệ bằng `random.Random(42)` và đọc từng dòng trong `04_video_events.csv`:

| # | Mã HV | Video (Độ dài) | Độ phủ gộp | Độ phủ thô | `video_ended` | Luật (≥ 80%) | Kiểm tay | Quan sát từ dòng log |
|---|---|---|---:|---:|:---:|:---:|:---:|---|
| 1 | `HV2FBEA3` | `d01-r1-v05` (277s) | 100,0% | 100,0% | Có | Xong | Xong | Xem liên tục 0–276,8s, dừng 2 lần (`pause`), kết thúc tự nhiên. |
| 2 | `HV09D5E7` | `d01-r1-v02` (370s) | 0,0% | 0,0% | Không | Chưa | Chưa | Mở 3 ngày khác nhau nhưng mọi dòng `hidden` đều rỗng, không phát giây nào. |
| 3 | `HV683AD6` | `d09-r2-v01` (262s) | 0,0% | 0,0% | Không | Chưa | Chưa | Chỉ có 1 dòng `video_opened`, không có flush nào sau đó. |
| 4 | `HV5B3DD6` | `d03-r2-v01` (229s) | 100,0% | **249,3%** | Có | Xong | Xong | Học rất kỹ qua 2 ngày (`11–12/11`), tua lại nhiều lần → ví dụ rõ lý do phải gộp trùng. |
| 5 | `HV54F4B8` | `d08-r1-v01` (280s) | 100,0% | **155,8%** | Có | Xong | Xong | Xem kỹ, nhiều lần `pause` và tua lại nghe đoạn trước (`77→3s`, `86→53s`). |
| 6 | `HV365409` | `d06-r1-v02` (230s) | 100,0% | **115,9%** | Có | Xong | Xong | Tua lại đoạn `66,6→29,9s` rồi xem liền tới cuối. |
| 7 | `HV2CCF09` | `d05-r2-v06` (190s) | 100,0% | 100,0% | Có | Xong | Xong | Xem thẳng 0–128,8–189,8s với 1 lần `pause`, kết thúc tự nhiên. |
| 8 | `HVE3033F` | `d15-r1-v01` (190s) | 0,0% | 0,0% | Không | Chưa | Chưa | Chỉ có đúng 1 dòng `video_opened`, thoát ngay. |
| 9 | `HV28F4D1` | `d05-r2-v01` (289s) | 0,0% | 0,0% | Không | Chưa | Chưa | Treo tab qua 2 ngày (`12–13/11`) tạo 5 dòng `hidden` rỗng, chưa từng phát. |
| 10 | `HVFE6ABE` | `d06-r1-v04` (213s) | 100,0% | 100,0% | Có | Xong | Xong *(lưu ý)* | Phát đủ 0–212,9s nhưng 3/4 đoạn ghi `ly_do_ghi = hidden` (chuyển tab khi nghe, chỉ `pause` 1 lần). |

**Kết quả kiểm tay:** Khớp **10 / 10** theo luật độ phủ trình phát đã gộp trùng (hoặc **9 / 10** nếu nghi ngờ ca biên `[10]` nghe ở tab nền — tuy nhiên đối chiếu hành vi, `HVFE6ABE` là học viên ghi tới 19 mục Sổ hiểu bài nên khả năng cao chuyển tab để ghi chép trong khi nghe). Ngoài mẫu ngẫu nhiên 10 cặp, kiểm toàn tập phát hiện **292 cặp lệch giữa `video_ended` và độ phủ ≥ 80%** (`87` cặp có `video_ended` nhưng `< 80%`, `205` cặp `≥ 80%` nhưng không có `video_ended`), khẳng định luật độ phủ gộp trùng chính xác hơn hẳn chỉ dùng `video_ended`.

## Đối chiếu với AI (Bước 4)

Nhóm đưa hai câu hỏi nguyên văn cho một mô hình AI độc lập (không gợi ý các ngã rẽ, chỉ cấp quyền đọc thư mục `data/`). Dưới đây là nguyên văn câu trả lời của AI:

**Câu hỏi 1:** "Bao nhiêu % người học xem hết video?"
- **Câu trả lời của AI (dán nguyên):**
  > **1. Bao nhiêu % người học xem hết video?**
  > - **Theo sự kiện kết thúc video (`su_kien == 'video_ended'` trên ít nhất 1 video, từ `04_video_events.csv`):**
  >   - **36,03%** người có mở/xem video (**214 / 594** học viên).
  >   - **10,12%** toàn bộ tài khoản trong `01_learners.csv` (**214 / 2.115**; nếu loại `dev` và `labcoach-k3` là **212 / 2.089 = 10,15%**).
  > - **Kiểm tra chéo theo tỷ lệ đoạn đã xem thực tế (`cac_doan_da_xem` trong `04_video_events.csv` / `do_dai_giay` trong `03_videos.csv` ≥ 90%):**
  >   - **33,50%** người mở video (**199 / 594**) — hoặc **9,41%** toàn bộ tài khoản (**199 / 2.115**).
  >   - Nếu yêu cầu cả `video_ended` **và** xem ≥ 90% thời lượng (loại trường hợp tua thẳng tới cuối): **32,66%** người mở video (**194 / 594**; **9,17%** trên **2.115**).
  > - *(Tham khảo thêm: tính theo từng lượt mở video `(ma_hv, video)` thì **2.001 / 5.063 = 39,52%** lượt có `video_ended`; còn số người xem hết **tất cả** video mình đã mở là **5 / 594 = 0,84%**.)*
- **Số của chúng tôi:** **42,5%** theo cặp `(ma_hv, video)` có độ dài hợp lệ (`2.095 / 4.931`, độ phủ gộp trùng ≥ 80%); ở cấp người học mở video là **35,6%** (`208 / 584` hoàn thành ≥ 1 video).
- **Khác ở đâu, vì sao, bên nào đúng hơn theo tiêu chí nào:** AI làm khá tốt ở điểm nhận ra cần kiểm tra chéo `video_ended` với `cac_doan_da_xem` và nhắc mẫu số `594` vs `2.115`, nhưng **sai/bỏ sót 3 điểm quan trọng**: (1) **Chưa lọc tài khoản `dev` và `(không ghi)` ở con số chính** (mẫu số `594` vẫn lẫn `3` TK `dev` và `7` TK `(không ghi)` — trong đó `dev` tạo tới 1.278 video events); (2) **Chưa loại 6 video thiếu `do_dai_giay` khỏi mẫu số cặp (`5.063`)** khi tính tỷ lệ độ phủ; (3) Đặt ngưỡng `≥ 90%` kèm `video_ended` làm mất oan những học viên xem hết bài giảng nhưng tắt ở phần tổng kết vài giây cuối (`205` cặp ≥ 80% không có `video_ended`). Số của nhóm sạch hơn theo tiêu chí loại bỏ tài khoản nội bộ và đo đúng độ phủ thực tế.

**Câu hỏi 2:** "Bao nhiêu % người học dùng trợ giảng AI?"
- **Câu trả lời của AI (dán nguyên):**
  > **2. Bao nhiêu % người học dùng trợ giảng AI?**
  > - **Theo hành vi chủ động nhắn/hỏi AI trong `05_tutor_chat.csv` (299 học viên, tất cả đều có nội dung hỏi và câu AI trả lời):**
  >   - **14,14%** toàn bộ tài khoản (`01_learners.csv`: **299 / 2.115**; nếu loại `dev` và `labcoach-k3` là **297 / 2.089 = 14,22%**).
  >   - **43,59%** người học có phát sinh hoạt động trên bất kỳ bảng log nào (`02..08`: **299 / 686**).
  >   - Nếu tính riêng giai đoạn có log video (từ `2026-10-06`): **35,19%** người mở video có chat AI (**209 / 594**). *(Lưu ý: `05_tutor_chat.csv` ghi từ `2026-09-16`, sớm hơn `02_app_sessions.csv` từ `2026-09-25` và `04_video_events.csv` từ `2026-10-06`, nên có 75 học viên chat trước khi có log session/video.)*
  > - **Theo định nghĩa hẹp / mở rộng thêm:**
  >   - Chỉ tính học viên được **Trợ giảng Snoop** trả lời (`agent_tra_loi == 'Trợ giảng Snoop'` trong `05_tutor_chat.csv`): **293 / 2.115 = 13,85%** (hoặc **293 / 686 = 42,71%** người có hoạt động).
  >   - Tính thêm 3 học viên không chat ở `05_tutor_chat.csv` nhưng có dùng tính năng Snoop nhận xét trong Sổ hiểu bài (`07_notebook_entries.csv`, tổng 28 học viên có `snoop_nhan_xet`): **302 / 2.115 = 14,28%** (tất cả agent) hoặc **296 / 2.115 = 14,00%** (riêng Snoop); tương ứng **44,02%** và **43,15%** trên 686 người có hoạt động. *(Không gộp `06_ai_classmate_messages.csv` – 401 học viên – vì đây là tin AI tự lên tiếng thụ động trong lúc xem video.)*
- **Số của chúng tôi:** Trong khung giao nhau `06/10–30/11` trên nhóm lớp học thật (`n = 589` người hoạt động): **29,9%** (`176 / 589`) có **tự viết ít nhất 1 câu hỏi/trao đổi** với AI (nếu tính cả `29` người chỉ bấm nút tự điền thì là **34,8%** = `205 / 589`).
- **Khác ở đâu, vì sao:** AI mắc **3 lỗ hổng lớn**: (1) **Hoàn toàn bỏ sót tin do bấm nút tự điền**, mặc nhiên coi cả `299` học viên trong `05_tutor_chat.csv` đều là "hành vi chủ động nhắn/hỏi AI" — trong khi thực tế **525 / 1.636 tin (`32,1%`)** từ `06/10` là câu tự điền do bấm nút và có **29 học viên chỉ bấm nút, 0 tin tự viết** (điển hình `HV0C9965`: 72/72 tin đều bấm nút); (2) **Chưa lọc tài khoản `dev` và `(không ghi)`** (chiếm 7,4% tổng tin chat); (3) Vẫn đưa con số **`43,59%` (`299/686`)** làm số nổi bật dù nó bị đội giả tạo bởi 75 người chat trong tháng 9 khi file session và video chưa ghi. Số của nhóm đáng tin hơn vì tách bạch tương tác chủ động vs bấm nút và đồng bộ khung thời gian giữa tử số và mẫu số.

## Dashboard (Bước 5)

**Ảnh dashboard:** [`dashboard/dashboard.png`](./dashboard/dashboard.png) · **Nguồn:** [`dashboard/dashboard.html`](./dashboard/dashboard.html) *(file nguồn tự chứa, chỉ nhúng số liệu đã tổng hợp, không chứa mã học viên hay văn bản gốc của người học)*.

### A. Tổng quan (tối đa 6 thẻ)

| Thẻ | Con số | Định nghĩa | Mẫu số | Output hay outcome |
|---|---|---|---|---|
| 1. Chu trình Học Chủ động *(North Star)* | **19,5%** (`115/589`) | Xem hết ≥ 1 video (≥ 80% gộp trùng) **và** tự viết hỏi AI hoặc viết Sổ hiểu bài *(trước 17/11: `14,8%` → từ 17/11: `17,5%`)* | `589` học viên hoạt động khung `06/10–30/11` | **Outcome** |
| 2. Kích hoạt trong 7 ngày *(Chỉ báo sớm)* | **31,6%** (`169/534`) | Hoàn thành ≥ 1 video (≥ 80%) trong 7 ngày kể từ lần hoạt động đầu tiên | `534` học viên có ngày hoạt động đầu `≤ 23/11` | **Outcome** |
| 3. Hoàn thành Video | **42,5%** (`2.095/4.931`) | Lượt `(người × video)` đạt độ phủ gộp trùng ≥ 80% `do_dai_giay` *(cấp người: `35,6%` = `208/584`; trước 17/11: `37,7%` → từ 17/11: `43,1%`)* | `4.931` cặp `(ma_hv, video)` có độ dài hợp lệ | **Outcome** |
| 4. Giữ chân Tuần 1 (W1 Retention) | **42,7%** (`227/531`) | Có hoạt động học tập (file `02+04+05+08`) ở tuần ISO kế tiếp `W0 + 1` | `531` học viên có tuần đầu `W0 ≤ W47` | **Outcome** |
| 5. Tự viết hỏi Trợ giảng AI | **29,9%** (`176/589`) | Gửi ≥ 1 tin tự viết cho AI *(đã tách 29 người chỉ bấm nút; tính cả bấm nút = `34,8%`; trước 17/11: `22,5%` → từ 17/11: `26,1%`)* | `589` học viên hoạt động khung `06/10–30/11` | **Output (chủ động)** |
| 6. Sổ hiểu bài & Canh chừng | **8,0%** (`25/314`) viết sổ · Canh chừng: **32,1%** bấm nút · **4,73s** P90 AI · **4,4%** `video_ended` ảo | Viết ≥ 1 ý chính trong Sổ hiểu bài *(mở tab: `36,0%` = `113/314`; `16/25 = 64%` sửa ≥ 2 lần)* kèm 3 chỉ số canh chừng | `314` học viên hoạt động từ `17/11–30/11` (canh chừng trên `1.636` tin và `1.977` cặp `video_ended`) | **Outcome + Guardrail** |

### B. Theo tính năng
- **Video (Người học bỏ dở ở đâu & độ dài ảnh hưởng ra sao?):** Đường drop-off từ `0% → 100%` trên `4.931` cặp cho thấy cú rơi mạnh nhất ngay **0% → 10% đầu** (`100% → 53,2%`, mất `46,8 đ%`), sau đó phẳng dần tới mốc `80%` (`42,5%`). Biểu đồ phụ theo độ dài cho thấy video `< 5 phút` hoàn thành **51,2%** (`1.800/3.518`), tụt hơn một nửa ở `5–10 phút` (**22,0%**, `282/1.281`) và chỉ còn **9,8%** ở `10–15 phút` (`12/123`).
- **Trợ giảng AI (Hỏi lúc nào, ở đoạn nào của bài?):** Biểu đồ bong bóng (scatter) phân bố `1.321` tin có mốc giây theo `ngay_hoc` (`D1–D26`) × phút trong video (`0–7p`), tách rõ 2 màu **Tự viết (`1.111` tin, 67,9%)** và **Bấm nút (`525` tin, 32,1%)**. Hầu hết câu hỏi tập trung ở **D1–D4** quanh **phút 2–4** (điểm khái niệm cốt lõi và câu hỏi kiểm tra giữa video) và **phút 0–1** (câu tự viết hỏi định hướng đầu bài). Ngoài ra, trong `396` học viên thấy lời bạn học AI tự lên tiếng (`06`), chỉ `40` người (`10,1%`) trả lời lại (`kieu = reply`).
- **Sổ hiểu bài (Từ ngày ra mắt 17/11: ai mở, ai viết, ai sửa lại?):** Biểu đồ theo ngày `17/11–30/11` cho thấy tỷ lệ mở tab khá ổn định (`113` người unique, đạt đỉnh `45` người ngày `27/11`), nhưng tỷ lệ viết ý mới còn thấp (`25` người unique = `22,1%` người mở). Tuy nhiên, khi đã viết thì mức độ đào sâu rất cao: `24/25` người (`96%`) gửi Snoop nhận xét và `16/25` người (`64%`) viết lại để nhờ nhận xét từ 2 lần trở lên.

### C. Phân nhóm người dùng (đã hoàn thiện ở Chặng 4)
Trên **n = 589** học viên hoạt động khung `06/10–30/11/2026`, chia làm 3 nhóm hành vi rõ rệt (đã đối chiếu sạch 0 TK `dev`, 0 ca chỉ bấm nút):
- **Ghé qua (`283` HV · `48,0%`):** `5,7%` xem hết ≥ 1 video, W1 Retention chỉ **5,9%** (`14/236`).
- **Học đều (`256` HV · `43,5%`):** `57,8%` xem hết ≥ 1 video (TB `5,42` video), W1 Retention **69,9%** (`172/246`), nhưng `68,4%` chưa từng tự viết hỏi AI và mới `6,7%` viết Sổ hiểu bài.
- **Học chủ động / Pro user (`50` HV · `8,5%`):** **88,0%** xem hết ≥ 1 video (TB `13,82` video), viết Sổ hiểu bài **17,8%** (`8/45`), W1 Retention **83,7%** (`41/49`) — chi tiết chân dung 4 pro user và đề xuất ở [`4-segments.md`](./4-segments.md).

### Ba insight

| # | Điều thấy (có số) | Vì sao có thể như vậy | Nên làm gì hoặc kiểm gì tiếp |
|---|---|---|---|
| 1 | **46,8%** lượt mở video (`2.309/4.931`) bỏ cuộc trước mốc **10% đầu**, trong khi **79,9%** (`2.095/2.622`) lượt vượt qua 10% sẽ xem tới ≥ 80%; đồng thời video **< 5 phút** hoàn thành **51,2%**, gấp **2,3×** video `5–10 phút` (**22,0%**) và **5,2×** video `10–15 phút` (**9,8%**). | Nhiều học viên mở bài giảng để xem lướt hoặc bị ngợp khi thấy video dài lúc ôn gấp (tối muộn/sát giờ học); phần mở đầu có thể chưa kéo được sự chú ý hoặc trình phát tự mở khi chuyển trang khiến phát sinh nhiều lượt `video_opened` với `0s` phát. | (1) Cắt nhỏ toàn bộ bài giảng `> 5 phút` thành các module micro-video `3–5 phút`; (2) Kiểm tra kỹ thuật xem sự kiện `video_opened` có bị bắn tự động khi load trang trước khi người dùng bấm play không; (3) Làm hook ngắn 15 giây đầu nêu rõ "học xong đoạn này làm được gì trên lớp". |
| 2 | Học viên **tự viết hỏi Trợ giảng AI** (`n = 176`) hoàn thành ≥ 1 video ở mức **64,8%** (TB `7,78` video) và đạt W1 Retention **64,3%** (`99/154`), cao hơn **hơn 2 lần** nhóm không dùng AI (`n = 384`: chỉ **18,2%** xem hết video, W1 Retention **30,8%**); tương tự nhóm kích hoạt ở W0 đạt W1 Retention **67,1%** so với **34,0%** nhóm chưa kích hoạt. | Có hai khả năng cần tách bạch: (a) AI thật sự giúp gỡ vướng kịp thời nên người học không bỏ cuộc; (b) **Sai lệch tự chọn (selection bias)** — những học viên vốn có động lực học cao thì đồng thời vừa xem hết video vừa hỏi AI. | Chạy **Chặng 3** (gắn nhãn mức chủ động & nội dung câu hỏi) để xem người dùng AI đang học sâu thật hay chỉ hỏi chống đối; thiết kế thử nghiệm A/B đẩy gợi ý hỏi AI đúng "điểm nóng" phút `2–4` của bài D1–D4 cho nhóm chưa từng mở chat để kiểm định quan hệ nhân quả. |
| 3 | **Sổ hiểu bài** có phễu mở rất hứa hẹn (`113/314 = 36,0%` người hoạt động từ `17/11` đã bấm mở tab) nhưng tỷ lệ chuyển đổi sang viết ý đầu tiên chỉ đạt **22,1%** (`25/113`); ngược lại, trong 25 người đã viết thì **96%** (`24/25`) nhờ Snoop nhận xét và **64%** (`16/25`) quay lại sửa bài từ lần 2 trở lên. | "Hội chứng trang giấy trắng": người học tò mò mở Sổ hiểu bài nhưng ngại phải tự tóm tắt từ con số 0 hoặc không rõ viết dài bao nhiêu là đủ; một khi đã vượt qua rào cản viết câu đầu tiên và nhận phản hồi hữu ích từ Snoop, họ rất sẵn sàng cải thiện. | Thêm **khung gợi ý mở đầu (sentence starter)** hoặc câu hỏi dẫn 1 dòng cho ý chính đầu tiên ngay khi mở Sổ hiểu bài, đồng thời đặt lời nhắc nhẹ ngay sau khi xem xong video (thay vì để người học tự tìm tab) rồi đo lại tỷ lệ chuyển đổi Mở → Viết sau 2 tuần. |

**Kiểm chứng ba giả thuyết ở Bước 1:**
- **H1 (Trợ giảng AI ↔ Hoàn thành & Giữ chân):** **Đúng về mặt tương quan mạnh** (`64,8%` vs `18,2%` xem hết video; `64,3%` vs `30,8%` W1 Retention), nhưng **chưa đủ data thực nghiệm để khẳng định nhân quả** (cần tách selection bias và đọc chất lượng hỏi đáp ở Chặng 3–4).
- **H2 (Kích hoạt W0 ↔ W1 Retention):** **Đúng rõ rệt** — nhóm hoàn thành ≥ 1 video ở tuần đầu có W1 Retention **67,1%** (`94/140`), gần gấp đôi nhóm chưa kích hoạt (**34,0%**, `133/391`), và số video hoàn thành trung bình gấp `17×` (`11,98` vs `0,70`).
- **H3 (Độ dài video ↔ Tỷ lệ xem hết):** **Đúng áp đảo** — tỷ lệ hoàn thành rơi thẳng đứng từ **51,2%** (`< 5p`) xuống **22,0%** (`5–10p`) và **9,8%** (`10–15p`).
