# Rà soát phần đầu mục 5.4 — Nguyễn Xuân Cường

Theo [phân công của nhóm](../README.md#phân-công-viết), phần của Cường gồm [mục 4.1 đến hết Ví dụ 5.3](../report/sections/05-04-mien-tin-cay.tex#L4-L273), trang in 15–18 sau khi sửa. Bản gốc ở commit `1452a5a`. Các nhận xét dưới đây dựa trên [quy chuẩn viết báo cáo](quy-chuan-viet-bao-cao.md) và *Applied Multivariate Statistical Analysis* của Johnson và Wichern, ấn bản thứ sáu, tr. 220–223 (trang 241–244 của tệp PDF). Các số dòng trỏ tới bản sau khi sửa.

**Đánh giá chung**

Công thức (5-17) đến (5-19) khớp với giáo trình. Cả 42 cặp số đo trong Bảng 5 đều đúng. Kết luận không bác bỏ $H_0$ ở mức 5% trong Ví dụ 5.3 vẫn giữ nguyên khi tính lại từ dữ liệu gốc.

Đã xử lý 15 điểm trong phạm vi của Cường. Bản sửa dùng 42 cặp số đo để tính toán và vẽ elip. Tỉ số hai trục tính lại là 3,09. Con số 3,6 trong giáo trình được giữ để đối chiếu. Trục lớn gần song song với đường $\mu_1=\mu_2$ và toàn bộ elip nằm phía $\mu_2>\mu_1$.

## 1. Kiến thức và lập luận

- [x] **Đặt điều kiện trước khi dùng nghịch đảo.** Ở [dòng 34–40](../report/sections/05-04-mien-tin-cay.tex#L34-L40), giả thiết mẫu chuẩn, $\boldsymbol{\Sigma}$ xác định dương và $n>p$ được nêu trước khi dùng $\mathbf S^{-1}$. Khi đó $\mathbf S$ xác định dương với xác suất 1.

- [x] **Làm rõ ý nghĩa của độ tin cậy.** Ở [dòng 15–30](../report/sections/05-04-mien-tin-cay.tex#L15-L30), công thức (5-17) nêu xác suất bao phủ với mọi giá trị tham số. Khi lặp lại việc lấy mẫu độc lập, tỉ lệ các miền chứa vectơ cố định $\boldsymbol{\theta}$ tiến tới $1-\alpha$.

- [x] **Giải thích cách chuẩn hóa theo hướng.** Ở [dòng 48–52](../report/sections/05-04-mien-tin-cay.tex#L48-L52) và [dòng 72–77](../report/sections/05-04-mien-tin-cay.tex#L72-L77), bình phương khoảng cách Mahalanobis dùng ma trận $\mathbf S/n$, thống nhất với [mục 2](../report/sections/05-01-02-tran-long-vu.tex#L114). Theo hướng riêng $\mathbf e_i$, độ lệch được chuẩn hóa bằng sai số chuẩn ước lượng $\sqrt{\lambda_i/n}$.

- [x] **Phân biệt hướng, bán trục và đầu mút.** Ở [dòng 79–99](../report/sections/05-04-mien-tin-cay.tex#L79-L99), phép thế $\boldsymbol{\mu}=\bar{\mathbf x}+t\mathbf e_i$ dẫn tới (5-19). Độ dài bán trục là $a_i=c\sqrt{\lambda_i/n}$, hai đầu mút là $\bar{\mathbf x}\pm a_i\mathbf e_i$ và độ dài toàn trục là $2a_i$.

- [x] **Giới hạn nhận xét về cỡ mẫu.** Ở [dòng 101–108](../report/sections/05-04-mien-tin-cay.tex#L101-L108), với cùng một mẫu, tỉ số các bán trục không phụ thuộc vào mức tin cậy. Thêm quan sát có thể làm thay đổi các trị riêng. Lập luận về sự co lại của miền khi cỡ mẫu tăng dùng điều kiện $p$ và $\alpha$ cố định.

## 2. Kiểm tra lại Ví dụ 5.3

### Dữ liệu và cách tính

Đã đối chiếu từng số hiệu lò và đủ 84 số đo ở [dòng 125–138](../report/sections/05-04-mien-tin-cay.tex#L125-L138) với Bảng 4.1 (cửa đóng, tr. 180) và Bảng 4.5 (cửa mở, tr. 198) của giáo trình. Không có cặp nào bị đảo hoặc chép sai. Hai bảng gốc ghi nguồn J. D. Cryer và không nêu đơn vị đo.

- [x] **Nêu rõ thang đo và mô hình.** Ở [dòng 112–118](../report/sections/05-04-mien-tin-cay.tex#L112-L118) và [dòng 143–148](../report/sections/05-04-mien-tin-cay.tex#L143-L148), Bảng 5 có nguồn và cách ghép cặp theo số hiệu lò. Báo cáo nêu giả thiết chuẩn hai chiều sau biến đổi và xác định rõ $\mu_j=E(Y_j^{1/4})$. Nói chung, $\mu_j^4\ne E(Y_j)$.

Đã lấy căn bậc bốn của từng số đo, giữ nguyên cặp theo số hiệu lò, tính $\mathbf S$ với mẫu số 41 và dùng phân vị đuôi phải 5% của $F_{2,40}$. Các phép tính trung gian giữ đủ độ chính xác. Cột giữa dưới đây là số trong bản trước khi sửa, trùng với giáo trình tr. 222–223, trừ hệ số tương quan do nhóm bổ sung.

| Đại lượng | Bản trước khi sửa | Tính lại từ Bảng 5 |
|---|---:|---:|
| $\bar x_1$, $\bar x_2$ | 0,564 và 0,603 | 0,56425751 và 0,60298124 |
| $s_{11}$, $s_{12}$, $s_{22}$ | 0,0144 · 0,0117 · 0,0146 | 0,01435023 · 0,01171547 · 0,01454530 |
| Phần tử 11, 12, 22 của $\mathbf S^{-1}$ | 203,018 · −163,391 · 200,228 | 203,49815 · −163,90694 · 200,76907 |
| $\lambda_1$, $\lambda_2$ | 0,026 và 0,002 | 0,02616364 và 0,00273190 |
| $F_{2,40}(0{,}05)$ | 3,23 | 3,231727 |
| $c^2$ | 6,62 | 6,625040 |
| $T^2$ tại $\boldsymbol{\mu}_0'=[0{,}562\,;\,0{,}589]$ | 1,30 | 1,257300 |
| Bán trục lớn $a_1$ | 0,064 | 0,064242 |
| Bán trục nhỏ $a_2$ | 0,018 | 0,020759 |
| Tỉ số $a_1/a_2$ | 3,6 | 3,094689 |
| Hệ số tương quan mẫu $r_{12}$ | 0,81 | 0,810903 |

### Các chênh lệch đã xử lý

- [x] **Dùng cùng một ma trận trong toàn bộ ví dụ.** Ở [dòng 150–165](../report/sections/05-04-mien-tin-cay.tex#L150-L165), các số trong $\mathbf S$ và $\mathbf S^{-1}$ được làm tròn riêng sau khi tính từ 42 cặp số đo. Đảo ma trận đã in trong giáo trình với bốn chữ số thập phân cho phần tử 11 khoảng 199,046. Dùng ma trận chưa làm tròn từ Bảng 5 cho kết quả 203,49815. Điều này giải thích vì sao cần giữ đủ độ chính xác trong phép nghịch đảo.

- [x] **Sửa trị riêng nhỏ và tỉ số hai trục.** Ở [dòng 193–211](../report/sections/05-04-mien-tin-cay.tex#L193-L211), $\lambda_2\approx0{,}00273190$ và $\sqrt{\lambda_1/\lambda_2}\approx3{,}09$. Hai trị riêng in trong sách cho $\sqrt{0{,}026/0{,}002}\approx3{,}61$. Bản sửa nêu rõ nguồn của hai kết quả.

- [x] **Tính lại ngưỡng và thống kê tại điểm cần kiểm tra.** Ở [dòng 166–191](../report/sections/05-04-mien-tin-cay.tex#L166-L191), $c^2\approx6{,}62504$ và $T^2_{\mathrm{obs}}\approx1{,}25730$. Với số in trong giáo trình, $T^2_{\mathrm{obs}}\approx1{,}30$. Cả hai đều dẫn đến kết luận chưa đủ bằng chứng bác bỏ $H_0$ ở mức 5%.

## 3. Hình 4 và cách diễn giải

- [x] **Vẽ elip theo đúng các bán trục tính lại.** Ở [dòng 213–248](../report/sections/05-04-mien-tin-cay.tex#L213-L248), hình dùng tâm $(0{,}564258\,;\,0{,}602981)$, hai bán trục 0,064242 và 0,020759, góc quay $45{,}23849^\circ$ và cùng tỉ lệ trên hai trục tọa độ. Thay bốn đầu mút tính theo thông số làm tròn của hình vào (5-18) cho sai lệch tuyệt đối so với $c^2$ dưới 0,0005.

- [x] **Sửa nhận xét về đường chéo.** Ở [dòng 250–253](../report/sections/05-04-mien-tin-cay.tex#L250-L253), trục lớn đi qua tâm elip và gần song song với đường $\mu_1=\mu_2$. Để kiểm tra vị trí miền so với đường chéo, đặt $\mathbf a'=[-1\,;\,1]$. Khoảng giá trị của hiệu trên miền là

$$
\mathbf a'\bar{\mathbf x}\ \pm\ c\sqrt{\frac{\mathbf a'\mathbf S\mathbf a}{42}}
\approx 0{,}038724 \pm 0{,}029360.
$$

Hai đầu mút xấp xỉ 0,00936 và 0,06808. Do đó toàn bộ elip nằm phía $\mu_2>\mu_1$. Báo cáo nêu kết luận hình học tại Ví dụ 5.3 và trình bày phép tính khoảng cho hiệu ở Ví dụ 5.4.

- [x] **Giải thích độ chính xác của hiệu và tổng.** Ở [dòng 255–270](../report/sections/05-04-mien-tin-cay.tex#L255-L270), hai hướng của hiệu và tổng gần trùng với các hướng riêng tương ứng. Sai số chuẩn ước lượng của hiệu là 0,01141 và của tổng là 0,03530. Dấu của số hạng hiệp phương sai giải thích sự khác biệt.

## 4. Văn phong, LaTeX và bố cục PDF

- [x] **Rút gọn lời dẫn và bỏ công thức lặp.** Ở [dòng 7–11](../report/sections/05-04-mien-tin-cay.tex#L7-L11), câu mở đầu nối kiểm định với miền tin cậy. Ở [dòng 54–68](../report/sections/05-04-mien-tin-cay.tex#L54-L68), chỉ giữ một bất đẳng thức (5-18) cho mẫu đã quan sát, sau đó giải thích hình dạng miền và quy tắc bác bỏ.

- [x] **Bổ sung nguồn và tham chiếu tự động.** Đã đặt nhãn cho (5-17) đến (5-19) và dùng `\eqref` cho (5-5), (5-6) và (5-7). Trích dẫn ghi rõ số trang giáo trình cho phần lý thuyết, dữ liệu, kết quả gốc và hình vẽ lại.

- [x] **Giữ lời dẫn và hình trong đúng phần nội dung.** Hai nhận xét về tỉ số các bán trục và cỡ mẫu cùng nằm ở trang 16. Hình 4 nằm trước đoạn diễn giải và dấu kết thúc ví dụ ở trang 18. Nhãn tâm và điểm kiểm tra nằm ngoài đường biên, có đường dẫn tới từng điểm.

Đã kiểm tra trang in 15–18 của `report/main.pdf`. Bảng 5 nằm trọn trên trang 17 và có tên ở phía trên. Ví dụ 5.3 có nét kẻ mở đầu, không tạo mục riêng trong mục lục và có ô vuông đen sát lề phải. Nhật ký biên dịch cuối không có cảnh báo tràn dòng hay tham chiếu chưa xác định.

## 5. Đối chiếu với các phần dùng chung dữ liệu

Các ghi chú sau phục vụ những lượt rà soát tiếp theo. Phạm vi của Cường kết thúc ở dòng 273.

| Phần liên quan | Nội dung cần đối chiếu |
|---|---|
| [Ví dụ 5.4 của Hiệp](../report/sections/05-04-mien-tin-cay.tex#L507-L569) | Hình chiếu của elip tính lại là $(0{,}51668\,;\,0{,}61183)$ và $(0{,}55508\,;\,0{,}65088)$. Với điểm $A$ ở dòng 557, $T^2\approx29{,}28$ vẫn vượt ngưỡng. Cần thống nhất độ chính xác của dữ liệu khi tính khoảng cho hiệu. |
| [Ví dụ 5.6 của Đức](../report/sections/05-04-mien-tin-cay.tex#L915-L969) | Hình đã dùng hai bán trục 0,0642 và 0,0208, khớp với kết quả tính từ dữ liệu gốc. Đối chiếu lại tâm, ngưỡng và đầu mút khi rà phần này. |
| [Bài tập 5.5](../report/sections/bai-tap-nguyen-thi-thao.tex#L459-L516) | Đề bài sử dụng các đại lượng trong Ví dụ 5.3 của giáo trình. Nếu giữ số in trong sách, ghi rõ nguồn để phân biệt với số nhóm tính lại. Vectơ giả thuyết của bài tập khác vectơ được kiểm tra trong Ví dụ 5.3. |
