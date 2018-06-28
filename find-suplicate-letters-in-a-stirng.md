var str = "ritika";
var strArr = str.split("");

var sortStr = strArr.sort();
for (let i = 0; i < sortStr.length; i++) {
	if(sortStr[i] === sortStr[i+1]) {
  	console.log(sortStr[i]);
    break;
  }
}