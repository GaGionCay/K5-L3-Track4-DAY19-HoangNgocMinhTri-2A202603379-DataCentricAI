# ⭐ Bonus — "Đêm giả" có thay được đêm thật không?

## 1. Thiết lập

Ba mô hình A, B, C chạy cùng giao thức đã khoá ở Phần 6, có `giao_thuc_sha bd36ea2b…`, khoá lúc 2026-12-03T09:41:31Z. Cả ba dùng yolo26n, 15 epoch, `imgsz=640`, seed 0, CUDA, conf 0.25 và IoU ghép 0.5. Cả ba cũng dùng chung val (154 khung) và chung bộ test niêm phong `TEST_SHA f3abfce923b16c6c…` (234 khung, 24 phiên). Lát tối `do_sang < 70` gồm 42 khung, 847 người, 10 phiên.

| Mô hình | Dữ liệu train | Khung train | Suất gán nhãn |
|---|---|---:|---:|
| M0 | Bản thô: chia theo khung, nhãn thô, còn rò rỉ | 656 | 0 |
| A | D19-v1: chia theo phiên, đã bỏ trùng, đã xử lý L03, L05, L07 | 572 | 33 (sửa lô) |
| B | D19-v2 = A + 27 khung pool **đêm thật** mới gán nhãn | 599 | +27 (tổng 60/60) |
| C | A + 27 khung `lam_toi` (**đêm giả**, nguồn `aug`, có khung cha) | 599 | **+0** |

Dữ liệu của C:
- 27 khung cha được rút ngẫu nhiên (seed 0) từ train v1. Chúng thuộc 21 phiên, tất cả đều là phiên ban ngày.
- Mỗi khung được làm tối bằng `lam_toi`. Độ sáng trung bình giảm từ 120.5 xuống 33.4. Để so sánh, lát tối của test có độ sáng 48.3, còn 27 khung pool có 66.5.
- Nhãn giữ nguyên từ khung cha: 423 người, so với 713 người trong 27 khung pool của B.
- C không tốn suất nào: `DA_GUI` vẫn là 60/60.

## 2. Kết quả trên test niêm phong

| Mô hình | mAP50 toàn test | mAP50 sáng | mAP50 tối | Recall tối (mọi lớp) | **Recall người tối** | Recall người sáng | FP người/khung tối |
|---|---:|---:|---:|---:|---:|---:|---:|
| M0 | 0.297 | 0.298 | 0.294 | 0.323 | 0.256 | 0.176 | 7.40 |
| A | 0.298 | 0.298 | 0.298 | 0.350 | 0.311 | 0.171 | 8.76 |
| B | **0.302** | **0.301** | **0.312** | **0.357** | **0.321** | **0.184** | 9.95 |
| C | 0.297 | 0.297 | 0.297 | 0.327 | 0.274 | 0.176 | 8.62 |

Khoảng tin cậy 95 % của recall người trên lát tối, bootstrap theo phiên (2000 lần, seed 0):
- A: 0.17–0.44
- B: 0.17–0.43
- C: 0.15–0.40

Ba khoảng này chồng nhau gần hết, vì lát tối chỉ có 10 phiên.

Vì cả ba mô hình được chấm trên cùng 10 phiên tối, phép so **ghép cặp theo phiên** chặt hơn nhiều. Phép này do tôi tính thêm, không có sẵn trong notebook:

| So sánh | Chênh recall người tối | KTC 95 % ghép cặp | P(chênh > 0) |
|---|---:|---:|---:|
| C − A | −0.037 | −0.051 … −0.011 | 0.00 |
| B − C | +0.047 | +0.008 … +0.080 | 0.99 |
| B − A | +0.011 | −0.024 … +0.036 | 0.68 |

Recall người tối theo từng phiên:

| Phiên | Số người | A | B | C |
|---|---:|---:|---:|---:|
| P0117 | 257 | 0.339 | 0.393 | 0.284 |
| P0039 | 122 | 0.680 | 0.631 | 0.615 |
| P0106 | 117 | 0.325 | 0.316 | 0.265 |
| P0115 | 110 | 0.200 | 0.218 | 0.200 |
| P9948 | 83 | 0.072 | 0.072 | 0.072 |
| P9953 | 41 | 0.024 | 0.073 | 0.000 |
| P0113 | 41 | 0.073 | 0.024 | 0.049 |
| P9970 | 37 | 0.432 | 0.459 | 0.432 |
| P0166 | 27 | 0.259 | 0.222 | 0.259 |
| P9955 | 12 | 0.000 | 0.000 | 0.000 |

So từng phiên:
- C **không cao hơn A ở phiên nào**.
- C thấp hơn A ở 5 trên 10 phiên: P0117, P0039, P0106, P0113 và P9953. Năm phiên còn lại hoà.
- C thấp hơn hoặc bằng B ở 8 trên 10 phiên. Hai phiên nhỏ C cao hơn B là P0113 (0.049 so với 0.024) và P0166 (0.259 so với 0.222), cộng lại chỉ có 68 người.

