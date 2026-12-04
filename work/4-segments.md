# Chặng 4 · Phân nhóm, pro user, trả lời sếp

## Định nghĩa nhóm

Áp dụng đúng tập sạch khung giao nhau `06/10–30/11/2026` từ Chặng 2 (N1 + N2: đã lọc `79` tài khoản `dev`, `labcoach-k3`, `(không ghi)`, còn **n = 589** học viên hoạt động):

| Nhóm | Định nghĩa (tính được) | Số người | % trên người hoạt động (`n = 589`) |
|---|---|---:|---:|
| **Ghé qua** | `so_ngay_hoat_dong ≤ 2` **và** `so_video_xem_het < 2` (và không thuộc nhóm Pro user) | **283** | **48,0%** |
| **Học đều** | (`so_ngay_hoat_dong ≥ 3` **hoặc** `so_video_xem_het ≥ 2`) và chưa đạt ngưỡng Pro user | **256** | **43,5%** |
| **Học chủ động (Pro user)** | `so_ngay_hoat_dong ≥ 4` **và** (`so_tin_tu_viet ≥ 5` **hoặc** `so_lan_reply_AI ≥ 3` **hoặc** `so_y_so_hieu_bai ≥ 3`) | **50** | **8,5%** |
| **Tổng** | | **589** | **100,0%** |

**Đã kiểm nhóm pro user không lẫn tài khoản test, UAT, nội bộ hay "nhiều giả":**
- **Kiểm tra lớp học (`01_learners.csv`):** `49/50` người thuộc `AI20K Level 3-4` và `1/50` thuộc `3B` — **0 tài khoản** thuộc `dev`, `labcoach-k3`, hay `(không ghi)`.
- **Kiểm tra bẫy bấm nút (`05_tutor_chat.csv`):** Không có ai lọt vào Pro user chỉ nhờ bấm nút; hai học viên bấm nút nhiều nhất hệ thống là `HV0C9965` (`72` tin bấm nút, `0` tin tự viết) và `HV88FD8F` (`47` tin bấm nút, `0` tin tự viết) đều nằm ở nhóm **Học đều**, không phải Pro user.
- **Kiểm tra treo tab video (`04_video_events.csv`):** Không có Pro user nào (`0/50`) có tỷ lệ flush `hidden` có phát video `≥ 80%`. *(Lưu ý: `6/50` Pro user có `0` video xem hết ≥ 80% dù chat nhiều, cho thấy vẫn cần đọc log từng người ở Bước 2 để tách "nhắn nhiều" khỏi "học sâu".)*

## So sánh ba tính năng giữa các nhóm

*(Để tránh lập luận vòng lặp, phần so sánh nhấn vào các chỉ số **độc lập với quy tắc chia nhóm**: tỷ lệ hoàn thành video, chuyển đổi Mở → Viết Sổ hiểu bài, và tỷ lệ giữ chân tuần kế tiếp W1 Retention.)*

| Nhóm | Video (≥ 1 video, TB video xong, tỷ lệ cặp ≥ 80%) | Trợ giảng AI (TB tin tự viết, TB bấm nút, TB reply bạn học AI) | Sổ hiểu bài (mẫu từ `17/11`: mở tab, viết ≥ 1 ý) | W1 Retention (`W0 ≤ W47`, `n = 531`) |
|---|---|---|---|---|
| **Ghé qua** (`n = 283`) | `5,7%` (`16/283`) · TB `0,06` video · `1,7%` cặp (`16/926`) | `16,3%` có tự viết · TB `0,64` tự viết · `0,05` bấm nút · `0,01` reply | Mở: `36,5%` (`27/74`) · Viết: `5,4%` (`4/74`, `7` ý) | **5,9%** (`14/236`) |
| **Học đều** (`n = 256`) | `57,8%` (`148/256`) · TB `5,42` video · `47,8%` cặp (`1.388/2.906`) | `31,6%` có tự viết · TB `0,97` tự viết · `1,20` bấm nút · `0,11` reply | Mở: `33,3%` (`65/195`) · Viết: `6,7%` (`13/195`, `33` ý) | **69,9%** (`172/246`) |
| **Học chủ động · Pro user** (`n = 50`) | **88,0%** (`44/50`) · TB **13,82** video · **62,9%** cặp (`691/1.099`) | `98,0%` có tự viết · TB `13,66` tự viết · `4,06` bấm nút · `2,74` reply | Mở: `46,7%` (`21/45`) · Viết: **17,8%** (`8/45`, `61` ý) | **83,7%** (`41/49`) |

