`1. var co the khai bao lap nhau vi du : var a= 0; var a = 3;`
`=> de tranh lap ta dung let, const trong block. se xuat hien loi khi lam dieu nay`
`2. let -> context`
   `const -> context and constant`
`3. 'this' chi hieu trong context cua window, hoac function nen trong block cua function`
`vi du:`
`:+1: this.window.location.reload() context la document`
`:+1: function () {`
`name: 'buyn',`
`return this.name;`
`}`
`---> context is in the function`
`:+1: in the case context is subfunction`
`function (){`
`name: 'buyn',`
`hello : function() {`
`return 'Hi ' + this.name;`
       `}`
`}`