# Applied Multivariate Vietnamese

Repo này quản lý bản dịch Chương 5, slide thuyết trình và báo cáo nhóm.

Thành viên viết báo cáo cuối kỳ có thể tra [bảng phân công và hướng dẫn biên dịch](#báo-cáo-cuối-kỳ-của-nhóm-2).

## Cấu trúc thư mục

```text
.
├── translation/          # Bản dịch Chapter 5 dạng LaTeX
│   ├── main.tex
│   ├── preamble.tex
│   ├── chapters/
│   └── figures/
├── report/               # Báo cáo nhóm, có main.tex và tài nguyên riêng
├── slides/               # Slide thuyết trình dạng Beamer/LaTeX
│   ├── main.tex
│   ├── beamerthemeHUST.sty
│   ├── images/           # Ảnh nền/logo blue của HUST theme
│   ├── figures/          # Hình minh họa riêng của nhóm
│   └── sections/         # Chia slide theo mục gốc của Chapter 5 và bài tập
├── .github/workflows/    # CI kiểm tra build LaTeX
└── README.md
```

## Sửa ở đâu

- Sửa nội dung bản dịch trong `translation/chapters/*.tex`.
- Sửa cấu hình bản dịch trong `translation/preamble.tex`.
- Sửa nội dung slide trong `slides/sections/*.tex`.
- Sửa cấu hình/tựa đề/thứ tự slide trong `slides/main.tex`.
- Thêm hình cho bản dịch vào `translation/figures/`.
- Thêm hình riêng cho slide vào `slides/figures/`.

## Build bản dịch

Project dùng `fontspec`, vì vậy phải build bằng XeLaTeX hoặc LuaLaTeX. Không dùng `pdflatex`.

```powershell
cd translation
xelatex -interaction=nonstopmode -file-line-error main.tex
```

Nếu có mục lục, citation hoặc cross-reference, chạy lệnh build từ 2 lần trở lên để LaTeX cập nhật số trang và tham chiếu.

## Báo cáo cuối kỳ của Nhóm 2

Báo cáo môn **Phân tích số liệu (MI4024)**, lớp **176334**, trình bày Chương 5 về suy luận đối với vectơ trung bình. [report/main.tex](report/main.tex) là tệp biên dịch riêng của báo cáo. Sau bìa là trang phân công, mục lục và nội dung. Trong bảng dưới đây, 5.1–5.6 là số mục của **giáo trình**. Trong báo cáo, sáu mục lý thuyết được đánh số 1–6, tiếp theo là mục 7 dành cho bài tập.

### Phân công viết

| Thành viên | Phần phụ trách | Tệp LaTeX cần sửa |
| --- | --- | --- |
| Trần Long Vũ | Mục 5.1 và 5.2. Giới thiệu và giả thuyết về vectơ trung bình. | [05-01-02-tran-long-vu.tex](report/sections/05-01-02-tran-long-vu.tex) |
| Hồ Xuân Bắc | Mục 5.3. Kiểm định Hotelling T² và kiểm định tỷ số hợp lý. | [05-03-ho-xuan-bac.tex](report/sections/05-03-ho-xuan-bac.tex) |
| Nguyễn Xuân Cường | Mục 5.4. Miền tin cậy, các trục của elip và Ví dụ 5.3. | [05-04-mien-tin-cay.tex](report/sections/05-04-mien-tin-cay.tex) |
| Vũ Công Hiệp | Mục 5.4. Khoảng tin cậy đồng thời, Ví dụ 5.4–5.5 và so sánh với khoảng từng thành phần. | [05-04-mien-tin-cay.tex](report/sections/05-04-mien-tin-cay.tex) |
| Nguyễn Minh Đức | Mục 5.4. Phương pháp Bonferroni, Ví dụ 5.6 và kết luận. | [05-04-mien-tin-cay.tex](report/sections/05-04-mien-tin-cay.tex) |
| Phạm Minh Hiếu | Mục 5.5. Suy luận mẫu lớn về vectơ trung bình tổng thể. | [05-05-pham-minh-hieu.tex](report/sections/05-05-pham-minh-hieu.tex) |
| Trần Lương Anh (trưởng nhóm) | Mục 5.6. Từ phần mở đầu đến hết trường hợp 1, kết thúc ở Ví dụ 5.11 về rô-bốt hàn. | [05-06-kiem-soat-chat-luong.tex](report/sections/05-06-kiem-soat-chat-luong.tex) |
| Nguyễn Bá Đức Huy | Mục 5.6. Từ trường hợp 2 đến hết mục, gồm miền kiểm soát cho quan sát tương lai và trung bình mẫu con. | [05-06-kiem-soat-chat-luong.tex](report/sections/05-06-kiem-soat-chat-luong.tex) |
| Nguyễn Thị Thảo | Toàn bộ bài tập cuối chương, gồm đề và lời giải các bài 5.1–5.5. | [bai-tap-nguyen-thi-thao.tex](report/sections/bai-tap-nguyen-thi-thao.tex) |

### Cách viết vào tệp

- Mở tệp ở dòng mang tên mình và viết dưới tiêu đề đã có. Với hai tệp dùng chung ở mục 5.4 và 5.6, tìm chú thích `% BẮT ĐẦU — Họ và tên` và viết trước dòng `% KẾT THÚC — Họ và tên` tương ứng.
- Dùng tiêu đề tiếng Việt. LaTeX tự đánh số các mục và tiểu mục qua `\section{...}` và `\subsection{...}`. Riêng tệp bài tập đã có các mốc `\baitap{5.1}` đến `\baitap{5.5}`. Viết đề và lời giải ngay dưới từng mốc để giữ số bài theo sách.
- Có thể đối chiếu công thức và ví dụ trong [bản dịch](translation/chapters/), thứ tự trình bày trong [slide](slides/sections/) và kết quả tính trong [notebook](notebooks/). Nếu thêm hình, đặt hình trong `report/assets/` và dùng đường dẫn từ thư mục `report/`, chẳng hạn `\includegraphics[width=.8\linewidth]{assets/ten-hinh.png}`.
- [noi-dung.tex](report/sections/noi-dung.tex) đã ghép các tệp bằng `\input`. Khi sửa bìa, cập nhật [metadata.tex](report/metadata.tex). Khi sửa bảng phân công hoặc điểm đóng góp in trong báo cáo, cập nhật [thanh-vien.tex](report/sections/thanh-vien.tex).

### Biên dịch và nộp báo cáo

Từ thư mục gốc của repo, chạy XeLaTeX hai lượt để cập nhật mục lục và số trang.

```powershell
cd report
xelatex -halt-on-error -interaction=nonstopmode main.tex
xelatex -halt-on-error -interaction=nonstopmode main.tex
```

Bản PDF nằm tại `report/main.pdf`. Khi có thay đổi ở thư mục `report/` trong pull request vào `main`, GitHub Actions cũng biên dịch báo cáo. Mở lần chạy **Build report PDF** và tải `report-pdf` ở phần **Artifacts**. [Cấu hình biên dịch báo cáo](.github/workflows/report-build.yml)

Khi nộp cuối kỳ, nhóm trưởng chuẩn bị bản mềm gồm mã nguồn LaTeX và PDF, cùng một bản in thành quyển. Để người nhận biên dịch lại được, gửi kèm các tệp `.tex` và thư mục `assets/` theo đúng cấu trúc trong `report/`.

## Build slide

```powershell
cd slides
xelatex -interaction=nonstopmode -file-line-error main.tex
```

## CI/CD kiểm tra biên dịch

GitHub Actions tại `.github/workflows/latex-build.yml` sẽ build cả hai project:

- `translation/main.tex` cho bản dịch.
- `slides/main.tex` cho slide.

Workflow chạy khi có Pull Request vào `main`, khi push lên `main` các file LaTeX/hình ảnh, hoặc khi chạy thủ công bằng `workflow_dispatch`.

## Quy trình làm việc với Git

- Không commit trực tiếp vào `main`.
- Mỗi thay đổi nên tạo một nhánh riêng, ví dụ `feature/ch05-02-content` hoặc `feature/slides-outline`.
- Sau khi sửa xong, push nhánh lên GitHub và tạo Pull Request vào `main`.
- Chủ repo review Pull Request trước khi merge.
- Không commit các file build tự sinh như `.aux`, `.log`, `.synctex.gz`, `.pdf`; các file này đã được cấu hình trong `.gitignore`.
