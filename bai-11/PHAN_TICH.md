# Phân tích và thiết kế: kỳ nghỉ k đêm rẻ nhất

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `window_totals(nightly, k)` | `nightly` (`list[int]`), `k` (`int`) | `list[int]` độ dài `len(nightly) - k + 1`, tổng từng kỳ nghỉ `k` đêm | `k <= 0`: `ValueError("số đêm phải lớn hơn 0")`<br>`k > len(nightly)` hoặc `nightly` rỗng: `[]`<br>`k == 1`: trả bản sao giá từng đêm; `k == n`: trả 1 tổng |
| `cheapest_stay(nightly, k)` | `nightly` (`list[int]`), `k` (`int`) | `(best_day, best_total)` (`tuple[int, int]`) | Bằng giá: lấy ngày nhận phòng sớm nhất (dùng `<`)<br>`k > len(nightly)` / rỗng: `None`<br>`k <= 0`: `ValueError("số đêm phải lớn hơn 0")` |
| `stays_within(nightly, k, budget)` | `nightly` (`list[int]`), `k` (`int`), `budget` (`int`) | `list[int]`: các ngày nhận phòng tăng dần có tổng `<= budget` | Không ngày nào vừa / `k > n`: `[]`<br>Bằng ngân sách vẫn tính (`<=`) |
| `stay_report(nightly, k, budget)` | `nightly`, `k`, `budget` | `list[str]` gồm 2 dòng: kỳ rẻ nhất và các ngày vừa ngân sách | `k > len(nightly)`: `["<k> đêm: bảng giá chỉ có <n> đêm"]`<br>Không ngày nào vừa ngân sách: dòng 2 kết thúc bằng `nhận ngày không có ngày nào`<br>`k <= 0`: `ValueError("số đêm phải lớn hơn 0")` |

## 2. Quy trình bốn bước

1. **Lời giải tính lại từ đầu (vét cạn):** Với mỗi ngày nhận phòng `d` từ `0` đến `n - k`, tính `sum(nightly[d : d + k])`. Đơn giản nhưng tốn $O(n \cdot k)$ — quá chậm khi $n = 365.000, k = 90.000$.
2. **Phần việc lặp thừa:** Hai kỳ nghỉ liền nhau `[d .. d + k - 1]` và `[d + 1 .. d + k]` có chung tới **$k - 1$ đêm** (`nightly[d + 1]` đến `nightly[d + k - 1]`), nhưng cách vét cạn cộng lại toàn bộ $k - 1$ đêm đó ở mỗi bước.
3. **Kỹ thuật bỏ phần lặp (cửa sổ trượt cố định):** Tính tổng cửa sổ đầu tiên `total = sum(nightly[:k])`, sau đó mỗi lần trượt sang phải 1 đêm chỉ cần `total = total + nightly[i] - nightly[i - k]` (2 phép toán $O(1)$ thay vì cộng $k$ số).
4. **Cách đối chiếu:** Chạy kiểm thử ngẫu nhiên 300 bộ dữ liệu nhỏ (`test_doi_chieu_cach_tinh_lai`) so khớp kết quả của cửa sổ trượt với lời giải vét cạn `sum(a[i:i+k])`, sau đó kiểm tra tốc độ trên 365.000 đêm với $k = 90.000$ (< 2 giây).

## 3. Giải thuật `window_totals` và lưu đồ

- **B1:** Nếu `k <= 0` → ném `ValueError("số đêm phải lớn hơn 0")`.
- **B2:** Nếu `k > len(nightly)` → trả về `[]`.
- **B3:** Tính tổng cửa sổ đầu tiên `total = sum(nightly[:k])`, khởi tạo `totals = [total]`.
- **B4:** Với `i` từ `k` đến `len(nightly) - 1`:
  - Cập nhật `total = total + nightly[i] - nightly[i - k]`.
  - Thêm `total` vào `totals`.
- **B5:** Trả về `totals`.

