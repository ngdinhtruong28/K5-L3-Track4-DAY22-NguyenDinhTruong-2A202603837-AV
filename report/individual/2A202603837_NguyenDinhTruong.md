# Báo cáo Day 22 · Nhánh AV · Nguyen Dinh Truong · 2A202603837

Môi trường: Python 3.13.3, numpy 2.4.6, Intel Core i7-8750H CPU @ 2.20 GHz. Đã chạy `python src/av/run_all.py all`, `python src/av/run_all.py select` và `python src/av/verify.py --rerun`. Số liệu tổng hợp dùng seed 0–4; cấu hình được chọn chỉ dùng seed 0–2 và được báo cáo riêng trên seed 3–4.

## 1. Giai đoạn gây nhiều lỗi nhất

Số lỗi cộng trên seed 0–4, từ `results.json["failures"]`:

| Mức | FN ground | FN cluster | FN size_filter | FN box_or_merge | FP near_object | FP clutter |
|---|---:|---:|---:|---:|---:|---:|
| easy | 0 | 2 | 0 | 40 | 105 | 2710 |
| hard | 0 | 4 | 20 | 125 | 215 | 4351 |

`box_or_merge` là nguồn FN lớn nhất ở cả hai mức; hard còn có 20 FN do size filter. Precision thấp dù recall khá cao vì có rất nhiều hộp dự đoán trên vật không có nhãn: FP clutter chiếm 2710/2815 FP ở easy và 4351/4566 ở hard. Pipeline giữ được nhiều vật có nhãn nhưng cũng tạo ra nhiều detections trên cột, tường và các cấu trúc không được gán nhãn.

## 2. Ngưỡng mặt đường và khoảng cách gom cụm

Ví dụ so sánh trung bình 5 seed trên easy, cùng grid, ground threshold 0.15 m:

| Cell size (m) | Precision | Recall | mean IoU | ms/frame |
|---:|---:|---:|---:|---:|
| 0.2 | 0.0462 | 0.8748 | 0.4130 | 714.95 |
| 0.3 | 0.0691 | 0.8303 | 0.6281 | 541.34 |
| 0.5 | 0.0850 | 0.7604 | 0.8253 | 406.96 |

Ở cùng easy/grid với cell size 0.3 m, đổi ground threshold 0.08 → 0.15 → 0.30 m cho recall lần lượt **0.8303, 0.8303, 0.8303** và mean IoU **0.6284, 0.6281, 0.6270**. Trong thử nghiệm này, khoảng cách gom cụm ảnh hưởng mạnh hơn ngưỡng mặt đường.

Cell nhỏ có xu hướng tách một vật thành nhiều cụm: recall tăng nhưng hộp kém khớp và precision giảm. Cell lớn gom các điểm ổn định hơn, tăng IoU và tốc độ trong các cấu hình này, nhưng có nguy cơ gộp các vật gần nhau và làm recall giảm. Các xu hướng này phụ thuộc mật độ điểm và scene; không nên xem cell size lớn luôn tốt hơn.

## 3. Grid và DBSCAN

Trung bình 5 seed, ground threshold 0.15 m, grid cell 0.3 m và DBSCAN eps 0.5 m:

| Mức | Thuật toán | Khoảng cách (m) | P | R | mean IoU | ms/frame |
|---|---|---:|---:|---:|---:|---:|
| easy | grid | 0.3 | 0.0691 | 0.8303 | 0.6281 | 541.34 |
| easy | DBSCAN | 0.5 | 0.0751 | 0.8229 | 0.6737 | 693.36 |
| hard | grid | 0.3 | 0.0732 | 0.7081 | 0.4853 | 672.02 |
| hard | DBSCAN | 0.5 | 0.0754 | 0.6986 | 0.5249 | 733.61 |

Ở các cấu hình gần mặc định này, DBSCAN có mean IoU và precision nhỉnh hơn một chút, nhưng chậm hơn và recall thấp hơn grid. Đây không phải so sánh tuyệt đối giữa thuật toán: grid cell và DBSCAN eps là tham số khác nhau, và sweep có thể cho kết quả khác khi được chọn/tinh chỉnh riêng.

## 4. L-shape và hộp thẳng trục (AABB)

Mean IoU trên các kết quả tổng hợp trong `results.json["boxes"]`:

| Mức | mean IoU L-shape | mean IoU AABB |
|---|---:|---:|
| easy | 0.629511 | 0.607528 |
| hard | 0.483848 | 0.483875 |

