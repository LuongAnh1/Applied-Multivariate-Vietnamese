# Rà soát mục 5.3 — Hồ Xuân Bắc

Theo [phân công của nhóm](../README.md#phân-công-viết), Bắc phụ trách [mục 3 của báo cáo](../report/sections/05-03-ho-xuan-bac.tex), trang in 8–14. Bản gốc tại commit `3c0e0ba` được đối chiếu với [quy chuẩn trình bày](quy-chuan-viet-bao-cao.md) và mục 5.3 của Johnson và Wichern, *Applied Multivariate Statistical Analysis*, ấn bản thứ sáu, tr. 216–220 (trang 237–241 của tệp PDF). Các số dòng dưới đây ứng với bản sau khi chỉnh sửa.

**Đánh giá chung**

Các công thức (5-10) đến (5-16) khớp với giáo trình. Chứng minh Kết quả 5.1 đúng, kể cả dấu của định thức khối và số mũ khi chuyển ngưỡng bác bỏ từ $T^2$ sang $\Lambda$. Hai phép kiểm tra bằng số đều cho kết quả đúng đến độ chính xác đã ghi.

Đã xử lý cả 14 điểm trong phạm vi của Bắc. Bản sửa phân biệt ngưỡng chính xác của kiểm định tỷ số hợp lý với ngưỡng xấp xỉ chi bình phương. Trong Ví dụ 5.2, hai cách cùng bác bỏ $H_0$ ở mức 10% nhưng cho hai quyết định khác nhau ở mức 5%.

## 1. Kiến thức và lập luận

### Diễn giải kết quả kiểm định

- [x] **Diễn giải hàm hợp lý theo dữ liệu quan sát.** Ở [dòng 56–86](../report/sections/05-03-ho-xuan-bac.tex#L56-L86) và [dòng 88–121](../report/sections/05-03-ho-xuan-bac.tex#L88-L121), các tham số được chọn để cực đại hóa mật độ đồng thời tại mẫu quan sát. Dưới $H_0$, ta giữ cố định $\boldsymbol{\mu}_0$ và chỉ cực đại hóa theo $\boldsymbol{\Sigma}$.

- [x] **Diễn giải quyết định bác bỏ.** Ở [dòng 125–154](../report/sections/05-03-ho-xuan-bac.tex#L125-L154), giá trị nhỏ của $\Lambda$ phản ánh mức giảm của cực đại hàm hợp lý khi cố định vectơ trung bình. Quy tắc bác bỏ dùng ngưỡng thỏa mãn $P_{H_0}(\Lambda<c_\alpha)=\alpha$. Phần tổng quát ở [dòng 315–329](../report/sections/05-03-ho-xuan-bac.tex#L315-L329) cũng xác định ngưỡng dựa vào phân phối dưới $H_0$.

- [x] **Giới hạn kết luận về tính tối ưu.** Ở [dòng 384–398](../report/sections/05-03-ho-xuan-bac.tex#L384-L398), bổ đề Neyman–Pearson được dùng cho hai giả thuyết đơn. Với đối thuyết một phía, bản sửa nêu trường hợp họ phân phối một tham số có tỷ số hợp lý đơn điệu. Đã bỏ khẳng định chung về lực trung bình cao nhất. Kết quả 5.2 mô tả phân phối giới hạn dưới $H_0$.

- [x] **Nêu điều kiện để hai kiểm định cho cùng quyết định.** Phép chuyển ngưỡng ở [dòng 220–230](../report/sections/05-03-ho-xuan-bac.tex#L220-L230) và Bảng 4 ở [dòng 400–431](../report/sections/05-03-ho-xuan-bac.tex#L400-L431) dùng cùng mức ý nghĩa và các ngưỡng chính xác tương ứng. Từ (5-14) suy ra $(n-p)(\Lambda^{-2/n}-1)/p=(n-p)T^2/[(n-1)p]$. Vì vậy cả hai cột đều có thể biểu diễn phân phối chính xác qua $F_{p,n-p}$.

### Điều kiện áp dụng

- [x] **Đặt giả thiết trước bước cực đại hóa.** Ở [dòng 11–20](../report/sections/05-03-ho-xuan-bac.tex#L11-L20), ma trận $\boldsymbol{\Sigma}$ xác định dương và $n>p$, nên $\mathbf S$ xác định dương với xác suất 1. Tại [dòng 104–115](../report/sections/05-03-ho-xuan-bac.tex#L104-L115), đẳng thức $n\widehat{\boldsymbol{\Sigma}}_0=(n-1)\mathbf S+n\mathbf d\mathbf d'$ giải thích vì sao có thể áp dụng Kết quả 4.10 dưới $H_0$.

- [x] **Gắn điều kiện chính quy với Kết quả 5.2.** Ở [dòng 331–351](../report/sections/05-03-ho-xuan-bac.tex#L331-L351), phát biểu định lý Wilks nêu rõ giả thuyết không, điều kiện chính quy và giả thiết số chiều cố định khi cỡ mẫu tăng. Việc cố định $p$ thành phần của vectơ trung bình tạo ra $p$ ràng buộc độc lập, nên $\nu-\nu_0=p$.

## 2. Kiểm tra lại số liệu

### Phép tính từ Ví dụ 5.1

Ở [dòng 243–267](../report/sections/05-03-ho-xuan-bac.tex#L243-L267), hai định thức lần lượt bằng $108$ và $150$. Từ đó $\Lambda^{2/n}=108/150=0{,}72$ và $T^2=2(150/108-1)=7/9$, khớp với cách tính qua $\mathbf S^{-1}$ ở tr. 214.

### Phép tính từ Ví dụ 5.2

Tính lại từ 20 quan sát trong Bảng 5.1 của giáo trình, tr. 215, với $\boldsymbol{\mu}_0'=[4\,;\,50\,;\,10]$. Dùng hai ma trận ở mục 1 trên đây, giữ đủ chữ số ở bước trung gian. Đặt $R=\Lambda^{2/n}$ và $D=-2\ln\Lambda=-n\ln R$ để đối chiếu các thang đo.

| Đại lượng | Giá trị quan sát | Ngưỡng chính xác ở mức 10% | Miền bác bỏ |
|---|---:|---:|---|
| $T^2$ | 9,738773 | 8,172573 | Phía trên |
| $R$ | 0,661128 | 0,699234 | Phía dưới |
| $\Lambda=R^{10}$ | 0,015953 | 0,027940 | Phía dưới |
| $D$ | 8,276164 | 7,155382 | Phía trên |

Hai định thức tính lại là $8\,108\,728{,}99$ và $12\,264\,995{,}82$ khi làm tròn đến hai chữ số thập phân. Hai kết quả ở [dòng 269–280](../report/sections/05-03-ho-xuan-bac.tex#L269-L280) khớp với phép tính lại.

- [x] **Thống nhất ngưỡng với phần của Vũ.** Ở [dòng 281–283](../report/sections/05-03-ho-xuan-bac.tex#L281-L283), ngưỡng $c_T\approx8{,}17$ được tính từ $F_{3,17}(0{,}10)\approx2{,}437434$. Giáo trình làm tròn phân vị thành 2,44 trước khi nhân nên thu được 8,18. [Ví dụ 5.2 trong báo cáo](../report/sections/05-01-02-tran-long-vu.tex#L288-L294) đã giải thích chênh lệch này.

- [x] **Dùng dấu gần đúng và tính từ số chưa làm tròn.** Các phép tính ở [dòng 276–283](../report/sections/05-03-ho-xuan-bac.tex#L276-L283) và [dòng 353–363](../report/sections/05-03-ho-xuan-bac.tex#L353-L363) giữ $R$ ở dạng ký hiệu đến bước cuối. Bản sửa dùng $T^2=19(R^{-1}-1)\approx9{,}74$ và $D_{\mathrm{obs}}=-20\ln R_{\mathrm{obs}}\approx8{,}28$.

### Kiểm định chính xác và xấp xỉ chi bình phương

- [x] **Tách giá trị $p$ của mẫu khỏi xác suất sai lầm loại I.** Phép tính ở [dòng 353–366](../report/sections/05-03-ho-xuan-bac.tex#L353-L366) dùng xác suất đuôi tại thống kê quan sát. Phép tính ở [dòng 368–382](../report/sections/05-03-ho-xuan-bac.tex#L368-L382) dùng phân phối chính xác dưới $H_0$ để tính xác suất vượt ngưỡng xấp xỉ.

| Cách tính | Giá trị $p$ | Quyết định ở mức 10% | Quyết định ở mức 5% |
|---|---:|---|---|
| Chính xác, $P(F_{3,17}>17T^2_{\mathrm{obs}}/57)$ | 0,06493 | Bác bỏ $H_0$ | Chưa đủ bằng chứng bác bỏ $H_0$ |
| Xấp xỉ, $P(\chi^2_3>D_{\mathrm{obs}})$ | 0,04064 | Bác bỏ $H_0$ | Bác bỏ $H_0$ |

Để kiểm tra mức ý nghĩa thực tế, gọi $q=\chi^2_3(0{,}10)\approx6{,}251389$ là phân vị đuôi phải 10%. Quy tắc bác bỏ $D>q$ tương đương với $T^2>19[\exp(q/20)-1]\approx6{,}971724$. Dưới $H_0$, ta có $(17/57)T^2\sim F_{3,17}$, nên

$$
P_{H_0}(D>q)
=P\left(F_{3,17}>\frac{17}{57}\,19[\exp(q/20)-1]\right)
\approx 0{,}140918.
$$

Vì vậy, với $n=20$, $p=3$ và mẫu chuẩn, quy tắc xấp xỉ ở mức danh nghĩa 10% có xác suất sai lầm loại I khoảng 14,09%. Đây là đặc tính của quy tắc kiểm định dưới $H_0$. Hai giá trị $p$ trong bảng phụ thuộc vào mẫu đã quan sát.

## 3. Văn phong và thuật ngữ

- [x] **Rút gọn phần mở đầu.** Ở [dòng 5–9](../report/sections/05-03-ho-xuan-bac.tex#L5-L9), đoạn mở đầu đi thẳng vào hai cực đại của hàm hợp lý và mối liên hệ với kiểm định Hotelling. Đã bỏ câu lặp ý cuối mục 2, lời giải thích về việc đánh số và chú thích dài ở trang 8.

- [x] **Thống nhất thuật ngữ và rút gọn lời dẫn.** Các thay đổi chính được ghi lại theo vị trí trong bản đã sửa.

| Vị trí sau sửa | Cách viết cũ | Nội dung sau sửa |
|---|---|---|
| [dòng 56–59](../report/sections/05-03-ho-xuan-bac.tex#L56-L59) | “Nhóm kiểm tra lại (5-10) như sau.” | Nêu lý do các số hạng chéo triệt tiêu rồi khai triển tổng tích chéo. |
| [dòng 135–141](../report/sections/05-03-ho-xuan-bac.tex#L135-L141) | “tiêu chuẩn Lambda của Wilks … gọi tắt là Lambda của Wilks” | Giới thiệu Lambda của Wilks một lần cùng ký hiệu $R=\Lambda^{2/n}$. |
| [dòng 153–154](../report/sections/05-03-ho-xuan-bac.tex#L153-L154) | “May mắn là, nhờ quan hệ …” | Xác định ngưỡng của $\Lambda$ từ phân phối $F$ qua quan hệ với $T^2$. |
| [dòng 243–246](../report/sections/05-03-ho-xuan-bac.tex#L243-L246) | “Giáo trình không có ví dụ riêng cho mục 5.3, nên nhóm kiểm tra …” | Nêu trực tiếp mục đích kiểm tra (5-15) bằng dữ liệu của Ví dụ 5.1. |
| [dòng 287–289](../report/sections/05-03-ho-xuan-bac.tex#L287-L289) | “Trong trường hợp một biến … quy về các thống kê $F$ và $t$” | Giới hạn nhận xét về kiểm định $t$ và $F$ trong một số bài toán với tổng thể chuẩn một biến. |
| [dòng 340–351](../report/sections/05-03-ho-xuan-bac.tex#L340-L351) | “khi bình phương” | Dùng “chi bình phương” thống nhất với mục 5. |
| [dòng 384–390](../report/sections/05-03-ho-xuan-bac.tex#L384-L390) | “lực kiểm định … là đường cong hoặc mặt cong có độ cao …” | Định nghĩa hàm lực bằng $\pi(\boldsymbol{\theta})=P_{\boldsymbol{\theta}}(\text{bác bỏ }H_0)$. |

## 4. LaTeX, trích dẫn và bố cục PDF

- [x] **Dùng tham chiếu tự động.** Các công thức (5-4), (5-6), (5-7) ở [dòng 158–164](../report/sections/05-03-ho-xuan-bac.tex#L158-L164) và (5-5) ở [dòng 373–378](../report/sections/05-03-ho-xuan-bac.tex#L373-L378) dùng `\eqref`. Nguồn dữ liệu mồ hôi ở [dòng 269–271](../report/sections/05-03-ho-xuan-bac.tex#L269-L271) dùng `\ref{tab:vu-mo-hoi}`. Phần suy luận mẫu lớn ở [dòng 348–351](../report/sections/05-03-ho-xuan-bac.tex#L348-L351) dùng `\ref{sec:suy-luan-mau-lon}`.

- [x] **Làm rõ nguồn trích dẫn.** Ở [dòng 5–9](../report/sections/05-03-ho-xuan-bac.tex#L5-L9), trích dẫn trực tiếp tr. 216–220 của Johnson và Wichern thay cho chú thích dẫn số [3] ở danh mục của giáo trình. Phần cực đại hóa dẫn thêm tr. 169, 170 và 172.

- [x] **Tránh ngắt số hiệu công thức và rút gọn biểu thức dài.** Đã giữ liền các số hiệu (4-13), (4-14) và (4-18) bằng `\mbox`. Chứng minh ở [dòng 174–218](../report/sections/05-03-ho-xuan-bac.tex#L174-L218) dùng $\mathbf A_{11}=(n-1)\mathbf S$ và $\mathbf d=\bar{\mathbf x}-\boldsymbol{\mu}_0$, tách hai cách tính định thức thành hai công thức ngắn.

Đã kiểm tra trang in 8–14 của `report/main.pdf` sau khi sửa. Dấu vuông đen cuối chứng minh nằm sát lề phải trang 11. Hai phép tính từ Ví dụ 5.1 và 5.2 ở trang 12 không tạo đề mục mới. Phần dẫn và Bảng 4 nằm trọn trên trang 14, trước khi mục 4 bắt đầu ở trang 15. Lần biên dịch cuối không có cảnh báo tràn dòng hoặc tham chiếu chưa xác định.

## 5. Đối chiếu giáo trình và những điểm đã giữ

| Trang in của giáo trình | Nội dung đã kiểm tra | Nhận xét |
|---|---|---|
| 169–172 | (4-13), (4-14), Kết quả 4.10 và (4-18) | Phép đổi sang vết, phân tích tổng tích chéo và điều kiện đạt dấu bằng của bổ đề đều đúng. |
| 213–215 | Ví dụ 5.1, 5.2 và Bảng 5.1 | Giữ dữ liệu gốc và ghi rõ phần tính định thức là phép kiểm tra bổ sung của nhóm. |
| 216–217 | (5-10) đến (5-13) | Giữ mẫu số $n$ trong hai ước lượng hợp lý cực đại, phân biệt với $n-1$ trong $\mathbf S$. Thứ tự hai định thức trong (5-12) đúng. |
| 218–219 | Kết quả 5.1, (5-14) và (5-15) | Giữ giải thích về định thức cấp một và tính giảm ngặt. Phần suy ra $c_\alpha$ bổ sung hữu ích cho giáo trình. |
| 219–220 | (5-16), Kết quả 5.2 và lực kiểm định | Số chiều hai không gian tham số và hiệu $\nu-\nu_0=p$ đều đúng. Đã so sánh hai cách tính giá trị $p$ và giới hạn phạm vi kết luận về tính tối ưu. |