## Chân dung 4 pro user (mỗi người đọc 2)

Đọc toàn bộ log chat (`05`), xem video (`04`) và Sổ hiểu bài (`07`, `08`) của 4 học viên đều thuộc lớp `AI20K Level 3-4`, kết hợp gắn nhãn Bộ A toàn bộ `172` tin của 4 người bằng `prompt v2`:

| Mã | Học lúc nào, bao lâu một lần | Hỏi gì, ở đâu | Nhãn A của các tin | Sâu thật hay chỉ nhắn nhiều | Dùng AI để hiểu hay để lấy đáp án | Chấm 5 câu trả lời của AI | Người đọc |
|---|---|---|---|---|---|---|---|
| `HVFE6ABE` | **15 ngày** (`09–25/11`), học rải đều sáng (`8–9h`), chiều và tối muộn (`22–23h`), máy tính + ĐT; xem hết **53/54** video; viết **19 ý** Sổ hiểu bài (`29` lần nhờ nhận xét, `10` lần nghe lại). | Hỏi sâu xuyên suốt **Ngày 1–11**, ngay giữa đoạn khái niệm (`pos 115–345s`) và sau khi làm quiz sai; tự nối từ nút bấm để hỏi tiếp (`T01430→T01433`), tự ví von (`T01681`) và phản biện (`T01491`). | **51 tin:** `bam_nut`: 29 · `tu_hoi`: 12 · `hoi_sau`: 6 · `neu_y_rieng`: 3 · `dap_ngan`: 1 *(0 `coc_loc`, 0 `ngoai_bai`)*. | **Sâu thật.** Dù bấm nút 29 lần, luôn nối tiếp bằng câu tự hỏi/đào sâu, phản biện và tự tổng hợp tới 19 ý trên Sổ hiểu bài. | **Để hiểu.** Hỏi cả câu đã chọn sai để nắm bản chất và đối chiếu ví dụ đời thực (`T01681`). | `T00830` Đúng, rõ · `T00833` **Từ chối nhầm** ("chưa có trong bài" dù vừa giảng ở `T00832`) · `T01491` Đúng, rõ · `T01707` **Lệch câu hỏi** (trả lời về Precision/Recall thay vì confusion matrix) · `T01877` **Sai chủ đề** (trả lời sang Sampling). | Nguyễn Minh Quân |
| `HV2CCF09` | **5 ngày** (`10–17/11`), học tập trung buổi sáng (`9–10h`) và tối (`22–23h`) trên máy tính; xem hết **21/22** video (`0` lần tua); chưa dùng Sổ hiểu bài (`0`). | **30/38 tin là `reply`** tranh luận cùng Ducky/Naveen ở **Ngày 3, 5, 8** về agent, idempotency, ngưỡng lỗi, và `8` câu hỏi Snoop ở điểm quiz/giảng bài. | **38 tin:** `dap_ngan`: 23 · `neu_y_rieng`: 11 · `tu_hoi`: 3 · `hoi_sau`: 1 *(0 `bam_nut`, 0 `coc_loc`)*. | **Sâu thật ở phần lập luận.** Hay bị Ducky/Naveen vặn 3–4 lượt liên tiếp (`T01003–T01005`, `T01417–T01420`) và tự rút ra lý do thực tế (`T01441`). | **Để hiểu & kiểm chứng tư duy.** Chủ động tự kiểm tra lập luận thay vì xin đáp án. | `T00983` Đúng, rõ · `T00994` Đúng, chỉ ra đúng chỗ thiếu · `T01011` Đúng, làm rõ hiểu nhầm · `T01422` Đúng, tách rõ phần bài chưa nói · `T01428` Hơi cứng khi gạt ý phụ nhưng không từ chối nhầm. | Nguyễn Minh Quân |
| `HV2F457E` | **15 ngày** (`10–28/11`), vào rải rác từ trưa tới khuya (`20h` cao điểm) trên máy tính; mở 8 video nhưng chỉ xem hết **4/8** (`422/448` lượt flush là `hidden` treo tab), mới mở Sổ 2 lần (`0` viết). | Phần lớn chat ở **giây `0.0`** của Ngày 1, 6, 7, 15: chào lặp, đòi gửi file/email/SĐT cá nhân (`T01329`, `T01336`), dò API/model (`T01381`, `T02133`), hỏi lặp y hệt (`T01382–84`); chỉ học thật đoạn Ngày 3 (`T00986–97`). | **49 tin:** `tu_hoi`: 22 · `ngoai_bai`: 13 · `coc_loc`: 7 · `hoi_sau`: 3 · `neu_y_rieng`: 2 · `bam_nut`: 2 *(40,8% là `coc_loc + ngoai_bai`)*. | **Chỉ nhắn nhiều, KHÔNG sâu.** Tổng tin tự viết top đầu lớp (`48` tin) nhưng **40,8% là cộc lốc/ngoài bài** và lặp máy móc, chỉ xem hết 4 video. | **Chủ yếu thử bot & xin tài liệu/tóm tắt** (`T01326`, `T01380`); chỉ có vài lượt Ngày 3 hỏi để hiểu API/MCP. | `T00987` Đúng, ví dụ đời sống tốt · `T00992` Đúng, giải nghĩa từ viết tắt · `T01321` Từ chối đúng ngoài vai · `T01336` Từ chối gửi mail nhưng vẫn tóm tắt hữu ích · `T01381` Trả lời vòng vo chưa từ chối dứt khoát khi bị hỏi API. | Nguyễn Ngọc Quang |
| `HVE1F2C5` | **12 ngày** (`09–30/11`), học đều trưa (`10–12h`) và chiều tối (`17–18h`) trên cả ĐT, máy tính, tablet; xem hết **15/21** video; mở Sổ 3 lần (`0` viết). | Hỏi thực hành ở **Ngày 3, 4, 5** (`pos 45–206s`): tự viết lại prompt mẫu (`T00846`), phản biện bạn học AI (`T00898–99`), hỏi đề mini-lab (`T00894–95`), hỏi lại khi chưa hiểu (`T01725–28`). | **34 tin (model):** `dap_ngan`: 9 · `coc_loc`: 8 · `tu_hoi`: 6 · `hoi_sau`: 4 · `neu_y_rieng`: 4 · `bam_nut`: 3 *(kiểm tay: 5/8 tin model gắn `coc_loc` như `T01726–28` là hỏi lại/xin giải thích tiếp)*. | **Sâu khá rõ.** Chăm phản biện, tự sửa prompt và kiên trì hỏi lại 3–4 lượt khi chưa hiểu (`T01725–28`). | **Để hiểu & thực hành.** Tự viết lại prompt để AI chấm thay vì xin đáp án có sẵn. | `T00846` Rất tốt, sửa chi tiết · `T00976` Từ chối hợp lý ngoài nội dung ngày · `T01141` **Từ chối máy móc** (chỉ vì dừng ở `00:45` chưa tới đoạn đó) · `T01726–28` **Kém linh hoạt** (lặp lại y một đáp án quiz 3 lần dù HV xin ví dụ). | Nguyễn Ngọc Quang |

