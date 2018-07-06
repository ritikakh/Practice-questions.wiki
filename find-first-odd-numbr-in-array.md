var arr = [2,4,6,2,4,6,8,10,2,4,3,5,7,9,11,3,5,7,1,9,3,5];

for(var i = 0; i < arr.length; i++) {
	if(arr[i] % 2 !== 0) {
  	console.log(arr[i]);
    break;
  }
}