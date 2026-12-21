# Rà soát mục 5.6 — Nguyễn Bá Đức Huy

**Phạm vi** gồm mục 6.2 và 6.3 của báo cáo, từ Trường hợp 2 đến hết phần kiểm soát dựa trên trung bình mẫu con, trang in 53–59. Các liên kết trỏ đến [bản LaTeX sau khi chỉnh sửa](../report/sections/05-06-kiem-soat-chat-luong.tex#L265-L617).

**Kết luận.** Kết quả 5.6, các công thức (5-34) đến (5-37) và các giới hạn kiểm soát trên (UCL) đều khớp với giáo trình. Bản chỉnh sửa giữ cấu trúc hiện tại và các phép tính bổ sung trong Ví dụ 5.12. Nhóm đã làm rõ các giả thiết và ý nghĩa của tín hiệu vượt ngưỡng.

**Đã xử lý 16/16 mục.** Đã tính lại Ví dụ 5.12, biên dịch hai lượt bằng XeLaTeX và kiểm tra trang in 53–59. Bản ghi giữ các nhận xét ban đầu để đối chiếu với phần đã sửa.

## 1. Kiến thức và lập luận

### Ưu tiên cao

- [x] **Bổ sung điều kiện của Kết quả 5.6** ở [dòng 281–294](../report/sections/05-06-kiem-soat-chat-luong.tex#L281-L294). Nêu rõ $n>p$ và $\boldsymbol{\Sigma}$ xác định dương. Khi đó $\mathbf S$ khả nghịch với xác suất 1 và bậc tự do $n-p$ của phân phối $F$ dương.
- [x] **Làm rõ tính độc lập giữa các mẫu con** ở [dòng 447–498](../report/sections/05-06-kiem-soat-chat-luong.tex#L447-L498). Phát biểu rằng toàn bộ $nm$ vectơ quan sát độc lập và cùng có phân phối $N_p(\boldsymbol{\mu},\boldsymbol{\Sigma})$. Giả thiết này cho phép cộng các ma trận Wishart độc lập khi gộp hiệp phương sai. Với $\boldsymbol{\Sigma}$ xác định dương, cần $n\ge 2$, $m\ge 2$ và $n(m-1)\ge p$ để dùng các công thức có $\mathbf S^{-1}$ trong phần này.
- [x] **Phân biệt tín hiệu cảnh báo với kết luận quy trình đã thay đổi** ở [dòng 532–534](../report/sections/05-06-kiem-soat-chat-luong.tex#L532-L534) và [dòng 612–616](../report/sections/05-06-kiem-soat-chat-luong.tex#L612-L616). Cụm “đều cho thấy các đặc trưng chất lượng hiện tại đã khác” khẳng định quá mức. Theo mô hình, ngay cả khi quy trình ổn định, một quan sát mới vẫn có thể nằm ngoài miền dự báo 95%. Giáo trình trang 251 cũng chỉ coi đây là dấu hiệu cần điều tra.

**Câu kết đề xuất**

> Một quan sát nằm ngoài elip dự báo hoặc vượt giới hạn kiểm soát trên là dấu hiệu cho thấy quy trình có thể đã thay đổi. Khi đó, cần kiểm tra nguyên nhân trước khi đưa ra kết luận hoặc thực hiện biện pháp điều chỉnh.

### Những điểm cần làm rõ

- [x] **Điều kiện loại quan sát** ở [dòng 339–342](../report/sections/05-06-kiem-soat-chat-luong.tex#L339-L342). Chỉ loại một điểm khỏi mẫu dùng để thiết lập giới hạn khi có căn cứ cho thấy điểm đó không đại diện cho quy trình ổn định cần theo dõi. Loại điểm chỉ vì vượt ngưỡng có thể làm giảm phương sai ước lượng và thu hẹp miền kiểm soát.
- [x] **Ý nghĩa mức dự báo** ở [dòng 268–275](../report/sections/05-06-kiem-soat-chat-luong.tex#L268-L275) và [dòng 334–337](../report/sections/05-06-kiem-soat-chat-luong.tex#L334-L337). Kết quả 5.6 cho mức bao phủ $1-\alpha$ đối với **một** quan sát tương lai, tính theo phân phối chung của mẫu ban đầu và quan sát mới. Khi cố định một mẫu cụ thể, xác suất có điều kiện có thể khác mức này. Mức 95% cũng không đảm bảo cả chuỗi quan sát tương lai cùng nằm trong miền với xác suất 95%.
- [x] **Tách hai bước trong Ví dụ 5.12** ở [dòng 358–376](../report/sections/05-06-kiem-soat-chat-luong.tex#L358-L376) và [dòng 378–386](../report/sections/05-06-kiem-soat-chat-luong.tex#L378-L386). Bổ sung phép so sánh với ngưỡng 99% ở bước kiểm tra mẫu ban đầu, như bảng dưới đây.

| Bước sau khi loại giai đoạn 11 | Ngưỡng | Cách diễn giải |
|---|---|---|
| Kiểm tra lại 15 quan sát ban đầu | $\chi^2_2(0.01)\approx 9.21$ | Bình phương khoảng cách Mahalanobis lớn nhất là $7.14<9.21$. Không còn điểm nào vượt ngưỡng kiểm tra của Trường hợp 1. |
| Dựng elip dự báo 95% cho một quan sát tương lai | $c^2\approx 8.74$ theo (5-34) | So sánh bình phương khoảng cách của quan sát mới với $8.74$. Việc cả 15 điểm cũ cũng nằm trong elip này là nhận xét bổ sung. |

- [x] **Giải thích hệ số trong UCL** ở [dòng 525–534](../report/sections/05-06-kiem-soat-chat-luong.tex#L525-L534) và [dòng 567–580](../report/sections/05-06-kiem-soat-chat-luong.tex#L567-L580). Gọi $C$ là phân vị của thống kê đã chuẩn hóa và $T^2$ là đại lượng thực tế được vẽ. Viết thêm bước biến đổi để giải thích vì sao hai công thức UCL khác nhau.

$$
\begin{aligned}
\text{Mẫu con đã quan sát}\qquad
\frac{n}{n-1}T_j^2 \le C
&\iff T_j^2 \le \frac{n-1}{n}C,\\
\text{Mẫu con tương lai}\qquad
\frac{n}{n+1}T^2 \le C
&\iff T^2 \le \frac{n+1}{n}C.
\end{aligned}
$$

## 2. Đối chiếu số liệu Ví dụ 5.12

Dùng hai cột đầu của Bảng 5.8, trang 240 giáo trình. Loại cặp $(3135,5326)$ ở giai đoạn 11, giữ số thứ tự giai đoạn ban đầu và tính ma trận hiệp phương sai mẫu với mẫu số $n-1=14$.

| Đại lượng | Báo cáo | Kết quả tính lại |
|---|---:|---:|
| $\bar x_1$ | 3586 | 3585.9333 |
| $\bar x_2$ | 1222 | 1221.9333 |
| $s_{11}$ | 380546 | 380545.6381 |
| $s_{12}$ | 46685 | 46684.7810 |
| $s_{22}$ | 371082 | 371081.6381 |
| $F_{2,13}(0.05)$ | 3.806 | 3.805565 |
| $c^2$ | 8.74 | 8.743042 |
| $\lambda_1$ | 422738 | 422737.6255 |
| $\lambda_2$ | 328890 | 328889.6507 |
| Bán trục lớn (giờ) | 1923 | 1922.5017 |
| Bán trục nhỏ (giờ) | 1696 | 1695.7288 |
| $r_{12}$ | 0.12 | 0.124233 |
| Bình phương khoảng cách lớn nhất (giai đoạn 12) | 7.14 | 7.143362 |
| UCL của biểu đồ $T^2$ cho quan sát tương lai | 8.20 | 8.196602 |

Kết quả cuối khớp sau khi làm tròn. Hai vectơ riêng chuẩn hóa trong báo cáo cũng đúng, xét đến khả năng đổi dấu vectơ riêng. Hai ngưỡng $8.74$ và $8.20$ tương ứng với hai cách biểu diễn cùng một quy tắc vì $\mathrm{UCL}=\frac{15}{16}c^2$.

- [x] **Giữ đủ chữ số ở bước trung gian** tại [dòng 361–398](../report/sections/05-06-kiem-soat-chat-luong.tex#L361-L398). Nếu thay trực tiếp $c^2=8.74$ và hai trị riêng đã làm tròn vào công thức, người đọc thu được $1922.1681$ và $1695.4346$ giờ. Nên tính bằng giá trị đầy đủ, ghi $c^2\approx 8.74304$ khi minh họa và chỉ làm tròn độ dài ở bước cuối.
- [x] **Phân biệt dấu bằng và dấu gần đúng** ở [dòng 361–393](../report/sections/05-06-kiem-soat-chat-luong.tex#L361-L393) và [dòng 434–441](../report/sections/05-06-kiem-soat-chat-luong.tex#L434-L441). Dùng $\approx$ cho trung bình mẫu, ma trận hiệp phương sai, phân vị $F$, trị riêng, vectơ riêng và UCL đã làm tròn.

## 3. Văn phong và thuật ngữ

- [x] Đã biên tập các câu dưới đây. Bảng giữ nguyên số dòng và cách viết của bản trước khi sửa để đối chiếu với [tệp mục 5.6](../report/sections/05-06-kiem-soat-chat-luong.tex).

| Dòng cũ | Cụm từ trước khi sửa | Gợi ý biên tập ban đầu |
|---:|---|---|
| 255 | “Miền mà một quan sát tương lai được kỳ vọng sẽ rơi vào” | “Miền dự báo được xây dựng để chứa một quan sát tương lai với mức bao phủ cho trước.” |
| 255 | “miền dự báo … hay miền tiên đoán” | Dùng “miền dự báo” xuyên suốt. |
| 290 | “Đây đúng là cấu trúc của thống kê Hotelling” | “Biểu thức trên có dạng của thống kê Hotelling $T^2$.” |
| 300 | “Miền dự báo lớn hơn nhiều, vì nó phải chứa cả độ biến động” | “Miền dự báo rộng hơn do tính đến cả biến động của quan sát mới và sai số ước lượng trung bình.” |
| 327 | “Giáo trình chỉ vẽ elip mà không ghi các số liệu trung gian.” | “Từ 15 quan sát còn lại trong Bảng 5.8 của giáo trình, nhóm tính được…” |
| 349 | “các bán trục dài” | “Độ dài các bán trục lần lượt là…” |
| 391 | “Một điểm nằm trên UCL” | “Một điểm vượt giới hạn kiểm soát trên”. Dùng $T^2>\mathrm{UCL}$ để phân biệt với điểm nằm đúng trên đường giới hạn. |
| 397 | “Đến đây, mỗi thời điểm ta chỉ lấy một quan sát.” | “Trong các trường hợp đã xét, mỗi thời điểm chỉ ghi nhận một vectơ quan sát.” |
| 423 | “Điểm đáng chú ý là … và nhờ gộp lại…” | “Ta ước lượng $\boldsymbol{\Sigma}$ từ biến động bên trong từng mẫu con. Ước lượng gộp có $n(m-1)$ bậc tự do.” |
| 444 | “đặc tính của các đặc trưng chất lượng” | “các chỉ tiêu chất lượng” hoặc “đặc điểm của quy trình”, tùy ý muốn diễn đạt. |
| 460 | “Đây là phiên bản mẫu con của Kết quả 5.6.” | “Ta mở rộng Kết quả 5.6 cho trung bình mẫu con.” |
| 475 | “không tham gia vào” | “không được sử dụng để tính trung bình chung” |
| 523 | “Sự thay đổi này có thể tốt hoặc xấu” | “Nếu được xác nhận, sự thay đổi có thể làm tăng hoặc giảm chất lượng của quy trình.” |

- [x] Thống nhất cách dùng “quy trình”, “sự kiện bất thường” và “miền dự báo” trong lời văn, chú thích và nhãn trục. Dùng “elip” cho hai chiều và “ellipsoid” cho trường hợp tổng quát.

## 4. LaTeX, hình và bảng

- [x] **Cảnh báo thiếu ký tự, trang 56–59.** Thử riêng từng ký hiệu cho thấy `\bar{\bar{\mathbf{X}}}` gây cảnh báo khi dùng Times New Roman Bold. Đã thay dấu ngoài bằng `\overline` cho cả chữ hoa và chữ thường. Nhật ký biên dịch toàn báo cáo ghi nhận số cảnh báo thiếu ký tự giảm từ 200 xuống 0.
- [x] **Công thức (5-35), trang 57.** Đã rút gọn [dòng 499–501](../report/sections/05-06-kiem-soat-chat-luong.tex#L499-L501) bằng $\sim$ và $\nu=n(m-1)$. Số hiệu (5-35) hiện nằm cùng dòng với công thức.
- [x] **Hình 12, trang 55.** [Nhãn trục](../report/assets/fig5-12-elip-du-bao.tex#L7-L8) đã thống nhất bằng tiếng Việt. Hai trục dùng cùng tỉ lệ, màu và nét vẽ theo Hình 9–11. Đã đánh dấu giai đoạn 12, điểm xa tâm nhất theo khoảng cách Mahalanobis.
- [x] **Bảng 18, trang 59.** Bảng hiện nằm sau [tiêu đề 6.3.5 và câu giới thiệu](../report/sections/05-06-kiem-soat-chat-luong.tex#L583-L610).

## 5. Trích dẫn và các kết quả nên giữ

- [x] Đã bổ sung trích dẫn trực tiếp bằng `\cite` với khóa `johnson-wichern` đã có trong [danh mục tài liệu tham khảo](../report/sections/noi-dung.tex#L10-L14). Đã ghi rõ Bảng 5.8 và Hình 5.12 thuộc giáo trình. Trong báo cáo hiện tại, hình vẽ lại được đánh số 12.

Nguồn đối chiếu là Richard A. Johnson và Dean W. Wichern, *Applied Multivariate Statistical Analysis*, ấn bản thứ sáu. Các số trang dưới đây là số trang in trên sách.

| Nội dung đã kiểm tra | Trang sách | Kết quả |
|---|---:|---|
| Dữ liệu gốc ở Bảng 5.8 | 240 | Khớp hai cột đầu dùng cho Ví dụ 5.12. |
| Kết quả 5.6 và chứng minh | 247–248 | Đúng dạng phân phối và hệ số. |
| Elip dự báo (5-34) | 248 | Đúng. |
| Ví dụ 5.12 và Hình 5.12 | 248–249 | Đúng cách xử lý giai đoạn 11. Giữ phần tính chi tiết của nhóm. |
| Biểu đồ $T^2$ cho quan sát tương lai | 248–249 | Đúng đại lượng vẽ và UCL. |
| Hiệp phương sai gộp | 249–250 | Đúng công thức và bậc tự do. |
| Phân phối (5-35) và elip (5-36) | 250 | Đúng. |
| Elip dự báo (5-37) | 251 | Đúng. |
| UCL cho trung bình mẫu con đã quan sát và tương lai | 250–251 | Đúng cả hai hệ số. |
| Ba hàng trong Bảng 18 của báo cáo | 248–251 | Các công thức khớp với từng trường hợp. |