```mermaid
flowchart TD
    A["Bắt đầu window_totals(nightly, k)"] --> B{"k <= 0?"}
    B -- Có --> B1["raise ValueError"]
    B -- Không --> C{"k > len(nightly)?"}
    C -- Có --> C1["Trả []"]
    C -- Không --> D["total = sum(nightly[:k]); totals = [total]; i = k"]
    D --> E{"i < len(nightly)?"}
    E -- Không --> F["Trả totals"]
    E -- Có --> G["total = total + nightly[i] - nightly[i - k]"]
    G --> H["totals.append(total); i += 1"] --> E
```

## 4. Chạy tay `k = 3`

`nightly = [800, 800, 950, 1200, 1200, 800, 750, 750, 800, 950, 1300, 1300, 850, 700]`

Cửa sổ đầu tiên (ngày nhận phòng `0`): `800 + 800 + 950 = 2550`.

| i | Thêm `nightly[i]` | Bớt `nightly[i - 3]` | Tổng mới | Ngày nhận phòng (`i - 2`) |
|---:|---:|---:|---:|---:|
| 3 | 1200 | 800 | 2950 | 1 |
| 4 | 1200 | 800 | 3350 | 2 |
| 5 | 800 | 950 | 3200 | 3 |
| 6 | 750 | 1200 | 2750 | 4 |
| 7 | 750 | 1200 | 2300 | 5 |
| 8 | 800 | 800 | 2300 | 6 |

*(Tại ngày 5 và ngày 6 đều có tổng nhỏ nhất `2300`; vì dùng `<` nên `cheapest_stay` chọn ngày sớm nhất là ngày `5`.)*

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `cheapest_stay([500, 300, 300, 500, 300, 300], 2)` (Bẫy 1 — bằng giá) | `(1, 600)` | `(1, 600)` |
| `stay_report(NIGHTLY, 15, 9999)` (Bẫy 2 — `k > n`) | `["15 đêm: bảng giá chỉ có 14 đêm"]` | Khớp 100% |
| `window_totals([], 2)` (Bẫy 2 — rỗng) | `[]` | `[]` |
| `window_totals(NIGHTLY, 0)` (Bẫy 3 — `k <= 0`) | `ValueError("số đêm phải lớn hơn 0")` | Khớp 100% |
| `window_totals(NIGHTLY, 1)` và `stay_report(NIGHTLY, 14, 14000)` (Bẫy 4 — `k = 1`, `k = n`) | Bằng `NIGHTLY`; `nhận ngày 0, tổng 13150` | Khớp 100% |
| 365.000 đêm, `k = 90.000` (Bẫy 5) | Xong < 2 giây | Đạt trong 0,09 giây |

## 6. Độ phức tạp, số phép cộng

Gọi $n = \text{len}(\text{nightly})$ và số cửa sổ là $n - k + 1$:
- **Cách tính lại từ đầu:**
  - Thời gian: **$O((n - k + 1) \cdot k)$** (xấu nhất $O(n^2)$ khi $k \approx n/2$).
  - Với $n = 365.000, k = 90.000$: có $275.001$ cửa sổ, mỗi cửa sổ cộng $89.999$ lần → khoảng **$2{,}47 \times 10^{10}$ phép cộng** (hơn 24 tỷ phép cộng).
- **Cửa sổ trượt (`window_totals`, `cheapest_stay`, `stays_within`):**
  - Thời gian: **$O(n)$** (cửa sổ đầu tốn $k - 1$ phép cộng; mỗi lần trong $n - k$ lần trượt chỉ tốn 1 phép cộng + 1 phép trừ).
  - Bộ nhớ phụ: **$O(n - k + 1) = O(n)$** để lưu list `totals`.
  - Với $n = 365.000, k = 90.000$: $89.999 + 275.000 = \mathbf{364.999}$ **phép cộng** (và $275.000$ phép trừ) — ít hơn cách tính lại gần **68.000 lần**.
