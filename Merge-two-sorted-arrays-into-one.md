// merge 2 sorted array integer into one
var arr1 = [1,2,3,4,8];
var arr2 = [2,5,7,9];

var newArr = arr1.concat(arr2).sort((a,b) => {
	return a - b;
});

console.log(_.uniq(newArr));