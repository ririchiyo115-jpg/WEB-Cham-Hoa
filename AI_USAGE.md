**Entry 01**
- Công cụ: Gemini
- Ngày: 14/10/2026
- Mục đích: Gợi ý cấu trúc bố cục trang chủ và căn chỉnh giao diện lấy cảm hứng từ website bán hoa có sẵn đang vận hành (FlowerCorner.vn , ....)
- Tóm tắt prompt:Phân tích và gợi ý sơ đồ bố cục chuẩn cho trang web bán hoa , có thể lấy cảm hứng từ các website sau đây...
- Đầu ra đã dùng: Sơ đồ khối layout và các đoạn mã HTML/CSS mẫu cho các section trang chủ.
- Cách kiểm chứng: Chạy thử trên trình duyệt (Chrome), test tính tương thích giao diện trên thiết bị , độ hài hòa bố cục ,Lê Minh Hà review trực tiếp cùng các thành viên trong nhóm.
- File/commit liên quan: index.html, main.css, commit " Add files via upload "
  
**Entry 02**
- Công cụ: Gemini
- Ngày: 14/10/2026
- Mục đích: Thêm tính năng bắt buộc người dùng phải điền thông tin trước khi bấm gửi ở bảng đăng nhập và đăng ký
- Tóm tắt prompt: Cách để trình duyệt tự báo lỗi và chặn không cho gửi form nếu người dùng bỏ trống ô điền
- Đầu ra đã dùng: Thuộc tính required thêm vào các ô nhập email, mật khẩu và họ tên trong file mã nguồn trang chủ
- Cách kiểm chứng: Thử bấm nút đăng nhập hoặc đăng ký mà không gõ gì vào ô trống, xem trình duyệt có tự hiện bảng nhắc nhở nhập dữ liệu hay không , review bởi Hà
- File/commit liên quan: index.html , commit " Add files via upload "
  
**Entry 03**   
- Công cụ: Gemini  
- Ngày: 16/10/2026  
- Mục đích: Viết hiệu ứng chuyển động khi di chuột cho các khung hình cánh hoa của phần đội ngũ  
- Tóm tắt prompt: Up file index và main.css từ lần chỉnh sửa trước và hỏi cách viết hiệu ứng chuyển động khi di chuột cho các khung hình cánh hoa của từng ô mục thành viên 
- Đầu ra đã dùng: Đoạn mã CSS cho `.petal-frame:hover`   
- Cách kiểm chứng: Đưa chuột trực tiếp vào từng khung hình thành viên trên giao diện trang chủ để kiểm tra độ nhạy và chuyển động xoay phóng của hiệu ứng , review bởi Lê Minh Hà
- File/commit liên quan: main.css , commit " Add files via upload "
  
**Entry 04**
- Công cụ: Gemini
- Ngày: 16/10/2026
- Mục đích: Xử lý nút tăng/giảm số lượng sản phẩm (‘+’ / ‘-’) và tự động cập nhật thành tiền từng món trong giỏ hàng 
- Tóm tắt prompt: Hướng dẫn viết hàm JavaScript cơ bản để khi người dùng bấm nút cộng (+) hoặc trừ (-) thì số lượng hoa thay đổi, đồng thời tự động nhân với đơn giá và định dạng lại hiển thị tiền tệ VNĐ. 
- Đầu ra đã dùng: cart.js (lưu giỏ bằng localStorage; hàm thêm, đổi số lượng, xóa; tính tạm tính + phí ship 30,000đ, miễn phí từ 500,000đ) và cart.html (trang giỏ hàng)  
- Cách kiểm chứng: Chạy thử trên Live Server (tăng/giảm nhiều lần, kiểm tra trường hợp số lượng bằng 1 không cho giảm về 0) và đối chiếu phép tính , rv bới Hân
- File/commit liên quan: cart.html, cart.js

**Entry 05**
- Công cụ: Gemini, ChatGPT
- Ngày: 22,29,30/10/2026
- Mục đích: Gợi ý bố cục trang cửa hàng, chi tiết sản phẩm, xây dựng danh sách dữ liệu động (40 bó hoa) và triển khai chức năng tìm kiếm, lọc sản phẩm theo giá/chủ đề.
- Tóm tắt prompt: Gợi ý bố cục trang cửa hàng, trang chi tiết sản phẩm và tạo danh sách dữ liệu động bó hoa, lọc hoa theo giá, ô tìm kiếm.
- Đầu ra đã dùng: Bố cục lưới hiển thị sản phẩm (HTML/CSS) và các đoạn mã JavaScript xử lý tìm kiếm, lọc hoa theo giá/chủ đề, lỗi hiển thị.  
- Cách kiểm chứng: Chạy thử trên trình duyệt qua Open with Live Server của Visual Studio Code, kiểm tra bố cục hiển thị lưới sản phẩm, đối chiếu đường dẫn hình ảnh thực tế và test tính năng tìm kiếm, lọc mức giá; Nguyễn Kim Chi kiểm thử trực tiếp cùng các thành viên trong nhóm.
- File/commit liên quan: products.html, chi-tiet-sp.html, thư mục ảnh, commit " Add files via upload "

