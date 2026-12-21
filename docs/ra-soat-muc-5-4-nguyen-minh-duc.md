# Rà soát phần Bonferroni của mục 5.4 — Nguyễn Minh Đức

Theo [phân công của nhóm](../README.md#phân-công-viết), Đức phụ trách [mục 4.3 từ phương pháp Bonferroni đến hết kết luận](../report/sections/05-04-mien-tin-cay.tex#L877-L1154), trang in 33–37 của báo cáo. Bản gốc ở commit `551dc6d`. Các số dòng dưới đây trỏ đến bản sau khi sửa. Nguồn đối chiếu gồm [quy chuẩn viết báo cáo](quy-chuan-viet-bao-cao.md), Johnson và Wichern, *Applied Multivariate Statistical Analysis*, ấn bản thứ sáu, tr. 232–234 (trang 253–255 của tệp PDF), cùng [42 cặp số liệu ở Ví dụ 5.3](../report/sections/05-04-mien-tin-cay.tex#L110-L165).

**Đánh giá chung**

Các công thức (5-28), (5-29) và (5-30) đúng. Hai khoảng Bonferroni trong Ví dụ 5.6 khớp với giáo trình và vẫn đúng đến ba chữ số thập phân khi tính lại từ dữ liệu gốc. Với hai trung bình đã chọn, khoảng Bonferroni ngắn hơn khoảng $T^2$ khoảng 9,60%. Với bốn tổ hợp định trước, thứ tự đảo lại trong chính ví dụ này.

Đã xử lý 15 điểm trong mục 4.3. Bảng 9 và Hình 8 dùng cùng dữ liệu với Ví dụ 5.3 đã sửa. Bảng 10 được tính lại từ các phân vị chưa làm tròn và ghi rõ hai ô khác giáo trình. Hình 8 nằm trong Ví dụ 5.6, trước phần so sánh độ dài.

## 1. Kiến thức và lập luận

- [x] **Phân biệt số biến $p$ với số phát biểu $m$.** Ở [dòng 887–890](../report/sections/05-04-mien-tin-cay.tex#L887-L890), $p$ đếm số biến còn $m$ đếm số tổ hợp đã chọn trước. Tại [dòng 1131–1141](../report/sections/05-04-mien-tin-cay.tex#L1131-L1141), hai trung bình cùng hiệu và tổng của chúng minh họa trường hợp $p=2$ và $m=4$.

- [x] **Nêu rõ xác suất được kiểm soát.** Ở [dòng 892–907](../report/sections/05-04-mien-tin-cay.tex#L892-L907), biến cố $C_i$ ứng với việc khoảng thứ $i$ chứa giá trị cần ước lượng. Xác suất có ít nhất một khoảng không chứa giá trị tương ứng không vượt quá $\sum_i\alpha_i$. Các mức sai số được chọn trước sao cho tổng không vượt quá $\alpha$. Bất đẳng thức không yêu cầu các biến cố độc lập.

- [x] **Nối bất đẳng thức với khoảng cho tổ hợp tuyến tính.** Ở [dòng 911–934](../report/sections/05-04-mien-tin-cay.tex#L911-L934), thống kê $t$ của mỗi tổ hợp có phân phối Student với $n-1$ bậc tự do. Khi chia đều mức sai số, bản sửa dùng khoảng

$$
I_i=\left[\mathbf a_i'\bar{\mathbf x}
\ \pm\ t_{n-1}\!\left(\frac{\alpha}{2m}\right)
\sqrt{\frac{\mathbf a_i'\mathbf S\mathbf a_i}{n}}\right].
$$

Với các vectơ đơn vị theo trục tọa độ và $m=p$, [dòng 936–950](../report/sections/05-04-mien-tin-cay.tex#L936-L950) cho (5-29). Điều kiện $n>p$ được nêu khi so sánh với khoảng Hotelling. Riêng bất đẳng thức Bonferroni không đòi hỏi điều kiện đó.

- [x] **Phân biệt độ tin cậy của elip và các hình chữ nhật.** Ở [dòng 1015–1028](../report/sections/05-04-mien-tin-cay.tex#L1015-L1028), mức 90% là cận dưới của độ tin cậy chung khi dùng hai khoảng $t$ riêng lẻ. Dưới mô hình chuẩn, elip có độ bao phủ 95%. Cả hai hình chữ nhật Bonferroni và $T^2$ đều có độ bao phủ ít nhất 95%.

- [x] **Giới hạn kết luận về việc chọn phương pháp.** Ở [dòng 1066–1074](../report/sections/05-04-mien-tin-cay.tex#L1066-L1074), elip và hình chữ nhật Bonferroni đều được xem là miền tin cậy chung. Phần kết luận ở [dòng 1143–1153](../report/sections/05-04-mien-tin-cay.tex#L1143-L1153) phân biệt các khoảng riêng lẻ, các khoảng đồng thời cho tổ hợp định trước và các khoảng $T^2$ dùng được cả khi chọn hướng sau khi xem dữ liệu.

## 2. Tính lại Ví dụ 5.6 và Bảng 9

Đã lấy căn bậc bốn của 42 cặp số đo theo đúng thứ tự lò ở Bảng 5, tính $\mathbf S$ với mẫu số 41 và giữ đủ chữ số ở các bước trung gian. Đây là các trung bình trên thang căn bậc bốn. Với $n=42$, $p=2$ và $\alpha=0{,}05$, các giá trị dùng để đối chiếu là

$$
\bar{\mathbf x}'\approx[0{,}56425751\,;\,0{,}60298124],\qquad
\sqrt{s_{11}/42}\approx0{,}01848438,\qquad
\sqrt{s_{22}/42}\approx0{,}01860958.
$$

Mỗi khoảng dưới đây có dạng $\bar x_i\pm k\sqrt{s_{ii}/42}$. Cột độ dài ghi theo thứ tự $\mu_1$ rồi $\mu_2$ và được tính trước khi làm tròn các đầu mút.

| Phương pháp | Hệ số $k$ | Khoảng cho $\mu_1$ | Khoảng cho $\mu_2$ | Độ dài tương ứng |
|---|---:|---:|---:|---:|
| $t$ riêng lẻ | 2,019541 | $[0{,}526928\,;\,0{,}601587]$ | $[0{,}565398\,;\,0{,}640564]$ | 0,074660 và 0,075166 |
| Bonferroni | 2,326723 | $[0{,}521249\,;\,0{,}607266]$ | $[0{,}559682\,;\,0{,}646281]$ | 0,086016 và 0,086599 |
| $T^2$ | 2,573915 | $[0{,}516680\,;\,0{,}611835]$ | $[0{,}555082\,;\,0{,}650881]$ | 0,095154 và 0,095799 |

- [x] **Thống nhất đầu vào với phần của Cường.** Ở [dòng 954–977](../report/sections/05-04-mien-tin-cay.tex#L954-L977), các trung bình và sai số chuẩn được tính từ 42 cặp số đo đã biến đổi. Với $\alpha_i=0{,}025$, mỗi đuôi nhận xác suất $0{,}0125$ và $t_{41}(0{,}0125)\approx2{,}326723$.

- [x] **Cập nhật Bảng 9.** Ở [dòng 978–1013](../report/sections/05-04-mien-tin-cay.tex#L978-L1013), đầu trên của khoảng $t$ riêng lẻ cho $\mu_1$ là 0,602, đầu dưới của khoảng $T^2$ cho $\mu_1$ là 0,517 và hệ số $T^2$ là 2,574. Tiêu đề cột nêu thứ tự hai độ dài. Bản sửa giải thích chênh lệch 0,001 so với [Bảng 8 của Hiệp](../report/sections/05-04-mien-tin-cay.tex#L837-L849) do các bước làm tròn khác nhau.

- [x] **Chỉ rõ cơ sở của mức giảm khoảng 10%.** Ở [dòng 1019–1024](../report/sections/05-04-mien-tin-cay.tex#L1019-L1024), lấy độ dài khoảng $T^2$ làm gốc, mức giảm tương đối là $1-2{,}326723/2{,}573915\approx9{,}60\%$ cho cả hai thành phần.

## 3. Hình 8 và quan hệ giữa các miền

- [x] **Đồng bộ tọa độ trên hình với phép tính.** Ở [dòng 1030–1064](../report/sections/05-04-mien-tin-cay.tex#L1030-L1064), tâm, góc và bán trục trùng với [Hình 4](../report/sections/05-04-mien-tin-cay.tex#L213-L248). Các đỉnh hình chữ nhật dùng đầu mút sáu chữ số thập phân. Với các thông số vẽ này, sai lệch giữa nửa độ rộng hình chiếu của elip và nửa độ dài khoảng $T^2$ tính từ mẫu nhỏ hơn $10^{-6}$ ở cả hai trục.

- [x] **Minh họa rõ quan hệ giữa hình chữ nhật Bonferroni và elip.** Hai điểm $B$ và $C$ trên hình được giải thích ở [dòng 1066–1074](../report/sections/05-04-mien-tin-cay.tex#L1066-L1074). Mỗi miền có những điểm nằm ngoài miền kia.

| Điểm trên thang căn bậc bốn | Trong hình chữ nhật Bonferroni | $T^2$ tại điểm | Trong elip 95% |
|---|---|---:|---|
| $B=(0{,}525\,;\,0{,}640)$ | Có | 44,7364 | Không |
| $C=(0{,}608\,;\,0{,}647)$ | Không | 6,1821 | Có |

Các giá trị được tính bằng $42(\bar{\mathbf x}-\boldsymbol{\mu}_0)'\mathbf S^{-1}(\bar{\mathbf x}-\boldsymbol{\mu}_0)$ rồi so với $c^2\approx6{,}62504$. Hai điểm này là minh họa bổ sung của nhóm.

## 4. Kiểm tra công thức (5-30) và Bảng 10

Với cùng một tổ hợp đã chọn và cùng mẫu, hai độ dài đều có thừa số $2\sqrt{\mathbf a'\mathbf S\mathbf a/n}$. Sau khi giản ước, tỉ số ở [dòng 1078–1091](../report/sections/05-04-mien-tin-cay.tex#L1078-L1091) đúng như giáo trình, tr. 234. Với $m=p$ và mức tin cậy chung 95%, kết quả tính lại từ các phân vị đuôi phải như sau.

| $n$ | $p=2$ | $p=4$ | $p=10$ |
|---:|---:|---:|---:|
| 15 | 0,876561 | 0,692817 | 0,288829 |
| 25 | **0,894675** | 0,749391 | 0,484436 |
| 50 | 0,905985 | 0,783050 | 0,582767 |
| 100 | 0,911025 | 0,797617 | 0,621949 |
| $\infty$ | **0,915700** | 0,810887 | 0,656053 |

- [x] **Phân biệt bảng trích từ sách với bảng tính lại.** Bản gốc chép đúng 15 ô của Bảng 5.4, tr. 234. Khi tính trực tiếp bằng (5-30) và làm tròn một lần đến hai chữ số thập phân, 13 ô khớp. Với $n=25$, $p=2$, tỉ số $2{,}390949/2{,}672422\approx0{,}894675$ cho **0,89** thay vì 0,90. Với $n\to\infty$, $p=2$, tỉ số $2{,}241403/2{,}447747\approx0{,}915700$ cho **0,92** thay vì 0,91. [Bảng 10 sau khi sửa](../report/sections/05-04-mien-tin-cay.tex#L1101-L1125) dùng hai số tính lại và dẫn riêng giá trị của giáo trình.

- [x] **Giải thích hàng giới hạn và điều kiện đổi thứ tự độ dài.** Ở [dòng 1093–1099](../report/sections/05-04-mien-tin-cay.tex#L1093-L1099), hàng $n\to\infty$ dùng tỉ số $z_{\alpha/(2m)}/\sqrt{\chi_p^2(\alpha)}$ với các phân vị đuôi phải. Ở [dòng 1131–1141](../report/sections/05-04-mien-tin-cay.tex#L1131-L1141), điểm đổi thứ tự độ dài được kiểm tra cho $n=42$, $p=2$, $\alpha=0{,}05$ và mức sai số chia đều.

| Số tổ hợp định trước $m$ | $t_{41}(0{,}05/(2m))$ | Tỉ số độ dài Bonferroni trên $T^2$ |
|---:|---:|---:|
| 2 | 2,326723 | 0,90396 |
| 3 | 2,496196 | 0,96980 |
| 4 | 2,612701 | 1,01507 |

Kết luận từ $m=4$ trở đi khoảng $T^2$ ngắn hơn là đúng với các tham số này vì hệ số Bonferroni tăng theo $m$, còn hệ số $T^2$ giữ nguyên. Ví dụ $n=15$, $m=p=10$ ở dòng 1128 cũng đúng, tỉ số xấp xỉ 29%.

## 5. Văn phong, trích dẫn và bố cục PDF

- [x] **Rút gọn phần chuyển ý và thống nhất thuật ngữ.** Ở [dòng 880–883](../report/sections/05-04-mien-tin-cay.tex#L880-L883), phần mở đầu tập trung vào xác suất có ít nhất một khoảng không chứa giá trị cần ước lượng. Bản sửa dùng “tỉ số” xuyên suốt phần so sánh độ dài và phân biệt độ dài khoảng với ước lượng điểm.

- [x] **Thêm trích dẫn và nhãn công thức.** Đã dẫn tr. 232–234 cho công thức, Ví dụ 5.6, hình và bảng đối chiếu. Các công thức (5-28) đến (5-30) có nhãn riêng. Bản sửa dẫn lại (5-18) và Bảng 5 bằng nhãn của Cường. Công thức (5-24) trong phần của Hiệp chưa có nhãn nên được dẫn theo số hiệu giáo trình.

- [x] **Đưa Hình 8 về trước đoạn nhận xét cuối Ví dụ 5.6.** Ở [dòng 1026–1074](../report/sections/05-04-mien-tin-cay.tex#L1026-L1074), hình và phần diễn giải hai điểm nằm cùng trang, trước ô vuông kết thúc ví dụ và mục 4.3.3. Không còn ngắt câu “Chẳng / hạn” giữa trang 33 và 34.

Đã xem trang in 33–37 của `report/main.pdf` sau khi sửa. Ví dụ 5.6 bắt đầu ở trang 35 và kết thúc ở trang 36. Bảng 9 ở trang 35, Hình 8 ở trang 36 và Bảng 10 ở trang 37. Hai bảng nằm gọn trong lề, tên bảng ở phía trên. Nét kẻ mở đầu và ô vuông đen sát lề phải dòng cuối của Ví dụ 5.6 đúng quy chuẩn. Nhật ký biên dịch cuối không có cảnh báo tràn dòng hoặc tham chiếu chưa xác định.
