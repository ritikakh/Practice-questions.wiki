var array1 = [1,4,3]
var array2 = [2,5,4]

for(let i = 0; i < array1.length; i++) {
	if(!array2.includes(array1[i])) {
  	array2.push(array1[i]);
  }
}
var newArray = array2.sort((a,b) => { return a - b});
console.log(newArray);