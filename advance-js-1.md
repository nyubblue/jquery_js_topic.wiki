1. call    
dn: ham nay se goi methods voi cac tham so la context, lan luot cac param cua methods
vd:   
var persion = {
name: 'buyn'
age: 28
}

function sayHi(s)
console.log('Hi ' + this.name);
return s;
}

sayHi.call(persion, s);

2. apply   
dn: tuong tu call nhung thay vi truyen lan luot cac param cua methods thi no truyen vao 1 array
function sum(){  
const arr = Array.from(arguments);
return arr.reduce((sum, num) => sum+ num);   
}    
function average() {
   const rs = sum.apply(null, arguments);  
   return rs/arguments.length;
}    


