//reverse words in a string

var str = "I am good";
var splitStrbySpace = str.split(" ");
console.log(splitStrbySpace);
var resultArr = [];

for(let i = splitStrbySpace.length ; i >= 0; i--) {
	resultArr.push(splitStrbySpace[i]);
}
console.log(resultArr.join(" "));