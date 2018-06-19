var str1 = "is";
var str2 = "ritika is mukund is in love is from 17th is february is";

var count = 0;
var str2Arr = str2.split(" ");
for(let i = 0; i < str2Arr.length; i++){
	if(str2Arr[i] === str1){
  	count = count + 1;
  }
}

console.log(count);