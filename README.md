 # Chạm Hoa — Website bán hoa tươi trực tuyến

## 1. Mô tả dự án
Chạm Hoa là website bán hoa tươi trực tuyến mang phong cách dịu dàng với tông màu hồng – kem chủ đạo , thân thiện với người dùng , cho phép người dùng xem đa dạng các mẫu hoa theo chủ đề đi kèm những chức năng trải nghiệm khác nhau

- **Link Demo:** `https://ririchiyo115-jpg.github.io/WEB-Cham-Hoa/`

## 2. Thành viên và phân công công việc

| STT | Họ và tên | Công việc phụ trách |
| :---: | :--- | :--- |
| 1 | Lê Minh Hà - NT | Trang chủ , Pop-up ưu đãi, Về chúng tôi|
| 2 | Vũ Bảo Hân | Giỏ hàng , Thanh toán , Live chat |
| 3 | Nguyễn Kim Chi | Cửa hàng , Tìm kiếm , Wishlist |
| 4 | Ngô Thị Linh Chi | Viết bài cho mục tin tức / hỗ trợ đặt hàng / thanh toán /khai trương , Quick view , Liên hệ |

## 3. Các chức năng chính

**Trang chủ (`index.html`)**
- Hiển thị banner, thanh cam kết dịch vụ, khám phá theo chủ đề, top hoa bán chạy, ưu đãi tuần này và bài viết tin tức.
- Điều hướng trực tiếp từ các chủ đề, mục bán chạy hoặc ưu đãi sang đúng danh mục tại trang Cửa hàng.
- Tích hợp pop-up khuyến mãi .

**Cửa hàng (`products.html`)**
- Lọc sản phẩm theo danh mục (Tất cả, Hoa Tình Yêu, Hoa Tốt Nghiệp, Hoa Khai Trương, Top Bán Chạy, Khuyến Mãi).
- Tìm kiếm theo tên bó hoa, màu sắc và loài hoa.
- Sắp xếp sản phẩm theo giá tăng dần, giảm dần hoặc mặc định.

**Chi tiết sản phẩm (`chi-tiet-sp.html`)**
- Tải thông tin chi tiết bó hoa, tự động tính và hiển thị giá sau giảm.
- Gợi ý sản phẩm tương tự cùng dịp tặng.
- Chọn số lượng, thêm vào giỏ hàng và lưu vào danh sách yêu thích.

**Các trang khác**
- Giỏ hàng (`cart.html`; thêm vào giỏ hàng), danh sách yêu thích (`yeu-thich.html` ; hiển thị các sản phẩm yêu thích), tin tức (`news.html`; bài báo liên quan tới hoa), giới thiệu (`about.html`), liên hệ (`contact.html`), hỗ trợ chat (`chat.js`) và các trang hướng dẫn/chính sách phục vụ khách hàng

## 4. Công nghệ sử dụng

- **Ngôn ngữ:** HTML5, CSS3 , JavaScript
- **Thư viện & Framework:**
  - Bootstrap 4.5.2 
  - jQuery 3.5.1 
  - Popper.js 1.16.1
  - Font Awesome 5.15.1 
- **Font chữ:** Google Fonts (`Nunito`, `Playfair Display`)
- **API tích hợp:** VietQR (`https://img.vietqr.io/`) để tự động tạo mã QR chuyển khoản ngân hàng theo tổng tiền và mã đơn hàng trong bước thanh toán
- **Lưu trữ phía trình duyệt:**
  - `localStorage`: lưu giỏ hàng , lịch sử đơn hàng , danh sách yêu thích , danh mục và từ khóa tìm kiếm , lịch sử hội thoại và số điện thoại khách hàng 
  - `sessionStorage`: giữ trạng thái đóng/mở của khung Livechat khi người dùng chuyển trang trong cùng phiên

## 5. Hướng dẫn chạy dự án

