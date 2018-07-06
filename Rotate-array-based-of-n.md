var arr = [1,2,3,4,5,6,7]
var n = 3;

var new1 = rotate(arr,n);

function rotate(arr, n) {
	for(var i = 0; i < n ; i++)  {
  	//console.log(arr[i]);
  	arr.push(arr[i]);
  }
  //console.log(arr);
}

console.log(arr.splice(3));