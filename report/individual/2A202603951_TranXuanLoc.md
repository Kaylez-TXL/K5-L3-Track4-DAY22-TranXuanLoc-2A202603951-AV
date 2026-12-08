# Báo cáo Day 22 · Nhánh AV · Trần Xuân Lộc · 2A202603951

Môi trường chạy trên Windows, CPU AMD Ryzen 7 8745H, Python 3.13.17, NumPy 2.5.5 và SciPy 1.18.1. Các lệnh thí nghiệm đã chạy trong `src/av/` gồm `python run_all.py all`, `python run_all.py select` và `python run_all.py reliability`.

## 1. Giai đoạn gây nhiều lỗi nhất

Tổng lỗi của pipeline mặc định trên seed 0–4, lấy từ `results.json["failures"]`.

| Mức | FN ground | FN cluster | FN size_filter | FN box_or_merge | FP near_object | FP clutter |
|---|---:|---:|---:|---:|---:|---:|
| easy | 0 | 2 | 0 | 40 | 105 | 2710 |
| hard | 0 | 4 | 20 | 125 | 215 | 4351 |

`box_or_merge` chiếm 40/42 FN ở easy và 125/149 FN ở hard. Vật thể thường còn điểm sau tách mặt đường, nhưng bị gộp với cụm bên cạnh hoặc bị khớp thành hộp có tâm lệch quá ngưỡng ghép. Ở easy, pipeline tìm được 210/252 nhãn nên recall đạt 0,833333. Tuy nhiên, 2710/2815 FP thuộc loại `clutter`. Cột, tường và cây tạo cụm có kích thước qua được bộ lọc dù không có nhãn xe, kéo precision xuống 0,069421.

## 2. Ngưỡng mặt đường và khoảng cách gom cụm

Trung bình seed 0–4 cho grid ở mức easy, từ `results.json["sweep"]["mean_over_seeds"]`.

| `ground_dist` (m) | `cluster_dist` (m) | P | R | Mean IoU |
|---:|---:|---:|---:|---:|
| 0,08 | 0,30 | 0,069275 | 0,830319 | 0,628443 |
| 0,15 | 0,30 | 0,069116 | 0,830319 | 0,628134 |
| 0,30 | 0,30 | 0,069329 | 0,830319 | 0,626957 |
| 0,15 | 0,20 | 0,046224 | 0,874750 | 0,413000 |
| 0,15 | 0,50 | 0,085031 | 0,760448 | 0,825332 |

Trong phép so này, khoảng cách gom cụm ảnh hưởng mạnh hơn. Với ô grid 0,30 m, đổi ngưỡng RANSAC từ 0,08 lên 0,30 m giữ nguyên recall và mean IoU giảm khoảng 0,0015. Giữ ngưỡng RANSAC ở 0,15 m và tăng ô từ 0,20 lên 0,50 m thì recall giảm 0,114302, còn mean IoU của các cặp ghép được tăng 0,412332. Ô nhỏ dễ tách xe thành nhiều hộp con, dẫn đến hộp thừa và IoU thấp. Ô lớn giúp nối các mảnh của cùng một xe nhưng cũng dễ gộp xe với vật thể bên cạnh, làm mất cặp ghép khi tâm hộp lệch.

## 3. Grid và DBSCAN

So hai dòng easy với `ground_dist` 0,15 m và `cluster_dist` 0,30 m, trung bình seed 0–4 từ cùng lượt sweep. Khoảng cách này là cạnh ô của grid và bán kính lân cận của DBSCAN.

| Thuật toán | Khoảng cách (m) | P | R | Mean IoU | ms/frame |
|---|---:|---:|---:|---:|---:|
| grid | 0,30 | 0,069116 | 0,830319 | 0,628134 | 31,12 |
| dbscan | 0,30 | 0,044875 | 0,851719 | 0,415076 | 89,08 |

Ở cấu hình này DBSCAN tăng recall khoảng 2,14 điểm phần trăm, nhưng precision và mean IoU giảm. Thời gian trung bình cao gấp 2,86 lần grid. DBSCAN phải tìm lân cận từng điểm để mở rộng cụm theo mật độ, còn grid nối các ô có điểm. Với bán kính 0,30 m, các phần xe có điểm thưa dễ bị tách thành nhiều cụm.

## 4. L-shape và hộp thẳng trục (AABB)

Mean IoU trên các cặp ghép được, lấy từ `results.json["boxes"]`. Hai phương pháp dùng cùng thiết lập tách mặt đường và gom cụm.

