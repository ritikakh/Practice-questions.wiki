//reverse words in a string

var str = "I love you, you love me, we are happy family";
var splitStrbySpace = str.split(" ");
var resultArr = [];

for(let i = 0 ; i < splitStrbySpace.length ; i++) {
	resultArr.push(splitStrbySpace[i].split("").reverse().join(""));
}

//console.log("I am resultArr ", resultArr);
console.log(resultArr.join(" "));