1. call    
dn: ham nay se goi methods voi cac tham so la context, lan luot cac param cua methods
vd:   
var persion = {
name: 'buyn',
age: 28
}

function sayHi(s){
console.log('Hi ' + this.name);
return s;
}

sayHi.call(persion, "string value");

2. apply   
dn: tuong tu call nhung thay vi truyen lan luot cac param cua methods thi no truyen vao 1 array

function sum(){  
if(arguments.length == 0){
return 0;
}
const arr = Array.from(arguments);
return arr.reduce((sum, num) => sum + num);   
}    
function average() {
   const rs = sum.apply(null, arguments);  
   return rs/arguments.length;
}    

sum(); //output: 0
sum(1,2,3) //output: 6
average(1,2,3); //output: 2

🔢 Note: "arguments" is parameters of sum() that is default in javascript.


3. bind()
var func = function.bind(this, arg1, arg2...);
- bind() return a new function
- You can use call()/apply() to invoke the function immediately
- bind() returns a bound function that, when executed later, will have the correct context (“this”) for calling the original function. So bind() can be used when the function needs to be called later in certain events when it’s useful.



