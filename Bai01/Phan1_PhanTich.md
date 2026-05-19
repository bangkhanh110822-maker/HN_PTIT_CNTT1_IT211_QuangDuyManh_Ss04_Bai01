# Phần 1 - Phân tích logic

Client nhận về chuỗi như `[Movie@3a1b2c3d, Movie@4f2e1a0b]` vì code đang gọi `movies.toString()` thay vì trả về chính danh sách đối tượng để Spring chuyển đổi sang JSON.

Nguyên nhân gốc rễ nằm ở chỗ:

1. `getMovies()` khai báo kiểu trả về là `String`.
2. `movies.toString()` chỉ dùng `Object.toString()` của từng phần tử trong `List`.
3. Lớp `Movie` không ghi đè `toString()`, nên Java dùng định dạng mặc định `TenLop@hashcode`.
4. Vì kết quả cuối cùng là một chuỗi thường, Spring không còn cơ hội serialize danh sách thành JSON.

Kết luận: lỗi không nằm ở HTTP GET, mà nằm ở việc trả về sai kiểu dữ liệu. Muốn client nhận JSON hợp lệ, controller phải trả về `List<Movie>` hoặc một object mà Spring có thể serialize trực tiếp.
