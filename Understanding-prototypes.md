- Almost every object is linked to another object. That linked object is called the prototype.
- Objects inherit properties and methods from it's prototype ancestry.
- A prototype is automatically assigned to an object.
- You can define an object prototype.
- You can change properties and methods of a prototype.

🔢 Note : 
 * In javascript, function is a object that have a property, called "prototype", is a object. This "prototype" object has properties and methods that we define for that prototype.

Sample : function foo() { console.log("hello"); };
         var obj = function (nName){this.nName = nName};  (or function obj(nName) {this.nName = nName);
         foo.prototype.fnc = obj;
         foo.prototype.fnc("Def");
         var a = new foo();
         console.log(a.nName);
         //output: "Def"
 * Khi sử dụng function đó như là 1 constructor cho object, thì prototype của object đó sẽ là 1 property có tên là __proto__, __proto__là 1 con trỏ, trỏ đến object prototye của function constructor. Nói suông thì hơi khó hình dung, ta có thể xem qua ví dụ sau:

Sample: 
function Cat(name, color) {
  this.name = name;
  this.color = color;
}

var cat = new Cat('fluffy', 'white');

console.log(Cat.prototype === cat.__proto__);    //true

var c = {n: 2};
Cat._proto_ = c;







