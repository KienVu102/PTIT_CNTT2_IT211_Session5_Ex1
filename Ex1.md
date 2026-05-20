# REST API — Các nguyên tắc cơ bản

Phiên bản được định dạng lại để dễ đọc, có tiêu đề, bảng và ví dụ rõ ràng.

## 1. Sử dụng danh từ cho URL (Đúng hay Sai?)

Đúng. REST khuyến khích sử dụng danh từ (thường là dạng số nhiều) để đại diện cho tài nguyên (resource). Không nên đưa hành động (động từ) vào URL vì hành động được biểu thị bằng phương thức HTTP.

Ví dụ chung:

- Đúng: `GET /books` — Lấy danh sách sách.
- Sai: `GET /getAllBooks` hoặc `POST /deleteBook` — URL chứa động từ hoặc hành động.

Ví dụ cho API quản lý sinh viên:

- Ví dụ đúng 1: `POST /students` — Tạo mới một sinh viên.
- Ví dụ đúng 2: `DELETE /students/123` — Xóa sinh viên có ID = 123.
- Ví dụ sai 1: `POST /createNewStudent` — URL chứa động từ và chữ viết hoa không cần thiết.
- Ví dụ sai 2: `GET /students/delete/123` — Đưa hành động `delete` vào đường dẫn.

## 2. Các phương thức HTTP (HTTP Methods)

| Method | Mục đích chính | Có body không? (thường) |
| --- | --- | ---: |
| GET | Đọc / lấy dữ liệu từ server | Không |
| POST | Tạo mới một tài nguyên trên server | Có |
| PUT | Cập nhật (thay thế toàn bộ) tài nguyên hoặc tạo mới nếu chưa tồn tại | Có |
| PATCH | Cập nhật một phần (chỉ các trường thay đổi) của tài nguyên | Có |
| DELETE | Xóa một tài nguyên trên server | Không |

## 3. Phân biệt PUT và PATCH (ví dụ)

Giả sử có sản phẩm ban đầu:

```json
{
  "id": 1,
  "name": "Bút bi",
  "price": 5000
}
```

- Nếu dùng `PUT` với body:

```json
{
  "name": "Bút mực"
}
```

Kết quả (thường): Sản phẩm sẽ bị thay thế toàn bộ bởi đại diện mới — các trường không truyền có thể bị đặt thành `null` hoặc bị xóa tùy implementation. Ví dụ:

```json
{
  "id": 1,
  "name": "Bút mực",
  "price": null
}
```

- Nếu dùng `PATCH` với body:

```json
{
  "name": "Bút mực"
}
```

Kết quả: Chỉ trường `name` được thay đổi, các trường khác giữ nguyên:

```json
{
  "id": 1,
  "name": "Bút mực",
  "price": 5000
}
```

Giải thích: `PUT` thường thay thế toàn bộ tài nguyên; `PATCH` chỉ cập nhật từng phần.

## 4. Mã trạng thái HTTP (Status Codes)

| Mã | Ý nghĩa | Tình huống ví dụ |
| ---: | --- | --- |
| 200 | OK — Yêu cầu thành công và trả về dữ liệu | `GET /students` trả về danh sách sinh viên thành công |
| 201 | Created — Tài nguyên đã được tạo | `POST /students` tạo sinh viên mới thành công |
| 204 | No Content — Yêu cầu thành công nhưng không có nội dung trả về | `DELETE /students/123` xóa thành công, không trả body |
| 400 | Bad Request — Yêu cầu không hợp lệ (lỗi cú pháp) | Dữ liệu gửi thiếu trường bắt buộc hoặc JSON sai định dạng |
| 404 | Not Found — Không tìm thấy tài nguyên | `GET /students/9999` với ID không tồn tại |
| 500 | Internal Server Error — Lỗi phía server | Lỗi logic (NullPointerException) hoặc không kết nối được DB |

---

Ghi chú ngắn: luôn trả mã trạng thái phù hợp với kết quả thao tác, kèm theo body mô tả lỗi khi cần (ví dụ: lỗi 400 hoặc 500).

