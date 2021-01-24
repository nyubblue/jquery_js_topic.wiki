1. Inheritance

function Animal(name) {
   this.name = name;
}

Animal.prototype.eat = function() {
   console.log('Eating');
}

function Bird(name) {
   Animal.apply(this, arguments);
}

Bird.prototype = new Animal();

2. spread  
const obj1 = { a: 1, b: 2, c: 3 d: {e : 10 } };
const obj2 = {...obj1, z: 100 }
---> thi obj2 co cac thuoc tinh va method nhu obj1 . Va co them z: 100

:+1:  
const arr = [1, 2, 3];
function sum(...numbers) {
// todo
}

sum(...arr);

3. Closure   
la ky thuat 1 function return 1 function then if it is called, the returned function will call params of the parent function 
function debug(name) {
  return function(str) {
            console.log(`[${name}] ${str} `);
        }
}

const logs = debug('Mouse');
logs("ERRR");
kq: [Mouse] ERRR



const logs = debug('Mouse');
logs('Error');
