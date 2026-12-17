# Phân tích lỗi: bộ nhớ đệm báo giá

## 1. Chạy tay kịch bản (mã hiện tại)

| Lần hỏi | Khóa | Gọi dịch vụ? | _cache sau lần hỏi |
|---|---|---|---|
| quote(5.2, "Bike") | 5 | Có (tính 13000 + 4300 * 5.2 = 35360 -> 35400) | {5: 35400} |
| quote(5.2, "Car") | 5 | Không (khóa 5 đã tồn tại) | {5: 35400} |
| quote(5.8, "Bike") | 5 | Không (khóa 5 đã tồn tại) | {5: 35400} |
| quote(5.24, "Bike") | 5 | Không (khóa 5 đã tồn tại) | {5: 35400} |

## 2. Khóa thiếu loại xe; vì sao không dùng list

- Car 5,2 km trả giá của Bike vì khóa hiện tại chỉ là int(distance_km) (bằng 5), thiếu thông tin vehicle (loại xe). Do lần hỏi đầu tiên là quote(5.2, "Bike") đã lưu {5: 35400}, nên khi hỏi quote(5.2, "Car"), bộ nhớ đệm thấy khóa 5 đã có và trả về luôn giá 35400 của Bike.
- Không thể dùng list [quãng đường, loại xe] làm khóa của dict vì trong Python, list là kiểu dữ liệu có thể thay đổi (mutable), nên không có giá trị băm (unhashable type: 'list'), dẫn đến lỗi TypeError. Phải dùng tuple (immutable, hashable) dạng (quãng đường đã làm tròn, loại xe).

## 3. int hay round

So sánh kết quả tạo khóa giữa int(distance_km) và round(distance_km, 1):
- 5.2: int(5.2) = 5 | round(5.2, 1) = 5.2
- 5.24: int(5.24) = 5 | round(5.24, 1) = 5.2
- 5.8: int(5.8) = 5 | round(5.8, 1) = 5.8
- 5.25: int(5.25) = 5 | round(5.25, 1) = 5.2 (Python làm tròn theo quy tắc *round half to even* — làm tròn về số chẵn gần nhất).

Khóa trùng nhau trong mỗi cách:
- Với int(distance_km): cả 4 giá trị 5.2, 5.24, 5.8, 5.25 đều trùng khóa là 5.
- Với round(distance_km, 1): 5.2, 5.24, và 5.25 trùng khóa là 5.2; riêng 5.8 có khóa khác là 5.8.

## 4. Gọi dịch vụ với quãng đường nào

Nếu gọi self._service.price(distance_km, vehicle) với quãng đường gốc thay vì quãng đường đã làm tròn rounded_km, thì giá lưu trong bộ nhớ đệm sẽ phụ thuộc vào thứ tự các yêu cầu (giá của người hỏi đầu tiên tạo ra khóa đó).

Ví dụ với cùng một khóa (5.2, "Bike") (hệ số surge = 1.0):
- Thứ tự 1: Khách hỏi 5.2 km trước -> tính 13000 + 4300 * 5.2 = 35360 -> 35400. Lần sau hỏi 5.24 km sẽ lấy giá 35400.
- Thứ tự 2: Khách hỏi 5.24 km trước -> tính 13000 + 4300 * 5.24 = 35532 -> 35500. Lần sau hỏi 5.2 km sẽ lấy giá 35500.
Kết quả: cùng một khóa (5.2, "Bike") nhưng lại ra 2 mức giá khác nhau (35400 và 35500).

## 5. clear và clear()

- self._cache.clear chỉ là biểu thức tham chiếu đến tên (đối tượng hàm/phương thức) của dict, không phải lời gọi thực thi. Python coi đây là một câu lệnh hợp lệ nên không báo lỗi cú pháp hay lỗi thực thi, nhưng dữ liệu trong self._cache không bị xóa.
- Cách sửa: thêm cặp dấu ngoặc đơn để gọi phương thức: self._cache.clear().

## 6. Số lần gọi dịch vụ, thời gian tiết kiệm

Trong kịch bản kiểm tra (tổng cộng có 1005 lần gọi quote: 4 lần đầu + 1000 lần lặp + 1 lần sau reset()):
- Sau khi sửa: gọi dịch vụ 4 lần (3 lần giờ thường cho các khóa (5.2, "Bike"), (5.2, "Car"), (5.8, "Bike"); cộng thêm 1 lần sau khi reset() ở giờ cao điểm cho (5.2, "Car")).
- Nếu không có bộ nhớ đệm: phải gọi dịch vụ 1005 lần.
- Số lần gọi tiết kiệm được: 1005 - 4 = 1001 lần.
- Thời gian tiết kiệm được (nếu mỗi lần gọi tốn 300 ms): 1001 * 300 ms = 300.300 ms = 300,3 giây (khoảng 5 phút).

## 7. Kích thước bộ nhớ đệm

- Bộ nhớ đệm này không lớn mãi nếu quãng đường và loại xe nằm trong giới hạn hữu hạn.
- Ước lượng số khóa tối đa: quãng đường từ 0.1 đến 50.0 km làm tròn tới 0.1 km có 50.0 / 0.1 = 500 mốc quãng đường. Với 2 loại xe (Bike, Car), số khóa tối đa là 500 * 2 = 1.000 khóa.
- Bộ nhớ đệm không đáng dùng khi:
  - Dữ liệu thay đổi liên tục (ví dụ: hệ số surge đổi mỗi vài giây, dẫn đến phải reset() liên tục, tỷ lệ trúng cache thấp).
  - Các yêu cầu hầu như không lặp lại (mỗi khách đi một quãng đường khác nhau, hiếm khi trùng khóa).
  - Chi phí tính toán trực tiếp quá nhỏ (không đáng để đánh đổi bộ nhớ RAM và độ phức tạp quản lý đồng bộ dữ liệu cũ/mới).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| quote(5.2, "Bike") và quote(5.2, "Car") (cùng quãng đường, 2 loại xe) | 35400 và 90700; calls = 2, size = 2 | 35400 và 90700; calls = 2, size = 2 (Đúng) |
| quote(5.8, "Bike"), quote(5.2, "Bike") và quote(5.24, "Bike") (2 quãng đường làm tròn về cùng 0,1 km) | 37900, 35400 và 35400; calls = 2, size = 2 | 37900, 35400 và 35400; calls = 2, size = 2 (Đúng) |
| quote(5.2, "Car"), đổi surge = 1.5, gọi reset(), hỏi lại quote(5.2, "Car") | Sau reset(): size = 0; hỏi lại: 136100, calls = 2, size = 1 | Sau reset(): size = 0; hỏi lại: 136100, calls = 2, size = 1 (Đúng) |
| quote(5.2, "Car"), đổi surge = 1.5, không gọi reset(), hỏi lại quote(5.2, "Car") | Vẫn trả giá cũ trong cache: 90700, calls = 1, size = 1 | Vẫn trả giá cũ: 90700, calls = 1, size = 1 (Đúng) |
| Lặp 1.000 lần quote(3.0, "Car") | Tất cả trả 60800; calls = 1, size = 1 | Tất cả trả 60800; calls = 1, size = 1 (Đúng) |