**Entry 06**
- Công cụ: ChatGPT
- Ngày: 25, 31/10/2026
- Mục đích: Xây dựng và hoàn thiện trang Tin tức cho website Chạm Hoa, bao gồm trang danh sách bài viết, trang đọc chi tiết và điều chỉnh liên kết điều hướng giữa các trang.
- Tóm tắt prompt: Hướng dẫn tạo trang Tin tức với nhiều bài viết; hướng dẫn xây dựng luồng đọc từ trang danh sách bài viết sang trang chi tiết bài viết.
- Đầu ra đã dùng: Đề xuất cấu trúc trang danh sách và trang chi tiết dùng chung; mã HTML/CSS hiển thị bài viết; hướng dẫn sử dụng JavaScript để lấy dữ liệu bài viết theo ID; nội dung bài viết về cách giữ hoa tươi lâu, ý nghĩa hoa hồng và hướng dẫn chọn hoa tốt nghiệp.
- Cách kiểm chứng: Mở trang bằng Live Server, kiểm tra danh sách bài viết, hình ảnh đại diện, ngày đăng, liên kết đọc thêm và khả năng hiển thị nội dung chi tiết. Kiểm tra thanh điều hướng khi chuyển giữa các trang để đảm bảo mục đang truy cập được làm nổi bật chính xác, review bởi Linh Chi
- File/commit liên quan: news.html, news-detail.html, news-02.html, news.css, index.html, thư mục images/.

**Entry 07**
- Công cụ: Google Gemini 
- Ngày: 26/10/2026 
- Mục đích: Gợi ý kiểm tra form thông tin thanh toán 
- Tóm tắt prompt: Gợi ý cấu trúc và viết hàm JavaScript cơ bản để kiểm tra các trường dữ liệu bắt buộc trong form thanh toán như họ tên, số điện thoại, định dạng email. 
- Đầu ra đã dùng: Đoạn mã JavaScript kiểm tra các trường trống, định dạng số điện thoại và email, cùng thông báo lỗi tương ứng. 
- Cách kiểm chứng: Test thủ công trên trình duyệt (kiểm tra các trường hợp bỏ trống, nhập sai định dạng) , review bởi Hân
- File/commit liên quan: cart.js.

**Entry 08**
- Công cụ: Claude 
- Ngày: 31/10/2026 
- Mục đích: Chỉnh phần giỏ hàng theo cấu trúc web mới của nhóm: bỏ nút "Thêm vào giỏ" ở trang chủ, đặt nút và ô chọn số lượng ở trang chi tiết sản phẩm
- Tóm tắt prompt: Yêu cầu khách phải bấm vào sản phẩm mới thấy nút thêm vào giỏ, toàn bộ sản phẩm nằm trong phần cửa hàng
- Đầu ra đã dùng: index.html (bỏ nút giỏ ở 8 thẻ, đổi link sang chi-tiet-sp.html, đồng bộ tên/ảnh/giá với dữ liệu cửa hàng), chi-tiet-sp.html (ô số lượng +/-, nút thêm vào giỏ, nạp cart.js), products.html 
- Cách kiểm chứng: Từ trang chủ bấm vào sản phẩm, thêm vào giỏ và mở cart.html kiểm tra đúng tên, giá, ảnh, số lượng; kiểm tra các link sản phẩm không bị lỗi 404; kiểm tra số trên biểu tượng giỏ cập nhật ở các trang, review bởi Hân
- File/commit liên quan: index.html, chi-tiet-sp.html, products.html.

**Entry 09**
- Công cụ: Gemini, ChatGPT
- Ngày: 2/11/2026
- Mục đích: Sửa lỗi ô tìm kiếm sản phẩm, cập nhật cấu trúc HTML và hoàn thiện giao diện, khắc phục lỗi hiển thị cho trang chi tiết sản phẩm. 
- Tóm tắt prompt: Khắc phục lỗi hoạt động của ô tìm kiếm hoa trên website, tối ưu giao diện và xử lý các lỗi hiển thị trên trang chi tiết sản phẩm. 
- Đầu ra đã dùng: Mã JavaScript xử lý tìm kiếm theo từ khóa, lỗi hiển thị trang cửa hàng.
- Cách kiểm chứng: Chạy thử trên trình duyệt qua Open with Live Server của Visual Studio Code, test nhập từ khóa tìm kiếm trên các trang và kiểm tra độ hiển thị trên trang chi tiết sản phẩm; Nguyễn Kim Chi kiểm thử trực tiếp và đối chiếu với các thành viên trong nhóm. 
- File/commit liên quan: products.html, chi-tiet-sp.html, commit " sua cua hang, sua cua hang 2"