L-shape cải thiện IoU nhẹ ở easy, nhưng gần như không khác AABB ở hard. L-shape không giúp nhiều khi điểm thưa/nhiễu, chỉ thấy một phần mặt xe, hoặc hướng cạnh nhìn thấy không đủ để xác định yaw ổn định; khi đó việc tìm thêm hướng không bù được chất lượng đầu vào.

## 5. Lỗi cảm biến

Recall theo điều kiện lỗi, trên dữ liệu tổng hợp:

| Điều kiện | Mức lỗi | Recall | Giảm so với sạch |
|---|---:|---:|---:|
| Không lỗi | — | 0.8333 | 0.0000 |
| Nhiễu tọa độ | 5 cm | 0.8214 | 0.0119 |
| Nhiễu tọa độ | 10 cm | 0.7976 | 0.0357 |
| Nhiễu tọa độ | 20 cm | 0.6230 | 0.2103 |
| Rơi điểm | 25% | 0.8294 | 0.0040 |
| Rơi điểm | 50% | 0.7381 | 0.0952 |
| Rơi điểm | 75% | 0.4246 | 0.4087 |
| Mất cung | 90° | 0.6071 | 0.2262 |

Rơi 75% điểm làm recall giảm mạnh nhất: từ 0.8333 xuống 0.4246, giảm **0.4087**. Cụm còn lại thường không đủ điểm hoặc hình dạng bị thiếu để tạo hộp đạt tiêu chí. Nhiễu 20 cm và mất cung 90° cũng gây suy giảm lớn (lần lượt 0.2103 và 0.2262).

### Q5b — Bonus C: reliability flag

Ngưỡng được chọn chỉ trên dev seeds 0–2. Runner chọn `k = 0.6`, tối đa hóa điểm `hit_rate(severe) - 2 × false_alarm_rate(mild)`. Ngưỡng DEGRADED là 0.9 lần phân vị 2 của tín hiệu clean; ngưỡng UNRELIABLE là nhỏ hơn giữa `k × median(clean)` và ngưỡng DEGRADED:

| Tín hiệu | DEGRADED | UNRELIABLE |
|---|---:|---:|
| point_retention | 0.751466 | 0.600000 |
| ground_inlier_ratio | 0.282477 | 0.231091 |
| fusion_match_rate | 0.558000 | 0.558000 |

Tỉ lệ gắn cờ trên held-out seeds 3–4 (12 khung cho mỗi điều kiện; gắn cờ = DEGRADED hoặc UNRELIABLE):

| Điều kiện held-out | Tỉ lệ gắn cờ | Tỉ lệ UNRELIABLE |
|---|---:|---:|
| Sạch easy | 16.67% | 16.67% |
| Nhiễu 5 cm | 16.67% | 16.67% |
| Nhiễu 10 cm | 41.67% | 16.67% |
| Nhiễu 20 cm | 100% | 100% |
| Rơi điểm 25% | 50.00% | 16.67% |
| Rơi điểm 50% | 100% | 100% |
| Rơi điểm 75% | 100% | 100% |
| Mất cung 90° | 58.33% | 33.33% |
| Extrinsic 0.1 m / 2° | 58.33% | 58.33% |
| Extrinsic 0.2 m / 5° | 91.67% | 91.67% |

Tỉ lệ báo động giả trên dữ liệu clean held-out là **16.67% ở easy** và **25.00% ở hard** (hard là scene sạch khác mật độ). Như vậy ngưỡng phát hiện tốt các lỗi nặng nhưng vẫn báo nhầm một số khung sạch; đây là heuristic theo dữ liệu mô phỏng, không phải bảo đảm an toàn. Số liệu được ghi trong `results.json["reliability"]` và `results/reliability.csv`.

## 6. Đề xuất cấu hình và rủi ro còn lại

- **Tiêu chí chọn:** tối đa hóa F1 tính từ precision và recall trung bình trên seed 0–2; không dùng seed 3–4 để chọn.
- **Cấu hình easy:** DBSCAN eps = 0.8 m, ground threshold = 0.15 m. Trên dev: P = 0.0830, R = 0.7745, F1 = 0.1499, mean IoU = 0.8241.
- **Cấu hình hard:** grid cell = 0.5 m, ground threshold = 0.30 m. Trên dev: P = 0.0833, R = 0.6202, F1 = 0.1469, mean IoU = 0.6968.
- **Held-out seed 3–4, easy:** P = 0.0941, R = 0.8154, F1 = 0.1687, mean IoU = 0.8220.
- **Held-out seed 3–4, hard:** P = 0.0713, R = 0.5000, F1 = 0.1247, mean IoU = 0.6813.
- **Rủi ro khi đưa lên xe thật:** dữ liệu tổng hợp không thể đại diện đầy đủ mật độ điểm, vật thể động, che khuất, mưa/bụi, rung và sai số hiệu chuẩn thật; ngoài ra FP clutter hiện cao. Cần đo trên dữ liệu thực có nhãn, kiểm tra theo điều kiện vận hành và đánh giá độ trễ trên phần cứng mục tiêu trước khi cân nhắc triển khai.

