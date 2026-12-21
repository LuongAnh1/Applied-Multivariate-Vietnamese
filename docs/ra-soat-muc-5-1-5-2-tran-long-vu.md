# Rà soát mục 5.1 và 5.2 — Trần Long Vũ

Phần của Vũ gồm [mục 1 và 2 trong báo cáo](../report/sections/05-01-02-tran-long-vu.tex), trang in 1–8. Phạm vi rà soát theo [phân công của nhóm](../README.md#phân-công-viết). Bản gốc tại commit `5037c4d` được đối chiếu với giáo trình và [quy chuẩn trình bày](quy-chuan-viet-bao-cao.md). Các số trang giáo trình dưới đây là số in trên trang của Johnson và Wichern, *Applied Multivariate Statistical Analysis*, ấn bản thứ sáu, tr. 210–216 (trang 231–237 của tệp PDF).

**Đánh giá chung**

Vũ trình bày đúng mạch suy luận từ kiểm định $t$ hai phía đến kiểm định $T^2$ của Hotelling. Các công thức (5-1)–(5-9) phù hợp với giáo trình. Cả hai ví dụ đều cho kết quả cuối đúng. Ở Ví dụ 5.2, dữ liệu đủ để bác bỏ $H_0$ ở mức 10% và chưa đủ để bác bỏ ở mức 5%.

Đã xử lý cả 16 điểm trong phạm vi của Vũ. Các liên kết dưới đây trỏ đến dòng của bản sau khi sửa. Các phép tính dùng 20 quan sát gốc và giữ đủ chữ số đến bước cuối. Hình 3 dùng cùng ngưỡng với Ví dụ 5.2.

Hai phần liên quan cần đối chiếu khi rà các thành viên tiếp theo là cách ghi ngưỡng $T^2$ trong mục 3 và ma trận hiệp phương sai trong Bài 5.4. Các phần đó còn giữ số in trong giáo trình.

## 1. Kiến thức và lập luận

### Miền tin cậy và kiểm định chung

- [x] **Phân biệt hình chiếu của elip với khoảng tin cậy riêng lẻ** tại [dòng 8–24](../report/sections/05-01-02-tran-long-vu.tex#L8-L24), trang 1. Các cạnh của hình chữ nhật nét đứt tương ứng với hai khoảng chiếu của elip. Nếu lập hai khoảng $t$ riêng lẻ ở cùng mức tin cậy danh nghĩa, hình chữ nhật tạo thành không nhất thiết bao trọn elip. Lời dẫn và chú thích đã thống nhất với [Ví dụ 5.4 ở mục 4](../report/sections/05-04-mien-tin-cay.tex#L420-L482).

  Khi chiếu elip tin cậy lên hai trục tọa độ, ta thu được hai khoảng có tích Descartes là hình chữ nhật nét đứt. Mỗi tọa độ của điểm $P$ đều thuộc khoảng tương ứng, nhưng $P$ nằm ngoài elip. Vì vậy, chỉ kiểm tra từng tọa độ chưa đủ để kết luận rằng cả vectơ thuộc miền tin cậy.

- [x] **Nêu điều kiện khả nghịch trước công thức (5-4)** tại [dòng 94–111](../report/sections/05-01-02-tran-long-vu.tex#L94-L111), trang 3. Với mẫu chuẩn, $n>p$ và $\boldsymbol\Sigma$ xác định dương, $\mathbf S$ khả nghịch với xác suất 1. Ở [dòng 118–131](../report/sections/05-01-02-tran-long-vu.tex#L118-L131), công thức (5-6) đã nêu phạm vi áp dụng. Khi $n\le p$, bất đẳng thức $\operatorname{rank}(\mathbf S)\le n-1<p$ giải thích vì sao không thể dùng (5-4).

- [x] **Làm rõ kết luận của kiểm định chung** tại [dòng 329–333](../report/sections/05-01-02-tran-long-vu.tex#L329-L333), trang 7. Đã bỏ cách diễn đạt khiến người đọc hiểu rằng phải có ít nhất một kiểm định thành phần có ý nghĩa thống kê. Bảng 3 cho thấy cả ba kiểm định riêng đều không bác bỏ.

  Ở mức ý nghĩa 10%, dữ liệu cung cấp đủ bằng chứng để bác bỏ giả thuyết vectơ trung bình bằng $[4;\ 50;\ 10]'$. Kiểm định $T^2$ chưa cho biết thành phần nào khác giá trị giả thuyết. Muốn đưa ra kết luận đồng thời cho từng thành phần, ta có thể dùng các khoảng tin cậy ở mục 4.

### So sánh các phép kiểm định

- [x] **Phân biệt mức ý nghĩa riêng lẻ với mức ý nghĩa chung** tại [dòng 333–352](../report/sections/05-01-02-tran-long-vu.tex#L333-L352). Nếu bác bỏ giả thuyết chung khi ít nhất một kiểm định riêng bác bỏ, xác suất sai lầm loại I của cả nhóm có thể vượt 10%. Bảng 3 minh họa ba kiểm định chưa hiệu chỉnh cho so sánh bội.
- [x] **Giới hạn diễn giải từ một cặp biến** tại [dòng 354](../report/sections/05-01-02-tran-long-vu.tex#L354). Tương quan $r_{12}\approx0{,}417$ và hai độ lệch trái dấu minh họa trực giác ở Hình 1. Thống kê $T^2$ còn xét cả biến thứ ba. Tính lại được $r_{13}\approx-0{,}560$ và $r_{23}\approx-0{,}209$.
- [x] **Phân biệt ước lượng hiệp phương sai với khoảng cách** tại [dòng 114](../report/sections/05-01-02-tran-long-vu.tex#L114) và [dòng 153–162](../report/sections/05-01-02-tran-long-vu.tex#L153-L162), trang 3–4. Đã sửa tên hàng trong Bảng 1 và giải thích vai trò của $s^2/n$ và $\mathbf S/n$. Các phần tử ngoài đường chéo của $\mathbf S$ là hiệp phương sai mẫu. Khoảng cách bình phương $T^2$ dùng ma trận nghịch đảo $(\mathbf S/n)^{-1}$.

## 2. Kiểm tra lại số liệu

### Ví dụ 5.1, trang 5 của báo cáo

Từ [ba quan sát ở dòng 193–224](../report/sections/05-01-02-tran-long-vu.tex#L193-L224), tính lại được $\bar{\mathbf x}=[8;\ 6]'$, $s_{11}=4$, $s_{12}=-3$, $s_{22}=9$ và $|\mathbf S|=27$. Với $\boldsymbol\mu_0=[9;\ 5]'$, ta có $T^2=7/9$. Dưới $H_0$, $T^2$ có cùng phân phối với $4F_{2,1}$. Các bước này khớp giáo trình tr. 213–214.

### Ví dụ 5.2, trang 5–7 của báo cáo

Đã đối chiếu đủ 60 giá trị trong [Bảng 2](../report/sections/05-01-02-tran-long-vu.tex#L235-L260) với Bảng 5.1 của giáo trình, tr. 215. Tất cả đều khớp. Phép kiểm tra dưới đây dùng hiệp phương sai mẫu với mẫu số $n-1=19$ và giữ đủ chữ số đến bước cuối.

| Đại lượng | Tính lại từ dữ liệu | Đánh giá |
|---|---|---|
| $\bar{\mathbf x}'$ | $[4{,}640;\ 45{,}400;\ 9{,}965]$ | Khớp |
| $s_{13}=s_{31}$ | $-1{,}809052632$ | Bản đã sửa ghi $-1{,}809$. Sách in $-1{,}810$ |
| $\mathbf S^{-1}\mathbf d$, với $\mathbf d=\bar{\mathbf x}-\boldsymbol\mu_0$ | $[0{,}467705;\ -0{,}041989;\ 0{,}158308]'$ | Khớp vectơ sau khi sửa |
| $T^2=20\mathbf d'\mathbf S^{-1}\mathbf d$ | $9{,}738772855$ | Làm tròn thành $9{,}74$ |
| $F_{\mathrm{obs}}=17T^2/57$ | $2{,}904546$ | Dùng để tính xác suất đuôi phải |
| Giá trị $p$ | $0{,}064928$ | Khớp $0{,}065$ do nhóm tính thêm |
| Ngưỡng $T^2$ ở mức 10% | $8{,}172573$ | Sách dùng phân vị đã làm tròn và ghi $8{,}18$ |
| Ngưỡng $T^2$ ở mức 5% | $10{,}718605$ | Giá trị quan sát thấp hơn ngưỡng |

- [x] **Thống nhất hai phần tử đối xứng** tại [dòng 262–280](../report/sections/05-01-02-tran-long-vu.tex#L262-L280). Tính trực tiếp từ bảng được $s_{13}=-8593/4750$. Bản sửa ghi $-1{,}809$ ở cả hai vị trí và chú thích chênh lệch với giáo trình tr. 214. Các phần tử khác của $\mathbf S$ và các phần tử của $\mathbf S^{-1}$ khớp khi làm tròn đến ba chữ số thập phân. [Bài 5.4](../report/sections/bai-tap-nguyen-thi-thao.tex#L361-L370) vẫn ghi $-1{,}810$ theo sách.
- [x] **Sửa phép nhân dẫn đến $9{,}74$** tại [dòng 282–286](../report/sections/05-01-02-tran-long-vu.tex#L282-L286). Vectơ trung gian của bản cũ cho $20[0{,}640(0{,}467)+(-4{,}600)(-0{,}042)+(-0{,}035)(0{,}160)]=9{,}7296$. Dùng ma trận nghịch đảo chỉ có ba chữ số thập phân lại cho $9{,}696233$. Bản đã sửa ghi vectơ trung gian đến sáu chữ số sau dấu phẩy, tính $T^2$ từ dữ liệu gốc và dùng $\approx$ ở các bước làm tròn.
- [x] **Giải thích chênh lệch giữa hai ngưỡng** tại [dòng 288–300](../report/sections/05-01-02-tran-long-vu.tex#L288-L300). Với xác suất đuôi phải 10%, $F_{3,17}(0{,}10)\approx2{,}437434$. Nhân với $57/17$ rồi làm tròn được $8{,}17$. Giáo trình tr. 215 dùng $2{,}44$ nên thu được $8{,}18$. Bản sửa dùng $8{,}17$ trong lời giải và Hình 3. Phần của Bắc hiện giữ ngưỡng theo sách tại [dòng 342–345](../report/sections/05-03-ho-xuan-bac.tex#L342-L345) và [dòng 443](../report/sections/05-03-ho-xuan-bac.tex#L443).

**Đối chiếu Bảng 3**

| Biến | Sai số chuẩn | Thống kê $t$ | Giá trị $p$ hai phía |
|---|---:|---:|---:|
| Tốc độ tiết mồ hôi | 0,379432 | 1,686733 | 0,108005 |
| Hàm lượng natri | 3,160605 | −1,455418 | 0,161878 |
| Hàm lượng kali | 0,425891 | −0,082181 | 0,935363 |

Cả ba giá trị tuyệt đối đều nhỏ hơn $t_{19}(0{,}05)\approx1{,}729133$. Các số đã làm tròn và ba kết luận tại [dòng 345–347](../report/sections/05-01-02-tran-long-vu.tex#L345-L347) đều đúng. Cột giá trị $p$ ở đây phục vụ đối chiếu, không bắt buộc bổ sung vào báo cáo.

## 3. Văn phong và thuật ngữ

- [x] **Thu hẹp phạm vi diễn đạt** tại [dòng 6](../report/sections/05-01-02-tran-long-vu.tex#L6). Bản sửa chỉ nói đến việc kiểm định từng giá trị $\boldsymbol\mu_0$ trong bài toán đang xét, tránh khái quát sang mọi loại giả thuyết.
- [x] **Rút gọn câu dài và sửa cách gọi đối tượng bị bác bỏ.** Bảng sau ghi lại các thay đổi chính.

| Vị trí | Cụm trong bản cũ | Cách xử lý |
|---|---|---|
| [Dòng 26](../report/sections/05-01-02-tran-long-vu.tex#L26) | “một thống kê kiểm định thực sự nhiều chiều” | “một thống kê xét đồng thời độ lệch của các trung bình và mối liên hệ giữa các biến” |
| [Dòng 58 và 131](../report/sections/05-01-02-tran-long-vu.tex#L58-L131) | “phân vị trên mức” | Nêu trực tiếp xác suất đuôi phải, chẳng hạn $P(F>F_{p,n-p}(\alpha))=\alpha$ với $F\sim F_{p,n-p}$. |
| [Dòng 167–191](../report/sections/05-01-02-tran-long-vu.tex#L167-L191) | “nghịch đảo của một biến khi bình phương … chia cho bậc tự do” | Đặt $Z=\sqrt n(\bar X-\mu_0)/\sigma$ và $U=(n-1)s^2/\sigma^2$. Dưới $H_0$, $Z$ và $U$ độc lập, $Z\sim N(0,1)$, $U\sim\chi^2_{n-1}$ và $t^2=Z^2/[U/(n-1)]$. |
| [Dòng 259](../report/sections/05-01-02-tran-long-vu.tex#L259) | “Dr. Gerald Bargman” | “TS. Gerald Bargman” trong chú thích tiếng Việt. |
| [Dòng 329](../report/sections/05-01-02-tran-long-vu.tex#L329) | “kết luận này không còn đúng” | “Vì $0{,}05<p_{\mathrm{obs}}<0{,}10$, ta bác bỏ $H_0$ ở mức 10% và chưa đủ bằng chứng để bác bỏ ở mức 5%.” Nêu rõ $p_{\mathrm{obs}}$ là giá trị $p$ của kiểm định. |
| [Dòng 352](../report/sections/05-01-02-tran-long-vu.tex#L352) | “không trung bình nào bị bác bỏ” | Nêu rõ từng kiểm định không bác bỏ giả thuyết tương ứng ở mức 10%. |

## 4. Hình, bảng và bố cục PDF

- [x] **Sửa Hình 3** tại [dòng 302–327](../report/sections/05-01-02-tran-long-vu.tex#L302-L327), trang 7. Mã cũ tô từ $8{,}18$ đến 14 nên vùng hiển thị chỉ có diện tích khoảng $0{,}07792$, do $P(T^2>14)\approx0{,}02187$. Bản sửa tô từ ngưỡng chưa làm tròn, dùng mũi tên chỉ miền bác bỏ tiếp tục về bên phải và gắn xác suất 10% với toàn bộ biến cố $T^2>c$.
- [x] **Đặt Bảng 3 ngay sau lời dẫn** tại [dòng 333–354](../report/sections/05-01-02-tran-long-vu.tex#L333-L354). Đoạn giải thích tương quan nằm sau bảng, không còn bị bảng chen giữa câu.
- [x] **Đánh dấu kết thúc chứng minh tính bất biến** tại [dòng 369–388](../report/sections/05-01-02-tran-long-vu.tex#L369-L388), trang 8. Phần chứng minh mở đầu bằng chữ nghiêng và kết thúc bằng ô vuông đen sát lề phải. Hệ quả và câu dẫn sang Bài 5.2 nằm ở đoạn tiếp theo.
- [x] **Rút gọn tiêu đề mục 2 và câu cuối Ví dụ 5.1.** [Tiêu đề mới](../report/sections/05-01-02-tran-long-vu.tex#L28) vừa một dòng trên trang 1. [Câu kết Ví dụ 5.1](../report/sections/05-01-02-tran-long-vu.tex#L219-L224) và ô vuông nằm cùng dòng trên trang 5.

## 5. Đối chiếu giáo trình và những điểm nên giữ

| Giáo trình | Báo cáo | Đánh giá |
|---|---|---|
| Tr. 210–211, mục 5.1 và (5-1)–(5-3) | [Dòng 4–90](../report/sections/05-01-02-tran-long-vu.tex#L4-L90) | Đúng mối liên hệ giữa kiểm định hai phía và khoảng tin cậy. Giữ cách giải thích xác suất bao phủ khi lặp lại việc lấy mẫu. |
| Tr. 211–212, (5-4)–(5-7) | [Dòng 94–140](../report/sections/05-01-02-tran-long-vu.tex#L94-L140) | Đúng hệ số, bậc tự do và chiều bất đẳng thức. Giữ kiểm tra trường hợp $p=1$. |
| Tr. 212–213, (5-8) | [Dòng 167–191](../report/sections/05-01-02-tran-long-vu.tex#L167-L191) | Đặt tên riêng cho vectơ chuẩn và ma trận Wishart. Bản sửa nêu hai vectơ ở hai đầu là cùng một vectơ và giải thích tính độc lập với ma trận Wishart. |
| Tr. 213–215, Ví dụ 5.1 và 5.2 | [Dòng 193–355](../report/sections/05-01-02-tran-long-vu.tex#L193-L355) | Giữ kết luận hai ví dụ, phần tính thêm giá trị $p$ và Bảng 3. Đã giải thích các chênh lệch số học với giáo trình. |
| Tr. 215–216, (5-9) | [Dòng 357–390](../report/sections/05-01-02-tran-long-vu.tex#L357-L390) | Chứng minh đúng cho phép biến đổi affine khả nghịch. Đã biến đổi cả vectơ giả thuyết và ma trận hiệp phương sai. |

- [x] **Bổ sung nguồn** tại [Ví dụ 5.1](../report/sections/05-01-02-tran-long-vu.tex#L194) và [Ví dụ 5.2](../report/sections/05-01-02-tran-long-vu.tex#L227). Bảng 2 ghi rõ nguồn. Chú thích Hình 1–3 nêu cách nhóm dựng hình từ elip tin cậy, công thức (5-3) và phân phối (5-5).

Đã kiểm tra trang in 1–8 của bản PDF sau khi sửa. Hai ví dụ có nét ngang mở đầu, ô vuông đen bên phải dòng cuối và không tạo đề mục riêng trong mục lục. Nhật ký biên dịch không ghi nhận dòng tràn lề hoặc tham chiếu chưa xác định.
