# Phân tích và thiết kế: kỳ nghỉ k đêm rẻ nhất

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| window_totals | nightly (list[int]), k (int) | list[int] dài n - k + 1 | k <= 0: ValueError; k > n hoặc rỗng: []; k = 1: nightly; k = n: [tổng mảng] |
| cheapest_stay | nightly (list[int]), k (int) | tuple (ngày, tổng) rẻ nhất | k <= 0: ValueError; k > n hoặc rỗng: None; bằng giá: ngày sớm nhất |
| stays_within | nightly (list[int]), k (int), budget (int) | list[int] ngày có tổng <= budget | k <= 0: ValueError; thiếu đêm hoặc không ngày vừa: [] |
| stay_report | nightly (list[int]), k (int), budget (int) | list[str] 2 dòng báo cáo | k <= 0: ValueError; thiếu đêm: 1 dòng báo thiếu; không ngày vừa: "nhận ngày không có ngày nào" |

## 2. Quy trình bốn bước

- Tính lại từ đầu: lặp d từ 0 đến n - k, gọi sum(nightly[d : d + k]).
- Phần lặp thừa: hai kỳ liên tiếp dùng chung k - 1 đêm giữa.
- Bỏ phần lặp: dùng cửa sổ trượt, mỗi bước cộng nightly[i] và trừ nightly[i - k].
- Đối chiếu: so sánh với cách sum() trên 300 test ngẫu nhiên trong pytest.

## 3. Giải thuật window_totals và lưu đồ

- B1: k <= 0 thì báo ValueError("số đêm phải lớn hơn 0").
- B2: k > n thì trả [].
- B3: current_total = sum(nightly[:k]), totals = [current_total].
- B4: Lặp i từ k đến n - 1: current_total += nightly[i] - nightly[i - k], thêm vào totals.
- B5: Trả totals.

## 4. Chạy tay k = 3

Tổng đầu (ngày 0): 800 + 800 + 950 = 2550.

| i | Thêm nightly[i] | Bớt nightly[i - 3] | Tổng mới | Ngày nhận phòng |
|---|---|---|---|---|
| 3 | 1200 | 800 | 2950 | 1 |
| 4 | 1200 | 800 | 3350 | 2 |
| 5 | 800 | 950 | 3200 | 3 |
| 6 | 750 | 1200 | 2750 | 4 |
| 7 | 750 | 1200 | 2300 | 5 |
| 8 | 800 | 800 | 2300 | 6 |

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| cheapest_stay([500, 300, 300, 500, 300, 300], 2) | (1, 600) | (1, 600) |
| stay_report(NIGHTLY, 15, 9999) | ["15 đêm: bảng giá chỉ có 14 đêm"] | ["15 đêm: bảng giá chỉ có 14 đêm"] |
| window_totals([], 2) | [] | [] |
| window_totals(NIGHTLY, 0) | ValueError("số đêm phải lớn hơn 0") | ValueError("số đêm phải lớn hơn 0") |
| window_totals(NIGHTLY, 1) | NIGHTLY | NIGHTLY |
| stay_report(NIGHTLY, 14, 14000) | ["14 đêm rẻ nhất: nhận ngày 0, tổng 13150", "Vừa ngân sách 14000: nhận ngày 0"] | ["14 đêm rẻ nhất: nhận ngày 0, tổng 13150", "Vừa ngân sách 14000: nhận ngày 0"] |
| cheapest_stay(365.000 đêm, 90.000) | Xong trong 2 giây | Đạt (0.10s) |

## 6. Độ phức tạp, số phép cộng

- Tính lại: O(n × k), khoảng 24,75 tỷ phép cộng (275.001 × 89.999).
- Cửa sổ trượt: O(n), gồm 364.999 phép cộng và 275.000 phép trừ.
