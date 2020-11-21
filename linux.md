1. 👍 command để login root : su - hoặc su -l hoặc su --login
2. 👍 Để thoát khỏi root dùng : exit
3. 👍 Để login 1 user khác dùng : sudo username
4. 👍 Lệnh tạo user mới : useradd <Tên user mới> và Đặt mật khẩu cho user mới : passwd <Tên user cần đặt pass>
Xóa user : userdel <Tên user>
Tạo group mới : groupadd  <Tên group mới>
Tạo một user không tạo ra thư mục riêng: useradd -M <tên user>
Tạo user và tự khóa vào ngày nhất định: useradd -e <năm-tháng-ngày> <tên user>
Tạo user với thư mục tùy chọn: useradd -d /<tên thư mục>  <tên user>
5. 👍 Để kiểm tra xem user của bạn đã thật sự được thêm vào chưa, ta sẽ kiểm tra file /etc/passwd:  
nano /etc/passwd

Cấu trúc file như sau
UserName : Password : UserID : Group ID : Comments : HomeDirectory : Shell

Username: tên đăng nhập, phân biệt Hoa/thường, nên dùng chữ thường.
Password: lưu chuỗi passwd đã hash, nếu có sử dụng /etc/shadow thì ở đây sẽ là chữ x
User ID: hệ thống dùng user ID để phân biệt người này với người khác.
Group ID: Đây là nhóm chính của user này.
Comment: mô tả cho user.
Home Directory: Thư mục home của từng user, thường sẽ nằm trong /home/tenuser
Shell: Tên chương trình sẽ thực thi ngay sau khi user login vào. Nếu không có shell user sẽ không thể login. Mặc nhiên trên Linux sẽ dùng bash shell ở đây.

👍 /etc/group là file chứa các thông tin về group

nano /etc/group
