var arr = [1,2,3,9,5]; //[1,2,3,9,5]

function duplicate(arr) {
	var newArr = arr;
 	for (elem in arr) {
	    newArr.push(arr[elem]);
	}
  console.log(newArr);
}


duplicate(arr);