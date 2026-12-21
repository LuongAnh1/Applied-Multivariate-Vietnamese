# Rà soát mục 5.5 về suy luận mẫu lớn — Phạm Minh Hiếu

Theo [phân công của nhóm](../README.md#phân-công-viết), Hiếu phụ trách [mục 5 của báo cáo](../report/sections/05-05-pham-minh-hieu.tex#L5-L453), trang in 34–40 (trang 38–44 của PDF). Bản trước khi sửa ở commit `0ddcc50`. Các số dòng dưới đây trỏ đến bản đã sửa. Nguồn đối chiếu gồm Johnson và Wichern, *Applied Multivariate Statistical Analysis*, ấn bản thứ sáu, tr. 234–238 (trang 255–259 của tệp PDF), [bản dịch mục 5.5](../translation/chapters/ch05_05_large_sample_inferences.tex) và [quy chuẩn viết báo cáo](quy-chuan-viet-bao-cao.md).

**Đánh giá chung**

Đã xử lý 21 điểm. Tính lại từ các thống kê tóm tắt đã công bố cho kết quả trùng cả 98 đầu mút trong Bảng 13–15 đến hai chữ số thập phân. Các giả thiết của xấp xỉ mẫu lớn, điều kiện của công thức elip và phạm vi bảo đảm đồng thời đã được bổ sung.

Ở mức 90%, khoảng cho điểm nhịp độ theo $\chi^2$ loại giá trị 34, còn khoảng theo $F$ dưới mô hình chuẩn chứa giá trị này. Cả hai phép kiểm định chung đều bác bỏ $H_0$.

## 1. Cơ sở tiệm cận và kiểm định

- [x] **Nêu rõ giả thiết và giới hạn đang xét.** Ở [dòng 22–59](../report/sections/05-05-pham-minh-hieu.tex#L22-L59), mẫu gồm các quan sát độc lập, cùng phân phối, có mômen bậc hai hữu hạn và $\boldsymbol\Sigma$ xác định dương. Giữ $p$ cố định khi $n\to\infty$. Tính liên tục của phép nghịch đảo và định lý Slutsky cho giới hạn $\chi_p^2$. Với mẫu cụ thể, vẫn cần kiểm tra $\mathbf S$ khả nghịch.

- [x] **Phân biệt tính đủ với độ chính xác của xấp xỉ.** Ở [dòng 8–18](../report/sections/05-05-pham-minh-hieu.tex#L8-L18), tính đủ của $(\bar{\mathbf X},\mathbf S)$ được giới hạn trong mô hình chuẩn. Đã bỏ nhận định về mức mất thông tin tăng theo độ lệch khỏi phân phối chuẩn.

- [x] **Phát biểu quy tắc bác bỏ trực tiếp.** Tại [dòng 46–55](../report/sections/05-05-pham-minh-hieu.tex#L46-L55) và [dòng 63–75](../report/sections/05-05-pham-minh-hieu.tex#L63-L75), phân vị được xác định theo đuôi phải. Quy tắc bác bỏ dùng $T^2_{\mathrm{obs}}>\chi_p^2(\alpha)$. Nếu thống kê không vượt ngưỡng, chưa đủ bằng chứng bác bỏ $H_0$.

- [x] **Giới hạn nhận xét về sự trùng khớp của hai kiểm định.** Ở [dòng 77–111](../report/sections/05-05-pham-minh-hieu.tex#L77-L111), hai ngưỡng hội tụ khi $p$ cố định. Với $n=96$, $p=7$, giá trị minh họa $T^2_{\mathrm{obs}}=15$ nằm giữa 14,07 và 15,80. Hai kiểm định khi đó cho hai quyết định khác nhau. Giá trị 15 được giả định để minh họa.

### Kiểm tra Bảng 11 và 12

Với dữ liệu chuẩn và $H_0$ đúng, đặt $b=p(n-1)/(n-p)$. Ngưỡng chính xác là $bF_{p,n-p}(\alpha)$. Nếu dùng ngưỡng $\chi_p^2(\alpha)$, xác suất sai lầm loại I thực tế là $P(F_{p,n-p}>\chi_p^2(\alpha)/b)$. Tất cả phân vị dưới đây lấy theo đuôi phải và chỉ làm tròn kết quả cuối.

| Bảng 11, $p=7$ và $\alpha=0{,}05$ | $n=15$ | $n=30$ | $n=50$ | $n=96$ | $n=200$ | $n=1\,000$ |
|---|---:|---:|---:|---:|---:|---:|
| Ngưỡng theo $F$ | 42,88 | 21,56 | 17,80 | 15,80 | 14,85 | 14,22 |
| Ngưỡng theo $\chi^2$ | 14,07 | 14,07 | 14,07 | 14,07 | 14,07 | 14,07 |
| Xác suất sai lầm loại I khi dùng $\chi^2$ | 42,09% | 18,73% | 11,98% | 8,17% | 6,40% | 5,26% |

Bảng 11 ở [dòng 88–104](../report/sections/05-05-pham-minh-hieu.tex#L88-L104) trình bày hai hàng giá trị tới hạn. Hàng xác suất cuối là phép kiểm tra bổ sung. Ở [dòng 216–220](../report/sections/05-05-pham-minh-hieu.tex#L216-L220), trường hợp $n=96$ được dùng để minh họa chênh lệch giữa xác suất sai lầm loại I và mức danh nghĩa.

| Bảng 12, $n-p=48$ | Ngưỡng theo $F$ | Ngưỡng theo $\chi^2$ | Xác suất sai lầm loại I khi dùng $\chi^2$ |
|---|---:|---:|---:|
| $p=2$, $n=50$ | 6,51 | 5,99 | 6,28% |
| $p=52$, $n=100$ | 172,05 | 69,83 | 93,45% |

- [x] **Đặt hai xác suất trong đúng điều kiện.** Tại [dòng 175–220](../report/sections/05-05-pham-minh-hieu.tex#L175-L220), Bảng 12 ghi xác suất sai lầm loại I khi mô hình chuẩn đúng và $H_0$ đúng. Hai trường hợp cho thấy chỉ dựa vào $n-p$ chưa đủ để đánh giá độ chính xác của xấp xỉ. Mốc 30–50 là gợi ý cho một hoặc hai chiều.

## 2. Miền tin cậy và Kết quả 5.5

- [x] **Viết rõ miền tin cậy trước các hình chiếu.** Ở [dòng 113–126](../report/sections/05-05-pham-minh-hieu.tex#L113-L126), $\boldsymbol\theta$ là một giá trị ứng viên cho vectơ trung bình. Từ (5-31), miền tin cậy được viết dưới dạng

$$
\mathcal E_{1-\alpha}=
\left\{\boldsymbol\theta\in\mathbb R^p\;\middle|\;
n(\bar{\mathbf x}-\boldsymbol\theta)'\mathbf S^{-1}
(\bar{\mathbf x}-\boldsymbol\theta)\le\chi_p^2(\alpha)\right\}.
$$

- [x] **Loại trường hợp $i=k$ khỏi công thức elip.** Ở [dòng 141–154](../report/sections/05-05-pham-minh-hieu.tex#L141-L154), các cặp chỉ số thỏa mãn $1\le i<k\le p$. Nhờ đó, ta tránh lấy nghịch đảo ma trận có hai hàng giống nhau khi lặp chỉ số. Ngưỡng $\chi_p^2(\alpha)$ vẫn dùng số chiều của bài toán ban đầu.

- [x] **Phân biệt cả họ khoảng với một nhóm hình chiếu.** Tại [dòng 128–139](../report/sections/05-05-pham-minh-hieu.tex#L128-L139) và [dòng 168–173](../report/sections/05-05-pham-minh-hieu.tex#L168-L173), độ tin cậy của toàn bộ họ khoảng tiến tới $1-\alpha$. Độ tin cậy đồng thời tiệm cận của các hình chiếu được xét riêng có thể cao hơn, phù hợp với [mục 4.2](../report/sections/05-04-mien-tin-cay.tex#L435-L498).

- [x] **Hoàn chỉnh trường hợp dấu bằng trong chứng minh.** Ở [dòng 156–173](../report/sections/05-05-pham-minh-hieu.tex#L156-L173), nếu $\bar{\mathbf X}=\boldsymbol\mu$, mọi hướng khác không đều cho giá trị 0. Với $\mathbf a=\mathbf0$, khoảng $[0,0]$ luôn chứa giá trị cần ước lượng. Chứng minh dẫn lại [công thức (5-23)](../report/sections/05-04-mien-tin-cay.tex#L416-L430).

- [x] **Làm rõ việc kiểm tra dữ liệu.** Ở [dòng 222–227](../report/sections/05-05-pham-minh-hieu.tex#L222-L227), bản sửa phân biệt đồ thị Q–Q từng biến và đồ thị phân tán từng cặp, nêu cách xem xét điểm ngoại lai và ảnh hưởng của phép biến đổi đến đại lượng cần ước lượng.

## 3. Ví dụ 5.7 và dữ liệu năng khiếu âm nhạc

Bảng 13 ở [dòng 246–273](../report/sections/05-05-pham-minh-hieu.tex#L246-L273) khớp cả bảy cặp trung bình và độ lệch chuẩn của Bảng 5.5 trong giáo trình. Dữ liệu hiện có là các thống kê tóm tắt đã làm tròn của 96 học sinh lớp 12 Phần Lan. Không có đủ thông tin để khôi phục ma trận hiệp phương sai đầy đủ.

- [x] **Bổ sung nguồn và xác định đúng đối tượng suy luận.** Ở [dòng 229–273](../report/sections/05-05-pham-minh-hieu.tex#L229-L273), dữ liệu do V. Sell cung cấp được dẫn theo Bảng 5.5, tr. 236, như [bản dịch](../translation/chapters/ch05_05_large_sample_inferences.tex#L74-L94). Vectơ $\boldsymbol\mu_0$ là bộ giá trị tham chiếu cho kiểm định một mẫu. Dữ liệu học sinh Mỹ chỉ là một cơ sở giả định để đặt giả thuyết.

- [x] **Ghi rõ mức danh nghĩa và cách tính bảy khoảng.** Ở [dòng 246–286](../report/sections/05-05-pham-minh-hieu.tex#L246-L286), Bảng 13 đặt bảy khoảng cạnh các giá trị giả thuyết. Với $\chi_7^2(0{,}10)\approx12{,}017037$, hệ số $k\approx3{,}466560$. Các khoảng có dạng $\bar x_i\pm k\sqrt{s_{ii}/96}$. Phép tính minh họa dùng điểm giai điệu.

| Thành phần | Giá trị giả thuyết | Khoảng theo $\chi^2$, mức danh nghĩa 90% | Vị trí của giá trị giả thuyết |
|---|---:|---|---|
| Giai điệu | 31 | [26,06; 30,14] | Trên cận trên |
| Hòa âm | 27 | [24,53; 28,67] | Trong khoảng |
| Nhịp độ | 34 | [34,05; 36,75] | Dưới cận dưới |
| Nhịp | 31 | [32,39; 36,01] | Dưới cận dưới |
| Ngắt câu | 23 | [22,27; 24,93] | Trong khoảng |
| Cân bằng | 22 | [20,61; 23,39] | Trong khoảng |
| Phong cách | 22 | [21,27; 24,13] | Trong khoảng |

- [x] **Nêu độ nhạy của kết luận về nhịp độ.** Ở [dòng 282–296](../report/sections/05-05-pham-minh-hieu.tex#L282-L296), cận dưới theo $\chi^2$ tính từ số liệu công bố là 34,04847, chỉ cao hơn 34 khoảng 0,048 điểm. Nếu giả sử chuẩn nhiều chiều và giữ cùng mức 90%, ngưỡng theo $F$ là $(665/89)F_{7,89}(0{,}10)\approx13{,}340534$. Khi đó khoảng cho $\mu_3$ là $[33{,}98;\,36{,}82]$, chứa 34. Cả hai cách đều loại các giá trị giả thuyết của giai điệu và nhịp. Nhận xét về ba thành phần nằm ngoài khoảng áp dụng cho phương pháp mẫu lớn và các số liệu đã công bố.

- [x] **Giữ kết luận kiểm định chung và nêu rõ vì sao suy ra được.** Ở [dòng 298–311](../report/sections/05-05-pham-minh-hieu.tex#L298-L311), chỉ cần một tọa độ nằm ngoài hình chiếu là đủ để loại $\boldsymbol\mu_0$ khỏi ellipsoid. Chiều ngược lại không đúng. Bản sửa kiểm tra bằng (5-23) với hướng thứ tư. Từ các thống kê đã công bố, $T^2\ge96(34{,}2-31)^2/5{,}12^2=37{,}50$, lớn hơn cả hai ngưỡng 12,017 và 13,341. Đây là **cận dưới** của $T^2$. Không cần giả định các hiệp phương sai ngoài đường chéo bằng 0.

## 4. So sánh các khoảng ở mức 95%

- [x] **Tách mức 90% của ví dụ khỏi mức 95% của Bảng 14–15.** Ở [dòng 313–335](../report/sections/05-05-pham-minh-hieu.tex#L313-L335), mức 95% được dùng để đối chiếu với Bảng 5.6–5.7 của giáo trình. Khoảng riêng lẻ áp dụng cho một trung bình. Bonferroni kiểm soát đồng thời bảy trung bình định trước. Họ khoảng suy ra từ ellipsoid còn áp dụng cho mọi tổ hợp tuyến tính.

- [x] **Phân biệt phân vị với hệ số nhân sai số chuẩn.** Tại [dòng 337–365](../report/sections/05-05-pham-minh-hieu.tex#L337-L365) và [dòng 373–401](../report/sections/05-05-pham-minh-hieu.tex#L373-L401), ghi chú dưới mỗi bảng nêu nguồn và hệ số $k$ dùng trong ba cột. Các phân vị được giữ đủ chữ số khi tính, chỉ làm tròn ở bước trình bày.

| Khoảng $\bar x_i\pm k\sqrt{s_{ii}/96}$ | Bảng 14, xấp xỉ mẫu lớn | Bảng 15, theo mô hình chuẩn |
|---|---|---|
| Riêng lẻ | $z(0{,}025)\approx1{,}959964$ | $t_{95}(0{,}025)\approx1{,}985251$ |
| Bonferroni | $z(0{,}025/7)\approx2{,}690110$ | $t_{95}(0{,}025/7)\approx2{,}749619$ |
| Hình chiếu | $\sqrt{\chi_7^2(0{,}05)}\approx3{,}750619$ | $\sqrt{(665/89)F_{7,89}(0{,}05)}\approx3{,}974610$ |

Tính lại $7\times3\times2=42$ đầu mút mỗi bảng cho kết quả trùng toàn bộ 84 đầu mút đã ghi. Cộng thêm 14 đầu mút của bảy khoảng 90% ở Ví dụ 5.7, tổng cộng có 98 đầu mút khớp đến hai chữ số thập phân.

- [x] **Giới hạn kết luận về mức chênh lệch.** Tại [dòng 403–411](../report/sections/05-05-pham-minh-hieu.tex#L403-L411), ở mức 95%, thay $z$ bằng $t$ hoặc thay $\chi^2$ bằng ngưỡng theo $F$ giữ nguyên kết quả đối chiếu với $\boldsymbol\mu_0$ trong từng cột. Tuy nhiên, hai khoảng Bonferroni đều loại 34 trong khi cả hai hình chiếu đều chứa 34. Kết luận này được tách khỏi so sánh ở mức 90%.

- [x] **Bổ sung điều kiện cho Bảng 16.** Ở [dòng 415–452](../report/sections/05-05-pham-minh-hieu.tex#L415-L452), cột mô hình chuẩn ghi $n>p$ và cột mẫu lớn ghi $p$ cố định, $n$ đủ lớn, mômen bậc hai hữu hạn. Cả hai trường hợp cần $\boldsymbol\Sigma$ xác định dương. Hàng Bonferroni dùng $\alpha/(2m)$ cho $m$ phát biểu định trước như [mục 4.3](../report/sections/05-04-mien-tin-cay.tex#L1017-L1037).

## 5. Số hiệu, văn phong và bố cục PDF

- [x] **Khôi phục số hiệu (5-31).** Ở [dòng 46–59](../report/sections/05-05-pham-minh-hieu.tex#L46-L59), hệ thức xác suất mang số (5-31) như tr. 235 của sách. Hai công thức trong Kết quả 5.4 và 5.5 không đánh số riêng. Số hiệu nối tiếp [(5-30)](../report/sections/05-04-mien-tin-cay.tex#L1216) và đứng trước [(5-32)](../report/sections/05-06-kiem-soat-chat-luong.tex#L105).

- [x] **Rút gọn các đoạn dài và thống nhất thuật ngữ.** Đã đổi tiêu đề 5.4 thành “Cỡ mẫu và kiểm tra giả định”, 5.6 thành “Điều kiện áp dụng”. Bản sửa dùng “hình chiếu”, “khoảng riêng lẻ” và “giá trị tới hạn” nhất quán với các mục trước. Phần ghi chú phân biệt nguồn số liệu với kết quả do nhóm tính lại.

- [x] **Chỉnh vị trí Bảng 13 và Bảng 16.** Bảng 13 nằm trên trang 37, sau phần giới thiệu dữ liệu và giả thuyết, trước phép tính minh họa. Bảng 16 nằm trên trang 40 trước đoạn kết của mục 5. Ví dụ 5.7 có nét ngang ở đầu và ô vuông đen sát lề phải ở cuối. Chứng minh Kết quả 5.5 cũng kết thúc bằng ô vuông đen.
