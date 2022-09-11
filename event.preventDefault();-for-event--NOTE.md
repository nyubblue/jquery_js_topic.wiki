event.preventDefault(); the preventDefault()
method is called on the event object to prevent the default action of the submit button, which is to
submit the form.


Khi submit form bằng cách bắt sự kiện click của button , thì nếu validate thất bại muốn dừng lại action default của form thì ta phải dùng preventDefault() để ngăn cản submit mặc định.