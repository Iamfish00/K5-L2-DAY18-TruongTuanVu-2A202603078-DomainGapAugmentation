# Báo cáo Day 18

Mã số: 2A202603078

Link fork GitHub: https://github.com/Iamfish00/K5-L2-DAY18-TruongTuanVu-2A202603078-DomainGapAugmentation

Nơi train và thiết bị (CPU/GPU): Google Colab, GPU CUDA

## 1. Dữ liệu và rà nhãn

Tập `test_real` gồm 24 ảnh thật dùng để so cấu hình. So với nhãn gán sẵn, tập này giữ nguyên 113 box, chỉnh 5, thêm 4 và xóa 25. Tập `real_train` gồm 30 ảnh thật dùng để huấn luyện, giữ nguyên 158 box, chỉnh 1, thêm 7 và xóa 18. [Ảnh soát nhãn test](results/test_labels.jpg) · [Ảnh soát nhãn train](results/train_labels.jpg)

Trong `r058.jpg`, nhãn gán sẵn bỏ sót ba người ở phía bên phải ảnh. Hai người đứng gần nhau nên cần nhìn kỹ để tách hai khung, mỗi khung ôm sát phần người nhìn thấy. Một trường hợp khó là `r027.jpg`. Khung ô tô cũ sát mép trái chỉ rộng 7 pixel. Khung đó đã được xóa theo quy tắc bỏ các vật thể chỉ còn thấy một phần quá nhỏ. [Ảnh r058.jpg](data/images/real_train/r058.jpg) · [Ảnh r027.jpg](data/images/test_real/r027.jpg)

## 2. Baseline và domain gap

Domain gap (điểm AP50): 63.1

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 53.0 | 69.6 | 36.4 | 77.1 |
| synth_only | 32.4 | 41.9 | 22.9 | 95.5 |

`synth_only` đạt 95,5 AP50 trên ảnh mô phỏng và 32,4 trên ảnh thật, chênh 63,1 điểm. Trên ảnh thật, cấu hình này thấp hơn `real_only` 20,6 điểm. Trong `r028.jpg`, hai người đi bộ gần nhau ở nửa trái ảnh đều có khung đỏ trong ảnh bỏ sót. Họ xuất hiện nhỏ, cạnh các xe đỗ và trong vùng tối. Trong ảnh mô phỏng `g001.jpg`, người đi bộ ở gần máy ảnh và hiện rõ trên nền mặt đường thoáng. Hai ví dụ cho thấy kích thước và mức độ tách biệt của người đi bộ với nền có thể khác giữa hai tập. [Ảnh bỏ sót của synth_only](results/synth_only_misses.jpg) · [Ảnh g001.jpg](data/images/test_synth/g001.jpg)

## 3. Quá trình thử nghiệm

Cả bốn lượt dùng 30 ảnh train thật, 400 bước theo cấu hình, cỡ ảnh 480, `freeze = 10` và seed 0. Ảnh synthetic được lấy từ 448 ảnh bằng bộ chọn mặc định của lab với seed 0, không áp dụng bộ lọc ngày đêm, mưa, sương hay số vật thể. `thu1` lấy 200 ảnh, còn `thu2`, `thu3` và `thu4` lấy 100 ảnh. [Danh sách train thu1](datasets/thu1/train.txt) · [Danh sách train thu2](datasets/thu2/train.txt)

- **`thu1`.** Giả thuyết là thêm 200 ảnh mô phỏng vào 30 ảnh thật sẽ cải thiện AP50 trên ảnh thật. Kết quả đạt 56,4, tăng 3,4 điểm so với `real_only`. AP50 của `car` tăng từ 69,6 lên 76,7, còn `person` giảm từ 36,4 xuống 36,0. Lượt sau giảm số ảnh mô phỏng để xem mức tăng chung có giữ được hay không.
- **`thu2`.** Giả thuyết là 100 ảnh mô phỏng có thể cho AP50 thật tương đương 200 ảnh. Khi giảm xuống 100 ảnh, AP50 thật đạt 56,5, hơn `thu1` 0,1 điểm. AP50 của `person` tăng từ 36,0 lên 40,4, còn `car` giảm từ 76,7 xuống 72,5. Cấu hình 100 ảnh được dùng làm mốc cho hai lượt augmentation.
- **`thu3`.** Giả thuyết là lật ngang với xác suất 0,5 có thể giúp model nhận diện tốt hơn ở cả hai phía khung hình. So với `thu2`, AP50 thật giảm từ 56,5 xuống 54,5 và AP50 của cả hai lớp đều giảm. Trong ô `train-s-01-0030.jpg` của ảnh batch, chữ trên xe bị đảo chiều và khung lớp `person` vẫn bao quanh người. Lượt tiếp theo thử Mosaic riêng trên cấu hình `thu2`. [Ảnh batch của thu3](results/thu3_batch.jpg)
- **`thu4`.** Giả thuyết là Mosaic với xác suất 0,5 sẽ giúp model gặp nhiều bố cục hơn trong mỗi ảnh huấn luyện. So với `thu2`, AP50 thật giảm còn 55,6. AP50 của `car` tăng 2,9 điểm nhưng `person` giảm 4,6 điểm. Trong ô `train-s-01-0065.jpg` của ảnh batch, xe đỏ bị cắt bởi ranh giới ghép và khung ôm phần còn thấy, còn người ở mảnh dưới bên phải vẫn nằm trong khung lớp `person`. Sau lượt này, cấu hình `thu2` có AP50 thật cao nhất. [Ảnh batch của thu4](results/thu4_batch.jpg)

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 53.0 | 69.6 | 36.4 | 59.0 | 69.2 | 77.1 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 32.4 | 41.9 | 22.9 | 27.0 | 78.6 | 95.5 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 56.5 | 72.5 | 40.4 | 62.3 | 77.6 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 56.4 | 76.7 | 36.0 | 59.8 | 80.2 | 99.8 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 55.6 | 75.4 | 35.8 | 58.2 | 76.3 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 54.5 | 69.5 | 39.5 | 59.0 | 79.1 | 99.5 |

**Cấu hình chọn: `thu2`.** Với 30 ảnh thật và 100 ảnh mô phỏng, cấu hình này đạt **56,5 AP50 trên ảnh thật**, cao hơn `real_only` **3,5 điểm**. So với `real_only`, AP50 của `car` tăng 2,9 điểm và của `person` tăng 4,0 điểm. Chênh lệch 0,1 điểm giữa `thu2` và `thu1` rất nhỏ. Cả sáu cấu hình được so trên cùng 24 ảnh thật, nên thứ hạng có thể thay đổi trên một tập ảnh độc lập. [Cấu hình thu2](experiments/thu2.json) · [Kết quả thu2](results/thu2.json)
