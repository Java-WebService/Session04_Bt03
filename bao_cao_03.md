# BÁO CÁO THIẾT KẾ THAM SỐ API: @PathVariable VÀ @RequestParam

## Phần 1 – Lý thuyết

### 1. Bảng so sánh @PathVariable và @RequestParam

| Tiêu chí | @PathVariable | @RequestParam |
| :--- | :--- | :--- |
| **Vị trí trên URL** | Nằm trực tiếp trong cấu trúc đường dẫn (Path segment).<br>Ví dụ: `/api/v1/movies/M001` | Nằm sau dấu chấm hỏi `?` dưới dạng cặp khóa-giá trị (Query parameter).<br>Ví dụ: `/api/v1/movies?genre=Sci-Fi` |
| **Mục đích sử dụng** | Định danh một tài nguyên cụ thể và duy nhất trong hệ thống. | Lọc (filter), tìm kiếm (search), sắp xếp (sort) hoặc phân trang (paginate) danh sách tài nguyên. |
| **Tính bắt buộc** | Mặc định là bắt buộc. Nếu thiếu tham số này, URL sẽ bị sai cấu trúc và dẫn đến lỗi 404 Not Found. | Thường là tùy chọn (optional). Nếu không truyền tham số, server vẫn có thể xử lý và trả về danh sách mặc định. |
| **Ví dụ thực tế** | Lấy chi tiết bài viết có ID = 10: `/posts/10`<br>Xem thông tin user có username = tom: `/users/tom` | Lọc các bài viết thuộc danh mục 'Tech': `/posts?category=Tech`<br>Tìm kiếm từ khóa 'Java': `/posts?search=Java` |

### 2. Tại sao không nên hoán đổi và thiết kế nào chuẩn RESTful hơn?

* **Lý do không dùng `@RequestParam` cho định danh:** Nếu viết `/api/v1/movies?id=M001` để xem chi tiết phim, URL này vi phạm nguyên lý cốt lõi của REST. Trong REST, mỗi tài nguyên phải được định danh bằng một URI duy nhất mang tính phân cấp (`/movies/M001`). Sử dụng query parameter khiến URI có cảm giác như một lời gọi hàm thủ tục (RPC) hơn là đại diện cho một thực thể độc lập.
* **Lý do không dùng `@PathVariable` cho lọc/tìm kiếm:** Nếu viết `/api/v1/movies/genre/Sci-Fi`, đường dẫn sẽ bị phình to và trở nên cứng nhắc khi client muốn kết hợp nhiều điều kiện lọc cùng lúc (ví dụ: vừa lọc theo thể loại Sci-Fi, vừa lọc theo năm 2026, vừa sắp xếp theo rating). Query parameter (`?genre=Sci-Fi&year=2026&sort=rating`) sinh ra để giải quyết sự linh hoạt này.

**Kết luận:** Thiết kế URL trong yêu cầu đề bài (`GET /api/v1/movies/M001` để xem chi tiết và `GET /api/v1/movies?genre=Sci-Fi` để lọc) là chuẩn RESTful nhất. Nó tuân thủ đúng nguyên tắc: **Đường dẫn (Path) dùng để định danh tài nguyên, chuỗi truy vấn (Query string) dùng để định hình kết quả trả về.**