## 3. Đối chiếu với các ngưỡng đã khoá

Ngưỡng của Phần 6 vốn dành cho B so với A. Ở đây tôi áp cùng ngưỡng đó cho C so với A, chỉ để tham khảo:

| Tiêu chí | Ngưỡng | C so với A | Kết quả |
|---|---|---:|---|
| Recall người tối tăng | ≥ +0.03 | −0.037 | ❌ (giảm) |
| mAP50 toàn test giảm | ≤ 0.01 | 0.001 | ✅ |
| Recall người sáng giảm | ≤ 0.02 | −0.005 (C cao hơn A) | ✅ |

Tóm lại, C **không làm hại** toàn tập: mAP50 0.297 so với 0.298, và lát sáng gần như không đổi. Nhưng C **cũng không giúp** lát tối. Recall người tối của C thấp hơn A 0.037, và khoảng ghép cặp nằm hẳn dưới 0. Khi so với B, B hơn C 0.047 recall người tối, khoảng ghép cặp +0.008…+0.080 nằm trên 0. Đây là khác biệt rõ nhất trong cả bài, rõ hơn chênh lệch B − A.

## 4. Vì sao đêm giả không thay được đêm thật (trong lần chạy này)

1. **`lam_toi` chỉ đổi độ sáng, không tạo ra hiện tượng của đêm thật.** Ảnh đêm thật có:
   - nhiễu cảm biến ở ISO cao,
   - nhoè chuyển động do phơi sáng lâu,
   - đèn đường và đèn xe gây loá, quầng sáng,
   - vùng cháy sáng cạnh vùng đen kịt,
   - cân bằng trắng lệch vàng hoặc cam,
   - nén JPEG làm mất chi tiết ở vùng tối.

   Ảnh ban ngày bị làm tối vẫn giữ nguyên đường biên sắc nét, bóng đổ của mặt trời và tỉ lệ tương phản ban ngày. Mô hình học được "người ban ngày bị làm tối", không phải "người ban đêm".
2. **Lệch miền về độ sáng.** Đêm giả có độ sáng 33.4, **tối hơn** cả lát tối thật của test (48.3) và pool (66.5). Như vậy C tốn 27 khung train cho một miền không có trong test. Hơn nữa, vì chỉ có 27 khung, dữ liệu của C thực chất là v1 cộng 27 bản sao tối của khung đã có trong v1. Lượng nội dung mới bằng 0.
3. **Không có người ở đúng ngữ cảnh khó.** B nhận 27 khung thật, trong đó 21 khung thuộc phiên tối. Các khung này chứa 713 người do người gán nhãn xác nhận, kể cả những người M0 từng bỏ sót. Đó chính là tín hiệu L07 cho thấy mô hình thiếu. C chỉ có 423 người mà mô hình vốn đã thấy rõ dưới ánh sáng ban ngày. Augmentation không thể tạo ra nhãn cho trường hợp khó mà dữ liệu gốc không có.
4. **Có thể còn gây nhiễu nhẹ.** C kém A ở các phiên tối đông người như P0117 (−0.055) và P0106 (−0.060). Một giả thuyết: những người trong ảnh làm tối nhân tạo có độ tương phản và kích thước khác người ban đêm thật, nên ngưỡng tin cậy của mô hình bị kéo lệch. Kết quả trên chỉ cho biết C không giúp được lát tối. Nó chưa chứng minh được cơ chế này.

## 5. Bài học thực tế

- **Chi phí:** C miễn phí (0 suất) nhưng không mang lại gì trên lát tối. 27 suất của B mới là thứ duy nhất tạo ra cải thiện, dù chưa đạt ngưỡng +0.03. Trong bài này, **một suất gán nhãn đêm thật đáng giá hơn một khung đêm giả miễn phí**.
- **Augmentation nên đi kèm, không thay thế.** Nếu muốn dùng đêm giả, nên mô phỏng gần đêm thật hơn: thêm nhiễu Gauss hoặc Poisson, gamma ngẫu nhiên, đổi màu ấm, làm mờ chuyển động và nén JPEG mạnh. Độ sáng nên khớp phân bố của lát tối test (khoảng 40–70) thay vì 33. Quan trọng nhất là trộn đêm giả **cùng với** khung đêm thật, rồi đo bằng giao thức khoá trước như B.
- **Đo trước khi tin.** Nếu chỉ nhìn bảng tổng, C với mAP50 0.297 trông "bằng" A. Chỉ khi tách lát tối, ghép cặp theo phiên và xem từng phiên mới thấy C kém A một cách nhất quán.
- **Giới hạn của kết luận:**
  - Lát tối chỉ có 10 phiên, và P0117 chiếm 30 % số người.
  - Mỗi mô hình chỉ chạy một seed.
  - Chỉ thử một kiểu `lam_toi`, với 27 khung.

  Vì vậy kết luận ở đây là "đêm giả theo cách làm này không thay được đêm thật trên test này", không phải "augmentation ban đêm vô ích". Để kết luận chắc hơn cần thêm phiên đêm độc lập (khoảng 20–30) và vài seed.
