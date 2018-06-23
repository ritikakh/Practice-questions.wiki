var arr = [1,3,4,5,2,6,9,8];
var sum = 12;

for(let i = 0 ; i < arr.length; i++) {
	for(let j = 1; j < arr.length; j++) {
  	if(arr[i] + arr[j] === sum) {
    	console.log(arr[i], arr[j]);
      return 1;
    }
  }
}