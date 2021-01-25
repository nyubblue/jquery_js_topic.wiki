var arr = [1, 2 , 3, 4 , 5];

var [a, b, c, , d] = arr;

--> a= 1, b=2, c=3, d = 5

var [a,b=9,  e= 20] = arr;

--> a=1, b=2 e= 20;

var [a, ...b] = arr;

--> a= 1, b= [2, 3, 4, 5]

var obj = { a: 1, b: 2, c: 3};

var {a, b, c} = obj;

--> a= 1, b=2, c=3

var {a, ...b} = obj;

--> a=1, b= {b:3, c:4}

--> a= 1, b= 
