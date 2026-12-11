# 1. Tại sao em không dùng switch-case để chia khoảng khối lượng (20)?
Vì switch-case phù hợp để so sánh một giá trị với các trường hợp cụ thể, còn bài này cần kiểm tra các điều kiện khoảng như < 5, > 20. Vì vậy, em dùng if...else để xử lý điều kiện linh hoạt và dễ đọc hơn.
# 2. Nếu hệ thống mở rộng thêm 10 loại dịch vụ nữa, mã nguồn có dễ dàng cập nhật không? Tại sao?
Có. Em chỉ cần thêm các case tương ứng vào switch (serviceType) mà không cần thay đổi logic tính phụ phí bên dưới. Cách tách biệt này giúp code dễ bảo trì và mở rộng hơn.
# 3. Từ khóa break có ý nghĩa gì? Điều gì xảy ra nếu em bỏ nó đi?
break giúp kết thúc nhánh case hiện tại sau khi đã gán baseFee, tránh chương trình chạy tiếp xuống các case phía dưới (fall-through).

Nếu bỏ break, chương trình sẽ tiếp tục thực hiện các case tiếp theo, khiến baseFee có thể bị ghi đè và dẫn đến kết quả tính phí sai.