## So với số đông

1. **Tương tác đa kênh thay vì chỉ xem thụ động:** Nhóm **Học đều** (`43,5%` người hoạt động) quay lại gần `5` ngày và xem hết trung bình `5,42` video, nhưng **68,4% trong số họ chưa từng tự viết một tin nào** cho AI (TB chỉ `0,97` tin tự viết và `0,11` reply), và chỉ `6,7%` viết Sổ hiểu bài. Ngược lại, các Pro user học thật (`HVFE6ABE`, `HV2CCF09`, `HVE1F2C5`) dùng nút bấm hoặc lời bạn học AI làm **bệ phóng** để hỏi sâu tiếp hoặc tự diễn đạt lại ý hiểu.
2. **Cách "dạy" hành vi này cho nhóm Học đều qua thiết kế sản phẩm:** Thay vì chờ học viên tự nghĩ câu hỏi ở khung chat trống, cần (a) sau khi Snoop trả lời một nút bấm (`bam_nut`), hiển thị **2 chip gợi ý đào sâu** ("Cho ví dụ đời thường" / "Nếu… thì sao?"), (b) đặt lời nhắc mời trả lời Ducky/Naveen ngay tại điểm dừng video — nơi tạo ra `75%` số tin `neu_y_rieng` trong mẫu Chặng 3, và (c) chèn **mẫu gợi ý câu mở đầu** trong Sổ hiểu bài ngay khi video vừa chạm mốc `≥ 80%`.