1. Tải mã nguồn về máy hoặc clone repository từ GitHub:
   ```bash
   git clone [https://github.com/ririchiyo115-jpg/WEB-Cham-Hoa.git]
   ```
2. Mở thư mục dự án bằng **Visual Studio Code**.
3. Chạy dự án bằng một trong hai cách:
   - **Cách 1 (Khuyên dùng):** Cài đặt tiện ích **Live Server** trong VS Code, chuột phải vào file `index.html` và chọn **Open with Live Server**.
   - **Cách 2:** Mở trực tiếp file `index.html` bằng trình duyệt web (Chrome, Edge, Safari...).
   **Lưu ý:* Cần có kết nối Internet để tải các thư viện CDN (Bootstrap, jQuery, Font Awesome, Google Fonts) và tạo mã QR thanh toán qua VietQR.

## 6. Nguồn thư viện, hình ảnh, biểu tượng và mã nguồn tham khảo

### Thư viện & API
- **Bootstrap 4.5.2:** https://getbootstrap.com/docs/4.5/
- **jQuery 3.5.1:** https://jquery.com/
- **Popper.js 1.16.1:** https://popper.js.org/
- **Google Fonts (`Nunito`, `Playfair Display`):** https://fonts.google.com/
- **VietQR Image API** (tạo mã QR chuyển khoản tự động trong `cart.js`): https://vietqr.io/

### Biểu tượng (Icons)
- **Font Awesome 5.15.1 Free** (các icon đồng hồ, hotline, tìm kiếm, tài khoản, giỏ hàng, yêu thích, cam kết dịch vụ, nút xóa, biểu tượng cửa sổ Livechat): https://fontawesome.com/

### Hình ảnh
- **Logo, Banner và Pop-up :** Tự thiết kế thông qua Canva (canva.com) 
- **Ảnh các sản phẩm hoa , chủ đề và ảnh hiện trên tin tức :** Pinterest , tổng hợp và tham khảo từ các nguồn hình ảnh trực tuyến công khai trên Google (Google Images) 

### Đoạn mã & Tài liệu tham khảo
- **FlowerCorner.vn:** [https://flowercorner.vn/](https://flowercorner.vn/) — Tham khảo bố cục section trang chủ và cách sắp xếp danh mục hoa theo chủ đề.
- **MDN Web Docs:** [https://developer.mozilla.org/](https://developer.mozilla.org/) — Tra cứu HTML, CSS, JavaScript và localStorage.
- **W3Schools:** [https://www.w3schools.com/](https://www.w3schools.com/) — Tham khảo cú pháp HTML cơ bản, form và hiệu ứng CSS.
- **Bootstrap 4.5:** [https://getbootstrap.com/docs/4.5/](https://getbootstrap.com/docs/4.5/) — Tham khảo bố cục và modal (đăng nhập/đăng ký, pop-up khuyến mãi).
- **FlowerCorner.vn:** https://flowercorner.vn/ - Tham khảo bố cục trang chủ, cách trình bày và phân chia tin tức hoa theo chủ đề, dịp tặng.
- **Potico.vn:** https://potico.vn/ - Tham khảo cách trình bày thông tin liên hệ, chính sách mua hàng, đổi trả, thanh toán.
- **123Flower.vn:** https://123flower.vn/ - Tham khảo thông tin giao hàng và trải nghiệm mua hoa trên website.
- **Hoa24h.vn:** - https://hoa24h.vn/danh-muc/bo-hoa/ - Tham khảo bố cục và cách trình bày trang cửa hàng về lưới thẻ sản phẩm, hình ảnh, mô tả, giá bán.
- **Sapo:** - https://www.sapo.vn/blog/cac-buoc-mo-shop-hoa-tuoi-online - Tham khảo đặc điểm thị trường hoa online (dịp mua cao điểm, nhu cầu về ý nghĩa loài hoa, vai trò của hình ảnh sản phẩm).




