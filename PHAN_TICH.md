# Phân tích lỗi: bộ nhớ đệm báo giá

Lời giải luyện tập được xây dựng với sự hỗ trợ của AI. Để làm bài ở mức AI-0, sinh viên cần tự thực hiện và kiểm chứng lại.

## 1. Chạy tay kịch bản (mã hiện tại)

| Lần hỏi | Khóa | Gọi dịch vụ? | _cache sau lần hỏi |
|---|---:|---|---|
| Bike 5.2 | 5 | Có | {5: 35400} |
| Car 5.2 | 5 | Không | {5: 35400} |
| Bike 5.8 | 5 | Không | {5: 35400} |
| Bike 5.24 | 5 | Không | {5: 35400} |

Kết quả chạy mã gốc xác nhận cả bốn lần đều trả 35400. Sau khi hỏi Car 1000 lần, service.calls = 1. Reset cũng không xóa giá, nên Car 5.2 giờ cao điểm vẫn trả 35400.

## 2. Khóa thiếu loại xe; vì sao không dùng list

Bike và Car dùng cùng khóa số nguyên 5 trong mã cũ. Khi tìm Car, dict đã có khóa 5 mang giá Bike và trả giá cũ. Khóa cần đồng thời xác định quãng đường làm tròn và loại xe. List thay đổi được và không hashable, nên không dùng list làm khóa dict. Tuple gồm float và chuỗi đều hashable, phù hợp cho khóa (quãng đường, loại xe).

## 3. int hay round

| Quãng đường (km) | int(distance_km) | round(distance_km, 1) |
|---:|---:|---:|
| 5.2 | 5 | 5.2 |
| 5.24 | 5 | 5.2 |
| 5.8 | 5 | 5.8 |
| 5.25 | 5 | 5.2 |

Python thực tế trả 5.2 cho round(5.25, 1) theo quy tắc làm tròn về số chẵn ở điểm giữa. Với int cả bốn giá trị chung khóa. Với round, 5.2, 5.24 và 5.25 trùng nhau, 5.8 có khóa khác khi cùng loại xe.

## 4. Gọi dịch vụ với quãng đường nào

Cặp (5.2, "Bike") đại diện mọi quãng đường làm tròn về 5.2. Nếu vẫn đưa quãng đường gốc vào dịch vụ thì giá phụ thuộc lần truy vấn đầu tiên. Mã thực tế của PricingService cho giá Bike 5.24 là 35500, Bike 5.2 là 35400.

| Thứ tự truy vấn nếu dùng quãng đường gốc | Giá lưu cho khóa (5.2, Bike) |
|---|---:|
| 5.24 trước, 5.2 sau | 35500 |
| 5.2 trước, 5.24 sau | 35400 |

Gọi dịch vụ với quãng đường đã làm tròn giúp cả hai thứ tự đều trả đúng 35400.

## 5. clear và clear()

`self._cache.clear` chỉ lấy tham chiếu đến phương thức. Python cho phép đọc thuộc tính này và không tự gọi nó, nên không lỗi nhưng dict giữ nguyên. `self._cache.clear()` thực thi phương thức, xóa mọi mục.

## 6. Số lần gọi dịch vụ, thời gian tiết kiệm

Bốn yêu cầu đầu có ba khóa khác nhau. 1.000 lần hỏi thêm Car 5.2 đều dùng lại giá đã lưu. Sau reset ở giờ cao điểm, Car 5.2 cần gọi lần nữa.

| Giai đoạn | Có cache | Không cache |
|---|---:|---:|
| 4 yêu cầu đầu và 1000 lần hỏi Car | 3 | 1004 |
| Một yêu cầu giờ cao điểm | 1 | 1 |
| Tổng | 4 | 1005 |

Giảm 1.001 lần gọi. Với 300 ms/lần, tiết kiệm 300.300 ms = 300,3 giây (5 phút 0,3 giây). Đây là ước tính theo giả thiết, không phải thời gian đo dịch vụ thật.

## 7. Kích thước bộ nhớ đệm

Nếu quãng đường giới hạn từ 0.1 đến 50 km, mỗi bước 0.1 km có 500 giá trị. Hai loại xe cho tối đa 1000 khóa. Nếu quãng đường không giới hạn thì cache có thể tăng theo số khóa mới. Reset xóa toàn bộ cache khi hệ số tăng giá đổi. Cache ít hiệu quả khi phần lớn yêu cầu không lặp lại, phép tính giá vốn rẻ, hoặc giá thay đổi quá thường xuyên khiến tỷ lệ truy vấn trúng thấp.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Bike 5.2 và Car 5.2 | 35400; 90700; 2 gọi, 2 khóa | 35400; 90700; 2 gọi, 2 khóa |
| Bike 5.2, 5.24, 5.8 | 35400; 35400; 37900; 2 gọi | 35400; 35400; 37900; 2 gọi, 2 khóa |
| Car 5.2, tăng surge 1.5, reset rồi hỏi lại | Cache rỗng trước khi hỏi, 136100, 2 gọi | 0, 136100, 2 gọi |
| Tăng surge 1.5 khi chưa reset | Giá cũ 90700; 1 gọi | 90700; 1 gọi, 1 khóa |
| Hỏi cùng khóa Car 5.2 1000 lần | 1 lần gọi và 1 giá đã lưu | 1, 1 |

## 9. Kết quả chạy chương trình

Lệnh `python -B -X utf8 bao_gia.py`.

```text
Bike 5.2 km: 35400 | Car 5.2 km: 90700
Bike 5.8 km: 37900 | Bike 5.24 km: 35400
Số lần gọi dịch vụ: 3 | số giá đã lưu: 3
Giờ cao điểm, Car 5.2 km: 136100 | giá đã lưu: 1
```

Lệnh `python -B -m pytest -q -p no:cacheprovider` cho **4 passed in 0.02s**. Các ca bổ sung ở mục 8 và phép so sánh int/round đã chạy bằng Python.
