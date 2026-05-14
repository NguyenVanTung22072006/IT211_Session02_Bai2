# Phần 1 - Phân tích logic

## 1. Sự khác biệt giữa HTTP POST và HTTP PUT

### POST

* Dùng để tạo mới tài nguyên.
* Không có tính chất **idempotent**.
* Gửi cùng một request nhiều lần có thể tạo ra nhiều dữ liệu mới.

Ví dụ:

```http
POST /api/customers
```

Nếu gửi lại nhiều lần có thể tạo nhiều khách hàng trùng nhau.

---

### PUT

* Dùng để cập nhật tài nguyên đã tồn tại.
* Có tính chất **idempotent**.
* Gửi cùng một request nhiều lần vẫn cho ra cùng một kết quả, không tạo thêm dữ liệu mới.

Ví dụ:

```http
PUT /api/customers/1
```

Dù gọi nhiều lần thì chỉ cập nhật khách hàng có id = 1.

---

## 2. Vì sao dùng POST cho cả tạo mới và cập nhật gây lỗi trùng lặp?

Trong đoạn code trên, API `@PostMapping` vừa xử lý tạo mới vừa xử lý cập nhật.
Khi client gửi dữ liệu cập nhật với `id` nhưng hệ thống không tìm thấy khách hàng tương ứng, chương trình lại thực hiện:

```java
customers.add(customer);
```

Điều này khiến:

* Một bản ghi mới được tạo ra ngoài ý muốn.
* Dữ liệu bị trùng lặp.
* Người dùng bấm cập nhật nhiều lần có thể sinh thêm nhiều bản ghi mới.

Nguyên nhân gốc rễ là sử dụng sai ý nghĩa của HTTP POST cho thao tác cập nhật thay vì dùng HTTP PUT riêng biệt.
