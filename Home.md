# Welcome to the jquery_js_topic wiki!
use sublimtex 3: * emmet
                 * view in browser (ctr + alt + v)
                 * jQuery

1. Hàm reay(function(){}); có tác dụng đảm bảo html đã được load rồi
2. selector với $('.class').event(function(event){ //ToDo })
3. animate với $('.class').animate({param : value1, param2 : value2 , ... });
4. Toán tử in :
 dùng để đánh giá xem thuộc tính có nằm trong đối tượng không ?
ví dụ: var myObj = { start : "a" , value : "b"}
       if("start" in myObj) { alert("Yes")  }
5. Toán tử instanceof : Kiểm tra xem biểu thức có sẵn thường là biến có phải là thực thể của đối tượng hay không?
ví dụ : var myDate = new Date();
        if(myDate instanceof Date) { 
        }
6. Chuyển sang kiểu số với ký tự + :  
ví dụ : var x = +"43";

7. Tạo số âm với dấu - : ví dụ var y = "754";            var negativ = -y;
8. Sử dụng toán tử delete : xóa một thuộc tính của đối tượng hoặc một chỉ mục của array, hoặc chuyển giá trị thành undefined
ví dụ : với array : var arr = ["a", "b", "c"];                  delete arr[0];  => kq: a[undefined, "b", "c"];
* lưu ý nó chỉ xóa đi và gán giá trị = undifined chứ ko xóa index ra khỏi mảng. Để làm điều này dùng splice
Sử dụng toán tử delete với đối tượng: 
ví dụ : var star = {};  star['a'] = new Object();  star['b'] = new Object(); star['c'] = new Object();
        star['a'].buynT = "ss1";    star['b'].buynT = "ss2";   star['c'].buynT = "ss3";
     xóa một thuộc tính của object : delete (star['b'].buynT)
     xóa một thực thể : delete (star['b'])
9. Toán tử typeof kiểu dữ liệu ví dụ : typeof(2) sẽ trả về number
10. Toán tử void : cho phép gọi một hàm mà không hiển thị kết quả trong trình duyệt. Dùng để gở lỗi trong javascript.
Cách dùng phổ biến của toán tử void là để gửi form hoặc để mở cửa số mới. Ví dụ:  void (window.open());
hoặc <a href="javascript:void(window.open())">noi dung</a>

11. Có một đối tượng trong javascript mà khi dùng function ta ngầm định cho list param đó là 👍  arguments
ví dụ: function myfunc(){
   var firstArg = arguments[0];
   alert(firstArg );
}

12. Tạo thuộc tính js: ví dụ tạo thuộc tính pro1 cho đối tượng a : với thộc tính pro1 là kiểu đối tượng của Card
var a = {};
function Card(x, y){
this.x = x;
this.y = y;
}
a[pro1] = new Card(3, 4);