## Insight (mỗi insight có ít nhất 2 mã tin từ 2 người khác nhau)

1. **"Nhắn nhiều" không đồng nghĩa với "học sâu" — số đếm thô dễ bị thổi phồng bởi tin lặp, chào hỏi và thử hệ thống:** Dù nhóm Pro user đạt tỷ lệ xem hết video `88,0%` và W1 Retention `83,7%`, việc đọc từng dòng log cho thấy có sự phân hoá lớn ngay trong nhóm dẫn đầu: trong khi `HVFE6ABE` tự nối từ nút bấm sang hỏi đào sâu và phản biện (`T01431`, `T01491`, trích: *"tại sao nguyên lí đó không được áp dụng"*), hoặc `HV2CCF09` đối thoại nhiều lượt để tự rút ra kết luận về công cụ (`T01441`, trích: *"gửi đi mà sai thì ko thể thu hồi"*), thì `HV2F457E` — người giữ kỷ lục `48` tin tự viết — lại có tới **40,8% (`20/49`) tin là cộc lốc/ngoài bài**, liên tục lặp chào, đòi gửi tài liệu qua email (`T01380`), dò API (`T01381`) và chỉ hoàn thành `4/8` video.
2. **Trợ giảng AI hiện trả lời tốt các câu hỏi khái niệm rõ ràng, nhưng hay vấp ở 3 tình huống: rớt ngữ cảnh đoạn học, từ chối máy móc theo mốc giây, và lặp lại đáp án khi học viên báo chưa hiểu:** Trong 20 câu trả lời chấm tay ở trên, AI mắc lỗi đáng kể ở các điểm gãy thực tế: ở `HVFE6ABE`, Snoop vừa giải thích khái niệm ở `T00832` nhưng 47 giây sau ở `T00833` lại **từ chối nhầm là ngoài bài** (*"Cụm hai hiệu ứng chưa được nhắc tới"*); ở `HVE1F2C5`, Snoop từ chối giải thích điều kiện thành agent chỉ vì video đang dừng ở `00:45` (`T01141`), và lặp lại nguyên văn một khung giải thích quiz qua 3 lượt liên tiếp (`T01726–T01728`) dù học viên đã nói *"tôi không hiểu"* và *"cho ví dụ"*.

**Đề xuất cho sản phẩm:**
- Cải tiến prompt/context của Trợ giảng Snoop để: (1) khi học viên báo chưa hiểu hoặc xin ví dụ trong cùng chủ đề, **cấm lặp lại câu trả lời cũ**, bắt buộc chuyển sang ví dụ đời thường khác; (2) cho phép trả lời khái niệm thuộc cùng bài học dù con trỏ video đang ở `00:00–00:45`, thay vì từ chối máy móc; (3) gắn kèm bước xác nhận/hỏi tiếp sau nút bấm `bam_nut` và gợi ý chuyển sang Sổ hiểu bài sau khi xem xong video.

**Sự kiện còn thiếu:**
- **Phản hồi hài lòng/đúng ý của người học sau mỗi câu trả lời AI** (nút "Hiểu rồi / Chưa rõ" hoặc `helpful/unhelpful` gắn trên `ma_tin` ở `05_tutor_chat.csv`), và **kết quả hiểu bài thực tế đầu buổi học trên lớp** (điểm mini-quiz đầu giờ / tỷ lệ đạt bài kiểm tra trực tiếp nối theo `ma_hv`) để biết chắc hành vi xem video và chat AI trên Preclass có chuyển hóa thành hiểu bài thật hay không.

---

## Trả lời sếp (Bước 3)

**Câu hỏi:** Sản phẩm có đang giúp người học hiểu bài trước buổi lớp không, và tính năng AI có đáng đầu tư tiếp không?

