 | Bản  |  Dự đoán số vùng  |  Vùng đo được  |  Trình kiểm:lỗi, cảnh báo  |  Hình ở 390 px so với bản B  |
 |  :---:  |  :---:  |  :---:  |  :---:  |  :---:  |
 |  A  |  0,vì toàn div  |  0 vùng  |  Không thấy lỗi cú pháp HTML hay cảnh báo gì cả  | không có thấy khác nhau  |
 |  B  | 5, banner;navigation;main;contentinfo;complementary  |  5 vùng  | Không thấy lỗi cú pháp HTML hay cảnh báo gì cả  |  Bản gốc để so  |
 |  C  | 4 |  3 vùng, main;banner;navigation  |  Không thấy lỗi cú pháp HTML hay cảnh báo gì cả  | Không thấy khác nhau  |

Bản B vs Bản C: Bản B đặt <aside> và <footer> trực tiếp trong <body> ngang hàng với <main>. Bản C đặt <aside> vào trong <article> (trong <main>) và đặt <footer> vào trong <main>,làm <aside> nằm trong article mất vai trò complementary (nên chỉ còn 3 vùng), làm <footer> không còn là vùng chân trang cấp trang.

W3C: Chỉ kiểm tra cú pháp HTML (cả 3 bản đều hợp lệ cú pháp), không đánh giá vùng/trợ năng cho trình đọc màn hình.

Chọn: Bản B (giữ rõ các vùng chính trực tiếp trong <body>).