In javascript, function have 2 types are function declarations and function expressions

1. function declarations: is the function that can call it even before this function is defined (this is called "is hoisted)
 
Sample: 
//calling
myFunc();
//declare
function myFunc() {
  //TODO
}

2. function expressions: opposited to fucntion declarations ( is not hoisted )

Sample: 
//declare
var func = function(val) { //TODO };
//calling
func(val);

*******
Note: function is a object, so that it will is "copy of reference "

Sample: 
//declare
function myFunc() {
  //TODO
}

var v1 = myfunction();
v1.name = "a"
//output: v1.name= "a"

var v2 = v1;
//output: v2.name = "a";

//modify
v2.name = "b";
//output: v1.name = "b";

v2.foo = function() {//TODO};

//output v1.foo is the value of v1.foo


