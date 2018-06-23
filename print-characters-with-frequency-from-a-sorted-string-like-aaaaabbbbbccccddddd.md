var str = "aaabbccd"; //a3b2c2d1
var strArr = str.split(""); //["a","a","a","b","b","c","c","d"]

var newArr = strArr.reduce((acc, currVal) => {
	if(acc[currVal] === undefined) {
  	acc[currVal] = 1;
  }
  else {
  	acc[currVal] = acc[currVal] + 1;
  }
  return acc;
}, {});

//console.log(newArr);

var result = "";

for (key in newArr) {
	result = result + key + newArr[key];
}

console.log(result);