**Entry 10**
- Công cụ: Claude 
- Ngày: 02/11/2026
- Mục đích: Cho khách chọn giờ nhận hoa cụ thể (ví dụ 11:15) thay vì chọn theo khung giờ cố định
- Tóm tắt prompt: Nêu vấn đề khách muốn nhận hoa vào giờ lẻ
- Đầu ra đã dùng: Thay ô chọn khung giờ bằng ô chọn giờ (input type="time") trong cart.js; hàm kiểm tra giờ trong khoảng 08:00 - 20:00 và đơn giao trong ngày phải đặt trước ít nhất 2 tiếng (đã chỉnh sửa: [ĐIỀN: nếu nhóm đổi giờ giao hoặc thời gian đặt trước])
- Cách kiểm chứng: Thử chọn giờ hợp lệ (11:15), giờ ngoài khoảng giao, và giờ quá gấp khi chọn ngày hôm nay; kiểm tra thông báo lỗi hiển thị đúng , rv bởi Hân
- File/commit liên quan: cart.js

**Entry 11**
- Công cụ: Gemini, ChatGPT
- Ngày: 12,13/11/2026
- Mục đích: Bổ sung và chỉnh sửa các danh mục hoa trên trang cửa hàng, xây dựng chức năng danh mục yêu thích (wishlist) đồng thời thêm khu vực sản phẩm tương tự cho trang chi tiết sản phẩm.
- Tóm tắt prompt: Bổ sung tính năng danh mục sản phẩm yêu thích, và viết code hiển thị các bó hoa tương tự cùng tông màu ở cuối trang chi tiết sản phẩm.
- Đầu ra đã dùng: Một số cấu trúc HTML cho danh mục yêu thích, khối giao diện sản phẩm tương tự, kèm mã JavaScript/jQuery xử lý lưu trữ (localStorage).
- Cách kiểm chứng:  Nhấn F5 lại trình duyệt, kiểm tra thao tác chuyển đổi giữa các danh mục hoa mới, test tính năng thêm/xóa sản phẩm yêu thích và hiển thị khối sản phẩm tương tự trên trang chi tiết; Nguyễn Kim Chi kiểm thử trực tiếp.
- File/commit liên quan: products.html, chi-tiet-sp.html, yeu-thich.html (wishlist), commit " Add files via upload "

**Entry 12**
- Công cụ: ChatGPT
- Ngày: 13/11/2026
- Mục đích: Điều chỉnh trạng thái active của thanh điều hướng để người dùng dễ dàng nhận biết trang hiện tại đang truy cập.
- Tóm tắt prompt: Hướng dẫn thiết lập trạng thái active cho từng mục trên thanh điều hướng. Cụ thể, khi người dùng truy cập trang Tin tức thì mục Tin tức phải được in đậm hoặc làm nổi bật, thay vì mục Trang chủ vẫn giữ trạng thái active như trước.
- Đầu ra đã dùng: Đoạn mã HTML/CSS và hướng dẫn chỉnh sửa thuộc tính active trên các liên kết Navbar; hỗ trợ xác định đúng trang hiện tại để áp dụng trạng thái hiển thị tương ứng.
- Cách kiểm chứng: Chạy website bằng Open with Live Server trong Visual Studio Code, lần lượt truy cập các trang như Trang chủ, Cửa hàng, Tin tức và Liên hệ; kiểm tra mục tương ứng trên thanh điều hướng có được in đậm/làm nổi bật đúng với trang đang mở hay không , rv bởi Linh Chi
- File/commit liên quan: index.html, news.html, products.html, about.html, contact.html, main.css.

**Entry 13** 
- Công cụ: ChatGPT
- Ngày: 15, 16/11/2026
- Mục đích: Hoàn thiện các chức năng hỗ trợ mua hàng, cải thiện trải nghiệm người dùng và tích hợp tính năng Quick View vào trang danh mục sản phẩm; đồng thời tìm hiểu quy trình đồng bộ mã nguồn lên GitHub.
- Tóm tắt prompt: Xây dựng Quick View tự động xuất hiện sau 1 giây khi người dùng di chuột vào sản phẩm.
- Đầu ra đã dùng: Các đoạn mã JavaScript và CSS đề xuất cho chức năng Quick View; hướng dẫn tích hợp cửa sổ xem nhanh; hướng dẫn cấu hình file CSS, JavaScript và quy trình commit, push mã nguồn lên GitHub.
- Cách kiểm chứng: Chạy website bằng Live Server, di chuột vào các thẻ sản phẩm và kiểm tra thời gian xuất hiện cửa sổ Quick View; thử đóng cửa sổ, thay đổi số lượng và thêm sản phẩm vào giỏ hàng; kiểm tra số lượng và thông tin sản phẩm trong giỏ hàng sau khi thêm. Đối với GitHub, kiểm tra trạng thái commit và Push origin trên GitHub Desktop, sau đó đối chiếu mã nguồn trên repository, rv bởi Linh Chi
- File/commit liên quan: products.html, chi-tiet-sp.html, cart.js, main.js, quick-view.css, quick-view.js.

