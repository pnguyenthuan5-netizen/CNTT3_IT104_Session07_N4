# Trả lời câu hỏi bài N4

## 1. Khi chưa đặt thứ tự lớp (`z-index`) cho `.overlay`, chuột phải vào tên phòng khám ở đầu trang và chọn Kiểm tra, phần tử được chọn là gì và vì sao?

- Phần tử được chọn: `<p class="site-name">Nha khoa Răng Xinh</p>` (nằm trong `<header>`).
- Vì sao: Trong `css/style.css`, `<header>` có `position: sticky` và `z-index: 10`. Khi `.overlay` chưa đặt `z-index`, giá trị mặc định của nó là `auto` (tương đương tầng xếp chồng 0), thấp hơn `z-index: 10` của `<header>`. Vì vậy `<header>` (và phần tử tên phòng khám `<p class="site-name">` bên trong nó) nằm đè lên trên `.overlay` và nhận sự kiện chuột khi bấm chuột phải vào đó.

## 2. Điểm tựa của nút "Đóng" (`.close-link`) là gì nếu bỏ `position` của `.dialog`?

- Điểm tựa sẽ là: `.overlay` (thẻ `<div class="overlay">`).
- Vì sao: Phần tử có `position: absolute` (`.close-link`) sẽ bám theo phần tử cha gần nhất có `position` khác `static`. Nếu bỏ `position: relative` trên `.dialog`, thì `.dialog` trở về giá trị mặc định `position: static` nên không còn làm điểm tựa nữa. Trình duyệt tiếp tục tìm lên phần tử cha kế tiếp là `.overlay`, vốn có `position: fixed` (khác `static`), nên nút "Đóng" sẽ căn theo góc trên bên phải của cả lớp phủ `.overlay` (tức góc trên bên phải khung nhìn), thay vì góc trên bên phải của hộp `.dialog`.