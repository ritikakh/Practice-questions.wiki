var str = "Ritika khurana";
var strArr = str.toLowerCase().split("");
//console.log(strArr.indexOf("r"));

for(let i = 0; i < strArr.length; i++) {
	if(strArr.indexOf(strArr[i]) === strArr.lastIndexOf(strArr[i])){
  	console.log(strArr[i]);
    return 10;
  }
}