**Entry 14**
- Công cụ: Claude
- Ngày: 16/11/2026
- Mục đích: Thêm cửa sổ livechat nhỏ trên web để khách hỏi nhanh các câu thường gặp
- Tóm tắt prompt: Yêu cầu thêm cửa sổ chat nhỏ để khách chat với shop trên web
- Đầu ra đã dùng: chat.js (chatbot trả lời theo từ khóa, không dùng API; lưu lịch sử chat và số điện thoại khách để lại trong localStorage) 
- Cách kiểm chứng: Thử các câu hỏi về phí ship, giờ mở cửa, thanh toán, giao hoa ẩn danh, câu ngoài kịch bản, và gửi số điện thoại; kiểm tra lịch sử chat còn khi chuyển trang. AI cũng đã chạy thử 14 câu hỏi mẫu trong môi trường giả lập, rv bởi Hân
- File/commit liên quan: chat.js

**Entry 15**
- Công cụ: Gemini  
- Ngày: 16/11/2026  
- Mục đích: Tích hợp hoàn chỉnh tính năng pop-up khuyến mại tự động khi người dùng truy cập trang chủ  
- Tóm tắt prompt: Cách viết đoạn mã HTML modal pop-up mã giảm giá 15% , tự động bật modal sau 2 giây tải trang  
- Đầu ra đã dùng: Cấu trúc HTML của `#promoModal` chèn vào file `index.html` và đoạn mã JavaScript hẹn giờ `$().modal('show')` trong `main.js`  
- Cách kiểm chứng: F5 lại trình duyệt, theo dõi độ trễ thời gian để đảm bảo pop-up trượt hiện mượt mà và kiểm tra khả năng đóng mở, gửi form của modal , review bởi Lê Minh Hà
- File/commit liên quan: index.html, main.js , commit " lien ket danh muc cua hang ,pop up"

**Entry 16**
- Công cụ: Gemini
- Ngày: 16/10/2026
- Mục đích: Khắc phục sự cố đồng bộ và liên kết danh mục giữa trang chủ và trang cửa hàng
- Tóm tắt prompt: Hỏi cách lưu lại trạng thái danh mục khi người dùng bấm vào các thẻ danh mục ở trang chủ để trang cửa hàng có thể đọc được và tự động lọc sản phẩm
- Đầu ra đã dùng: Câu lệnh localStorage.setItem('nhoDanhMuc', '...') gắn vào sự kiện click trên các thẻ danh mục ở file mã nguồn trang chủ
- Cách kiểm chứng: Bấm vào các thẻ danh mục trên trang chủ, quan sát việc chuyển hướng sang trang cửa hàng và kiểm tra xem danh sách sản phẩm có tự động lọc đúng theo danh mục đã chọn hay không , rv bởi Lê Minh Hà
- File/commit liên quan: index.html, commit " lien ket danh muc cua hang ,pop up"

**Entry 17**
- Công cụ: Gemini
- Ngày: 27/11/2026
- Mục đích: Điều chỉnh giao diện trang Yêu thích và cải thiện cách hiển thị danh sách sản phẩm tại mục Cửa hàng.
- Tóm tắt prompt: Trang Cửa hàng, bổ sung nút "Xem thêm hoa" để ẩn/hiện bớt sản phẩm.
- Đầu ra đã dùng: Sử dụng JavaScript để xây dựng chức năng phân trang (Pagination) cho danh sách hoa
- Cách kiểm chứng: Chạy thử trên trình duyệt Chrome, kiểm tra giao diện trang Yêu thích và thao tác chuyển qua lại giữa các trang sản phẩm. Kiểm tra số lượng bó hoa hiển thị, khả năng cập nhật danh sách và tính đồng bộ giữa các trang; Nguyễn Kim Chi kiểm thử trực tiếp.
- File/commit liên quan: product.html, yeu-thich.html, commit “sua lai trang danh sach yeu thich, sửa thu gọn ds hoa
  





- File/commit liên quan: cart.html, cart.js  