## 7. Lệch ngoại tham số camera

- Kết quả tính tay (m): 30 × tan(2°) = 1.047 m.
- Số đo thực nghiệm: easy, dịch 0.1 m và yaw 2°: lệch pixel trung vị **39.865 px**, IoU 2D **0.4392**, recall hợp nhất trong FOV **0.5285**, precision **0.7831**; easy, dịch 0.2 m và yaw 5°: lệch pixel trung vị **97.085 px**, IoU 2D **0.1650**, recall hợp nhất trong FOV **0.2683**, precision **0.4177**.

  - Dịch 0.1 m, yaw 2°: lệch pixel trung vị **39.865 px**, IoU 2D **0.4392**, recall hợp nhất trong FOV **0.5285**, precision **0.7831**.
  - Dịch 0.2 m, yaw 5°: lệch pixel trung vị **97.085 px**, IoU 2D **0.1650**, recall hợp nhất trong FOV **0.2683**, precision **0.4177**.

Yaw tạo sai lệch ngang tăng theo khoảng cách; ngay 2° đã tương đương khoảng 1.05 m ở 30 m. Sai số tịnh tiến 0.1–0.2 m không tăng theo khoảng cách theo cùng cách đó. Trong thí nghiệm, mức quay lớn hơn đi kèm pixel lệch lớn hơn nhiều và IoU giảm mạnh; hai cấu hình cùng thay đổi cả tịnh tiến lẫn yaw nên không thể quy toàn bộ chênh lệch cho riêng một tham số. Các hàng thử chỉ tịnh tiến và chỉ quay trong `extrinsic.csv` cũng cho thấy quay gây lệch pixel lớn rõ rệt hơn.

## 8. Hợp nhất camera và LiDAR

Precision/recall trước và sau hợp nhất, giới hạn trong FOV camera:

| Mức | Precision trước → sau | Recall trước → sau |
|---|---:|---:|
| easy | 0.0872 → 0.9231 | 0.8455 → 0.7805 |
| hard | 0.0963 → 0.9167 | 0.7431 → 0.6087 |

Camera trong bài là camera **mô phỏng từ nhãn ground truth**, có miss rate 10% và nhiễu pixel Gaussian 4 px; nó không phải kết quả của một detector camera thật. Vì vậy mức tăng precision là lạc quan và không chứng minh hệ thống fusion thực tế sẽ đạt tương tự. Bộ lọc loại nhiều false positive nhưng cũng làm recall giảm vì có nhãn không được camera mô phỏng giữ lại hoặc hộp không đủ IoU.

Độ trễ wall-clock trên máy đo, p50 / p95:

| Mức | Grid (ms) | DBSCAN (ms) |
|---|---:|---:|
| easy | 682.36 / 1026.71 | 378.01 / 421.49 |
| hard | 1131.34 / 1416.32 | 526.50 / 626.69 |

Đây là số đo trên CPU i7-8750H của môi trường hiện tại; không đại diện trực tiếp cho latency trên máy tính của xe.

## Bonus (nếu làm)

Đã làm **Bonus C — reliability flag**. Cờ dùng ba tín hiệu giữ điểm LiDAR, tỉ lệ inlier mặt đường và tỉ lệ khớp fusion camera; ngưỡng được chọn trên seed 0–2 và đánh giá trên seed 3–4. Kết quả Q5b ở trên; xem thêm `src/av/results.json["reliability"]` và `src/av/results/reliability.csv`.

## Ghi nhận hỗ trợ

Đã dùng GitHub Copilot trong VS Code để hỗ trợ triển khai TODO 1–8, rà soát kết quả thí nghiệm và soạn thảo báo cáo. Các số liệu trong báo cáo được đối chiếu với `src/av/results.json`, các CSV trong `src/av/results/`, và lệnh `python src/av/verify.py --rerun`. Người nộp cần tự đọc, hiểu và có thể giải thích các thay đổi mã theo quy định của lab.