| Mức | Mean IoU L-shape | Mean IoU AABB |
|---|---:|---:|
| easy | 0,629511 | 0,607528 |
| hard | 0,483848 | 0,483875 |

L-shape giúp ở easy vì xoay hộp theo hai cạnh quan sát được, giảm vùng thừa quanh xe quay chéo. Ở hard, chênh lệch mean IoU chỉ 0,000027 và AABB ghép được 362 hộp so với 361 của L-shape. Hai giá trị mean IoU vì vậy tổng hợp trên các tập cặp ghép có thể khác nhau. Khi cụm chỉ có một phần cạnh, bị lẫn điểm hoặc chứa nhiều vật thể, điểm closeness có thể chọn góc kém ổn định.

## 5. Lỗi cảm biến

Recall trên dữ liệu easy tổng hợp, seed 0–4, từ `results.json["faults"]`. Cột cuối là mức giảm tuyệt đối so với dữ liệu sạch, tính theo điểm phần trăm.

| Lỗi | Recall | Mức giảm |
|---|---:|---:|
| Sạch | 0,833333 | 0,00 |
| Nhiễu 0,05 m | 0,821429 | 1,19 |
| Nhiễu 0,10 m | 0,797619 | 3,57 |
| Nhiễu 0,20 m | 0,623016 | 21,03 |
| Mất ngẫu nhiên 25% điểm | 0,829365 | 0,40 |
| Mất ngẫu nhiên 50% điểm | 0,738095 | 9,52 |
| Mất ngẫu nhiên 75% điểm | 0,424603 | 40,87 |
| Mất cung 90° | 0,607143 | 22,62 |

Mất ngẫu nhiên 75% điểm gây giảm mạnh nhất. Số ghép đúng giảm từ 210 xuống 107 trên cùng 252 nhãn nhìn thấy trong dữ liệu sạch. Các vật thể thưa điểm dễ rớt dưới kích thước cụm tối thiểu hoặc chỉ tạo được hộp từ một phần vật thể, khiến tâm hộp khó thỏa ngưỡng khoảng cách khi ghép.

### Q5b · Cờ tin cậy (Bonus C)

Chọn ngưỡng trên seed 0–2. Phép quét hệ số cho ngưỡng `UNRELIABLE` chọn `k = 0,60`. Số điểm sạch danh định là 19 480, lấy từ trung vị trên các khung tuning. Ngưỡng dưới đây lấy từ `results.json["reliability"]["thresholds"]`.

| Tín hiệu | Ngưỡng DEGRADED | Ngưỡng UNRELIABLE |
|---|---:|---:|
| Tỉ lệ giữ điểm | 0,751466 | 0,600000 |
| Tỉ lệ inlier mặt đường | 0,282477 | 0,231091 |
| Tỉ lệ khớp camera | 0,558000 | 0,558000 |

Tỉ lệ trên seed 3–4 từ `results/reliability.csv`, mỗi điều kiện có 12 khung. Cột gắn cờ tính cả `DEGRADED` và `UNRELIABLE`.

| Điều kiện | Gắn cờ | UNRELIABLE |
|---|---:|---:|
| Sạch, easy | 16,67% | 16,67% |
| Nhiễu 0,05 m | 16,67% | 16,67% |
| Nhiễu 0,10 m | 41,67% | 16,67% |
| Nhiễu 0,20 m | 100,00% | 100,00% |
| Mất ngẫu nhiên 25% điểm | 50,00% | 16,67% |
| Mất ngẫu nhiên 50% điểm | 100,00% | 100,00% |
| Mất ngẫu nhiên 75% điểm | 100,00% | 100,00% |
| Mất cung 90° | 58,33% | 33,33% |
| Lệch 0,10 m và 2° | 58,33% | 58,33% |
| Lệch 0,20 m và 5° | 91,67% | 91,67% |

Cờ bắt được toàn bộ các khung nhiễu 0,20 m hoặc mất ngẫu nhiên ít nhất 50% điểm trong tập thử. Với lệch ngoại tham số, tỉ lệ giữ điểm và inlier giữ nguyên, nên cờ phản ứng qua tỉ lệ khớp camera. Tỉ lệ báo động giả trên khung sạch held-out là 16,67% (2/12) ở easy và 25,00% (3/12) ở hard. Đây là điểm cần lưu ý khi áp cùng một bộ ngưỡng từ cảnh easy sang cảnh có mật độ khác.

## 6. Đề xuất cấu hình và rủi ro còn lại

