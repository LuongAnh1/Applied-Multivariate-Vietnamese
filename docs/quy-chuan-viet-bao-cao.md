# Quy chuẩn viết báo cáo môn Phân tích số liệu

**Quy ước đã thống nhất · MI4024 · Nhóm 2**

Nhóm áp dụng các quy ước dưới đây khi biên tập phần lý thuyết, ví dụ và bài tập trong [báo cáo cuối kỳ](../README.md#báo-cáo-cuối-kỳ-của-nhóm-2). Nếu giảng viên cung cấp mẫu hoặc tiêu chí chấm cụ thể, nhóm ưu tiên hướng dẫn đó.

## 1. Các quyết định đã chốt

Nhóm chọn 1A, 2A, 3A, 4B và 5A. Các quy ước này áp dụng cho toàn bộ phần nội dung báo cáo. Trang bìa, bảng phân công và mục lục giữ bố cục riêng.

| Mã | Nội dung | Quy ước áp dụng |
|---|---|---|
| 1A | Tiêu đề và nhãn đầu đoạn | Tiêu đề, tên ví dụ và tên kết quả đứng riêng dòng. Khi dẫn một kết quả trong câu, ghi số hiệu ngay trong lời văn. Chuyển nhãn diễn giải thành câu văn. Cho phép *Chứng minh.* và *Lời giải.* cùng dòng với nội dung. |
| 2A | Cách ghi số | Dấu phẩy thập phân, khoảng trắng mảnh để nhóm hàng nghìn, ví dụ $1\,922{,}50$. |
| 3A | Ký hiệu chuyển vị | Dùng $\mathbf x'$ theo giáo trình. |
| 4B | Bố cục trang | Giữ khổ A4, cỡ chữ 12 pt và lề 2,5 cm. Giãn dòng 1,3 và thụt đầu dòng 1 cm đối với các đoạn văn thông thường. Căn số trang theo lề phải của khối văn bản và bỏ đường kẻ ngang ở chân trang. |
| 5A | Đánh số và đối chiếu giáo trình | Giữ số của giáo trình cho công thức, kết quả, ví dụ và bài tập lấy từ sách. Báo cáo tự đánh số đề mục, hình và bảng. |

Quy ước 5A phù hợp với [hướng dẫn hiện tại của nhóm](../README.md#cách-viết-vào-tệp). Phân biệt rõ kết quả nhóm tự tính với nội dung trích từ sách.

## 2. Tiêu đề và mạch văn

Dùng tối đa ba cấp đề mục chính trong phần nội dung. LaTeX tự đánh số. Hạn chế chia nhỏ đề mục khi chỉ có một vài câu giải thích.

| Cấp | Lệnh LaTeX | Ví dụ tiêu đề |
|---|---|---|
| Mục | `\section` | Biểu đồ kiểm soát chất lượng đa biến |
| Tiểu mục | `\subsection` | Thiết lập miền kiểm soát cho các quan sát tương lai |
| Tiểu mục cấp ba | `\subsubsection` | Miền dự báo cho một quan sát tương lai |

- Đặt tiêu đề trên dòng riêng, viết hoa chữ cái đầu và tên riêng, bỏ dấu chấm cuối tiêu đề. Dấu chấm phân cách số hiệu với tên ví dụ vẫn được giữ.
- Mỗi đoạn triển khai một ý chính. Câu đầu nêu vấn đề hoặc nối với kết quả trước. Các câu tiếp theo trình bày lập luận, phép tính và ý nghĩa của kết quả khi cần.
- Chuyển các nhãn như “Tính toán.”, “Các trục của elip.” và “Cách sử dụng.” thành câu dẫn. Nếu có nhiều bước thực sự cần tách, dùng danh sách đánh số hoặc các đề mục tương ứng với từng bước.
- Dành chữ đậm cho hệ thống tiêu đề, tên kết quả và các ký hiệu toán học có quy ước riêng. Có thể dùng chữ nghiêng khi giới thiệu một thuật ngữ mới. Trình bày định nghĩa và kết quả cùng mạch văn, bỏ khung màu quanh công thức và phát biểu.
- Dùng “ta” cho lập luận toán học, “nhóm” cho việc nhóm trực tiếp thực hiện. Nêu căn cứ của kết luận thay cho các cụm như “dễ dàng nhận thấy”, “điều thú vị là” hoặc “một phép tính bằng máy tính cho ra”.

Trong lớp tài liệu `article`, lệnh `\paragraph` mặc định tạo tiêu đề đậm cùng dòng và để một khoảng trống trước phần văn bản. Dấu chấm cuối nhãn do người viết nhập. Đây là một lựa chọn dàn trang hợp lệ. Đối với bài này, nên xét vai trò của từng nhãn trước khi biên tập. Chỉ thay đổi khoảng cách sau nhãn sẽ không giải quyết được các câu dẫn rời rạc. Xem [tài liệu LaTeX, mục 7.2.7, trang 33](https://www.latex-project.org/help/documentation/classes.pdf#page=33).

### Ví dụ biên tập

Cách viết trước khi biên tập Ví dụ 5.12

> **Cách sử dụng.** Với mỗi giai đoạn mới, ta so sánh bình phương khoảng cách Mahalanobis đến tâm mẫu với 8.74.

Minh họa cách viết theo quy ước 1A và 2A

> Để đánh giá một giai đoạn mới, ta tính bình phương khoảng cách Mahalanobis từ cặp số giờ làm thêm đến tâm mẫu. Nếu giá trị này vượt ngưỡng $8{,}74$, cần tìm hiểu nguyên nhân gây biến động. Ngay cả khi quy trình ổn định, biểu đồ vẫn có thể phát cảnh báo giả.

## 3. Chính tả, dấu câu và thuật ngữ

- Kiểm tra dấu tiếng Việt, tên người, tên cơ quan, tên địa danh, chữ viết tắt và đơn vị đo. Viết đầy đủ thuật ngữ ở lần xuất hiện đầu tiên, sau đó mới dùng dạng viết tắt.
- Trong văn xuôi, đặt dấu câu sát từ phía trước. Khi viết tiếp trên cùng dòng, để một khoảng trắng sau dấu câu. Không chèn khoảng trắng ngay sau dấu mở ngoặc hoặc ngay trước dấu đóng ngoặc.
- Không dùng nhiều dấu cách, dấu xuống dòng cưỡng bức hoặc dòng trống liên tiếp để căn chỉnh bố cục.
- Dùng nhất quán các thuật ngữ chỉ cùng một khái niệm trong thân bài, chú thích, bảng và nhãn trục. Trong mục kiểm soát chất lượng, ưu tiên “quy trình”, “miền dự báo”, “sự kiện bất thường”, “elip” cho hai chiều và “ellipsoid” cho trường hợp tổng quát.
- Phân biệt rõ các khái niệm gần nhau, chẳng hạn “miền tin cậy cho vectơ trung bình” và “miền dự báo cho một quan sát tương lai”. Khi nêu kết luận thống kê, chỉ khẳng định đến mức dữ liệu và giả thiết cho phép.

## 4. Công thức, ký hiệu và số liệu

Giới thiệu ký hiệu và điều kiện áp dụng trước khi dùng công thức. Viết công thức như một phần của câu. Nếu câu còn tiếp tục sau công thức, đặt dấu câu theo cấu trúc ngữ pháp. Nếu công thức kết thúc câu trần thuật, đặt dấu chấm cuối công thức.

Ví dụ về một câu có công thức ở giữa

> Vectơ trung bình mẫu được xác định bởi
>
> $$
> \bar{\mathbf X}=\frac{1}{n}\sum_{j=1}^{n}\mathbf X_j,
> $$
>
> trong đó $n$ là số quan sát trong mẫu.

| Đại lượng | Ký hiệu |
|---|---|
| Biến ngẫu nhiên và giá trị quan sát | $X$ và $x$ |
| Vectơ ngẫu nhiên và vectơ quan sát | $\mathbf X$ và $\mathbf x$ |
| Trung bình mẫu ngẫu nhiên và giá trị tính từ dữ liệu | $\bar{\mathbf X}$ và $\bar{\mathbf x}$ |
| Vectơ trung bình tổng thể | $\boldsymbol{\mu}$ |
| Ma trận hiệp phương sai tổng thể và mẫu | $\boldsymbol{\Sigma}$ và $\mathbf S$ |
| Nghịch đảo của ma trận hiệp phương sai mẫu | $\mathbf S^{-1}$ |

- Dùng $=$ cho đẳng thức chính xác và $\approx$ cho giá trị gần đúng. Giữ đủ độ chính xác ở các bước trung gian và ghi rõ khi chỉ làm tròn để hiển thị.
- Áp dụng cùng quy ước số thập phân cho lời văn, bảng, hình và công thức. Theo quy ước 2A, dùng `0{,}05` và `1\,922{,}50` trong chế độ toán của LaTeX. Giữ nguyên cú pháp số trong mã nguồn tính toán, tên tệp, số hiệu mục và số hiệu công thức.
- Ưu tiên dấu chấm phẩy giữa các tọa độ viết cùng dòng để tránh nhầm lẫn, chẳng hạn $(0{,}742\,;\,0{,}671)$.
- Căn giữa công thức hiển thị riêng, đặt số hiệu ở bên phải. Chia dòng tại các phép biến đổi dài. Giải thích bước suy luận quan trọng giữa các công thức.

## 5. Ví dụ, chứng minh, hình, bảng và trích dẫn

### Trình bày ví dụ và chứng minh

- Kẻ một nét ngang mảnh từ lề trái ngay phía trên tên ví dụ. Ở mục 6, nét kẻ dài bằng 20% chiều rộng dòng và dày 0,5 pt. Giữ nét kẻ, tên ví dụ và dòng đầu của nội dung trên cùng một trang.
- In đậm số hiệu và tên ví dụ trên một dòng riêng, chẳng hạn **Ví dụ 5.9. Elip kiểm soát cho hai loại giờ làm thêm**.
- Đặt ô vuông đen **■** sát lề phải trên dòng cuối của mỗi ví dụ và mỗi chứng minh. Chừa khoảng cách giữa dấu câu cuối cùng và ô vuông. Nếu ví dụ kéo dài qua nhiều trang, chỉ đặt ô vuông ở cuối ví dụ.
- Khi hai ví dụ nối tiếp nhau, nét ngang giữa chúng mở đầu ví dụ sau. Khi chuyển từ ví dụ sang phần lý thuyết, kết thúc bằng ô vuông và bỏ nét ngang bên dưới.

Có thể đối chiếu cách kết thúc Ví dụ 5.11, phần chứng minh Kết quả 5.6 và Ví dụ 5.12 ở trang 247–248 của giáo trình Johnson và Wichern, ấn bản thứ sáu.

### Vị trí và số hiệu của ví dụ

Đặt ví dụ ngay trong phần lý thuyết mà ví dụ minh họa. Mỗi ví dụ lấy từ giáo trình chỉ mang số hiệu gốc, không có số đề mục riêng và không xuất hiện trong mục lục. Chẳng hạn, Ví dụ 5.9 thuộc mục 6.1.2 “Elip kiểm soát cho hai đặc trưng”. Mục 6.1.3 “Biểu đồ $T^2$ theo thời gian” bao gồm Ví dụ 5.10 và Ví dụ 5.11.

Trong [phần khai báo chung](../report/preamble.tex), môi trường `viduBaoCao` nhận hai đối số là số hiệu và tên ví dụ. Môi trường này tự tạo tiêu đề bằng `\subsubsection*{...}`, kẻ nét ngang ở đầu và đặt ô vuông ở cuối ví dụ.

```latex
\begin{viduBaoCao}{5.9}{Elip kiểm soát cho hai loại giờ làm thêm}
  % Nội dung ví dụ
\end{viduBaoCao}
```

Khi chứng minh kết thúc bằng một câu văn, đặt `\dauKetThuc` ngay sau dấu chấm cuối câu. Nếu kết thúc bằng công thức riêng dòng chưa đánh số, dùng `\tag*{\(\blacksquare\)}` trong môi trường `equation*`.

### Nội dung ví dụ và nguồn trích dẫn

Một ví dụ nên giúp người đọc hiểu bài toán, nguồn dữ liệu, phương pháp, phép tính, kết quả và ý nghĩa thực tế. Có thể trình bày các ý này trong vài đoạn liên kết với nhau. Chỉ tách thành từng bước khi điều đó giúp người đọc theo dõi phép tính.

- Đặt tên bảng phía trên và chú thích hình phía dưới. Giới thiệu đối tượng trong lời văn, sau đó giải thích điều người đọc cần rút ra.
- Ghi rõ tên trục, đơn vị, mức xác suất và ý nghĩa màu hoặc dấu đánh dấu khi cần. Bảo đảm bản in đen trắng vẫn phân biệt được các đường quan trọng.
- Dùng `\label` và `\ref` cho tham chiếu nội bộ, `\cite` cho nguồn bên ngoài. Khi đối chiếu giáo trình, ghi rõ số trang, số bảng, số hình hoặc số công thức gốc.
- Với số liệu tính lại hay hình vẽ lại, ghi nguồn dữ liệu và mô tả ngắn gọn thao tác của nhóm. Chẳng hạn, cần nói rõ đã loại giai đoạn 11 trước khi dựng elip dự báo trong Ví dụ 5.12.

## 6. Kiểm tra trước khi nộp

Các ô dưới đây dành cho lần rà soát toàn báo cáo trước khi nộp.

- [ ] Đối chiếu mẫu và tiêu chí chấm của giảng viên nếu có.
- [ ] Rà tiêu đề, đoạn văn, chính tả, viết hoa, dấu câu và thuật ngữ ở cả phần lý thuyết lẫn bài tập.
- [ ] Kiểm tra ký hiệu, giả thiết, đơn vị, số thập phân, phép làm tròn và ý nghĩa thống kê của kết luận.
- [ ] Kiểm tra nguồn trích dẫn, số hiệu và tham chiếu chéo giữa các phần.
- [ ] Kiểm tra số hiệu ví dụ theo giáo trình và bảo đảm mục lục chỉ liệt kê các đề mục, không liệt kê từng ví dụ.
- [ ] Kiểm tra nét ngang đầu mỗi ví dụ và ô vuông đen ở lề phải cuối mỗi ví dụ, mỗi chứng minh.
- [ ] Biên dịch theo [hướng dẫn của dự án](../README.md#biên-dịch-và-nộp-báo-cáo). Kiểm tra ký tự bị thiếu, dòng tràn lề và tham chiếu chưa xác định.
- [ ] Đọc PDF theo thứ tự trang. Kiểm tra mục lục, số trang, tiêu đề bị tách khỏi nội dung, hình bảng sai vị trí, chú thích và công thức bị ngắt dòng.
- [ ] Rà lại bản in hoặc bản xem trước ở khổ A4, đặc biệt các bảng rộng, cỡ chữ trên hình và những trang chuyển mục.
