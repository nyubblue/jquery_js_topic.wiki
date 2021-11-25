* "this" is 👍 
1. Established at runtime, when a function is invoked
2. Determine by how a function is invoked, not where the function is defined.
3. A reference to the object

* "this" is not 👍 
The function. Though it is established when the function is invoked, it is not the function

********************************************************
* the binding of a value to this (this binding) can be implicit (set by Javascript engine) or explicit (set by you)

1. "this" in function:
  "this" is reference to global variables or object contains it
Sample: 
var name = "global";

function myFun(){
   var name = "fun 1";
   console.log(this.name);
}
myFunc();
//output: global

var obj = {
    name: "new object",
    refer: function() {
        console.log(this.name);
    }
};

obj.refer();
//output: new object

1. "this" in method/object:
  "this" is reference to object of it

Sample:
var obj = { name: "new object", refer: this.name+" (created)" };
obj.refer;
//kq: (created)
obj.name;
//kq: new object

🔢 Note: this is refer for object of case function that have the property is declared 
Sample: var fnc = function() { console.log("hello"); };
fnc.name = "literal";
fnc.foo = function(){ console.log(this.name);};
fnc.foo();
//ouput: fnc
//because fnc.name is the same name with "name" is property of objects -> output = fnc (of objects)

fnc.name2 = "literal";
fnc.foo2 = function() {console.log(this.name2);}; 
fnc.foo2();

//output: literal
