# Tóm tắt: Op-Amps as Active Low-Pass and High-Pass Filters

* **Nguồn:** All About Circuits (Tác giả: Robert Keim)
* **Link video:** [YouTube - Op-Amps as Active Low-Pass and High-Pass Filters](https://youtu.be/0cpSi8C95DY)
* **Thời lượng:** `02:53`

---

## 1. Tại sao dùng Mạch lọc tích cực (Active Filters)?

* **Hạn chế của mạch lọc thụ động (Passive RLC Filters):** Các bộ lọc thụ động bậc cao truyền thống phải sử dụng cuộn cảm ($L$). Trong thiết kế mạch điện tử hiện đại, cuộn cảm có kích thước lớn, đắt tiền, nặng và có nhiều đặc tính phi lý tưởng (điện trở ký sinh, gây nhiễu điện từ EMI).
* **Ưu điểm của Op-amp Active Filter:** Kết hợp **Op-amp** với **điện trở ($R$)** và **tụ điện ($C$)** giúp tạo ra các bộ lọc hiệu suất cao (độ dốc suy giảm lớn) **mà không cần dùng đến cuộn cảm ($L$)**. Ngoài ra, Op-amp còn đóng vai trò đệm trở kháng (ngõ vào trở kháng cao, ngõ ra trở kháng thấp) và có thể khuếch đại tín hiệu nếu cần.

---

## 2. Cấu trúc Sallen–Key (Mạch lọc bậc 2 / Two-Pole)

* Mạch lọc $RC$ thụ động bậc 1 chỉ có độ dốc suy giảm là **$-20\text{ dB/decade}$**.
* Để lọc nhiễu dứt khoát hơn với độ dốc **$-40\text{ dB/decade}$** (đáp ứng bậc 2 - *second-order / two-pole*), video giới thiệu cấu trúc kinh điển **Sallen–Key** chỉ sử dụng **1 Op-amp, 2 điện trở và 2 tụ điện**.

### A. Mạch lọc thông thấp tích cực (Active Low-Pass Filter)
* **Nguyên lý:** Cho phép các tín hiệu tần số thấp ($f < f_c$) đi qua và chặn/làm suy giảm mạnh các tín hiệu tần số cao ($f > f_c$).
* **Cấu tạo mạch Sallen–Key Low-Pass:**
  * Hai điện trở $R_1, R_2$ mắc nối tiếp trên đường tín hiệu đi vào chân không đảo ($+$) của Op-amp.
  * Tụ điện $C_1$ mắc hồi tiếp từ ngõ ra `V_OUT` về điểm nối giữa $R_1$ và $R_2$.
  * Tụ điện $C_2$ nối từ chân không đảo ($+$) xuống đất (`GND`).
  * Op-amp được mắc theo kiểu **Voltage Follower** (chân đảo $-$ nối trực tiếp với ngõ ra `V_OUT`) để đạt hệ số khuếch đại đơn vị ($A_v = 1$).

### B. Mạch lọc thông cao tích cực (Active High-Pass Filter)
* **Nguyên lý:** Chặn thành phần một chiều (DC) và tín hiệu tần số thấp ($f < f_c$), chỉ cho phép tín hiệu tần số cao ($f > f_c$) đi qua.
* **Cấu tạo mạch Sallen–Key High-Pass:**
  * Được tạo ra bằng cách **hoán đổi vị trí của điện trở và tụ điện** so với mạch Low-Pass:
  * Hai tụ điện $C_1, C_2$ mắc nối tiếp trên đường tín hiệu đi vào chân không đảo ($+$).
  * Điện trở $R_1$ mắc hồi tiếp từ ngõ ra `V_OUT` về điểm nối giữa $C_1$ và $C_2$.
  * Điện trở $R_2$ nối từ chân không đảo ($+$) xuống đất (`GND`).

---

## 3. Công thức tính toán quan trọng

1. **Tần số cắt ($f_c$ - Cutoff Frequency):**
   $$f_c = \frac{1}{2\pi \sqrt{R_1 R_2 C_1 C_2}}$$
   *(Trường hợp thiết kế đối xứng với $R_1 = R_2 = R$ và $C_1 = C_2 = C$)*:
   $$f_c = \frac{1}{2\pi R C}$$

2. **Hệ số phẩm chất ($Q$ - Quality Factor):**
   Quyết định độ nhọn của đáp ứng tần số ngay tại vùng tần số cắt $f_c$ (ví dụ: chọn $Q = 0.707$ sẽ cho đáp ứng **Butterworth** phẳng tối đa ở dải thông).

---

## 4. Các mốc thời gian (Timestamps) quan trọng để chụp hình

Vì video có thời lượng ngắn (`02:53`) và trình bày theo từng slide sơ đồ rõ nét, bạn có thể tua đến các khoảng thời gian sau để chụp ảnh đưa vào báo cáo:

| Mốc thời gian | Nội dung hiển thị trên màn hình (Gợi ý chụp ảnh) |
| :--- | :--- |
| **`00:00 – 00:35`** | **Giới thiệu tổng quan:** So sánh hạn chế của bộ lọc thụ động dùng cuộn cảm ($L$) và ưu điểm của bộ lọc tích cực dùng Op-amp + $RC$. |
| **`00:35 – 01:35`** | **Sơ đồ mạch Active Low-Pass Filter (Sallen–Key) & Đồ thị Bode:** Hình vẽ chi tiết vị trí $R_1, R_2, C_1, C_2$ nối với Op-amp kèm đường đặc tuyến suy giảm $-40\text{ dB/decade}$. |
| **`01:35 – 02:30`** | **Sơ đồ mạch Active High-Pass Filter (Sallen–Key) & Đồ thị Bode:** Hình vẽ minh họa việc đảo vị trí tụ điện và điện trở để tạo thành mạch lọc thông cao kèm đường đáp ứng tần số. |
| **`02:30 – 02:53`** | **Tổng kết:** So sánh trực quan hai cấu trúc mạch Low-Pass và High-Pass. |