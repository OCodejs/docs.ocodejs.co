DNS (Domain Name System) là hệ thống chuyển đổi tên miền (domain.com) thành địa chỉ IP (103.157.204.101). Khi bạn gõ domain vào trình duyệt, DNS sẽ tìm IP tương ứng để kết nối đến server.

Các loại bản ghi DNS cần biết:

A record: Trỏ domain về địa chỉ IPv4 (quan trọng nhất)
AAAA record: Trỏ domain về IPv6
CNAME record: Tạo alias (bí danh) trỏ về domain khác
MX record: Cấu hình mail server cho email
TXT record: Xác minh domain, SPF, DKIM
NS record: Chỉ định nameserver quản lý DNS của domain
Cách 1: Trỏ bằng A record (phổ biến nhất)

Đăng nhập vào nơi quản lý DNS của domain (thường là nơi bạn mua domain: Tenten, Mắt Bão, Namecheap, GoDaddy...):

Vào phần quản lý DNS
Tìm hoặc tạo bản ghi A record
Điền: Host = @ (hoặc để trống), Value/Points to = IP hosting
TTL = 3600 (hoặc Auto)
Lưu lại
Thêm A record cho www:

Host = www, Value = IP hosting
Ví dụ hoàn chỉnh:

@ (hoặc domain.com)  A  103.157.204.101
www                  A  103.157.204.101
Cách 2: Trỏ bằng Nameserver (NS) — toàn quyền quản lý DNS tại hosting

Cách này chuyển toàn bộ DNS về quản lý tại server hosting, tiện hơn khi cần tạo nhiều subdomain:

Đăng nhập nơi mua domain
Tìm phần Nameserver / NS
Đổi sang nameserver của H2Cloud (xem trong email kích hoạt hosting)
Ví dụ: ns1.h2cloud.vn và ns2.h2cloud.vn

Sau đó quản lý DNS hoàn toàn trong cPanel: Domains → Zone Editor.

Thời gian DNS cập nhật (DNS Propagation):

Sau khi thay đổi DNS, cần đợi từ 15 phút đến 24 giờ để cập nhật toàn cầu. Thông thường Việt Nam cập nhật nhanh trong 15-30 phút.

Kiểm tra DNS đã cập nhật chưa:

https://dnschecker.org — xem DNS từ nhiều nước
https://mxtoolbox.com/DNSLookup.aspx — tra cứu chi tiết
# Kiểm tra bằng lệnh (Linux/macOS/Windows)
nslookup domain.com
dig domain.com A
Tạo Subdomain trỏ về hosting:

blog.domain.com   A  103.157.204.101
shop.domain.com   A  103.157.204.101
Sau đó trong cPanel: Domains → Subdomains → tạo subdomain tương ứng.

Dùng CNAME cho www:

Thay vì tạo A record cho www, có thể dùng CNAME:

www   CNAME   domain.com
Trỏ domain về Cloudflare (bảo vệ DDoS, tăng tốc):

Đăng ký cloudflare.com, thêm domain
Cloudflare scan DNS hiện tại và import
Đổi NS domain sang NS của Cloudflare
Trong Cloudflare: thêm A record trỏ về IP hosting
Bật proxy (cam mây màu cam) để ẩn IP thật và bật CDN
Lỗi thường gặp:

Website không mở được dù DNS đã trỏ: Đợi thêm DNS propagate, dùng dnschecker.org kiểm tra. Hoặc flush DNS máy tính: ipconfig /flushdns (Windows), sudo dscacheutil -flushcache (macOS)
Website mở nhưng ra trang mặc định hosting: DNS đúng rồi, chỉ cần upload file website lên public_html/
www mở được nhưng không www thì không (hoặc ngược lại): Thiếu A record cho @ hoặc www, thêm vào là xong