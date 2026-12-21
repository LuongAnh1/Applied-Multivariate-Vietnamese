# Rà soát phần khoảng tin cậy đồng thời của mục 5.4 — Vũ Công Hiệp

Theo [phân công của nhóm](../README.md#phân-công-viết), Hiệp phụ trách [mục 4.2 của báo cáo](../report/sections/05-04-mien-tin-cay.tex#L275-L1005). Bản trước khi sửa ở commit `15c8abe`. Các số dòng dưới đây trỏ đến bản đã sửa. Nguồn đối chiếu gồm [quy chuẩn viết báo cáo](quy-chuan-viet-bao-cao.md) và Johnson và Wichern, *Applied Multivariate Statistical Analysis*, ấn bản thứ sáu, tr. 223–231 và 258–260 (trang 244–252 và 279–281 của tệp PDF).

**Đánh giá chung**

Đã xử lý 20 điểm trong mục 4.2 (trang in 18–29). Các công thức (5-20)–(5-27) giữ nguyên ý nghĩa và số hiệu. Hai ví dụ giữ nguyên kết luận sau khi tính lại từ mẫu gốc. Bản sửa phân biệt mức tin cậy của toàn bộ họ khoảng với mức tin cậy khi chỉ báo cáo một số trung bình hoặc hiệu. Hình 5, Hình 7 và Bảng 8 dùng cùng cách làm tròn với mục 4.1 và 4.3.

## 1. Lập luận và phạm vi áp dụng

- [x] **Phân biệt độ tin cậy của cả họ khoảng với độ tin cậy của một nhóm khoảng.** Ở [dòng 435–479](../report/sections/05-04-mien-tin-cay.tex#L435-L479), biến cố bao phủ mọi tổ hợp tuyến tính tương đương với $T^2\le c^2$, có xác suất $1-\alpha$ dưới mô hình chuẩn. Khi chỉ giữ một số hướng, độ tin cậy chung ít nhất bằng $1-\alpha$.

- [x] **Giới hạn phép chia ở các hướng khác vectơ không.** Ở [dòng 405–457](../report/sections/05-04-mien-tin-cay.tex#L405-L457), điều kiện $\mathbf a\ne\mathbf0$ đi cùng cả hai dấu cực đại. Nếu $\bar{\mathbf X}=\boldsymbol\mu$, mọi hướng khác không đều đạt cực đại bằng 0. Kết quả 5.3 nêu rõ $n>p$ và xử lý riêng khoảng suy biến $[0,0]$.

- [x] **Phân biệt thống kê ngẫu nhiên với giá trị quan sát.** Ở [dòng 286–298](../report/sections/05-04-mien-tin-cay.tex#L286-L298) và [dòng 349–403](../report/sections/05-04-mien-tin-cay.tex#L349-L403), bản sửa ghi đủ tham số của phân phối Wishart, dùng $\bar Z$ và $\bar{\mathbf X}$ khi xét phân phối, rồi chuyển sang $\bar z$ và $\bar{\mathbf x}$ khi thay mẫu. Khoảng $t$ áp dụng cho hướng chọn trước.

- [x] **Hoàn thiện lập luận về hình chiếu.** Ở [dòng 481–520](../report/sections/05-04-mien-tin-cay.tex#L481-L520), Kết quả 5A.2 và 5A.3 giải thích hình chiếu trên mặt phẳng. Với một trục, tính lồi của ellipsoid bảo đảm hình chiếu nhận đủ các giá trị giữa hai đầu mút.

- [x] **Nêu điều kiện để khoảng rộng hơn hẳn.** Ở [dòng 886–902](../report/sections/05-04-mien-tin-cay.tex#L886-L902), hai hệ số bằng nhau khi $p=1$. Với $p>1$, phần dải nằm ngoài ellipsoid có xác suất dương, nên $c>t_{n-1}(\alpha/2)$.

- [x] **Làm rõ việc chọn tổ hợp sau khi xem mẫu.** Ở [dòng 476–479](../report/sections/05-04-mien-tin-cay.tex#L476-L479) và [dòng 983–1003](../report/sections/05-04-mien-tin-cay.tex#L983-L1003), các khoảng $T^2$ cho phép chọn hướng sau khi xem dữ liệu. Chỉ báo cáo khoảng $t$ sau khi kiểm định chung bác bỏ $H_0$ không tự động bảo đảm mức 95% có điều kiện hay đồng thời.

## 2. Ví dụ 5.4 và Hình 5

Tính căn bậc bốn của từng số đo trong [42 cặp ở Bảng 5](../report/sections/05-04-mien-tin-cay.tex#L110-L165) rồi tính hiệp phương sai mẫu với mẫu số 41. Kết quả là $\bar{\mathbf x}\approx(0{,}564258;\,0{,}602981)'$, $s_{11}\approx0{,}01435023$, $s_{12}\approx0{,}01171547$, $s_{22}\approx0{,}01454530$. Với $F_{2,40}(0{,}05)\approx3{,}231727$, ta có $c^2\approx6{,}625040$ và $c\approx2{,}573915$.

- [x] **Dùng cùng dữ liệu với Ví dụ 5.3 và 5.6.** Ở [dòng 522–551](../report/sections/05-04-mien-tin-cay.tex#L522-L551), đầu dưới của khoảng cho $\mu_1$ là 0,516680, làm tròn thành 0,517. Sách ghi 0,516 do làm tròn sớm. Câu đối chiếu ở [dòng 1116–1118](../report/sections/05-04-mien-tin-cay.tex#L1116-L1118) của mục 4.3 đã được cập nhật vì hai bảng nay khớp nhau.

- [x] **Tính lại điểm $A$ và hiệu hai trung bình.** Ở [dòng 585–606](../report/sections/05-04-mien-tin-cay.tex#L585-L606), $T^2(A)\approx29{,}285>6{,}625$. Điểm $A$ vẫn nằm trong hai hình chữ nhật và ngoài elip. Khoảng cho $\mu_2-\mu_1$ là $[0{,}009;\,0{,}068]$, cho thấy trung bình của căn bậc bốn mức bức xạ khi mở cửa cao hơn khi đóng cửa.

- [x] **Đồng bộ Hình 5 với Hình 4 và Hình 8.** Ở [dòng 553–583](../report/sections/05-04-mien-tin-cay.tex#L553-L583), tâm, góc và bán trục của elip trùng với Ví dụ 5.3. Tiếp điểm bên phải là $(0{,}611835;\,0{,}641823)$. Hai nửa độ dài hình chiếu là 0,047577 và 0,047899. Chú thích ghi rõ phần nhóm bổ sung so với Hình 5.2 của sách.

## 3. Ví dụ 5.5, Bảng 6 và Hình 6–7

Đã đối chiếu [87 quan sát trong Bảng 6](../report/sections/05-04-mien-tin-cay.tex#L615-L664) với Bảng 5.2 của giáo trình (tr. 228). Ba tổng cột là 45 813, 4 758 và 2 186. Giữ đính chính của Hiệp ở [dòng 666–680](../report/sections/05-04-mien-tin-cay.tex#L666-L680) vì $\bar x_1=45\,813/87\approx526{,}59$, trong khi tr. 227 in 526,29.

- [x] **Diễn giải đúng đường tham chiếu Q–Q.** Ở [dòng 682–709](../report/sections/05-04-mien-tin-cay.tex#L682-L709), tính theo $q_j=\Phi^{-1}((j-0{,}5)/87)$ cho $r_Q$ lần lượt bằng 0,99463, 0,98596 và 0,99454. Bản sửa gọi 26, 31, 33 và 83 là các giá trị trên đường tham chiếu của biến ngôn ngữ.

- [x] **Tách giả thiết chuẩn nhiều chiều khỏi lập luận mẫu lớn.** Ở [dòng 711–718](../report/sections/05-04-mien-tin-cay.tex#L711-L718), ba đồ thị Q–Q đánh giá từng phân phối biên. Mức bao phủ chính xác khi dùng phân vị $F$ dựa trên mô hình chuẩn nhiều chiều. [Kết quả 5.5](../report/sections/05-05-pham-minh-hieu.tex#L64-L80) dùng phân vị $\chi^2$ và cho kết quả xấp xỉ khi $n-p$ lớn.

- [x] **Giữ đủ chữ số của phân vị đến bước cuối.** Ở [dòng 720–736](../report/sections/05-04-mien-tin-cay.tex#L720-L736), tính lại được $F_{3,84}(0{,}05)\approx2{,}713227$, $c^2\approx8{,}333483$ và $c\approx2{,}886777$. Giáo trình dùng $F\approx2{,}7$ nên thu được $c^2\approx8{,}29$. Các khoảng cho hiệu dưới đây dùng $c\sqrt{(s_{ii}+s_{kk}-2s_{ik})/87}$.

| Hiệu | Trước khi sửa | Khoảng tính lại từ 87 quan sát |
|---|---|---|
| $\mu_2-\mu_3$ | [26,44; 32,68] | [26,43; 32,69] |
| $\mu_1-\mu_2$ | [450,65; 493,15] | [450,59; 493,20] |
| $\mu_1-\mu_3$ | [478,80; 524,12] | [478,74; 524,18] |

- [x] **Cập nhật phép so sánh hai cách lập khoảng.** Ở [dòng 738–762](../report/sections/05-04-mien-tin-cay.tex#L738-L762), trừ chéo các đầu mút chưa làm tròn cho $\mu_2-\mu_3$ được $[24{,}60;\,34{,}53]$. Khi giữ cố định hai phương sai, cỡ mẫu và hệ số $c$, hiệp phương sai càng lớn thì khoảng tính trực tiếp cho hiệu càng hẹp. Giữ lưu ý về hai thang điểm CLEP và CQT.

- [x] **Tính các elip từ ma trận chưa làm tròn.** Ở [dòng 764–786](../report/sections/05-04-mien-tin-cay.tex#L764-L786), đặt $d_i=\bar x_i-\mu_i$ và viết $A d_i^2-2B d_i d_k+C d_k^2\le c^2$. Các hệ số dưới đây lấy từ nghịch đảo ma trận con của ma trận hiệp phương sai mẫu, nhân với 87.

| Cặp $(i,k)$ | $A$ | $B$ | $C$ |
|---|---:|---:|---:|
| (2,3) | 0,849733 | 0,859910 | 4,634530 |
| (1,2) | 0,029266 | 0,138801 | 1,348474 |
| (1,3) | 0,023673 | 0,227422 | 5,949118 |

- [x] **Làm rõ ý nghĩa và tỉ lệ của Hình 7.** Ở [dòng 788–844](../report/sections/05-04-mien-tin-cay.tex#L788-L844), mỗi trục được chuẩn hóa theo nửa độ dài khoảng. Nhãn đầu phải đặt tại $u=1$. Ngưỡng vẫn tính với $p=3$. Dưới mô hình chuẩn, mỗi elip xét riêng có độ bao phủ $P(F_{2,85}\le85c^2/(2\cdot86))\approx98{,}04\%$.

## 4. So sánh độ dài và kiểm tra Bảng 7–8

- [x] **Giữ số liệu Bảng 7 và chỉnh cách ghi phân vị.** Tại [dòng 904–956](../report/sections/05-04-mien-tin-cay.tex#L904-L956), cả năm hàng đều khớp phép tính độc lập, kể cả mức tăng 93% và 437% khi $n=15$. Phân vị $t_{99}(0{,}025)\approx1{,}984$ khác số 1,970 ở tr. 231 của sách. Giới hạn dùng $\Phi^{-1}(0{,}975)\approx1{,}960$.

- [x] **Đồng bộ Bảng 8 với hai ví dụ và Bảng 9.** Ở [dòng 957–986](../report/sections/05-04-mien-tin-cay.tex#L957-L986), khoảng cho từng trung bình bằng $\bar x_i\pm k\sqrt{s_{ii}/n}$ với $k=t_{n-1}(0{,}025)$ hoặc $k=c$. Độ dài tăng $100(c/t_{n-1}(0{,}025)-1)\%$, lần lượt 27,45% và 45,21%.

| Ví dụ | Trung bình | Khoảng $t$ riêng lẻ | Khoảng $T^2$ đồng thời |
|---|---|---|---|
| 5.4 | $\mu_1$ | [0,527; 0,602] | [0,517; 0,612] |
| 5.4 | $\mu_2$ | [0,565; 0,641] | [0,555; 0,651] |
| 5.5 | $\mu_1$ | [510,34; 542,83] | [503,00; 550,17] |
| 5.5 | $\mu_2$ | [52,30; 57,08] | [51,21; 58,16] |
| 5.5 | $\mu_3$ | [24,10; 26,15] | [23,64; 26,61] |

Ở [dòng 846–884](../report/sections/05-04-mien-tin-cay.tex#L846-L884), khi các thành phần độc lập, xác suất bao phủ đồng thời của $p$ khoảng $t$ riêng lẻ bằng $(1-\alpha)^p$. Với sáu thành phần, $0{,}95^6\approx0{,}7351$.

## 5. Văn phong và bố cục PDF

- [x] **Rút gọn phần dẫn và các kết quả lặp lại.** Ở [dòng 278–347](../report/sections/05-04-mien-tin-cay.tex#L278-L347), phần dẫn nêu bài toán kiểm soát xác suất có ít nhất một khoảng không chứa giá trị cần ước lượng. Giữ chứng minh tính xác định dương của $\mathbf S$ và bổ đề cực đại hóa.

- [x] **Giảm lặp công thức và dùng tham chiếu tự động.** Các công thức (5-20)–(5-27) có nhãn riêng. Các khoảng tại [dòng 463–467](../report/sections/05-04-mien-tin-cay.tex#L463-L467) và [dòng 848–853](../report/sections/05-04-mien-tin-cay.tex#L848-L853) được viết gọn theo chỉ số $i$. Các chứng minh kết thúc bằng ô vuông đen ở lề phải.

- [x] **Đưa hình và bảng về sát đoạn giải thích.** Hình 5 nằm trong Ví dụ 5.4 trước phần xét điểm $A$. Bảng 6 đứng trước phần tính trung bình. Hình 6 đứng trước nhận xét về từng biến. Phần so sánh các hệ số elip với giáo trình được đưa vào thân bài.
