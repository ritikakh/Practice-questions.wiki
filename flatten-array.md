var arr = [1,2,[3,[4,0],5],6,7,[8,9]]; //[0 => 1 , 1 => 2, 2 => [3,4,5]]

var output = [];
 
 function flatten (arr) {
   for(var i = 0; i < arr.length; i++) {
    if(typeof(arr[i]) !== "number") {
    	flatten(arr[i]); 
    } 
   else {
    output.push(arr[i]);// 1,2,3,4,5,6,7,8,9
    }
   }
 }

 console.log(output);
 
 flatten(arr);
 //console.log(output);