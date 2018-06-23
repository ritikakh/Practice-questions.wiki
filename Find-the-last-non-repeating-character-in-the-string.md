var str = "Ritika khurana";
var strArr = str.toLowerCase().split("");
//console.log(strArr.indexOf("r"));

for(let i = strArr.length - 1; i >= 0; i--) {
/* console.log(i);
console.log(strArr[i]);
console.log(strArr.indexOf(strArr[i])); */
	if(strArr.indexOf(strArr[i]) === strArr.lastIndexOf(strArr[i])){
  	console.log(strArr[i]);
  	return 10;
  }
}