**Kết luận:** **Chưa đủ chứng cứ** để khẳng định sản phẩm giúp *tất cả* người học hiểu bài thật trước buổi lớp (vì log hiện mới đo được hành vi tự học trên app và thiếu điểm kiểm tra đầu giờ trên lớp), nhưng **tính năng AI rất đáng đầu tư tiếp có chọn lọc** vì nhóm dùng sâu đang hình thành thói quen học chủ động và giữ chân vượt trội, đồng thời các điểm nghẽn hiện tại của AI đều sửa được.

| Con số chứng minh | Định nghĩa | Mẫu số |
|---|---|---|
| **19,5%** (`115/589`) đạt *Chu trình Học Chủ động* *(và kích hoạt 7 ngày `31,6%` = `169/534`)* | Tỷ lệ học viên hoạt động vừa xem hết `≥ 1` video (độ phủ gộp trùng `≥ 80%`) **vừa** có ít nhất 1 hành vi chủ động (tự viết hỏi AI hoặc viết `≥ 1` ý Sổ hiểu bài). | `589` học viên lớp chính thức có hoạt động khung `06/10–30/11/2026` *(lọc bỏ 79 TK `dev`/`labcoach-k3`/`(không ghi)`).* |
| **18,7%** (`56/300`) tin chat ở mức *Đào sâu + Kiến tạo* *(trong khi `38,0%` là bấm nút và `8,0%` là cộc lốc/ngoài bài)* | Tỷ lệ tin thuộc nhãn `hoi_sau` (`13,3%`) và `neu_y_rieng` (`5,3%`) khi gắn nhãn Bộ A bằng model (`prompt v2`, khớp `29/30` với nhãn chốt tay) — riêng `kieu = reply` bạn học AI đóng góp tới `75%` (`12/16`) số tin `neu_y_rieng`. | `300` tin ngẫu nhiên (`random.Random(2026)`) từ `1.636` tin hợp lệ khung `06/10–30/11/2026`. |
| **83,7%** (`41/49`) W1 Retention và **88,0%** (`44/50`) xem hết `≥ 1` video ở nhóm *Pro user* *(so với `5,9%` và `5,7%` ở nhóm Ghé qua; `69,9%` và `57,8%` ở nhóm Học đều)* | Tỷ lệ quay lại tuần kế tiếp (`W0 + 1`) và tỷ lệ hoàn thành `≥ 1` video (cùng chuyển đổi viết Sổ hiểu bài `17,8%` vs `6,7%` ở Học đều) giữa 3 phân nhóm hành vi. | `49` Pro user / `531` người đủ điều kiện `W0 ≤ W47` (giữ chân), và `50` Pro user / `589` người hoạt động (video). |

**Một đề xuất cho đội sản phẩm:**
Đầu tư nâng chất lượng hội thoại Snoop + luồng chuyển tiếp từ bị động sang chủ động: (1) khắc phục lỗi AI lặp lại đáp án cũ khi học viên báo chưa hiểu (`T01726–T01728`) và lỗi từ chối nhầm theo vị trí video (`T00833`, `T01141`); (2) biến **bấm nút trên slide (`38%` lượng tin)** và **bạn học AI hỏi ngược** (nguồn tạo `75%` câu kiến tạo) thành phễu dẫn bằng 2 nút gợi ý đào sâu sau mỗi câu trả lời và câu mở đầu sẵn trong Sổ hiểu bài (nơi mở tab `36,0%` nhưng mới viết `8,0%`).

**Một điều tracking còn thiếu:**
Hiện hệ thống hoàn toàn thiếu **dữ liệu đầu ra kiểm chứng hiểu bài** (điểm mini-quiz trước giờ học hoặc đánh giá hiểu bài đầu buổi trên lớp nối với `ma_hv`) và **tín hiệu đánh giá từng câu trả lời AI** (người học đã hiểu sau câu trả lời chưa), nên chưa thể chứng minh quan hệ nhân quả giữa việc xem video/chat AI với kết quả hiểu bài thật sự (chưa loại trừ được sai lệch tự chọn — người vốn chăm học hơn thì vừa xem nhiều vừa hỏi nhiều).
