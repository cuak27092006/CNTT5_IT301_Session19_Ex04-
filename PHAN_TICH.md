1. Kết quả kiểm tra 9 kiện hàng
- 350 g: chỉ số 0, cước 22000, đúng.
- 500 g: bisect_right ra 1, cước 27000; bisect_left ra 0, cước 22000.
- 501 g: chỉ số 1, cước 27000, đúng.
- 1000 g: bisect_right ra 2, cước 33000; bisect_left ra 1, cước 27000.
- 2000 g: bisect_right ra 3, cước 45000; bisect_left ra 2, cước 33000.
- 5000 g: bisect_right ra 4, cước 60000; bisect_left ra 3, cước 45000.
- 7200 g: chỉ số 4, cước 60000, đúng.
- 0 g và -50 g: hàm cũ vẫn tính 22000, hàm mới báo khối lượng không hợp lệ.
2. Lỗi của bisect_right
Khi khối lượng đúng 500 g, hàm trả về vị trí 1 nên lấy mức cước 27000 thay vì 22000.
3. Các trường hợp không bị lỗi
350 g, 501 g và 7200 g không trùng ngưỡng nên hai hàm cho kết quả giống nhau.
4. Chọn hàm bisect
Dùng bisect_left vì khối lượng đúng ngưỡng vẫn tính mức cước thấp hơn. Nếu đúng ngưỡng tính mức cao hơn thì dùng bisect_right.
5. Kiểm tra khối lượng
Cần thêm if weight <= 0 ở đầu hàm để tránh tính cước cho khối lượng âm hoặc bằng 0.
6. Khi đổi quy tắc cước
Nếu từ 500 g trở lên tính 27000 thì dùng bisect_right, kiện 500 g sẽ tính đúng 27000.
7. Độ phức tạp
- bisect_left: O(log k).
- if/elif: O(k).
8. Kiểm thử
Các mức cước tại ngưỡng, ngưỡng cộng 1, khối lượng 1 g, 0 g và -50 g đều cho kết quả đúng sau khi sửa.