Dùng F1 tính từ P và R trung bình trên seed 0–2 cho từng cấu hình. Chọn F1 cao nhất cho từng mức và ưu tiên recall khi F1 bằng nhau. P, R, F1 và mean IoU báo dưới đây lấy từ `results.json["sweep"]["dev_select"]` cho cấu hình đã chốt, trên seed giữ lại 3–4.

| Mức | Gom cụm | `cluster_dist` (m) | `ground_dist` (m) | F1 tuning | P held-out | R held-out | F1 held-out | Mean IoU held-out |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| easy | DBSCAN | 0,80 | 0,15 | 0,149878 | 0,094060 | 0,815422 | 0,168664 | 0,821965 |
| hard | grid | 0,50 | 0,30 | 0,146863 | 0,071250 | 0,500000 | 0,124726 | 0,681258 |

Một rủi ro trên xe thật là bỏ sót vật thể ở đường cong dốc hoặc trong vùng bị che khuất. Một mặt phẳng RANSAC có thể ước lượng sai độ cao cục bộ, còn cụm xe ít điểm dễ bị lọc trước khi tạo hộp. Recall held-out 0,500000 ở hard cho thấy cấu hình đã chọn còn bỏ sót nhiều nhãn ngay trong mô phỏng.

## 7. Lệch ngoại tham số camera

- Kết quả tính tay (m): 1,0476 ≈ 30 × tan(2°). Với điểm cách 30 m, sai yaw 2° tạo độ lệch ngang khoảng 1,05 m.
- Số đo thực nghiệm: easy (0,1 m, 2°) lệch trung vị 39,865 px, IoU 2D 0,439167, recall 0,528455 và precision 0,783133 sau hợp nhất trong tầm nhìn camera. Easy (0,2 m, 5°) lệch 97,085 px, IoU 2D 0,165041, recall 0,268293 và precision 0,417722. Số liệu lấy từ `results/extrinsic.csv`.

Trong cùng CSV, tịnh tiến riêng 0,10 và 0,20 m chỉ làm lệch trung vị 4,837 và 9,679 px. Hiệu ứng theo pixel của tịnh tiến ngang giảm theo độ sâu, còn yaw làm lệch hướng chiếu khoảng một góc cố định và gây dịch chuyển ngang lớn hơn ở điểm xa. Hộp chiếu lệch làm IoU giảm, khiến nhiều hộp LiDAR mất xác nhận camera.

## 8. Hợp nhất camera và LiDAR

Các dòng `scope=fov` trong `results/fusion.csv`. Delta tính theo điểm phần trăm.

| Mức | P trước | P sau | ΔP | R trước | R sau | ΔR |
|---|---:|---:|---:|---:|---:|---:|
| easy | 0,087175 | 0,923077 | +83,59 | 0,845528 | 0,780488 | −6,50 |
| hard | 0,096311 | 0,916667 | +82,04 | 0,743083 | 0,608696 | −13,44 |

Camera mô phỏng sinh hộp từ nhãn thật rồi thêm nhiễu pixel và bỏ sót một số hộp. Vì bộ sinh không thêm dương tính giả, nó xác nhận rất ít hộp LiDAR thuộc clutter. Mức tăng precision vì vậy lạc quan khi áp dụng cho camera thật. Recall giảm vì một số phát hiện đúng từ LiDAR bị bỏ khi camera bỏ sót hoặc hộp chiếu không đạt ngưỡng IoU 2D 0,30.

Độ trễ toàn pipeline trên cùng máy và cùng lượt chạy, lấy từ `results.json["latency"]`. Mỗi hàng đo 30 khung.

| Mức | Thuật toán | p50 (ms/khung) | p95 (ms/khung) |
|---|---|---:|---:|
| easy | grid | 30,56 | 38,07 |
| easy | DBSCAN | 96,23 | 127,80 |
| hard | grid | 39,04 | 44,58 |
| hard | DBSCAN | 140,43 | 163,64 |

## Bonus (nếu làm)

Chọn C. Hàm `reliability_flag` xét ba tín hiệu ở Q5b và lấy mức cảnh báo nghiêm trọng nhất. Tín hiệu dưới ngưỡng `UNRELIABLE` cho cờ `UNRELIABLE`. Tín hiệu dưới ngưỡng `DEGRADED` cho cờ `DEGRADED` nếu chưa có cảnh báo nghiêm trọng hơn. Các tín hiệu thiếu được bỏ qua. Khi mọi tín hiệu quan sát được đều đạt ngưỡng, hàm trả về `NORMAL`.

## Ghi nhận hỗ trợ

Codex hỗ trợ triển khai TODO 1–8 và Bonus C, chạy kiểm thử và thí nghiệm, rồi soạn báo cáo từ các tệp kết quả của workspace.
