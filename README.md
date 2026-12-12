# CareVision — Tooth Segmentation

[Báo cáo (PDF)](docs/Tooth_Segmentation_Report.pdf) · [Báo cáo (Word)](docs/Tooth_Segmentation_Report.docx) · [Slide thuyết trình (PowerPoint)](docs/Tooth_Segmentation_Slides.pptx)

**Demo:** [Mở notebook trên Google Colab](https://colab.research.google.com/drive/1EvlCDI9rj_UeTa-J3JVHw3hdBUUSwIW5)

Dự án thuộc **AIO Vietnam Conquer Warm-up**. Mục tiêu là phân đoạn vùng răng trên ảnh X-quang toàn cảnh và so sánh U-Net với các phương pháp xử lý ảnh dựa trên ngưỡng.

## Chạy thử với ảnh test

1. [Tải 50 ảnh X-quang test trên Google Drive](https://drive.google.com/file/d/1e5J25nfPgZVJlwelSrdWXV7PxU5BDIK-/view?usp=drive_link) và giải nén `test_images.zip`.
2. Mở notebook Colab ở trên. Kiểm tra đường dẫn đến checkpoint U-Net trong Drive của bạn rồi chạy ô demo.
3. Nhấn **Choose Files** và chọn một ảnh JPG đã giải nén. Colab hiển thị ảnh gốc, mask dự đoán và ảnh chồng mask.

File ZIP chỉ chứa ảnh đầu vào. Để tính Dice và IoU, bạn cần thêm mask tham chiếu từ bộ dữ liệu Mendeley.

## Dữ liệu và quy trình

- **329 cặp ảnh–mask**. Train 230, validation 49, test 50.
- Mask nhị phân dùng giá trị **0** cho nền và **1** cho răng.
- Ảnh và mask được resize về **320 × 512** pixel.
- Baseline gồm Otsu và Otsu kết hợp morphology. Kernel **7 × 7** đạt Dice validation cao nhất trong các kích thước 3 × 3, 5 × 5 và 7 × 7 đã thử.
- U-Net được thử với Binary Cross-Entropy (BCE) và BCE + Dice loss. Validation được dùng để khảo sát ngưỡng và checkpoint.

## Kết quả trên cùng 50 ảnh test

| Phương pháp | Mean Dice | Mean IoU |
| --- | ---: | ---: |
| Otsu | 0.3618 | 0.2220 |
| Otsu + morphology 7 × 7 | 0.3712 | 0.2292 |
| U-Net, bảng so sánh cuối | **0.7760** | **0.6436** |

Dice và IoU đo độ chồng khớp giữa mask dự đoán và mask tham chiếu ở cấp pixel. Trong bảng so sánh cuối, U-Net cao hơn baseline cổ điển tốt nhất **0.4048 Dice** và **0.4144 IoU**.

## Phân tích lỗi

![Mask tham chiếu, mask dự đoán và overlay lỗi của ảnh test số 20 trong lần đánh giá ban đầu](test-case-20.png)

**Nguồn ảnh X-quang và mask tham chiếu:** Chowdhury, A. S. M. Rayhan, Syed Ali Awsaf, Abidur Rahman và Md. Jamaner Rahaman (2026), [Dental Panoramic Radiography Dataset for Pixel level Semantic Segmentation of Teeth](https://doi.org/10.17632/jrz4nj82zv.1), Mendeley Data, phiên bản 1, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). CareVision đã thay đổi kích thước ảnh và tạo overlay lỗi dự đoán.

Ảnh test #20 ở lần đánh giá ban đầu. Xanh dương là vùng răng bỏ sót, đỏ là vùng nền tô nhầm. Trong bảng đối chiếu theo ca, Dice của ảnh này tăng từ 0.0183 lên 0.1745 và recall tăng từ 0.9% lên 9.8%. Phần lớn pixel răng vẫn bị bỏ sót sau lần đánh giá lại.

## Tái lập thí nghiệm

Mở [notebook dự án](Tooth_Segmentation_fixed.ipynb) trên GitHub hoặc dùng link Colab ở trên. Checkpoint lưu riêng. Dataset gồm các thư mục `images/` và `masks/` cùng tệp `_classes.csv`. Nguồn dữ liệu của dự án là [bộ ảnh X-quang toàn cảnh trên Mendeley Data](https://data.mendeley.com/datasets/jrz4nj82zv/1). Điều khoản sử dụng nằm trong tài liệu đi kèm dataset.

Notebook đọc dữ liệu từ Google Drive tại `/content/drive/MyDrive/Topic1_Mendeley`. Chỉnh `data_dir` trong phần chuẩn bị dữ liệu nếu thư mục Drive của bạn khác. Đối chiếu checkpoint dùng ở bảng test cuối (epoch 7 hoặc epoch 9) và xác minh cấu hình của hai mốc 0.6914/0.5414 và 0.7270/0.5850 trước khi gán điểm cho epoch cụ thể.

## Nhóm

CareVision • AIO Vietnam Conquer Warm-up
