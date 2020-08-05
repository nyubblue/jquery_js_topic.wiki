1. thêm phần tử vào cuối mảng hoặc 1 mảng vào cuối mảng : concat() => ví dụ : a=["a", "b"]; var newArr = a.concat("c"); kq: newArr = ["a","b","c"]
2. kết nối các phẩn tử trong mảng : join()
var star= ["Polaris","Deneb","Vega","Altair"];
var starString= star.join();
Kqua là starString = "Polaris, Deneb, Vega, Altair"
khi param khác ví dụ: 
var starString= star.join("*");
Kqua là starString = "Polaris*Deneb*Vega*Altair"
3. Sử dụng pop() và push() để bớt hoặc thêm phần tử ở cuối mảng. Thay vì concat sẽ trả về một mảng mới thì 2 phương thức này sẽ trực tiếp tác động lên mảng đó.
4. Sử dụng shift() và unshift() tương tự như push() và pop() nhưng thực hiện ở đầu mảng.
5. Sử dụng slice() để trả về một phần của mảng.
Phương thức slice() rất hữu ích khi bạn cần trả về một phần của mảng.
Ví dụ, đoạn mã sau trả về và gán vào biến cutStars
giá trị "Vega,Altair" vì Vega và Altair lần lượt là phần tử thứ ba và bốn
của mảng (nhớ rằng mảng bắt đầu từ 0).
var star = ["Polaris","Deneb","Vega","Altair"];
var cutStars = star.slice(2,3)
kq: Altair
6. Đảo ngược thứ tự phần tử dùng reverse()
7. map() Trả về mảng mới với mỗi phần tử là kết quả của việc gọi hàm callback ứng với mỗi phần tử của mảng ban đầu.
** Cú pháp: var new_array = arr.map(callback[, thisArg])
ví dụ: var numbers = [1, 4, 9];
var roots = numbers.map(Math.sqrt);
console.log(roots);
// => [1, 2, 3]
8. IndexOf() Trả về chỉ số của phần tử đầu tiên của mảng có giá trị bằng giá trị của đối số.
9. lastIndexOf() Trả về chỉ số cuối của đối số trong mảng.
10. every() Trả về true nếu như tất cả các phần tử trong mảng thoả mãn 1 hàm kiểm tra, ngược lại trả về false.
function isBigEnough(element, index, array) {
 return element >= 10;
}
11. filter() Giống như cái tên của nó, phương thức này dùng để lọc ra các phần tử trong mảng thoả mãn một điều kiện cho trước. Và trả về một mảng mới chứa những phần tử đó.
cú pháp ** : var newArray = arr.filter(callback[, thisArg])

var a = [1, 2, 3];
var b = a.filter(function(value){
return value > 2;
});
// b = [3];
12. find() tìm phần tử đầu tiên thỏa điều kiện (trả về giá trị )
cú pháp: var var1 = arr.find(callback[, thisArg]) ***********
13. findIndex() tìm phần tử đầu tiên trả về index
cú pháp: var id = arr.findIndex(callback[, thisArg])
14. entries() Trả về một mảng đối tượng mới, chứa key/value cho mỗi phần tử trong array.

Để duyệt mảng đối tượng mới này, ta sử dụng vòng lặp for...of
var a = ['a', 'b', 'c'];
var iterator = a.entries();

for (let e of iterator) {
  console.log(e);
}
// => [0, 'a']
// => [1, 'b']
// => [2, 'c']

15. arr.values()
// Input array contain some elements 
var A = [ 'Ram', 'Z', 'k', 'geeksforgeeks' ]; 

// Here array.values() function is called. 
var iterator = A.values(); 

// All the elements of the array the array 
// is being printed. 
console.log(iterator.next().value); 
console.log(iterator.next().value); 
console.log(iterator.next().value); 
console.log(iterator.next().value); 

16. Array.of()
Input: Array.of(10, 20, 30)
Output: > Array [10, 20, 30]

17. fill() Method : 
cú pháp : *** arr.fill(value, start, end)
18. some() 
some() dịch sang Tiếng Việt nghĩa là “một số, một vài”. Hàm này hiểu theo cách đơn giản và dễ hiểu nhất như sau. Lặp tất cả các phần tử trong một Array, chỉ phần 1 phần tử thoả mãn điều kiện thì Array này sẽ trả về true. Nhớ nhé, chỉ cần 1 phần tử thoả mãn điều kiện thôi sẽ lập tức trả về true luôn mà không cần quan tâm tới các phần tử khác. :)
19. every() thì ngược lại với some -> tất cả các phần tử thỏa thì trả về true , else trả vè false
