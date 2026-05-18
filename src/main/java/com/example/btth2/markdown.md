# 1. Các thành phần của HTTP Request

## Request được cho

```http
POST /api/sanpham HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer abc123
Content-Length: 48

{"ten": "Laptop", "gia": 15000000, "tonkho":10}
```

---

## a) Method

```http
POST
```

* `POST` dùng để gửi dữ liệu lên server.
* Thường dùng để tạo mới tài nguyên.

Ví dụ ở đây:

* Client gửi thông tin sản phẩm mới lên server để tạo sản phẩm.

---

## b) URL (Request URI)

```http
/api/sanpham
```

* Đây là địa chỉ API mà client gửi request tới.
* `/api/sanpham` đại diện cho tài nguyên sản phẩm.

---

## c) HTTP Version

```http
HTTP/1.1
```

* Phiên bản giao thức HTTP đang sử dụng.

---

## d) Headers

### Host

```http
Host: example.com
```

Ý nghĩa:

* Xác định domain/server nhận request.
* Bắt buộc trong HTTP/1.1.

---

### Content-Type

```http
Content-Type: application/json
```

Ý nghĩa:

* Cho server biết dữ liệu gửi lên có định dạng JSON.

---

### Authorization

```http
Authorization: Bearer abc123
```

Ý nghĩa:

* Chứa thông tin xác thực người dùng.
* `Bearer abc123` thường là JWT Token hoặc Access Token.

---

### Content-Length

```http
Content-Length: 48
```

Ý nghĩa:

* Kích thước body request (tính bằng byte).

---

## e) Body

```json
{
  "ten": "Laptop",
  "gia": 15000000,
  "tonkho": 10
}
```

Ý nghĩa:

* Dữ liệu sản phẩm gửi lên server.

---

# 2. Các thành phần của HTTP Response

## Response được cho

```http
HTTP/1.1 201 Created
Date: Mon, 10 Apr 2025 07:30:00 GMT
Content-Type: application/json
Location: /api/sanpham/101

{"id":101, "ten": "Laptop", "gia": 15000000, "tonkho":10}
```

---

## a) Status Line

```http
HTTP/1.1 201 Created
```

Gồm:

* HTTP Version: `HTTP/1.1`
* Status Code: `201`
* Status Message: `Created`

---

## b) Headers

### Date

```http
Date: Mon, 10 Apr 2025 07:30:00 GMT
```

Ý nghĩa:

* Thời điểm server gửi response.

---

### Content-Type

```http
Content-Type: application/json
```

Ý nghĩa:

* Dữ liệu trả về ở định dạng JSON.

---

### Location

```http
Location: /api/sanpham/101
```

Ý nghĩa:

* URL của tài nguyên vừa được tạo thành công.

---

## c) Body

```json
{
  "id": 101,
  "ten": "Laptop",
  "gia": 15000000,
  "tonkho": 10
}
```

Ý nghĩa:

* Thông tin sản phẩm sau khi được tạo.

---

## d) Ý nghĩa của mã trạng thái 201 Created

* `201` thuộc nhóm `2xx Success`.
* Ý nghĩa:

    * Request đã được xử lý thành công.
    * Server đã tạo mới tài nguyên.

---

# 3. GET /api/sanpham/999 nhưng sản phẩm không tồn tại

Mã trạng thái phù hợp:

```http
404 Not Found
```

Ý nghĩa:

* Server không tìm thấy tài nguyên được yêu cầu.
* Ở đây:

    * Sản phẩm có ID `999` không tồn tại trong hệ thống.

---

# 4. Mã trạng thái nhóm 5xx khi server gặp lỗi không xác định

Mã thường dùng:

```http
500 Internal Server Error
```

Ý nghĩa:

* Server gặp lỗi nội bộ trong quá trình xử lý request.
* Đây là lỗi phía server, không phải lỗi từ client.
