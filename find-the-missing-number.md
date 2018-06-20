var arr = [1,2,2, ,3,4,4,5,6,7,7,7,8,9];
console.log(arr[3]);

for(let i = 0; i < arr.length ; i++) {
	if(arr[i] === undefined) {
  	arr[i] = arr[i+1];
  }
}

console.log(arr);