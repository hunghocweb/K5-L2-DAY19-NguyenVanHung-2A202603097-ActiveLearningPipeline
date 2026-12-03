# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo.** Dùng `yolo26n.pt` cho baseline COCO và khởi tạo lại từ cùng weight ở mỗi vòng. Ba vòng chạy trên Colab T4 với Ultralytics 8.4.215, ảnh đầu vào 640 px, 50 epoch và seed huấn luyện 19.
- **Bộ Test.** 30 ảnh đã duyệt, gồm 106 box, trong đó có 82 car, 12 truck và 12 pedestrian. Mã SHA-256 của nhãn Test khớp giữa các lần đánh giá.
- **Chọn 20 ảnh Vòng 0.** Dùng danh sách đã xuất từ web, trải qua 7 đoạn ghi. Mỗi đoạn R01, R02, R03, R07, R08 và R09 có 3 ảnh, còn R10 có 2 ảnh. Các khung cùng đoạn cách nhau ít nhất 3 giây. Cách phân bố này tạo tập khởi đầu có nhiều bối cảnh đường phố và giảm lặp giữa các khung liên tiếp.
- **Quy ước gán nhãn.** Dùng ngưỡng chiều cao 16 px trên ảnh gốc, vẽ theo phần nhìn thấy và bỏ rơ-moóc lưới đứng riêng, như trong `d19_025.jpg` và `d19_047.jpg`. Ở `d19_137.jpg`, bỏ biển công trường và cọc tiêu, giữ box xe chuyên dụng. Trợ lý AI trực tiếp soát và chỉnh nhãn Vòng 1 và Vòng 2 bằng cách đối chiếu ảnh gốc với box gợi ý. Số liệu đánh giá lấy từ các lượt huấn luyện Colab.

## 2. Kết quả từng phase

AP50 dùng IoU 0,50 và mAP50 là trung bình AP50 của ba lớp. Precision, recall và F1 trong bảng dùng ngưỡng confidence 0,25.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.659 | 0.796 | 0.736 | 0.765 | 0.855 | 0.330 | 0.794 |
| round0 | 20 | 0.682 | 0.889 | 0.755 | 0.816 | 0.929 | 0.429 | 0.687 |
| round1 | 35 | 0.612 | 0.798 | 0.783 | 0.790 | 0.933 | 0.404 | 0.499 |
| round2 | 50 | 0.766 | 0.825 | 0.802 | 0.813 | 0.927 | 0.627 | 0.744 |

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | Ví dụ và lý do có thể làm model phân vân |
|---|---:|---|---|
| round1 | 15/15 | 32 / 33 / 1 / 9 / 2 | `d19_025.jpg` có điểm bất định 0,9672. Rơ-moóc lưới che một phần xe ở phía trước, còn xe tải thùng trắng chỉ lộ phần trên. Ở `d19_008.jpg` (0,7636), xe và người đi bộ chồng lấp giữa giao lộ có tương phản mạnh. |
| round2 | 15/15 | 28 / 18 / 1 / 5 / 7 | `d19_249.jpg` có điểm 0,8082. Model bỏ sót xe tải đang mở thùng và gán một vùng sáng gần người thành truck. Ở `d19_137.jpg` (0,5785), biển công trường và cọc tiêu được gợi ý nhầm thành pedestrian. |

## 4. Phân tích

- **So sánh với baseline COCO.** mAP50 lần lượt là 0,659, 0,682, 0,612 và 0,766. Vòng 1 giảm chủ yếu ở pedestrian, từ AP50 0,687 xuống 0,499. Vòng 2 tăng khoảng 10,6 điểm phần trăm mAP50 so với baseline và có recall cao nhất (0,802). F1 của Vòng 0 là 0,816, nhỉnh hơn Vòng 2 (0,813) ở ngưỡng confidence 0,25.
- **Theo từng lớp.** So với baseline, truck cải thiện nhiều nhất (AP50 0,330 lên 0,627), car tăng từ 0,855 lên 0,927, còn pedestrian giảm từ 0,794 xuống 0,744. Các ảnh Vòng 2 bổ sung ví dụ xe tải thùng và xe công trường từng bị model bỏ sót, nên dữ liệu bổ sung có thể góp phần cải thiện truck. Với pedestrian, Vòng 2 ghép được 5/12 box Test ở ngưỡng đánh giá, so với 7/12 của baseline. Người nhỏ, bị che hoặc nằm trong bóng cây là những trường hợp cần xem lại.
- **Bỏ sót (FN).** Ở `d19_115.jpg`, CSV Vòng 2 không có dự đoán pedestrian ghép được với box Test `[271, 143, 279, 160]` tại confidence từ 0,25 và IoU từ 0,50. Box chỉ cao 17 px và nằm trong vùng bóng râm cạnh xe phía trước. Kích thước nhỏ và tương phản thấp là hai khả năng giải thích.
- **Nhận nhầm (FP).** Ở `d19_070.jpg`, model dự đoán `car` với confidence 0,670 cho xe chuyên dụng bên phải, trong khi nhãn Test là `truck`. IoU với box nhãn khoảng 0,966, nên đây là lỗi lớp. Phần cabin giống pickup, còn thùng chuyên dụng nằm sát mép ảnh và bị cắt một phần.

- **So sánh ảnh được chọn.** Vòng 0 có trung bình 2,40 box mỗi ảnh. Hai lô do model chọn có 5,00 và 3,47 box mỗi ảnh sau duyệt. Các lô sau chứa nhiều xe chồng lấp, vật ở sát mép ảnh, xe công trường và rơ-moóc. Kết quả cho thấy model chọn các cảnh khó hơn trong các lô này, theo số lượng box và các ví dụ đã soát.

## 5. Giới hạn

- **Bộ Test nhỏ và mất cân bằng.** 30 ảnh đến từ ba đoạn ghi, nên nhiều khung có chung bối cảnh. Truck và pedestrian chỉ có 12 box mỗi lớp. Một vài box bỏ sót hoặc nhầm lớp có thể làm AP50 dao động mạnh. Kết quả chỉ phản ánh bộ Test này và cấu hình đã chạy.
- **Điểm dừng.** Dừng sau Vòng 2 với 50 ảnh train để hoàn thành hai vòng active learning theo yêu cầu. Giữ danh sách và nhãn gợi ý cho 15 ảnh Vòng 3. Nếu có thêm hai giờ, ưu tiên kiểm các truck và pedestrian nhỏ hoặc bị che, xem lại FP trên rơ-moóc và biển công trường, sau đó đo thêm một vòng trên cùng bộ Test.
